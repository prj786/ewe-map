---
tags:
  - ewe-map
  - decisions
title: Two Cursors of ewe's Own — Delta Sight and Facet Spine
up: "[[Decision Index]]"
---

# Two cursors of ewe's own (113)

**Decided 2027-01-01** (owner, after designing them in another session: "in settings i should have ability
to apply ewe dark and light mouse icons to be used. also fix visuals if it needs any … create repo and
release so i will have it into ewe as usable cursor theme").

**Released 2027-01-01** ("yes and everything should be bundled in ewe"): `prj786/ewe-cursors` is public, its
`v0.1.0-beta` is a dependency of ewe 0.62.0-beta (ewe#129), and Settings 0.33.0-beta (ewe-settings#42) has
the row.

## What it is

- Two designs, each in white and black: **Delta Sight** (flat; `Ewe-White`, `Ewe-Black`) and **Facet
  Spine** (every arrowhead has a fold; `Ewe-Facet-White`, `Ewe-Facet-Black`).
- Settings → Keyboard and mouse → Cursor → **Cursor style**, or `[desktop.cursor] theme` = `mocu` |
  `delta-sight` | `facet-spine`. The colour setting picks the ink as before (automatic = white on a dark
  scheme, black on a light one).
- **Mocu stays the default**, and the greeter's. The owner asked to be able to apply them, not to replace it.
- Package `ewe-cursor-theme`, which `ewe` depends on. All geometry is in its `build.py`; there are no
  picture files.

## What was wrong with the first drawings

One drawing per shape was scaled to every size. At 24 px the pointer came out 12 px tall (Mocu's is 18) and
the text cursor was two grey columns instead of one white one. Now every size is drawn for itself on the
pixel grid, the pointer is 1.4 times larger on its canvas, and the spinners have 24 frames instead of 12. The
proportions the owner chose (the 1.8 gap, the thin tail, the lean) are as they were.

> **Build guard:** `check.py` reads the built files back: nothing cut off, the text cursor solid, the pointer
> at least 16 px tall at 24, every name there. Run it after touching `build.py`.

> **Build guard:** `ewe.conf` syncs and packages do not. `colorscheme.sh` keeps Mocu where the chosen theme
> is not installed (`tests/ewe-theme-test.sh`).

> **Build guard:** no hyprcursor version. With no theme named, the hyprcursor library picks the first one it
> finds, so installing one could change the pointer of people who never chose it. The release refuses one.

> **Build guard:** `ewe-cursor` keeps about ten frames of a spinner. A fixed "every fourth" was right for Mocu's
> 40 and left 6 of these 24, which jumps.

## Open

- A real login and upgrade, and the owner's screens.
- Whether one of the two becomes the default. The owner was asked and did not name one, so Mocu stays.
- Shaun does not know **Cursor style** yet (`knowledge/howto.md`), and its `scripts/coverage.py` will ask for
  a decision about the new repo: `ewe-cursors` belongs in `NOT_APPS`.
- libewe's twin of the schema (`ewe-conf`, `ewe-theme` crates, used by the ewe-shell preview) knows only Mocu.

## Related

- [[Decision Index]] · [[A Click You Feel, Icons That Answer]] · [[Theming Pipeline]] ·
  [[EWE-CONF Schema Reference]]
