---
tags:
  - ewe-map
  - reference
title: EWE-CONF Schema Reference
up: "[[Home]]"
---

# `ewe.conf` schema reference (v1)

The one file. Human guide: `ewe/docs/EWE-CONF.md`; architecture:
[[RFC-001 — The One File]]. TOML, `schema = 1`, comment headers regenerated
on write. **Keys are quoted when they contain dots** (plugin ids).

## Top-level domains

```toml
schema = 1

[desktop.theme]        # ← user-theme.json today
  color_scheme = "dark"          # dark (light parked)
  accent = "#0a84ff"
  theme_name = "flock"           # flock | blacksheep
  tint_borders = true
  window_transparency = false     # bool (unfocused windows at 0.97; no effect while app_blur is on)
  avatar_shape = "circle"
  bar_opacity = 100              # 0..100 → Theme.barAlpha (bar, dock, lock card) and, never under 50, Theme.panelAlpha (every panel — 109, 0.60); 10–99 adds blur + two layer rules + a no_blur window rule unless app_blur
  app_blur = false               # every WINDOW at 85 % + blur (fixed, not a slider; off where EWE_NO_BLUR=1)
  [desktop.theme.schemes]        # user schemes (Base24 + accent), builtins ewe-dark / ewe-light

[desktop.dock]                   # LEGACY since Dock 1.1.0 (D10): read only as the
  enabled = true                 #   fallback of [plugins.settings]."ewe.dock" (`legacy`
  autohide = false               #   keys); `migrate` still reads `enabled`; nothing writes
  icon_size = "medium"

[desktop.workspaces]             # 0.35, domain `workspaces` ([[Workspaces Per Display]])
  mode = "separate"              # separate (each display its own 1, 2, 3 …) | shared (one set, switching one switches all)
                                 #   → user-theme.json workspacesMode + `_G.ewe_workspaces_mode = "shared"` in user.lua; hyprctl reload, no theme rebuild

[desktop.cursor]                 # 0.42, domain `theme` → user-theme.json cursorTheme/cursorSize/cursorColor → colorscheme.sh
  theme = "mocu"                 # 0.62 (113): mocu | delta-sight | facet-spine; Mocu where the package is missing
  size = 24                      # 24 | 36 | 48 | 60 | 72 | 96 (the sizes every theme draws; others refused)
  color = "auto"                 # auto (white on dark, black on light) | white | black
  click_effect = true            # 0.60 (110): the pointer shrinks a little under a click → user-theme.json cursorClick

[desktop.game]                   # 0.42; since 0.57 its own domain `game` → user-theme.json gameLevel/gameAuto/gameCloseApps/
                                 #   gameDisplay/gameFullscreen/gameFpsCap ONLY — no theme rebuild, no Hyprland reload mid-game
                                 #   ([[Game Mode — one, owned by the desktop]], [[Games Behave Like Games]]); ewe-game reads ewe.conf on every call
  level = "auto"                 # auto (0.57 default: balanced on a laptop, ultra otherwise) | balanced | ultra
  auto = true                    # game mode while a Steam game / gamescope / a GameMode client runs
  close_apps = true              # Ultra closes ewe Sync's service, reopens it (0.57.1; ewe Browser's background process too until then)
  display = "auto"               # 0.57: where games open — auto (the largest lit external, else the built-in panel) | a connector (DP-1);
                                 #   LOCAL_ONLY: a connector name never syncs
  fullscreen = true              # 0.57: a game opens fullscreen, once; one you take out of fullscreen stays windowed
  fps_cap = "off"                # 0.57: off | auto (no cap with VRR; half the refresh at 90 Hz and up, 99.95 → 50; else the refresh) | 30–360
                                 #   — MangoHud for what Steam starts (restart Steam once after turning it on)

[desktop.ime]                    # 0.46 (built), domain `ime` → `ewe-ime apply` ([[Typing in Other Languages — fcitx5 on demand]])
  enabled = false                # the switch (Settings → Keyboard and mouse → Typing in other languages)
  engines = ["pinyin", "mozc"]   # fcitx5 input method names, in order (`ewe-ime catalog`); written as one table by ewe-ime
                                 #   its own table: [desktop.input] is written whole; a machine without fcitx5 ignores it

[desktop.language]               # 0.46 (built), domain `language` — applies nothing; the retired ewe Browser watched the file — nothing reads spellcheck/check_spelling since 0.57.1 (open)
  spellcheck = ["en_US", "ka_GE"] # hunspell names (≤ 16; ^[a-z]{2,3}(_[A-Z]{2})?(-[A-Za-z0-9]{2,12})?$); unset = the display language's + en_US
  check_spelling = true          # bool; `ewe-conf get` answers true when unset (GET_DEFAULTS)
                                 # NEVER here: LANG and LC_* (display language, Formats) — the machine's locale, localectl
                                 #   ([[Language Lives in Two Places — ewe.conf and the locale]])

[desktop.layout]                 # ← user.lua (ewe-conf set desktop.layout)
[desktop.input]                  # ← input.lua + input-devices.json (ewe-conf set desktop.input)
[desktop.wallpaper]              # ← wallpapers.conf
[desktop.screensaver]            # hypridle.conf stays SHELL-generated (not here — by design)

[apps.installed]                 # Komble's manifest: source = repo | aur | first-party

[plugins]
  enabled = ["ewe.clipboard", "ewe.screenshot", "ewe.passwords"]
  removed = ["some.thirdparty"]              # removed-and-stay-removed (seed skips)
  [plugins.sources]              # id = git url (or "local") — THE installed set
  [plugins.widgets]              # desktop widgets: "ns.name" = { x, y, output, layer (desktop|top|overlay), visible, pin_level (top|overlay), locked }
  [plugins.settings]             # "ns.name" = { key = value } — always written as whole tables
                                 #   e.g. "ewe.dock" = {autohide = true, icon_size = "small", display = "all"}, "ewe.mail" = {notify = false}
                                 #   ewe.dock display = primary | all | none (Dock 1.5.0, [[Dock On Every Display]])

[desktop.bar]
  collapse = false               # 0.45: fold the tray, plugin bar widgets and the tiling switch behind a chevron (THEME_MAP barCollapse) — [[The Bar's Fold]]
  layout = "split"               # 0.52: split (bar on top, dock below) | merged (ONE full-width bar at the bottom holding the dock, like a Windows taskbar; THEME_MAP barLayout, ENUM) — [[The Merged Bar]]
[desktop.bar.show]               # bar items; "plugin:<id>" = Show in bar (ewe-plugin bar), absent = manifest defaultShown

[sync]
  provider = "nextcloud"         # nextcloud | google (RFC-005; google only with personal client)
  server = "cloud.example.org"
  user = "me"
  folder = "ewe"
  enabled = true                 # per machine (merge: LOCAL) — like provider/server/user/folder
  browser = true                 # per machine: this computer syncs its browser (absent = true; 2026-10-31)
  [sync.folders]                 # (an array of tables) ewe-sync folder pairs: local, remote, mode (two-way|upload|download), trigger (change|interval|login), interval, exclude, hidden
                                 #   SHARED in `ewe-conf sync` since 2026-10-31 — every computer gets the list

[safe]                           # Safe (RFC-008) — read by ewe-safed; `ewe-conf set safe.*` applies nothing
  place = "nextcloud"            # local | nextcloud | webdav | folder | sftp | dropbox | gdrive (enum)
  location = "ewe/safe/passwords.kdbx"
  webdav_url = ""                # place = webdav only; the password is in the keyring (service ewe-safe)
  webdav_user = ""
  lock_after_minutes = 0         # 0 = never; defaults since 2026-11-04: the safe opens once per power-on (decision 51)
  lock_on_screen_lock = false
  lock_on_sleep = false
  clipboard_clear_seconds = 30
  generator_length = 20
  generator_words = 5
  ssh_agent = false              # Safe's SSH agent on (`ewe-safe ssh enable`) — ewe#59, since 0.28.0-beta;
                                 #   SHARED: since Safe 0.4.0-beta every computer turns its SSH gate on/off from it (GATE.md S21)
  ssh_confirm = "once"           # once | first-use | every-time | never — noise reduction, not a boundary (ewe#59; once since 2026-11-04)
  git_sign = ""                  # SHA256 fingerprint of the key that signs Git commits (`ewe-safe ssh sign-commits`; Safe 0.4.0-beta, S25)
                                 # never here: the safe, any password, the per-machine unlock-with-login key
[accounts.mail]                  # 2026-11-27 (ewe 0.51.0-beta), an ARRAY OF TABLES (the header has two brackets each side and repeats per account), domain `accounts` — STORE-ONLY (applies nothing,
                                 #   like `safe`): a LIST of IMAP/SMTP mailboxes, written by `ewe-mail login|logout|set`
                                 #   (through `ewe-conf set accounts.mail '<json list>'`); a single table (0.50) still reads as a list of one
  email = "me@example.org"       # the id is "imap:" + email, lowercase ("" for an old record: id imap:<user>@<host>)
  name = "Me Myself"             # the From name, may be ""
  host = "imap.example.org"      # incoming; the old key names stay
  port = 993
  starttls = false
  user = "me@example.org"
  smtp_host = "smtp.example.org"
  smtp_port = 465
  smtp_security = "tls"          # tls (implicit) | starttls
  smtp_user = "me@example.org"   # omitted = user
                                 # never here: any password (keyring: service ewe-mail host <host> user <user>;
                                 #   a different SMTP password under host <smtp_host> user <smtp_user>)
[mail]                           # 2026-11-27 (ewe 0.51.0-beta), domain `mail` — STORE-ONLY: ewe Mail's settings, never rebuild the theme
  remote_images = "ask"          # ask | always — pictures from the web in HTML mail
  mark_read = "open"             # open | manual — when a message becomes read
  signatures = {}                # "<email>" = "text"; plain-text signature added once to a new message
                                 # never here: anything secret ([[ewe Mail]])
[apps.ewe-calendar]              # Calendar's settings (built for ewe 0.63, not released); written through ewe-conf by the window
  week_start = "monday"          # monday | sunday | saturday; UNSET = as the region has it
  clock = "24h"                  # 24h | 12h; UNSET = as the region has it
  week_numbers = true            # ISO week numbers; default true
  shade_off_hours = true         # tint before 09:00, after 18:00 and weekends; default true
  default_reminder = 15          # minutes before a new event; -1 = none; default 15
  default_calendar = "local:personal"  # where new events go; UNSET = the first one that can be written
  hidden = []                    # ids of calendars switched off: nextcloud:… | google:… | local:…
                                 # never here: an event, a secret ([[ewe Calendar]])
[system.power]                   # 0.57, domain `power` — like all of [system], this machine's own, never synced
  limits = "auto"                # auto (an Intel laptop's sustained power follows the power profile: Power saver 0.7 × base power,
                                 #   Balanced = base power, Performance = the firmware's) | off (the firmware's own limits);
                                 #   UNSET = no opinion: the machine's default stands (on for a new install, off for one updated to 0.57 —
                                 #   `ewe-power status` `mode` says which). Written by `ewe-power set auto|off`; a direct `ewe-conf set`
                                 #   hands off to `ewe-power sync` ([[Quiet Laptop Power — the sustained limit follows the profile]])
[remote]                         # Remote (RFC-009) — LOCAL_ONLY: sharing THIS computer never travels
  sharing = false                # bool; written by `ewe-remote share on|off` (the unit's state is the truth)
  port = 3933                    # 1024–65535 (validated); the per-user sshd's port
                                 # never here: keys, the pairing code, who may log in (~/.local/share/ewe/remote)
```

