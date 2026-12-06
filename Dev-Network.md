# Network protocol

For architects and developers working on the session protocol: the topology,
the packet space, the lockstep barriers and the `max_net` crate. Packet
layouts and byte orders stay in the canon; this page routes to them.

**Canon:** [protocol.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/protocol.md) — the normative protocol specification;
[packets-quickref.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/packets-quickref.md) — every packet with its codec entry point;
[barrier-flow.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/barrier-flow.md) — the barrier finite-state machine;
[max_net FILES.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/game-client/crates/max_net/FILES.md) — the crate module map;
[PLAN-host-mode.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/PLAN-host-mode.md) — the host (P2P) mode plan.

## 1. The model

The game is a deterministic lockstep: every participant simulates the whole
world, and only orders, input events and barriers travel over the network.
There are no snapshot or delta packets — the audit and synchronization
packets are the analogues, not snapshots
([protocol.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/protocol.md) §1,
[packets-quickref.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/packets-quickref.md)).

Two planes, two channels: the WS JSON control plane (lobby sessions, tickets,
admin events, no game data) and the ENet/UDP game channel in a star — every
client talks only to the headless server. The channel mapping and the packet
byte framing are fixed in
[protocol.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/protocol.md) §1–§3.

## 2. The packet space

[packets-quickref.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/packets-quickref.md) is the lookup table: per
packet — direction, purpose, layout and the codec entry point in
`max_net::wire`. The number space is organized by category: the lobby
packets, the orders, the team state and upgrades, the game start, the audit
and synchronization, and the BRH extensions absent from the original. The
per-packet direction, purpose, layout and codec entry point are in
[packets-quickref.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/packets-quickref.md).

## 3. Barriers

The lockstep is held by the turn-start, turn-end, CRC and per-frame
barriers. The client finite-state machine, the server arbiter's wait logic,
the exchange diagram and the timeout table are fixed in
[barrier-flow.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/barrier-flow.md). Barriers repeat on retransmit and
time out per the canon; on a timeout the team is marked eliminated
([packets-quickref.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/packets-quickref.md)).

## 4. The max_net crate

[max_net FILES.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/game-client/crates/max_net/FILES.md) maps the crate: the ENet session and
host transport, the `wire` codecs (bit-for-bit with
[protocol.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/protocol.md) §8), the lobby and the state projections.
`max_net → max_core` is a read-only projection only, locked by
`check_maxnet_boundary.sh`
([conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §2.2).

## 5. Host mode and the server

The original's host mode (P2P) is a separate goal: host migration, quorum
and split-brain are designed in
[PLAN-host-mode.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/PLAN-host-mode.md). The dedicated server decision is
fixed in [PLAN.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/PLAN.md) §3.2; the server documents
([protocol-grpc.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/server/protocol-grpc.md),
[dedicated-server-plan.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/server/dedicated-server-plan.md)) are historical.

## FAQ

**Where is a packet layout?**
In [protocol.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/protocol.md) §8 with the codec entry points in
[packets-quickref.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/packets-quickref.md).

**Why are there no snapshot packets?**
The game is a deterministic lockstep; the audit and synchronization packets
are the analogues, not snapshots
([protocol.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/protocol.md) §8.1).

**What happens when a barrier times out?**
The peer is dropped and the team is marked eliminated
([packets-quickref.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/packets-quickref.md)).

**Where does the RNG seed come from?**
The seed packet, from the host, fixes the simulation RNG for the whole
session ([protocol.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/protocol.md) §8.3).

## See also

- [[Determinism, snapshot and CRC|Dev-Determinism]] — the lockstep the protocol carries.
- [[The engine (max_core)|Dev-Engine]] — the facade the transport exchanges DTOs with.
- [[AI as an order source|Dev-AI]] — the remote bot as an ordinary client.
- [[Player hub|Player-Hub]] — the network from the player's side.
