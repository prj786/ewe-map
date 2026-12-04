---
tags:
  - ewe-map
  - decisions
title: ewe Web — Firefox's engine, an eep app
up: "[[Decision Index]]"
---

# ewe Web — Firefox's engine, an eep app

> **Amended 2026-12-04 by decision 88** ([[ewe Web Is the Browser — a pacman package]]):
> ewe Web is ewe's browser now, a pacman package `ewe` depends on; the
> "ships from eep, beside ewe-browser" part below no longer holds.

**Decided 2026-12-03** (owner: "now i want you to add home page ewe like
one simple with search bar and most visited webpages, also its own
download view which will work with dock. after that lets release it. call
it ewe web instead of browser. it should be eep package. so i can install
it here with my os"; decision 87). **Released 2026-12-03** as ewe Web
0.1.0-beta (`prj786/ewe-web`, tag `v0.1.0-beta` on the merge `fd886ec`),
with ewe.dock 1.7.0 (ewe-plugin-dock#6, merge `738256f`) vendored in ewe
0.53.1-beta (ewe#108, tag on the merge `4090548`) and ewe Web in eep's
catalog (eep#10, merge `24babfd`). Builds on RFC-013 (the browser becomes
a Firefox fork, accepted 2026-12-02; its text is
`ewe/docs/RFC-013-browser-engine.md`) and on [[RFC-010 — eep]].

## What was decided

- **The name is ewe Web.** The Firefox-based browser of RFC-013 (built in
  `prj786/ewe-browser-next` until now; the repository is renamed
  `prj786/ewe-web`, GitHub redirects the old address) is **ewe Web**: the
  binary, the Wayland app id, the launcher entry and the icon are
  `ewe-web`, the sidecar is `ewe-web-core`, the profile is its own
  (`<vendor>/ewe-web`, `~/.mozilla/ewe-web`).
- **It ships from eep, not from `[ewe]`.** Asked to "be eep package", ewe
  Web is an eep app: an AppImage (eep's `source = "appimage"`), released on
  GitHub with its card `ewe-web.eep` and `SHA256SUMS`, and listed in eep's
  catalog, so `eep install ewe-web`, Komble and `eep available` offer it
  and the index brings its updates. This replaces RFC-013's earlier answer
  2 ("the browser stays a pacman package, `ewe` depends on it") for now:
  the Electron **ewe Browser stays** what `ewe` depends on and keeps every
  name; ewe Web installs **beside** it.
- **Its home page is ewe's**: about:home and about:newtab are a search
  field (the engine's suggestions) and up to eight tiles of the sites you
  visit most — no activity stream. Settings → Home's Web Search and
  Shortcuts still decide.
- **Its downloads are ewe's, and the dock's**: a sidebar button with a
  progress ring and an ewe panel, and `$XDG_CONFIG_HOME/ewe-web/downloads.json`
  in the Electron browser's format. **ewe Web's own file**, not the
  Electron browser's: the two would overwrite each other's rows. The dock
  (1.7.0) reads both and merges them; a running row brings forward the
  browser it runs in. Private windows' downloads are never written down.
- **The first release is the build without PGO** (owner's pick, asked):
  the optimised build that was already running (JavaScript about a quarter
  slower than stock Firefox on Speedometer); the PGO + LTO recipe
  (`tools/release.sh`, never run yet) is the next release.

## Why

- eep is how apps that are not part of the desktop arrive now
  ([[Apps Live in Applications — libraries do not]]); a browser still in
  beta beside the one `ewe` depends on is exactly that. An AppImage is the
  one eep source that fits a self-built binary: the Nix cache has no ewe
  Web, and eep's AppImage cards already carry `url`, `sha256` and `repo`
  (updates from GitHub releases).
- Two records for the dock, not one shared file: a file with one writer
  stays a contract; a shared one is a race the dock cannot see.

## How (where to look)

- `ewe-web/docs/FEATURES.md` "ewe Web, its home page, its downloads, an
  eep app" — every mechanism, and the tests (home 18, downloads 17 checks).
- `ewe-web/tools/package.sh` — the AppImage (mach package + ewe's chrome +
  the sidecar, stripped, AppImage's type2 runtime 20251108 pinned by
  sha256) and the card.
- [[ewe-web]] — the component note.

## Consequences

- A **GitHub release of ewe Web must not be a pre-release**: eep (client
  and index builder) asks `releases/latest`, which skips pre-releases.
- The card file is `ewe-web.eep`: GitHub turns a space in an asset's name
  into a dot.
- The `[ewe]` package list does not change; `ewe` still depends on
  `ewe-browser`. Moving `$BROWSER`, Super+B and the dock's pins to ewe Web
  is RFC-013's cut-over, not this release.
