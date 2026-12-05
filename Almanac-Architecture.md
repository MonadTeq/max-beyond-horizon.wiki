# Almanac: architecture

The page describes the project's design: the layers and crates, the simulation/presentation
boundaries, the order path, the network model, the server and the tools. It is the map by
which the "where to put the new code" decision is made.

## 1. The layers and crates

The project follows a strict layered structure with dependencies only downward:

```
UI            max_app, max_render
                 │
Application   max_core
                 │
Infrastructure max_net, max_assets, max_types (the common bottom layer)
```

`rust-programming-rules.md` rule 5 pins: `max_app`/`max_render` depend
on `max_core`/`max_net`/`max_assets`, but not vice versa; `max_core` never
depends on the UI. Rule 4 adds: the application layer does not depend on the
presentation layer under any conditions.

| Crate | Layer | Purpose | The key contents |
|---|---|---|---|
| `max_types` | Infrastructure (bottom) | the common domain and protocol types | `enums` (the 93 `UnitType`), `geo`, `map`, `team`, `unit`, `input` (`Command`), `events`, the `universe` DTOs |
| `max_core` | Application | the deterministic simulation without I/O | `GameState`, `GameUniverse`, `events::apply_command`, `ai`, `combat`, `save`/`save_write`, `crc`, `observer`, `order_build` |
| `max_net` | Infrastructure | the network transport and the protocol | gRPC (tonic/prost), the vendored ENet 1.3.18, the `wire` codecs, `host`, `session` |
| `max_assets` | Infrastructure | the original's resource formats | the `RES`/`WRL`/sprite/WAV parsers, `remaster` (the manifest and the HD loader) |
| `max_render` | UI (presentation) | the software render + the SDL3 output | `buffer`, `frame_scale`, `sdl_window`, `hd_*`, `gpu_aa`, `ui`, `layout` |
| `max_app` | UI | the game loop, the screens, the menus, the HUD, the local and network game | `App`, `local`, `net`, `setup`, `hud`, `panels`, `drivers`, `hd` |
| `max_drivers` | the order-injection layer | the `PlayerDriver` contract, the driver host | `driver`, `host`, `ownership`, `scripted`, `bt`, `event`, `manifest` |
| `max_ai_llm` | an adapter (outside the engine) | the LLM driver | `prompt`, `tools`, `reply`, `client`, `config`, `hybrid`, `driver`, `replay` |

`max_types` was extracted in phase 5.2 as the common bottom layer for the "pure" types, so that
`max_assets` and `max_net` do not depend on `max_core`. The types that read the
`max_core` data (`UnitValues`, the `UNIT_TYPE_PROPERTIES` table, `TeamInfo`, `UnitInfo`)
stay in `max_core`; the `UnitType` methods that read this data live in
the `max_core::UnitTypeClassify` extension trait.

The dependency directions (the arrow — "depends on"):

```
max_app  →  max_render
   │
   ├─→ max_drivers → max_core
   ├─→ max_ai_llm  → max_drivers
   ├─→ max_core
   ├─→ max_net     → max_types
   └─→ max_assets  → max_types
```

`max_app` is the top layer: it assembles the simulation, the network, the resources, the render and
the drivers. `max_render` does not control the game; `max_drivers` knows neither the UI nor the network;
`max_ai_llm` is not part of the engine.

## 2. What is forbidden where

`max_core` is a pure simulation. In it are forbidden (`max_core/src/lib.rs`):
file I/O, the network, the time, the threads, `f32`/`f64` in the simulation, iterating over a
`HashMap`. The crate is marked `#![forbid(unsafe_code)]` and
`#![deny(clippy::float_arithmetic)]`.

From this follow the practical prohibitions:

- the render, SDL or file reading cannot be called from `max_core`;
- `std::time` and the system clocks cannot be introduced into the game logic (the timers —
  tick/poll counters);
- the "upward" dependencies cannot be added — `max_core` does not import `max_app`;
- the types that read the `max_core` data cannot be written into `max_types`.

The boundary checks are automated: the CI locks `check_maxnet_boundary.sh`
(the `max_net → max_core` boundary), `check_render_readonly.py` (the render holds no
`&mut App`/`&mut GameUniverse`) and `check_comments_language.py` (the English
comments).

## 3. GameUniverse — the core facade

`GameUniverse<D: Dispatcher>` — a thin owning wrapper over `GameState`,
which hides the mutations behind a pull interface and knows neither the rendering nor the network.
The implementation — the A/B/C stages (2026-11-23/24), the status "done".

The four pillars and the transport:

1. `submit(cmd: Command)` — the single point of change (reception and
   ordering; the mutation happens in `tick`);
