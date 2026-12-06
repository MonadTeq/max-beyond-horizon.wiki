# Analysis and reverse engineering

For analysts and reverse engineers: the analysis-first fix cycle and the RE
bench of the original game. The page routes to the archive and the bench; the
reports themselves carry the facts.

**Canon:** [conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §5.2 — the fix cycle;
[analyst-rules.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/analyst-rules.md) — the Analyst's rules;
[analysis/README.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/analysis/README.md) — the analysis archive index;
[reverse-engineering.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/analysis/reverse-engineering.md) — the RE artifact index;
[max-original-dasm README](https://github.com/MonadTeq/max-beyond-horizon/blob/master/origins/max-original-dasm/README.md) — the RE bench.

## 1. The fix cycle

Any behavior fix (not typos or style) starts with an analysis document in
`docs/analysis/`: symptom → oracle trace (`file:line`) → root cause → fix
plan → tests/invariants → the CRC/golden impact assessment. The Developer
implements per that document
([conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §5.2). The Analyst owns the domain documents and
records behavior with source references; on a contradiction or a doubt — an
escalation ([analyst-rules.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/analyst-rules.md)).

## 2. The archive

[analysis/README.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/analysis/README.md) indexes the reports: the 1:1 visual parity
status and plan, the playtest defect reports, the mechanics specifications
(coast/shot/splash), the AI port status, the render diagnosis and the
assessments. Each report follows the fix-cycle shape and cites the oracles;
the AI port status
([ai-port-status.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/analysis/ai-port-status.md)) is the largest example: phases,
divergences, CRC re-pins and the owner questions.

## 3. The RE bench

Reverse engineering of the original `MAXRUN.EXE` (DOS) runs in
`origins/max-original-dasm/` as a supporting line: the C++ port is the
primary source for structure and names, RE verifies and closes the gaps. The
bench holds the flat image and strings, the function catalog, the format
specifications (RES/WRL/sprites/sound) with reference parsers, the dynamic
analysis procedures and the code findings
([reverse-engineering.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/analysis/reverse-engineering.md);
[max-original-dasm README](https://github.com/MonadTeq/max-beyond-horizon/blob/master/origins/max-original-dasm/README.md)).

The priority on any mismatch is fixed: Interplay Oracle → Klei Oracle →
human; a Klei deviation from the original is an "own invention" and is not
ported ([glossary.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/glossary.md) §7).

## 4. Roles

The Analyst maintains the domain language and writes the behavior analyses;
the Reverse Engineer is called in for the disputed spots and the byte-level
semantics (unused slots, structure layouts) that the C++ port does not
answer; both record results with source references and escalate on ambiguity
([AGENTS.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/AGENTS.md)).

## FAQ

**When is an analysis document required?**
Before any behavior fix — the cycle is fixed in
[conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §5.2.

**Where do the RE artifacts live?**
In `origins/max-original-dasm/`, indexed by
[reverse-engineering.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/analysis/reverse-engineering.md).

**Who writes the analyses?**
The Analyst and the Reverse Engineer, with source references and escalations
([AGENTS.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/AGENTS.md)).

**Which oracle wins on a mismatch?**
The Interplay Oracle; ambiguity is escalated to the owner
([glossary.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/glossary.md) §7).

## See also

- [[Domain model|Dev-Domain-Model]] — what the analyses distill into the DSL.
- [[Determinism, snapshot and CRC|Dev-Determinism]] — the impact the reports assess.
- [[Oracles hub|Oracle-Hub]] — the sources and the priority.
- [[The engine (max_core)|Dev-Engine]] — where the fixes land.
