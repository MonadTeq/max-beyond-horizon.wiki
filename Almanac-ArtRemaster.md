# Almanac: the remaster and the art bank

The remaster is a separate project track: an HD layer **on top of** the byte-for-byte 1:1 render.
The page describes the "presentation only" principle, the R0–R7 phases, the art-bank design,
the asset format, the gates and the way to work with the artist.

## 1. The main principle: HD is presentation only

The simulation (`max_core`), the network model, `snapshot_bytes`/`state_digest`/CRC and
the 1:1 golden sets do not change by a byte. The remaster is an optional texture-substitution
layer over the 1:1 render with a per-asset fallback.

- Since 2026-11-30 **the default mode is HD ×2** (`S = 2`, the `1280×960` frame).
- **The pixel-perfect `S = 1`** stays the byte-for-byte benchmark and is enabled explicitly
  (`--hd-scale 1`, `--resolution 640x480`, `display.scale = 1`).
- The HD layer does not import or mutate `max_core`.
- Any missing HD asset does not break the launch: the source picture is drawn.

## 2. Two barriers

### 2.1. The palette model

The original's sprites, tiles and interface are palette indices. The team colors
(`ColorLut`), the brightness (`BrightnessLut`) and the cycles (`ColorCycles`) are applied at
the draw time to the index. KTX2/Basis is RGBA, so a direct "baking" breaks the
recolor.

The owner's decision (2026-11-26): **an index-domain HD + a palette LUT on the GPU**.
The team slots 32–39/48–63 keep the semantics; the recolor is a LUT rewrite, not
a picture redraw. The baked variants are the fallback path. The current R4
implementation recolors on the CPU with the same LUT (`IndexPaletteLut`, 256 entries); the GPU path —
a separate phase after R7.

### 2.2. The backend

`SdlWindow::present` uses the SDL3 `Canvas` (2D, RGBA32) and does not load BC7/ASTC.
So the path is two-phase: the KTX2 → RGBA8 transcode on the CPU, then (optionally)
the raw GPU. The raw GPU backend (wgpu/glow) is a separate phase after R7.

## 3. The presentation modes

| Mode | `S` | The frame | The filtering |
|---|---|---|---|
| `PixelPerfect` | 1 | `640×480` | `Nearest`, byte-for-byte |
| `Hd` | 2 or 4 | `640·S × 480·S` | the tiles — nearest, the final blit — `PixelArt` |

`×3`/`×8` are rejected at the argument parse: there is no asset tag for them. `linear`
is excluded as a global filter (the owner decision 2026-11-28). The UI coordinates,
the clicks, the camera and the simulation stay in `640×480`; `S` enters only at the output.

The auto mode (`adaptive-scale.md`): on a launch without the presentation switches
the largest `S ∈ {1, 2}` whose frame covers the window's content area is chosen.
`S = 4` — an explicit choice only: a `×4` CPU frame is ~67 ms (~15 fps).

## 4. The R0–R7 phases

| Phase | The contents | The state |
|---|---|---|
| **R0** | the measurements: VRAM, the HD volume, the transcoder choice, the fork decisions | done |
| **R1** | the loader and the manifest (`max_assets::remaster`) + the fallback | done |
| **R2** | the build-time `basisu` → `.ktx2` in CI (the determinism: one machine, the hash) | done |
| **R3** | the HD map tiles: the pre-baked RGBA, the cyclic 96–127 slots — an index map | done |
| **R4** | the HD unit sprites: the recolor/brightness/cycles in the index domain | done |
| **R5** | the HD UI chrome: `FRAMEPIC`, the panels, the buttons, the menus | done |
| **R6** | the HD fonts: the GNW bitmap atlas ×2/×4, no TTF | done |
| **R7** | the mode switch, the determinism, the DoD (the golden 1:1, the HD golden, soak) | done |

The R0 VRAM quotas: **105 MiB** at `S=2`, **420 MiB** at `S=4`. Measured on the full
bank: **104.3 / 401.0 MiB**.

## 5. The asset pipeline

