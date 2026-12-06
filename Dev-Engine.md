# The engine (max_core)

For developers working on the simulation: the state model, the `GameUniverse`
facade, the module map of `max_core` and the V70 save format. The page orients
and routes; the specifications and the module list live in the canon.

**Canon:** [state-model.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/state-model.md) — the match state model and the snapshot projection;
[game-universe-facade.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/game-universe-facade.md) — the facade decision;
[game-universe-stage-a.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/game-universe-stage-a.md), [game-universe-stage-b.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/game-universe-stage-b.md), [game-universe-stage-c.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/game-universe-stage-c.md) — the implementation stages;
[save-load.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/save-load.md) — the save/load assessment;
[max_core FILES.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/game-client/crates/max_core/FILES.md) — the module map.

## 1. The state model

The match state has three layers, fixed in
[state-model.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/state-model.md) §1: the immutable match setup, the
game state that changes every turn, and the screen state that is not game
state. `max_core` is a deterministic pure simulation without I/O: it holds the
first two layers plus the minimal UI fields, and it cannot contain logs,
timers or files ([conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §2.4).

The snapshot sent to a client is the game state, not the screen state; the
projection per structure is fixed in
[state-model.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/state-model.md) §6.

## 2. The facade

`GameUniverse` is a thin owning wrapper over `GameState` with five pillars:
`submit` (the single point of change), `tick` (the single point of time
advancement), `snapshot`/`delta_since` (pull state output),
`subscribe` (the pull event stream) and
`drain_outgoing`/`submit_remote` (the only contact with the transport). The
facade knows nothing about rendering and the network; the `Dispatcher` trait
delegates routing and the barrier FSM
([game-universe-facade.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/game-universe-facade.md) §0).

The implementation went in three stages, all recorded in
[PLAN.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/PLAN.md) §7: stage A — the facade over `GameState`
([game-universe-stage-a.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/game-universe-stage-a.md)), stage B — full
encapsulation with `NetworkDispatcher`
([game-universe-stage-b.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/game-universe-stage-b.md)), stage C — the
generic `App<D: Dispatcher>` and the network driver through the facade
([game-universe-stage-c.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/game-universe-stage-c.md)).

## 3. The module map

[max_core FILES.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/game-client/crates/max_core/FILES.md) lists every module of the crate
with its path and one line of purpose. The main areas:

- `game` — the game state, the tick loop and the team-turn machine;
- `unit_order` — the order machine: `UnitOrder` × `UnitOrderState`;
- `production`, `combat`, `economy` — the mechanics subsystems;
- `ai` — the built-in AI port (`AiPlayer`, `TaskManager`, threat maps);
- `save` / `save_write` — the V70 format reader and writer;
- `crc`, `rng` — the state digests and the deterministic RNG;
- `universe` — the `GameUniverse` facade;
- `observer` — the `PlayerView` projection for order sources.

The map is maintained with the code: a new module enters `FILES.md` in the
same commit that adds it ([conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §2.7).

## 4. Saves

Local matches are written as real V70 saves, byte-for-byte in the original's
format; the Rust writer deliberately writes V70 (the Interplay format), not
the Klei port's V71. The read/write assessment, the accepted deviations (the
fresh deterministic seed, the `.bak` on autosave, quick save/load, the save
directory split) and the tests are in
[save-load.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/save-load.md).

Fields that exist in V70 but not in the simulation live in `SaveMeta` and are
**not** part of the canonical digest
([state-model.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/state-model.md) §3.12).

## 5. Known divergences and backlog

The turn model is a recorded divergence: in the original, orders execute at
the end of the turn, while the port executes them at planning; the fix is a
separate task and the CRC will legally change. The related golden drift is
tracked in the same backlog entry
([PLAN.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/PLAN.md) §8).

## FAQ

**Where does a new mechanic belong?**
In the `max_core` module whose responsibility matches; the module map is the
first reference ([max_core FILES.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/game-client/crates/max_core/FILES.md)).

**How do orders enter the simulation?**
Through `GameUniverse::submit` → the queue → `tick` → `apply_command`, the
same path as a human's input
([game-universe-facade.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/game-universe-facade.md)).

**Why is a save field missing from the digest?**
Non-simulation fields are carried in `SaveMeta` and are excluded from
`snapshot_bytes` by design
([state-model.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/state-model.md) §3.12).

**Which save format does the port write?**
V70, byte-exact with the Interplay Oracle
([save-load.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/save-load.md)).

## See also

- [[Domain model|Dev-Domain-Model]] — the language the modules implement.
- [[Determinism, snapshot and CRC|Dev-Determinism]] — how the state is verified byte-for-byte.
- [[Network protocol|Dev-Network]] — how orders travel between peers.
- [[Build and toolchain|Dev-Build]] — how the engine is built and tested.
