---
tags:
  - ewe-map
  - decisions
title: A Click You Feel, Icons That Answer
up: "[[Decision Index]]"
---

# A click you feel, icons that answer (110)

**Decided 2026-12-30** (owner, after trying another desktop: "i really liked click animation mouse
was like getting smalled for a ms … it was givving me a good feeling of clicking", and for the dock:
"it should be affecting only icon and i dont mean zoom in and out. i mean some kind of icon change
animation, small but noticable"). **Released 2026-12-30** in ewe 0.60.0-beta (ewe#127), ewe.dock 1.11.0 and Settings 0.31.0-beta. RFC-016's
"fixes, not features" for the QML shell stands; the owner asked for these two directly.
Nothing was copied from the other desktop (GPL): the idea only.

## The pointer under a click

- While a mouse button is down the pointer is about a fifth smaller, shrinking towards its hot spot
  in four frames; a quick tap keeps it small for `durFast`.
- Hyprland can only change a pointer's whole theme, so `bin/ewe-cursor` (JSON, exit 0) draws two
  small themes from the chosen Mocu, `Ewe-pointer-<hash>-rest` and `-press`. `colorscheme.sh` runs
  it; `cursor-theme.json` names them.
- `hyprland.lua` passes each button on as the global `ewe:pointer-click`, `non_consuming`: the
  click reaches the app as before, with or without the shell. `PointerClick.qml` answers over
  Hyprland's socket, no process per click.
- `[desktop.cursor] click_effect` (default true; Settings → Keyboard and mouse → Cursor → Click
  effect, which saves the pref and runs no `colorscheme.sh`). Also off with Reduce motion, in game mode and over
  a fullscreen window. An app that draws its own pointer (X11 apps, most games) shows nothing.

## Icons that answer the pointer

- In the dock something **in** the icon moves under the pointer and goes back after: the logo's
  windows part and the sheep tilts its head, a letter comes out of its envelope, a key turns. The
  icon keeps its size and place.
- `MOTION` in `bin/ewe-icons` says which layers of a drawing move and where to (17 drawings:
  ewe's own apps, the dock's buttons, folders, the terminal). It writes them to
  `Ewe-<hash>/parts/`, painted like the icon, so they follow the scheme.
- `Shell.iconParts(source)` hands them out (additive, feature-detected) and the dock's
  `LiveIcon.qml` moves them. An app without any keeps a still icon, as with Reduce motion.

> **Build guard:** the layers laid on each other must be the icon at rest. `MOTION` is keyed by the
> drawing's file name **and** its list of tags: when Papirus redraws one, it goes still instead of
> breaking. Compare the two pictures after adding one.

> **Build guard:** the icon as a whole is never scaled (owner). `ewe-plugin-dock/test.sh` checks it.

> **Build guard:** `pointer-click` is the one shortcut that acts on press **and** release;
> `tests/ewe-shortcuts-test.sh` lets only that name through.

## Open

- A real machine: how the click feels on the owner's screens, and the cost of `setcursor` there.
- ewe-shell has to follow both.

## Related

- [[Decision Index]] · [[Dock Plugin]] · [[Icons Follow the Scheme — Papirus, painted by ewe-icons]] ·
  [[Glass Everywhere — one slider, every surface]] · [[CLI Tools]]