```
the artist's sources (lossless)
   → basisu (pinned, one CI machine)
   → .ktx2 + the manifest (the content hash)
   → target/remaster/
   → the pure-Rust run-time transcoder
   → the substitution in sdl_window
   → the MAX.RES fallback
```

The bank is a **deletable cache** and a separate manifest. The `MAX.RES`/`PATCHES.RES`
oracle is untouched: the remaster substitutes the paths in its own manifest.

## 6. The asset classes and tags

The file name = the manifest tag, without a lookup table. The encoder reads the directory and
gets exactly the tags the client resolves (`max_assets::remaster`).

| Class | The tag | The payload | The transport |
|---|---|---|---|
| The map tiles | `terrain_tile_<WORLD>_<ID:03>_x<S>` | RGBA, the `.WRL` palette baked; the 96–127 slots — an index map | ETC1S |
| The ×2/×4 sprites | `unit_sprite_<RES>_<FRAME:03>_x<S>` | an index map: `R` = the index, `A` = the coverage | RGBA8 + zstd (lossless) |
| The shadows | `unit_shadow_<RES>_<FRAME:03>_x<S>` | a mask: `R` = the dim level, `A = 255` | UASTC |
| The UI chrome | `chrome_<RES>_x<S>` | RGBA, the picture palette baked, `A = 0` — the cutout | ETC1S |
| The UI slots | `ui_<SLOT>_x<S>` | an RGBA prototype of the procedural frame | ETC1S |
| The fonts | `font_<FONT>_x<S>` | a coverage atlas: `A` = "ink" | UASTC |
| The portraits (a directory) | `unit_portrait_<RES>_x<S>`, `..._f<NNN>_x<S>` | the RGBA previews, not part of the bank | not wired |

The shadow's `<RES>` is the **body** resource name, not the shadow's: the `S_TANK` bytes lie under the
`unit_shadow_TANK_000_x2` tag.

### 6.1. The tiles and the seams

The tile tag carries the planet's resource name; the tile identifiers come from its `.WRL`.
The terrain layer follows the loaded map: a V70 load (`SAVE1.CAM`)
swaps the planet, and `HdPresenter::sync_terrain` re-resolves the atlas. Otherwise
`S=2` would draw the starting planet's tiles by the mission planet's identifiers.

The water and the indicators are animated by the palette cycles: a tile whose pixels fall into
the `COLOR_CYCLES` ranges (96–127 — the water, 9–31 — the building beacons/indicators)
additionally stores an **HD-texel index map** (1 byte per texel). At
`dt = 0` (QA/golden) there is no snapshot, and the HD frame is byte-for-byte as before.

The seam lock: the outer 2 output pixels of every edge — the exact nearest of the source
edge. The raw one-by-one xBRZ tears all **65 591** neighbor pairs of the 24 maps;
`xbrz-locked` gives **0** at both scales.

### 6.2. The sprites in the index domain

A sprite's `.ktx2` carries not a picture, but an index map: `R` = the palette index
(the shadow's — the dim level), `A` = the coverage (`0` — transparency, `255` —
opacity), `G`/`B` are unused.

The UASTC 4×4 at `×2` covers four source texels and does not represent all four
indices — `R` drifts. So the sprites ship as **RGBA8 + Zstandard**
(lossless), not UASTC; the decoded `R`/`A` match the PNG bit-for-bit.
The shadows and the fonts stay on UASTC: their channels are binary and encode exactly.

The recolor is on the CPU: `palette[brightness[team[index]]]` (`IndexPaletteLut`, 256
entries), the cycling — first `rotate_palette`/`ColorCycles`, then the same LUT.
The recolored RGBA8 cache is bounded and evicts the oldest entry.

### 6.3. The chrome and the hybrid UI

All the **536** `MAX.RES` interface pictures (497 `SimpleImage`, 39 `BigImage`,
incl. `FRAMEPIC`/`PANELTOP`/`PANELBTM`) go into the bank under the
`chrome_<RES>_x<S>` tags.

