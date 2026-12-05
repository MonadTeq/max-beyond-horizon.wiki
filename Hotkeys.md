# Hotkeys

The full list of the M.A.X. : Beyond Rust Horizon keyboard commands, cross-checked with
the Klei oracle (`origins/max-cpp-port/`, the M.A.X. 1.04 decompilation) and with the original
game help.

* **The oracle:** `origins/max-cpp-port/src/game_manager.cpp` — `GameManager_ProcessKey`
  (`:5364-5827`), `GameManager_ProcessPopupMenuInput` (`:2607-2700`),
  `GameManager_ProcessTextInput` (`:5295-5362`); the popup item composition —
  `origins/max-cpp-port/src/units_manager.cpp:543-1352`.
* **The original help:** the `_(ceb6)` string (`origins/max-cpp-port/assets/language.json:2509`;
  the same string in the DOS binary — `origins/max-original-dasm/01-strings.txt:14551`).
* **The port:** `game-client/crates/max_app` — `src/ui.rs` (the session), `src/lib.rs`
  (`App::unit_command`), `src/unitmenu.rs` (the items and the key mapping).

The statuses:

| Status | The meaning |
|---|---|
| **there** | worked before the task and matches the oracle |
| **restored** | added or fixed in this task |
| **different** | implemented, but the behavior differs from the oracle (the reason is given) |
| **no** | not implemented in the port (the reason is given) |

---

## 1. The game screen (the session)

The oracle: `GameManager_ProcessKey` (`game_manager.cpp:5419-5826`). The keys
that did not get into the `switch` go to the unit-command handler — see §2.

| Key | The action | Where it works | The oracle source | The port status |
|---|---|---|---|---|
| `Enter`, `KP Enter` | End Turn; in the landing phase — confirming the point | the player turn, the turn not finished | `game_manager.cpp:5420-5453` | **restored** (before, `Enter` opened the chat) |
| `Esc` | close the popup/message/progress; otherwise — confirming the exit to the menu | the session | `game_manager.cpp:5455-5481` | **there** (**different**: the port first clears the selection/mode, then offers the exit) |
| `Space` | leave the demo mode | only the demo | `game_manager.cpp:5483-5487` | **no** (the client has no demo mode) |
| `+`, `=`, `KP +` | zoom the map in | the session | `game_manager.cpp:5489-5494` | **there** |
| `-`, `KP -` | zoom the map out | the session | `game_manager.cpp:5496-5500` | **there** |
| `?` (`Shift+/`) | the `GAME_SCREEN_SETUP` help mode | the session | `game_manager.cpp:5502-5505` | **there** |
| `F`, `Shift+F` | Find: center the selected one; without a selection — the next unit | the session | `game_manager.cpp:5507-5511`; `:3876-3889` | **restored** |
| `G`, `Shift+G` | turn the grid (`IGRID0`) on/off | the session | `game_manager.cpp:5513-5518` | **restored** |
| `[` | entering the `[` character into the text field | the text input | `game_manager.cpp:5520-5522` | **no** (a debug input) |
| `Alt+F` | the file menu (Save/Load) | the session | `game_manager.cpp:5524-5529`; `:3965` | **restored** |
| `Alt+L` | a quick load of the last slot | the session | `game_manager.cpp:5531-5540` | **there** |
| `Alt+P` | the pause (`PauseMenu`) | the session | `game_manager.cpp:5542-5544` | **there** |
| `Alt+S` | a quick save into the last slot | the session | `game_manager.cpp:5546-5550` | **there** |
| `Alt+Z` | a quick build (debug) | `!NDEBUG` | `game_manager.cpp:5552-5565` | **no** (debug) |
| `Alt+X` | exit to the main menu (with a confirmation) | the session | `game_manager.cpp:5567-5572` | **restored** |
| `F1` | center/select the spotted enemy | the session | `game_manager.cpp:5574-5590` | **restored** (2026-12-05): `Key::F1` → `session_focus_spotted_enemy`; the position — from `EnemySpotted` (`GameManager_NotifyEvent`), the selection — while the enemy is visible, otherwise `Tagged unit out of range.` |
| `Alt+F3` | the Task Debugger | `!NDEBUG` | `game_manager.cpp:5592-5596` | **no** (debug) |
| `Alt+T` | the timer mode | `!NDEBUG` | `game_manager.cpp:5598-5602` | **no** (debug) |
| `Alt+D` | blow up the selected one | `!NDEBUG` | `game_manager.cpp:5604-5611` | **no** (debug) |
| `Alt+F2` | the end-of-turn delay diagnostics | `!NDEBUG` | `game_manager.cpp:5613-5626` | **no** (debug) |
| `Ctrl+F2`, `Ctrl+F3`, `Ctrl+1..7` | the tactical overlay | `!NDEBUG` | `game_manager.cpp:5628-5651` | **no** (debug) |
| `F5`–`F8` | jump to a saved screen position | the session | `game_manager.cpp:5653-5663` | **no** (the function keys are not part of `Key`) |
| `←`, `→`, `↑`, `↓` | the map scroll | the session | `game_manager.cpp:5665-5679` | **no** (only the screen-edge auto-scroll exists) |
| `Alt+F5`–`Alt+F8` | save a screen position | the session | `game_manager.cpp:5681-5689` | **no** (the same) |
| `Shift` + `Done` (the mouse) | resume the deferred attacks | the popup/Done button | `game_manager.cpp:5726-5729` | **no** (Shift is tracked for the selection, but the `Done` handler does not check it) |

