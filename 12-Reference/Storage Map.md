---
tags:
  - ewe-map
  - reference
title: Storage Map
up: "[[Home]]"
---

# Storage Map — where every byte lives

The complete file geography. "Generated" means: build artifact, never edit
by hand (rule 9, [[Rules of the House]]).

```mermaid
flowchart TB
    subgraph CFG["~/.config"]
        EWE["ewe/"] --> CONF["ewe.conf — THE one file"]
        EWE --> CLOUD["cloud.json — account facts (non-secret)"]
        EWE --> PLUGS["plugins/<id>/ — plugin + add-on code<br/>(source bundled | git url | local)<br/>never synced, never touched by upgrades"]
        EWE --> RCLONE["rclone-nextcloud.conf (0600)"]
        HYPR["hypr/"] --> HYPRLUA["hyprland.lua (+colors.lua) — source, user-editable"]
        HYPR --> GEN["generated/* — user.lua · input.lua · monitors.lua ·<br/>wallpapers.conf · hypridle.conf · windowrules.lua ·<br/>animations.lua · plugin-keybinds.lua · kb-per-window.disabled"]
        QS["quickshell/"] --> QSJ["user-theme.json · animations.json ·<br/>window-rules.json · display-profiles.json ·<br/>input-devices.json · startup-apps.json ·<br/>places.json (ewe.places ↔ apps.places) ·<br/>kdeconnect-state.json (ewe.phone) ·<br/>mail-state.json · google-mail.json (ewe.mail) ·<br/>ssh-browse/ (ewe.ssh) · google-* (gitignored)"]
    end
    subgraph STATE["~/.local/state/ewe"]
        SYNC["sync.json — the sync record (ETag) = the conflict rule"]
        FOLD["ewe-sync.json — folder state (paths, pauses, runs) ·<br/>sync-folders.json — the connected folders, for every app ·<br/>sync-now — the Sync now nudge · nextcloud-app/ (2026-10-31)"]
        BOOTS["plugin-boots.json — crash guard counter"]
        MIGR["addons-migrated — JSON list of add-on ids<br/>already considered (0.25, local, never synced)"]
        PSTATE["plugins/<id>/ — a plugin's own stateDir (0.25)"]
        CAST["cast.log — cast debug trace (ewe.cast legacy path)"]
        COMP["companion/companion.db (+ -wal/-shm) — the companion's history,<br/>sessions, cards, timers (002, 0.2.0-beta), memories (003, 0.3),<br/>the Assistant (004, 0.4), setup ideas (005, 0.5) (SQLite, per machine, never synced; RFC-007)"]
        SAFE["safe/ — sync.json · cache/passwords.kdbx (encrypted) ·<br/>backups/ (20, encrypted) · machine.json ·<br/>ssh-public.json (0.2.0-beta: public keys only, 0600)<br/>(RFC-008, never synced)"]
    end
    subgraph RUN["$XDG_RUNTIME_DIR"]
        CSOCK["ewe-companion.sock (0600, SO_PEERCRED) — ewe-companiond"]
        SSOCK["ewe-safe.sock (0600, SO_PEERCRED) — ewe-safed"]
        SSHSOCK["ewe-safe-ssh.sock (0600, SO_PEERCRED) — Safe's SSH agent (Safe 0.2.0-beta)"]
        BSOCK["ewe-browser-HASH.sock (0600) — ewe browser's CLI (0.2.0-beta)"]
        KSOCK["kitty-<pid>.sock — kitty remote control (socket-only)"]
    end
    subgraph BROWSER["~/.config/ewe-browser (ewe browser's profile)"]
        BHIST["history.db — SQLite (0.2.0-beta; was history.json, kept as .bak)"]
        BSYNC["sync/ — status.json (for ewe-sync) · machine-id ·<br/>tabs-remote.json · *.base.json"]
        BPRIV["permissions.json — site decisions · site-search.json —<br/>learned OpenSearch templates (0.4.0-beta, never synced)"]
    end
    subgraph KEYRING["Secret Service keyring"]
        KC["service ewe-cloud — Nextcloud app password"]
        KG["Google refresh token — ewe-auth only"]
    end
    subgraph SYSTEM["system"]
        PAY["/usr/share/ewe — the payload (package)<br/>plugins/<id>/ + bundle.json = the 14 plugins (0.25; Safe since 0.27)"]
        GREET["/usr/local/bin/ewe-greeter — refreshed by post_upgrade (0.25)"]
        FONTS["/usr/share/fonts/ewe/ — Geist (greeter reads no dotfiles)"]
        OAUTH["/usr/share/ewe/system/oauth-client.json — shipped Google client"]
    end
```

