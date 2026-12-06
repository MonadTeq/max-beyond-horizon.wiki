# Interplay oracle

For analysts and reverse engineers: the original game as the first source of
truth — the licensed data, the disassembler and the RE bench — and how to use
it without modifying it.

**Canon:** [glossary.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/glossary.md) §7 — the oracle definitions and the priority;
[analysis/README.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/analysis/README.md) — the analysis documents and the RE materials;
[reverse-engineering.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/analysis/reverse-engineering.md) — the RE index and the artifacts;
[the RE bench README](https://github.com/MonadTeq/max-beyond-horizon/blob/master/origins/max-original-dasm/README.md) — the bench structure and facts.

## 1. What the oracle is

The original M.A.X. (Interplay): the owner's licensed data in
`origins/max-original/` and the reverse-engineering bench in
`origins/max-original-dasm/`. The definitions and the trust priority
(Interplay → Klei → human) are fixed in
[glossary.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/glossary.md) §7.

## 2. The RE bench

The bench layout and the established facts are documented in
[the RE bench README](https://github.com/MonadTeq/max-beyond-horizon/blob/master/origins/max-original-dasm/README.md); the RE procedure, the key facts
and the artifacts are indexed in
[reverse-engineering.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/analysis/reverse-engineering.md).

## 3. How analyses use it

Analysis reports cite the oracle by source position and record the behavior
with references; the materials and the citation discipline are
[analysis/README.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/analysis/README.md) §Where the RE materials live.

## 4. The read-only rule

The oracles are never modified: no project file is written there and no edit
is committed —
[hard-requirements.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/hard-requirements.md) HR-3.1 and
[AGENTS.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/AGENTS.md) item 2.

## FAQ

**May I edit the bench?**
No — the oracles are read-only; fixes live in the project code —
[hard-requirements.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/hard-requirements.md) HR-3.1.

**Which oracle wins on a conflict?**
The Interplay Oracle; the priority chain is fixed in
[glossary.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/glossary.md) §7.

**Where do new RE facts go?**
Into the bench documentation and the analysis reports —
[analysis/README.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/analysis/README.md).

**What is the bench for?**
Dissecting the original binary and answering what the C++ port does not
cover —
[reverse-engineering.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/analysis/reverse-engineering.md).

## See also

- [[Klei oracle|Oracle-Klei]] — the secondary reference.
- [[Cross-check|Oracle-Cross-Check]] — the mismatch procedure.
- [[Oracles hub|Oracle-Hub]] — the section overview.
- [[Analysis and reverse engineering|Dev-Analysis-and-RE]] — the fix cycle that uses the bench.
