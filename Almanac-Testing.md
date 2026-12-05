# Almanac: testing

The page describes how the testing is organized in the project: where the tests of different
types live, what CI runs, how the QA scenarios and the golden frames work, how the benchmark
triage is formalized and what to do with failures.

The main principle: **a test must fail on a regression and explain the property
it checks**. "Green" by itself proves nothing.

## 1. The test pyramid

| Type | Location | What it checks |
|---|---|---|
| unit | `#[cfg(test)] #[path = "foo_tests.rs"] mod tests;` in `src/foo.rs` | the private functions and invariants |
| integration | the crate's `tests/*.rs` | the public API and the scenarios (`GameUniverse`, the network, save/load) |
| golden / CRC | `max-brh-qa/` (or `tests/golden/`) | the 1:1 visuals and the digests |
| property-based | `tests/` or `#[cfg(test)]` with the "property" mark | the round-trips, the determinism, the channel equivalence |

### 1.1. Why the tests live in two places

The unit tests compile **inside** the crate and see the private: the private functions,
the `pub(crate)` types, the fields. They must live in `src/`, otherwise they lose the access to
the private. `#[path = "foo_tests.rs"]` gives a physical file separation, but
logically the module stays inside the crate.

The integration tests compile as separate binaries and see **only
the public API** (like an external consumer). They live in `tests/`, because they
check the public contract as a whole.

The consequence: "gather everything into `tests/`" is impossible — the private items would become
invisible, and they would have to be opened as `pub`, weakening the encapsulation. Two places —
are two check layers, not a duplication.

The choice rule: the test touches the private → unit, `src/foo_tests.rs`; the test goes
only through the public API → `tests/`; in doubt → the integration one, and if the
public API is insufficient — that is a signal to the architect, not a reason to open `pub`.

### 1.2. The tools

`cargo nextest` — the CI standard (with `--retries`), `cargo test` — only for the doctests.
`rstest` — for the table cases and the fixtures. `insta` — optional, only for
the new snapshots without the golden infrastructure and with a note why not golden.
The `ci` profile writes the JUnit XML into `target/nextest/ci/junit.xml`.

## 2. CI

### 2.1. `max-brh-cicd/ci.sh`

The local CI in Docker, the same run as `.github/workflows/ci.yml`:

| Stage | The contents |
|---|---|
| 0/4 | the locks: the `max_net` boundary, the English comments, the read-only render |
| 1/4 | `max-brh`: `cargo check` + `nextest` (default GUI, `sound`, `--no-default-features`) + the doctests |
| 2/4 | `max-brh-server`: `nextest --workspace --retries 2` + the doctests |
| 3/4 | QA: the 22 `.qa` scenarios + the golden-set comparison |
| 4/4 | soak: `soak-100.qa` (100 turns, the memory and the profile) + `soak_headless --turns 120` |

The additional modes: `--smoke` (2 clients through Horizon), `--smoke3` (3
clients), `--smoke-mixed` (2 Rust + the C++ desync oracle), `--turns N`.
`ci.sh` is the single source of truth for the client tests; `release.yml` does not
duplicate them, but requires them green before the tag.

### 2.2. GitHub Actions

| Workflow | The role |
|---|---|
| `.github/workflows/ci.yml` | the regression: the tests, QA, soak; the `qa-artifacts` artifacts on a failure |
| `.github/workflows/release.yml` | the `v*`-tag release: `inventory` → `windows`/`linux` → `publish` |

## 3. The QA infrastructure

All QA — in `max-brh-qa/`:

```
max-brh-qa/
  README.md        the overview
  plans/           qa-plan.md, golden-triage.md, qa-backlog.md, engine-coverage-plan.md,
                   test-quality-audit.md, defects-manual-1.2.md, manual-test-1.2-1.3.md
  suite/           205 test cases across 11 areas (TC-IDs)
  scripts/         the .qa scenarios (25 files)
  golden/          the per-set benchmark frames
  drivers/         qa_run, qa_golden_check, ui-test-*.ps1
  out/             the run results (gitignored)
```

### 3.1. The QA layers

