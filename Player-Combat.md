# Combat

For a player fighting: the orders, how a shot resolves, the groups and the
victory conditions. The rules, the formulas and the invariants stay in the
canon; this page is the map of the canon.

**Canon:** [game-mechanics.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/game-mechanics.md) — the combat and movement contract;
[simulation-invariants.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/simulation-invariants.md) — the invariant catalog;
[unit-name-group-select.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/analysis/unit-name-group-select.md) — group selection and unit names;
[plan-modes.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/plan-modes.md) — the victory screen and the conditions.

## 1. The orders

An order is issued through the unit command menu, the order keys or a mouse
click. The command items and the per-type composition are catalogued in
[control-reference.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/control-reference.md) §1.2; the mouse orders (select,
move, attack, box selection, the group toggle) are §2.1.

## 2. The shot and the movement

The projectile, the hit, the explosion and the wreck are fixed in
[game-mechanics.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/game-mechanics.md) §6; the movement angles are
§7.

## 3. Groups

The drag-box group selection, the group leader and the group order are
specified in
[unit-name-group-select.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/analysis/unit-name-group-select.md) §2; unit numbering and
renaming are §1.

## 4. Victory

The victory conditions and the victory/defeat screen are specified in
[plan-modes.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/plan-modes.md) M-SP; the combat invariants the
simulation must hold are catalogued in
[simulation-invariants.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/simulation-invariants.md).

## 5. The task routes

| I want to ... | Read ... |
|---|---|
| Order an attack or a move | [control-reference.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/control-reference.md) §1.2 and §2.1 |
| See how a shot resolves | [game-mechanics.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/game-mechanics.md) §6 |
| Move a selected group | [unit-name-group-select.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/analysis/unit-name-group-select.md) §2 |
| Rename or number a unit | [unit-name-group-select.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/analysis/unit-name-group-select.md) §1 |
| Know when the match ends | [plan-modes.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/plan-modes.md) M-SP |
| Check the invariants a battle must hold | [simulation-invariants.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/simulation-invariants.md) |

## 6. The canon behind the sections

| Section | Canon | Where |
|---|---|---|
| The orders | [control-reference.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/control-reference.md) | §1.2, §2.1 |
| The shot and the movement | [game-mechanics.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/game-mechanics.md) | §6, §7 |
| Groups | [unit-name-group-select.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/analysis/unit-name-group-select.md) | §1, §2 |
| Victory | [plan-modes.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/plan-modes.md) | M-SP |
| The invariants | [simulation-invariants.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/simulation-invariants.md) | Catalog |

## FAQ

**How do I order an attack?**
The click and the key paths are catalogued in
[control-reference.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/control-reference.md) §2.1 and §1.2.

**Where is the combat resolution defined?**
In [game-mechanics.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/game-mechanics.md) §6 — the projectile, the
hit and the explosion.

**How does the box selection work?**
The box, the leader and the multi-select rules are in
[unit-name-group-select.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/analysis/unit-name-group-select.md) §2.

**When does a match end?**
The victory conditions are fixed in
[plan-modes.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/plan-modes.md) M-SP.

**What keeps the combat bit-for-bit?**
The invariant catalog of
[simulation-invariants.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/simulation-invariants.md).

**What happens to a destroyed unit?**
The wreck is specified together with the explosion —
[game-mechanics.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/game-mechanics.md) §6.

## See also

- [[Economy|Player-Economy]] — the army the combat spends.
- [[Controls and hotkeys|Player-Controls]] — the orders' keys and clicks.
- [[Interface|Player-Interface]] — the reports and the stats windows.
- [[Determinism, snapshot and CRC|Dev-Determinism]] — the gates the combat must pass.