---

## 2. The unit commands (the popup menu)

### 2.1 How it works

`GameManager_ProcessKey` sends to `GameManager_ProcessPopupMenuInput`
any key the `switch` did not take (`game_manager.cpp:5808-5809`).
The handler works even **with the popup closed**: it builds the item list on
the fly (`:2661-2665`), compares the key with the **position character** or the **first
letter of the label** (`:2670-2680`) and calls the item's handler (`:2688-2692`).
So `S` = Sentry, `A` = Attack, `8` = Sentry, `3` = Attack etc. — these are
the global order hotkeys, not just the open-menu keys.

In the port it is `App::unit_command` (`game-client/crates/max_app/src/lib.rs`) +
`unitmenu::item_index_by_key` and `unitmenu::accepts_command_keys`
(`game-client/crates/max_app/src/unitmenu.rs`). The match is searched over every item
in order (the position **or** the first label letter), as in C++.

### 2.2 The positional keys (the digits)

| Key | The items (by the unit types) | The action | The oracle source | The port status |
|---|---|---|---|---|
| `1` | `activate`, `allocate`, `Auto`, `Build`, `buy upg`, `disable`, `place`, `reload`, `repair`, `resrch` | the first item with the position `1` | `units_manager.cpp:609, 642, 675, 694, 722, 874, 933, 947, 970, 1024/1027, 1053` | **restored** |
| `2` | `load`, `start`, `steal`, `Power On` | the item with the position `2` | `units_manager.cpp:877, 934, 951, 964, 977, 1030, 1050, 1065, 1073` | **restored** |
| `3` | `attack`, `x-fer` | the item with the position `3` | `units_manager.cpp:553, 626, 935` | **restored** |
| `4` | `Manual` (only the simultaneous moves) | the return-fire toggle | `units_manager.cpp:546` | **restored** |
| `5` | `enter`, `upgrade` | the item with the position `5` | `units_manager.cpp:558, 566` | **restored** |
| `6` | `Upg. All` | upgrading all the complex's buildings | `units_manager.cpp:567` | **restored** |
| `7` | `stop`, the build `stop`, `Power Off` | the item with the position `7` | `units_manager.cpp:562, 719, 881, 948, 967, 1054, 1062, 1076, 1125` | **restored** |
| `8` | `sentry` | the sentry (`ORDER_SENTRY`)/its removal | `units_manager.cpp:573, 576` | **restored** |
| `9` | `Done` | confirm and clear the selection | `units_manager.cpp:580` | **restored** |
| `0` | `remove` | the building self-destruction, the mine removal, the clearing | `units_manager.cpp:584, 677, 1128` | **restored** |

