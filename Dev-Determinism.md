# Determinism, snapshot and CRC

For developers, architects and QA: how the simulation stays bit-for-bit with
the oracles — the snapshot and CRC model, the invariants, the re-pin rules and
the seeded RNG. Pin values and re-pin history stay in the canon; this page
points at them.

**Canon:** [simulation-invariants.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/simulation-invariants.md) — the checkable invariant catalog E1–E7 / C1–C8;
[diff-testing-headless.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/diff-testing-headless.md) — the differential testing against the C++ headless;
[hard-requirements.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/hard-requirements.md) HR-3.2, HR-3.4 — the re-pin and RNG rules;
[conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §2.4, §3.3 — the determinism and golden/CRC norms;
[ai-port-status.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/analysis/ai-port-status.md) — the phase 5 CRC scenarios and re-pins;
[golden-triage.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/qa/plans/golden-triage.md) — the re-pin procedure.

## 1. The model

The game is a deterministic lockstep simulation: every participant simulates
the whole world from the same seed and data, and only orders and barriers
travel over the network. The state is covered by `snapshot_bytes`, the state
digests (`state_digest`, `replay_digest`) and the CRC16 that travels in the
packet 45 barrier as the team's unit-list checksum
([conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §2.4;
[packets-quickref.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/packets-quickref.md)).

Reference vectors are verified against the C++ generators in
`game-client/tools/*_vectors/`
([build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) "C++ vectors"). The C++ headless does not emit the
digest, but its packet 45 CRC (`GameManager_GetUnitListChecksum` = the Rust
`state_checksum`) is verified by the arbiter every turn
([diff-testing-headless.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/diff-testing-headless.md) "Quick answers").

## 2. The invariants

The catalog fixes fifteen checkable properties distilled from the Klei Oracle
branches: economy E1–E7 (factory raw consumption, powered-on consumption,
mining output, the mine cap, complex isolation, the fuel reserve, the
non-negative balance) and combat C1–C8 (reaction conditions, visibility,
submarine stealth, ammunition, speed per step, damage, destruction, speed per
shot). The selection rule is "no property — no test"
([simulation-invariants.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/simulation-invariants.md)).

## 3. Re-pins: the only legal procedure

Any change that affects the state is reflected in snapshot/CRC, and references
are re-pinned only deliberately and only after oracle verification, with an
explanation in the commit; a "green" run without verifying the property is not
acceptance (HR-3.2). Golden frames change only through the triage in
[golden-triage.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/qa/plans/golden-triage.md); golden frames are re-captured deliberately with
an explanation in the commit
([conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §3.3).

The per-phase pins (phases 1–5 of the engine coverage and the p7
mobilization stage) are recorded where they were made: the phase 5 AI CRC
scenarios and their re-pins live in
[ai-port-status.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/analysis/ai-port-status.md) ("Phase 5" and the CRC sections), and
the porting stages P0–P7 are summarized in
[PLAN.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/PLAN.md) §7.

## 4. The RNG

The simulation's randomness comes only from the seeded match RNG (`match_seed`
via the host): `thread_rng`, OS randomness, wall-clock time and hash-map
iteration order must not influence any state-affecting path, and a replay
without an LLM is reproducible (HR-3.4). Driver seeds are derived from
`match_seed` through the host, never from `GameState`
([conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §6.2).

## 5. The check order

- Unit and property tests for the invariants
  ([simulation-invariants.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/simulation-invariants.md)).
- Golden and CRC gates; the differential checks against the C++ headless
  ([diff-testing-headless.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/diff-testing-headless.md)).
- The Horizon smoke run is the owner's release gate, required before every
  release ([PLAN.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/PLAN.md) §7;
  [game-universe-stage-c.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/game-universe-stage-c.md) §6).

## FAQ

**When may a CRC pin move?**
Only deliberately, after oracle verification, with an explanation in the
commit; otherwise the re-pin is a blocker (HR-3.2, HR-7.8 in
[hard-requirements.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/hard-requirements.md)).

**Where do the pin values live?**
In the canon — the phase sections of
[ai-port-status.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/analysis/ai-port-status.md), the golden bank and
[golden-triage.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/qa/plans/golden-triage.md); the wiki never copies them.

**What breaks determinism?**
`thread_rng`, wall-clock reads, OS randomness and hash-map iteration order on
a state-affecting path — all forbidden by HR-3.4
([hard-requirements.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/hard-requirements.md)).

**How is a desync found?**
The packet 45 CRC comparison at every turn end; a mismatch produces packet 51
and the state synchronization path
([packets-quickref.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/packets-quickref.md)).

## See also

- [[The engine (max_core)|Dev-Engine]] — the state being verified.
- [[QA and CI|Dev-QA-and-CI]] — the golden bank and the triage.
- [[Network protocol|Dev-Network]] — the barriers that carry the CRC.
- [[Oracles hub|Oracle-Hub]] — the references a re-pin is checked against.
