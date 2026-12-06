# Build and toolchain

For developers and the release engineer: the toolchain, the crate features,
the build matrix and the local CI gate. Commands and exact versions stay in
the canon; this page routes to them.

**Canon:** [build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) — the build, run and tooling commands;
[distro-installers.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/distro-installers.md) — the distribution builds;
[conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §0.3 — the "CI is the only judge" rule;
[rust-toolchain.toml](https://github.com/MonadTeq/max-beyond-horizon/blob/master/rust-toolchain.toml) — the pinned toolchain;
[ci.sh](https://github.com/MonadTeq/max-beyond-horizon/blob/master/cicd/ci.sh) — the local gate.

## 1. Toolchain and features

The Rust toolchain is pinned by `rust-toolchain.toml`; Windows builds are
native MSVC (no Docker, no mingw)
([build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) "Required tools"). The `max_app` features decide the
artifact shape: the feature set, the combination rules and which feature
yields which artifact are fixed in
[build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) "`max_app` features".

## 2. The build matrix

| Artifact | Canon section |
|---|---|
| Game build (window, sound) | [build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) "Windows game build" |
| Console client build (headless) | [build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) "Windows console client build" |
| Linux build and archive | [build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) "Linux build + archive" |
| C++ headless (the arbiter) | [build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) "C++ headless" |

The build terms (game build, console client build, native MSVC build,
binary) are fixed in
[glossary.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/glossary.md) §3. The original data is required to run; the
data-path flags are fixed in
[build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) "Game data".

## 3. The local gate

`ci.sh` runs the full local gate in Docker; the stage list is fixed in the
script. CI (`ci.yml`) is the only judge; `ci.sh` is a local convenience, not
a substitute
([conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §0.3). The quick native iteration checks are in
[agent-programmer.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/agent-programmer.md) §4.

The C++ reference vectors repeat the oracle formulas and are compared
bit-for-bit by the Rust tests
([build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) "C++ vectors").

## 4. Distribution builds

The installers and distributions are the release pipeline's job: the portable
layout, the NSIS installer, the Linux tar.xz and the AppImage are specified
in [distro-installers.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/distro-installers.md); the pipeline itself is the
topic of [[Release engineering|Dev-Release]].

## FAQ

**How do I build the windowed client?**
The commands are in
[build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) §Build; the ready Windows artifact comes
from the standard build script ("Windows game build").

**What is the fastest logic check?**
The native no-default-features checks are in
[agent-programmer.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/agent-programmer.md) §4.

**Which feature builds the headless client?**
The headless feature set is fixed in
[build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) "`max_app` features".

**Who judges a change: `ci.sh` or CI?**
CI is the only judge; `ci.sh` is a local convenience
([conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §0.3).

## See also

- [[Release engineering|Dev-Release]] — the pipeline that consumes the builds.
- [[QA and CI|Dev-QA-and-CI]] — the test channels the gate runs.
- [[Quick start|Start-Quick-Start]] — the first build from a clone.
- [[Repository map|Start-Repo-Map]] — where the build scripts live.