### 2.3 The letter keys (by the first label letter)

| Key | The items (by the unit types) | The action | The oracle source | The port status |
|---|---|---|---|---|
| `A` | `attack`, `activate`, `allocate`, `Auto` | the first fitting item | the `language.json:8084-8099` labels; the registration `units_manager.cpp:609, 626, 933, 1024/1027, 1053` | **restored** |
| `B` | `Build`, `buy upg` | `BuildMenu` / `UpgradeMenu` | `units_manager.cpp:874, 970`; the `language.json:8180` labels | **restored** |
| `D` | `disable`, `Done` | the disable mode / Done | `units_manager.cpp:580, 933`; the `language.json:8068` label | **restored** |
| `E` | `enter` | the boarding mode | `units_manager.cpp:558`; the `language.json:8020` label | **restored** |
| `L` | `load` | the transport-loading mode | `units_manager.cpp:1030`; the `language.json:8332` label | **restored** (before, `L` opened the game load) |
| `M` | `Manual` | the return-fire toggle | `units_manager.cpp:546`; the `language.json:8004` label | **restored** |
| `P` | `place` | laying a mine | `units_manager.cpp:675`; the `language.json:8124` label | **restored** (before, `P` — the pause; the pause stayed on `Alt+P`; if a unit has no `place` item, `P` still pauses — a port extension) |
| `R` | `remove`, `repair`, `reload`, `resrch` | the first fitting item | `units_manager.cpp:584, 642, 677, 694, 947, 1128` | **restored** (before, `R` always opened the research screen) |
| `S` | `sentry`, `start`, `steal`, `stop` | the first fitting item | `units_manager.cpp:562, 573/576, 877, 934, 951` | **restored** (before, `S` opened the save) |
| `U` | `upgrade`, `Upg. All` | the unit/complex upgrade | `units_manager.cpp:566, 567`; the `language.json:8036` label | **restored** (before, `U` always opened the upgrades screen) |
| `X` | `x-fer` | the cargo-transfer mode | `units_manager.cpp:553`; the `language.json:8012` label | **restored** |

The per-unit-type item composition — `UnitsManager_PopupCallbacks`
(`unitinfo.cpp:454-582`), the functions themselves — `units_manager.cpp:543-1352`.

### 2.4 The trigger conditions

The oracle (`game_manager.cpp:2608-2653`):

* an **own** unit is selected; the player team (`TEAM_TYPE_PLAYER`), the active turn;
* not the end-of-turn phase (except the simultaneous moves), not the landing-point selection,
  not an open QuickBuild;
* the unit is not in `ORDER_DISABLE`, a ground unit is not in `ORDER_STATE_UNIT_READY`;
* the order state: `MOVE`/`MOVE_TO_UNIT`/`MOVE_TO_ATTACK` — only
  `EXECUTING_ORDER`; `BUILD` — only `BUILD_IN_PROGRESS`;
  `POWER_ON`/`POWER_OFF` — only `EXECUTING_ORDER`; `CLEAR` — only
  `IN_PROGRESS`.

### 2.5 The letter conflicts (the oracle behavior)

* If a unit has a route, the list gets `stop` (the position `7`,
  the `stop` label) **before** `sentry` (the position `8`) — so `S` in this
  state means `stop`, and `8` — still `sentry`.
* `R` for a repairer — `repair`, for a refueler — `reload`, for a research
  center — `resrch`, for a bulldozer/building — `remove`; the first
  fitting item in the display order is chosen.
* `D` for a saboteur — `disable` (the position `1`), for the rest — `Done` (the position `9`).
* `A` for a mine — `allocate`, for a transport/hangar — `activate`, for a surveyor — `Auto`,
  for a military one — `attack`.

---

## 3. The modal windows and the panels

