# HD remaster

For the Graphics Programmer (design) and the Developer (implementation): the
HD remaster as a presentation-only layer — the modes, the asset pipeline, the
art bank and the GPU effects. Numbers, tags and gates live in the canon.

**Canon:** [remaster-hd.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/remaster-hd.md) — the HD plan and the step-by-step specification R0–R7;
[hd-art-production.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/hd-art-production.md) — the art bank production plan;
[bloom-design.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/bloom-design.md) — the factory-light glow design;
[gpu-aa-design.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/gpu-aa-design.md) — the FXAA/SMAA design;
[asset-storage.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/asset-storage.md) — the storage and loading phases.

## 1. The key principle

HD is **presentation only**: the simulation, the network model,
`snapshot_bytes`/`state_digest`/CRC and the 1:1 golden sets do not change by a
single byte. The remaster is an optional texture-substitution layer over the
1:1 render with per-asset fallback; pixel-perfect `S = 1` stays the
byte-for-byte reference, and the default mode is HD `S = 2`
([remaster-hd.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/remaster-hd.md) "Key principle";
[conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §2.5).

## 2. Modes and the pipeline

`RenderScale` has three modes: `S=1` PixelPerfect (unchanged) and `S∈{2,4}`
HD with a logical frame of `640·S × 480·S`; UI coordinates, clicks, the
camera and the simulation stay in `640×480`
([remaster-hd.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/remaster-hd.md) "Presentation modes"). The pipeline is
`lossless → basisu → .ktx2 + manifest (content-hash) → target/remaster/ →
pure-Rust transcoder → substitution in sdl_window → fallback to MAX.RES`
([remaster-hd.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/remaster-hd.md) "Asset pipeline").

The recolor model is index-domain HD with a palette LUT on the GPU: team
colors, brightness and palette cycles stay index-driven, so the recoloring
semantics of the original are preserved; sprites travel as lossless
index+coverage maps, tiles carry index maps only where cycles apply
([remaster-hd.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/remaster-hd.md) R3–R4).

## 3. The art bank

The HD sources live in `game-assets/hd/` (`sources_x2/`, `sources_x4/`,
`meta/`); the sources are frozen once (PNG + SHA-256), and CI does not run the
neural networks. The per-class pipeline (upscalers, the index-domain
quantization, seam locking), the phases, the gates G1–G7 and the owner
decisions are fixed in
[hd-art-production.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/hd-art-production.md). The tools are `qa/tools/art-bank`
and `qa/tools/remaster-encode`
([hd-art-production.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/hd-art-production.md)).

## 4. GPU effects

Two presentation-only GPU chains sit on the output layer:

- **FXAA/SMAA** — the anti-aliasing passes run at the render-frame resolution
  and are a pure output parameter; `S=1` never enters the GPU path
  ([gpu-aa-design.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/gpu-aa-design.md)).
- **Bloom** — the soft glow of running-factory lights, shot/explosion flashes
  and the fuel bar; a two-chain brightpass + Gaussians at quarter resolution,
  HD only, off at `S=1`
  ([bloom-design.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/bloom-design.md)).

Both designs carry their own gates and budgets; the measurements live in
[profiling.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/profiling.md) and
[r0-measurements.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/r0-measurements.md).

## 5. Roles and forks

The Graphics Programmer designs (shaders, pipeline, remaster ADR); the
Developer implements per the design. The open design forks go to the owner
([AGENTS.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/AGENTS.md)). The recorded owner decisions for the remaster live in the
canon documents: the forks of
[remaster-hd.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/remaster-hd.md), the art decisions of
[hd-art-production.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/hd-art-production.md) and the bloom/AA forks of the
respective designs.

## FAQ

**Does HD change the simulation?**
No — the snapshot, CRC and golden sets stay byte-for-byte
([remaster-hd.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/remaster-hd.md) "Key principle").

**Where do the HD assets live?**
In `game-assets/hd/`, produced by the art-bank pipeline
([hd-art-production.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/hd-art-production.md)).

**Who designs versus implements?**
The Graphics Programmer designs; the Developer implements
([AGENTS.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/AGENTS.md)).

**Where are the measurements?**
In [r0-measurements.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/r0-measurements.md) and
[profiling.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/profiling.md).

## See also

- [[Performance and profiling|Dev-Performance]] — how the HD cost is measured.
- [[Build and toolchain|Dev-Build]] — where the remaster enters the packages.
- [[QA and CI|Dev-QA-and-CI]] — the HD gates in the nightly channel.
- [[Player hub|Player-Hub]] — the remaster from the player's side.
