---
tags:
  - ewe-map
  - component
title: ewe-web
up: "[[Home]]"
---

# ewe Web — ewe's browser on Firefox's engine (an eep app)

`~/Projects/ewe/ewe-web` (the checkout's folder is `ewe-browser-next`;
`ewe-web` links to it) · [github.com/prj786/ewe-web](https://github.com/prj786/ewe-web)
(public, MPL-2.0; renamed from `ewe-browser-next` 2026-12-03).
**0.1.0-beta released 2026-12-03** (Gecko 161.0.1; tag `v0.1.0-beta` on
the merge `fd886ec`; an AppImage + `ewe-web.eep`) — [[ewe Web — Firefox's engine, an eep app]],
decision 87. The plan is RFC-013 (`ewe/docs/RFC-013-browser-engine.md`,
accepted 2026-12-02): fork Firefox's release tarball thinly, ewe's look in
chrome JS/CSS, ewe's logic in a Rust sidecar.

It installs **beside** the Electron [[ewe-browser]] (which `ewe` still
depends on) and shares nothing with it: binary, Wayland app id, launcher
entry and icon `ewe-web`, sidecar `ewe-web-core`, profile
`~/.mozilla/ewe-web`.

## Install and update

An [[eep]] app (`source = "appimage"`): `eep install ewe-web` (eep's
catalog, eep#10), or the release's `ewe-web.eep` dropped into
`/Applications` / `eep add ewe-web.eep`. eep fetches the AppImage, checks
its sha256, unpacks it into `/Applications/ewe Web.eep/app/` and adds the
launcher entry (`eep run ewe-web`). Updates: the index (daily), or the
card's `repo` asks `releases/latest`. **Releases must not be marked
pre-release** (`releases/latest` skips them).

## What is in it

| | where (`ewe/chrome/`) |
|---|---|
| the sidebar, workspaces, the command bar, compact, fullscreen | `EweBrowser.sys.mjs`, `EweSidebar.sys.mjs`, `ewe.css` |
| Firefox's own pages (Settings, …) in ewe's look, live | `EwePages.sys.mjs`, `pages.css` |
| Peek (Alt-click) and split view | `EwePeek.sys.mjs` |
| **the home page** (about:home, about:newtab): a search field + the most visited | `EweHome.sys.mjs`, `home/` |
| **downloads**: a sidebar button with a ring, an ewe panel, the dock's record | `EweDownloads.sys.mjs` |
| Safe (fill, save), remote workspaces | `actors/`, `EweSafe*.sys.mjs`, `EweRemote.sys.mjs` |
| the sidecar: live theme, Safe, the ewe account | `rust/` → `ewe-web-core` |

The chrome is loaded by Firefox's autoconfig (`ewe.cfg` beside the
binary; it finds `ewe-chrome/` there): no rebuild for a UI change.

## Contracts

- **`$XDG_CONFIG_HOME/ewe-web/downloads.json`** — `{version: 1, entries:
  [{id, url, filename, path, mime, received, total, speed, status,
  started, ended}]}`, newest first, ms, `progressing | paused | completed
  | cancelled | interrupted`; atomic, at most once a second; private
  windows never. Read by [[Dock Plugin]] 1.7.0 (with ewe-browser's).
- The sidecar reads ewe Sync's `~/.config/ewe/cloud.json` (the account) —
  rule 6: nothing in ewe Web signs in or syncs.

## Build guard

- Firefox 161 has **no `Services.search`**: use
  `moz-src:///toolkit/components/search/SearchService.sys.mjs`.
- about:home/newtab: Firefox's own module object is kept (its newtab code
  calls `wrappedJSObject.promiseBuiltInAddonInitialized`); only its
  `newChannel` / `getURIFlags` / `getChromeURI` are ewe's. Replacing the
  component breaks activity stream's start-up.
- A class on the downloads button that the panel also uses (`.ewe-dl`)
  made the button 358 px wide: the button has an id only.
- Marionette's `navigate` never returns for a download: tests load it with
  `loadURI` from chrome.
- `mach package` needs the build's own app name in the tarball glob
  (`ewe-web-*.tar.xz`); the dev build carries 2.6 GB of debug symbols in
  libxul: `tools/package.sh` strips (the AppImage is 97 MB).

## Related

- [[ewe-browser]] · [[eep]] · [[Dock Plugin]] · [[ewe Web — Firefox's engine, an eep app]]
