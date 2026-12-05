# Almanac: AI and LLM

The project has two different AIs, and it is important not to confuse them:

1. **The built-in AI** (`AiPlayer`) — part of the engine, a C++-oracle port with
   the recorded deviations (see §8). Its state is part of the snapshot/CRC;
   the behavior is bit-for-bit as before.
2. **The external drivers** (`PlayerDriver`) — the swappable order providers: a script,
   a decision tree, an LLM. They affect the game **only** through the common command channel.

The page describes the driver contract, the observation (`PlayerView`), the event
stream, the DeepSeek Flash LLM player, the fallback ladder and the way to plug in your own
model.

## 1. The main contract: an AI is an order provider

An AI issues the same `max_types::input::Command` as a human:
`Command → GameUniverse::submit → the queue → tick → events::apply_command`.

Why so:

- **the oracle is already built this way:** in C++ the menu and the AI call one
  `UnitsManager_SetNewOrder`, which broadcasts the same packet 08 over the network;
- the replay, the determinism, the network and the validation come free: a driver's order —
  is the input that is written into the replay and replicated like a human's input;
- an LLM neither receives nor generates raw packet bytes — only the semantic
  intents; the wire stays with `max_net`.

Forbidden to a driver: the direct state mutation, `state_mut`, `ai_mut`, the access to
`GameState::rng`, the barriers (00/01/45/52) and `Seed` (13). The allowed chat —
`Command::Chat` with the sanitization and the rate limit.

## 2. The layers

```
the adapters:  builtin            plugin             llm
               (AiPlayer)         (PlayerDriver)     (max_ai_llm)
                     │                  │                  │
                     └──────── Command (the same as a human's) ───────┐
                                                                       ▼
the injection layer:  max_drivers — PlayerDriver, PlayerView, DriverHost,
                      the ownership filter, the timeouts, the fallback, the manifest
                                                                       │
the engine:           max_core — the lockstep simulation; the TurnEvent::Driver(team) seam
                                                                       │
the network:          max_net (the 00/52/45/54 barriers) → Horizon / headless
```

The direction rules: the engine does not know the plugins (only "the slot is driven from outside");
`max_drivers` knows neither the UI nor the network; the adapters do not know each other; `max_ai_llm` —
a first-party crate and is not part of the engine.

### 2.1. The engine seam

`GameState` gets the runtime field `slot_drivers: [SlotDriver; 4]`
(`Builtin | External`, `Builtin` by default). The field is **not part** of
the snapshot/CRC — it is the game's input configuration, like the seed.

In `start_team` the `TeamKind::Computer` branch splits:

- `Builtin` → the former `ai_begin_turn(team)` + `TurnEvent::Computer`;
- `External` → without `ai_begin_turn`, the `TurnEvent::Driver(team)` event.

`TeamKind` and the V70 format do not change.

## 3. The `PlayerDriver` contract

The trait lives in `max-brh/crates/max_drivers`. The contract is a **synchronous poll**:
the host calls the driver every frame/phase, all the asynchrony is hidden inside
the adapter.

```rust
pub trait PlayerDriver: Send {
    fn api_version(&self) -> u16;                  // 1; a method, not a const
    fn configure(&mut self, cfg: &DriverConfig) -> Result<(), DriverError>;
    fn on_phase(&mut self, phase: DriverPhase, view: &PlayerView);
    fn poll(&mut self, view: &PlayerView) -> Vec<Command>;
    fn signal(&mut self) -> Option<DriverSignal>;
    fn status(&self) -> DriverStatus;
    fn shutdown(&mut self);
}
```

| Type | The values |
|---|---|
| `DriverPhase` | `MatchStart`, `SiteSelect`, `Deploy`, `TurnStart`, `TurnTick`, `TurnEnd`, `MatchEnd` |
| `DriverStatus` | `Ready`, `Working`, `Failed { message }` |
| `DriverSignal` | `EndTurn`, `Pass` |

The rules:

- `on_phase(TurnStart)` — the point where a TB driver starts thinking; `poll` gives
  the batch in portions; `signal() == EndTurn` closes the turn;
- in RT a driver may send the orders right away, and the strategy — later;
- the timeouts are the host's: `DriverConfig::turn_timeout_polls` (600 polls by
  default ≈ 10 s at 60 Hz), because the core has no clocks;
- `DriverHost::poll_turn` returns `DriverPoll { orders, rejected, signal,
  outcome }`; the app puts `orders` into the same queue the menu fills;
