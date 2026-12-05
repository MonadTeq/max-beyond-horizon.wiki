# Almanac: release

The page describes the versioning, the release pipeline, the distribution builds,
the licenses and the git rules. The current version — **the pre-alpha `0.1.28a`**; do not
bump the version until the owner decides ("do not bump the version before 1.0").

## 1. The versions

| Place | The value | A note |
|---|---|---|
| `max-brh/Cargo.toml` (`[workspace.package]`) | `0.1.28-alpha` | Cargo does not accept `0.1.28a`; the single source |
| `max_app::version::DISPLAY_VERSION` | `0.1.28a` | the window title and the launch log |
| `max-brh-installer/scripts/build-installer.ps1` | `$Version = '0.1.28a'` | the installer version |
| `CHANGELOG.md` | the `## [0.1.28a]` section | the release notes |
| The tag | `v0.1.28a` | annotated, starts `release.yml` |

The server and QA crate versions are aligned to the same pre-alpha. `Cargo.lock`
is updated and committed.

## 2. The release pipeline

The only release pipeline — `.github/workflows/release.yml`. The event — a `v*`
tag; the manual run — `workflow_dispatch` with the tag name.

| Job | What it does | The gate |
|---|---|---|
| `inventory` | the `asset_inventory` over the oracle union twice → `data-inventory.json`; the tag, tree and version check | G1 + G5.2 |
| `windows` | the native MSVC + vcpkg SDL3 (`build-windows-ui.ps1`) → `stage.ps1` → `makensis` (`build-installer.ps1`) | G3 (`test-g3.ps1`) |
| `linux` | Docker (`linux/Dockerfile`, `build-distro.sh`) → the tar.xz + the AppImage | G4 (`gate-g4.sh`) |
| `publish` | the unified `SHA256SUMS`, the release notes from `CHANGELOG [0.1.28a]`, the GitHub Release, the asset check | G5.1 |

The mandatory HD remaster (`target/remaster`) is not stored in git: both
platform jobs build it with the `max-brh-qa-tools/remaster-encode` encoder
(`sample` + `encode --verify`), so the packages do not depend on the developer's local
`target/`.

### 2.1. The gates

| Gate | The condition |
|---|---|
| **G1** | the data manifest is exact, the determinism, the oracles untouched |
| **G3** | a silent NSIS install/uninstall, an over-the-top upgrade, the uninstaller cleans only the directory, the saves survive the upgrade |
| **G4** | unpacked → ran → the saves in the game directory; the AppImage runs under Xvfb |
| **G5.1** | the `SHA256SUMS` over the four distributions converges with `sha256sum -c`; all the assets are published |
| **G5.2** | the tag only on a clean tree and a green regression (`ci.yml` + `ci.sh`); the version matches the tag |

The release is marked `prerelease` — the project is a pre-alpha.

### 2.2. The artifacts

| File | The source |
|---|---|
| `MAX-BRH-0.1.28a-setup.exe` | `build-installer.ps1` (NSIS 3.x, the MUI2 skin) |
| `max_app-0.1.28-alpha-windows-x86_64-ui.zip` | `build-windows-ui.ps1` (the name — the Cargo semver) |
| `max-brh-0.1.28a-linux.tar.xz` | `build-distro.sh` (the smaller of tar.gz/tar.xz) |
| `MAX-BRH-0.1.28a-x86_64.AppImage` | `build-distro.sh` (appimagetool 1.9.1) |
| `SHA256SUMS` | `publish` (all four files) |

The release comes with the evidence: `inventory-report.json` (G1),
`g3-result.json`, `g4-summary.json` + `g4.log`, `build-info.json`,
`linux-staging-report.json`.

## 3. The local build

### 3.1. The client

```powershell
# the release client with TLS (SDL3 from source + sound + HTTPS)
build\release-ui.bat
# → max-brh\target\release\max-brh.exe

# the standard Windows game build (vcpkg SDL3, sound)
powershell -ExecutionPolicy Bypass -File max-brh-cicd\scripts\build-windows-ui.ps1

# the console client build (MSVC, native)
powershell -ExecutionPolicy Bypass -File max-brh-cicd\scripts\build-windows-console.ps1
```

`release-ui.bat` calls `cargo build --release -p max_app --features tls` from
the repository root. The `tls` feature is needed for `https://api.deepseek.com` and Horizon over
TLS; for a local HTTP proxy it is not required.

### 3.2. The Windows installer

