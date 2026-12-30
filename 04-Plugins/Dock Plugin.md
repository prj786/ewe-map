---
tags:
  - ewe-map
  - plugin
title: Dock Plugin
up: "[[Plugin System]]"
---

# Dock — `ewe.dock`

`~/Projects/ewe/ewe-plugin-dock` ·
[github.com/prj786/ewe-plugin-dock](https://github.com/prj786/ewe-plugin-dock)
· **v1.11.0 (ewe 0.60, ewe-plugin-dock#12, `d1790b9`): icons whose parts move under the pointer, `LiveIcon.qml` — [[A Click You Feel, Icons That Answer]]** · **v1.8.0 (ewe 0.57.2): the minimized window's picture is taken BEFORE it goes (Super+Z → global `ewe.dock:minimize`); window tiles sit one inset inside their box at every Text size** · **v1.7.2 (ewe 0.57.1, ewe-plugin-dock#8, `ad7d421`): Downloads reads only Web's record — [[Every New Install Has ewe's Apps — ewe Browser retired]]** · **v1.7.0 (ewe 0.53.1): Downloads also reads Web's `~/.config/ewe-web/downloads.json` — [[ewe Web — Firefox's engine, an eep app]]** · **v1.5.0 (ewe 0.45): `display` = primary · all · none — [[Dock On Every Display]]; Downloads is a `BarPopup`** · v1.4.0 · v1.3.0 (`c88fdc4`, in ewe 0.35.0-beta: workspace boxes per display: the focused display's own, or one per number when shared — [[Workspaces Per Display]]; 1.2.1 in ewe 0.34.1-beta: minimized windows as tiles; 1.2.0 in 0.34.0-beta; 1.1.0 in 0.25.1) · API 3 · **a first-party
plugin since 0.25** (was `Dock.qml` + `PinnedApps.qml` / `LauncherPanel`).
**Not installed on a fresh machine** — a new ewe has no dock until you add
it; upgraders keep theirs
([[Add-ons — one-time migration for upgraders]]: migrated unless
`[desktop.dock] enabled = false`).

A small centred dock at the bottom of the main screen:

`[ sheep → pinned-apps popup ] [ Overview ] [ Komble ] [ plugin dock items: Music, Places … ] | [ workspace boxes ] | [ Minimized ] [ Downloads ]`

| piece | what |
|---|---|
| `panel` kind — its **own PanelWindows**, namespaces **`quickshell:dock`** and **`quickshell:launcher`** | the dock + the pinned-apps popup (type to search every app; pin badge → `ewe-conf apps.pinned` via `Shell.setPinned`) |
| dock items | renders `Shell.dockItems` (manifest `dockItem`s) filtered by `Shell.dockItemShown`; click → `Shell.runAction(action, anchor)`; lit while `Shell.isActive(action)` |
| minimized windows (1.2.1) | windows on `special:minimized` (Super+Z) and the retired `special:pen`, **one tile each, like macOS's dock** (owner 2026-10-23: "we dont need group there … show actual thumbnails directly in dock"): the window's picture + the app icon on its corner, oldest first, newest at the right; click = back to the current workspace, focused. The picture: ONE `live: false` capture → `grabToImage` at 2× the tile → the capture is dropped (no live capture, no window-sized buffer in the dock); cached by address in `root.thumbs` with its aspect, forgotten when the window returns. The model only changes when the address list does (`minWinsNow` → `minWins`). Order learnt from `movewindowv2`. 1.2.0's group box + `Minimized.qml` panel are gone. **1.8.0: the picture first, then the move** — Hyprland 0.57 captures no window on the hidden `special:minimized` ("screencopy failure"; every tile was the icon on black). hyprland.lua's Super+Z is a Lua function: `hl.dsp.global("ewe.dock:minimize")`, then a 120 ms `hl.timer` that moves the window itself unless the dock called `_G.ewe_minimize_claim(<address>)`. The dock (`GlobalShortcut` appid `ewe.dock`, name `minimize`, on `Hyprland.activeToplevel`) claims, points `preShot` — a ScreencopyView inside an opacity-0 wrapper in the buttons' Item, so the merged bar's scene takes it too — at the window, grabs it, stores it with `fresh: true` (the tile still grows in once), then moves it (`putAway`). The tile menu's Minimize takes the same path. No on-screen dock or no Wayland handle → moved at once; no frame within `shotWait` (250 ms, not motion) → moved anyway, icon tile |
| Downloads (1.2.0) | `Downloads.qml` watches **Web's `$XDG_CONFIG_HOME/ewe-web/downloads.json` only (1.7.2, ewe 0.57.1 — the Electron browser is retired; 1.2.0–1.7.1 also read `ewe-browser/downloads.json`, whose old rows, a "running" one included, stayed forever after the browser went)**, a running row bringing Web forward (class `ewe-web`) (FileView; a 5 s re-try only while the file does not exist yet — a watch needs the file); shown while one runs (progress ring, Shapes) or one finished in the last day; click → AnchoredPopup `quickshell:downloads` (open, show in folder via FileManager1, Clear = `~/.local/state/ewe/dock-downloads.json`, local) |
| Overview | slides out on `Shell.overviewOpen` (local `durFast` close beat), back when the cards have gone; the button calls `Shell.toggleOverview()` |
| auto-hide | ducks when the workspace has a tiled/fullscreen window; returns at the bottom edge, while any dock popup is open (`Shell.activeCount > 0`), and for a moment after the pointer leaves |

## What it tells the shell

`Shell.setBottomInset("ewe.dock", cell + 2·spaceS + windowGap, !autohide)`
— reserved as an exclusive zone when auto-hide is off; **0** when
destroyed (the plugin switched off or removed), so toasts, the OSD and
every bottom-anchored popup read `Shell.bottomInset` and leave no gap
without a dock. Primary screen from `Shell.primaryScreenName`.

## Settings (its own since 1.1.0 — [[Plugin Settings Live With the Plugin]])

`autohide` (bool), `icon_size` (`small` · `normal` · `large` → cell
40/48/64 via `Theme.dockCellFor(size)`) and, since 1.5.0, `display`
(`primary` · `all` · `none` — which displays get a dock; others than the
main one get a reduced dock, [[Dock On Every Display]]), in `[plugins.settings]."ewe.dock"`
— Komble → Plugins → Dock → Options, or `ewe-plugin set ewe.dock …`. Each
declares `legacy: "desktop.dock.<key>"`: until set, the old `[desktop.dock]`
value stands (a `medium` there falls back to the default `normal`, same
size). **Window tiles (1.8.0)** come from the cell, never the `control-*` tokens (Text size grows those; at 130 % a 46×42 tile sat in the 48 box — 3 px above and below, 8 at the end, owner: "right side is bigger"): `tileInset` = 6 · 8 · 12 (small · normal · large), `tileH = cell − 2·tileInset`, `tileW = tileH + spaceXs` (`+ spaceS` large), and the workspace box's ends use the same inset — at 100 % the old sizes. `Shell.dockPrefs` is only the fallback for a host that hands no
settings. The soft `enabled` hide is gone — off is the plugin's own switch.

## Facts

- **Install:** Komble → Plugins → Dock, or `ewe-plugin install ewe.dock`.
  ewe-settings → Layout has one row: "Dock options" (opens `komble
  --options=ewe.dock`), or "Get plugins" when it is missing.
- **IPC:** `qs ipc call launcher toggle|show|hide` (legacy target, kept —
  hyprland.lua and ewe-conf match it by name) and `ewe.dock
  launcher|showLauncher|hideLauncher|isLauncherOpen`.
- `requires` empty. Theme dock roles kept: `dockCell` (the legacy-keyed
  size), `dockCellFor(size)`, `dockGround`, `dockOutline`,
  `dockSelectedFill`, `dockOpenFill`. On Glass the pill draws no float
  shadow ([[Glass — the slider moves the bar only]]); its blur is the shell's one rule
  ([[Glass Everywhere — one slider, every surface]]).
- Rule 8 deltas vs the old built-in: close-grace 280 ms → `durSlow`; held
  time → `durSlow + durFast`.
- Verified side by side with the built-in dock in the nested harness:
  identical placement, height, style, Overview slide, launcher, toast/OSD
  inset, prefs.
- Design: `design/system/components/Dock` + `LauncherPanel` READMEs say the
  dock is this plugin; launchers = sheep, Overview, Komble, then plugin
  items.

> **Build guard:** never rename `quickshell:dock`, `quickshell:launcher` or
> the `launcher` target; always withdraw the inset (`setBottomInset(id, 0)`)
> on disable/destroy; never rename the global `ewe.dock:minimize` or the
> compositor's `ewe_minimize_claim` (hyprland.lua calls the one and
> defines the other); never size window tiles from `control-*` tokens.
> *Breaks if violated:* layer rules and blur stop
> matching, Super+D's pinned popup dies, every popup floats above a
> dock that is not there, Super+Z minimizes without a picture (or 120 ms
> late), and the tiles crowd their box at a larger Text size.

## Related

- [[Plugin System]] · [[Music Plugin]] · [[Places Plugin]] ·
  [[Overview Takes the Screen]] · [[Design System]] · [[Quick Answers]]