- `FallbackTurn`/`FallbackMatch` — the host's decision; the engine transitions are performed by
  the app (`begin_builtin_fallback`).

## 4. The `PlayerView` observation

`max_core::observer::PlayerView` — a pure serializable projection of the slot's state,
built from a `StateRef`. The modes:

- **`FogOfWar` (default)** — the honest projection: exactly what a human
  at this slot sees;
- **`Full`** — all the units and the resources without the fog, only under the
  `dev-unfair-observer` dev flag; the mode is unavailable in the release build.

The composition (by default): the phase and the timer; the `112×112` map with the visible resources;
one's own units as a full projection; the visible foreign ones; one's own economy and complexes; the research
topics; the aggregated history (`ViewHistory`) for the resync.

What **never** gets into `PlayerView`: the built-in AI's `AiState` (the tasks,
the weight tables, the heat maps), the game RNG, the foreign `TeamUnits`/research,
the UI fields.

## 5. The `AiVisibleEvent` event stream

The snapshot and the delta are both needed: the snapshot gives the context, the delta — a fast reaction in
an RT turn.

- 12 event variants (`Phase`, `EnemySpotted`, `EnemyLost`, `UnitAttacked`,
  `UnitDestroyed`, `Sabotage`, `Production`, `Research`, `Industry`,
  `MinefieldSpotted`, `Chat`, `OrderRejected`) plus 2 aggregates;
- each has a `seq: u64` — a deterministic observation number, without the
  wall clock;
- **the N12 invariant:** every event is derivable from `PlayerView(FogOfWar)` at the same
  `seq`; the delta adds no knowledge beyond the snapshot;
- the channels — bounded `crossbeam`, only `try_send`/`try_recv`; an overflow —
  the drop-oldest, the loss counter and a full resync at the phase boundary;
- the driver's thread is an adapter detail: the spawn in `configure`, the join in `shutdown`;
  a panic is caught by `catch_unwind` → `Failed` → the fallback; a hang is caught by the watchdog
  (250 ms by default);
- nothing but the owned DTOs is passed into the thread: neither `GameState` nor `StateRef`.

## 6. The ownership filter

Before the `submit` the host runs the orders through a pure function:

1. `Order`/`Move`/`MoveFinished`/`Stop`/`UpgradeUnit`/`Rename` — only one's own
   units;
2. `ComplexOrder`/`ComplexSummary`/`TeamState`/`UpgradeUnitType` — only one's own
   team;
3. `FinishedTurn` — only for one's own slot;
4. the barriers and `Seed` are always dropped; `Chat` — only for one's own slot, with
   the limit (≤ 2 replies per turn by default) and the string sanitization;
5. the rate limit: `max_orders_per_turn` (512 by default) and the path-length limit.

Then the engine's ordinary validation (`apply_command`) works, as for a human.

## 7. The fallback ladder

It is configured per slot:

| Step | The behavior |
|---|---|
| `Pass` | the turn closes without the orders (the units stand/sentry) |
| `BuiltinForTurn` | a one-shot `ai_begin_turn(team)`: the built-in AI drives **this** turn; on the next turn the slot is the driver's again |
| `BuiltinForMatch` | the slot switches to the built-in AI for good, the UI and the log record the substitution |

The triggers: a TB-batch timeout, `DriverStatus::Failed`, an LLM API/network error,
a match-budget overflow. The default — `BuiltinForTurn` (the owner decision
2026-12-01): a single-player game stays playable.

## 8. The built-in AI: the port and the deviations

The port is done in the A.1–A.6 phases (`analysis/ai-port-status.md`):

| Phase | What is ported |
|---|---|
| A.1 | the weight tables (18 tables), the army composition |
| A.2 | the strategy and landing-point choice |
| A.3 | the production and the building (`PlanNextBuildJob`, `UpdateMiningNeeds`, `CheckPower`, `CheckWorkers`) |
| A.4 | the combat: the reserve, the offense, `TaskKillUnit`, `EvaluateAttackReadiness` |
| A.5 | the research and the upgrades (`DetermineResearchProjects`, `ChooseUpgrade`) |
| A.6 | the recon and the fleet (`TaskExplore`, `TaskTransport`, `AttemptTransport`) |

