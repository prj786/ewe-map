---
tags:
  - ewe-map
  - component
title: ewe-settings
up: "[[Home]]"
---

# ewe-settings — the Settings app

`~/Projects/ewe/ewe-settings` · [github.com/prj786/ewe-settings](https://github.com/prj786/ewe-settings) ·
a native Rust app on [[libewe]] since **0.28.0-beta** (2026-12-13; before that Tauri v2 + Svelte 5 — the tag `tauri-final`;
[[ewe Settings Is a libewe App — one writer, the shell's display file]], decision 95) · **0.29.2-beta released 2026-12-14**
(ewe-settings#37, release run @@SETTINGS_RUN@@: Language → Spell checking no longer says "Not in
ewe Browser yet" — ewe Web checks with `/usr/share/hunspell`, the `BROWSER` list and `in_browser()`
are gone; Power → Gaming's Ultra text names only ewe Sync; [[Every New Install Has ewe's Apps — ewe Browser retired]].
**Open, the owner's call:** *Check spelling as you type* and its language list are read by nothing
since ewe Browser left — ewe Web follows the keys, or the switch goes) · **0.29.1-beta released 2026-12-14**
(ewe-settings#36, merge `3252774`, release run 49222070866: libewe `ddb04cb` — drops and the
clipboard on Hyprland, [[libewe]]) · 0.29.0-beta 2026-12-13 (the Gaming rows, quiet power limits,
the hostname fix) · formerly `hypr-shell-settings` (the package
`provides`/`replaces` the old name and ships a `hypr-settings` symlink)

## On libewe (0.28.0-beta, 2026-12-13)

The fourth libewe app (after ewe Files, ewe Sync, Komble). One cargo workspace:
`crates/settings-core` (the back end, moved unchanged from `src-tauri`, and the old page's
logic in Rust — `hypr`, `overrides`, `animations`, `search`, `net`, `js` for JavaScript's number
and string semantics) and `app/` (the binary `ewe-settings`: a module per page in
`app/src/pages/`, the shared parts in `parts.rs`). The plan, the contract inventory, the
parts catalogue, "How to add a page" and every known difference: `docs/SETTINGS-LIBEWE.md`.

- **Byte-identical files:** 675 parity cases hold every generated file to the old JavaScript
  (`crates/settings-core/tests/hypr_parity.rs`, `tests/parity/expected.json`); `monitors.lua`
  follows the shell's `HyprMon.qml` instead (decision 95).
- **Same contracts:** binary, app id `ewe-settings` (bus name `org.ewe.ewe_settings`), the
  title `ewe Settings` that `hyprland.lua` floats by, the desktop entry, `--page <id>` /
  `--page=<id>` handed to the running window, the files, the `ewe-conf` keys (through the
  installed program), the `qs ipc` verbs.
- **Measured** (release, headless, vs 0.27.1): first frame 132 vs 455 ms; PSS 23 vs 312 MB, 27
  vs 347 after every page; one process instead of three.
- **Tests:** 220 (flows on a recording fake back end: exact calls, secrets in one call each,
  opening a page writes nothing); 197 screenshot scenes × dark/light beside 0.27.1
  (`scripts/scenes.md`, `scripts/shots.sh`, `scripts/side.py`).
- **Intended differences:** the Displays countdown holds the window; busy guards on connect and
  toggles; Keyboard and mouse goes live only with its overrides read; Custom accent is an
  in-window hex field. `hostname_get` showed a refused hostnamectl's error as the name (kept for
  parity in 0.28) — **fixed in 0.29.0-beta** (ewe-settings#34: stdout and the exit status, then
  `/etc/hostname`). **Open:** `ewe-system` not adopted.

## Drops and the clipboard on Hyprland (0.29.1-beta, 2026-12-14)

Only the libewe pin moved: `ddb04cb` (libewe#12) in both libewe lines and `[patch.crates-io]
iced_tiny_skia`, plus the new `[patch.crates-io] clipboard_wayland` at the same rev. libewe's
transfer worker now serves iced's text clipboard, so the app has one `wl_data_device` — Hyprland
gives drags and the selection only to a client's first one. 244 tests. (0.29.1, not 0.28.1:
the hostname fix shipped in 0.29.0, and a 0.28.1 would sort below it in pacman.)

## Power → Gaming and Quiet power limits (0.29.0-beta, 2026-12-13)

For ewe 0.57's games and quiet laptop power ([[Games Behave Like Games]], decision 96;
[[Quiet Laptop Power — the sustained limit follows the profile]], decision 97). On an
older ewe the page keeps the rows it had.

- **Gaming:** Game mode level **Auto** (recommended) / Balanced / Ultra, with a line
  saying what Auto picks here ("Balanced on this laptop: quiet, no performance fan
  curve"); **Games open on** — Auto + each display from `ewe-game status` (name · size
  · Hz); **Open games fullscreen**; **Frame rate cap** — Off / Auto / 30–144 fps with one
  line of advice for the display games open on ("a steady 50 looks smoother than 55–75"),
  dimmed only when it cannot work at all (MangoHud or Steam missing). Each row shows only
  when `ewe-game status` carries its fields.
- **Every game key is one `ewe-conf set desktop.game.<key>`**, read back from `ewe-game
  status` + `ewe-conf get`; `set_conf` never reloads Hyprland for `desktop.game` keys;
  `write_prefs`' absorb leaves out every `game*` key the patch does not set
  (`absorb_payload`), so a stale `"gameLevel": "ultra"` can't be written back.
- **Performance → Quiet power limits** (laptops): a switch bound to `ewe-power set
  auto|off` (never `ewe-conf` directly) showing `mode`; under it `reason` when there is
  one, else the first of `errors`, else the watts while `on`. A refused set
  (`not-applied`, polkit) says so plainly and reads the state again. Left out on a
  desktop or without `ewe-power`.

## Why it is a separate process

The shell itself is Quickshell/QML, and everything that has to be a
Wayland **layer-shell** surface — bar, dock, notifications, OSD, lock —
stays there, because Tauri cannot create layer-shell surfaces at all.

Settings is the one piece that does not need to be a layer surface: it is an
ordinary window. Moving it out keeps a large, rarely-open UI out of the
shell process, **where a QML error takes the whole desktop down with it**.

## How it talks to the shell

It does not. It writes the same files the shell already reads, then asks the
shell to re-read them:

```mermaid
sequenceDiagram
    participant U as you
    participant S as ewe-settings (Tauri)
    participant F as ~/.config/quickshell/user-theme.json
    participant SH as shell (Quickshell)

    U->>S: change the accent
    S->>F: atomic write (temp file + rename), MERGED<br/>(the shell writes this file too)
    S->>SH: qs ipc call settings reload
    SH->>F: re-read, apply live (no relogin)
    Note over S,F: if the shell isn't running,<br/>writes still succeed — they take<br/>effect at the next login
```

That contract has three useful properties: **one source of truth** still
exists, a change **survives a shell restart** for free, and the existing
cloud sync needs no changes — those files are exactly what it already backs
up.

> With [[The One File]] (RFC-001), the UIs persist by writing *through*
> `ewe-conf`; the live-apply path above stays the same.

## Public API

The IPC verbs this app depends on (`reload`, `ping`, `version`) live in
ewe's `Settings.qml`. They are **public API in both directions**: renaming
one breaks an installed binary.

**`ewe-settings --page <id>`** (also `--page=<id>`; 0.24.0-beta, 2026-11-19,
ewe-settings#25) is the other direction's contract: the shell's
`Shell.openSettings(page)` always runs `[settingsAppBin, "--page", page]`
— a running instance receives it through single-instance as the
`open-page` event and `goToPage(id)` (unknown ids ignored); a fresh one
reads it once at mount (`start_page`). Until 0.23 a second `--page` reached
an open window and did nothing.

**Default apps rows** (0.24.0-beta, with [[ewe-apps]]): *Video player*
widened (mp4, mkv, webm, mov, avi, mpeg, wmv), new **Music player** (mp3,
flac, ogg/vorbis, opus, m4a/mp4, aac, wav), **Document viewer**
(`application/pdf`, `application/epub+zip`) and **Archives** (zip, tar, gz,
xz, bz2, 7z, rar, zstd, tar.gz) — each row writes its whole mime list
through `setMimeDefault`, so a user's pick is explicit in `mimeapps.list`
and `ewe-setup`'s seed never overrides it.

## Plugin awareness (0.25, branch `feat/addons`)

Since D10 ([[Plugin Settings Live With the Plugin]], ewe-settings
0.18.0-beta) **no plugin's settings live here** — they are in Komble's
Options dialog. Settings only points there:

- Backend `addons_state` — a cached `ewe-plugin list --json` (5 s cache;
  **legacy fallback**: no `available` key = an older ewe = everything
  counts as installed) and `open_addons(options?)` → `komble --addons`, or
  `komble --options=<id>` with an id.
- **Layout** (was *Layout and dock*): one *Dock* row — "Dock options"
  (opens the Dock's Options) or "Get plugins" when `ewe.dock` is absent; the
  *Top bar* group keeps the core items, **Bar icons** (moved here from
  Appearance — it was in both) and one "Plugins in the bar → Open Plugins"
  row (the per-plugin `plugin:<id>` rows are gone: Show in bar is each
  plugin's switch). **User** has no Mail section (Mail's `notify` is its own
  setting; the account is ewe-sync's) and the dead `mail_login/status/
  logout` backend is gone. **System → Plugins**: "Open Plugins".
- Hints follow what is installed: **Shortcuts** hides a SHORTCUTS.md row or
  heading that names an uninstalled `ewe.*` plugin (Cast, Passwords,
  Screenshots); **Screensaver** mentions Insomnia and **Networking** the VPN
  card only when installed.
- `qs_ipc`: a missing plugin target is **never an error**
  (`ADDON_TARGETS = ["mail"]`); `google` and `cloud` stay core targets.
  Since 2026-10-10 the reply is **stdout only** (stderr appended to it made
  a good `status` unparsable) and a failure is an `Err`.
- **"The shell isn't running"** (2026-10-10): `shell_running` used to be
  asked once, at open — a shell restart at that moment (login, an update, a
  plugin install) left the note up for the window's life. Now it is asked
  on focus and every 10 s while down, needs **two misses** before it shows,
  `qs_call` has a **3 s timeout** and retries **without `--pid`** when the
  pid call fails. The User pane keeps the last good `cloud`/`google` status
  instead of flipping to "isn't running" on one unreadable reply, and shows
  a sync conflict with *Resolve in ewe-sync*.
- **Appearance → Glass and transparency**
  ([[Glass — the slider moves the bar only]]): Glass toggle (returns to the last level, localStorage), Bar
  opacity 10–100 (holds the released value until the write lands), App
  blur, Window transparency (now `set_conf`, dimmed while App blur is on);
  all dimmed with a note while Reduce transparency / Increase contrast
  force them.
- Screensaver pane says **Insomnia** (D5, commit 265b0cc).
- `hypr.js` emits a **guarded** `after_sleep_cmd` (no unconditional dpms-on
  — [[Quiet Lid — touch only a disabled panel]], commit 2e9c698).
- Dev mocks live inline in `dev-mock.html` (`?addons=fresh|dock|legacy`,
  `?komble=0`, `?sync=conflict`, `?shell=down`); `.dev-mock/` is local-only
  (`.git/info/exclude`).
- Depends on the public contract: `komble --addons`, and `list --json`
  fields `available` / `removed` / `plugins[].kinds`
  ([[Contracts and Public API]]).

## Languages (0.26.0-beta, released 2026-11-21)

Branch `feat/media-languages`; decisions 65–67. **Language** is its own
page (id `language`): *Display language* (LANG, `set_locale`), **Spell
checking** (`[desktop.language] spellcheck` / `check_spelling` through
`ewe-conf set`; a name with no dictionary here shows "not on this computer"
with Download / Open Komble; languages Chromium lacks were marked "Not in
ewe Browser yet" until 0.29.2), **Also for your apps** (Firefox / Thunderbird /
LibreOffice packs for the display language, only for installed apps).
Time and place → **Formats** (LC_TIME/NUMERIC/MONETARY/MEASUREMENT/PAPER
from one region; "Applies after you sign out"). Keyboard and mouse →
**Typing in other languages** (`ewe-ime`; the Add sheet shows each
language's download size; "Online suggestions are off").
[[Typing in Other Languages — fcitx5 on demand]] ·
[[Language Lives in Two Places — ewe.conf and the locale]].

## Privileges

No helper and no setuid anything: the files it writes are the user's own.
The few system changes go through **`pkexec`** — one polkit prompt each,
fixed scripts, every value checked first: the time zone, the display
language and the regional formats (`localectl set-locale`, generating the
locale when needed), and on-demand installs — **`install_packages`**
(0.26): official-repo packages of the families `hunspell-*`,
`firefox-i18n-*`, `thunderbird-i18n-*`, `libreoffice-fresh-*` / `-still-*`,
`fcitx5*` only, checked against the sync databases, `pacman -S --needed
--noconfirm`. AUR-only dictionaries open Komble's search instead.

## Version

The footer shows **ewe's** version, not this app's — Settings is part of the
desktop rather than a product with its own release line.

## Related

- [[Desktop Shell]] · [[The One File]] · [[Settings Flow]] ·
  [[System Architecture]]

> **Build guard:** ewe-settings stays an ordinary window in its own
> process, writes atomically and merges, needs no privileges, and never
> renames the `reload`/`ping`/`version` verbs. A missing plugin IPC target
> is never an error; `google`/`cloud` stay core. `install_packages` keeps
> its family allow-list and never builds from the AUR. Rationale:
> [[Process Split — Shell vs Apps]] and [[Contracts and Public API]].
