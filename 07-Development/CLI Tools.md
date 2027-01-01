---
tags:
  - ewe-map
  - development
title: CLI Tools
up: "[[Home]]"
---

# CLI Tools — every GUI is a front end

> Every graphical thing here is a front end to one of these, so anything
> you can click, you can script — and debug by running the same command
> yourself.

All in `ewe/bin/`. Every one prints JSON and exits 0, so callers never hang
on them.

```mermaid
flowchart TB
    GUI1["shell panels"] --> TOOLS["ewe/bin/*"]
    GUI2["ewe-settings"] --> TOOLS
    GUI3["Komble"] --> TOOLS
    GUI4["ewe-sync"] --> TOOLS
    TOOLS --> CONF["ewe-conf"]
    TOOLS --> PLUG["ewe-plugin"]
    TOOLS --> AUTH["ewe-auth"]
    TOOLS --> DRIVE["ewe-drive"]
    TOOLS --> SETUP["ewe-setup"]
    TOOLS --> PICK["ewe-share-picker"]
    AUTH --> KEY["keyring (the only thing<br/>that touches the refresh token)"]
```

## The roster

| tool | job | verbs |
|---|---|---|
| **`ewe-conf`** | [[The One File]] — the only writer | `get` · `set` · `dump` · `import` · `apply` · `push` · `pull` · `path` · `sync-status` |
| **`ewe-plugin`** | [[Plugin System]] — plugins and the plugins | `add` · `list [--json]` · `info` · **`install <id>`** · **`migrate [--fresh]`** (0.25) · `enable` · `disable` · `update` · `remove` · `restore` · `validate` · `seed` · `path` · `create` · `dev` · `place` · `set` · `get` |
| **`ewe-auth`** | [[Auth Broker]] — one Google identity for every app | `status` (since 2026-11-27, branch: + `scopes`, `mail: none\|read\|full`; for ewe 0.63, built, not released: + `calendar: none\|read\|full`) · `login [--with-mail]` · `token` · `logout` · `keyring-reset` |
| **`ewe-drive`** | your Drive as a folder (optional Google extra) | `setup` · `mount` · `unmount` · `status` |
| **`ewe-cloud`** | the Nextcloud account tool | `login <server-url> --user <login> --password-stdin` (0.44: the password on stdin, one OCS `getapppassword` request, no redirects — [[Password Sign-in — a reversal]]) · `login <server>` (Login Flow v2, for 2FA/SSO) · `status` · `token` · `avatar` |
| **`ewe-files`** | mount the account at `~/Nextcloud` (rclone remote from keyring) | `setup` · … |
| **`ewe-caldav`** | CalDAV calendar sync for the shell widget; from ewe 0.63 (built, not released) used only on a machine without [[ewe Calendar]] | — |
| **`ewe-mail`** | the IMAP/SMTP accounts and the unread count (the [[Mail Plugin]] stopped calling `status`/`unseen` in 2.0.0); the accounts [[ewe Mail]] reads (many since ewe 0.51.0-beta, 2026-11-27) | `status` · `unseen [--limit N] [--account ID \| --all]` · `accounts` · `login <host> <user> [--port N] [--starttls] [--email E] [--name N] [--smtp-host H] [--smtp-port N] [--smtp-security tls\|starttls] [--smtp-user U]` (password on stdin; tests IMAP and SMTP before storing) · `logout [<id>]` · `set <id> name <v>` · `autoconfig <email>` |
| **`ewe-icons`** (0.58) | [[Icons Follow the Scheme — Papirus, painted by ewe-icons]] — paints Papirus in the scheme's colours | `build [--force]` · `show` |
| **`ewe-cursor`** (0.60) | [[A Click You Feel, Icons That Answer]] — draws the pointer's two click themes from the chosen cursor theme | `build --theme T --size N` · `show` |
| **`ewe-theme`** | [[Theming Pipeline]] — schemes, tokens, imports | `scheme list/show/apply/import/export/set/from-wallpaper/duplicate/remove` · `set overrides.*` · `build` |
| **`ewe-bt`** | bluetooth pairing for the Settings app (same as BtAgent) | — |
| **`ewe-globalshortcuts`** | portal global shortcuts (1Password Quick Access…) | — |
| **`ewe-remote`** | [[RFC-009 — ewe Remote]] — share this computer (a per-user sshd), pair by code, reach your others | `status [--refresh\|--offline]` · `share on\|off` · `code [--new]` · `pair <id\|name\|user@host[:port]> <code>` · `forget` · `revoke` · `disconnect` · `terminal` · `tunnel <id> [--port N]` · `untunnel` · `tunnels` · `publish` · `prepare` (unit ExecStartPre) · `pair-serve` (sshd forced command) |
| **`ewe-tailscale`** | Tailscale for ewe: status + health, one-prompt setup (enable tailscaled, operator = you), sign-in, exit node off | `status` · `setup` · `up [--login-server URL]` · `down` · `logout` · `reconnect` · `exit-node off` |
| **`ewe-game`** | [[Game Mode — one, owned by the desktop]] — game mode, Balanced or Ultra; the tile, Settings, Shaun and GameMode's hooks all use it (0.42). Since 0.57 also [[Games Behave Like Games]]: a game opens on the game display, fullscreen, once; the frame cap | `status` · `on [--level auto\|balanced\|ultra] [--by manual\|window\|gamemode]` · `off [--by …]` · `toggle` · `scan` (the shell, on a window opening, closing or going fullscreen: places a new game) · `setup [--force]` (`~/.config/gamemode.ini`, the frame cap's files) · `trace [--seconds N] [--out FILE]` (0.57: one JSON line a second + a summary, read-only) |
| **`ewe-power`** | [[Quiet Laptop Power — the sustained limit follows the profile]] — an Intel laptop's sustained power limit follows the power profile; the root half is `ewe-power.service` (`/usr/lib/ewe/ewe-power-helper`); Settings → Power and Shaun's setup idea use it (0.57) | `status` (`{ok, supported, reason, on, mode, mechanism, profile, base_w, pl1_w, pl2_w, firmware_pl1_w, firmware_pl2_w, laptop, zones, errors}`) · `set auto\|off` (saves through ewe-conf, then starts `ewe-power-set@<mode>.service`, polkit-allowed) · `sync` (ewe-conf runs it after a `system.power` write) |
| **`ewe-ime`** | [[Typing in Other Languages — fcitx5 on demand]] — fcitx5 on demand; Settings, the bar's layout module and (later) Shaun use it (0.46, built) | `status` · `catalog` · `sizes` · `current` · `add <id>` · `remove <id>` · `enable` · `disable` · `apply [--login]` · `toggle` · `configure` |
| **`ewe-pass`** | the tool behind the [[Passwords Plugin]] picker | `status` (says what it will do and why not) · `unlock` · `lock` (provider `ewe`) · `use-safe` (1.3.0, in ewe 0.28.0-beta: sets `provider = ewe` through `ewe-plugin set`; always exits 0) |
| **`ewe-safe`** | [[ewe-safe]] — Safe, the password manager (its own repo; `docs/PROTOCOL.md` v1) | `status` · `summary` · `init` · `open` · `unlock [--ask]` · `lock` · `list` · `search` · `match` · `show` · `reveal [--json]` · `copy` · `add` · `edit` · `rm` · `restore` · `generate` · `sync` · `place` · `passwd` · `ping` · `version`. **Since 0.2.0-beta:** `read` · `run` · `inject` · `git-credential` (#10; rule-5 exceptions, they copy `op` and git) · `passkey list` (#11) · `ssh list\|add\|new\|adopt\|enable\|disable\|status` (#13) |
| **`ewe-setup`** | per-user deployment of the installed payload | — |
| **`ewe-share-picker`** | the portal's screen-share picker, backed by the shell | — |

**`ewe-mail-app`** (Mail's window; `github.com/prj786/ewe-mail`, public,
released 2026-11-27, preinstalled since ewe 0.51.0-beta; a binary of its own package, not in
`ewe/bin`) — `--version`, `--status` and `--inbox [--limit N]` print one JSON
line and exit 0 and never open a window (`--status` = `{ok,
accounts:[{id,kind,email,state,can_send}]}` from the tools alone: no network;
**`--inbox`**, N 1–50 default 10, is the Mail plugin 2.0.0's one source — every
inbox looked at now, then read from the app's cache: `{ok, unread, accounts,
google, list, fetched_at}`; **public API**); `--open <account> <folder> <id>` opens a message
(the plugin's rows and notifications); `--compose [mailto:…]` and a `mailto:`
address open a new message; a second launch tells the running window
([[ewe Mail]], [[Contracts and Public API]]).

**`ewe-calendar`** (Calendar; `github.com/prj786/ewe-calendar`, its own package,
not in `ewe/bin`; built, not released) — `--version`, `--status` and
`--agenda [--days N] [--cached]` print one JSON line, exit 0 and open no window.
`--agenda` is the shell's calendar source (**public API**). `--new
[YYYY-MM-DD[THH:MM]]`, `--date YYYY-MM-DD`, `--open <event id>` and `<file.ics>`
open the window; a second launch tells the running one
([[ewe Calendar]], [[Contracts and Public API]]).

The website documents each tool: `prj786.github.io/docs/cli/<tool>`.

**`ewe-browser <verb>`** (since ewe browser 0.2.0-beta; `docs/CLI.md`) — not
in `ewe/bin` either: one JSON object, exit 0, 43 tools since 0.4.0-beta
(`tabs`, `history`, `open`, `search`, `play`, `page --text`, `tab …`,
`commands`, …; 0.4.0-beta added `site`, `search --site`, `workspaces`,
`workspace activate|next|prev|create|rename|remove`, `back`, `forward`,
`download open|show`, `open --workspace`), replies with outside text marked
`untrusted`. 0.1.0-beta has none — a verb opens as a page. **Retired with
ewe Browser in ewe 0.57.1** (decision 104): ewe's 4-finger swipe ran
`workspace next|prev` until 0.54; Shaun and Mobile's *Watch on phone*
(`ewe-browser tabs`) still call it and are broken (open)
([[Contracts and Public API]]). Web has no verb CLI ([[ewe-web]]).

Not in `ewe/bin` but equally a contract: **`komble --updates | --settings |
--search[=q] | --addons | --plugins`** (the shell's `Shell.openStore(page)`
and ewe-settings call these — [[Komble]]); **`ewe-settings --page <id>`**
(the shell's `Shell.openSettings(page)`, honoured by a running instance since
0.24 — [[ewe-settings]]).

**The three apps of `ewe-apps`** (0.44, [[ewe-apps]]) — `ewe-files-app`,
`ewe-player`, `ewe-viewer`: `--version` answers
`{"ok":true,"name":"<binary>","product":"ewe …","version":"0.1.0-beta"}`;
flags are `--key=value` only. ewe's launcher runs `ewe-files-app
--open-with=<path>` and `ewe-files-app --select=<path>`; ewe Browser runs
`$EWE_PLAYER_BIN` (default `ewe-player`). Files owns D-Bus
`org.freedesktop.FileManager1`.
Since ewe-apps 0.2 (released 2026-11-21) **`ewe-player <http(s)-url>`** plays
the video on a web page through yt-dlp — ewe Browser's *Play in Player*
and Shaun call exactly that ([[ewe Player Plays Links — yt-dlp]]).

Plugins carry their own small tools: `cast-check.sh` / `cast-audio.sh`
([[Cast Plugin]], under `~/.config/ewe/plugins/ewe.cast/`),
`kdeconnect-bridge.py` ([[Phone Plugin]]), `sample.sh`
([[System Monitor Plugin]]), `ewe-pass` ([[Passwords Plugin]]).

The refresh token lives only in the keyring — `ewe-auth` is the single thing
that touches it.

## Related

- [[The One File]] · [[Auth Broker]] · [[Plugin System]] · [[Repo Layout]]
