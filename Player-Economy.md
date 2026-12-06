# Economy

For a player running an economy: the resources, the mining, the power, the
production, the complexes and the research. The rules, the rates and the
numbers stay in the canon; this page is the map of the canon and a reading
order.

**Canon:** [game-mechanics.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/game-mechanics.md) — the economy contract;
[glossary.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/glossary.md) §6 — the game resources (DSL);
[domain-map.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/domain-map.md) — the resource and team terms;
[unit-properties.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/unit-properties.md) — the producing units.

## 1. The resources

The stock resources and the consumption rates are fixed in
[game-mechanics.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/game-mechanics.md) §1; the DSL names are defined
in [glossary.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/glossary.md) §6; the term-to-code correspondence is
[domain-map.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/domain-map.md) §Resources.

## 2. Mining and power

Extraction by mines and the allocation dialog are
[game-mechanics.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/game-mechanics.md) §4; power, generators and
workers are §5. The producing units and their consumption are summarized in
[unit-properties.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/unit-properties.md).

## 3. Production and building

Factories and mobile builders, the build queues, the shortages and the
completion are
[game-mechanics.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/game-mechanics.md) §3. The Build menu and the
build-site flow are on [[Interface|Player-Interface]]; the windows' keys are
[control-reference.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/control-reference.md) §1.3.

## 4. The complex

Complexes, connectors and the shared stock are
[game-mechanics.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/game-mechanics.md) §2.

## 5. Research and upgrades

Research centers, topics and purchased upgrades: the entry points are
recorded in
[plan-modes.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/plan-modes.md) (M-SP, the P6 notes) and the
windows' keys in
[control-reference.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/control-reference.md) §1.3.

## 6. The task routes

| I want to ... | Read ... |
|---|---|
| Track the resources | [game-mechanics.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/game-mechanics.md) §1 |
| Connect buildings into a complex | [game-mechanics.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/game-mechanics.md) §2 |
| Produce a unit | [game-mechanics.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/game-mechanics.md) §3 |
| Split a mine's output | [game-mechanics.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/game-mechanics.md) §4 |
| Restore the power | [game-mechanics.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/game-mechanics.md) §5 |
| Open the Allocation, Build or Research window | [[Interface|Player-Interface]] |

## 7. The canon behind the sections

| Section | Canon | Where |
|---|---|---|
| The resources | [game-mechanics.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/game-mechanics.md), [glossary.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/glossary.md) and [domain-map.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/domain-map.md) | §1, §6, §Resources |
| Mining and power | [game-mechanics.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/game-mechanics.md) | §4, §5 |
| Production and building | [game-mechanics.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/game-mechanics.md) | §3 |
| The complex | [game-mechanics.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/game-mechanics.md) | §2 |
| Research and upgrades | [plan-modes.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/plan-modes.md) | M-SP, the P6 notes |

## FAQ

**What does a factory pay with?**
The consumption rates and the payment rules are fixed in
[game-mechanics.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/game-mechanics.md) §1 and §3.

**Why did my building stop?**
Two distinct rules: a construction shortage pauses the building and keeps
the queue —
[game-mechanics.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/game-mechanics.md) §3; a power deficit
shuts consumers down in a fixed order — §5.

**How do I split a mine's output?**
The allocation rules are fixed in
[game-mechanics.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/game-mechanics.md) §4.

**Where are the unit names and properties?**
The units and their properties are
[unit-properties.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/unit-properties.md); the DSL resource terms are
[glossary.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/glossary.md) §6 and
[domain-map.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/domain-map.md).

**Where are the consumption rates fixed?**
In [game-mechanics.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/game-mechanics.md) §1.

**What do the connector rules cover?**
Complexes, connectors and the shared stock —
[game-mechanics.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/game-mechanics.md) §2.

## See also

- [[Combat|Player-Combat]] — the units the economy produces.
- [[Interface|Player-Interface]] — the Allocation, Build and Research windows.
- [[Controls and hotkeys|Player-Controls]] — the `B`, `U`, `O` keys and the Allocate command.
- [[Domain model|Dev-Domain-Model]] — the same resources in the DSL.
