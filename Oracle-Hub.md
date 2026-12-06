# Oracles hub

The hub for analysts and reverse engineers — and for every developer who
cross-checks a mechanic: what the two oracles are, why they are read-only,
and how the trust priority works. The oracle pages are planned for the M5
migration phase; until they land, this hub routes to the canon that defines
the oracles. The catalogue and the owner-roles are fixed in the
[migration plan](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/wiki-design-migration.md) §4.

**Canon:** [glossary.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/glossary.md) §7 — the oracles and the trust priority;
[AGENTS.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/AGENTS.md) item 2 — the read-only rule;
[hard-requirements.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/hard-requirements.md) HR-3.1 — the oracle protection requirement.

## Start here

1. [[Repository map|Start-Repo-Map]] — the `origins/` tree.
2. [glossary.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/glossary.md) §7 — the definitions and the priority.
3. [analysis/README.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/analysis/README.md) — how analyses cite the oracles.
4. [reverse-engineering.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/analysis/reverse-engineering.md) — the RE procedure.
5. [the RE bench README](https://github.com/MonadTeq/max-beyond-horizon/blob/master/origins/max-original-dasm/README.md) — the bench contents.

## What the oracles are

The **Interplay Oracle** is the original game: the owner's licensed data in
`origins/max-original/` and the reverse-engineering bench in
`origins/max-original-dasm/`. The **Klei Oracle** is the canonical C++ port
in `origins/max-cpp-port/`. The definitions, the trust priority
(Interplay → Klei → human) and the naming are fixed in
[glossary.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/glossary.md) §7.

The oracles are **read-only**: no project file is written into them and no
edit is committed —
[AGENTS.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/AGENTS.md) item 2,
[hard-requirements.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/hard-requirements.md) HR-3.1,
[conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §1 norm 1.

## By task

| I want to ... | Read ... |
|---|---|
| Cross-check a mechanic | [glossary.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/glossary.md) §7 — the priority first |
| Dissect the original binary | [reverse-engineering.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/analysis/reverse-engineering.md), [the RE bench README](https://github.com/MonadTeq/max-beyond-horizon/blob/master/origins/max-original-dasm/README.md) |
| Check the C++ port | [ai-port-status.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/analysis/ai-port-status.md) |
| Re-pin a CRC or a golden frame | [hard-requirements.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/hard-requirements.md) HR-3.2, [conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §3.3 |

<!-- Planned pages (M5): Oracle-Interplay, Oracle-Klei, Oracle-Cross-Check. They join the sidebar when they land; the catalogue and the owner-roles are fixed in wiki-design-migration.md §4. -->

## By role

| Role | Path |
|---|---|
| Analyst | [analyst-rules.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/analyst-rules.md), [domain-map.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/domain-map.md) |
| Reverse Engineer | [reverse-engineering.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/analysis/reverse-engineering.md), [the RE bench README](https://github.com/MonadTeq/max-beyond-horizon/blob/master/origins/max-original-dasm/README.md) |
| Developer (cross-check) | [glossary.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/glossary.md) §7, [hard-requirements.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/hard-requirements.md) HR-3.2 |

## All pages in this section

<!-- M5: [[Interplay|Oracle-Interplay]], [[Klei|Oracle-Klei]], [[Cross-check|Oracle-Cross-Check]]. -->

Until the pages above land, the section holds this hub only; the landing
order is fixed in the
[migration plan](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/wiki-design-migration.md) §4.

## Canon index

- [glossary.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/glossary.md) §7 — the oracle definitions.
- [analysis/README.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/analysis/README.md) — the analysis documents.
- [hard-requirements.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/hard-requirements.md) HR-3.1–HR-3.2 — the oracle protection rules.

## FAQ

**May I fix a bug inside an oracle?**
No — the oracles are read-only; fixes live in the project code and the
deliberate divergences are recorded —
[hard-requirements.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/hard-requirements.md) HR-3.1.

**Which oracle wins on a conflict?**
The Interplay Oracle over the Klei Oracle; the priority chain and the
escalation are fixed in
[glossary.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/glossary.md) §7.

**What does the RE bench contain?**
The disassembly artifacts and their documentation —
[the RE bench README](https://github.com/MonadTeq/max-beyond-horizon/blob/master/origins/max-original-dasm/README.md).

**How is a CRC re-pin justified?**
Only against the oracle and with the golden re-check —
[hard-requirements.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/hard-requirements.md) HR-3.2.

**Why does the C++ port deviate in places?**
The Klei Oracle's "own inventions" are catalogued and are not ported —
[glossary.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/glossary.md) §7 and
[ai-port-status.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/analysis/ai-port-status.md).

## See also

- [[Developer hub|Dev-Hub]] — the developer reading paths.
- [[Glossary|Ref-Glossary]] — the terms, including the oracle terms.
- [[Home]] — the project overview.
