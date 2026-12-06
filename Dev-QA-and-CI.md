# QA and CI

For QA and developers: the test pyramid, the placement rules, the CI
channels and locks, the `.qa` runner and the golden triage. Counts and stage
tables live in the canon; the Snapshot block is this page's only status line.

**Canon:** [test-organization.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/test-organization.md) — the placement and channel rules;
[qa/README.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/qa/README.md) — the QA hub and the runner;
[qa-plan.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/qa/plans/qa-plan.md) — the QA layers;
[golden-triage.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/qa/plans/golden-triage.md) — the re-pin triage;
[ci.yml](https://github.com/MonadTeq/max-beyond-horizon/blob/master/.github/workflows/ci.yml) — the CI gates.

> **Snapshot as of 0.1.28a** (2026-12-06): pre-alpha; 1217+ tests and the
> golden/CRC gates green in CI; the `.qa` bank and the soak stage run in the
> local gate and the release pipeline.
> Canon: [PLAN §1](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/PLAN.md) §1;
> [qa-plan.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/qa/plans/qa-plan.md) — the QA layers.

## 1. The pyramid and the placement

Tests live in three places by type, never by convenience:

- **unit** — `#[cfg(test)]` next to the private logic in `src/`;
- **integration** — the crate's `tests/*.rs`, through the public API only,
  never in `src/`;
- **golden/CRC** — `qa/golden/` (committed references), not in `src/`.

The placement principle (why two places, not one), the role requirements
(A1–A5, Ar1–Ar6, Q1–Q6, D1–D10) and the "on touch" migration status of the
grandfathered `src/` clusters are in
[test-organization.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/test-organization.md). New integration tests in
`src/` are forbidden by a grep gate in `ci.yml`
([conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §3.1).

## 2. CI channels and locks

Two run channels, configured in `game-client/.config/nextest.toml`:

- **CI-fast** (PR) — all regression gates, the focused AI-decision tests and
  one representative of each heavy grid;
- **nightly** — the heavy grids (`--run-ignored all`), the full `.qa` bank,
  the HD/VRAM/soak checks.

`cargo nextest` is the CI standard. The mechanical locks run in `ci.yml`:
`cargo fmt --check`, the blocking clippy gate, the comments language gate,
the UTF-8/BOM gate and the test-placement grep gate
([test-organization.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/test-organization.md) "Run channels";
[hard-requirements.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/hard-requirements.md) HR-4.1–HR-4.2).

## 3. The QA runner

The `qa_run` driver executes `.qa` scripts through the client's real input
handlers without SDL (`click`/`key`/`tick`/`assert` and the high-level
`menu`/`setup`/`mobilize`/`landing` commands); `qa_golden_check` compares the
frames against `qa/golden/` with a 1 % drift threshold. Every test case in
`qa/suite/` carries its automation mapping
([qa/README.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/qa/README.md)). The QA strategy and the layers are
[qa-plan.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/qa/plans/qa-plan.md); open defects live in
[qa-backlog.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/qa/plans/qa-backlog.md).

## 4. Golden and the triage

Golden frames are re-captured only deliberately, with an explanation in the
commit, and reference updates go through the triage in
[golden-triage.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/qa/plans/golden-triage.md). A "green" run without verifying the property is
not acceptance; goals are closed only after the owner's explicit confirmation
([conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §3.3).

## FAQ

**Where does a new test go?**
By type: private → `src/` unit; public API only → `tests/`; golden/CRC →
`qa/` ([test-organization.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/test-organization.md)).

**How do I run one scenario?**
`cargo run -p max_app --no-default-features --example qa_run -- <script>.qa <out>`
([qa/README.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/qa/README.md) "Quick start").

**When may a golden frame change?**
Only deliberately, with an explanation and a triage entry
([golden-triage.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/qa/plans/golden-triage.md)).

**Which tests run on a pull request?**
The CI-fast channel; the heavy grids run nightly
([test-organization.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/test-organization.md) "Run channels").

## See also

- [[Determinism, snapshot and CRC|Dev-Determinism]] — what the golden/CRC gates protect.
- [[Release engineering|Dev-Release]] — where the QA gates enter the release.
- [[Build and toolchain|Dev-Build]] — how to run the full local gate.
- [[The engine (max_core)|Dev-Engine]] — what the integration tests drive.
