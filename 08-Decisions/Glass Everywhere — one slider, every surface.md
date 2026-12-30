---
tags:
  - ewe-map
  - decisions
title: Glass Everywhere — one slider, every surface
up: "[[Decision Index]]"
---

# Glass everywhere: one slider, every surface (109)

**Decided 2026-12-30** (owner: "glass and opacity works on dock but not for shaun and control
center thats weird. we need everything to be following same theming as of the rulesets").
**Released 2026-12-30** in ewe 0.60.0-beta (ewe#127; ewe.companion 0.10.0, ewe.switcher 1.0.2, ewe.screenshot
1.1.3). Amends D13, [[Glass — the slider moves the bar only]].

## What was decided

1. **Every surface follows the bar opacity**: the bar, the dock, the lock card, the control centre,
   Shaun's notch, menus, popups, tooltips, notifications, the launcher, the switcher, the
   screenshot preview and any plugin's panel.
2. **A panel never goes under 50 %** (`Theme.panelAlpha` = the bar's value, at least
   `panelAlphaMin`). A panel sits over windows and is read; the bar and the dock are not.
3. **It is in the roles, not in the components.** While `Theme.glass`, `surface*`,
   `accentSubtle`, `border*` and `textMuted` answer their glass values. A plugin that paints
   `surfaceRaised` is glass by itself.
4. **What must hide the thing behind it stays solid**: dialogs on the scrim (password, Bluetooth
   pairing, share picker, file picker, Open with), Welcome, the Overview and the in-shell Settings
   and app store. They use `Theme.solidRaised` / `solidOverlay` / `solidSunken`.
5. **One blur rule for the whole shell**, written by `ewe-conf` into `user.lua`: `ewe-bar-blur`
   for `^quickshell:.*$`, then `ewe-no-layer-blur` for the solid ones. No plugin has a rule of
   its own; Shaun's (an `xray` one, wallpaper only) is gone, so a window under the notch shows
   through it blurred, as under the dock.

What stays from D13: Glass off means solid everywhere, no app blur unless asked, no xray, no float
shadow under a translucent fill, Reduce transparency and Increase contrast give solid roles back.

> **Build guard:** never give a panel its own opacity or a blur rule; paint a `surface*` role, or a
> `solid*` one where it must hide what is behind it. *Breaks if violated:* one surface ignores the
> slider again, which is the bug this decision ends.

> **Build guard:** `ewe-setup` and phase 60 rewrite an older `user.lua`. Without that an upgraded
> machine has translucent panels and no blur behind them until the next settings write.

## Open

- ewe-shell has to follow.
- [[Version Ledger]]: not on a real machine yet (login, an upgrade).

## Related

- [[Decision Index]] · [[Theming Pipeline]] · [[Glass — the slider moves the bar only]] ·
  [[A Click You Feel, Icons That Answer]] · [[Dock Plugin]]
