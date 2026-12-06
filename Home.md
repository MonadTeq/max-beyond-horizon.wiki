# M.A.X. : Beyond Rust Horizon — Wiki

The wiki is the **entry layer** of the M.A.X. : Beyond Rust Horizon
documentation: it orients a reader, routes them to the right page, and
explains where each fact lives. It serves three audiences — players,
developers, and analysts/reverse engineers — plus a neutral reference
section. The wiki states no facts of its own: every claim links into the
canon, and on a divergence the canon wins.

**Canon:** [PLAN.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/PLAN.md) §1 — the project state, the goals and the roadmap;
[README.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/README.md) — the project overview and the entry commands;
[conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §4.2 — the "one fact, one source" rule;
[glossary.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/glossary.md) — the terms.

> **Snapshot as of 0.1.28a** (2026-12-06): pre-alpha; single-player and
> hot-seat playable; 1217+ tests and the golden/CRC gates green in CI; the
> dedicated server is suspended.
> Canon: [PLAN.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/PLAN.md) §1 and §2; the
> [release pipeline](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/release-checklist.md).

## 1. The project

M.A.X. : Beyond Rust Horizon (BRH) is a remake of M.A.X.: Mechanized
Assault & Exploration (Interplay, 1996), rewritten in Rust. The client is a
workspace of strict layers, the simulation is deterministic and verified
bit-for-bit against two oracles; the naming of the project, the client
directory and the binary is fixed in the [README.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/README.md) and
[glossary.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/glossary.md) §1–§2.

The remake is cross-checked against two references that are never modified:
the Interplay Oracle — the original game and the reverse-engineering bench in
`origins/` — and the Klei Oracle — the canonical C++ port in `origins/`. The
trust priority and the read-only rule are defined in
[glossary.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/glossary.md) §7 and
[AGENTS.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/AGENTS.md) item 2.

Where the project stands: the goals, the roadmap, the milestones and the open
backlog are maintained in [PLAN.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/PLAN.md) §1–§3 and §8.
The Snapshot block above is the wiki's only status line; it is refreshed at
every release gate per the [wiki design](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/wiki-design.md) §3.5.

## 2. Three doors

The five links below cover every audience; the Reference pages serve all of
them.

| Audience | Door | What it answers |
|---|---|---|
| New contributor | [[Quick start|Start-Quick-Start]] | the 30-minute path from a clone to a running client |
| New contributor | [[Repository map|Start-Repo-Map]] | where each directory is and where it is documented |
| Player | [[Player hub|Player-Hub]] | what to read and in which order to start playing |
| Developer, QA, release | [[Developer hub|Dev-Hub]] | the reading paths by role and by task |
| Analyst, reverse engineer | [[Oracles hub|Oracle-Hub]] | the oracles, the priority and the cross-check procedure |

## 3. How the wiki works

The wiki is generated and gated: the sidebar is generated from the page-name
prefixes, every page carries a Canon block, and one script checks the links,
the encoding, the drift and the structure. The rules and the page templates
are fixed in the [wiki design](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/wiki-design.md); the
migration phases and the gates are in the
[migration plan](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/wiki-design-migration.md).

The facts live in `docs/`, `AGENTS.md`, `CHANGELOG.md` and the oracles; the
wiki only points at them ([conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §4.2). A version, a date or a
status appears on the wiki only inside a Snapshot block
([wiki design](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/wiki-design.md) §3.5).

## FAQ

**Where do the facts live?**
In `docs/`, `AGENTS.md`, `CHANGELOG.md` and the oracles; the wiki links them
and never copies them — [conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §4.2.

**Which version is current?**
The Snapshot block above; the released version and the artifact names are
maintained in the [release checklist](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/release-checklist.md).

**How do I find a page?**
Every live page is in the generated `_Sidebar`; the hubs add a curated
reading order — the [wiki design](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/wiki-design.md) §5.

**Can I edit the wiki?**
Edits go through the wiki repository per the change flow fixed in the
[wiki design](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/wiki-design.md) §7.3.

**Is the wiki a replacement for the documentation?**
No — it is the entry layer; on a conflict between the wiki and the canon,
the canon wins — [conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §4.2.

## See also

- [[Glossary|Ref-Glossary]] — the term index for readers of any audience.
- [[Changelog conventions|Ref-Changelog]] — how versions and release notes are organized.
- [[Repository map|Start-Repo-Map]] — the one-screen map of the repository.
