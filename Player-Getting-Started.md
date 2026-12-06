# Getting started

For a player with a build and no repository: obtain the game, put the
original game data in place, start the first match and find the saves. The
release distributions and the build from source are two paths; the canon
distinguishes them and this page routes to both.

**Canon:** [README.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/README.md) §Run — how to play;
[distro-installers.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/distro-installers.md) — the installer distributions;
[build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) — the build, the game data and the saves;
[PLAN.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/PLAN.md) §1 — the project state.

## 1. Getting the game

A ready build arrives as a release distribution: the portable layout, the
Windows installer and the Linux archives are specified in
[distro-installers.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/distro-installers.md) Part B and Part D. Building from source is
the contributor path: the toolchain requirements and the build commands are
in [build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) §Build, and the 30-minute walkthrough is
[[Quick start|Start-Quick-Start]].

## 2. The original data

The game plays the original resources, which are not in the repository: the
required files and the data-directory flags are fixed in
[build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) §Game data.

## 3. The first match

The window opens on the main menu. **New Game** starts a single-player match
against the AI; **Multiplayer Game → Hot Seat Game** starts a match for
several people on one PC. The menu sequence, the mobilization and the landing
point are described in
[README.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/README.md) §Run and
[build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) §Running; the modes are compared in
[[Game modes|Player-Game-Modes]].

## 4. Saves

The save/load window, the slots and the file extensions, the autosave slot
and the save directory are fixed in
[build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) §Saves; the save/load keys are catalogued in
[control-reference.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/control-reference.md) §1.1.

## 5. The task routes

| I want to ... | Read ... |
|---|---|
| Install a ready build | [distro-installers.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/distro-installers.md) Part B and Part D |
| Build from source | [build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) §Build and [[Quick start|Start-Quick-Start]] |
| Place the original data | [build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) §Game data |
| Start the first match | [README.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/README.md) §Run |
| Find and manage saves | [build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) §Saves |
| Learn the keys before playing | [[Controls and hotkeys|Player-Controls]] |

## 6. The canon behind the sections

| Section | Canon | Where |
|---|---|---|
| Getting the game | [distro-installers.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/distro-installers.md) | Part B, Part D |
| The original data | [build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) | §Game data |
| The first match | [README.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/README.md) and [build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) | §Run, §Running |
| Saves | [build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) and [control-reference.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/control-reference.md) | §Saves, §1.1 |

## FAQ

**Do I need the original game files?**
Yes — the data is not in the repository; the required files are listed in
[build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) §Game data.

**Which platform is supported?**
The Windows and Linux distributions are specified in
[distro-installers.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/distro-installers.md) Part B and Part D.

**Which keys save the game?**
The save/load keys are catalogued in
[control-reference.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/control-reference.md) §1.1.

**Where do saves land?**
The save directory rule is fixed in
[build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) §Saves.

**Is the game complete?**
The state is fixed in
[PLAN.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/PLAN.md) §1; versions and statuses appear on the wiki only inside the
Snapshot blocks of the four whitelisted pages, [[Home]] among them —
[wiki-design.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/wiki-design.md) §3.5.

**Where is the save/load window specified?**
The window and its behavior are documented in
[save-load.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/save-load.md) and its keys in
[control-reference.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/control-reference.md) §1.1.

## See also

- [[Quick start|Start-Quick-Start]] — the same path for a contributor with the repository.
- [[Game modes|Player-Game-Modes]] — what to start after the installation.
- [[Troubleshooting|Player-Troubleshooting]] — when a step fails.
- [[Interface|Player-Interface]] — the screens the first match goes through.
