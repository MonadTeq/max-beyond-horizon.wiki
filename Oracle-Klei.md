# Klei oracle

For analysts and developers: the canonical C++ port — the structure and
names reference — what it is good for and where it deviates from the
original.

**Canon:** [glossary.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/glossary.md) §7 — the oracle definitions and the priority;
[architecture/README.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/README.md) §Reference oracles — the oracle positions;
[ai-port-status.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/analysis/ai-port-status.md) — the port status and the deviations.

## 1. What the oracle is

The M.A.X. Port C++ port in `origins/max-cpp-port/`: the secondary reference
for structure, names and logic. The Interplay Oracle wins on a conflict, and
the Klei "own inventions" are not ported —
[glossary.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/glossary.md) §7.

## 2. What it is good for

The port pattern reads the C++ structure first and cross-checks the behavior
with the original; the discipline is fixed in
[rust-programming-rules.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/rust-programming-rules.md) rule 2. The oracle's
position in the architecture is
[architecture/README.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/README.md) §Reference oracles.

## 3. The deviations

The Klei deviations from the original and the port's deliberate deviations
are catalogued in
[ai-port-status.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/analysis/ai-port-status.md) §Critical divergences.

## FAQ

**Is the port the truth?**
No — it is the secondary reference; the original wins —
[glossary.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/glossary.md) §7.

**Where are the deviations listed?**
In [ai-port-status.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/analysis/ai-port-status.md) §Critical divergences.

**May I fix a bug inside the port?**
No — the oracles are read-only —
[hard-requirements.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/hard-requirements.md) HR-3.1.

**What does the port contribute to new code?**
Structure, names and logic before the cross-check —
[rust-programming-rules.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/rust-programming-rules.md) rule 2.

## See also

- [[Interplay oracle|Oracle-Interplay]] — the first source of truth.
- [[Cross-check|Oracle-Cross-Check]] — the mismatch procedure.
- [[Oracles hub|Oracle-Hub]] — the section overview.
- [[AI as an order source|Dev-AI]] — the AI whose port status the deviations live in.
