# The Developer Almanac

A coherent reference on the **M.A.X. : Beyond Rust Horizon** (BRH) project: what it is,
how it is built, where what lies, how to build and verify it, which rules cannot
be broken. Targeted at a new developer entering the project from scratch.

The Almanac is assembled from the repository's canonical documents. Every statement has
a source; if a fact is absent from the sources or contradictory, it is marked
"to clarify". The pages do not replace the canonical documents, but serve as navigation through
them and as a brief digest.

## 1. What this project is

**M.A.X. : Beyond Rust Horizon** — a remake of the game M.A.X. (Mechanized Assault &
Exploration, Interplay, 1996), rewritten in Rust. The project reproduces
the original's mechanics and visuals **1:1**, adds an HD remaster as the presentation layer
and its own network infrastructure (**Horizon** + a headless arbiter).

The state: **a deep pre-alpha, version `0.1.28a`** (the Cargo version
`0.1.28-alpha`, the displayed one — `0.1.28a`). The modes and the mechanics are implemented and
covered by tests, but by the manual testing the game is still raw. Do not bump the version
until the owner decides (until `1.0`).

The project's three goals (`PLAN.md` §2):

1. A playable Rust client with a full deterministic 1:1 simulation
   (single-player, hot-seat, the network).
2. The network game: the dedicated server (Horizon + the headless arbiter) works; the
   host mode (P2P) is a separate track.
3. The absolute preservation of the original's visuals and mechanics plus the separate fixing
   of the known Interplay bugs.

The project's key feature — **two immutable oracles**:

| Oracle | Directories | Role |
|---|---|---|
| **The Interplay Oracle** | `max-original/`, `max-original-dasm/` | the primary source of truth about the game's behavior |
| **The Klei Oracle** | `max-cpp-port/`, `max-cpp-port-docs/` | a secondary reference: structures, names, logic; contains "own inventions" |

The priority on a mismatch: **the Interplay Oracle → the Klei Oracle → the human**.
The oracles are read-only; modifying them is forbidden.

## 2. Entering the project in 30 minutes

| Time | What to do | The result |
|---|---|---|
| 0–5 min | Read this section and §1 | the goals, the version, the oracles are clear |
| 5–15 min | Read the repository tree (§3) and the minimum rules (§5) | it is known where the code is, where the data is, where the documents are |
| 15–25 min | Build the client and open the window (§4) | a working build and the first launch |
| 25–30 min | Open `PLAN.md`, pick a zone and an Almanac page by the role (§8) | the next step is clear |

### 2.1. The tools

| Tool | The version/note |
|---|---|
| Rust (rustup) | 1.94.0 |
| MSVC (VS Build Tools 2022+/VS 2026), the Windows SDK, CMake | the Windows SDL3 source build |
| Docker Desktop | the Linux builds, CI, the server |
| Python 3 | the utilities and checks |
| Git | the repository and the submodules |

`vcpkg` with `sdl3:x64-windows` is needed only for the separate scenario of building a
Windows artifact without the CMake SDL3 build.

### 2.2. The game data

The original data is needed: `max-original/` (`MAX.RES`, `COLOR.PAL`, the `.WRL`
maps, the `.SPW` sounds, the saves) and `PATCHES.RES` (the mission data and `SC_UNITS`; in
the repository it lies in `max-cpp-port/assets/`). The paths are set by the
`--data-dir`/`--assets-dir` flags, by default they are searched from the repository root.

### 2.3. The first launch

```sh
cd max-brh
cargo run -p max_app
```

The default build includes the SDL3 window, which is built from source through
CMake (`default = ["sdl-from-source"]`). On Windows it is more convenient to launch from
the Developer PowerShell, where `cl.exe` and `cmake` are already in the `PATH`.

The expected result: the game window, the main menu, **New Game** and
**Multiplayer Game → Hot Seat Game** are available. The controls and the hotkeys —
[[Hotkeys|Hotkeys]].

### 2.4. The first check

```sh
# a quick core run
cd max-brh
cargo nextest run -p max_core

# the full local CI in Docker (tests, QA scenarios, golden, soak)
bash max-brh-cicd/ci.sh
```

`ci.sh` is the single source of truth for the client tests; `cargo test`
is used only for the doctests.

## 3. The repository structure

