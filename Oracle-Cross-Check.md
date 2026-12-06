# Cross-check

For analysts, reverse engineers and developers: what to do when the two
oracles disagree — record, verify, decide, escalate and re-pin. The procedure
is canon; this page is its map.

**Canon:** [glossary.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/glossary.md) §7 — the trust priority;
[rust-programming-rules.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/rust-programming-rules.md) rule 3 — the mismatch resolution order;
[hard-requirements.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/hard-requirements.md) HR-3.2 — the re-pin rule;
[conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §2.4 — the determinism discipline.

## 1. The priority

Interplay Oracle → Klei Oracle → human: on a mismatch the original wins
unless it is ambiguous —
[glossary.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/glossary.md) §7.

## 2. The procedure

Record the mismatch, verify the behavior against the Interplay Oracle; when
it is unambiguous the Klei deviation is marked an "own invention" and is not
ported; when it is ambiguous or the data is scarce, the human decides —
[rust-programming-rules.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/rust-programming-rules.md) rule 3.

## 3. Re-pins

A CRC or golden re-pin happens only deliberately and only after oracle
verification, with an explanation in the commit —
[hard-requirements.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/hard-requirements.md) HR-3.2 and
[conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §3.3.

## 4. Where the decision lands

The human's decision is recorded in a rule or a task note so it is not asked
again —
[rust-programming-rules.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/rust-programming-rules.md) rule 3; the behavior
analyses with their source references live in the analysis canon —
[analysis/README.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/analysis/README.md).

## FAQ

**Which oracle wins on a mismatch?**
The Interplay Oracle; ambiguous spots go to the human —
[rust-programming-rules.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/rust-programming-rules.md) rule 3.

**When may I re-pin a CRC?**
Only deliberately and only against the oracle, with an explanation —
[hard-requirements.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/hard-requirements.md) HR-3.2.

**Who decides an ambiguous mismatch?**
The human, and the decision is recorded —
[rust-programming-rules.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/rust-programming-rules.md) rule 3.

**Where is the evidence kept?**
In the analysis documents, with the source references —
[analysis/README.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/analysis/README.md).

## See also

- [[Interplay oracle|Oracle-Interplay]] — the winner of the chain.
- [[Klei oracle|Oracle-Klei]] — where the deviations are catalogued.
- [[Oracles hub|Oracle-Hub]] — the section overview.
- [[Determinism, snapshot and CRC|Dev-Determinism]] — where the re-pins are consumed.