2. `tick()` — the single point of time advancement (a step, not a loop);
3. `snapshot() -> StateRef` + `delta_since(seq) -> Option<StateDelta>` —
   the pull state output;
4. `subscribe() -> EventStream` — the pull event output;
5. `drain_outgoing() -> Vec<NetworkCommand>` + `submit_remote(RemoteCommand)` —
   the only contact with the transport (DTOs, not the protocol).

The key semantic decisions:

- `submit` — only the queue; `RemoteCommand::StateSync` (packet 54) is applied
  immediately, because it is the authoritative state, not an "intent";
- `seq` — a facade value: it cannot be added to `snapshot_bytes()`/CRC;
- `snapshot()` — a borrow, without a clone and `Arc`;
- the turn machine is a facade operation, gated by the `Dispatcher` policy:
  `LocalDispatcher` advances the turn (`advances_turns() == true`),
  `NetworkDispatcher` — no, the network match is advanced by the barrier FSM;
- the round entry: `begin_local_round()` (the game start) and `resume_local_round()`
  (the resume after a V70 load, without a repeated economy).

## 4. The turn machine, the orders and the network

### 4.1. The turn machine

The turn machine is moved into `max_core` (`TurnEvent` + `begin_round`/`next_team`/
`end_round` + the barriers). A round goes by the teams RED → GREEN → BLUE → GRAY;
`None`/`Eliminated` are skipped. At the team's turn start
`manage_economy` and `progress_build_state` run in the `max_core` scope.

### 4.2. The order path

```
the menu / a driver / the network
        │  max_types::input::Command (the 08/38/41/50/06/… packets)
        ▼
GameUniverse::submit → the command queue
        ▼
tick → events::apply_pending → apply_command (the validation: the unit, the ownership, the phase)
        ▼
the simulation state (the snapshot/CRC)
```

The orders are applied strictly in the arrival order. An incorrect unit or
payload gives `UnknownUnit`/`Malformed`. The network carries the same `Command` through
`max_net::wire` bit-for-bit per `protocol.md`.

### 4.3. The network

- **Client-server:** an ENet/UDP session + WS/gRPC to Horizon; the lockstep barriers
  **00/52/45/54**; the retransmission and the timeouts — in `NetworkDispatcher`.
- **The topology:** a star through the dedicated server (Horizon) + the headless arbiter
  (`max-port --server`), which relays the packets and compares the CRC on every turn.
- **The network does not distinguish the order source:** a human's, a driver's and an LLM's order go
  through one channel; so the replay and the barriers work the same.
- **The P2P host:** a separate H1–H5 track (`PLAN-host-mode.md`): a star through the host,
  the `sequence number` migration, the `floor(N/2)+1` quorum, the `SessionPolicy`
  (a pause by default), the split-brain does not diverge by construction. The
  `Host/Join Network Game` UI is deferred; the native H5 smoke — `host-smoke.sh`/`.ps1`.
  The status in `PLAN.md` §2 diverges from `PLAN-host-mode.md` — **to clarify**.

## 5. The simulation vs the presentation

This is the project's main boundary. The simulation is deterministic and does not depend on the window;
the presentation may change freely, if it does not touch the snapshot.

| Aspect | The simulation | The presentation |
|---|---|---|
| The crates | `max_core` | `max_render`, `max_app`, `max_assets::remaster` |
| The time | the fixed 60 Hz step (`FixedStepClock`) | the frame rate, `FramePacer`, the 200 fps limit |
| The units | the cells, the simulation pixels, the ticks | the `640·S × 480·S` frame pixels |
| The scale | knows nothing about `S` | `RenderScale` (`S=1/2/4`), `ScreenGeometry` |
| The CRC | `snapshot_bytes`/`state_digest` | not included |
| The anti-aliasing | absent | `aa = Off/Fxaa/Smaa` on the output layer |
| HD | absent | `HdPresenter`, the asset substitution, the fallback |

The practical consequences:

- `App::render_frame` returns an `RgbaBuffer` without SDL; `App::render_frame_hd`
  builds a `640·S × 480·S` frame;
- the UI coordinates, the clicks, the camera and the simulation stay in `640×480`; the
  `ScreenGeometry::window_to_frame` chain divides by `S`;
- a resolution change, DPI, fullscreen, `Alt+Tab`, `aa` and `S` do not reset
  the state and the pause — only the geometry is recomputed;
- the `presentation_gate` gates prove that the presentation mode does not change
  `snapshot_bytes`/`state_digest`;
- `PixelPerfect` (`S=1`) — the byte-for-byte benchmark; the HD layer does not enter it.

## 6. The domain and the object classifier

The classification is carried by an `enum` — the single source of truth; the behavior —
by the behavioral traits, without inheritance and marker traits
(`rust-programming-rules.md` rule 1).

