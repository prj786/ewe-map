---
tags:
  - ewe-map
  - decisions
title: ewe Settings Is a libewe App — one writer, the shell's display file
up: "[[Decision Index]]"
---

# ewe Settings is a libewe app — one writer, the shell's display file (95)

**Decided 2026-12-13** (owner: "follow plan and move one repo to libewe … plan next app and
implement it with libewe … ewe-shell we are not improving it here, just apps migration", then
"keep going, then release it so i can test"); **released 2026-12-13 as ewe Settings
0.28.0-beta** (ewe-settings#33, tag `v0.28.0-beta`). The fourth app on [[libewe]], after ewe
Files ([[ewe Files Is a libewe App — drawn in software]], 93), ewe Sync and Komble — the order
of RFC-014 §6 ("Settings, Komble, Safe, Mobile, then Files/Viewer; Mail and Player last"). The
plan, the contract inventory, the parts catalogue, the parity shots and every measurement are in
`ewe-settings/docs/SETTINGS-LIBEWE.md`. The last commit with the Tauri build is the tag
`tauri-final`.

- **ewe Settings leaves Tauri + WebKitGTK + Svelte** and is a native Rust app on libewe (iced
  0.14, drawn by tiny-skia like the other three). The back end moved unchanged into
  `crates/settings-core`; the page's logic (`hypr.js`, `overrides.js`, `animations.js`,
  `search.js` …) is Rust there too, held **byte-identical** to the old JavaScript by 675 parity
  cases (run live under node while the page existed; `expected.json` since).
- **One writer stays one writer.** Settings writes `ewe.conf` through the **installed
  `ewe-conf` program**, as 0.27.1 did — not libewe's in-process `Writer::system()` (the Rust
  ewe-conf of RFC-016, the shell lane's, not switched over in ewe yet). When ewe ships the Rust
  ewe-conf, one line flips. ([[Rules of the House]] rule 1.)
- **`monitors.lua` follows the shell.** Since ewe `89da8ea` (2026-12-05) `HyprMon.qml` writes
  `disabled = false`, `transform` and `mirror = ""` for every enabled output; 0.27.1's
  `hypr.js` did not, so the two writers had drifted (and Settings' "Mirror: Off" might not clear
  a mirror). The port writes what `HyprMon.qml` writes (a test runs the QML's own `luaArgs`
  under node beside an ewe checkout); every other generated file stays byte-identical to
  `hypr.js`.
- **Intended differences from 0.27.1** (safety): the Displays "Keep these display settings?"
  countdown holds the window — no page switch (rail, Ctrl+N, Find, a `--page` hand-off) until
  Keep or Revert, so the automatic revert can't be lost; a second press while a connect or
  toggle runs is ignored; Keyboard and mouse does not go live (no writes) when its per-device
  overrides can't be read; a custom accent is normalised to `#rrggbb` before any write;
  re-picking a select's shown value writes nothing. Custom accent is an in-window hex field (no
  GTK colour chooser — no GTK in a libewe app).
- **Not adopted:** libewe's `ewe-system` (network/Bluetooth/power models) — Settings keeps its
  own back end for parity; a follow-up once the shell lane settles it.
- **Kept for parity, the owner's call:** `hostname_get` returns stdout + stderr, so a refused
  `hostnamectl` shows its error text as the computer's name (fix: stdout + exit status, then
  `/etc/hostname`). **Fixed in 0.29.0-beta** (ewe-settings#34, 2026-12-13).

**Measured** (release, headless cage, 5 runs, against the installed 0.27.1): first frame
132 ms vs 455; PSS 23 MB vs 312 at rest, 27 MB vs 347 after every page; one process instead
of three; binary 18.6 MB stripped (ICU data for dates and numbers compiled in) instead of
8.1 MB + webkit2gtk + gtk3.

## Related

- [[ewe-settings]] · [[libewe]] · [[libewe — ewe's own toolkit on iced]] ·
  [[ewe Files Is a libewe App — drawn in software]] · [[Roadmap and Status]]
