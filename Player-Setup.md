# Setup and options

For a player who wants to know what every option does: the Setup dialog of the
main menu, the in-game Preferences dialog and the Options screen of a custom
match. Each row gives the parameter as it appears on screen, its values or
range, and whether it changes the picture, the sound, the network or the match
itself. The exact constants and defaults live in the code and in the canon
documents; the tables describe the dialog as implemented.

**Canon:** [preferences.rs](https://github.com/MonadTeq/max-beyond-horizon/blob/master/game-client/crates/max_app/src/preferences.rs) — the Setup and Preferences dialog rows, defaults and behavior;
[preferences/video.rs](https://github.com/MonadTeq/max-beyond-horizon/blob/master/game-client/crates/max_app/src/preferences/video.rs) — the Resolution, Filter and GPU adapter rows;
[setup.rs](https://github.com/MonadTeq/max-beyond-horizon/blob/master/game-client/crates/max_app/src/setup.rs) — the custom-match Options screen, labels and values;
[plan-modes.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/plan-modes.md) — the setup screens and the start phases;
[window-resolutions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/window-resolutions.md) — the window targets and the render scale;
[settings.jsonc](https://github.com/MonadTeq/max-beyond-horizon/blob/master/settings.jsonc) — the presentation keys and the file/CLI priority.

## 1. Where the options live

The **Setup** dialog opens from the main menu. It shows the `setup` section
only: sound, the port-only video rows, autosave, network address and the player
name. The in-game **Preferences** dialog shows the same `setup` rows that apply
in a match, plus the `preferences`, `options` and — in a debug build with the
debug setting enabled — `invalid` sections. The **Game Setup** screen of a
custom match (Options, then Planet, Players and Clan) sets the match
parameters before the game starts; the mission-list screen selects a mission
and carries no match parameters.

Buttons and sliders write their value at once; text and number fields take
effect on `Done`. `Done` also saves `preferences.ini`; `Cancel` restores the
values from the moment the dialog opened. The three Setup video rows are the
exception: they are applied immediately and `Cancel` does not undo them. The
dialog keys are listed in
[control-reference.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/control-reference.md) §1.3;
the terms follow the
[project glossary](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/glossary.md).

## 2. The Setup dialog (main menu)

These rows appear in the main-menu Setup dialog. The video rows below `Player
Name` are a port addition; the row values and their effects are defined by
[preferences.rs](https://github.com/MonadTeq/max-beyond-horizon/blob/master/game-client/crates/max_app/src/preferences.rs) and
[preferences/video.rs](https://github.com/MonadTeq/max-beyond-horizon/blob/master/game-client/crates/max_app/src/preferences/video.rs).

| Parameter | What it means | What it affects |
|---|---|---|
| `Enhanced graphics` (`enhanced_graphics`) | On/off; the caption adds "requires 16MB". | In the original, full-resolution map tiles and a maximum zoom of 64 instead of 32. In this build the flag is stored in `preferences.ini` but the enhanced tile path is not wired, so it does not change the picture. |
| `Music` (`music_level`) | Slider 0–100, default 100. | Gain of the background music, separate from effects; applies at once. |
| `Disable Music` (`disable_music`) | On/off. | Stops the menu, match and victory/defeat music; re-enabling restarts the current track. |
| `FX` (`fx_sound_level`) | Slider 0–100, default 100. | Gain of sound effects (combat, units, interface), separate from music and movie audio; applies at once. |
| `FX Disabled` (`disable_fx`) | On/off. | Mutes effects; voices, music and movie audio keep their own switches. |
| `Voice` (`voice_level`) | Slider 0–100, default 100. | Stores the voice gain. Voice cues currently play through the effects player, so they follow `FX`; this slider has no separate effect yet. |
| `Voice Disabled` (`disable_voice`) | On/off. | Suppresses voice cues (`V_*`), such as combat and turn announcements; effects keep playing. |
| `Video` (`movie_level`) | Slider 0–100, default 100. | Gain of the audio of the intro and story movies; applies at once. |
| `Disable Video` (`disable_movie`) | On/off. | Mutes movie and story audio; the picture still plays. |
| `Auto-Save Enabled` (`auto_save`) | On/off, default on. | Writes the end-of-turn autosave to slot 10, provided the session allows autosave. |
| `Host Address` (`host_address`) | IPv4 text, default `127.0.0.1`. | Address the in-client host lobby binds; text that does not parse as IPv4 falls back to `127.0.0.1`. The headless host uses `--listen`. |
| `Host Port` (`host_port`) | Number 1024–65535, default 31554. | UDP port of the host lobby; the discovery beacon uses the next port (`host_port + 1`). The headless host uses `--host-port`. |
| `Player Name` (`player_name`) | Text, default `Player 1`. | Team name in a single-player match (HUD log, victory screen, save) and the player name sent to a network lobby. In the in-game dialog it renames the current team. |
| `Resolution` (Setup only) | Cyclic over `640x480`, `800x600`, `1024x768`, `1280x960`, `1280x720`, `1366x768`, `1600x900`, `1920x1080`, `1920x1440`; `2560x1920` is a launch-only alias. | Target window size; the render scale is derived from the target and wide targets get side bars. Applies at once and reopens the window; presentation only; `Cancel` does not undo it; not written to `preferences.ini` or `settings.jsonc`. |
| `Filter` (Setup only) | Cyclic `nearest` (default) / `linear`. | Filter of the final swapchain blit at upscale: `nearest` keeps crisp pixels, `linear` softens them; a downscale always stays linear. Applies at once; presentation only; not written to `preferences.ini` or `settings.jsonc`. |
| `GPU adapter` (Setup only) | Cyclic `Auto` plus the Vulkan adapters SDL reports; only `Auto` when the probe finds no device. | Physical GPU of the GPU presentation path (antialiasing, glow). Choosing an adapter recreates the device and rewrites `display.gpu_adapter` in `settings.jsonc`, so the choice survives a restart. |

`Volume:` is the caption of the audio block, not a value. `Resolution` and
`Filter` are session choices; the GPU adapter is the only video row written to
`settings.jsonc`.

## 3. The in-game Preferences dialog

This dialog starts with the `setup` rows above (without Enhanced graphics, Host
Address, Host Port and the three Setup-only video rows) and adds the rows
below. The value and effect pairs are recorded in
[preferences.rs](https://github.com/MonadTeq/max-beyond-horizon/blob/master/game-client/crates/max_app/src/preferences.rs).

| Parameter | What it means | What it affects |
|---|---|---|
| `Animate Effects` (`effects`) | On/off, default on. | Animated frames of working factories and units, and ANIMATED buildings; off shows a static frame. Presentation only. |
| `Click to Scroll` (`click_scroll`) | On/off, default on. | Edge scrolling follows the mouse only while the left button is held; off scrolls on hover. |
| `Double Unit Steps` (`fast_movement`) | On/off, default on. | Unit move animation runs at double speed, and the turn-close route pass finishes twice as fast; pacing only. |
| `Track Selected Unit` (`follow_unit`) | On/off, default off. | The camera re-centres on the selected unit when it leaves the visible map. |
| `Halt movement when enemy is detected` (`enemy_halt`) | On/off, default on. | The simulation orders a unit to stop when it detects an enemy; a match rule. |
| `Auto-Select Next Unit` (`auto_select`) | On/off, default off. | After an order or production finishes, the next own unit is selected. |
| `Scroll Speed` (`quick_scroll`) | Slider 4–128, default 16. | Camera step in screen pixels per frame while edge scrolling; camera only. |
| `Turn Time` (`timer`) | Number 0–32767 s, default 180; 0 = no limit. | Time a human team has for its turn; a change applies from the next turn. In hot-seat each human has the timer; a network lobby starts its party Turn Time from this value. |
| `End Turn Time` (`endturn`) | Number 0–32767 s, default 45; 0 = no timer. | How long a computer or real-time turn may run before it closes; Turn Based raises it to at least 45 s, Simultaneous Moves to at least 15 s; 0 falls back to the AI turn counter. |
| `Play Mode` (label) | Read-only: `Turn Based` or `Simultaneous Moves`. | The current match mode; set it in Game Setup before the match. |
| `Computer Player(s)` (label) | Read-only: Clueless, Apprentice, Average, Expert, Master or God. | The current match AI difficulty; set in Game Setup. |
| `Game ends at` (label) | Read-only: `N turns` or `N points`. | The current match victory condition and limit; set in Game Setup. |
| `Disable Fire` (`disable_fire`) | Debug checkbox. | Reaction fire off in the simulation. |
| `Real Time` (`real_time`) | Debug checkbox. | A path step no longer spends `speed` in the simulation. |
| `Red Team` (`red_team_player`) | Debug number 0–3: 0 None, 1 Player, 2 Computer, 3 Remote. | Who controls the red team; installed into the running match when the dialog closes. |
| `Green Team` (`green_team_player`) | Debug number 0–3, same values. | Who controls the green team; installed into the running match when the dialog closes. |
| `Blue Team` (`blue_team_player`) | Debug number 0–3, same values. | Who controls the blue team; installed into the running match when the dialog closes. |
| `Gray Team` (`gray_team_player`) | Debug number 0–3, same values. | Who controls the gray team; installed into the running match when the dialog closes. |

The debug section is laid out only in a debug build with `debug=1` in
`preferences.ini`. Its switches are installed when the dialog closes and
`Cancel` restores the values that were running; changing a team slot in a
network match desynchronizes the peers. `debug` itself has no row.

## 4. The Game Setup screen of a custom match

The mission list (`GameSetupMenu`,
[gamesetupmenu.rs](https://github.com/MonadTeq/max-beyond-horizon/blob/master/game-client/crates/max_app/src/gamesetupmenu.rs))
selects a mission and has no match parameters. The custom-match Options screen
is the `GameConfigMenu` port in
[setup.rs](https://github.com/MonadTeq/max-beyond-horizon/blob/master/game-client/crates/max_app/src/setup.rs);
the flow Options → Planet → Players → Clan is described in
[plan-modes.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/plan-modes.md).

| Parameter | What it means | What it affects |
|---|---|---|
| `Computer Opponent` | Six levels: Clueless, Apprentice, Average, Expert, Master, God. | AI tactics and production: Clueless has a 25% building penalty; Apprentice has no building penalty; Average adds strategies; Expert has no bonuses; Master adds 25% production; God adds 50% production. |
| `Turn Limit` | `No Limit`, `60`, `120`, `180`, `240`, `300`, `360` seconds. | The human turn timer (`timer`); `No Limit` is 0. |
| `End Turn` | `None`, `15`, `30`, `45`, `60`, `75`, `90` seconds. | The computer or real-time turn window (`endturn`); `None` is 0, with the floors and the AI fallback described above. |
| `Play Mode` | `Turn Based` or `Simultaneous Moves`. | Turn order and when orders execute; hot-seat is always turn based. |
| `Starting Credit` | `None`, `Low`, `Limited`, `Normal`, `High`, `Too Much!` = 0, 50, 100, 150, 200, 250. | Budget for buying starting units in the mobilization screen; 0 skips mobilization; unspent starting credits are burned at landing and do not become match gold. |
| `Raw Materials` | `Poor`, `Medium`, `Rich` (0–2). | Density of raw-material deposits on the generated map. |
| `Fuel` | `Poor`, `Medium`, `Rich` (0–2). | Density of fuel deposits on the generated map. |
| `Gold` | `Poor`, `Medium`, `Rich` (0–2). | Density of gold deposits on the generated map. |
| `Alien Derelicts` | `None`, `Rare`, `Common` (0–2). | How many alien derelict units are placed on the map; `None` leaves them out. |
| `Victory Condition` | `Duration`: `Short`, `Medium`, `Long` = 100, 200, 400 turns. `Score`: `Low`, `Medium`, `High` = 200, 400, 800 points. The number field accepts 0–99999. | Which condition ends the match and its limit; clicking a preset sets the type and the limit, and typing in the number field sets the limit for the selected type. |
| `Planet` | 24 named worlds in groups of six; `Random` picks one. | Terrain, resource layout and the expected game length. |
| Player slots (`Human` / `Computer` / `None`) | One setting per team: Red, Green, Blue, Gray. | Who controls each team; a single-player match has one Human, a hot-seat match at least two. |
| `Clan` | Eight clans or `Random`; the card lists the unit trade-offs. | Starting unit attributes (per-unit bonuses and penalties); `Random` is resolved to a concrete clan when the match starts. |

## 5. Settings without a dialog row

Some presentation settings are reachable only through `settings.jsonc`, the
CLI or a debug switch. Their keys and ranges are in
[settings.jsonc](https://github.com/MonadTeq/max-beyond-horizon/blob/master/settings.jsonc);
the glow design is in
[bloom-design.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/bloom-design.md)
and the filter and widescreen design in
[widescreen-and-filter-design.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/graphics/widescreen-and-filter-design.md).

| Parameter | What it means | What it affects |
|---|---|---|
| `display.aa` | `off`, `fxaa` or `smaa`; the default is `off`. | Frame antialiasing before output; forced off at render scale 1. The Setup dialog no longer offers it — the Filter row replaced the anti-aliasing row. |
| `display.bloom` and the `bloom_*` keys | `off` or `on`; intensity 0–100 and radius 1–4 for lights, flashes and the fuel bar. The default is `off`. | Soft glow of factory lights, shots and fuel bars; forced off at render scale 1. The glow rows were removed from the Setup dialog. |
| `display.widescreen` | `false`, `true` or `auto`. | A wider logical frame with more visible map tiles; there is no dialog row. |
| `no_fow` | `--no-fow` or `no_fow=1`. | Draws all units and the whole minimap without fog of war; presentation only, a debug observation mode. |
| `2560x1920` | A legacy launch-only resolution target. | Render scale 4; displayed truthfully when launched that way, but it is not a position of the `Resolution` button. |

## FAQ

**Why is there no Anti-Aliasing or Glow row?**
The anti-aliasing row was replaced by the `Filter` row, and the three glow rows
were removed from the dialog; both remain available through the file and the
CLI — [settings.jsonc](https://github.com/MonadTeq/max-beyond-horizon/blob/master/settings.jsonc).

**Do the display choices change the match?**
No. Resolution, Filter, GPU adapter, antialiasing, glow and widescreen are
presentation only: the simulation, the snapshot and the CRC do not depend on
them — [widescreen-and-filter-design.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/graphics/widescreen-and-filter-design.md).

**Where are the dialog values stored?**
In `preferences.ini`. `Resolution` and `Filter` are session choices and the GPU
adapter is written to `settings.jsonc` — [preferences.rs](https://github.com/MonadTeq/max-beyond-horizon/blob/master/game-client/crates/max_app/src/preferences.rs).

**Which values affect the running match?**
`Turn Time` and `End Turn Time` apply from the next turn, the debug switches
apply when the dialog closes, and the presentation values never touch the
simulation — [preferences/app.rs](https://github.com/MonadTeq/max-beyond-horizon/blob/master/game-client/crates/max_app/src/preferences/app.rs).

## See also

- [[Controls and hotkeys|Player-Controls]] — the keys of the Setup, Preferences and Game Setup screens.
- [[Interface|Player-Interface]] — where these dialogs sit in the screen flow.
- [[Game modes|Player-Game-Modes]] — why a mode constrains these settings.
- [[Network|Player-Network]] — the host address, port and lobby.
- [[HD remaster|Dev-Remaster]] — how resolution, filter and glow are applied.
