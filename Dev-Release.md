# Release engineering

For the Release Engineer: the release path — versions, tags, the pipeline
jobs, the installers and the gates. Artifact names and versions are volatile
facts; the Snapshot block is this page's only status line, and the checklist
is the executable canon.

**Canon:** [release-checklist.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/release-checklist.md) — the executable release checklist and the gates;
[distro-installers.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/distro-installers.md) — the distributions and installers;
[conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §5.3 — the version and tag norms;
[installer/README.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/installer/README.md) — the installer project;
[CHANGELOG.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/CHANGELOG.md) — the release notes source.

> **Snapshot as of 0.1.28a** (2026-12-06): pre-alpha; the `release.yml`
> pipeline publishes `MAXGAME-0.1.28a-setup.exe`,
> `max_app-0.1.28-alpha-windows-x86_64-ui.zip`,
> `maxgame-0.1.28a-linux.tar.xz`, `MAXGAME-0.1.28a-x86_64.AppImage` and
> `SHA256SUMS`; the build is unsigned (owner decision D4).
> Canon: [release-checklist.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/release-checklist.md);
> [distro-installers.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/distro-installers.md) §F.

## 1. The pipeline

The release is produced by one workflow, `.github/workflows/release.yml`, on
an annotated `v*` tag (or `workflow_dispatch`). The jobs:

| Job | What it does | Gate |
|---|---|---|
| `inventory` | the asset inventory over the oracle union twice, the tag/tree/version checks | G1, G5.2 |
| `windows` | native MSVC + vcpkg SDL3 → staging → NSIS installer | G3 |
| `linux` | Docker → the portable tar.xz + AppImage | G4 |
| `publish` | a single `SHA256SUMS`, the release notes from `CHANGELOG`, the GitHub Release and the published-asset checks | G5.1 |

The job composition and the gate descriptions are
[distro-installers.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/distro-installers.md) §F; the executable order
(bump CHANGELOG → unify the version → tag → watch the workflow) is
[release-checklist.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/release-checklist.md) "Release order".

## 2. The gates

- **G5.2** — the tag only on a clean tree, with green `ci.yml` and `ci.sh`
  (stages 1–4) on the tagged commit
  ([release-checklist.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/release-checklist.md)).
- **G5.1** — the full run on the tag: the checksum verification and the
  actually-published assets
  ([release-checklist.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/release-checklist.md)).
- **G5.3 — the wiki gate** — the Snapshot is current, every link is live,
  every tombstone is accounted for; owned by the Release Engineer and the
  Technical Writer
  ([release-checklist.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/release-checklist.md);
  [wiki-design-migration.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/wiki-design-migration.md) §7.3).

## 3. Installers and licenses

Both packages are portable: everything lives inside the chosen game
directory, nothing is written to system directories, and the mandatory
remaster ships inside each package. Windows — NSIS; Linux — a portable
tar.xz plus an AppImage
([distro-installers.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/distro-installers.md) §B, §D).

Release decisions — licenses, delivery channels, the signature and the
uninstaller behavior — are aligned with the owner; the recorded decisions
(the free non-commercial fan remake, direct distribution only, the signature
stub) are in [distro-installers.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/distro-installers.md) §E.

## 4. Versions and tags

The single source of the version is `[workspace.package] version` in
`game-client/Cargo.toml`; the README, the builds, the installer, the
artifacts and the tag must match
([conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §5.3). The release notes come from
[CHANGELOG.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/CHANGELOG.md), whose conventions are explained on
[[Changelog conventions|Ref-Changelog]].

## FAQ

**How is a release produced?**
Bump the changelog and the version, tag on a clean tree with a green
regression, then the workflow builds and publishes
([release-checklist.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/release-checklist.md) "Release order").

**What is checked on the tag?**
The annotated tag, the clean tree, the matching version, the regression and
the asset inventory (G5.2/G1)
([distro-installers.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/distro-installers.md) §F).

**Where does the version live?**
In the workspace manifest of `game-client/Cargo.toml` — the single source
([conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §5.3).

**Is the release signed?**
No — a stub exists; the decision is the owner's
([distro-installers.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/distro-installers.md) §E).

## See also

- [[Build and toolchain|Dev-Build]] — the artifacts the pipeline packages.
- [[QA and CI|Dev-QA-and-CI]] — the regression the tag requires.
- [[The documentation system|Dev-Documentation]] — the wiki gate G5.3.
- [[Changelog conventions|Ref-Changelog]] — how versions and notes are organized.
