# Oracles hub

The entrance to the oracle section for analysts and reverse engineers — and
for every developer who cross-checks a mechanic: what the two oracles are,
why they are read-only, and how the trust priority works. The section covers
the original game and the RE bench, the C++ port and the mismatch procedure.

**Canon:** [glossary.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/glossary.md) §7 — the oracles and the trust priority;
[AGENTS.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/AGENTS.md) item 2 — the read-only rule;
[hard-requirements.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/hard-requirements.md) HR-3.1 — the oracle protection requirement.

## Start here

1. [[Interplay oracle|Oracle-Interplay]] — the original game and the RE bench.
2. [[Klei oracle|Oracle-Klei]] — the C++ port and its deviations.
3. [[Cross-check|Oracle-Cross-Check]] — the mismatch procedure.
4. [glossary.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/glossary.md) §7 — the definitions and the priority.
5. [analysis/README.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/analysis/README.md) — the index of the analysis materials.

## By task

| I want to ... | Read ... |
|---|---|
| Cross-check a mechanic | [glossary.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/glossary.md) §7 — the priority first |
| Dissect the original binary | [[Interplay oracle|Oracle-Interplay]], [reverse-engineering.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/analysis/reverse-engineering.md) |
| Check the C++ port | [[Klei oracle|Oracle-Klei]], [ai-port-status.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/analysis/ai-port-status.md) |
| Resolve an oracle mismatch | [[Cross-check|Oracle-Cross-Check]] |
| Re-pin a CRC or a golden frame | [hard-requirements.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/hard-requirements.md) HR-3.2, [conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §3.3 |

## By role

| Role | Path |
|---|---|
| Analyst | [analyst-rules.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/analyst-rules.md), [domain-map.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/domain-map.md) |
| Reverse Engineer | [[Interplay oracle|Oracle-Interplay]], [reverse-engineering.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/analysis/reverse-engineering.md) |
| Developer (cross-check) | [[Cross-check|Oracle-Cross-Check]], [hard-requirements.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/hard-requirements.md) HR-3.2 |

## All pages in this section

- [[Interplay oracle|Oracle-Interplay]] — the original game and the RE bench.
- [[Klei oracle|Oracle-Klei]] — the C++ port and its deviations.
- [[Cross-check|Oracle-Cross-Check]] — the mismatch procedure.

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
- [[Analysis and reverse engineering|Dev-Analysis-and-RE]] — the fix cycle that uses the oracles.
- [[Glossary|Ref-Glossary]] — the terms, including the oracle terms.
- [[Home]] — the project overview.
