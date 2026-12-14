---
tags:
  - ewe-map
  - decisions
title: ewe Mobile Is a libewe App — a look grants nothing
up: "[[Decision Index]]"
---

# ewe Mobile is a libewe app — a look grants nothing (100)

**Decided 2026-12-13** (owner: "yes start mobile and the three spikes"); **released 2026-12-14
as ewe Mobile 0.3.0-beta** (owner: "release everything that's missing, I will test it on my
laptop"; ewe-mobile#7, merge `09e42dc`, tag `v0.3.0-beta`, release run 49236858044). The sixth
app on [[libewe]]. The plan, the contract inventory, the shots, the review and every
measurement are in `ewe-mobile/docs/MOBILE-LIBEWE.md`. The last commit with the Tauri build is
the tag `tauri-final` (`7afb871`).

- **The port started from `feat/feature-rich`, not from 0.2.2** (lead): 0.2.2 plus ten reviewed,
  unreleased commits. So **the feature-rich features ship with the switch** (the owner's call),
  though no real phone has tried them yet: the phone's apps inside the screen window
  (`--open-app --here`), smooth mirror sound and Quick response, the clipboard both ways, Watch
  here / Watch on phone (with a "Watch here (ewe)" command on the phone), and `--send` /
  `--send-text` (Send to <phone> in ewe Files, ewe Viewer and ewe Player).
- **Same contracts.** Binary and app id `ewe-mobile` (`StartupWMClass=ewe-mobile`, which the
  shell's `focusApp` and `entryForClass` use), the ten `--page` ids, the JSON verbs, the shared
  cache `~/.cache/ewe-mobile/<device>/` that the `ewe.phone` plugin reads, the launcher entries,
  the `ewe-mobile-screen` class. Nothing in ewe, the plugin or the Android app changed. One
  public thing changed with feature-rich (C3′): a phone app opens **inside the phone's screen
  window**, so the window class `ewe-mobile-app-<package>` is gone.
- **A look grants nothing** (the review, lead): looking at the link no longer runs `pm grant …`
  or starts adb's server. When phone → here is not allowed, the Phone page says "Not allowed
  yet." with an **Allow** button. adb's server starts only for an action (mirror, Watch here,
  an app here, pair, connect, Allow) and on the Screen page, which sets the link up.
- **Files dropped on the rail go to the phone too**; the ⋯ menus float under their button
  (0.2.x's lay in the row).
- **What it remembers moved:** the phone in use and the Screen options live in
  `$XDG_STATE_HOME/ewe-mobile/` (`device.json`, `screen.json`). 0.2.x kept them in WebKit's
  localStorage, and they are **not carried over**: the first start picks the phone as 0.2.x
  did with none remembered, and the Screen options start at their defaults.
- **A panic's journal tag is `ewe-mobile`** (`journalctl -t ewe-mobile -p crit`).

**Measured** (release build, headless cage, a stand-in daemon, no network, against a Tauri build
of the same commit, a quiet box): first frame **56 ms vs 315**; PSS **23.6 MB vs 264** (one
process instead of three). On a busy box (phase 3): 77 vs 672 ms, 19.3 vs 279 MB; visiting all
ten pages costs 0.8 MB (WebKit: 8).

**Review:** a read-only review (Fable): nothing leaks, nothing acts on a stale answer, a double
click or the wrong phone; its eight findings (Remote's finger lifted when the page goes, the
look-only clipboard, Stop that ends only this window's mirrors …) fixed, each with a test.

**Not done:** the owner's pass on a real phone. Two comments in ewe still name the removed class
(`dotfiles/hypr/hyprland.lua` around line 891, `CLAUDE.md` around line 753) — a follow-up for
the shell lane; no rule matches the class.

## Related

- [[ewe Mobile]] · [[ewe Mobile — one ecosystem]] · [[ewe Mobile — public and opt-in]] ·
  [[RFC-012 — ewe Mobile, both halves]] · [[libewe]] · [[libewe — ewe's own toolkit on iced]]
