# Developer hub

The entrance to the developer section: reading paths by role and by task for
developers, architects, QA and the release engineer, plus the complete page
list and the canon index. The section covers the client, the determinism
model, the network, the AI, the remaster, the build and the release; the
player-facing pages live in the [[Player hub|Player-Hub]].

**Canon:** [PLAN.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/PLAN.md) §6 — the document map;
[development/README.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/README.md) — the development documents index;
[architecture/README.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/README.md) — the architecture documents index;
[AGENTS.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/AGENTS.md) — the roles and the working rules.

## Start here

1. [[Contributing|Dev-Contributing]] — the rules, the workflow and the pre-commit checklist.
2. [[Architecture and layers|Dev-Architecture]] — the layers and where new code belongs.
3. [[The engine (max_core)|Dev-Engine]] — the state model and the facade.
4. [[Domain model|Dev-Domain-Model]] — the domain language every role shares.
5. [conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) — the compendium of the project norms.

## By task

| I want to ... | Read ... |
|---|---|
| Build and run the client | [[Build and toolchain|Dev-Build]], [[Quick start|Start-Quick-Start]] |
| Place new code in the right layer | [[Architecture and layers|Dev-Architecture]] |
| Name a domain entity correctly | [[Domain model|Dev-Domain-Model]] |
| Change the simulation | [[The engine (max_core)|Dev-Engine]] |
| Keep the simulation bit-for-bit | [[Determinism, snapshot and CRC|Dev-Determinism]] |
| Work on the session protocol | [[Network protocol|Dev-Network]] |
| Add or change an AI driver | [[AI as an order source|Dev-AI]] |
| Produce or change HD assets | [[HD remaster|Dev-Remaster]] |
| Add tests or wire CI | [[QA and CI|Dev-QA-and-CI]] |
| Measure performance | [[Performance and profiling|Dev-Performance]] |
| Analyze behavior against the oracles | [[Analysis and reverse engineering|Dev-Analysis-and-RE]] |
| Ship a release | [[Release engineering|Dev-Release]] |
| Update the documentation | [[The documentation system|Dev-Documentation]] |

## By role

| Role | Path |
|---|---|
| Developer | [[The engine (max_core)|Dev-Engine]], [[Build and toolchain|Dev-Build]], [[QA and CI|Dev-QA-and-CI]] |
| Architect | [[Architecture and layers|Dev-Architecture]], [[Network protocol|Dev-Network]], [[AI as an order source|Dev-AI]] |
| Analyst | [[Domain model|Dev-Domain-Model]], [[Analysis and reverse engineering|Dev-Analysis-and-RE]] |
| QA | [[QA and CI|Dev-QA-and-CI]], [[Determinism, snapshot and CRC|Dev-Determinism]] |
| Release Engineer | [[Release engineering|Dev-Release]], [[Build and toolchain|Dev-Build]] |
| Graphics Programmer | [[HD remaster|Dev-Remaster]], [[Performance and profiling|Dev-Performance]] |

## All pages in this section

- [[Architecture and layers|Dev-Architecture]] — layers, crates and boundaries.
- [[Domain model|Dev-Domain-Model]] — the DSL, the classifier and the unit names.
- [[The engine (max_core)|Dev-Engine]] — the state, the facade and the saves.
- [[Determinism, snapshot and CRC|Dev-Determinism]] — snapshot, CRC and re-pins.
- [[Network protocol|Dev-Network]] — the protocol, the packets and the barriers.
- [[AI as an order source|Dev-AI]] — drivers, observation and the LLM path.
- [[HD remaster|Dev-Remaster]] — the presentation-only HD layer.
- [[Build and toolchain|Dev-Build]] — features, the build matrix and the local gate.
- [[QA and CI|Dev-QA-and-CI]] — the test pyramid, the runner and the CI locks.
- [[Release engineering|Dev-Release]] — versions, artifacts and the release gates.
- [[Performance and profiling|Dev-Performance]] — Tracy, RenderDoc and the measurement gate.
- [[Analysis and reverse engineering|Dev-Analysis-and-RE]] — the fix cycle and the RE bench.
- [[The documentation system|Dev-Documentation]] — canon versus wiki and the wiki gates.
- [[Contributing|Dev-Contributing]] — the rules and the pre-commit checklist.

## Canon index

- [development/README.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/README.md) — the development documents.
- [architecture/README.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/README.md) — the architecture documents.
- [analysis/README.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/analysis/README.md) — the analysis reports.
- [qa/README.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/qa/README.md) — the QA hub.
- [PLAN.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/PLAN.md) §6 — the document map with the area assignments.

## FAQ

**Where do I start as a new developer?**
[[Contributing|Dev-Contributing]], then
[AGENTS.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/AGENTS.md) and
[conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) — in that order.

**Which rules are non-negotiable?**
The hard requirements bind humans and agents alike —
[hard-requirements.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/hard-requirements.md) HR-1.1–HR-7.x.

**Where do the facts live?**
In `docs/`, `AGENTS.md`, `CHANGELOG.md` and the oracles; the wiki only points
at them ([conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §4.2).

**Who maintains these pages?**
Each page has an owner-role that reviews it; the catalogue assigns the roles —
the [migration plan](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/wiki-design-migration.md) §3.

## See also

- [[Player hub|Player-Hub]] — the same game from the player side.
- [[Oracles hub|Oracle-Hub]] — the sources the code is checked against.
- [[Glossary|Ref-Glossary]] — the domain terms.
- [[Home]] — the project overview.