| Path | What it is | The status |
|---|---|---|
| `max-brh/` | the game client: a Rust workspace (`max_types`, `max_core`, `max_net`, `max_assets`, `max_render`, `max_drivers`, `max_ai_llm`, `max_app`) | our code |
| `max-brh-server/` | the **Horizon** dedicated server (Rust) | our code |
| `max-brh-docs/` | the project documentation: the plan, the glossary, the architecture, the development, the analysis | documentation |
| `max-brh-qa/` | QA: the plans, the test cases, the `.qa` scenarios, the golden frames, the drivers | QA |
| `max-brh-qa-tools/` | the utilities: `art-bank`, `remaster-encode`, `max-resources-viewer`, `max-resources-exporter`, `r0-measure` | tools |
| `max-brh-assets/` | the exported original resources; `hd/` — the remaster art bank | data/art |
| `max-brh-cicd/` | `ci.sh` and the build, smoke, QA scripts | CI/CD |
| `max-brh-installer/` | the NSIS installer and the Linux distributions | release |
| `max-brh-vendor/` | the SDL3 vendoring (the `SDL` submodule, the `sdl3`/`sdl3-src` forks) | vendor |
| `max-cpp-port/`, `max-cpp-port-docs/` | **the Klei Oracle** | read-only |
| `max-original/`, `max-original-dasm/` | **the Interplay Oracle** | read-only |
| `max-unity-client/` | a third-party artifact, not our code | outside the project |
| `build/`, `bin/`, `target/` | the local artifacts, logs, scripts; `build/release-ui.bat` — the only tracked file in `build/` | outside git (except `build/release-ui.bat`) |

The local helper script `build/release-ui.bat` builds the release client
with the `tls` feature (SDL3 from source + sound + HTTPS) into
`max-brh\target\release\max-brh.exe`.

## 4. The build and the launch (briefly)

### 4.1. The game build (a window)

```sh
cd max-brh
cargo run -p max_app                      # GUI, SDL3 from source
cargo run -p max_app --features sound     # + sound
```

### 4.2. The standard Windows artifacts

```powershell
powershell -ExecutionPolicy Bypass -File max-brh-cicd\scripts\build-windows-ui.ps1
# bin\release\max_app-0.1.28-alpha-windows-x86_64-ui\max-brh.exe (+ SDL3.dll)

powershell -ExecutionPolicy Bypass -File max-brh-cicd\scripts\build-windows-console.ps1
# bin\release\max_app-0.1.28-alpha-windows-x86_64\max-brh.exe (the console client build)
```

### 4.3. The headless modes

```sh
cd max-brh
cargo run -p max_app --no-default-features -- --demo ../max-original/SAVE1.CAM --turns 5
cargo run -p max_app --no-default-features -- --new-game --world 12 --seed 42 --out frame.ppm
```

`--demo`, `--new-game`, `--connect` — the console client build's modes. The term
`headless` in the project applies only to the server context.

### 4.4. The server and the network

```sh
docker compose up -d --build          # Horizon
bash max-brh-cicd/scripts/live-smoke.sh 10   # 2 clients × 10 turns
```

### 4.5. The version

The single version source is the `max-brh/Cargo.toml` workspace (`0.1.28-alpha`).
The displayed version is `max_app::version::DISPLAY_VERSION` (`0.1.28a`). When
preparing a release, the versions are synchronized with `CHANGELOG.md` and
`max-brh-installer/scripts/build-installer.ps1`.

## 5. The minimum rules

1. **The oracles are not modified.** `max-cpp-port/`, `max-original/`,
   `max-original-dasm/` — read-only.
2. **Do not invent.** When unsure — stop and ask; in
   the documentation write "to clarify", do not imagine the behavior.
3. **The truth priority:** the Interplay Oracle → the Klei Oracle → the human.
4. **Goals are not closed without the owner's explicit confirmation.** Automated
   runs are a necessary but not sufficient condition.
5. **Code and script comments — English only.** The `*.md` documentation —
   English, strictly UTF-8 without BOM (the owner decision 2026-12-05). The CI
   lock `check_comments_language.py` guards it.
6. **Tests — by type:** unit — `#[cfg(test)]` in `src/`; integration — in
   `tests/`; golden/CRC — in `max-brh-qa/`. No tests other than
   unit ones in the business-logic files.
7. **The layers are one-directional:** UI (`max_app`, `max_render`) → Application
   (`max_core`) → Infrastructure (`max_net`, `max_assets`); the reverse dependencies
   are forbidden. `max_core` knows nothing about the render, the network, the time, the threads and the files.
8. **Determinism matters more than convenience.** Everything that goes into the snapshot/CRC changes
   only deliberately and with a benchmark re-pin (see [[Determinism|Almanac-Determinism]]).
9. **The remaster is presentation only.** The HD layer does not import or mutate
   `max_core`; `PixelPerfect` (`S=1`) stays byte-for-byte.
10. **The visual checks — on the real in-game UI** (in a game), not on the
    splash screen or the main menu.

## 6. Where what lies