| Layer | What it checks | The tool |
|---|---|---|
| 1 | the unit/integration tests | `cargo nextest` |
| 2 | the full player path without SDL: the menu → the setup → a game → the turns → the victory | `qa_run` |
| 2.5 | recording a manual game into `.qa` | `max-brh --record my.qa` |
| 3 | the 1:1 visuals (the pixel drift) | `qa_golden_check` |
| 4 | a live network smoke (2–3 clients × N turns, CRC) | `live-smoke.sh`, `live-smoke-3.sh` |
| 5 | a real windowed mouse run (Windows) | `ui-test-*.ps1` |

The layer-2 key idea: the `max_app` screens and the game loop are pure functions of
`InputEvent` (`ui.rs`, `setup.rs`, `panels.rs`, `local.rs` need no SDL),
so the whole player path is reproducible without a window.

### 3.2. `qa_run`

```sh
cd max-brh
cargo run -p max_app --no-default-features --example qa_run -- \
  ../max-brh-qa/scripts/sp-full.qa qa-out/sp
```

The script is executed by the same `handle_input`/`handle_session_input` as the real
input. The commands: `click`/`rclick`/`key`/`type`/`wait`/`tick`/`shot`/`assert`,
the high-level `menu`/`setup`/`players`/`mobilize`/`landing`/`select`/`move`/
`end_turn`, `save`/`load`/`exit`. An assert failure → exit 1 with the line and
the actual value.

### 3.3. The golden frames

```sh
cargo run -p max_app --no-default-features --example qa_golden_check -- \
  qa-out/visual ../max-brh-qa/golden

# the regeneration — only after a deliberate change and an entry in golden-triage.md
cargo run -p max_app --no-default-features --example qa_golden_check -- \
  qa-out/visual ../max-brh-qa/golden --update
```

The threshold: a pixel is changed at `max|Δchannel| > 30`; a frame "drifted" at more than **1 %**
of such pixels. The official visual gate — `qa-all.sh` (`visual-screens` +
`preferences`). The sets: `visual-screens`, `production`, `upgrade`, `research`,
`cargo`, `move-input`, `research-help`, `unit-menu`, `allocate`, `preferences`,
`xfer`, `ai-turn`, `sp-tb`, `combat-tb`, `missile-line`, `build-cancel`, `panels`,
`reports`, `save-load`, `victory`, `hs-2`, `sp-full`, `edge-cases`,
`story-screens`.

### 3.4. The smoke runs

| Script | What it does |
|---|---|
| `live-smoke.sh N` | Horizon + 2 clients × N turns, the CRC converges, 0 desyncs |
| `live-smoke-3.sh` | 3 clients |
| `live-smoke-mixed.sh` | Rust×2 + the C++ desync oracle |
| `host-smoke.sh` / `host-smoke.ps1` | the native P2P host (without Horizon/Docker): a host + 1–2 guests, 10 turns, equal digests, 0 desyncs |

`host-smoke` — the (e) gate of the H5 track (`PLAN-host-mode.md` §5). It checks: all
the clients passed the given turn count; `desyncs=0`, `barrier_timeouts=0`; the common
`shared:` digest is the same; no `desync-turn*.txt` and no audit lines.

## 4. The golden and failure triage

The rules (per `golden-triage.md` and `test-organization.md` Q5):

1. **"Outdated" is a diagnosis**, not an excuse: the commit and the reason are named
   (which deliberate change shifted the frame).
2. A benchmark update — only with the "which commit, what changed" comment.
3. **A real drift is not re-pinned** — the behavior is fixed first.
4. The flakes: passes in isolation → `--retries`/`GATE_LOCK`; does not pass →
   rewrite the test, do not smear `#[ignore]` without a backlog entry.
5. The golden/CRC benchmarks are updated by QA, not by the change author "for themselves".

The examples of the deliberate re-pins: the unit-instance names ("Mk II Scout 7"),
the checked-button label color of the panel, the Reports screen, the diagonal unit step.
Each is formalized by a "was/became/delta/reason" table.

## 5. The known pre-existing divergences

This matters, so as not to mistake someone else's debt for your regression:

- `max_assets::asset_inventory::real_distribution_manifest_matches_the_stage_one_gate`
  fails on the `max-original/` set (385 635 892 bytes against 385 718 310 in
  the benchmark; a 82 418-byte divergence). The defect is **pre-existing**, not related to
  the `max_assets` changes; the triage is QA's.
- A part of the golden sets has a pre-existing 1.3–2.9 % drift because of the shooting
  environment (the Linux-Docker CI): the text-glyph differences without a geometry shift.
  The list and the breakdown — `golden-triage.md`.
