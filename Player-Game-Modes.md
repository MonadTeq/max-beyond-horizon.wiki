# Game modes

For a player choosing how to play: the three modes — single-player against
the AI, hot-seat on one PC and network play — and the campaign and the
stand-alone missions that start as single-player matches. What each mode
needs, how its session starts and where its details are fixed.

**Canon:** [plan-modes.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/plan-modes.md) — the modes and the start phases;
[client/README.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/README.md) — the client status by goal;
[campaign-missions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/campaign-missions.md) — the campaign and mission plan;
[PLAN.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/PLAN.md) §3 — the client roadmap.

## 1. Single-player

A local match of one human team against computer teams, without a network:
the setup screens (Options → Planet → Players), the mobilization and the
choice of the landing point, then the local turn loop and the victory screen.
The whole chain and the save behavior are specified in
[plan-modes.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/plan-modes.md) M-SP and M-SP+.

## 2. Hot-seat

Several humans take turns on one PC through the same start phases. The slot
order, the phases and the timers are fixed in
[plan-modes.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/plan-modes.md) M-HS.

## 3. Network play

Network play uses the native host mode: one player is the host and the rest
connect directly (Peer-to-Peer). What is available and what is planned
are fixed in
[client/README.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/README.md) §Current state of the network and
[PLAN.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/PLAN.md) §2; joining a session is [[Network|Player-Network]].

## 4. The campaign and the missions

The campaign and the stand-alone missions start from the New Game submenu as
mission matches. A mission world is an ordinary V70 save; the categories
(Campaign, Scenario, Training, MultiPlayerScenario), the registry, the
selection flow, the locked missions, the progression and the story screens
are specified in
[campaign-missions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/campaign-missions.md). The plan states what exists
and what is missing; the wiki does not retell it.

## 5. The task routes

| I want to ... | Read ... |
|---|---|
| Start a match against the AI | [plan-modes.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/plan-modes.md) M-SP and M-SP+ |
| Play with several humans on one PC | [plan-modes.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/plan-modes.md) M-HS |
| Join a network match | [[Network|Player-Network]] |
| Start a campaign or a scenario | [campaign-missions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/campaign-missions.md) |
| See what all the modes share | [plan-modes.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/plan-modes.md) Common to all modes |
| Check the client roadmap | [PLAN.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/PLAN.md) §3 |

## 6. The canon behind the sections

| Mode | Canon | Where |
|---|---|---|
| Single-player | [plan-modes.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/plan-modes.md) | M-SP, M-SP+ |
| Hot-seat | [plan-modes.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/plan-modes.md) | M-HS |
| Network play | [client/README.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/README.md) and [PLAN.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/PLAN.md) | §Current state of the network, §2 |
| The campaign and the missions | [campaign-missions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/campaign-missions.md) | — |

## FAQ

**Which mode needs no network?**
Single-player and hot-seat —
[plan-modes.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/plan-modes.md) M-SP and M-HS.

**How many players does hot-seat take?**
The slot rules are fixed in
[plan-modes.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/plan-modes.md) M-HS.

**Where does the campaign stand?**
The implemented stages and the plan are in
[campaign-missions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/campaign-missions.md).

**Are missions playable over the network?**
The MultiPlayerScenario category and its scope are fixed in
[campaign-missions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/campaign-missions.md).

**Is the host mode available?**
The host-mode goal and its plan are fixed in
[PLAN.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/PLAN.md) §2 and
[PLAN-host-mode.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/PLAN-host-mode.md).

**What are the start phases?**
The mobilization and the landing point are fixed in
[plan-modes.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/plan-modes.md) M-SP+.

## See also

- [[Getting started|Player-Getting-Started]] — the install before the mode choice.
- [[Network|Player-Network]] — joining the network mode.
- [[Interface|Player-Interface]] — the screens shared by the modes.
- [[The engine (max_core)|Dev-Engine]] — how a mission save becomes a session.