The deliberate deviations: no `TransporterMap`; `EvaluateAssault` entirely and the attack
merge (`CopyTargets`) are not ported; `TaskSupportAttack` is not created at >5
secondary targets; the ring detour instead of the spiral cursors; `FASTBOAT`
added to the `TaskExplore` requests (in C++ the constructor does not set it, otherwise
the naval recon is never requested). The deviations are not a "debt by oversight", but
recorded decisions; if needed they are closed by a separate task.

The determinism: for one seed the run is bit-for-bit; two runs give the same
`snapshot_bytes`, `state_checksum`, `replay_digest_crc`, `state_digest`.
An open question to the owner: whether "the same strategy, a different seed path" suffices until
the full port.

## 9. The LLM path (`max_ai_llm`)

The crate depends only on `max_core`/`max_types`/`max_drivers`, `serde`/
`serde_json` and `crossbeam-channel`. The HTTP client is an in-house minimal
HTTP/1.1, without an async runtime; TLS is the opt-in `tls` feature (`rustls`), in the default
build `https://` is rejected at `configure`.

### 9.1. The prompt

`PlayerView(FogOfWar)` + the event journal + the aggregates are compressed into a compact
text form: the `112×112` RLE map with the window around one's own units, one's own units with
the stats, the visible enemies, the economy, the research, the last events, the available
orders (the tool schema). The per-turn input budget (~8K tokens by default) with the trim
ladder: first the events, then the far units, then the map rings. If the budget
is unreachable — a `Pass` without a request.

Only the canonical type tokens (`TANK`, `LIGHTPLT`) and the ids go into the prompt;
the user names (the renames) are not there. The free strings (the chat,
the industry) are neutralized and capped at 60 characters.

### 9.2. The reply

The reply is accepted strictly as tool calls. The first set — 8 tools
(`move`, `attack`, `build`, `allocate`, `stop`, …). Every call passes through:

1. the schema parse (an unknown tool/field — a drop with the reason);
2. the semantic check (the unit is one's own, alive, the order is valid for the type, the target
   is legal);
3. the `Command` assembly through the common `max_core::order_build` constructors
   (P1–P5), as the human's menu does;
4. the ownership filter and the rate limits.

There is no `upgrade` tool in the first set: packet 10 requires the 13-digit upgrade
table, which is not in `PlayerView`; until it is added, `upgrade` is dropped.

### 9.3. The modes and the hybrid

`mode`: `turn_based` (one batch per turn), `real_time` (a stream in the turn window),
`hybrid`. In the hybrid the LLM gives the strategic plan (`StrategyPlan`), and
the deterministic `DeterministicMicro` executes it one order per poll.
There is no separate `plan` tool: the model replies with the ordinary tools, the adapter folds
them into the plan.

### 9.4. The reasoning (thinking)

The owner decision 2026-12-02: the reasoning is **a diagnostic, not an order**.

- the per-slot config: `show_reasoning`, `reasoning_effort` (`low`/`high`),
  `budget.max_reasoning_tokens_per_turn`;
- the request is extended with `"thinking": {"type": "enabled"}` and `reasoning_effort`;
  `temperature` in the thinking mode is **not sent** (the provider ignores it);
- `reasoning_content` is parsed and goes into `DriverReport.reasoning` and a separate
  game-log "AI thinking" entry, not into `Command::Chat`;
- the commands are built only from `tool_calls`; a "reasoning only" reply — a `Pass`
  without commands;
- the reasoning tokens are counted separately (the `reasoning_tokens` field in
  `completion_tokens_details`); an overspend — the trace is trimmed, the turn is closed
  with a `Pass` without a new request.

The streaming path (`stream: true`) is not implemented — the owner's decision "the
non-streaming path first".

## 10. The DeepSeek Flash LLM player

The default configuration — `settings.jsonc`, the `llm` section:

