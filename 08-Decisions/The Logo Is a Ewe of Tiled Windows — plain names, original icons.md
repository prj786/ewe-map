---
tags:
  - ewe-map
  - decisions
title: The Logo Is a Ewe of Tiled Windows — plain names, original icons
up: "[[Decision Index]]"
---

# The logo is a ewe of tiled windows — plain names, original icons (108)

**Decided 2026-12-30** (owner, after seven rounds of mockups: "squares express tilling windows, head
ewe itself and its ecosystem, earing plugins and addons", then "replace it everywhere … remove ewe
icons and use original icons for default apps like sync and settings. just call them with real names
remove also ewe from there like settings is settings sync is sync and komble is komble, also update
dock … we are doing total logo redesign"). **Released 2026-12-30** in ewe
0.59.0-beta (ewe#125) with every app, completed by 0.59.1-beta (ewe#126: the wallpapers, the boot
screen's pace), and in the ISO ewe-os 0.20.0-beta (ewe-os#31).

## The logo

![the logo, and one round of the boot screen](<../attachments/branding-logo.png>)

**The logo is a character; every part is a trait** (owner, 2026-12-31: "saying earing means plugins
is weird, every logo aspect should be making character for ewe, like earings is ewe extensible
nature").

| part | drawn as | the trait | how ewe shows it |
|---|---|---|---|
| the windows | five tiles, almost the same size, one body | **calm** | windows make room for each other; nothing hides, nothing to arrange |
| the head | a plain ewe's head at the body's left, in the **accent** | **a mind of its own** | it decides, says what it decided, makes its own apps; it wears your accent |
| the earring | a thin hoop through the ear, seen at an angle | **open to more** | a farm's tag says who owns the sheep, this ring ewe chose itself; complete as it is, made to be added to (plugins, your own ones, any Arch package) |
| the lines underneath | the construction grid; not in the logo | **nothing to hide** | one readable file, `ewe.conf`, in your own cloud |

Write about the parts as traits. Never "the earring is plugins", "the windows are the desktop": that
is a legend, not a character.

1. **One drawing for every size**, on a 512 grid (body 360 × 360, gaps of 16, 24 around the head).
   The bold cut is gone. Under 40 real pixels it is one ink: a coloured head stops reading there.
2. **The head follows the accent live**: `EweMark.qml` in the shell (`mono: true` in the bar),
   `icons/apps/ewe.apps.svg` through `ewe-icons` for the dock's Apps button. On a light scheme it
   takes `accent-pressed`; plain gold is too pale. The gold (#eeb407) is the brand colour elsewhere.
3. **The logo stands for the system. No app wears it.**
4. Files: `ewe/design/system/assets/Logos/` (its README says which one to use).

## The boot screen

One square splits into the windows, the head comes, then the earring; it folds back into the square
and goes round until the system is up. `system/plymouth/loader.js` is the drawing over time,
`render.py` writes 60 frames (`throbber-*.png`), Plymouth's stock `two-step` module plays them: always
**two seconds a round**, whatever their number (`THROBBER_DURATION` in `ply-throbber.c`). `refresh.sh` (pacman hook `91-ewe-splash`) brings a new splash to machines that already
have ewe and rebuilds the initramfs only when a file changed; before it, a machine kept the splash of
the day it was installed. Its head is always gold: the initramfs does not know the scheme.

## Names

| was | is |
|---|---|
| ewe Settings, ewe Sync, ewe Files, ewe Player, ewe Viewer | Settings, Sync, Files, Player, Viewer |
| ewe Web, ewe Safe, ewe Mail, ewe Mobile, ewe Cast | Web, Safe, Mail, Mobile, Cast |
| Komble, Shaun, Zed | the same |

- **ids never change**: packages, binaries, desktop-file names, app ids, IPC targets, D-Bus and
  keyring names keep `ewe-` (rule 4).
- Entries keep `ewe` as a keyword, so typing "ewe" still finds them all.
- The phone's app keeps **ewe Mobile**: on a phone "Mobile" says nothing.
- The Player's recent files and Shaun's phrases accept the old names too. eep renames the cards an
  existing computer has (`ewe Files.eep` → `Files.eep`), not ones the user named themselves.
- Notes and decisions from before 2026-12-30 say "ewe Settings" and mean Settings.

## Icons

**ewe's own app drawings are gone** (point 5 of 107). Default apps wear Papirus's icon for what they
are: `bin/ewe-icons` `APPS` maps each `Icon=` value to one, painted in the scheme like the rest. The
packages ship the same drawings unpainted, for a desktop without `ewe-icons` (GPL-3.0; each README
says so). In the apps' side panels libewe's `SideNav::app(icon)` shows the app's own icon where the
sheep was.

## What it changes in earlier decisions

- [[One Mark — the line-art logo]] (13): replaced. "One mark everywhere" stands, with a new mark.
- [[App Icons — one line glyph per app]] (15): gone for good.
- [[UI Revamp — one product]] (50): its "ewe + Word" names are replaced; the rest stands.
- [[Icons Follow the Scheme — Papirus, painted by ewe-icons]] (107): point 5 is replaced.

## Build guards

> **Build guard:** a new app takes one plain word with a capital as its display name and a dashed
> `ewe-` id. Match windows by class, never by title.

> **Build guard:** release libewe first (`SideNav::app`), then the apps with its new rev, then ewe.
> The ISO comes after ewe: its installer runs `system/plymouth/refresh.sh` from the payload.

> **Build guard:** Web's name inside the window (`ewe/branding`) is compiled into the engine: a new
> name needs `tools/build.sh dev configure` and then `tools/build.sh dev` (4 minutes on the kept build
> tree), not `--engine-of`. A plain build keeps the old name without a word.

> **Build guard:** Web's page suites (`tests/redesign.py`, `split_drag.py`, `safe_*.py`) exit 0 even
> when a check fails: read the `verdict` table each one prints.

> **Build guard:** Plymouth plays any `throbber-*.png` theme in two seconds a round. A longer loop
> needs the `script` module, which cannot show the keyboard layout on the disk's password box, so the
> loop is composed for two seconds instead (0.59.0 squeezed 4.6 s into them).

> **Build guard:** pictures carry the logo too. The six wallpapers kept the old sheep until 0.59.1: when
> a mark changes, look at every image `git ls-files` lists, not only at the files named after it.

## Related

- [[Decision Index]] · [[Design System]] · [[Theming Pipeline]] · [[Dock Plugin]] · [[Install Flow]]
