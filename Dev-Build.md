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
artifact shape:

- `sdl-from-source` (default) — an SDL3 window built from the vendored
  source via CMake;
- `sdl` / `sdl-vcpkg` — a window with a system or vcpkg SDL3;
- `sound` — sound output;
- `tls` — TLS for the LLM HTTPS provider.

The full feature table and the combination rules are in
[build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) "`max_app` features".

## 2. The build matrix

| Artifact | Build | Canon section |
|---|---|---|
| Game build (window, sound) | `build-windows-ui.ps1` | [build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) "Windows game build" |
| Console client build (headless) | `build-windows-console.ps1` | [build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) "Windows console client build" |
| Linux build and archive | `release.sh` | [build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) "Linux build + archive" |
| C++ headless (the arbiter) | `build/docker-build-linux-server.sh` | [build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) "C++ headless" |

The build terms (game build, console client build, native MSVC build,
binary) are fixed in
[glossary.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/glossary.md) §3. The original data is required to run;
`--data-dir`/`--assets-dir` point at it
([build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) "Game data").

## 3. The local gate

`bash ci.sh` runs the full local gate — stages 0–4: gates → client →
QA/golden → soak — in Docker. CI (`ci.yml`) is the only judge; `ci.sh` is a
local convenience, not a substitute
([conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §0.3). Quick native iteration is
`cargo check`/`cargo test` in the three configurations
([agent-programmer.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/agent-programmer.md) §4).

The C++ reference vectors (`game-client/tools/*_vectors/`) repeat the oracle
formulas and are compared bit-for-bit by the Rust tests
([build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) "C++ vectors").

## 4. Distribution builds

The installers and distributions are the release pipeline's job: the portable
layout, the NSIS installer, the Linux tar.xz and the AppImage are specified
in [distro-installers.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/distro-installers.md); the pipeline itself is the
topic of [[Release engineering|Dev-Release]].

## FAQ

**How do I build the windowed client?**
`cargo run -p max_app` (SDL3 from source by default); the ready Windows
artifact comes from `build-windows-ui.ps1`
([build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md)).

**What is the fastest logic check?**
`cargo check --no-default-features` and `cargo test --no-default-features`
natively ([agent-programmer.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/agent-programmer.md) §4).

**Which feature builds the headless client?**
`--no-default-features` — no SDL3 and no sound at build or run time
([build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md)).

**Who judges a change: `ci.sh` or CI?**
CI is the only judge; `ci.sh` is a local convenience
([conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §0.3).

## See also

- [[Release engineering|Dev-Release]] — the pipeline that consumes the builds.
- [[QA and CI|Dev-QA-and-CI]] — the test channels the gate runs.
- [[Quick start|Start-Quick-Start]] — the first build from a clone.
- [[Repository map|Start-Repo-Map]] — where the build scripts live.