| Parameter | The value |
|---|---|
| `provider.base_url` | `https://api.deepseek.com` |
| `provider.model` | `deepseek-flash` (the LLM player's default model, the owner decision 2026-12-02) |
| `provider.api_key_env` | `DEEPSEEK_API_KEY` (the key itself is not stored in the repository) |
| `provider.temperature` | `0.0` (for the ordinary mode) |
| `provider.max_output_tokens` | `4096` (the reasoning tokens count toward the limit, a reserve for the tool_calls is needed) |
| `provider.show_reasoning` | `true` |
| `provider.reasoning_effort` | `"low"` |
| `provider.request_timeout_ms` | `60000` |
| `provider.max_attempts` | `3` |
| `mode` | `"turn_based"` |
| `budget.max_input_tokens_per_turn` | `8192` |
| `budget.max_input_tokens_match` | `400000` |
| `budget.max_calls_per_match` | `400` |
| `budget.max_reasoning_tokens_per_turn` | `2048` |

The key is set by an environment variable:

```powershell
$env:DEEPSEEK_API_KEY = "sk-..."
```

A literal `api_key` is allowed only in a local file that does not go into git
(e.g. `settings.local.jsonc`, a launch with `--settings`).

HTTPS requires the `tls` feature: the release build and the smoke script are built with it
(`build/release-ui.bat`); for a local proxy (Ollama/vLLM) over `http://` no TLS
is needed.

## 11. How to plug in your own model

1. Make sure the provider is OpenAI `chat/completions`-compatible and can do
   the tool calls.
2. Add the provider to `settings.jsonc`:
   - `llm.default` — the default model;
   - `llm.slots` — the per-slot override (`RED`/`GREEN`/`BLUE`/`YELLOW`),
     incl. `base_url`, `model`, `api_key_env`, `show_reasoning`.
3. Set the per-turn/match budget and the call limit; otherwise the game may "eat up"
   the cost.
4. For `https://` build with `--features tls`; for a local proxy keep
   `http://`.
5. Check the fallback: switch the provider off and make sure the slot goes into
   `BuiltinForTurn`, the game continues.
6. Record the model and the parameters in the report/log: the model version is part of the replay
   header (`CommandLog`), because the AI strength may change between the games.

The LLM player's name in the UI is the model name (the owner decision 2026-12-01). The driver
id — `llm.<model>.<slot>`.

## 12. The status and the limitations

| What | The state |
|---|---|
| Ф1: the contract, the seam, `PlayerView`, `max_drivers`, the scripted driver | implemented (2026-12-01) |
| Ф2: the `AiVisibleEvent` event stream, the BT driver, the channels, the watchdog | implemented (2026-12-02) |
| Ф2: the LLM path (`max_ai_llm`) | implemented (2026-12-02) |
| Ф2.2: the reasoning mode (in the document — §7.4) | implemented (2026-12-02) |
| Ф3: the server bot (`max_bots`) | a project |
| Ф4: the third-party WASM plugins | a project |

The limitations:

- The in-menu LLM-model selection UI path is listed as deferred in the project ("the
  `llm.*` registration in `max_app` — was not done"); meanwhile the `settings.jsonc` template already
  describes the `builtin → plugin → llm.<model>` cycle and the model badge. The actual
  UI-path state **to clarify**.
- The "human vs LLM to the victory/defeat" manual run on a real provider
  was not performed: the task's gates run on a mock server.
- The `CommandLog` file format (the replay header) and the driver-configuration
  persistence are deferred.
- The `team_drivers` persistence in `MXLS`/V70 is not done: after a save load
  the slots are driven by `builtin`.

## 13. The prompt security

- Only the canonical type names and the ids go into the prompt; the user strings
  are neutralized (a prompt injection through the renames).
- The API key lives in the host configuration and does not get into the prompt; the adapter has
  no access to the files/network outside the API client.
- Even a "malicious" reply is bounded by the ownership filter and the game rules: a foreign unit
  or a phase violation is dropped.
- The `Full` observation is unavailable in the release; the network bot's honesty is ensured by
  the projection filter.

## 14. The verification

```sh
cd max-brh

cargo nextest run -p max_drivers
cargo nextest run -p max_ai_llm

# the seam and the CRC pins
cargo nextest run -p max_core --test driver_slot --test observer \
  --test phase5_ai_determinism --test p7

# the event stream and the driver RNG
cargo nextest run -p max_drivers --test event_adapter_gates --test bt_driver
```

## Sources

- `max-brh-docs/architecture/ai-plugin-design.md` — the contract, the layers, §4.6, §5, §6, §7.1–§7.4, §9.
- `max-brh-docs/analysis/ai-port-status.md` — the A.1–A.6 port, phase 5, the re-pins, the deviations.
- `settings.jsonc` — the `llm` configuration (DeepSeek Flash, the budgets, the reasoning).
- `max-brh-docs/PLAN.md` §3.1.2.1 — the AI debugging status.
- `max-brh-docs/development/simulation-invariants.md` — the C1–C7 combat invariants.
- `max-brh-docs/architecture/client/state-model.md` — the state projection.
- `max-brh-docs/glossary.md` — the terms (the driver, the observation, the LLM).