| The question | The canonical document | The Almanac page |
|---|---|---|
| What to do and in what order | `max-brh-docs/PLAN.md` | this page |
| The terms and names | `max-brh-docs/glossary.md` | all pages |
| The layers, crates, the network, `GameUniverse` | `max-brh-docs/architecture/` | `Almanac-Architecture` |
| The snapshot, CRC, replay, the re-pin | `max-brh-docs/analysis/ai-port-status.md` | `Almanac-Determinism` |
| Where and how to write the tests | `max-brh-docs/development/test-organization.md` | `Almanac-Testing` |
| The remaster and the art bank | `max-brh-docs/development/remaster-hd.md`, `hd-art-production.md` | `Almanac-ArtRemaster` |
| The AI, the drivers, LLM | `max-brh-docs/architecture/ai-plugin-design.md` | `Almanac-AI` |
| The build, the installers, the versions | `max-brh-docs/development/distro-installers.md`, `release-checklist.md` | `Almanac-Release` |
| The agent and role rules | `AGENTS.md` | this page |

The page links: [[Architecture|Almanac-Architecture]],
[[Determinism|Almanac-Determinism]], [[Testing|Almanac-Testing]],
[[Remaster and art|Almanac-ArtRemaster]], [[AI and LLM|Almanac-AI]],
[[Release|Almanac-Release]].

## 7. The Almanac table of contents

- **Developer-Almanac** (this page) — entering the project, the repository structure,
  the build, the minimum rules.
- [[Architecture|Almanac-Architecture]] — the layers and crates, `GameUniverse`, the orders,
  the network, the presentation vs the simulation, the server and the tools.
- [[Determinism|Almanac-Determinism]] — the snapshot/CRC/replay, the re-pin rules,
  what cannot be changed, the oracles.
- [[Testing|Almanac-Testing]] — unit/integration/golden, `ci.sh`, `qa_run`,
  `host-smoke`, the golden triage, the backlog.
- [[Remaster and art|Almanac-ArtRemaster]] — R0–R7, the art bank, the HD bank, the hybrid
  UI, the "presentation only" rule.
- [[AI and LLM|Almanac-AI]] — `SlotDriver`/`PlayerDriver`/`PlayerView`,
  `max_drivers`/`max_ai_llm`, the DeepSeek Flash LLM player, the fallback.
- [[Release|Almanac-Release]] — the versions, the `release.yml` pipeline,
  NSIS/Linux/AppImage, the licenses, the git rules.

## 8. How to read the Almanac by the role

| Role | The mandatory pages | Additionally |
|---|---|---|
| Developer | Architecture, Determinism, Testing | Release (for the artifacts) |
| Architect | Architecture, Determinism | AI (the driver boundaries) |
| Analyst | Determinism, Architecture | Remaster (the 1:1 visuals) |
| QA | Testing, Determinism | Release (the gates) |
| Release Engineer | Release, Testing | Architecture (the artifacts) |
| Technical Writer | all the pages | the canonical documents by the links |
| Owner | this page, Release | the rest as needed |

## 9. The status and the limitations

- The project is a **pre-alpha `0.1.28a`**; "implemented" in the documents means the presence
  of the functionality, not a closed goal.
- The host mode (P2P): the transport, the lobby, the migration and the quorum are described as H1–H5 with
  a native `host-smoke`; the `Host/Join Network Game` UI path is deferred. `PLAN.md` §2
  meanwhile still lists the goal 2 as unimplemented — a document discrepancy
  **to clarify** with the coordinator.
- The LLM path is implemented in the crates, but the in-menu LLM-model selection UI path is listed as
  deferred in the project; the `settings.jsonc` template already describes the
  `builtin → plugin → llm.<model>` cycle — the actual state **to clarify**.
- The known pre-existing divergences (the golden drift, the
  `asset_inventory` manifest) are not a regression of the current task; the way to handle them
  is in [[Testing|Almanac-Testing]].

## Sources

- `max-brh-docs/PLAN.md` — the goals, the status, the roadmap, the backlog.
- `max-brh-docs/glossary.md` — the terms, the oracles, the `max-brh` prefix.
- `max-brh-docs/style-guide.md` — the documentation style.
- `max-brh-docs/development/build.md` — the tools, the build, the launch, the features, the stack.
- `max-brh-docs/development/test-organization.md` — the test placement.
- `max-brh-docs/development/rust-programming-rules.md` — the rules 1–8 (the layers, the oracles).
- `AGENTS.md` — the agent roles and the general rules.
- `CHANGELOG.md` — the `[0.1.28a]` section and the `[Unreleased]` entries.
- `settings.jsonc` — the presentation and the LLM section.
- `.gitmodules` — the submodules, incl. `max-brh-wiki`.