| Screen | The keys | The oracle source | The port status |
|---|---|---|---|
| `BuildMenu` | `Esc`, `Enter`, `Alt+P`; `↑/↓`, `PageUp/PageDown` in the lists; `?` — the Help button | `buildmenu.cpp:286-311`; `unittypeselector.cpp:187-249` | **there** (`Esc`/`Enter`; `↑/↓`; `PageUp/PageDown`); `?` — by the button only |
| `ResearchMenu` | `Esc` (the exit) | `researchmenu.cpp:658-665` | **there** (the port also `Enter`/`?`/the arrows/`←→` — an extension) |
| `UpgradeMenu` | `Esc`, `Enter`, `?`, `Alt+P`; `↑/↓`, `PageUp/PageDown` | `abstractupgrademenu.cpp:529-560`; `upgrademenu.cpp:104-128` | **there** |
| `AllocMenu` | `Esc`, `Enter`/`KP Enter`, `?`, `Alt+P` | `allocmenu.cpp:708-721` | **there** |
| `TransferMenu` | `Enter`, `Esc`, `?`, `Alt+P`; the arrows/`±` — the slider | `transfermenu.cpp:101-146`; `scrollbar.cpp` | **there** (`Ctrl+Esc` is not modeled) |
| `ChatMenu` | `Enter` — send, `Esc` — cancel, `Alt+P` — pause | `chatmenu.cpp:145-166` | **there** |
| `HelpMenu` | `PageUp/PageDown`, `↑/↓`, `Esc`/`Enter`, `?`, `Alt+P` | `helpmenu.cpp:182-269` | **there** |
| `ReportMenu` | `↑/↓`, `Esc`/`Enter`, `?`, `Alt+P` | `reportmenu.cpp:446-481` | **there** |
| `UnitStats` | `Esc`/`Enter`/`KP Enter`, `?`, `Alt+P` | `unitstats.cpp:551-580` | **there** |
| `SaveLoadMenu` | `PageUp/PageDown`, `Esc`, `Alt+P`; `↑/↓/←/→` — the slot selection; `?` — the Help button | `saveloadmenu.cpp:343-372, 531-543` | **there** (`?` — by the button only) |
| `OptionsMenu` | `Esc`/`Enter`, `?`, `Alt+P` | `optionsmenu.cpp:501-512, 584-589` | **there** |
| `RepairShopMenu` | `Esc`/`Enter`, `?`, `Alt+P`; the slots — by the mouse | `repairshopmenu.cpp:573-602` | **there** (`1..6` — a port extension) |
| `SelfDestructMenu` | `Enter` — Arm/OK, `Esc` — Cancel | `units_manager.cpp:253-345` | **there** |
| `QuickBuild` (debug) | `Esc` (the exit); the unit selection — by the mouse (the `p_value` 1003–1008) | `quickbuild.cpp:240-294` | **no** (debug) |

---

## 4. The out-of-game menus

| Key | The action | The oracle source | The port status |
|---|---|---|---|
| `Shift+T` | Training | `menu.cpp:2213-2222` | **there** |
| `Shift+S` | Scenario | `menu.cpp:2224-2233` | **there** |
| `Shift+U` | Custom game | `menu.cpp:2235-2243` | **there** |
| `Shift+M` | Multi-player scenario | `menu.cpp:2245-2253` | **there** |
| `Shift+A` | Campaign | `menu.cpp:2255-2263` | **there** |
| `Shift+I` | Tips | `menu.cpp:2265-2279` | **there** |
| `Shift+C`, `Esc` | Cancel | `menu.cpp:2281-2286` | **there** |
| `↑/↓`, `PageUp/PageDown` | the list/page scroll | `menu.cpp:2288+, 2001-2012` | **there** |

---

## 5. What changed in the port

### 5.1 Restored

* The global unit-order keys — the digits `1..0` and the letters `A/B/D/E/L/M/P/R/S/U/X`
  without opening the popup (the oracle `ProcessPopupMenuInput`).