| Axis | The values | Rust |
|---|---|---|
| The combat role | combat / non-combat | `CombatRole::{Combat, NonCombat}` |
| The form | building / mobile / stationary-other | `Mobility::{Building, Mobile, Stationary}` |
| The footprint | 1×1 / 2×2 | `Footprint::{Single, Quad}` |
| The mobile's environment | air / amphibious / ground / sea | `Environment::{Air, Amphibious, Ground, Sea}` |
| The cargo | none / resource / unit | `CargoKind::{None, Resource, Unit}` |

The C++ bit flags (`STATIONARY`, `BUILDING`, `MOBILE_*`, `HOVERING`) stay
only in the serializable state for the bit-for-bit parity; the logic is written through
the `enum` methods, not through the bit checks. `HOVERING` is a runtime flight
state, not a type class. The turrets are semantically buildings, but `Footprint::Single`;
the mines — stationary units, not buildings.

The domain language (DSL) is maintained in `domain-map.md`: "the domain term → the Rust name →
the C++ identifier → the source". For example, `COMMTWR` is `GoldRefinery`
("Gold Refinery"), `GREENHSE` — `EcoSphere`, `FASTBOAT` — `Escort`.
The C++ tokens (`MININGST`, `POWGEN`) are compatibility data, not type names.

## 7. The server and the tools

### 7.1. Horizon

`max-brh-server` — the Rust session orchestrator: the lobby and the administration, gRPC/WS,
protobuf (`horizon.v1`), issuing the ENet-session entry tickets. Horizon starts the
C++ headless `max-port --server` in a separate session directory; it works as
the arbiter: the packet relay, the 45 CRC barriers, the desync audit. The headless
arbiter's only argument is `--server`; the configuration — the session directory's `settings.json`.

A note: the C++ fork writes **V71** saves, Rust reads **V70** — that is a deliberate
divergence, recorded in `save-load.md` and `diff-testing-headless.md`.

### 7.2. The tools

| Tool | Purpose |
|---|---|
| `max-brh-qa-tools/art-bank` | the remaster art bank: extract/quantize/check/seams/freeze/encode |
| `max-brh-qa-tools/remaster-encode` | building `target/remaster` (`.ktx2` + the manifest) |
| `max-brh-qa-tools/max-resources-viewer` | viewing and exporting the `MAX.RES` resources |
| `max-brh-qa-tools/max-resources-exporter` | the batch resource export |
| `max-brh-qa-tools/r0-measure` | the R0 measurements (VRAM, the HD volume) |
| `max-brh/tools/*_vectors` | the oracle-formula C++ vectors for the bit-for-bit tests |
| `max-brh-cicd/scripts/*` | the build, smoke, QA, CI lenses |

## 8. Where to put the new code

1. **The data/resource formats** — `max_assets`.
2. **A game rule, a state, an order** — `max_core`; an order type — `max_types`.
3. **A wire, a packet, a session** — `max_net`; a DTO — `max_types`.
4. **The drawing, a frame, the HD layer** — `max_render`; a screen/menu/HUD — `max_app`.
5. **An external AI** — `max_drivers` (the contract) or `max_ai_llm` (the LLM adapter);
   the engine does not change.
6. **A test** — by the type: the unit ones in `src/*_tests.rs`, the integration ones in `tests/`,
   the golden/CRC ones in `max-brh-qa/`.

If a decision does not fit this scheme, it is a signal to the architect, not a reason
to break the layer.

## Sources

- `max-brh-docs/architecture/README.md` — the layers, the scheme, the oracles.
- `max-brh-docs/architecture/client/README.md`, `plan-modes.md` — the client modes and status.
- `max-brh-docs/architecture/client/game-universe-facade.md` — `GameUniverse`, `Dispatcher`, `seq`.
- `max-brh-docs/architecture/client/barrier-flow.md`, `protocol.md`, `state-model.md` — the network and the state.
- `max-brh-docs/architecture/server/dedicated-server-plan.md`, `protocol-grpc.md`, `lobby-ui.md` — Horizon and the arbiter.
- `max-brh-docs/architecture/ai-plugin-design.md` §0–§3 — the driver layers and the AI boundaries.
- `max-brh-docs/development/PLAN-host-mode.md` — the P2P host H1–H5.
- `max-brh-docs/development/rust-programming-rules.md` — the rules 1–5.
- `max-brh-docs/development/build.md` — the stack and the features.
- `max-brh-docs/object-classifier.md`, `domain-map.md` — the classification and the DSL.
- `max-brh-docs/development/diff-testing-headless.md` — the C++ headless interface, V70/V71.
- `max-brh-docs/development/save-load.md` — the save format.
- `max-brh/crates/*/src/lib.rs` — the actual crate boundaries.
