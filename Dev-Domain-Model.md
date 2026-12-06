# Domain model

For analysts and developers: the domain language (DSL) of the project — the
taxonomy of game objects, the producing-unit properties and the unit names.
The page routes to the four canonical domain documents and explains how they
relate; the tables themselves live in the canon, not here.

**Canon:** [domain-map.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/domain-map.md) — the domain term → Rust → C++ correspondence;
[object-classifier.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/object-classifier.md) — the taxonomy of game objects;
[unit-properties.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/unit-properties.md) — the producing-unit model and rates;
[unit-name-review.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/unit-name-review.md) — the final code/UI names;
[glossary.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/glossary.md) §6–§7 — the resource terms and the oracles.

## 1. The domain language

One domain language serves analysts, designers, programmers and architects.
Every row of [domain-map.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/domain-map.md) traces a domain term to its Rust name, the
C++ identifier and the source location: units, unit instances and combat
groups, orders, order states, resources, teams and clans, play modes,
research topics and clan characteristics.

The tracing is systematic but not through the name: public Rust names stay
domain-pure, and the C++ correspondence lives in a doc comment
(`/// C++: …`) plus the domain map
([rust-programming-rules.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/rust-programming-rules.md) rule 6). Only the Analyst
updates the domain map ([analyst-rules.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/analyst-rules.md) rule 1).

## 2. The object classifier

[object-classifier.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/object-classifier.md) is the canonical taxonomy of game objects.
The classification is carried by `enum` (the single source of truth) over
data-driven axes:

- combat role — the `attack` attribute: `attack > 0` is combat;
- mobility — the `STATIONARY` flag: building / mobile / other-stationary;
- footprint — the `BUILDING` flag: 1×1 / 2×2;
- mobile environment — air / amphibious / ground / sea flags;
- producing — consumption and production via `Cargo_GetNetProduction`;
- cargo — resource or unit, exclusive per carrier.

The classifier also records the exceptions (turrets are semantically
buildings with a 1×1 footprint; `HOVERING` is a runtime state, not a class)
and the non-units (effects, decorations). Behavior sits above the flags in
behavioral traits, never in direct bit checks
([rust-programming-rules.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/rust-programming-rules.md) rule 1).

## 3. Unit properties

[unit-properties.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/unit-properties.md) fixes the producing-unit model: consumption
(power, raw, fuel, gold, workers), production and the three operating modes —
power on/off, mine allocation and plant speed. The consumption rates are
cross-checked with the oracles; the document records the accepted
discrepancies (for example the Power Station's fuel rate: the manual states
one value, the oracle another, and the oracle wins). Exact values per unit
stay in the canon; the wiki does not copy them.

## 4. Unit names

[unit-name-review.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/unit-name-review.md) is the name authority: it fixes, per unit,
the Rust identifier used in code, the user-friendly name displayed in the
game UI, and the pending renames of current code. The owner decisions it
records (the alien derelicts, "Ground Attack Plane" for `BOMBER`, and the
others) bind the Developer. `domain-map.md` is aligned with it
([unit-name-review.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/unit-name-review.md) "Name authority").

## FAQ

**Where does a new entity's name come from?**
The domain map row (term → Rust → C++ → source) is added by the Analyst when
the entity is introduced
([rust-programming-rules.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/rust-programming-rules.md) rule 6).

**How is a unit classified?**
Through the `enum`-carried axes of
[object-classifier.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/object-classifier.md); the concrete type → class mapping is maintained in the domain map.

**Which name appears in the game UI?**
The "User-Friendly Name" column of
[unit-name-review.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/unit-name-review.md); code uses the Rust column.

**May I change a domain document?**
Only the Analyst updates the four domain documents; on doubt, stop and ask
([analyst-rules.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/analyst-rules.md) rule 1).

## See also

- [[Architecture and layers|Dev-Architecture]] — how the DSL is used across layers.
- [[The engine (max_core)|Dev-Engine]] — where the domain types are consumed.
- [[Oracles hub|Oracle-Hub]] — the sources the tables are distilled from.
- [[Glossary|Ref-Glossary]] — the fixed terms of the project.
