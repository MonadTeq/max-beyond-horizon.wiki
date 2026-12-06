# Troubleshooting

For a player whose game does not start, render or behave as expected: the
data files, the options, the known defects and how to report one. The defect
list lives in the QA canon; this page is the route to it.

**Canon:** [PLAN.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/PLAN.md) §8 — the backlog and the review conditions;
[qa-backlog.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/qa/plans/qa-backlog.md) — the open defects by area;
[build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) — the data paths and the run modes;
[settings.jsonc](https://github.com/MonadTeq/max-beyond-horizon/blob/master/settings.jsonc) — the options and the priority;
[release-checklist.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/release-checklist.md) — the known limitations.

## 1. The data and the launch

The original data is required and is not in the repository: the files and
the `--data-dir`/`--assets-dir` flags are fixed in
[build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) §Game data. The run modes (the window, the console
client, the headless modes) and their requirements are
[build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) §Running and §Headless modes.

## 2. Options and the presentation

A conflicting or unknown presentation option is a launch error by design, not
a silent default: the priority (CLI → `settings.jsonc` → default), the
conflict rules and every key are documented in
[settings.jsonc](https://github.com/MonadTeq/max-beyond-horizon/blob/master/settings.jsonc); the resolution table is
[window-resolutions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/window-resolutions.md).

## 3. Known defects

The open defects are tracked by area in
[qa-backlog.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/qa/plans/qa-backlog.md) — §1 the economy, §2 the combat, §3 the
visuals, §4 the functional gaps, §5 the test debt; the summary of what is
not implemented versus the original is
[gap-report-2026-12-05.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/analysis/gap-report-2026-12-05.md); the release limitations
are [release-checklist.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/release-checklist.md).

## 4. Reporting a defect

The report procedure and the triage are fixed in
[qa-backlog.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/qa/plans/qa-backlog.md) §The procedure; a goal closes only after the
owner's explicit confirmation —
[AGENTS.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/AGENTS.md) rule 4.

## 5. The task routes

| The symptom ... | Read ... |
|---|---|
| The window does not open | [build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) §Game data and §Running |
| A resolution or an option conflicts | [settings.jsonc](https://github.com/MonadTeq/max-beyond-horizon/blob/master/settings.jsonc) and [window-resolutions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/window-resolutions.md) |
| A known gameplay or visual defect | [qa-backlog.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/qa/plans/qa-backlog.md) §1–§5 by area |
| Something differs from the original | [gap-report-2026-12-05.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/analysis/gap-report-2026-12-05.md) |
| A network session fails | [[Network|Player-Network]] — the connection FAQ |
| I want to report a defect | [qa-backlog.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/qa/plans/qa-backlog.md) §The procedure |

## 6. The canon behind the sections

| Section | Canon | Where |
|---|---|---|
| The data and the launch | [build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) | §Game data, §Running, §Headless modes |
| Options and the presentation | [settings.jsonc](https://github.com/MonadTeq/max-beyond-horizon/blob/master/settings.jsonc) and [window-resolutions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/window-resolutions.md) | — |
| Known defects | [qa-backlog.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/qa/plans/qa-backlog.md), [gap-report-2026-12-05.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/analysis/gap-report-2026-12-05.md) and [release-checklist.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/release-checklist.md) | §1–§5 |
| Reporting a defect | [qa-backlog.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/qa/plans/qa-backlog.md) and [AGENTS.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/AGENTS.md) | §The procedure, rule 4 |

## FAQ

**The window does not open. What do I check?**
The data requirements and the run modes are in
[build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) §Game data and §Running.

**Why does my resolution setting fail?**
Conflicts are launch errors with a visible message —
[settings.jsonc](https://github.com/MonadTeq/max-beyond-horizon/blob/master/settings.jsonc).

**Where are the known problems listed?**
By area in
[qa-backlog.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/qa/plans/qa-backlog.md) — §1 the economy, §2 the combat, §3 the
visuals, §4 the functional gaps, §5 the test debt — with the release
limitations in
[release-checklist.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/release-checklist.md).

**How do I report a defect?**
Per the procedure in
[qa-backlog.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/qa/plans/qa-backlog.md) §The procedure.

**Does the wiki track the defects?**
No — the QA canon does; the wiki only routes to it —
[conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §4.2.

**How is a reported defect prioritized?**
The triage rules are fixed in
[qa-backlog.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/qa/plans/qa-backlog.md) §The priority triage.

## See also

- [[Getting started|Player-Getting-Started]] — the install path to re-check.
- [[Interface|Player-Interface]] — the display options.
- [[Network|Player-Network]] — connection problems.
- [[QA and CI|Dev-QA-and-CI]] — where the defects meet the tests.
