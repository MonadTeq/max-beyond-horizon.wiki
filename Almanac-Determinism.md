# Almanac: determinism

Determinism is the project's load-bearing property. The simulation must reproduce
**bit-for-bit** on the same input: the same orders and the same seed give the same
snapshot, the same CRC and the same replay on any machine. The lockstep network,
the saves, the golden gates and the oracle comparison stand on this.

The page explains which artifacts pin the determinism, what cannot be changed without
a **re-pin** (a deliberate benchmark update), how a re-pin is formalized and where
to look for the history.

## 1. Three artifacts and one snapshot

| Artifact | What it is | Where |
|---|---|---|
| `snapshot_bytes()` | the canonical byte layout of the simulation state | `max_core::game` |
| `state_checksum` | the CRC16 of the unit list, packet **45** (`GameManager_GetUnitListChecksum`) | `max_core::crc`, compared by the arbiter every turn |
| `replay_digest_crc` | the game reproduction digest | `max_core` |
| `state_digest` | the canonical state digest (incl. the AI state) | `max_core::crc` |

It is important to distinguish:

- `state_checksum` (packet 45) covers **only the units** and their fields; the economy,
  the AI tasks and the internal counters are not part of it;
- `replay_digest_crc` and `state_digest` are wider: they include the team gold, the research
  topics, the AI tasks, the reminders and the heat maps;
- so the "`state_checksum` did not change, but the digests
  shifted" situation is possible — that is normal and must be explained in the re-pin entry.

`snapshot_bytes` is the field layout, not "something similar": the field order,
the types, the flags and the boundaries are part of the contract. Any layout change — a re-pin.

## 2. What the engine guarantees

- **The fixed step.** The simulation runs 60 steps per second at any frame
  rate (`FixedStepClock`); the render does not affect the step count.
- **Its own RNG.** A deterministic generator (SplitMix64 + Xoshiro128\*\*) with
  the benchmark vectors from C++; the RNG call order is part of the behavior.
- **The orders in the arrival order.** `submit` only enqueues;
  `tick` applies through `events::apply_pending` strictly in order.
- **No I/O and time in the core.** In `max_core` the files, the network, the time,
  the threads, `f32`/`f64` and iterating over a `HashMap` are forbidden.
- **The movement budget is outside the snapshot.** `MOVEMENT_CELLS_PER_SECOND` and
  `DRAIN_UNITS_PER_TICK` are pace constants, not a state; changing them changes
  the behavior, but not the layout.
- **The driver-slot map is outside the snapshot.** `slot_drivers` is the game's input
  configuration (like the seed), not a simulation state; it is pinned in
  the replay header.

## 3. What cannot be changed without a re-pin

Below — the list of the places where a change will almost certainly shift the benchmarks. That is not
a change prohibition, but a requirement to formalize a re-pin.

| Area | Why |
|---|---|
| The `snapshot_bytes` layout (the fields, the order, the types) | breaks the byte comparison and the replay |
| The RNG call order | the same seed gives a different decision path |
| The tick/step, the movement pace, the turn-phase order | shifts the positions and the state at the round boundary |
| The economy order (`manage_economy` → `progress_build_state`) | changes the stock the factory pays from |
| The visibility update (`Access_UpdateMapStatus`) | changes `visible_to_team`, the reactions and the AI tasks |
| The AI-task state in the snapshot | changes `state_digest` without changing packet 45 |
| The V70 save format | breaks the compatibility with the original and QA |
| The golden frames | the 1:1 visual benchmark |
| The `Command` composition and the payload levels | breaks the wire and the replay |

What is **not** part of the snapshot and so may change freely: the facade's `seq`,
the command queue, the movement budget, the driver-slot map, the driver and
LLM state, the presentation parameters (`S`, `aa`, the window resolution, DPI).

## 4. The re-pin rules

A re-pin is not "update the numbers to make the tests green". The order:

1. **Confirm the behavior by the oracle.** The truth — the Interplay Oracle
   (`max-original/` + the disassembler); the Klei Oracle — a secondary reference. If
   Interplay is ambiguous — a question to the human, not an interpretation.
2. **Record the reason.** An entry in `analysis/ai-port-status.md`: the date, what
   exactly changed, why (a defect/a port/an owner decision), which scenarios
   are affected. For golden — an entry in `max-brh-qa/plans/golden-triage.md` with
   the commit and the reason.
3. **Update the pins deliberately.** The `*_CRCS` constants in
   `max_core/tests/phase5_ai_determinism.rs` and the `p7` benchmarks change only
   together with the reason entry.
4. **Run the gates.** The
   `cargo nextest run -p max_core --test phase5_ai_determinism --test p7` run —
   16/16; then the full `qa_run` + `qa_golden_check`.
5. **Distinguish "outdated" and "regression".** A deliberate change = "outdated",
   the benchmark is re-shot with a comment. A real drift = a regression, the benchmark
   is **not** updated, the behavior is fixed.

For golden the threshold: a pixel counts as changed at `max|Δchannel| > 30`, a frame
"drifted" at more than **1 %** of such pixels. A benchmark update without
a justification is forbidden by the process (the Q5 rule in `test-organization.md`).

## 5. The re-pin history (abridged)

The history shows that a re-pin is a working procedure, not an accident. The full entries
with the files and the lines — in `analysis/ai-port-status.md`.