Phase 5 (the owner decision 2026-12-01) splits them by the source area:

- **the large — 81** (all the `BigImage` plus the `SimpleImage` with the area ≥ 6400 px²):
  an accepted external AI ×4 render (`realesrgan-x4plus`), re-quantized into
  the picture's own palette; ×2 — its 2:1 nearest shrink;
- **the small — 455** (the buttons, fields, lists, icons, digits): the xBRZ ×2/×4 with
  the quantization into its own palette.

The rule is a pure function `art_bank::hybrid::is_large`, so `extract`,
`check` and the recipe do not diverge on what counts as large.

**In the game frame the interface is not substituted** (the owner review 2026-12-01):
the button labels in the original are baked into the picture, so a filtered upscale
of the picture = a filtered upscale of the label. In a match the interface stays the exact
`×S` nearest upscale of the 1:1 layer. The hybrid bank applies to the menu screens and
the dialogs. The gate: `in_session_interface_stays_the_exact_nearest_upscale`.

### 6.4. The fonts

The text is drawn by the bitmap GNW fonts `FONT1.FON`/`FONT2.FON`/`FONT5.FON`;
the remaster keeps them bitmap (no TTF), otherwise the
pixel look, the metrics and the `Text_TextLine` relief are lost. An HD asset is one
pre-baked RGBA8 atlas per font and scale. `A` — the coverage (the "ink" at
`A ≥ 128`), `R`/`G`/`B` are unused, so one atlas serves any
text color. The metrics scale exactly by `S`; the relief is kept by the `S`
shift. If the HD atlas is the exact nearest upscale of the source bitmap, the HD text
is byte-for-byte the `×S` upscale of the 1:1 text (the R6 golden invariant).

### 6.5. The portraits

The portraits are moved to the separate `max-brh-assets/hd/portraits/` directory and are not
part of the bank/manifest: the owner remasters them personally. The directory is an identity preview:
`<RES>/portrait.png` (the static `P_*`, 300×240) and `<RES>/frames/<NNN>.png`
(the `F_*` → `*.FLC` frames, 128×128), plus `manifest.json` and `README.md`.
The data in the original: **70** static `P_*` and **70** FLCs (1085 frames, 35 of them
animated); `P_MASTER`/`F_MASTER` are absent.

The client substitution is **not wired**: to turn it on, the tags must be added to
`max_assets::remaster` and to the menu/HUD loader, and the pictures — into `encode`.

## 7. The art bank

### 7.1. The layout

```
max-brh-assets/hd/
  sources_x2/<tag>.png      the presentation scale 2  (in git)
  sources_x4/<tag>.png      the presentation scale 4  (in .gitignore, reproducible)
  meta/recipe.json          the method, the counters, the model and the weight SHA-256
  meta/sources.sha256       the freeze list, the SHA-256 of every PNG (both multiples)
  portraits/                the separate manual-remaster directory
```

`sources_x2/` and `meta/` are committed; `sources_x4/` is restored by one
`art-bank extract --scales 4` command, which takes the mode from `recipe.json`.
**The artist edits only the PNGs, not `.ktx2`.**

### 7.2. The commands

```sh
cd max-brh-qa-tools/art-bank

cargo run --release -- extract            # the ×2 and ×4 bank, the mode from recipe.json
cargo run --release -- extract --scales 4 # only ×4 (the restore)
cargo run --release -- extract --ui-mode hybrid   # the large — AI, the small — xBRZ
cargo run --release -- preview-tiles      # the 3×3 sheets for the external AI
cargo run --release -- quantize-tiles --in … --manifest … --scales 2
cargo run --release -- seams              # the report over all the neighbor pairs
cargo run --release -- stability          # the per-frame palette stability
cargo run --release -- freeze             # accept the PNGs into the freeze list
cargo run --release -- portraits          # the portrait directory
cargo run --release -- encode --verify    # .ktx2 + the manifest, the self-check
cargo run --release -- check              # the G0/G1/G2/G2'/G3/G5 gates + reproduce ×4
```