## Tool verbs

```
get <dotted.key>        value (JSON on stdout for structures)
set <dotted.key> <v>    value parsed as JSON, else string; then apply
dump                    whole file as JSON (one read for QML/Rust)
import                  build ewe.conf FROM the live runtime files (migration/repair)
apply [--only <domain>] regenerate artifacts + re-theme + poke shell + hyprctl reload
path                    print the canonical file path
push [--force]          upload to the account named in [sync] (If-Match guard; a moved ETag over
                        bytes this machine sent/saw is adopted — D12; refused stamp = warning)
pull [--out <path>]     download; keeps ewe.conf.<timestamp>.bak; then run apply
sync-status             remote copy + this machine's sync record + `conflict` + `remote_is_this_machine`
```

## Gotchas

- `apply` re-themes toolkits + pokes the shell + runs `hyprctl reload`
  **unless `--no-hooks`** (the shell passes it — it applies live itself).
- Writes are atomic (tmp + rename) with `flock`; key order stable → honest
  diffs.
- **Settings prefs MUST be in `THEME_MAP`** or `absorb` drops them (the
  0.12.7 bug).
- **A plugin id has dots.** Before ewe 0.28.0-beta (ewe#58), `ewe-conf set
  'plugins.settings."ewe.passwords".provider' ewe` split the quoted id and
  wrote a stray `[plugins.settings."\"ewe"]` table. Use `ewe-plugin set <id>
  <key> <value>` (it also checks the plugin's schema). After #58, quoted parts
  keep their dots and a broken key is refused (`bad-key`).
- **A game key is written alone** (0.57): one `ewe-conf set desktop.game.<key>` per
  change. Settings' prefs `absorb` leaves every `game*` key out — a snapshot read a
  moment earlier (or the stale `"gameLevel": "ultra"` older versions wrote into every
  `user-theme.json`) would write the old value back.
- Secrets never here — a feature needing one gets redesigned (rule 2,
  [[Rules of the House]]).
- `ewe-conf effective_accent()` gives the scheme's accent to the border and
  the colorscheme hook; `Globals.schemeActive` stops the in-shell accent
  pick from overriding a scheme.

## Related

- [[The One File]] · [[Contracts and Public API]] · [[Storage Map]]
