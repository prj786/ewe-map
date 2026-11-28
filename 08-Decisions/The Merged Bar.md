---
tags:
  - ewe-map
  - decisions
title: The Merged Bar
up: "[[Decision Index]]"
---

# The merged bar — top bar and dock as one taskbar (optional)

**Decided 2026-11-28** (owner: "I want mode to have bottom and top bar
merged … on top bar settings we can have option for merged and will be like
windows like full widthed staff. Create this one option and release";
decision 84). Released as ewe 0.52.0-beta + ewe Settings 0.27.0-beta + Dock
1.6.0.

- **Setting:** ewe Settings → Layout → Top bar → **Bar and dock:
  Separate | Merged** (`[desktop.bar] layout = "split" | "merged"`,
  ewe-conf THEME_MAP ↔ `barLayout`, an ENUM — anything else is refused).
  **Split by default** — nobody's desktop changes until they pick it.
- **Merged:** ONE bar along the **bottom** of every screen, edge to edge,
  like the Windows taskbar. Left: the dock's buttons (apps, Overview,
  Komble, plugin items | workspace boxes | minimized windows, Downloads).
  Right: the top bar's cluster, unchanged (fold, tray, updates, keyboard,
  the Quick settings pill with the clock). 48px tall (the dock's small
  cell + `space-xs` above and below), 56px with large bar icons, the same
  on every screen. A screen whose bar holds no dock keeps the workspace
  chip and the focused app on its left.
- **Content is left-aligned**, the apps button in the corner (Windows 10;
  Windows 11's "left" option) — the corner is the easiest target. A
  centred variant was not asked for.
- **Quick settings rises from the clock** at bottom-right; tray menus,
  plugin popups (`AnchoredPopup`, `BarPopup`) and the dock's popups open
  above the bar. Notifications stay top-right.
- **Hidden bar** (Super+Shift+B, Top bar off): the dock stands on its own
  again until the bar shows.

## How it is built

- **One surface.** `Bar.qml` is the same bar with its anchors bound to
  `Globals.barLayout` (live switching works both ways). Each screen's bar
  registers a slot item (`Shell.barSlot(screen)`); Dock 1.6.0 binds its
  content Item's `parent` to that slot and leaves its own window unmapped.
  Rejected: two overlapping layer surfaces (stacking order within a layer
  is not guaranteed, input masks and the blur would double up) and
  rebuilding the dock inside the shell (the dock is a plugin since 0.25).
- **Insets.** The bar publishes its strip as `setBottomInset("ewe.bar")`;
  the dock publishes 0 while merged. `dockPresent` ignores `"ewe.bar"` but
  counts a filled slot.
- **Plugin API (additive, `apiVersion` stays 3):** `Shell.barMerged`,
  `Shell.barMergedSize` (`"small"`, `"normal"` with large bar icons),
  `Shell.barSlot(screen)`; `anchorFor` answers a one-edge window by its edge.

> **Build guard:** Globals reads `barLayout` **synchronously** at start
> (`FileView` + `blockLoading` on user-theme.json) before any bar exists.
> *Breaks if violated:* the async `_themeLoad` lands after the bars are
> mapped — the bar opens at the top and jumps to the bottom on every login.
>
> **Build guard:** `Shell.dockPresent` must count a dock living in the bar.
> *Breaks if violated:* Places and Music ("auto" = in the bar only without
> a dock) show twice, as dock buttons and as bar widgets.
>
> **Build guard:** a top-anchored plugin overlay reads `Shell.barMerged`:
> its top gap is `Globals.barVisible && !Shell.barMerged ? Theme.barHeight : 0`.
> *Breaks if violated:* under the merged bar it keeps a top bar's height
> above itself and floats — Shaun's notch until ewe.companion 0.7.1 (0.52.1).
>
> **Build guard:** never bind to a slotted item's `visible` — it reads back
> the EFFECTIVE visibility, which the slot's own decides (a loop that keeps
> the slot hidden forever). The slot keys on `held !== null`.

Verified in the nested harness 2026-11-28: merged and split, live switching
both ways, no dock installed, two displays with `display = all` (each bar its
reduced dock), large icons, Quick settings, the apps / Places / Music popups,
the Overview. Not yet seen on real hardware; a click-opened tray menu not
exercised (the nest has no pointer injection).

## Related

- [[The Bar's Fold]] · [[Dock On Every Display]] · [[Plugin System]] · [[ewe-settings]]