- The flaky P2P gates (`gate_g_split_brain…`, `gate_v_killed_host…`)
  are timing-sensitive under the full suite load; they pass in isolation.
  The stabilization is a separate backlog item.

As of 2026-12-02 the full run: **3188 tests, 3187 passed, 1 failed
(pre-existing), 6 skipped**.

## 6. The backlog and the test quality

| Document | The contents |
|---|---|
| `plans/qa-backlog.md` | the defects and gaps by area (the economy, the combat, the visuals, the functional gaps) |
| `plans/test-quality-audit.md` | the test-quality audit |
| `plans/engine-coverage-plan.md` | the engine coverage plan (the phases 1–5, ~460 tests) |
| `plans/defects-manual-1.2.md`, `manual-test-1.2-1.3.md` | the manual-run defects |
| `PLAN.md` §8 | the general backlog: the tech debt, the flakes, the UI leftovers |

A separate debt: the integration tests historically living in `src/` (the
`max_core/src/universe/scenario_tests/` clusters, `max_app/src/net.rs` and `net/{p2p,
dispatcher,audit}.rs`, `max_net/src/{host,session,wire}.rs`, the UI menus). The rule
is pinned; the migration happens "when touching the modules", not as a batch fix.

## 7. The invariant catalog

`development/simulation-invariants.md` pins the 14 minimal economy and combat
properties (E1–E7, C1–C7), each — with an oracle-line reference and a test.
The examples: a factory deducts `raw` only under `ORDER_BUILD` and not in the
`UNIT_READY` state (E1); a mine adds the mining only under `ORDER_POWER_ON`/
`ORDER_NEW_ALLOCATE` (E3); the station's mining sum is not above 16 (E4); a submarine
is invisible to an ordinary scan (C3); the damage is never below 1 (C6).

The selection rule: **no property — no test**. Every line must be
checkable and fail with a clear message.

## 8. The new-test checklist

1. The place matches the type (unit → `src`, integration → `tests`, golden → QA).
2. The test checks a property, not "call it and not fail".
3. On a regression the test fails; the message explains the property and the source reference.
4. No `#[cfg(test)]` branches in the production paths.
5. A flake is not smeared: "timing-sensitive → retries/GATE_LOCK or
   a rewrite" is stated.
6. For the constant "locks" — a compile-time assert (`const { assert!(…) }`).
7. No golden/CRC re-pin without a `golden-triage.md` entry.
8. The test-code comments — in English.

## 9. The quick commands

```sh
# everything automatic
bash max-brh-cicd/ci.sh

# the core and the client
cd max-brh
cargo nextest run -p max_core --no-default-features
cargo nextest run -p max_app --no-default-features

# one QA scenario and the golden comparison
cargo run -p max_app --no-default-features --example qa_run -- \
  ../max-brh-qa/scripts/allocate.qa qa-out/allocate
cargo run -p max_app --no-default-features --example qa_golden_check -- \
  qa-out/allocate ../max-brh-qa/golden/allocate

# the native P2P host
powershell -ExecutionPolicy Bypass -File max-brh-cicd\scripts\host-smoke.ps1 -Clients all -Turns 10
```

## Sources

- `max-brh-docs/development/test-organization.md` — the test types, the roles, the Q/D/Ar rules.
- `max-brh-docs/qa/README.md` — the QA process, the goal-closing rule.
- `max-brh-qa/README.md` — the QA structure, the quick start.
- `max-brh-qa/plans/qa-plan.md` — the layers, the `.qa` language, the CI integration.
- `max-brh-qa/plans/golden-triage.md` — the golden triage and re-pin.
- `max-brh-qa/plans/qa-backlog.md`, `engine-coverage-plan.md`, `test-quality-audit.md`.
- `max-brh-cicd/ci.sh` — the stages and the run composition.
- `max-brh-cicd/scripts/host-smoke.ps1`, `host-smoke.sh` — the H5 gate.
- `max-brh-docs/development/PLAN-host-mode.md` §5 — the P2P gate conditions.
- `max-brh-docs/development/simulation-invariants.md` — the E/C invariant catalog.
- `max-brh-docs/architecture/ai-plugin-design.md` §7.1/§7.2/§7.3 — the run numbers and the pre-existing failure.
- `AGENTS.md` item 7 — the test placement.
