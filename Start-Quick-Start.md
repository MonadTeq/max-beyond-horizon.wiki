# Quick start

The 30-minute path for a new contributor on Windows: clone the repository,
put the original game data in place, build the client, open a window and run
the first green check. The page covers the single-player and hot-seat start
only; the network path, the installer distributions and the headless QA
modes have their own canon documents and are linked from below.

**Canon:** [build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) — the build, run and game-data instructions;
[README.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/README.md) — the entry commands;
[PLAN.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/PLAN.md) §1 — the project state.

## 1. The 30-minute path

One pass through the sequence below gives a working client. The commands are
mirrored from the canon; where a step behaves differently, the canon wins.

<!-- mirror: cicd/scripts/release-ui.bat; docs/development/build.md §Game data §Running §Headless modes; README.md §Build -->

```sh
# 1. Clone (the wiki and the SDL vendor submodules come with it):
git clone --recurse-submodules https://github.com/MonadTeq/max-beyond-horizon.git
cd max-beyond-horizon

# 2. Original data (not in the repository):
#    origins/max-original/ — MAX.RES, COLOR.PAL, *.WRL, *.SPW, saves
#    assets/PATCHES.RES

# 3. Build (Windows, from the repository root):
cicd\scripts\release-ui.bat
#    output: game-client\target\release\maxgame.exe

# 4. Run (the window; the data path is explicit):
game-client\target\release\maxgame.exe --data-dir origins\max-original

# 5. The first green check (headless, from game-client/):
cargo run -p max_app --no-default-features -- --demo ../origins/max-original/SAVE1.CAM --turns 5
```

Mirrored commands: `cicd/scripts/release-ui.bat` (the script itself) and
[build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) §Game data, §Running and §Headless modes; the canon wins.

## 2. The first session

The window opens on the main menu. **New Game** starts a single-player match
against the AI: Options → Planet → Players → the mobilization screen → the
landing point. **Multiplayer Game → Hot Seat Game** starts a match for two to
four people on one PC. The full sequence, the controls and the save slots are
described in [build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) §Running and §Saves.

The first green check does not need a window: the `--demo` command from the
path above replays `SAVE1.CAM` headlessly, prints the turn digest and exits.
The expected output and the QA entry points are fixed in
[build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) §Headless modes and
[qa/README.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/qa/README.md).

## 3. Beyond 30 minutes

- The toolchain requirements (Rust, MSVC, CMake, vcpkg) are listed in
  [build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) §Required tools; the pinned versions live in `rust-toolchain.toml`.
- The installer distributions (the Windows NSIS installer, the Linux
  archives and the AppImage) are the release path —
  [distro-installers.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/distro-installers.md).
- The network mode: the current availability and the host-mode plan are fixed
  in [PLAN.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/PLAN.md) §2.
- A step that fails: the known defects and the report procedure are in the
  [QA backlog](https://github.com/MonadTeq/max-beyond-horizon/blob/master/qa/plans/qa-backlog.md).

## FAQ

**Do I need the original game files?**
Yes — the data is not part of the repository; the required files are listed
in [build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) §Game data.

**Why does the build need CMake and a C compiler?**
The default window feature builds SDL3 from the vendored sources through
CMake — [build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md), the `max_app` features section.

**Which build script is the right one?**
`cicd\scripts\release-ui.bat` for a local release build; the artifact builds
for the release pipeline are listed in
[build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) §Build.

**Where do saves land?**
Next to the data — the `MAX.RES` directory (`origins/max-original/`) by
default; the path is configurable —
[build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) §Saves.

**How do I play with a second human on one PC?**
Through **Multiplayer Game → Hot Seat Game**; a local match needs no server —
[build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) §Running.

## See also

- [[Repository map|Start-Repo-Map]] — what each top-level directory is.
- [[Player hub|Player-Hub]] — the planned player reading order.
- [[Developer hub|Dev-Hub]] — the developer reading paths.
- [[Home]] — the project overview and the Snapshot.
