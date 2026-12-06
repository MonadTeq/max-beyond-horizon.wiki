# Klei oracle

For analysts and developers: the canonical C++ port — the structure and
names reference — what it is good for and where it deviates from the
original.

**Canon:** [glossary.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/glossary.md) §7 — the oracle definitions and the priority;
[architecture/README.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/README.md) §Reference oracles — the oracle positions;
[ai-port-status.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/analysis/ai-port-status.md) — the port status and the deviations;
[control-reference.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/control-reference.md) — the `ORACLE` source rows;
[rust-programming-rules.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/rust-programming-rules.md) rule 2 — the port pattern.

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

For the Developer the port is the structure and names reference before the
behavioral cross-check; for the Analyst it is the second source in the trust
priority. The per-role paths are on [[Oracles hub|Oracle-Hub]].

## 3. The deviations

The Klei deviations from the original and the port's deliberate deviations
are catalogued in
[ai-port-status.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/analysis/ai-port-status.md) §Critical divergences; a mismatch is
resolved per the procedure on [[Cross-check|Oracle-Cross-Check]].

## 4. Where the port is cited

The control catalogue marks its oracle rows with `ORACLE`
(`origins/max-cpp-port/src/`) and a `file:line` per row —
[control-reference.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/control-reference.md) §Sources and abbreviations. The
AI port analyses cite the port functions the same way and record what
matches 1:1 and what diverges —
[ai-port-status.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/analysis/ai-port-status.md) §What matches 1:1 and §Critical
divergences.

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

**How do I read an `ORACLE` row in the control catalogue?**
It cites a concrete file and line in `origins/max-cpp-port/src/` —
[control-reference.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/control-reference.md) §Sources and abbreviations.

**What in the AI port matches 1:1?**
The audit separates the matching parts from the divergences —
[ai-port-status.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/analysis/ai-port-status.md) §What matches 1:1 and §Critical
divergences.

## See also

- [[Interplay oracle|Oracle-Interplay]] — the first source of truth.
- [[Cross-check|Oracle-Cross-Check]] — the mismatch procedure.
- [[Oracles hub|Oracle-Hub]] — the section overview.
- [[AI as an order source|Dev-AI]] — the AI whose port status the deviations live in.
