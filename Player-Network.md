# Network

For a player joining a network session: the lobby, the tickets, the barriers
and the current availability. Availability changes with the plan; the page
points at the canon that states it and does not retell it.

**Canon:** [protocol.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/protocol.md) — the session protocol;
[barrier-flow.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/barrier-flow.md) — the lockstep barriers;
[lobby-ui.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/server/lobby-ui.md) — the server lobby UI;
[PLAN.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/PLAN.md) §2 and §3.2 — the network goals and the server state.

## 1. How the network works

A deterministic lockstep: every participant simulates the whole world, and
only orders, input events and barriers travel over the network. The topology
and the two planes (the WS JSON control channel and the ENet/UDP game
channel) are fixed in
[protocol.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/protocol.md) §1–§2.

## 2. Joining a session

The connection phases, the ticket and the UDP handshake are specified in
[protocol.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/protocol.md) §2, §6 and §7; the lobby surfaces and
the lobby-to-game flow are
[lobby-ui.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/server/lobby-ui.md) §2 and §4.

## 3. The barriers

The lockstep is held by the turn-start, turn-end, CRC and per-frame barriers;
the finite-state machine and the timeout table are fixed in
[barrier-flow.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/barrier-flow.md).

## 4. Availability

The dedicated server (Horizon) and the host (P2P) mode: what is available
and what is planned are fixed in
[PLAN.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/PLAN.md) §2,
[client/README.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/README.md) §Current state of the network and
[PLAN-host-mode.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/PLAN-host-mode.md). The menu path for a network game
is [build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) §Network game.

## 5. The task routes

| I want to ... | Read ... |
|---|---|
| Start or join a network match | [protocol.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/protocol.md) §2, §6 and §7 — the phases, the ticket, the handshake |
| Understand the lobby | [lobby-ui.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/server/lobby-ui.md) §2 and §4 |
| See what travels between the clients | [packets-quickref.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/packets-quickref.md) |
| Follow a barrier exchange | [barrier-flow.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/barrier-flow.md) — the finite-state machine and the packet table |
| Check what is available now | [PLAN.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/PLAN.md) §2 and [client/README.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/README.md) §Current state of the network |
| Save a network session | [build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) §Saves — the rule that forbids it |

## 6. The canon behind the sections

| Section | Canon | Where |
|---|---|---|
| How the network works | [protocol.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/protocol.md) | §1–§2 |
| Joining a session | [protocol.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/protocol.md) and [lobby-ui.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/server/lobby-ui.md) | §2, §6, §7 and §2, §4 |
| The barriers | [barrier-flow.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/barrier-flow.md) | — |
| Availability | [PLAN.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/PLAN.md), [client/README.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/README.md) and [PLAN-host-mode.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/PLAN-host-mode.md) | §2; §Current state of the network; the host plan |

## FAQ

**Do I need a server?**
The server status and the host-mode plan are fixed in
[PLAN.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/PLAN.md) §2 and §3.2.

**How do I join a match?**
The connection phases and the handshake are specified in
[protocol.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/protocol.md) §2, §6 and §7.

**What happens when a barrier times out?**
The timeout behavior is fixed in
[barrier-flow.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/barrier-flow.md).

**Can I save over the network?**
The network session has no save window; the rule is fixed in
[build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) §Saves.

**Where are the packets?**
The packet-by-packet table is
[packets-quickref.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/packets-quickref.md).

**Where is the host-mode plan?**
The P2P host architecture and its steps are fixed in
[PLAN-host-mode.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/PLAN-host-mode.md).

## See also

- [[Game modes|Player-Game-Modes]] — the modes overview.
- [[Troubleshooting|Player-Troubleshooting]] — connection problems.
- [[Network protocol|Dev-Network]] — the protocol from the developer side.
- [[Determinism, snapshot and CRC|Dev-Determinism]] — the CRC the barriers exchange.
