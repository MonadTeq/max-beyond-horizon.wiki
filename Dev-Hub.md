# Developer hub

The hub for developers, architects, QA and the release engineer: reading
paths by role and by task, and the entrance to the developer canon. The
developer pages are planned for the M2 and M3 migration phases; until they
land, this hub routes to the existing Start pages and the canon indexes.
The complete catalogue and the owner-roles are fixed in the
[migration plan](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/wiki-design-migration.md) §3.

**Canon:** [PLAN.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/PLAN.md) §6 — the document map;
[development/README.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/README.md) — the development documents index;
[architecture/README.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/README.md) — the architecture documents index;
[AGENTS.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/AGENTS.md) — the roles and the working rules.

## Start here

1. [[Quick start|Start-Quick-Start]] — the build and the first run.
2. [[Repository map|Start-Repo-Map]] — the tree and the oracles.
3. [AGENTS.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/AGENTS.md) — the roles and the general rules every agent follows.
4. [conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) — the compendium of the project norms.
5. [PLAN.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/PLAN.md) §6 — which document answers which area.

## By task

| I want to ... | Read ... |
|---|---|
| Build and test the client | [[Quick start|Start-Quick-Start]], [build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) |
| Understand the layers | [architecture/README.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/README.md) |
| Change the simulation | [state-model.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/state-model.md) |
| Change the AI | [ai-port-status.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/analysis/ai-port-status.md) |
| Keep the simulation deterministic | [conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §2.4 |
| Work on the network protocol | [protocol.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/protocol.md) |
| Add tests | [test-organization.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/test-organization.md) |
| Ship a release | [release-checklist.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/release-checklist.md) |

<!-- Planned pages (M2–M3): Dev-Architecture, Dev-Domain-Model, Dev-Engine, Dev-Determinism, Dev-Network, Dev-AI, Dev-Remaster, Dev-Build, Dev-QA-and-CI, Dev-Release, Dev-Performance, Dev-Analysis-and-RE, Dev-Contributing, Dev-Documentation. They join the sidebar when they land; the catalogue and the owner-roles are fixed in wiki-design-migration.md §3. -->

## By role

| Role | Path |
|---|---|
| Developer | [rust-programming-rules.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/rust-programming-rules.md), [build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md), [test-organization.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/test-organization.md) |
| Architect | [architect-rules.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/architect-rules.md), [architecture/README.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/README.md) |
| Analyst | [analyst-rules.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/analyst-rules.md), [domain-map.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/domain-map.md) |
| QA | [qa/README.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/qa/README.md), [test-organization.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/test-organization.md) |
| Release Engineer | [release-checklist.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/release-checklist.md), [distro-installers.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/distro-installers.md) |

## All pages in this section

<!-- M2–M3: the 14 pages listed in the planned-pages comment above; in M1 the section holds this hub only. -->

Until the developer pages land, the section holds this hub only; the landing
order and the owner-roles are fixed in the
[migration plan](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/wiki-design-migration.md) §3.

## Canon index

- [development/README.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/README.md) — the development documents.
- [architecture/README.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/README.md) — the architecture documents.
- [PLAN.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/PLAN.md) §6 — the document map with the area assignments.

## FAQ

**Where do I start reading as a new developer?**
[[Quick start|Start-Quick-Start]], then [AGENTS.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/AGENTS.md) and
[conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) — in that order.

**Which rules are non-negotiable?**
The hard requirements bind humans and agents alike —
[hard-requirements.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/hard-requirements.md) HR-1.1–HR-7.x.

**Where does new code belong?**
The layer boundaries decide; a new crate needs the Architect's consent —
[conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §1 and §2.

**How do commits and messages work?**
Conventional Commits, one task per commit, the pre-commit checklist —
[conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §5 and
[AGENTS.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/AGENTS.md).

**Who maintains these pages?**
The owner-roles per page review their pages; the catalogue assigns each page
a role — the [migration plan](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/wiki-design-migration.md) §3.

## See also

- [[Player hub|Player-Hub]] — the same game from the player side.
- [[Oracles hub|Oracle-Hub]] — the sources the code is checked against.
- [[Glossary|Ref-Glossary]] — the domain terms.
- [[Home]] — the project overview.