| Date | The reason | What shifted |
|---|---|---|
| 2026-11-24 | the economy moved to the team's turn start, the oracle order | the AI scenarios' `state_checksum`/digests |
| 2026-11-24 | `SetInitialMining` moved into `spawn_unit` | `research`: `replay_digest_crc`, `state_digest` |
| 2026-11-24 | the AI build fix (the building registration, `CheckMaterials`, the sites) | `production`: `state_digest` |
| 2026-11-25 | the missed visibility pass in `update_map_status_unit` (sentry) | `factory`/`combat`: `state_digest` |
| 2026-11-26 | the explosion animation pace: a frame every 5 steps | `factory`/`combat`: all three digests |
| 2026-11-27 | the pixel movement and the budget in the visual pace | `recon`/`strategy`/`factory`: the digests |
| 2026-11-29 | the `CTInfo::casualties` loss accounting in the snapshot | `combat`: `replay_digest_crc`, `state_digest` |
| 2026-12-01 | the diagonal step: the entry cell — the step's target | the AI positions, the `save-load` golden |
| 2026-12-01 | the end-of-turn `task_events_pending` drain | only the scenarios with an unapplied movement order; the phase-5 pins did not shift |

## 6. The phase-5 pins (AI CRC)

Six AI scenarios are pinned by constants in
`max_core/tests/phase5_ai_determinism.rs`. The values (per `ai-plugin-design.md`
§7.1, the G1 gate):

| Scenario | `state_checksum` | `replay_digest_crc` | `state_digest` |
|---|---|---|---|
| strategy | `0x71E1` | `0xA02A` | `0x165B` |
| production | `0x7682` | `0x0404` | `0xE925` |
| factory | `0x3CA3` | `0xC107` | `0xF10C` |
| combat | `0x5D58` | `0x8129` | `0xE4B7` |
| research | `0xCC41` | `0x1240` | `0x755E` |
| recon | `0x90D4` | `0x0184` | `0x26BE` |

The `p7` test (`mini_replay_matches_cpp_digest_bit_for_bit`) compares the replay with
the C++ benchmark. If a scenario with AI slots changes, the table and the constants are updated
simultaneously and the reason is recorded in `ai-port-status.md`.

## 7. The oracles and the priority

| Oracle | Directories | Role |
|---|---|---|
| **The Interplay Oracle** | `max-original/`, `max-original-dasm/` | the primary source of truth |
| **The Klei Oracle** | `max-cpp-port/`, `max-cpp-port-docs/` | the structure, the names, the logic; "own inventions" possible |

The order on a mismatch: **Interplay → Klei → the human**. If Interplay
is ambiguous or the data is scarce — stop and ask; choosing an interpretation on your own
is forbidden. The oracles are read-only.

## 8. The AI and driver determinism

- **The built-in AI** (`AiPlayer`) — part of the engine: its state is part of the snapshot;
  the path is not migrated to the command channel, the behavior is bit-for-bit as before.
- **An external driver** (`PlayerDriver`) affects the world **only** through a `Command`
  in the common queue. The direct state mutation, `state_mut`, `ai_mut` are forbidden.
- **A driver gets no `GameState::rng`.** Its own randomness is seeded
  by the host: `driver_seed = hash(match_seed, driver_id, slot, DRIVER_API_VERSION)`.
- **A driver's state is not part of the snapshot.** An LLM game's replay is a replay
  of the recorded commands; the LLM is not called during the reproduction.
- **The observation honesty.** `PlayerView` is `FogOfWar` by default; the `Full` mode —
  only under the `dev-unfair-observer` dev flag, unavailable in the release build.
- **The G1 gate.** Adding drivers must not re-pin the phase-5 pins and `p7`;
  this is checked on every Ф1/Ф2 stage.

An open question (per `ai-port-status.md`): does the "bit-for-bit AI" requirement stay
the goal, or is "the same strategy, a different seed path" acceptable? Now the tests
pin the equality **for one seed**: two runs give the same
`snapshot_bytes`, `state_checksum`, `replay_digest_crc` and `state_digest`.

## 9. How to check the determinism

```sh
cd max-brh

# the phase-5 pins and p7
cargo nextest run -p max_core --test phase5_ai_determinism --test p7

# two driver runs with one seed (scripted)
cargo nextest run -p max_drivers --test scripted_driver

# the event-stream / driver-RNG determinism
cargo nextest run -p max_drivers --test event_adapter_gates

# the full run
cargo nextest run --workspace
```

For the visual layer the determinism is checked separately: `presentation_gate`
proves that the HD mode, `aa` and the window geometry do not change
`snapshot_bytes`/`state_digest`.

## Sources

- `max-brh-docs/analysis/ai-port-status.md` — the AI port status, the re-pin history, the D-determinism.
- `max-brh-docs/architecture/ai-plugin-design.md` §7.1, §7.2, §7.3 — the G1 gates, the pins, the driver determinism.
- `max-brh-docs/development/simulation-invariants.md` — the E1–E7/C1–C7 catalog.
- `max-brh-docs/development/rust-programming-rules.md` — the rules 2–3 (the oracles, the purity).
- `max-brh-docs/glossary.md` §7 — the oracles and the priority.
- `max-brh-docs/architecture/client/game-universe-facade.md` — `seq`, `snapshot`, `Dispatcher`.
- `max-brh-docs/architecture/client/state-model.md` — the state and snapshot layout.
- `max-brh-docs/development/save-load.md` — V70.
- `max-brh-qa/plans/golden-triage.md` — the golden re-pin rules and examples.
- `max-brh-docs/development/test-organization.md` — Q5, the golden threshold.