```powershell
powershell -ExecutionPolicy Bypass -File max-brh-installer\scripts\build-installer.ps1
# → max-brh-installer\dist\MAX-BRH-0.1.28a-setup.exe (+ build-info.json)

# again, without rebuilding the staging
powershell -ExecutionPolicy Bypass -File max-brh-installer\scripts\build-installer.ps1 -SkipStage
```

NSIS 3.x is required (`C:\Program Files (x86)\NSIS\makensis.exe`) and PowerShell
5.1+. The intermediate artifacts — `.tmp/max-brh-installer/{stage,ui}` (outside git).

### 3.3. The Linux distributions

```powershell
powershell -ExecutionPolicy Bypass -File max-brh-installer\scripts\build-linux-distro.ps1
```

The build runs in Docker (`max-brh-installer/linux/Dockerfile`: Ubuntu 22.04 + Rust
1.94.0), the packaging — `build-distro.sh`, the gate — `gate-g4.sh`, the artifacts —
`max-brh-installer/dist/linux/` (outside git). An alternative for the local client:

```sh
bash release.sh    # bin/release/max_app-0.1.28-alpha-linux-x86_64.tar.gz
```

## 4. The portable layout

The owner decision 2026-11-28: the install is **portable**, one directory, everything
is taken from and saved inside it; the system directories (`%APPDATA%`, `$XDG`,
`Program Files`, `usr`) are not used.

```
<install-dir>/
  game.exe, SDL3.dll              (Windows; the binary is renamed from max-brh.exe)
  max-brh, lib/libSDL3.so*        (Linux)
  data/   MAX.RES, PATCHES.RES, COLOR.PAL, *.WRL, *.SPW, *.FLC, *.MSC, *.MVE,
          the missions, maxint.json
  remaster/  *.ktx2 + remaster-manifest.json   a mandatory part
  saves/  missions/  preferences.ini  settings.jsonc
  LICENSE, THIRD_PARTY_LICENSES.*, README.txt, CHANGELOG.md
  uninstall.exe (Windows)
```

The mandatory data minimum: `MAX.RES` (1828 entries, 17 MB; part of the network's
`data_hash`), `PATCHES.RES`, `COLOR.PAL`, the `.WRL` maps (24, 28 MB).
The conditionally mandatory ones: the `*.SPW` sounds, the `*.FLC` portraits, the `*.MVE` videos, the
`*.MSC` music, the campaign missions, `maxint.json`. Compiled into the binary: the fonts, language/help/
credits/unit tables.

### 4.1. The Windows installer (NSIS) requirements

| # | The requirement | The solution |
|---|---|---|
| 1 | The wizard design | the custom UI from the `max-brh-installer/resources/` graphics |
| 2 | The components | one "Game" component (the binary + the data + the mandatory remaster) + the "A Start-menu shortcut" checkbox |
| 3 | The saves on removal | keep + the "also remove the saves" checkbox (keep by default) |
| 4 | The wizard languages | RU + EN |
| 5 | An over-the-top upgrade | the game/data files are updated, the saves and the settings are untouched |
| 6 | The disclaimer | a free non-commercial fan remake, the assets © Interplay 1996, the project is not affiliated with the rights holder |

The ARP registry is not used; `uninstall.exe` lies inside the directory; the silent mode —
`/S /D=directory`.

### 4.2. Linux

The portable tar archive: the whole directory (`max-brh` + `lib/libSDL3.so.0` with the rpath
`$ORIGIN/lib` + `data/` (509 files, the sha256 checked) + the mandatory `remaster/` +
the empty `saves/`/`missions/` + `settings.jsonc` + the licenses + `SHA256SUMS`).

The AppImage: one file, inside `AppRun` + `data/` + `remaster/` + `usr/bin/max-brh`
(the rpath `$ORIGIN/../lib`). The image is read-only, so the game directory is the
`.AppImage` file's own directory: `layout::detect` honors the `APPIMAGE` variable and sets
`game_root` there, `AppRun` creates `saves/`/`missions/` next to it, places the
`settings.jsonc` template and passes `--remaster-dir` inside the image.

The remaster is a mandatory part of **both** packages, not a separate optional
package.

## 5. The licenses

| Component | The license | The files |
|---|---|---|
| The BRH client (the repository root) | **GPL-3.0-or-later** | `LICENSE` |
| The `max-brh` workspace (`[workspace.package] license`) | `GPL-3.0-or-later` | `LICENSE` |
| The Horizon server | **GPL-3.0-or-later** + Apache-2.0 for the upstream Horizon | `max-brh-server/LICENSE`, `LICENSE-APACHE`, `THIRD_PARTY_LICENSES.txt` |
| The game data | © Interplay Productions, 1996; the rights are not transferred | the copyright in the archive's `README.txt` |