## Details worth memorising

- **User-state seeding**: `*.default` files (committed) seed their
  gitignored runtime counterparts only when missing
  (`user-theme.json`, `pinned-apps.json`, `places.json`,
  `hypr/generated/user.lua`). Edit the `.default`; never commit the runtime
  file.
- **systemd user units are copied, not symlinked** (the dotfile farm
  symlinks everything else; `link_tree` backs up real dirs to
  `<dest>.bak.<RUN_STAMP>` first).
- **Google caches** (`google-profile/events/mail.json` etc.) are
  non-secret and gitignored; the refresh token is keyring-only.
- **Nextcloud account layout** (remote): `ewe/ewe.conf`,
  `ewe/ewe.conf.meta.json`, `ewe/machines/<id>.json` (was `<name>.json`
  until the 2026-11-01 fix — two computers with one hostname overwrote each
  other), `ewe/remote/<id>.json` (RFC-009, discovery only); folder pairs
  anywhere in the account. `<id>` = first 16 hex of
  sha256("ewe:" + /etc/machine-id), the same in ewe-sync and ewe-remote.
- **Remote (RFC-009)**: `~/.local/share/ewe/remote/` (0700) holds
  `host_ed25519` (the sharing host key), `id_ed25519` (this computer's
  client key — never leaves it), `authorized_keys` (who may log in here;
  first line = the pairing key's forced command), `sshd_config` (generated
  every start), `code` (0600), `pairing.json` (fails/last), `computers.json`
  (who we paired with), `known_hosts` (pinned as `ewe-<id>`), `ssh_config`,
  `registry.json` (cache), `published.json`; runtime
  `$XDG_RUNTIME_DIR/ewe-remote/` (sshd pid, tunnels.json, ControlMaster
  sockets). Unit: `~/.config/systemd/user/ewe-remote-sshd.service` (copied by
  `lib/deploy.sh`, enabled only by `ewe-remote share on`).
- **Plugin code is outside the payload** — upgrades never touch it; the
  payload's `plugins/<id>/` copies are the **plugins**, installed on
  request (`ewe-plugin install`), once for upgraders (`migrate`), refreshed
  only on version change ([[Add-ons — vendored payload and bundle.json]]).
- **Plugins keep the state paths the built-ins used** (`places.json`,
  `kdeconnect-state.json`, `mail-state.json`, `google-mail.json`,
  `ssh-browse/`) so an upgrade loses nothing; new plugin-private state goes
  in the injected `stateDir` (`~/.local/state/ewe/plugins/<id>/`).
- **`commands-allowed.json`** and **`tidy-offered.json`** in `~/.local/state/ewe/` (ewe 0.61) are
  this computer's own answers and must never sync: which commands from the account may run here, and
  which leftover packages were already asked about.