* `Enter` — End Turn (before, it opened the chat; the chat stayed on `T`).
* `F` — Find, `G` — the grid.
* `F1` — the focus on the last spotted enemy (2026-12-05): the camera to
  `GameManager_SpottedEnemyPosition`, the selection of a visible enemy, otherwise the
  "Tagged unit out of range." message.
* The selection survives the turn end/start (2026-12-05): a single player
  keeps the selected unit through the AI turn, in hot-seat each human gets
  their own selection (`CTInfo::selected_unit`).
* `Alt+F` — the file menu, `Alt+X` — the exit to the menu.
* `S` — Sentry, `L` — the popup's load (before — save/load; they stayed
  on `Alt+S`/`Alt+L` and `Alt+F`).
* `B`, `U`, `R` no longer shadow the popup items: first the oracle
  item fires, and only if it is absent — the former port extension
  (BuildMenu/UpgradeMenu/ResearchMenu).
* `P` — the minelayer's `place`; the pause — `Alt+P` (and also `P`, if a unit has no
  `place` item).

### 5.2 Not implemented (and why)

* `F5`–`F8`, `Alt+F5`–`Alt+F8`: the port's input model (`ui::Key`) knows only
  `F1`; the saved screen positions are not ported.
* The arrows as the map scroll: in the port the map scrolls by the wheel/at the screen
  edge; the step-by-step arrow scroll is not done.
* `Shift+Done`: the Shift modifier is not passed to the session input.
* The debug combinations (`Alt+Z`, `Alt+F3`, `Alt+T`, `Alt+D`, `Alt+F2`, `Ctrl+F2/F3`,
  `Ctrl+1..7`, `Space` in the demo): absent together with the debug mode.
* `Alt+C` (a PCX screenshot): the port has no PCX screen dump.

### 5.3 The deliberate differences

* `Esc`: the port first clears the selection/mode, then offers the exit to the menu;
  the oracle opens `OKCancelMenu` right away. The behavior is kept as before, so as not
  to change the habitual QA scenario.
* `O` (the selected unit's power) and `T` (the chat) — the client's port extensions:
  in the oracle the popup has no labels on `O`, and the chat is opened by the
  `GameManager_MenuClickChatGoalButton` button (`game_manager.cpp:3898`).
* The `B`/`U`/`R`/`P` keys from §5.1 as the fallback — also port extensions; they
  fire only when the popup has no same-letter item.

---

## 6. The code and the tests

| What | Where |
|---|---|
| the session keys | `game-client/crates/max_app/src/ui.rs` (`handle_session_input`, `session_find`, `session_toggle_grid`, `session_client_shortcut`) |
| the global key order | `game-client/crates/max_app/src/lib.rs` (`App::unit_command`) |
| the key and condition mapping | `game-client/crates/max_app/src/unitmenu.rs` (`item_index_by_key`, `accepts_command_keys`) |
| the integration tests (the real input) | `game-client/crates/max_app/tests/hotkeys.rs` — 10 tests: `S` → Sentry, `A`/`3` → Attack, `8`/`9`/`7`/`1`, `E`/`L`/`R`/`B`, `0`, a foreign unit and `Move/INIT`, `Enter` → End Turn, `T` → the chat, `G`/`F`, `Alt+F`, `Alt+X`; `game-client/crates/max_app/tests/f1_spotted_enemy.rs` — `F1` (the center/selection/message); `turn_selection.rs` — the selection survives the turn end |
| the unit tests | `game-client/crates/max_app/src/unitmenu_tests.rs` — the position/letter mapping, the item traversal order, the order-state gates |
| the QA scenario | `qa/scripts/save-load.qa` — the file window moved from `S` to the oracle `Alt+F` |

The checks:

```
cargo check --workspace          # green
cargo nextest run -p max_app     # 1348 tests, 0 failures
```

The golden: the `save-load` frames are compared with `qa/golden/save-load` — `save-menu`,
`save-menu-quit`, `after-load` — 0 pixels of drift; `main-menu` — 0.895 %
(below the 1 % threshold, the drift is not related to the keys).