`freeze` is the artist/AI edit **acceptance** step, not a generator: it rewrites
the list by the actual PNGs. `check` verifies both the files and the list itself
(an unfrozen source = a failure), and also re-derives the `×4` bank and compares it
with the freeze list (`reproduce ×4`).

### 7.3. The gates

| Gate | What it checks |
|---|---|
| G0 | the PNG on the disk = the accepted source (for the large — the AI ×4) |
| G1 | the coverage = the exact nearest of the source silhouette |
| G2 | the palette: the indices ⊆ the source frame's |
| G2' | the sprites' lossless transport bit-for-bit |
| G3 | the tile seams: 0 torn pairs |
| G4 | the encoder determinism (two runs byte-for-byte) |
| G5 | the VRAM quota |
| G6 | the PixelPerfect byte-for-byte |
| G7 | the owner's acceptance per the class recipe |

The bank's final run (release, Windows): **20 742 PNG / 711.7 MiB**; `encode` —
**38 424 `.ktx2` / 936.3 MiB**, the 16.1 MiB manifest, the SHA-256
`232b828a…e2`; `check` — 9/9; VRAM — 104.3/401.0 MiB at the 105/420 quotas.

## 8. The "presentation only" rule in the code

- `max_render::render_scale::PresentationMode::{PixelPerfect, Hd}` — the only
  flag normalization (`PresentationMode::from_flags`).
- `HdPresenter` builds once at the launch the terrain atlas, the chrome, the fonts and the
  sprite banks; `RemasterCache::resolve` — the per-asset fallback.
- `PixelPerfect` does not enter the HD layer: `load` resolves nothing, `render_frame`
  is byte-for-byte as before.
- The HD golden "by the sources, not by the window": at the exact nearest upscale the HD frame
  is byte-for-byte the `×S` upscale of the 1:1 frame and does not depend on the DPI/window.
- The GPU-AA (`aa = Off/Fxaa/Smaa`) is an output-layer parameter, not a render one; at `S = 1`
  it is forced to `Off`.

## 9. How to add or replace an asset

1. Prepare a PNG in `sources_x2`/`sources_x4` (or run the external AI and
   `quantize`).
2. Check the gates: `check` (the silhouette, the palette, the seams, the transport).
3. `freeze` — accept the file into `meta/sources.sha256`.
4. `encode --verify` — build the `.ktx2` and the manifest.
5. `check` — make sure the bank reproduces (incl. `reproduce ×4`).
6. Make sure the client draws the asset and that the fallback works when it is deleted.

If the tag is new, it must be added to `max_assets::remaster` and to the
corresponding layer's loader; the tag contract is part of the remaster API.

## 10. The risks

- The recolor/brightness/cycles vs RGBA (solved by the index domain).
- The tile seams (treated by the context sheets and the lock).
- The AI artifacts and the "smear" (the per-recipe acceptance, xBRZ as the benchmark).
- The VRAM at `×4` (the `S=2` default, the lazy backgrounds and the cache).
- The editors corrupting the `R` channel (Aseprite in the indexed mode).
- The encoder version drift (`Cargo.lock` is pinned, `reproduce ×4` — the gate).

## Sources

- `max-brh-docs/development/remaster-hd.md` — R0–R7, the modes, the layers, the gates, the risks.
- `max-brh-docs/development/hd-art-production.md` — the art production, the phases 0–5, the owner decisions.
- `max-brh-docs/development/asset-storage.md` — the resource storage and loading.
- `max-brh-docs/development/scaling-quality.md`, `gpu-aa-design.md` — the filters and the AA.
- `max-brh-docs/development/adaptive-scale.md`, `window-resolutions.md` — the `S` choice and the window.
- `max-brh-docs/development/r0-measurements.md` — the VRAM and the bank volume.
- `max-brh-qa-tools/art-bank/README.md` — the commands, the layout, the tags, the gates.
- `max-brh-docs/PLAN.md` §8 — the remaster track status.
- `max-brh-assets/hd/portraits/README.md` — the portrait contract.
