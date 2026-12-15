# Build and toolchain

For developers and the release engineer: the toolchain the client needs, the
local sequence from a clone to the Windows installer, and the gates that verify
the result. Commands mirror the canon; where this page and the canon diverge,
the canon wins.

**Canon:** [build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) — the required tools, the build and run commands, the features and the game data;
[hard-requirements.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/hard-requirements.md) — the language, encoding and quality gates;
[PLAN.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/PLAN.md) — the project state and the build scope;
[ci.sh](https://github.com/MonadTeq/max-beyond-horizon/blob/master/cicd/ci.sh) — the local gate;
[release-ui.bat](https://github.com/MonadTeq/max-beyond-horizon/blob/master/cicd/scripts/release-ui.bat) — the local Windows release build;
[installer/README.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/installer/README.md) — the NSIS installer and the distributions;
[README.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/README.md) — the entry commands;
[rust-toolchain.toml](https://github.com/MonadTeq/max-beyond-horizon/blob/master/rust-toolchain.toml) — the pinned toolchain.

## 1. Prerequisites

The Windows client is built natively with the MSVC toolchain
(`x86_64-pc-windows-msvc`); Docker, mingw-w64 and wine are not part of the
Windows build. One host toolchain produces both shapes: the game build (window
and sound) and the console client build (headless).

| Prerequisite | What it must provide | Canon |
|---|---|---|
| Rust toolchain (rustup) | `rustc`, `cargo`, `rustfmt` and `clippy`; the channel and components are pinned by `rust-toolchain.toml`, which rustup applies automatically in the checkout. The host target is `x86_64-pc-windows-msvc`. | [build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) "Required tools"; [rust-toolchain.toml](https://github.com/MonadTeq/max-beyond-horizon/blob/master/rust-toolchain.toml) |
| MSVC Build Tools | Visual Studio Build Tools or Community with the "Desktop development with C++" workload: MSVC x64, the Windows SDK and CMake. CMake is required for the default SDL3 source build; `build-windows-ui.ps1` finds the installation with `vswhere` and loads `vcvars64`. | [build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) "Required tools" |
| SDL3 (vendored) | The `vendor/SDL` submodule and the crate forks `vendor/sdl3-src-fork` and `vendor/sdl3-fork`, wired through `[patch.crates-io]` in `game-client/Cargo.toml`. The default `sdl-from-source` feature builds SDL3 from this source with CMake. | [build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) "`max_app` features"; [vendor/README.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/vendor/README.md) |
| vcpkg (optional) | `sdl3:x64-windows` only for the vcpkg route (`--features sdl-vcpkg` and `build-windows-ui.ps1`). The default local build and `release-ui.bat` need no vcpkg. | [build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) "Required tools" |
| NSIS | NSIS 3.x (`makensis.exe`) and PowerShell 5.1+ only for the Windows installer. | [installer/README.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/installer/README.md) "The build" |
| Licensed original data | The player's own licensed M.A.X. data: `MAX.RES`, `COLOR.PAL`, `*.WRL`, `*.SPW` and saves under `origins/max-original/`. The original files are never part of the repository or the package; the client also needs the project's `PATCHES.RES` (resolved from `assets/` or `origins/max-cpp-port/assets/`). Required to run. | [build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) "Game data"; [installer/README.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/installer/README.md) |
| Python 3 | The local CI locks and the JUnit-to-HTML report in `ci.sh`; not needed to compile or run the client. Node.js is not used by the build. | [ci.sh](https://github.com/MonadTeq/max-beyond-horizon/blob/master/cicd/ci.sh); [ci.yml](https://github.com/MonadTeq/max-beyond-horizon/blob/master/.github/workflows/ci.yml) |
| Git; Docker | Git with submodule support for the checkout. Docker with Linux containers only for the full local gate; the native Windows builds do not need it. | [build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) "Required tools" |

The versions pinned or vendored in this checkout:

```text
rustc / cargo (rust-toolchain.toml channel)   1.94.0
rust-toolchain.toml components                rustfmt, clippy
SDL source (vendor/SDL submodule)             3.5.0
sdl3-src fork (package)                       3.4.20  (crate version for sdl3-sys; SOURCE_DIR → vendor/SDL)
sdl3 fork (package)                           0.22.1  (upstream version; local HD patches, FORK.md)
```

The `sdl3-src` package version is the crate version, not the SDL release: the
compiled source is the `vendor/SDL` submodule (`vendor/README.md` "Version
divergence"). `cargo-nextest` is installed separately (section 5).

## 2. Clone the repository and the submodules

Clone with the submodules in one pass (the command from the quick start):

```powershell
git clone --recurse-submodules https://github.com/MonadTeq/max-beyond-horizon.git
cd max-beyond-horizon
```

An existing clone is brought to the same state with:

```powershell
git submodule update --init --recursive
```

The submodules are `vendor/SDL` (the SDL3 source), `origins/max-cpp-port` (the
Klei Oracle, read-only) and `wiki`. The oracles are never modified
([hard-requirements.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/hard-requirements.md) HR-3.1); the client and the installer stage read the C++ oracle's shared assets, and nothing is written there.

## 3. Debug build and the first run

Build the default client (a window, SDL3 from source, sound). Run the commands
from the Visual Studio Developer PowerShell, where `cmake` and `cl.exe` are on
`PATH`; in a regular PowerShell, add the CMake directory with `vswhere` first as
shown in [build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) "Running". The first build compiles the vendored SDL3 through CMake; later builds reuse the cache.

```powershell
cd game-client
cargo build -p max_app
```

The debug binary is `game-client\target\debug\maxgame.exe`, with `SDL3.dll` next to it. Start it with the data directory pinned:

```powershell
cargo run -p max_app -- --data-dir ..\origins\max-original
```

or, from the repository root with the already built binary:

```powershell
game-client\target\debug\maxgame.exe --data-dir origins\max-original
```

Without flags the client opens the game window (`--ui` is a compatible alias).
`--data-dir` names the read-only original data; the player data (saves,
missions, `preferences.ini`) follows the detected install folder or the working
folder — add `--user-dir` to pin it. In the debug build on Windows the main
thread stack is raised to 8 MiB by `game-client/.cargo/config.toml`
(`/STACK:8388608`); the default 1 MiB stack does not fit loading a V70 save
(`--demo`/`--new-game` would fail with "has overflowed its stack"). Release
builds and Linux have not needed this.

For a headless run (no window, no sound), from `game-client`:

```powershell
cargo run -p max_app --no-default-features -- --demo ..\origins\max-original\SAVE1.CAM --turns 5
```

## 4. Release build (release-ui.bat)

Run the local Windows release build from the repository root:

```powershell
cicd\scripts\release-ui.bat
```

The script resolves `cargo` from `%USERPROFILE%\.cargo\bin\cargo.exe` (falling back to `cargo` on `PATH`) and runs:

```powershell
cargo build --release --manifest-path game-client\Cargo.toml -p max_app --features tls
```

The manifest defaults (`sdl-from-source` and `sound`) stay enabled; the script
adds `tls` (HTTPS for the LLM provider). SDL3 is built from the vendored source
through CMake, so the same MSVC and CMake prerequisites apply. The result is
`game-client\target\release\maxgame.exe` with `SDL3.dll` next to it:

```powershell
game-client\target\release\maxgame.exe --data-dir origins\max-original
```

The script stops at the bare executable and does not package. The release
pipeline uses `cicd\scripts\build-windows-ui.ps1` instead — a packaged UI
artifact with `sdl-vcpkg,sound,tls` and SDL3 from vcpkg, under `bin\release\`.
The NSIS stage consumes the `game-client\target\release` binary and DLL by
default, which is what `release-ui.bat` produces (section 6).

## 5. Tests, golden frames and the local gate

`cargo nextest` is the standard test runner; `cargo test` is kept for doctests,
which nextest does not run. Install nextest once:

```powershell
cargo install cargo-nextest --locked
```

Then, from `game-client`:

```powershell
cargo nextest run --profile ci
cargo test --doc
```

The `ci` profile is defined in `game-client/.config/nextest.toml`: it selects
the PR-fast lane, sets retries and writes a JUnit XML report. CI also runs
`cargo fmt --check` and the blocking clippy gate, and compiles the `sound` and
headless feature lanes; the exact commands are in
[ci.yml](https://github.com/MonadTeq/max-beyond-horizon/blob/master/.github/workflows/ci.yml), and the gates are
[hard-requirements.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/hard-requirements.md) HR-4.1–HR-4.2. The full local gate is one command, run
from the repository root:

```powershell
bash cicd/ci.sh
```

It requires Docker with Linux containers and runs the locks, `cargo check` plus
nextest, the QA scenarios, the golden checks, the soak and the SDF field bank.
It is a local convenience, not a substitute for CI (the stages are in the
script). The canonical command is `bash cicd/ci.sh`; older notes write
`bash ci.sh`, which is not a file in this checkout.

A targeted QA run without Docker, from `game-client`; the driver runs in-process and needs no window, so it is built `--no-default-features`:

```powershell
cargo run -q -p max_app --no-default-features --example qa_run -- ../qa/scripts/visual-screens.qa ../qa/out/visual-screens
cargo run -q -p max_app --no-default-features --example qa_golden_check -- ../qa/out/visual-screens ../qa/golden
```

Golden frames are committed references; re-pin them only deliberately, through
the triage in [qa/plans/golden-triage.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/qa/plans/golden-triage.md) and with the oracle checked
([hard-requirements.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/hard-requirements.md) HR-3.2). The scenario bank, the runners and the golden rules are
documented in [qa/README.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/qa/README.md) and [[QA and CI|Dev-QA-and-CI]].

## 6. Windows installer (NSIS)

The installer builds from the release binary and the project assets. With `release-ui.bat` already run, from the repository root:

```powershell
powershell -ExecutionPolicy Bypass -File installer\scripts\build-installer.ps1
```

The script stages the payload (by default from `game-client\target\release`)
and invokes `makensis`. NSIS 3.x is required (`C:\Program Files (x86)\NSIS\makensis.exe`
by default, or pass `-Makensis <path>`) together with PowerShell 5.1+. Staging
copies `maxgame.exe` as `game.exe`, `SDL3.dll`, `PATCHES.RES`, `maxint.json`,
`play.cmd`, `settings.jsonc` and the documentation, verifies `PATCHES.RES` and
`maxint.json` against [installer/data-inventory.json](https://github.com/MonadTeq/max-beyond-horizon/blob/master/installer/data-inventory.json) (size and SHA-256), and
refuses a `data/` or `remaster/` folder. The result is
`installer/dist/MAXGAME-<version>-setup.exe` plus `build-info.json`; staging
lives under `.tmp/` (outside git). Add `-SkipStage` to rebuild the installer from
an unchanged staging directory.

The Windows package carries the client and the project's own assets only: the
original game data and the HD remaster are not packaged. The installer places
the game in a subfolder of the player's original M.A.X. folder, and the client
reads the original in place; the folder page refuses a parent without
`MAX.RES`. The release pipeline builds the UI client with `build-windows-ui.ps1`
(vcpkg SDL3) and stages `bin\target\release` explicitly; the local
`release-ui.bat` path uses the stage default. The wizard and the installer
layout are described in [installer/README.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/installer/README.md); the G3 gate runs with:

```powershell
powershell -ExecutionPolicy Bypass -File installer\scripts\test-g3.ps1
```

## 7. Features and artifacts

The `max_app` feature set decides the artifact ([build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) "`max_app` features"):

| Feature | Effect |
|---|---|
| `sdl-from-source` | SDL3 window built from the vendored source via CMake; default |
| `sound` | audio (rodio/cpal); default |
| `sdl-vcpkg` | SDL3 from vcpkg, use with `--no-default-features`; required by `build-windows-ui.ps1` |
| `tls` | HTTPS for the LLM provider; added by `release-ui.bat` |
| `--no-default-features` | headless client (no window, no sound) — the console client build and the QA driver |

The `[features]` block in `game-client/crates/max_app/Cargo.toml` is the
executable source for the defaults: `default = ["sdl-from-source", "sound"]`.
The narrative feature table in [build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) records only `sdl-from-source` as
default; the manifest is what Cargo applies, and the commands on this page follow
it. Explicit features are combined with the defaults unless
`--no-default-features` is passed, so the vcpkg and headless routes state it.

Other artifact entry points are in [build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) §Build: the console client build
(`cicd\scripts\build-windows-console.ps1`), the packaged UI build
(`cicd\scripts\build-windows-ui.ps1`), the Linux build (`release.sh`) and the
installers ([installer/README.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/installer/README.md)). The delivery pipeline is
[[Release engineering|Dev-Release]].

## FAQ

**Which script should I use for a local Windows release?**
`cicd\scripts\release-ui.bat` produces the bare release executable that the
installer stage reads by default; the release pipeline uses
`build-windows-ui.ps1` for the packaged artifact
([installer/README.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/installer/README.md) "The build").

**Where do the original data files come from?**
From the player's own licensed M.A.X. installation; the repository and the
installer do not ship them ([build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) "Game data";
[installer/README.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/installer/README.md)).

## See also

- [[Quick start|Start-Quick-Start]] — the 30-minute path from a clone to a running client.
- [[QA and CI|Dev-QA-and-CI]] — the test channels, the runner and the golden triage.
- [[Release engineering|Dev-Release]] — the pipeline that consumes the builds.
- [[Repository map|Start-Repo-Map]] — where the build scripts live.
- [[Contributing|Dev-Contributing]] — the rules and the pre-commit checklist.
