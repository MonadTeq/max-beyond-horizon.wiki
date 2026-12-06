# Performance and profiling

For developers and the Graphics Programmer: the profiling toolchain (Tracy,
RenderDoc), the benchmarks and the measurement gate. The measurements
themselves live in the canon; this page explains how to produce and read
them.

**Canon:** [profiling.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/profiling.md) — Tracy and RenderDoc usage and gates;
[r0-measurements.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/r0-measurements.md) — the remaster measurement report;
[hard-requirements.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/hard-requirements.md) HR-5.3 — the measurement rule.

## 1. The rule

A performance claim or a performance-motivated change requires a measurement
or an oracle reference; without it the statement is a hypothesis and must be
labeled as one (HR-5.3). The profiling instrumentation itself is pure
observation: it never touches simulation fields, and the "before/after" check
must print the same `state_digest`/`replay_crc` with and without profiling
([profiling.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/profiling.md) "Rule: the profile does not change behavior").

## 2. Tracy

The `profile-tracy` feature (in `max_core`, `max_render` and `max_app`) adds
zones and the frame graph; the client starts the instrumentation only with
`--tracy` (or `MAXBRH_TRACY=1`) and collects nothing until the Tracy server
connects. The build commands, the zone inventory and how to read the frame
graph are in
[profiling.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/profiling.md) "Tracy".

## 3. RenderDoc

RenderDoc captures single frames of the presentation GPU path — the two
output paths of `max_render::sdl_window` (Vulkan / SDL_gpu and Canvas) and
what to look for in each. The capture procedure is
[profiling.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/profiling.md) "RenderDoc".

## 4. The benchmarks

- `hd_frame_bench` measures the CPU frame at each render scale and the VRAM;
- `gpu_aa --bench` measures the GPU AA chain (Off/FXAA/SMAA) and the bloom
  chain at the HD scales;
- `qa/tools/r0-measure` produced the R0 measurement report (VRAM of the 1:1
  mode, the render working set, the frame cost per scale, the transcoder
  choice).

The relations between the benchmarks and the frame graph are
[profiling.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/profiling.md) "Relation to `hd_frame_bench.rs`"; the R0
numbers and the reproduction commands are
[r0-measurements.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/r0-measurements.md).

## 5. The gate in practice

The measurement rule is a blocker, not advice: a performance change without a
measurement is reverted or labeled a hypothesis (HR-7.14 in
[hard-requirements.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/hard-requirements.md) §7). The remaster designs
carry the same discipline: the bloom and AA chains ship with per-gate
budgets measured by `gpu_aa --bench`
([bloom-design.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/bloom-design.md) §5;
[gpu-aa-design.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/gpu-aa-design.md) "Gates").

## FAQ

**How do I measure the CPU frame?**
Run `hd_frame_bench`, or build with `profile-tracy` and read the frame graph
([profiling.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/profiling.md)).

**Does profiling change the digest?**
No — the zones are observation only; the "before/after" check enforces it
([profiling.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/profiling.md) "Rule: the profile does not change behavior").

**What is a valid performance statement?**
One backed by a measurement or an oracle reference; otherwise it is labeled a
hypothesis (HR-5.3 in
[hard-requirements.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/hard-requirements.md)).

**Where are the R0 measurements?**
In [r0-measurements.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/r0-measurements.md), reproducible with the
`r0-measure` tool.

## See also

- [[HD remaster|Dev-Remaster]] — the layer whose cost is measured.
- [[Build and toolchain|Dev-Build]] — the feature flags of the profiling build.
- [[QA and CI|Dev-QA-and-CI]] — the gates that consume the measurements.
- [[The engine (max_core)|Dev-Engine]] — what must stay deterministic under profiling.
