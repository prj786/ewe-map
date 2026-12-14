---
tags:
  - ewe-map
  - decisions
title: libewe — ewe's own toolkit on iced
up: "[[Decision Index]]"
---

# libewe — ewe's own toolkit on iced (92)

**Decided 2026-12-05** (owner: "now i want you to work on toolkit like libewe
which will be based on iced rust framework, you can search for system76
popos desktop management so we can follow its steps. but everything must be
ewe specific. we need everything that toolkit can do. so will rebuild apps
on it. later."). The plan is **RFC-014** (`ewe/docs/RFC-014-libewe.md`);
the code is [[libewe]].

- ewe gets **its own UI toolkit**, `libewe` (`prj786/libewe`), built on
  **upstream iced 0.14** (crates.io, MIT) — the way System76 built
  libcosmic for COSMIC, but **not on libcosmic**: libcosmic is git-only (no
  crates.io releases), rides a fork of iced 790 commits behind upstream,
  pulls 55 crates from 12 git repos, and brings COSMIC's own theme, config
  and fonts — a second source of looks and settings beside
  `theme-tokens.json` and `ewe.conf`.
- **The look comes from the shell's own token file**
  (`~/.config/quickshell/theme-tokens.json`, written by `ewe-theme`), read
  and watched by the toolkit-free crate `ewe-tokens`; every iced widget is
  drawn through ewe classes (roles, not values). No copy of `tokens.css` in
  app repos.
- **ewe's apps will be rebuilt on it, one at a time, later** — the process
  split stands ([[Process Split — Shell vs Apps]]: the shell stays QML, the
  big UIs stay separate processes); what changes, app by app, is their
  toolkit: Tauri + a web view → libewe. Proposed order (RFC-014 §6): ewe
  Sync first, then Settings, Komble, Safe, Mobile, Files/Viewer; Mail and
  Player last (HTML bodies, video, PDFs need a backend spike each). The
  owner picked **ewe Files first** (2026-12-05) — released 2026-12-06 in
  ewe-apps 0.8.0-beta ([[ewe Files Is a libewe App — drawn in software]],
  decision 93).
- Layer-shell surfaces stay in the shell (house rule 3); libewe makes
  windows only.

## Where the move stands (2026-12-14)

RFC-014 §1 names nine windowed apps. **All nine are on libewe** once ewe Mail 0.2.0-beta ships
(@@MAIL020@@):

| app | on libewe since | released | decision |
|---|---|---|---|
| ewe Files | ewe-apps 0.8.0-beta | 2026-12-06 | 93, [[ewe Files Is a libewe App — drawn in software]] |
| ewe Sync | 0.19.0-beta | 2026-12-06 | — ([[ewe-sync]]) |
| Komble | 0.29.0-beta | 2026-12-07 | — ([[Komble]]) |
| ewe Settings | 0.28.0-beta | 2026-12-13 | 95, [[ewe Settings Is a libewe App — one writer, the shell's display file]] |
| Safe's window | 0.6.0-beta | 2026-12-14 | 99, [[Safe's Window Is a libewe App — the prompts fail closed]] |
| ewe Mobile | 0.3.0-beta | 2026-12-14 | 100, [[ewe Mobile Is a libewe App — a look grants nothing]] |
| ewe Viewer | ewe-apps 0.9.0-beta | 2026-12-14 | 101, [[ewe Viewer Is a libewe App — poppler and Blitz]] |
| ewe Player | ewe-apps 0.9.0-beta | 2026-12-14 | 102, [[ewe Player Is a libewe App — the video under the window]] |
| ewe Mail | 0.2.0-beta | 2026-12-14 (@@MAIL020@@) | 103, [[ewe Mail Is a libewe App — Blitz behind one gate]] |

Every app keeps its last Tauri commit as the tag `tauri-final`. The web-content spikes chose
**Blitz** (`=0.3.0-beta.7`) for HTML (Mail's bodies, the Viewer's books and Word files),
**poppler-glib** for PDFs and **GStreamer → `waylandsink`** on a sub-surface for video.

**What is left:** RFC-014 Phase 5, the clean-up "when no Tauri app is left" — drop the
`tokens.css` copies and `check-tokens.sh`'s app half. One Tauri app is still in the workspace,
outside RFC-014's list: **the ewe-os installer** (`ewe-os/installer/src-tauri`). It is not
planned for a port yet. ewe Web is Firefox (RFC-013), not part of this.

## Why

One web engine per app is the floor of our memory use (Komble 340 MB PSS
vs 86 MB for a libewe window, measured 2026-12-05), the design system is
copied into nine repos, and web-view quirks (dialog blinks, focus, pickers)
are not ours to fix. A native toolkit with the design system built in gives
one look, live theming like the shell's, and a window in 0.2 s.

## What it costs

- **No screen-reader tree yet** — upstream iced has no accessibility
  (accesskit PRs open); libcosmic's fork has one. Tracked, not forked.
- An iced 0.15 migration is coming (done once, in libewe).
- Apps that need web content, video or PDFs move last.
- iced 0.14's software renderer drew shadows outside the damage; libewe
  carries a patched copy (`third_party/iced_tiny_skia`) that every app on it
  patches in at libewe's rev until iced ships the fix.
- winit 0.30 has no Wayland drag and drop or file clipboard; libewe's
  `transfer` does both itself (2026-12-06, for ewe Files).
- Hyprland 0.57.2 gives a drag and the selection only to a client's
  **first** `wl_data_device`. Since libewe#12 (`ddb04cb`, 2026-12-14) the
  transfer worker is an app's only data device and serves iced's text
  clipboard too, through a patched `clipboard_wayland` that every app
  patches in at libewe's rev ([[Troubleshooting Knowledge]]).

## Licence and visibility (owner, 2026-12-05)

"use gpl. it must be opensource": **GPL-3.0-or-later**, and the repository
is **public from day one** at `github.com/prj786/libewe` (overrides the
private-first rule, like ewe Web). Before any app is ported, the toolkit is
made complete — every app-side card, the capabilities real apps need, and
the developer kit (RFC-014 Phase 1b) — built 2026-12-05. The first app is
**ewe Files** (owner, 2026-12-05: "now try to use libewe for creating
ewe-files"), released 2026-12-06 as ewe-apps 0.8.0-beta on libewe main
`eeac7a1` (decision 93).

## Related

- [[libewe]] · [[ewe Files Is a libewe App — drawn in software]] ·
  [[Design System]] · [[Process Split — Shell vs Apps]] ·
  [[Foundation Choices]] · [[Decision Index]]