The server derives from Horizon (Far-Beyond-Dev, Apache-2.0): the upstream license text
is kept verbatim in `LICENSE-APACHE`, the attribution — in `THIRD_PARTY_LICENSES.txt`.

The distribution status (the owner decisions 2026-11-28):

- a free non-commercial fan remake, without platforms;
- the Interplay-asset risk is recognized and recorded;
- only the direct distribution (one's own site/links); Steam/GOG and the like
  platforms — no;
- the release signing is **not enabled**: the `publish` has a TODO stub (the D4 decision);
  the integrity is ensured by `SHA256SUMS`.

## 6. The git rules (a digest)

1. **The tag only on a clean tree.** `git status --short` is empty; otherwise G5.2
   fails before the build.
2. **The tag is annotated** and matches `DISPLAY_VERSION`:
   `git tag -a v0.1.28a -m "M.A.X.: Beyond Rust Horizon 0.1.28a"`.
3. **The regression is green** on the tag commit: `.github/workflows/ci.yml` and
   `max-brh-cicd/ci.sh` (locally/Docker).
4. **The oracles are untouched:**
   `git status --short max-original max-cpp-port max-original-dasm` — empty.
5. **The artifacts are not committed:** `bin/`, `target/`, `max-brh-installer/dist/`,
   the local `build/` logs (the exception — the tracked `build/release-ui.bat`).
6. **The versions are synchronized** at all the §1 points; `Cargo.lock` is updated.
7. **The release notes** come from `CHANGELOG [0.1.28a]`, not written anew.
8. The local commit author in this workspace — `sovey`
   (`git config user.name` = `sovey`, `user.email` = `sovey@local.no`).
9. The Wiki work is done **only in the `max-brh-wiki` submodule**; the main
   repository is not touched.

## 7. The release order

1. Update `CHANGELOG.md`: the `## [0.1.28a]` section with the date and the composition.
2. Synchronize the versions: `max-brh/Cargo.toml` (`0.1.28-alpha`),
   `max_app::version::DISPLAY_VERSION` (`0.1.28a`),
   `build-installer.ps1` (`0.1.28a`); update `Cargo.lock`.
3. Run the regression: `bash max-brh-cicd/ci.sh` and `ci.yml` on the commit.
4. Check the oracles and the tree cleanliness.
5. Create and push the tag:
   ```sh
   git tag -a v0.1.28a -m "M.A.X.: Beyond Rust Horizon 0.1.28a"
   git push origin v0.1.28a
   ```
6. Wait for the job: `inventory` → `windows`/`linux` → `publish`.
7. Check the release:
   ```sh
   gh release view v0.1.28a --json tagName,isPrerelease,assets
   ```
   `isPrerelease: true`; in the assets — the setup.exe, the Windows zip, the Linux tar.xz,
   the AppImage, `SHA256SUMS` and the gate reports.

## 8. The stage limitations

- The signing and the secrets are not enabled (D4); until a decision the release is published unsigned.
- The duplicated version constants (`stage.ps1` in the report, `test-g3.ps1` in the default
  path, the image tag in `build-linux-distro.ps1`) are updated manually on a future
  bump; the workflow checks only `DISPLAY_VERSION` and
  `build-installer.ps1`.
- The Windows zip is the client directory without the installer; the full delivery — `setup.exe`.
- The historical `1.0.0`/`1.1.0` sections in `release-checklist.md` stay as
  the evidence of the past slices and are not performed for `0.1.28a`.

## Sources

- `max-brh-docs/development/distro-installers.md` — the layout, the installers, the stages and the gates.
- `max-brh-docs/development/release-checklist.md` — the release order, G5.1/G5.2, the artifacts, the limitations.
- `max-brh-docs/PLAN.md` §1, §7 — the version and the milestones.
- `CHANGELOG.md` — `[0.1.28a]` and `[Unreleased]`.
- `max-brh-installer/README.md` — the installer and Linux-distribution build.
- `.github/workflows/release.yml`, `.github/workflows/ci.yml` — the pipelines.
- `max-brh-cicd/ci.sh`, `max-brh-cicd/scripts/build-windows-*.ps1`, `max-brh-cicd/scripts/host-smoke.*` — the build and the gates.
- `build/release-ui.bat` — the local release build with `tls`.
- `LICENSE`, `max-brh-server/LICENSE`, `max-brh-server/LICENSE-APACHE`, `max-brh-server/THIRD_PARTY_LICENSES.txt`.
- `max-brh/Cargo.toml` — the workspace version and license.
- `max-brh-qa-tools/remaster-encode/` — the mandatory remaster in the packages.
