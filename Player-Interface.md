# Interface

For a player reading the screen: the flow from the main menu to the session,
the panels and the windows of a match, and the presentation options — the
resolutions, the scaling, the HD modes and the glow. Layout details and their
parity status stay in the canon; this page is the map of where they are
documented.

**Canon:** [visual-1to1-status.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/analysis/visual-1to1-status.md) — the visual parity status and the evidence;
[sdl-ui-integration.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/sdl-ui-integration.md) — how the SDL UI is wired into the game;
[window-resolutions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/window-resolutions.md) — the resolutions and the auto scaling;
[settings.jsonc](https://github.com/MonadTeq/max-beyond-horizon/blob/master/settings.jsonc) — the presentation configuration.

## 1. The screen flow

The main menu, the New Game submenu, the setup screens (Options → Planet →
Players), the mobilization, the landing point, the session and the victory
screen. The chain per mode is in
[plan-modes.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/plan-modes.md) M-SP and M-HS; the per-screen parity
with the original is summarized in
[visual-1to1-status.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/analysis/visual-1to1-status.md) §1.

## 2. The session screen

The map, the top row, the left panel, the minimap and the unit portrait; the
modal windows are catalogued in
[control-reference.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/control-reference.md) §1.3. The window layout reference is
[visual-1to1-status.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/analysis/visual-1to1-status.md) §2.4; the menu resources and their
coordinates are §2.6; what is implemented is summarized in §3.

## 3. Resolution and presentation

The render scale, the standard resolutions, the auto mode, the HD modes, the
antialiasing and the glow are presentation only: the match itself does not
depend on them. The resolution table and the decisions are fixed in
[window-resolutions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/window-resolutions.md); the configuration priority
(CLI → `settings.jsonc` → default) and every key are documented in
[settings.jsonc](https://github.com/MonadTeq/max-beyond-horizon/blob/master/settings.jsonc); the remaster gates are [[HD remaster|Dev-Remaster]].

## 4. How the UI is built

The SDL wiring — the unified loop, the narrow command channel and the install
API — is specified in
[sdl-ui-integration.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/sdl-ui-integration.md); the presentation/app
boundary behind it is [[Architecture and layers|Dev-Architecture]].

## 5. The task routes

| I want to ... | Read ... |
|---|---|
| Follow the flow of one mode | [plan-modes.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/plan-modes.md) M-SP and M-HS |
| Check the parity of one screen | [visual-1to1-status.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/analysis/visual-1to1-status.md) §1 and §4 |
| Find a window's keys | [control-reference.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/control-reference.md) §1.3 |
| Change the resolution or the glow | [window-resolutions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/window-resolutions.md) and [settings.jsonc](https://github.com/MonadTeq/max-beyond-horizon/blob/master/settings.jsonc) |
| See how the SDL UI is wired | [sdl-ui-integration.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/sdl-ui-integration.md) |
| Read the menu resources and their coordinates | [visual-1to1-status.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/analysis/visual-1to1-status.md) §2.6 |

## 6. The canon behind the sections

| Section | Canon | Where |
|---|---|---|
| The screen flow | [plan-modes.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/client/plan-modes.md) | M-SP, M-HS |
| The session screen | [control-reference.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/control-reference.md) and [visual-1to1-status.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/analysis/visual-1to1-status.md) | §1.3, §2.4, §2.6 |
| Resolution and presentation | [window-resolutions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/window-resolutions.md) and [settings.jsonc](https://github.com/MonadTeq/max-beyond-horizon/blob/master/settings.jsonc) | — |
| How the UI is built | [sdl-ui-integration.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/sdl-ui-integration.md) | — |

## FAQ

**Which window opens by default?**
The default window parameters and the priority rules are in
[settings.jsonc](https://github.com/MonadTeq/max-beyond-horizon/blob/master/settings.jsonc).

**How do I read the parity status of one screen?**
The status summary and the per-topic evidence are in
[visual-1to1-status.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/analysis/visual-1to1-status.md) §1 and §4.

**Where are the resolution options?**
In [window-resolutions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/window-resolutions.md) — the table and the Setup
dialog rows.

**Does the presentation change the match?**
No — resolution, antialiasing and glow are presentation only; the
byte-for-byte conditions are fixed in
[settings.jsonc](https://github.com/MonadTeq/max-beyond-horizon/blob/master/settings.jsonc) and
[window-resolutions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/window-resolutions.md).

**Where are the windows' keys?**
In [[Controls and hotkeys|Player-Controls]] — the modal windows table is
[control-reference.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/control-reference.md) §1.3.

**Where are the menu resources and their coordinates?**
In [visual-1to1-status.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/analysis/visual-1to1-status.md) §2.6.

## See also

- [[Controls and hotkeys|Player-Controls]] — what the interface reacts to.
- [[Game modes|Player-Game-Modes]] — the flows per mode.
- [[Troubleshooting|Player-Troubleshooting]] — display problems and options.
- [[HD remaster|Dev-Remaster]] — the presentation layer from the developer side.
