# Changelog

How versions, the changelog and the release notes are organized — for every
reader who asks "what changed in which version". The page explains the
conventions and links the history; it never copies entries: the release
history is [CHANGELOG.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/CHANGELOG.md) and the GitHub Releases page. The wiki carries
no per-release pages —
[wiki design](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/wiki-design.md) §9.

**Canon:** [CHANGELOG.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/CHANGELOG.md) — the release history;
[conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §5.3 — the version and commit conventions;
[release-checklist.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/release-checklist.md) — the release procedure and the gates.

> **Snapshot as of 0.1.28a** (2026-12-06): the current release; its entry
> and the artifact list live in the canon below.
> Canon: [CHANGELOG.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/CHANGELOG.md) and the
> [release pipeline](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/release-checklist.md).

## 1. Where the history lives

The changelog is [CHANGELOG.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/CHANGELOG.md) in the repository root: one section per
version, with the date and the limitations. The published releases and their
artifacts live on the GitHub Releases page; the publication procedure and the
artifact gates are in
[release-checklist.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/release-checklist.md).

## 2. How a release is assembled

The version is unified across the workspace manifest, the display constant,
the installer script and the changelog entry; the release is produced by the
release workflow on a tag. The sequence and the gates are fixed in
[release-checklist.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/release-checklist.md), the installer decisions in
[distro-installers.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/distro-installers.md).

## 3. Conventions

Versions, commit messages and the changelog format follow the compendium:
Conventional Commits, one task per commit, history that is never rewritten —
[conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §5.3.

## 4. The task routes

| I want to ... | Read ... |
|---|---|
| See what changed in a version | [CHANGELOG.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/CHANGELOG.md) — the version's own section |
| Download a build | The GitHub Releases page |
| Understand the version scheme | [conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §5.3 |
| Follow a release to its tag | [release-checklist.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/release-checklist.md) |
| Compare the installer formats | [distro-installers.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/distro-installers.md) |

## 5. The canon behind the sections

| Question | Canon | Where |
|---|---|---|
| The history | [CHANGELOG.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/CHANGELOG.md) | one section per version |
| Versions and commit messages | [conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) | §5.3 |
| The release procedure and the gates | [release-checklist.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/release-checklist.md) | — |
| The installer decisions | [distro-installers.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/distro-installers.md) | — |

## FAQ

**What changed in a version?**
Read its section in [CHANGELOG.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/CHANGELOG.md); the wiki does not mirror entries.

**Where are the release binaries?**
On the GitHub Releases page; the artifact list and the checksums are
described in
[release-checklist.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/release-checklist.md).

**How is a new release produced?**
By the release workflow on a tag after the gates —
[release-checklist.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/release-checklist.md).

**Why does the wiki have no page per release?**
The changelog and the Releases page already cover the history; the wiki
explains the conventions only —
[wiki design](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/wiki-design.md) §9.

**What is the wiki gate?**
The release checklist item that verifies the Snapshot, the links and the
tombstones before a release —
[release-checklist.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/release-checklist.md) Gate G5.3.

**May the history be rewritten?**
No — the changelog history is never rewritten —
[conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §5.3.

## See also

- [[Glossary|Ref-Glossary]] — the version-related terms.
- [[Developer hub|Dev-Hub]] — the release documents in context.
- [[Getting started|Player-Getting-Started]] — how a player obtains a released build.
- [[Home]] — the project overview and the Snapshot.
