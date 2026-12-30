---
tags:
  - ewe-map
  - component
title: ewe-web
up: "[[Home]]"
---

# ewe Web — ewe's browser on Firefox's engine

`~/Projects/ewe/ewe-web` (the checkout's folder is `ewe-browser-next`;
`ewe-web` links to it) · [github.com/prj786/ewe-web](https://github.com/prj786/ewe-web)
(public, MPL-2.0; renamed from `ewe-browser-next` 2026-12-03).
**0.4.0-beta released 2026-12-30** (Gecko 162.0.2; tag `v0.4.0-beta` on
the merge `1bcf458`): called **Web** in the engine too, Papirus's web browser
icon, the new logo on the home page (decision 108). 0.3.1-beta (2026-12-29, Gecko 162.0.2; tag `v0.3.1-beta` on
the merge `f8bbde3`): the engine moves to Firefox 162; what changed under
ewe's chrome is logged in `ewe-web/docs/UPSTREAM.md`. 0.3.0-beta (2026-12-29,
Gecko 161.0.1; tag `v0.3.0-beta` on the merge `f4808af`): a new home page and Safe as the account manager
([[Safe Is ewe Web's Account Manager]], decision 106). 0.2.0-beta (2026-12-04; tag `v0.2.0-beta` on
the merge `1017bf0`): **ewe's browser** — the pacman package `ewe-web` that
`ewe` 0.54 depends on ([[ewe Web Is the Browser — a pacman package]],
decision 88); 0.1.0-beta (2026-12-03) was an eep app beside the Electron
browser ([[ewe Web — Firefox's engine, an eep app]], decision 87). The plan is RFC-013 (`ewe/docs/RFC-013-browser-engine.md`,
accepted 2026-12-02): fork Firefox's release tarball thinly, ewe's look in
chrome JS/CSS, ewe's logic in a Rust sidecar.

**Since ewe 0.57.1 it is the only browser**: the Electron [[ewe-browser]]
(opt-in from 0.54) is retired — `ewe` replaces it, `[ewe]` dropped it, the
shell, dock 1.7.2, Komble, Player, Settings and Sync know only
Web ([[Every New Install Has ewe's Apps — ewe Browser retired]], decision
104). Web **imports nothing of ewe Browser's yet**: bookmarks, history,
settings and tabs stay in `~/.config/ewe-browser/` and on the account at
`ewe/browser/` (bookmarks would be easy through an HTML file; history needs
Web code). It has **no account sync of its own** yet — Sync's *Sync
now* still writes `~/.local/state/ewe/sync-now` for it to read one day.

It shares nothing with the Electron browser: binary, Wayland app id,
launcher entry and icon `ewe-web`, sidecar `ewe-web-core`, profile
`~/.mozilla/ewe-web`. Spelling: every hunspell dictionary in
`/usr/share/hunspell` (`spellchecker.dictionary_path`); it does not read
`[desktop.language] check_spelling` / `spellcheck` (an open question for
Settings).

## Install and update

**On ewe**: the pacman package `ewe-web` in `[ewe]`, a dependency of `ewe`
(0.54+); `pacman -Syu` updates it. The package is made on the owner's
machine by `tools/package.sh` (`packaging/arch/PKGBUILD`, makepkg on the
AppImage's AppDir — Firefox does not build in CI) and attached to the
release; ewe-repo's publish takes it from the newest release. It conflicts
with `eep-ewe-web` (eep's copy of 0.1.0; pacman offers to remove it — then
`eep remove ewe-web`, or just delete `/Applications/ewe Web.eep`).

**Elsewhere**: `pacman -U` the release's package, or the AppImage through
its eep card (`eep install ewe-web`, eep#10; `source = "appimage"`). Updates
there: the card's `repo` asks `releases/latest`. **Releases must not be
marked pre-release** (`releases/latest` skips them).

## What is in it

| | where (`ewe/chrome/`) |
|---|---|
| start-up, theme, window decoration | `EweBrowser.sys.mjs` |
| the sidecar link | `EweCore.sys.mjs` |
| the sidebar, the command bar, compact, fullscreen, keys | `EweSidebar.sys.mjs`, `ewe.css` |
| **workspaces**, incl. ones that browse from another computer (ewe Share), kept across restarts; `--ewe-remote-workspace` | `EweWorkspaces.sys.mjs`, `EweRemote.sys.mjs` |
| **split view** — drag a tab onto the page; Ctrl ⇧ S; ⇧ ↵ in the command bar | `EweSplit.sys.mjs` |
| Firefox's own pages (Settings, …) in ewe's look, live | `EwePages.sys.mjs`, `pages.css` |
| Peek (Alt-click) | `EwePeek.sys.mjs` |
| **the home page** (about:home, about:newtab): ewe's mark, the command bar's field and list, the most visited, the last pages as cards | `EweHome.sys.mjs`, `home/` |
| **downloads**: a sidebar button with a ring, an ewe panel, the dock's record | `EweDownloads.sys.mjs` |
| Safe: fill, the list by itself on a known site's sign-in form, "Use a strong password", save (also a draft when the page is left) | `actors/`, `EweSafeList.sys.mjs`, `EweSafePrompt.sys.mjs`, `page/` |
| Safe: **sign in with** Google and nine others (the site's own button, then the account); one-time codes, cards and addresses in their fields | `EweSafeSignIn.sys.mjs`, `page/safe/providers.ts`, the sidecar's `wallet.rs` |
| Safe: **the panel** — the key in the bottom row, Ctrl ⇧ X; copies through Safe | `EweSafePanel.sys.mjs` |
| Safe: **passkeys**, Firefox's own WebAuthn for the rest | `EweSafePasskeys.sys.mjs`, `page/safe/page-script.ts`, the sidecar's `passkey.rs` |
| the sidecar: live theme, Safe (drafts), the ewe account, `ewe-remote` | `rust/` → `ewe-web-core` |

The chrome is loaded by Firefox's autoconfig (`ewe.cfg` beside the
binary; it finds `ewe-chrome/` there): no rebuild for a UI change.

## Contracts

- **`$XDG_CONFIG_HOME/ewe-web/downloads.json`** — `{version: 1, entries:
  [{id, url, filename, path, mime, received, total, speed, status,
  started, ended}]}`, newest first, ms, `progressing | paused | completed
  | cancelled | interrupted`; atomic, at most once a second; private
  windows never. Read by [[Dock Plugin]] 1.7.0 (with ewe-browser's until 1.7.2; Web's only since).
- The sidecar reads Sync's `~/.config/ewe/cloud.json` (the account) —
  rule 6: nothing in Web signs in or syncs.
- `--ewe-remote-workspace <computer>` and Ctrl+Alt+→/← — ewe's shell calls
  them ([[Contracts and Public API]], "ewe Web's entry points").
- The pref `ewe.remote.containers` (computer id → container) is bound at
  start-up, before any restored tab: a remote workspace fails closed.

## Build guard

- **A UI release needs no engine build**: `tools/package.sh --engine-of <tag>`
  takes the engine out of that release's package, and refuses when `patches/`,
  `upstream.toml`, `mozconfig/` or `ewe/branding` changed since.
- Firefox masks a notch out of a result's icon (`.urlbarView-favicon`) for its
  badge: `mask: none`, or every icon has a dark dot at its corner.
- `input.autocomplete` is empty for `one-time-code`: read the attribute.
- The sidecar takes Safe's client crate by path (`ewe-safe/crates/client`
  beside the checkout); a worktree under `.wt/` needs a link to one.

- Firefox (161, 162) has **no `Services.search`**: use
  `moz-src:///toolkit/components/search/SearchService.sys.mjs`.
- about:home/newtab: Firefox's own module object is kept (its newtab code
  calls `wrappedJSObject.promiseBuiltInAddonInitialized`); only its
  `newChannel` / `getURIFlags` / `getChromeURI` are ewe's. Replacing the
  component breaks activity stream's start-up.
- A class on the downloads button that the panel also uses (`.ewe-dl`)
  made the button 358 px wide: the button has an id only.
- Marionette's `navigate` never returns for a download: tests load it with
  `loadURI` from chrome.
- Every package needs a **new build ID** (`application.ini`), or profiles
  run the last release's cached chrome scripts; `tools/package.sh` writes one.
- Workspaces: read the saved list and each tab's again on
  `SSWindowRestored` (tabs open before their saved values come back).
- Tab drags: Firefox's strip stops `dragstart` (listen in capture) and
  selects the tab on `mousedown`; `ownerGlobal` is gone in 161.
- Tests never run the real `ewe-remote` (`EWE_REMOTE_BIN` → nothing in
  `tests/marionette.py`).
- `mach package` needs the build's own app name in the tarball glob
  (`ewe-web-*.tar.xz`); the dev build carries 2.6 GB of debug symbols in
  libxul: `tools/package.sh` strips (the AppImage is 97 MB).

## Related

- [[ewe-browser]] · [[eep]] · [[Dock Plugin]] · [[ewe Web — Firefox's engine, an eep app]] ·
  [[ewe Web Is the Browser — a pacman package]] · [[Four Fingers — ewe browser's workspaces]]
