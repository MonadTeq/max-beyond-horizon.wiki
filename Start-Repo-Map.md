# Repository map

One screen for a new contributor: what each top-level directory of the
repository is and which document governs it. The map is navigation, not a
duplicate of the canon — the authoritative tables live in
[conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §1 and the
[README.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/README.md) structure section, and this page points at them.

**Canon:** [conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §1 — the repository structure and its norms;
[glossary.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/glossary.md) §2 — the naming of the workspace and the binary;
[PLAN.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/PLAN.md) §6 — the document map.

## 1. The tree

| Path | What it holds | Documented in |
|---|---|---|
| `game-client/` | the client Rust workspace: the crates, the protocol schemas, the data tools | [glossary.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/glossary.md) §2, [build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) |
| `cicd/` | CI/CD: the local gate and the build, smoke and gate scripts | [README.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/README.md) |
| `docs/` | the canon: architecture, analysis, development, the QA process | [PLAN.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/PLAN.md) §6 |
| `game-assets/` | the exported resources and the remaster sources | [README.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/README.md) |
| `installer/` | the Windows NSIS installer and the Linux distributions | [distro-installers.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/distro-installers.md) |
| `game-dsh-plugin/` | the DSH harness plugin (JavaScript, a separate project) | [conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §1 |
| `qa/` | the QA: golden references, scenarios, the suite, plans, drivers | [qa/README.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/qa/README.md) |
| `vendor/` | the vendored SDL submodule and its forks | [conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §1 |
| `wiki/` | this wiki (a Git submodule) | [AGENTS.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/AGENTS.md) |
| `origins/` | the oracles: `max-cpp-port/`, `max-cpp-port-docs/`, `max-original/`, `max-original-dasm/` | [glossary.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/glossary.md) §7 |
| `tests/` (root) | the shared test fixtures | [conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §1 |
| `bin/`, `build/`, `tools/`, `target/`, `.tmp/` | local builds, artifacts and scratch; not in git | [conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §1 |

The root files — `AGENTS.md`, `README.md`, `CHANGELOG.md`, `LICENSE`,
`.gitignore`, `.gitmodules`, `rust-toolchain.toml`, `settings.jsonc` — are
listed with their purposes in
[conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §1.

## 2. The oracles

`origins/` holds the two oracles that the project never modifies: the
Interplay Oracle — the original game data and the reverse-engineering bench —
and the Klei Oracle — the canonical C++ port. What they are, the trust
priority and the read-only rule are defined in
[glossary.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/glossary.md) §7,
[AGENTS.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/AGENTS.md) item 2 and
[hard-requirements.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/hard-requirements.md) HR-3.1.

## 3. Where a fact lives

The document map assigns each area to its documents: agents and rules, terms
and style, the domain, the client modes, the network protocol, the visuals,
the RE bench, build/CI/release —
[PLAN.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/PLAN.md) §6. The state of the project is
[PLAN.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/PLAN.md) §1; the backlog is
[PLAN.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/PLAN.md) §8.

## FAQ

**Where do I put a new crate?**
A new crate needs a layer justification and the Architect's consent —
[conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §1 and §2.

**Where do build outputs go?**
Into the scratch directories (`bin/`, `build/`, `qa/out/`); they never reach
git — [conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §1.

**Where is the original game data?**
In `origins/max-original/`, supplied by the owner; it is licensed and not in
git — [glossary.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/glossary.md) §7 and
[README.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/README.md).

**Which documents answer a domain question?**
The domain documents — [domain-map.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/domain-map.md),
[object-classifier.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/object-classifier.md),
[unit-properties.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/unit-properties.md) — as mapped in
[PLAN.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/PLAN.md) §6.

**How do I play over the network?**
One player hosts the match and the rest connect directly; the menu path is
**Multiplayer Game → Host/Join Network Game** — [build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) §Network game and
[PLAN-host-mode.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/PLAN-host-mode.md).

**How do I read the map when it drifts?**
The canonical tables are the first source; on a difference the wiki is fixed
per the canon — [conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §4.2.

## See also

- [[Quick start|Start-Quick-Start]] — the 30-minute path through the tree.
- [[Developer hub|Dev-Hub]] — the reading paths by role.
- [[Oracles hub|Oracle-Hub]] — the oracles in depth.
- [[Home]] — the project overview.
