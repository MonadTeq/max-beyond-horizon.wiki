# AI as an order source

For architects and developers working on the AI: the boundary contract (an AI
is a `Command` provider on the same channel as a human), the built-in port,
the scripted/behavior-tree drivers, the LLM path and the Fair Play
invariants. Contracts and prompts stay in the canon.

**Canon:** [ai-plugin-design.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/ai-plugin-design.md) — the driver contract and the LLM path;
[ai-port-status.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/analysis/ai-port-status.md) — the built-in AI port status;
[scripted-ai-training.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/scripted-ai-training.md) — the training base and the harness;
[hard-requirements.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/hard-requirements.md) HR-3.3 — Fair Play.

## 1. The boundary

The main contract: the AI is an order provider (`OrderSource`/`PlayerDriver`)
that submits orders into the **same** lockstep command channel as a human —
`Command` → `GameUniverse::submit` → queue → `tick` → `apply_command`. The
engine knows nothing about plugins; it distinguishes only who drives the slot.
The oracle already works this way: the menus and the C++ AI call the same
`UnitsManager_SetNewOrder`, which broadcasts the same order packet
([ai-plugin-design.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/ai-plugin-design.md) §0–§3).

The layers: adapters (builtin / script or WASM plugin / LLM) → the order
injection layer (`DriverHost` in `max_drivers`/`max_app`: slot choice,
timeouts, fallback, ownership filter, `PlayerView`) → the engine → the
network ([ai-plugin-design.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/ai-plugin-design.md) §0).

## 2. The built-in AI

The built-in `AiPlayer` is a full C++ port inside `max_core`: weight tables,
strategy, production, combat, research, reconnaissance and the fleet. The
port phases, the closed bug fixes, the remaining divergences and the
deliberate deviations are tracked in
[ai-port-status.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/analysis/ai-port-status.md). AI determinism follows the owner's
decision: the same strategy and a different seed path; a bit-for-bit RNG path
is not required ([PLAN.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/PLAN.md) §1.2.1).

## 3. Drivers, observation and the behavior tree

External drivers live in `max_drivers`: a synchronous poll contract over the
engine seam `TurnEvent::Driver(team)`, with observation through `PlayerView`
(a pure projection; FogOfWar by default, Full under a dev flag only). The
behavior-tree driver (`plugin.bt-tree`) is built from a blackboard, a tree and
a driver over per-event ticks without a hidden runtime
([ai-plugin-design.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/ai-plugin-design.md) §4).

The scripted AI's training base — economy and combat practices, the
original's strategies, the Chebyshev metric inventory and the training
harness with quality metrics — is
[scripted-ai-training.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/scripted-ai-training.md).

## 4. The LLM path

The LLM adapter is asynchronous: the observation is rendered into a prompt
texture (map, own units, visible enemies, economy, research, events, the
tool schema), the reply is parsed into tool calls, validated and submitted as
commands; failures and exhaustion fall back through the ladder
`Pass → BuiltinForTurn → BuiltinForMatch`. The provider is an
OpenAI-compatible API, swappable by configuration; the first provider is
fixed in [ai-plugin-design.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/ai-plugin-design.md) §5.3. The model is
configured per slot, and the bot's name in the UI is the model name
([ai-plugin-design.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/ai-plugin-design.md) §5–§6,
§9.0).

## 5. Fair Play and determinism

The simulation plays by the same rules for every player: no hidden re-rolls,
no outcome manipulation, no AI-specific advantages (HR-3.3). The driver sees
only events derivable from `PlayerView`; the AI side has no `GameState`
access; the driver seed comes from `match_seed` via the host, and a replay
without an LLM is reproducible
([hard-requirements.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/hard-requirements.md) HR-3.3–HR-3.4,
[conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §6.2).

## FAQ

**How does a plugin submit orders?**
Through the common `Command` channel — the same path as a human's input
([ai-plugin-design.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/ai-plugin-design.md) §3).

**What does an AI see?**
`PlayerView`: FogOfWar by default; the Full mode exists only under a dev
flag ([ai-plugin-design.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/ai-plugin-design.md) §4.2).

**Is the built-in AI migrated to the command channel?**
The analysis and the recommendation are in
[ai-plugin-design.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/ai-plugin-design.md) §9.5.

**What keeps the AI honest?**
HR-3.3 Fair Play plus the observation and RNG gates of
[ai-plugin-design.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/ai-plugin-design.md) §2.2.

## See also

- [[The engine (max_core)|Dev-Engine]] — the seam and the command queue.
- [[Determinism, snapshot and CRC|Dev-Determinism]] — the seeded RNG rules.
- [[Network protocol|Dev-Network]] — the remote bot as an ordinary client.
- [[Oracles hub|Oracle-Hub]] — the source the built-in AI is ported from.