- **`addons-migrated`** is per machine — it must never move into `ewe.conf`
  ([[Add-ons — one-time migration for upgraders]]). The same goes for
  **`~/.local/state/ewe/default-apps-0.44.done`** (0.44): the marker of the
  one-time move from Nemo/Engrampa/imv/Zathura/mpv defaults to Files /
  Viewer / Player in `~/.config/mimeapps.list` — local, never synced;
  delete it to re-run `_mime_take` ([[ewe's Own Apps — Files, Player, Viewer]]).
- **`.dev-mock/`** folders in the Tauri repos hold mock data for frontend
  work — not shipped.
- **Safe** ([[ewe-safe]]): the safe itself is one encrypted KDBX file in its
  place (`ewe/safe/passwords.kdbx` in the account, or
  `~/.local/share/ewe/safe/passwords.kdbx` for this computer only); its
  per-machine cache, backups and `sync.json` live in
  `~/.local/state/ewe/safe/`; its non-secret settings are `[safe]` in
  `ewe.conf`. The master password is never stored.
- **Safe's SSH agent** (Safe 0.2.0-beta, released 2026-10-15):
  `ssh-public.json` in `~/.local/state/ewe/safe/` lets the agent list keys
  while the safe is locked (public keys and titles only, written only while
  the agent is on); `ewe-safe ssh enable` writes
  `~/.config/environment.d/90-ewe-safe-ssh.conf` (`SSH_AUTH_SOCK`). The
  private keys stay inside the KDBX file. **Since Safe 0.4.0-beta (the SSH
  gate, building):** two lines on top of `~/.ssh/config` (`Include
  ~/.ssh/ewe-safe/config`; a one-time `~/.ssh/config.before-safe`) and
  Safe's own `~/.ssh/ewe-safe/` (`config` = `Host *` → Safe's agent +
  `known_hosts`; `key-<tag>.pub` public key files; `known_hosts` of GitHub,
  GitLab, Bitbucket, Azure DevOps, Codeberg; `allowed_signers` for commit
  signing); `ssh-used.json` (last use per key: fingerprint, time, program)
  in `~/.local/state/ewe/safe/`. Rebuilt on every computer from the safe.
- **Safe's login unlock and keyring** (Safe 0.3.0-beta, 2026-10-18), all
  in `~/.local/state/ewe/safe/`, `0600`, never synced: `login.key` (W under
  Argon2id of the login password), `master.wrap` (the master password under
  W, only while login unlock is on), `keyring.safe` + `keyring.index` and
  the marker `keyring.on` (only after the parked `keyring adopt`). The
  carrier is one item in gnome-keyring's `login` keyring ("Safe — unlock key
  for this computer", `application=ewe-safe`). Cards and addresses live in
  the KDBX file like every item.
- **ewe browser** (retired in ewe 0.57.1 — the profile stays, nothing reads it but a
  future import; the dock stopped reading its `downloads.json` in 1.7.2) keeps its profile in `~/.config/ewe-browser/` (not
  `ewe.conf`). Its `downloads.json` (`{version: 1, entries: [{id, url,
  filename, path, mime, received, total, speed, status, started, ended}]}`,
  newest first, ms, ≤ 200, atomic writes ≤ 1/s) is **read by the dock**
  since Dock 1.2.0 — a cross-repo contract: keep the path and the fields.
  The dock's "Clear" mark is `~/.local/state/ewe/dock-downloads.json`
  (`{clearedAt: ms}`, local, never synced). **Web** ([[ewe-web]],
  0.1.0-beta) keeps its profile in `~/.config/mozilla/ewe-web/` (where it is on the
  owner's desktop, 2026-12-18 — there is no `~/.mozilla/ewe-web/` there, the
  path ewe's `CLAUDE.md` still names) and writes its
  own `~/.config/ewe-web/downloads.json` in the same format (finished
  downloads kept ≤ 200 until Clear; private windows never) — the dock reads
  both since 1.7.0. Synced through the account: `ewe/browser/bookmarks.json`,
  `history.json` (with clear records since 0.2.0-beta), `settings.json`,
  and `tabs-<id>.json` per machine (since 0.2.0-beta). See
  [[Browser History — SQLite, synced clear records]]. Since 0.4.0-beta the
  profile also holds `permissions.json` (Allow / Block per top-level site,
  1000 origins — [[Site Permissions — ask per site]]) and
  `site-search.json` (OpenSearch templates learned on visited pages, 500
  hosts); neither syncs, nor do the Privacy and security settings.
- **The companion keeps its own state** in `~/.local/state/ewe/companion/`
  (`companion.db`, 30-day retention), not in `ewe.conf`: history is per
  machine. Since 0.2.0-beta it also keeps timers and reminders there
  (migration `002_timers`, 50 waiting at most), so they survive a restart.
  What the user asks Shaun to remember is `003_memory` (0.3, 100 at most,
  secrets refused); it goes to the chosen provider with each question.
  The Assistant (decision 94, 0.4.0-beta, 2026-12-12) keeps its
  switch, schedule, connectors, routines, runs (summaries, 30 days),
  suggestions, Always-allow rules and the gate's log (tool and decision,
  never the input) in `004_assistant`, per machine on purpose; its runs
  start in the empty `assistant-home/` beside the store.
  Shaun 0.5 (decision 98, 2026-12-13) adds `005_advisor`: the setup ideas
  (`advisor_kv`: the list, `checked_ms`, `advised_version` — the ewe version
  last looked at), "Don't suggest again" by id (`advice_never`), and
  `assistant_items.command` (a suggestion that is a command — never its
  output). What a watched command printed lives only in
  `$XDG_RUNTIME_DIR/ewe-companion/jobs/` (tmpfs, 0700), cleaned, for three
  hours; a terminal's raw log and its typed-input log are deleted when it
  ends — never in companion.db, never in a log.
  The user's own notes for Shaun are plain files in `~/Documents/Shaun`
  (0.3.0-beta, `EWE_COMPANION_NOTES`; `.md`/`.txt`, written by the user or
  by "learn this: …"): Shaun reads and indexes them, never syncs them. Its synced, non-secret prefs are `[companion]` in `ewe.conf`
  (`ewe-conf` domain `companion`, applies nothing); API keys (P4) go in the
  keyring, never the file.

## Games and quiet laptop power (0.57, released 2026-12-14)

| Path | What |
|---|---|
| `$XDG_RUNTIME_DIR/ewe/game.json` (+ `.lock`) | game mode's one state (0.42); `game-windows.json` (windows placed this session) and `game-vrr.json` (each connector's VRR) beside it — gone at power-off |
| `$XDG_STATE_HOME/ewe/game-windowed.json` | the games you keep windowed (app id + first class); per machine, never synced |
| `$XDG_STATE_HOME/ewe/mangohud.conf` | the frame cap MangoHud follows (`fps_limit`, `no_display`); stays at 0 when off |
| `~/.local/bin/steam` · `~/.local/share/applications/steam.desktop` | the frame cap's way into Steam, only while `fps_cap` is on, each with ewe's mark — eep's hidden copy is eep's |
| `$XDG_STATE_HOME/ewe/game-trace-<time>.jsonl` | `ewe-game trace`'s recordings |
| `/var/lib/ewe-power/mode` · `enabled-once` | quiet power's system side: `off` recorded by an upgrade (absent = auto); enabled once ([[Quiet Laptop Power — the sustained limit follows the profile]]) |
| `/run/ewe-power/state.json` | the firmware's power limits found before ewe's first write this boot (0644) |
| `$XDG_RUNTIME_DIR/ewe/power-follow.json` | a change the system side refused (polkit), until it matches |
| `ewe.conf` `[desktop.game]` · `[system.power]` | the person's choices; `desktop.game.display` and all of `[system]` stay on this machine |

## The file picker (0.48, released 2026-11-22)

- **Routing is per user**: `~/.config/xdg-desktop-portal/hyprland-portals.conf`
  (a link into the payload), `~/.local/share/xdg-desktop-portal/portals/ewe.portal`,
  `~/.local/share/dbus-1/services/org.freedesktop.impl.portal.desktop.ewe.service`,
  `~/.config/systemd/user/ewe-portal.service`, `~/.local/bin/ewe-portal` — all
  from `deploy_portal`, no root. A request lives in
  `$XDG_RUNTIME_DIR/ewe-portal/<id>.json` until answered; what the picker
  remembers (last folder per app, list or grid, hidden files, sort) is
  `~/.local/state/ewe/filepicker.json` — local, never synced
  ([[RFC-011 — One File Picker]]).

## The media + languages wave (0.46, released 2026-11-21)

- **fcitx5** (only once someone adds a language): `~/.config/fcitx5/`
  (`profile`, `config`, `conf/classicui.conf`, `conf/pinyin.conf`) and
  `~/.local/share/fcitx5/themes/ewe/` — written by `ewe-ime apply`;
  `~/.config/hypr/generated/ime.env`; a marked block in the
  Chromium/Electron `*-flags.conf` files; `~/.cache/ewe/ime-sizes.json`.
  `[desktop.ime]` in ewe.conf is the truth; everything else is regenerated.
- **Spelling:** `[desktop.language]` in ewe.conf; dictionaries in
  `/usr/share/hunspell` (packages); ewe Browser's `.bdic` files and
  `spelling-ignored.json` in `~/.config/ewe-browser/`.
- **Caches:** `$XDG_CACHE_HOME/ewe/desktop-entries/applications/` (LF copies
  of CRLF `.desktop` files), `$XDG_CACHE_HOME/ewe-apps/pictures/` (HEIC as
  JPEG, LRU 512 MB).
- **Not ewe's, written by Komble on request:**
  `~/.config/stremio-enhanced/streamingserver/server.js`.
- The locale (display language, Formats) is `/etc/locale.conf` —
  `localectl`, never ewe.conf.

## Related

- [[Contracts and Public API]] · [[The One File]] · [[Account and Sync]] ·
  [[Plugin System]]

## Mobile and the phone (0.2, 2026-11-26)

| Path | What |
|---|---|
| `$XDG_CACHE_HOME/ewe-mobile/<deviceId>/apps.json` + `icons/<package>.png` | the phone's apps (contract C2) — written by Mobile and the ewe.phone bridge, read by the dock popup, the launcher entries and the Apps page; cache, atomic, an app that left the list loses its icon |
| `~/.local/share/applications/ewe-mobile-app-<package>.desktop` · `ewe-mobile-screen.desktop` | the phone's apps as launcher entries (C4), `X-Eep-Skip=true`, `X-Ewe-Mobile-App=<deviceId>`; Mobile deletes them when the app leaves the list or the phone is unpaired |
| `~/.local/share/applications/` copies marked `X-Ewe-Phone-Hides=1`; `~/.local/state/ewe-phone/backup/` | KDE Connect's hidden launcher entries (`hide_kdeconnect`) and a user's own entry of the same name, kept byte for byte; `show` puts everything back |

## eep (0.1 → 0.6)

| Path | What |
|---|---|
| `/Applications/<Name>.eep/` (eep 0.5) | an installed app: a folder of root's — `card.toml` + the app's own files (`usr/…` for an app of Arch's repositories, `app/` for an AppImage or an app made from an archive) |
| `/Applications/<Name>.eep` (eep 0.5) | a card FILE: a found app (`source = "system"`), an app from the Nix cache, JetBrains Toolbox. `/Applications` itself is made by eep's package (tmpfiles: root's, 1777, sticky); a card or `.AppImage` dropped in is a request to install. Until eep 0.4 the cards lived in `~/Applications` (eep moves them over) |
| `/usr/…` links into `/Applications/<Name>.eep/` | owned by the twin package `eep-<id>` (pacman); `/var/lib/eep/twins` (0700) is where the helper builds them |
| `/etc/eep/config.toml` | the server, `pacman_repos` (the repositories an app may come from), `find_apps` |
| `~/.local/state/eep/` | `roots/` (GC roots), `lock`, the crash journal, `found.json` (found apps: `{id: {entry, hidden}}`) |
| `~/.local/share/eep/` | `icons/`, `bin/` + `shims/` (PATH), `hidden/` (a user's own launcher entries while their app is hidden), `appimage/<id>/<key>/` (eep 0.4's per-user unpacked AppImages; since 0.6 only JetBrains Toolbox, which updates itself: `appimage/jetbrains-toolbox/<key>/`) |
| `~/.local/share/JetBrains/Toolbox/state.json` | Toolbox's own — eep reads the names and versions of the IDEs it installed (cards `from = "toolbox"`, 0.6) |
| `~/.local/share/applications/*.desktop` with `X-Eep-Id` / `X-Eep-Hides` | eep's launcher entries / the copies that hide found apps |
| `~/.cache/eep/` | index, icons cache, `updates.json` |
| `/var/cache/eep/local` (1777), `/var/tmp/eep/<uid>` (0700, 0.2) | the local binary cache for patched pieces; each user's private patch scratch space |
| `/var/lib/eep/opengl-driver` → `/run/opengl-driver` | the Mesa driver farm for Nix apps (root's driver timer) |

## Calendar (ewe-calendar 0.1.0-beta, built 2027-01-01, not released)

| Path | What |
|---|---|
| `$XDG_CACHE_HOME/ewe-calendar/calendar.sqlite` | what can be read again from the servers: the events as they were written, ETags, sync tokens. Can be deleted |
| `$XDG_STATE_HOME/ewe-calendar/queue.sqlite` | changes not sent yet. **Never delete it** |
| `$XDG_DATA_HOME/ewe-calendar/<name>/<uid>.ics` | the calendars on this computer, one event per file, with `displayname` and `color` files. The person's data |
| `$XDG_RUNTIME_DIR/ewe-calendar/` | the lock: one sync at a time across the window and `--agenda` |

See [[ewe Calendar]].

## libewe apps (libewe 0.1.0-alpha.1 — the first: Files, ewe-apps 0.8.0-beta, 2026-12-06; all of RFC-014's apps since 2026-12-14)

| Path | What |
|---|---|
| `~/.config/quickshell/theme-tokens.json` | READ by every libewe app (crate `ewe-tokens`) and watched for live theme changes; written only by `ewe-theme` |
| `~/.config/ewe/ewe.conf` | READ by `ewe-desktop::conf` by dotted key; every write goes through `ewe-conf set` (rule 1); a key or value naming a secret is refused before `ewe-conf` runs |
| `$XDG_STATE_HOME/<app id>/` | the app's own state that must not sync (window size, last page) — JSON, atomic writes |
| `$XDG_STATE_HOME/ewe-files-app/prefs.json` (ewe-apps 0.8) | Files' view prefs — view, sort, hidden, zoom, per-folder views, places and preview shown; local, never synced. The Tauri 0.7 kept them in the web view's localStorage and they are not carried over |
| `$XDG_STATE_HOME/ewe-mobile/device.json` · `screen.json` (Mobile 0.3) | the phone in use and the Screen options; 0.2.x's (WebKit localStorage) are not carried over |
| `$XDG_STATE_HOME/ewe-viewer/settings.json` (ewe-apps 0.9) | Viewer's small settings (PDF sidebar, night mode, book theme …); 0.8.1's (WebKit localStorage) are not carried over. Reading places stay in `$XDG_DATA_HOME/ewe-viewer/positions.json` (the same file as 0.8.1) |
| `$XDG_STATE_HOME/ewe-player/state.json` · `imported.json` (ewe-apps 0.9) | Player's prefs and resume positions; 0.8.1's are imported once, read-only, from WebKit's localStorage (SQLite); `imported.json` says it was tried |
| `$XDG_STATE_HOME/ewe-mail-app/drafts.json` (Mail 0.2) | unsent drafts (0600, at most 20, never attachment tokens); 0.1.x's (WebKit localStorage) imported once |
| journal, `SYSLOG_IDENTIFIER=<app id>` | a libewe app's panic (`journalctl -t <app id> -p crit`); Safe's window logs as `ewe-safe`, its prompts as `ewe-safe-unlock` |
| embedded catalogues + `<XDG data dir>/ewe/i18n/<lang>/<domain>.ftl` | Fluent translations (`ewe::tr!`); the folder overrides or adds a language without a rebuild; libewe's own domain is `libewe` |
| D-Bus `org.ewe.<app id, '-'→'_'>` | the single-instance name (see [[Contracts and Public API]]) |

## Mail (2026-11-27 — Mail 0.1.0-beta, ewe 0.51.0-beta)

| Path | What |
|---|---|
| `$XDG_CACHE_HOME/ewe-mail/mail.sqlite` | the app's cache: conversation rows, the Gmail `historyId` / IMAP `UIDVALIDITY` + highest UID per folder, the last 500 opened messages (parsed), people seen, trusted senders. Deleting it loses only time; an account that left the list has its rows dropped at the next start |
| `$XDG_CACHE_HOME/ewe-mail/open/<random>/` | an attachment opened with "Open" (mode 0600, cleaned name); never a runnable type |
| `ewe.conf` `accounts.mail` · `[mail]` | the accounts (no password) and Mail's three settings, through `ewe-conf` (store-only domains) |
| keyring `service ewe-mail host <host> user <user>` (SMTP: `host <smtp_host> user <smtp_user>`) | the mailbox passwords; read by the app with `secret-tool`, kept in Rust memory only |
| the webview's localStorage (0.1.x) | unsent drafts (a per-viewer convenience, nothing else); since 0.2.0 `$XDG_STATE_HOME/ewe-mail-app/drafts.json` (above) |
| `~/.config/quickshell/mail-state.json` · `google-mail.json` | still the **plugin's** (cursors, the notified set); the app does not read them |

See [[ewe Mail]].
