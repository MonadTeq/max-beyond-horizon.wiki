# Controls and hotkeys

For a player who wants to know what a key or a click does: the keyboard, the
mouse and the menus. The canonical catalogue with the exact bindings, the
oracle citations and the per-control status lives in the control reference;
this page is the orientation to it and the explanation of the status classes.

**Canon:** [control-reference.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/control-reference.md) — the canonical control catalogue, the single source of truth;
[save-load.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/save-load.md) — the save/load keys in their flow.

## 1. Where the controls live

The single source of truth is
[control-reference.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/control-reference.md): when a control changes,
that file changes in the same commit, and on a conflict it wins. The
catalogue records the port as implemented next to the oracle behavior, with a
`file:line` citation per row. The wiki does not repeat the tables.

## 2. The keyboard

The session keys (End Turn, `Esc`, zoom, find, grid, pause, save/load, help)
are [control-reference.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/control-reference.md) §1.1; the unit-command
keys — the digits and the label letters that work with the popup closed —
are §1.2; the modal windows and panels are §1.3.

## 3. The mouse

The map clicks (select, move, attack, box selection, the group toggle), the
minimap, the wheel zoom and the panel buttons are
[control-reference.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/control-reference.md) §2; the click-and-frame
mechanics (the press arms, the release runs, the drag) are §2.2.

## 4. The menus

The main menu, the New Game submenu, the Multiplayer menu, the mission list,
the setup screens and the title screens are
[control-reference.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/control-reference.md) §3.

## 5. Status and divergences

Three statuses classify every control in the catalogue: implemented, planned
(the oracle has the control, the port does not yet) and oracle (deliberately
out of scope: the debug, demo and screenshot keys). The Shift modifier and
shifted characters are not delivered by the live window layer yet, so the
Shift-marked rows are reachable in tests and QA, not in a normal window; the
deliberate key orders, the port extensions and the collision rules are
recorded in
[control-reference.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/control-reference.md) §4.

## FAQ

**Where is the full key list?**
In [control-reference.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/control-reference.md) §1–§3 — one `file:line`
citation per row.

**Why does a key not work although it is in the original?**
Its row carries the `planned` or `oracle` status; the statuses and the
reasons are in
[control-reference.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/control-reference.md) §4.

**How do I save?**
The save/load keys are in
[control-reference.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/control-reference.md) §1.1; the slots and the file
names are in
[save-load.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/save-load.md) and
[build.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/build.md) §Saves.

**Does Shift work?**
The Shift limitation of the input layer is recorded in
[control-reference.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/control-reference.md) §4.2.

**Which keys are not in the original?**
The port extensions and the deliberate orders are recorded in
[control-reference.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/control-reference.md) §4.3.

## See also

- [[Interface|Player-Interface]] — the screens the controls act on.
- [[Combat|Player-Combat]] — the orders the mouse and the unit keys issue.
- [[Troubleshooting|Player-Troubleshooting]] — when an input behaves unexpectedly.
- [[The engine (max_core)|Dev-Engine]] — how an order travels into the simulation.
