---
tags:
  - ewe-map
  - decisions
title: Icons Follow the Scheme — Papirus, painted by ewe-icons
up: "[[Decision Index]]"
---

# Icons follow the scheme — Papirus, painted by ewe-icons (107)

**Decided 2026-12-29** (owner: "i want to give ewe more soul. i mean icons. now dock has stroky
icons its flat. i was thinking about papirus icons … we are keeping everything as they are on
topbar … but in files in dock as applications, i want it to be more visually good. maybe in future
it will be modular … one core factor is that. i want papirus to follow color schemes").
**Released 2026-12-29** in ewe 0.58.0-beta (ewe#124), ewe.dock 1.9.0 and ewe-apps 0.10.0-beta, with
new app icons in ewe's other apps ([[Version Ledger]]).

## What was decided

1. **What you open is in colour, what you press is a line glyph.** Apps, folders, files and devices
   wear full-colour icons in the dock, the launcher, the switcher, notifications and ewe Files.
   Buttons, menus, places and **the whole top bar keep their Lucide glyphs** (owner).
2. **The drawings are Papirus** (`papirus-icon-theme` from `extra`, GPL-3.0), a dependency of
   `ewe` in place of `reversal-icon-theme`. It was on the publish gate's list of packages that may
   never arrive by accident ([[The Package Diet]]); it is a choice now, so it comes off.
3. **The scheme paints them** (`bin/ewe-icons`, JSON, exit 0). In OKLCH every hue moves to the
   nearest hue the scheme has, every grey to its neutral ramp; folders wear the accent. The light
   and dark steps inside a drawing stay, so it keeps its depth. Any Base24 scheme works, imported
   and wallpaper ones too.
4. **A new look is a new theme name**, `Ewe-<hash>` in `~/.local/share/icons` (hash of palette,
   accent, Papirus's version, ewe's drawings). GTK, Qt and libewe apps notice a new name while they
   run; files changed under an old name they do not. The last theme is kept, older ones go.
   About 0.4 s for a new scheme, 0.1 s for one that is there; 6 MB on btrfs, about 30 MB where
   every small file takes a whole block.
5. *(Replaced 2026-12-30 by [[The Logo Is a Ewe of Tiled Windows — plain names, original icons]], 108: default apps wear Papirus's own
   icons; only the dock's Apps button, the logo, is ewe's.)* **ewe's own apps and the dock's buttons
   are drawn in the same style** (`ewe/icons/apps/`), and win over Papirus. An app Papirus does not know keeps its own icon, unpainted.
6. **One answer for the shell**: `Globals.appIconPath` (apps), `Globals.iconPath` (the rest),
   `Globals.themedIcon` (only a painted one); plugins have the same on `Shell`. They read
   `~/.config/quickshell/icon-theme.json`, which ewe Files reads for app cards too.
7. **No picker yet.** Another icon set later is another base directory for `ewe-icons` and a key
   in `[desktop.theme]`; nothing else asks for Papirus by name.

## What it changes in earlier decisions

- [[App Icons — one line glyph per app]] (15): the line glyph on a dark tile is no longer what the
  dock and launcher show.
- RFC-016's "fixes, not features" for the QML shell (decision 6 there): the owner asked for this
  directly. **ewe-shell has to follow**: its dock and launcher read the same `icon-theme.json`.
- [[Dock On Every Display]] is unchanged; the focused window's tile is a lit ground with an accent
  bar instead of a solid accent tile (a folder in the accent disappeared on it).

## Build guards

> **Build guard:** Papirus draws `places` and `devices` at 16px as flat one-colour glyphs for a
> panel. `ewe-icons` takes the 22px and 24px drawings there (`SMALL`), or a list shows grey
> silhouettes for folders.

> **Build guard:** ewe Files needs libewe `eeb1e7c` or newer: `App::icons_changed` and the fix in
> `third_party/iced_tiny_skia/src/raster.rs`.

> **Build guard:** ewe Web's logo is part of its engine (`ewe/branding`): a new one means a build,
> `tools/package.sh --engine-of` refuses.

## Related

- [[Decision Index]] · [[Theming Pipeline]] · [[Design System]] · [[One Mark — the line-art logo]]
