---
tags:
  - ewe-map
  - roadmap
title: Open Questions
up: "[[Home]]"
---

# Open Questions

Deliberately unresolved. When one of these gets an answer, move it to a
decision note (or [[Parked and Rejected Ideas]]) and delete it here.

## Architecture

- **Rust rewrite of ewe-castd?** — parked until profiling demands it.
- **Native QtWebEngine OAuth webview** — browser round-trip works; webview
  stays "a later phase". Still wanted?
- **EDS (evolution-data-server) as a primary calendar source?** — currently
  an optional secondary fallback behind Google/CalDAV.

## Safe, ewe browser and the companion (2026-10-15)

- **ewe browser's Sync and rule 6.** The browser still has its own sync
  switch and *Sync now*: ewe-sync can't start a browser sync yet (its Sync
  now pushes `ewe.conf` and runs folder pairs only). Proposal
  (ewe-browser's `docs/PLAN.md`): a **Browser** row in ewe-sync that reads
  `~/.config/ewe-browser/sync/status.json`, plus an `ewe-browser sync` verb
  (answers the status JSON); then the browser's *Sync now* goes and its
  Sync section says "Managed in ewe Sync". Wanted? — **moot since ewe 0.57.1**: ewe Browser
  is retired; the question is now ewe Web's account sync (below).
- **"find" now means files in the companion** (P2.9): "find my resume"
  searches `$HOME` by name; "search", "google" and "look up" mean the web.
  Is that the split the owner expects?
- **The main `ewe-safe.sock` server has one thread per connection and no
  cap** (the SSH agent's socket has 32). The window and watchers hold
  connections for hours, so a cap needs care. It needs its own change.
- **Safe's merge is per entry, newest wins.** A password changed on two
  machines before they sync: the older one goes to the item's history
  (nothing is lost, but the user may not notice). Passkeys merge on their
  own since ewe-safe#11. A field-level merge for every field?

## Komble

- **AUR search across the whole AUR** — currently known-packages only.
- **Snapshots/rollback** (pacman snapshot tooling) — considered, not scoped.
- **Debian build's remaining features** — which ones translate to Arch at
  all?

## ewe-sync

- **Selective sync inside a folder pair** — "use excludes" today; is the
  UI worth it?
- **Bandwidth limits** — documented limit; does anyone actually need them?
- **Multi-account?** — one Nextcloud account is the model. More than one?

## Plugins (0.25, from the implementation reports)

- **`quickPage.key` reserved set** = `home wifi bt audio cal notifs`; the
  extracted pages use the legacy keys `vpn ssh cast mobile mail`. Should
  the reserved set grow, or stay minimal?
- **`Shell.openSettings(page)`** forwards `--page <name>` — ewe-settings
  does not consume it yet.
- **A `Shell` network-changed signal** would remove the VPN plugin's second
  `nmcli monitor` (core runs one too). Also: a host-level `shown` convention
  for `quick-tile`s (today: hide the parent slot).
- **Core `google status` still reports `mailUnread`/`mailState`** (ewe-settings
  reads them) — drop or proxy to `ewe.mail`? Should ewe-sync poke `mail
  refresh` after a Google sign-in?
- **`autostart.sh` and the phone plugin both start `kdeconnectd`** (both
  guarded) — confirm the duplicate is gone after the carve-out.
- **Komble `plugin_create` KINDS** still list API 2 kinds.
- **`uninstall.sh` never removes `/usr/local/bin/ewe-greeter`.**
- **`ewe-diag` `diag.sh:15`** still runs `~/.config/hypr/scripts/cast-check.sh`
  → must become the plugin path.
- **Package deps split** — D7 keeps them in ewe's `depends`; when do they
  become `optdepends` driven by `requires`?
- **A static `dock-item`** cannot be hidden by the Music/Places `button =
  bar` setting from an installed dock (only `setDockItemShown` at runtime).

## ewe Mobile (after RFC-012)

The nine questions of [[RFC-012 — ewe Mobile, both halves]] are answered.
What is still open:

- ~~**The probes with the phone**~~ — run 2026-11-26 (RFC §7, results in the
  Android app's `docs/PLAN.md`): scrcpy works on Hyprland (lag is the Wi-Fi),
  an app on its own display works on Android 17 (Calculator, Keep, a banking app), the
  debugging link returns by itself after Wireless debugging is toggled and after a
  reboot — so B4 is not needed. **Some banking apps refuse to open while
  Developer options is on**: Screen and Apps cost the owner two of the banking apps they use.
- **The phone as the computer's touchpad on Hyprland** does not work today
  (kdeconnectd logs "Failed to create keymap" when the phone connects; its
  Wayland input goes through the RemoteDesktop portal, which
  xdg-desktop-portal-hyprland is not known to provide) — untraced, its own
  item.
- **Registering with Google's developer verification** (an ID and $25) is
  the owner's call, to be made before the APK goes public.
- **The Remote page has not met a phone that accepts input** — the owner's
  Pixel had KDE Connect's accessibility service off on 2026-11-26 (ewe Mobile
  for Android's service, on since, opened Calculator from the PC).
- **The release key for ewe Mobile for Android** — only debug builds exist; the
  owner makes and stores the key before the first build anyone else installs
  (and the repo goes public with it — GPL).
- **The screen inside ewe Mobile's window** (RFC A3 step 2) — scrcpy's own
  window for now.
- **ewe Mobile's link dropped three times** on the owner's phone while both
  KDE Connect apps were installed (cause not found; the stock app is gone now,
  so watch whether it recurs).

## Desktop

- ~~**Quickshell power menu**~~ — answered in 0.39: Quick settings has a Power page.
- **Text-size beyond 130?** — bar steps icon size at 130; where's the
  ceiling?
- **More accessibility modes** — which remaps does the audit data suggest
  next?
- **Locale after a change: sign-out or reboot?** (2026-11-21) — the session
  runs `/etc/profile`, whose `locale.sh` reads `/etc/locale.conf` only while
  LANG is unset, and PID 1 reads it at boot; ewe Settings says "Applies after
  you sign out" for the display language and Formats. Verify on a real
  machine ([[Language Lives in Two Places — ewe.conf and the locale]]).
- **ewe Browser's dictionaries from Google** (2026-11-21) — Chromium fetches a
  `.bdic` from Google's dictionary server the first time a spelling language is
  used. Keep (as Chrome does), ship `.bdic` files in `[ewe]`, or point
  `setSpellCheckerDictionaryDownloadURL` elsewhere? ([[Spell Checking — hunspell and Chromium]]) —
  **moot since ewe 0.57.1** (ewe Browser retired; ewe Web uses `/usr/share/hunspell`).

## After ewe Browser (2026-12-14, decision 104)

- **ewe Settings' spelling switch** — *Check spelling as you type* and the
  language list write `[desktop.language] check_spelling` / `spellcheck`,
  which nothing reads since the Electron browser left; ewe Web checks with
  every installed hunspell dictionary. (a) ewe Web follows the keys (the
  sidecar maps them to `layout.spellcheckDefault` / `spellchecker.dictionary`)
  and the row says "In ewe Web, …"; or (b) the switch goes and the group
  becomes "the dictionaries on this computer". The owner's call
  (ewe-settings#37).
- **ewe Browser's data in ewe Web** — bookmarks, history, settings and tabs
  stay in `~/.config/ewe-browser/` and on the account (`ewe/browser/`).
  Import bookmarks (easy, an HTML file) and history (needs ewe Web code)? And
  does ewe Web get account sync of its own (rule 6: following the account,
  no button)?
- **The callers left** — ewe Mobile's *Watch on phone* (`ewe-browser tabs`)
  needs an ewe Web source for the page's address; Shaun's `browser.rs`, its
  knowledge pack and the `ewe.companion` description; `sync.browser` in
  libewe's ewe-conf schema (drop, or keep for ewe Web's sync).

## Distro

- **Standalone release shape** — versioning, ISO cadence, upgrade story for
  beta installs.
- **CASA verification budget** — only if ewe ever outgrows 100 Google mail
  test-users (see [[RFC-002 — Auth Broker]]).

## Method

- How much of `docs/MANUAL.md` migrates to the website vs stays in-repo.

## Related

- [[Decision Index]] · [[Roadmap and Status]] · [[Parked and Rejected Ideas]]
