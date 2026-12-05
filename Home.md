# M.A.X. : Beyond Rust Horizon — Wiki

The documentation of the **M.A.X. : Beyond Rust Horizon** (BRH) project: a remake of M.A.X.
(Interplay, 1996) in Rust with a deterministic 1:1 simulation, the dedicated
Horizon server and an HD remaster as the presentation layer.

The current state — **a deep pre-alpha `0.1.28a`**. The canonical sources —
the `max-brh-docs/` repository, `AGENTS.md`, `CHANGELOG.md`; the Wiki retells and
links them, but does not replace them.

## The Developer Almanac

A coherent reference for entering the project: the architecture, determinism, tests,
the remaster, the AI and the release.

* [[The Developer Almanac|Developer-Almanac]] — the main page: the table of contents and
  the "enter the project in 30 minutes" guide (the repository structure, the build and the run,
  the minimum rules, where what lies).
* [[Architecture|Almanac-Architecture]] — the `max_core`/`max_app`/`max_net`/
  `max_render`/`max_assets`/`max_drivers`/`max_ai_llm` layers, the server and the tools;
  `GameUniverse`, orders, the network; the presentation vs the simulation.
* [[Determinism|Almanac-Determinism]] — the snapshot/CRC/replay, the re-pin rules,
  what cannot be changed without a re-pin, the oracles and the Interplay → Klei priority.
* [[Testing|Almanac-Testing]] — unit/integration/golden, `ci.sh`, `qa_run`,
  `host-smoke`, the golden triage, the backlog.
* [[Remaster and art|Almanac-ArtRemaster]] — the R0–R7 phases, the art bank
  (extract/quantize/check/seams/stability/freeze/encode), the HD bank, the hybrid UI,
  the "presentation only" rule.
* [[AI and LLM|Almanac-AI]] — `SlotDriver`/`PlayerDriver`/`PlayerView` (FoW),
  `AiVisibleEvent`, `max_drivers`/`max_ai_llm`, the DeepSeek Flash LLM player,
  plugging your own model, the fallback ladder.
* [[Release|Almanac-Release]] — the versions (`0.1.28a`), the build (`release-ui.bat`),
  NSIS/Linux/AppImage, GPL-3.0 and Apache-2.0, the git rules.

## Reference pages

* [[Hotkeys|Hotkeys]] — the full list of the original's keyboard commands and
  the status of their restoration in the port.
