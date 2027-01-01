---
tags:
  - ewe-map
  - rules
title: Contracts and Public API
up: "[[Home]]"
---

# Contracts and Public API

The machine-readable surfaces of the project — the things other processes,
plugins, and cloud services bind to. Renaming or reshaping any of these is a
**breaking change** and must happen as one wave across all repos.

## Files & who owns them

| file | owner (writer) | readers | never edit by hand? |
|---|---|---|---|
| `~/.config/ewe/ewe.conf` | `ewe-conf` only | everything | hand edits allowed, round-trips; comments regenerated |
| `~/.config/hypr/generated/monitors.lua` | shell `HyprMon.qml` **by design** (runtime-reactive) | Hyprland | yes — generated |
| `~/.config/hypr/generated/input.lua` | ewe-settings / shell (via `ewe-conf set desktop.input`) | Hyprland | yes |
| `~/.config/hypr/generated/user.lua` | `ewe-conf apply` | Hyprland | yes |
| `~/.config/hypr/generated/windowrules.lua` | ewe-settings only | Hyprland | yes |
| `~/.config/hypr/generated/animations.lua` | ewe-settings only | Hyprland | yes |
| `~/.config/hypr/generated/wallpapers.conf` | ewe-settings | `scripts/wallpaper.sh` | yes |
| `~/.config/hypr/generated/hypridle.conf` | shell **by design** (battery-reactive) | hypridle | yes |
| `~/.config/hypr/generated/kb-per-window.disabled` | ewe-settings (flag file) | `autostart.sh` | yes |
| `~/.config/hypr/generated/plugin-keybinds.lua` | `ewe-plugin` verbs | `hyprland.lua` | yes |
| `~/.config/hypr/generated/keybinds.lua` | `ewe-conf` (the `desktop.keybinds` records) | `hyprland.lua` | yes — since 0.43 each line is `hl.bind("<combo>", (ewe_launch or hl.dsp.exec_cmd)("<exec>"))`; `parse_keybinds_lua` reads that and the older `hl.dsp.exec_cmd` form |
| `/etc/dconf/db/ewe.d/` + `/etc/dconf/profile/user` (0.43 on package installs) | phase 30 **and** `packaging/ewe.install` (profile only when absent or `system-db:ewe`) | GSettings (Nemo terminal, Files defaults, Engrampa) | yes — a user value in the user db wins |
| `~/.config/mimeapps.list` `[Default Applications]` | the user (Settings → Default apps, `xdg-mime`); `ewe-setup` / phase 60 **seed only** where no working explicit choice exists (`_mime`: `ewe-files-app.desktop` folders + archives, `ewe-viewer.desktop` PDF/EPUB/comics/office/csv/pictures, `ewe-player.desktop` video + audio — 0.44) | GIO, every app, the shell's launcher | no — a user value wins; the one-time `_mime_take` (nemo/engrampa/imv/zathura/mpv → the ewe app) runs once behind `~/.local/state/ewe/default-apps-0.44.done` ([[ewe's Own Apps — Files, Player, Viewer]]) |
| `~/.local/state/ewe/default-apps-0.44.done` (0.44) | `ewe-setup` / phase 60 | themselves | the migration marker — local, **never synced**; delete it to re-run the take-over |
| D-Bus `org.freedesktop.FileManager1` at `/org/freedesktop/FileManager1` (0.44) | **Files** (`ewe-files-app`, zbus) ; while Files is closed `ewe-show-in-files` answers (a user unit + `~/.local/share/dbus-1/services/`, ewe 0.61) and opens Files or the file manager you chose; before it, D-Bus started Nemo | every app's "Show in folder" (`ShowFolders`, `ShowItems`, `ShowItemProperties`) | the name is a freedesktop contract; Files answers with `--folders` / `--select=` / `--properties` windows ([[ewe-apps]]) |
| `~/.config/quickshell/user-theme.json` | shell + ewe-settings (atomic, merged) | shell | no — shared, merge both sides |
| `~/.config/quickshell/icon-theme.json` | `ewe-icons` (0.58, atomic) | shell `Globals.appIconPath` / `iconPath` / `themedIcon` (plugins: the same on `Shell`), Files' app cards; libewe watches it. `{theme, dir, apps, places, mimetypes, devices, status}` — per machine, never synced | no |
| `icon-theme.json` → `motion` + `Shell.iconParts(source)` (0.60) | `ewe-icons` | the dock's `LiveIcon.qml`, any plugin: `[{ source, moveX, moveY, turn, atX, atY, then, thenX, thenY }]`, `[]` for a still icon | no — additive, check `("iconParts" in Shell)` |
| `~/.config/quickshell/cursor-theme.json` (0.60) | `ewe-cursor` (atomic) | shell `PointerClick.qml`. `{theme, size, rest, press}` — per machine, never synced | no |
| Hyprland global `ewe:pointer-click` (0.60) | `hyprland.lua` (every mouse button, `non_consuming`) | shell `PointerClick.qml` | the name is public API |
| `~/.config/quickshell/animations.json` | ewe-settings (source of truth) | shell `Theme.dur*/ease` on reload | no |
| `~/.config/quickshell/window-rules.json` | ewe-settings | shell | no |
| `~/.config/quickshell/display-profiles.json` | ewe-settings | shell `HyprMon` | no |
| `~/.config/quickshell/input-devices.json` | ewe-settings | shell | no |
| `~/.config/quickshell/startup-apps.json` | ewe-settings | `autostart.sh` (jq) | no |
| `~/.config/ewe/cloud.json` | `ewe-cloud` | ewe-sync, shell | no |
| `~/.local/state/ewe/sync.json` | `ewe-conf` | the sync conflict rule — `id`, `remote_modified`, `remote_machine`, `machine_id`, `local_synced_at`, and since D12 `sha256` (bytes last pushed/pulled), `pending` (uploads in flight), `checked`, `adopted` ([[Sync Conflicts Are About Content]]) | no |
| `~/.local/state/ewe/commands-allowed.json` (ewe 0.61) | `ewe-conf` | the commands somebody at this computer said yes to: `{startup, keybinds, told}`, 0600, never synced; absent = what is in the file now is allowed, unreadable = nothing is ([[The Account Sends Data, Never Code]]) | no |
| `~/.config/quickshell/startup-apps.json` → `held` (ewe 0.61) | `ewe-conf` | an entry another computer added: `enabled: false, held: true` until allowed; a page that writes the list back keeps the mark | yes — generated |
| `~/.local/state/ewe/tidy-offered.json` (ewe 0.61) | `ewe-tidy offer` | the package names already asked about | no |
| `~/.local/state/ewe/plugin-boots.json` | `ewe-plugin` | crash guard | no |
| `$XDG_RUNTIME_DIR/ewe/game.json` (0.42) | `ewe-game` only (atomic, under `game.json.lock`) | shell `GameMode.qml` (FileView), Shaun's hub (`game_mode` in the snapshot), Settings through `ewe-game status` | yes — `on`, `level`, `reasons` (manual / window / gamemode), `steps`, `undo`; tmpfs, gone at power-off — [[Game Mode — one, owned by the desktop]] |
| `~/.config/gamemode.ini` (0.42) | `ewe-game setup` while its first line is `; ewe-game setup` | gamemoded | no — delete the first line to keep your own edits; `setup --force` replaces a file of yours |
| `$XDG_STATE_HOME/ewe/game-windowed.json` (0.57) | `ewe-game scan` (under the game-mode lock) | `ewe-game` (`status.windowed_apps`) | no — the games you keep windowed: `<app id or class:…>\|<first class>` (e.g. `570\|dota2`), added only after 5 s of fullscreen, removed when you fullscreen one again; per machine ([[Games Behave Like Games]]) |
| `$XDG_RUNTIME_DIR/ewe/game-windows.json` · `game-vrr.json` (0.57) | `ewe-game` | `ewe-game` | yes — internal: the windows placed this session (never placed twice), each connector's `vrr_capable` (read once a session with `modetest`) |
| `~/.local/bin/steam` (first line `# ewe-game: frame cap`) + `~/.local/share/applications/steam.desktop` (`X-Ewe-Game=frame-cap`) (0.57) | `ewe-game` while `fps_cap` is on (removed when off, and by `uninstall.sh`) | Steam's launch (`/usr/bin/steam` with `MANGOHUD=1 MANGOHUD_CONFIGFILE=…`) | yes — ewe owns only an unhidden copy with its mark; a user's own file and **eep's hidden copy** (`NoDisplay=true`, `X-Eep-Hides`) are never rewritten or removed; the entry runs `steam` from PATH, so eep's copy still starts Steam after the shim is gone |
| `$XDG_STATE_HOME/ewe/mangohud.conf` (0.57) | `ewe-game` (`no_display`, `fps_limit`, `fps_limit_method=early`; stays at `fps_limit=0` when the cap is off) | MangoHud's Vulkan layer in what Steam starts (it watches the file: a new cap applies in a running game) | yes |
| `$XDG_STATE_HOME/ewe/game-trace-<time>.jsonl` (0.57) | `ewe-game trace` | you, a bug report | no — one JSON line a second, read-only recorder |
| `/var/lib/ewe-power/mode` · `enabled-once` · `/run/ewe-power/state.json` (0644) (0.57) | `ewe-power-helper` (root) and `system/power/apply.sh` | `ewe-power status`, `ewe-power-helper check` | yes — `mode` = the system side's choice (`off` recorded by an upgrade; absent = auto); `enabled-once` = the service was enabled once (an admin's later `disable` stands); `state.json` = the firmware's values found before ewe's first write this boot ([[Quiet Laptop Power — the sustained limit follows the profile]]) |
| `$XDG_RUNTIME_DIR/ewe/power-follow.json` (0.57) | `ewe-power` | `ewe-power status` (`errors`) | no — a refused follow (polkit) remembered until the system side matches |
| `ewe-power.service` · `ewe-power-set@.service` · `thermald.service.d/50-ewe-power.conf` · polkit `70-ewe-power.rules` (0.57) | the package (`/usr/lib/systemd/system`, `/usr/share/polkit-1/rules.d`) or `apply.sh` for install.sh (`/etc/…`, each copy marked `# ewe: managed copy, removed on upgrade` / `//` in the rule) | systemd, polkit | yes — the rule allows a local, active session to **start** exactly `ewe-power-set@auto.service` and `ewe-power-set@off.service`; only marked copies are refreshed or removed, so an admin's own file survives |
| `/etc/sysctl.d/70-ewe-responsive.conf` (0.57) | `system/tuning/apply.sh` (every machine; `--remove` takes it away) | the kernel at boot | yes — `vm.dirty_bytes` 256 MB, `vm.dirty_background_bytes` 64 MB, `vm.vfs_cache_pressure` 50, `vm.compaction_proactiveness` 0, `vm.watermark_boost_factor` 0, `kernel.nmi_watchdog` 0; no key shared with `70-ewe-memory` |
| `/Applications/<Name>.eep` (eep 0.5; `~/Applications` in eep 0.1–0.4, moved over by eep) — a **root-owned folder** with `card.toml` and the app's files (an installed app) or a small **card file** (a found app, a Nix app, JetBrains Toolbox) | eep only (card files atomic, temp + rename; folders by `eep-helper`, root's) | Files, Komble, the website, the launcher (skips them as files, and anything inside a `*.eep/` folder) | **yes — `eep/docs/CARD.md`**: TOML; Files reads `id`/`name`/`version`/`kind`/`icon_type`/`icon_data`, ignores the rest; a `.eep` folder is an app only when it and its `card.toml` (a regular file) are root's; `source` = `arch` \| `appimage` \| `nix` \| `system`; `sys-` ids are found apps (`entry` = desktop id, `from` = pacman \| appimage \| steam \| flatpak \| toolbox \| local \| system), never in the catalog; `archive` = the file an app was made from (0.6) — [[Apps Live in Applications — libraries do not]] |
| `X-Eep-Id=<id>` / `X-Eep-Hides=<id>` in `~/.local/share/applications/*.desktop` (eep 0.1 / 0.2) | eep | eep (ownership) | yes — eep deletes or replaces only entries carrying its mark; `X-Eep-Hides` = the `NoDisplay` copy hiding a found app |
| `eep list` (eep's apps) · `eep list --all` (every card) (eep 0.2) | eep's CLI | Komble (`eep list`) | yes — `eep list` without `--all` never lists found apps |
| `eep install <id>` · `eep remove <id>` · `eep available` · `eep updates` · `eep doctor` (eep 0.5) | eep's CLI | Komble 0.27 (installs and removes catalog apps), Files 0.6 (Delete on an app = `eep remove <id>…`) | yes — `available` has `source`, `installed` (+ `"by": "pacman"`), `update`; `list` marks folders `"bundle": true`; `updates` lists `moved` (installed one way, now offered another); `doctor` has `pacman.ready`, `pacman.behind`; **eep asks for the password itself — a store never wraps it in `pkexec`**; a closed dialog is not asked again by the watcher |
| `eep add <archive> [--program <path>]` (eep 0.6) | eep's CLI | Files 0.7 (Make an app) | yes — one JSON line: `{ok:true,id,name,version,card,bundle,archive,trashed,how}` · `{ok:false,error,name,choose:[…]}` (ask, then `--program`) · `{ok:false,error,name,missing:[…],packages:[…]}` · `{ok:false,error}`; Files shows Make an app only when `eep --version` ≥ 0.6.0 — [[An Archive Becomes an App — Toolbox stays yours]] |
| `/usr/lib/eep/eep-helper` (polkit `io.github.prj786.eep.install` / `.adopt` / `.remove`) and the twin package **`eep-<id>`** (eep 0.5) | eep's package; the helper builds the twins | pacman (the twin's links in `/usr` and its dependencies), Komble (an installed `eep-<id>` = the app is installed) | yes — install, adopt and remove ask for an administrator's password (`auth_admin_keep`); the helper takes package NAMES, never `pacman -Sy`, never `pacman -U` on a user's file (only its own twins); `pacman -Rns eep-<id>` + the folder = removed |
| `~/.local/state/ewe/sync-folders.json` (2026-10-31) | ewe-sync (atomic, every state change) | `ewe-files status`, `ewe-sync --status` (ewe browser's file manager until it was retired, ewe 0.57.1) | no — the connected-folders contract: `version` 1, `signed_in`, `account`, `auto`, `state` (idle\|syncing\|attention\|paused\|offline\|signed-out), `folders[]` {`key`, `name`, `local` (absolute, this machine), `remote`, `mode`, `engine` (ewe\|nextcloud-app), `state` (synced\|syncing\|pending\|paused\|error\|conflict\|offline), `last_sync` (epoch s), `conflicts`, `error`}, `account_folder` {`path`, `state` mounted\|synced\|off}; readers tolerate it missing and unknown fields |
| `~/.local/state/ewe/sync-now` (2026-10-31) | ewe-sync's Sync now (epoch ms) | nothing since ewe 0.57.1 (the retired ewe browser ran a sync cycle; Web is the obvious next reader) | no — rule 6's nudge: no other app gets a sync button |
| `~/.config/xdg-desktop-portal/hyprland-portals.conf` (0.48) | the repo (`dotfiles/xdg-desktop-portal`, linked by `deploy_portal`) | xdg-desktop-portal (read before `/usr/share`) | yes — FileChooser + AppChooser → `ewe;gtk`, the rest `hyprland;gtk` ([[RFC-011 — One File Picker]]) |
| D-Bus `org.freedesktop.impl.portal.desktop.ewe` + private `org.ewe.Portal1` at `/org/ewe/Portal` (0.48) | `ewe-portal` (user unit, D-Bus activated) | xdg-desktop-portal; the shell answers through `Answer(id, json)` → `b` | the impl name is a portal contract; `Answer` is internal to ewe |
| D-Bus `org.ewe.<app id, '-'→'_'>` at `/org/ewe/App`, `org.ewe.App1.Activate(as argv, s cwd)` (libewe, 2026-12-05) | every libewe app's first instance (`ewe::app`) | a second launch of the same app | the name rule and the method are libewe's contract; owners never allow replacement ([[libewe]]); first user: Files 0.8 (`org.ewe.ewe_files_app`) |
| `~/.local/state/ewe/filepicker.json` (0.48) | `ewe-portal` (from the shell's `remember` block) | `ewe-portal` → the shell | no — `folders` {app id or window class → last folder, at most 100, `order`}, `view` list\|grid, `hidden`, `sort` name\|modified\|size; local, never synced |
| `$XDG_RUNTIME_DIR/ewe-portal/<id>.json` (0.48) | `ewe-portal` (0600, deleted when answered) | the shell's `FilePicker` / `AppChooser` (FileView) | yes — one request: `kind` open\|folder\|save\|saves\|app, filters as globs, choices, places, recent, remembered |
| `~/.local/state/ewe/ewe-sync.json` | ewe-sync | ewe-sync | yes — per-machine folder state: local overrides, `paused`, last runs, conflicts, `remote_etag`, owned GTK bookmarks, the takeover record |
| `ewe-sync --pane <id>` / `--add-folder <path>` / `--status` (2026-10-31) | ewe-sync's CLI | ewe browser ("Keep in your account…", the status chip), the shell | no — public: panes overview\|folders\|machine\|machines\|account\|mail\|google; a running app gets them through single-instance |
| `~/.local/state/ewe/safe/` (`sync.json`, `cache/`, `backups/`, `machine.json`) | `ewe-safed` | `ewe-safed` | yes — Safe's per-machine state; the contract with callers is the socket/CLI (`ewe-safe/docs/PROTOCOL.md` v1, public API) |
| `~/.local/state/ewe/safe/ssh-public.json` (Safe 0.2.0-beta) | `ewe-safed`, only while the SSH agent is on | the agent, to list keys while locked | yes — public keys and titles only, `0600`, never synced |
| `~/.config/environment.d/90-ewe-safe-ssh.conf` (Safe 0.2.0-beta) | `ewe-safe ssh enable` / `disable` | systemd: `SSH_AUTH_SOCK` for new sessions | yes — written only after `[safe] ssh_agent = true` is recorded; `~/.ssh/config` is never edited |
| `~/.config/ewe-browser/` (`history.db`, `sync/status.json`, `sync/machine-id`, `sync/tabs-remote.json`; since ewe browser 0.2.0-beta) · `permissions.json` (site decisions) and `site-search.json` (learned OpenSearch templates; since 0.4.0-beta) — **left in place since ewe Browser was retired (ewe 0.57.1): the person's data, never deleted** | ewe browser | ewe browser; `sync/status.json` is for ewe-sync to read | yes — the browser's profile; `Settings.privacy` is not synced (DNS is per machine) |
| `~/.config/ewe/plugins/<id>/` | `ewe-plugin` (`add`, `install`, `migrate`, `seed`) | shell PluginHost | code — never synced, never touched by upgrades |
| `~/.local/state/ewe/addons-migrated` (0.25) | `ewe-plugin migrate` | `migrate` itself | JSON list of first-party plugin ids already considered — local, **never synced** (name kept — [[One Name — Plugins]]) |
| `~/.local/state/ewe/plugins/<id>/` (0.25) | the plugin (`stateDir`, created on demand) | the plugin | never synced |
| `<payload>/plugins/<id>/` + `plugins/bundle.json` (0.25) | `scripts/vendor-plugins.sh` (repo side) | `ewe-plugin install/migrate/seed/list` | yes — vendored; fix the plugin in its repo |
| `~/.config/quickshell/places.json` · `mail-state.json` · `google-mail.json` · `kdeconnect-state.json` · `ssh-browse/` | the plugins that replaced the built-ins (paths **kept**) | ewe-conf mirrors `places.json` ↔ `apps.places` | no |
| `~/.config/hypr/generated/ime.env` (0.46, built) | `ewe-ime apply` only (written while typing in other languages is on, removed when off) | `start-hyprland.sh` — read, never sourced: only `XMODIFIERS QT_IM_MODULE QT_IM_MODULES SDL_IM_MODULE`, only while fcitx5 is installed | yes — [[Typing in Other Languages — fcitx5 on demand]] |
| `~/.config/fcitx5/profile` · `config` · `conf/classicui.conf` + `~/.local/share/fcitx5/themes/ewe/` (0.46, built) | `ewe-ime apply` (the theme: `scripts/fcitx5-theme.sh`, also run by `colorscheme.sh`) — regenerated whole from `[desktop.ime]` and the first keyboard layout | fcitx5 | yes — fcitx5 rewrites `profile` when it exits, so `ewe-ime` stops it BEFORE writing |
| `~/.config/fcitx5/conf/pinyin.conf` (0.46, built) | `ewe-ime apply` seeds `CloudPinyinEnabled=False` + `FirstRun=False` **only where absent**; after that the user (Language options) | fcitx5's Pinyin engine | no — a user choice stands |
| `~/.config/{electron,electronNN,chromium,chrome,code,brave,helium-browser}-flags.conf` — the block between `# >>> ewe: typing in other languages` markers (0.46, built) | `ewe-ime apply` (the rest of the file is the user's / `helium-theme.sh`'s) | Chromium / Electron at start | the block only; a file that held only it is deleted when off |
| `$XDG_CACHE_HOME/ewe/desktop-entries/applications/` (0.46, built) | `scripts/desktop-entries.py` (run by `qs-launch.sh` and by Globals when the entries change) | Quickshell's `DesktopEntries` (on the shell's `XDG_DATA_DIRS`, after `XDG_DATA_HOME`) | yes — LF copies of CRLF `.desktop` files; the user's files are never touched ([[Every Script Reads Right — encodings, phone pictures, right-to-left]]) |
| `$XDG_CACHE_HOME/ewe-apps/pictures/<md5 uri>-<size>-<mtime>.jpg` (ewe-apps 0.2, built) | ewe-app-core `picture.rs` (`heif-dec -q 92`) | Viewer, Files (quick look, preview, thumbnails) | cache — LRU at 512 MB; a changed file gets a new copy |
| `~/.config/ewe-browser/spelling-ignored.json` · `Dictionaries/*.bdic` (ewe Browser 0.9, built) | ewe Browser (`{version: 1, words}`, ≤ 500) · Chromium (downloaded on a language's first use) | ewe Browser's sessions | yes — Ignore lasts one run ([[Spell Checking — hunspell and Chromium]]) |
| `~/.config/stremio-enhanced/streamingserver/server.js` + `version.txt` (Komble 0.24, built) | Komble `fix_app_need("stremio-server")` (Stremio Enhanced writes `version.txt` itself) | Stremio Enhanced (runs it with the system ffmpeg) | Stremio's own file — [[What an Installed App Still Needs]] |

Sourcing order in `hyprland.lua`: `user.lua` → `input.lua` → `monitors.lua`
→ `windowrules.lua` → `animations.lua` (missing files are a no-op), so
dedicated files win over stale lines in older `user.lua`.

## IPC: `qs ipc call <target> <verb>`

**Core targets** (0.25): `applauncher bar cloud display google lock osd
overview picker plugins power quicksettings saver settings store sync toast
updates welcome widgets`, and since 0.42 `game` (toggle, on, off, status) (verbs in
[[IPC Verb Reference]]; there is no core `preview`).
**Plugin targets** — present only while the plugin is installed and
enabled — with the legacy target each keeps as an **alias** (Rule 4):
`ewe.cast` (`cast`), `ewe.dock` (`launcher`), `ewe.places` (`places`),
`ewe.media` (`player`), `ewe.mail` (`mail`), `ewe.insomnia`,
`ewe.clipboard`, `ewe.screenshot`, `ewe.passwords`; third-party
(`example.hello`…). Quick-settings page keys `ssh vpn mobile mail cast`
(`quicksettings tab <key>`) are served by plugins; the core keeps `home
wifi bt audio cal notifs` and an unknown key falls back to `home`.

Public verbs that installed binaries depend on (in `Settings.qml`):
**`reload` · `ping` · `version`** — plus `cloud refresh` (ewe-sync),
`widgets` / `plugins reload|list|apiVersion|safeMode` (plugin host), `mail
status|setNotify` (the Mail plugin; ewe-settings stopped calling it in
D10 — `setNotify` now writes the plugin's `notify` setting), `google
status|syncSoon` (core), `cloud status` (ewe-settings → User), `ewe.cast legacy` (gnd
escape hatch). The Hyprland **global shortcut `ewe:overview`** is public
too (users bind it in `user.lua`). **`ewe.dock:minimize`** (Dock 1.8.0,
ewe 0.57.2) is a pair with the compositor Lua global
**`ewe_minimize_claim(<address>)`**: hyprland.lua's Super+Z dispatches the
global and moves the window itself 120 ms later unless the dock claimed it
(the dock takes the window's picture first — Hyprland captures nothing on
a hidden special workspace). Rename neither.

> **Gotcha:** `qs ipc call <t> show` collides with the `qs ipc show`
> subcommand and no-ops — bind to **`toggle`**.

## Keyring services (Secret Service)

| service | holds | managed by |
|---|---|---|
| `ewe-cloud` | Nextcloud app password | `ewe-cloud` — obtained by `login <server> --user X --password-stdin` (OCS `core/getapppassword`, 0.44 — [[Password Sign-in — a reversal]]) or by Login Flow v2 (`login <server>`); the real password is never stored |
| (Google) | refresh token | `ewe-auth` only |

## The plugin surface (API 2 | 3 — [[Plugin API 3]])

- `manifest.json` schema v1 — fields, kinds, settings types:
  [[Plugin Manifest Reference]]. The host loads **`apiVersion` 2 and 3**
  (1 is refused). Keybind targets must be the plugin's own id or one of its
  `ipcAliases` (API ≥ 3); `ipcAliases` are **`ewe.` plugins only**.
- Public QML (`import qs`), frozen behind `apiVersion`: `Theme` (Ewe v3
  tokens), the `Globals` API 2 subset, `Log`, and since 0.25 the **`Shell`
  singleton** and the **public components** (`Tile`, `Qs*`, `QsFieldInput`,
  `Text*`, `Glyph`, `BarModule`, `BarSep`, `BarStatusGlyph`,
  `AnchoredPopup`, plus `Toggle Slider Meter ListWell ListRow SectionTitle
  Badge Spinner Avatar Elevation`; since 0.43 `ContextMenu` and `Tooltip`
  (one shared `TooltipHost`), and `tip:` on `QsIconButton` / `BarModule`;
  since 0.45 `BarPopup` + `PopupHead` (the one bar card),
  `AnchoredPopup.exclusiveKeyboard`, `Tile.wide` and the manifest's
  `barWidget.collapsible` — all additive, `apiVersion` stays 3).
- Settings keys in `ewe.conf` under `[plugins.widgets]` /
  `[plugins.settings]`, keyed by **quoted id** (dots!) — always written as
  whole tables; setting keys match `^[a-z][a-z0-9_]{0,31}$`. Widget fields:
  `x y output layer(desktop|top|overlay) visible pin_level(top|overlay)
  locked` ([[Desktop Widgets — always movable, pin to a level]]). Show in
  bar: `desktop.bar.show."plugin:<id>"` (a bool; absent = the manifest's
  `defaultShown`).

### The `Shell` singleton (API 3; additions are 3.x, feature-detected)

| | member |
|---|---|
| read | `apiVersion` (3) · `overviewOpen` `overviewCover` (0.34) `workspacesShared` (0.35) `quickSettingsOpen` `lowPower` `onBattery` `locked` `dnd` · `bottomInset` `bottomReserved` `dockPresent` · `dockPrefs {enabled, autohide, iconSize}` · `pinnedApps` · `activeCount` · `dockItems` · `primaryScreenName` · `popupsClosing` |
| call (0.35) | `workspaceNumber(id)` — a Hyprland workspace id as the number the user sees (each display owns ten ids; 11 → 1). A plugin never shows a raw id ([[Workspaces Per Display]]) |
| call | `toast(text, kind)` · `openQuickSettings(tab)` `closeQuickSettings()` · `openSettings(page)` `openStore(page)` (`komble --<page>`, e.g. `addons`) · `launch(desktopId)` `focusApp([classes])` · `registerAction(name, fn)` `runAction(name, anchor)` · `setActive(name, on)` `isActive(name)` · `setDockItemShown(id, on)` `dockItemShown(id)` · `setBottomInset(id, px, reserved)` · `setPinned(id, on)` · `anchorFor(item, window)` → `{screen, x, y, edge, item}` · `toggleOverview()` · `closePopups(exceptId)` · **3.2:** `setSetting(pluginId, key, value)` (one of the plugin's own declared settings, live, through `ewe-plugin set`) |
| call (0.43) | `entryForClass(cls)` `iconForClass(cls, fallback)` — THE window class → desktop entry / icon (id, `StartupWMClass`, reverse-DNS tail, Komble AppImages `komble-<id>`, Steam `steam_app_N` → `rungameid/N`); `screenPoint(item, x, y)` — an item point in screen coordinates (where a `ContextMenu` opens). Feature-detect: `("iconForClass" in Shell)` |
| read/call (0.52) | `barMerged` (the merged layout is on and the bar shown) · `barMergedSize` (`"small"`, `"normal"` with large bar icons — size merged content with `Theme.dockCellFor()`) · `barSlot(screen)` → the `Item` in that screen's merged bar a dock parents its buttons into (`null` while not merged; `slot.barWindow` for `anchorFor`). `anchorFor` answers a window pinned to one edge by that edge; `dockPresent` counts a dock in the bar and ignores the bar's own `"ewe.bar"` inset. Feature-detect: `("barMerged" in Shell)` ([[The Merged Bar]]) |
| signal | `aboutToSleep()` (logind bridge) · `resumed()` (Resume step 6) |

Injected into entry points when declared: `pluginId`, `pluginDir`,
`stateDir`, `settings`, `screen` + `barWindow` (bar slots), `ink`
(bar-status — reads `item.shown`), `panelOpen` (= this tile/page on
screen).

### `ewe-plugin` verbs that are contracts

`install <id>` and `migrate [--fresh]` (0.25; JSON, `{ok:false}` + exit 1 on
error), `add` accepting a first-party URL / reserved id (→ payload copy),
`list --json` fields **`available[]`**, **`removed[]`**, `plugins[].kinds`,
`plugins[].bar` `{shown, toggle}` and `plugins[].widget` `{x, y, output,
layer, visible, pinned, pin_level, locked}` (ewe-settings, Komble and the
shell parse them), `seed --restore <id>`, `set`/`get`, **`bar <id>
[on|off]`** and **`place <id> [--pinned on|off] [--pin-level top|overlay]
[--locked on|off] [--layer desktop|top|overlay] [--x N --y N --output NAME
--visible on|off --reset]`** (all JSON, live). Environment:
`EWE_PAYLOAD_PLUGINS`, `EWE_PLUGIN_SRC_DIR`; harness `HS_PLUGINS`,
`HS_PAYLOAD`, `HS_PLUGIN_DIRS`.

### Komble's CLI

`komble --updates | --settings | --search[=q] | --addons | --plugins |
--options[=]<id>` — `--addons` is what `Shell.openStore("addons")` and
ewe-settings call; it is public (and stays, though the page is called
Plugins). `--options=<id>` (D10) opens Plugins with that plugin's **sheet**
(Komble 0.21 replaced the Options dialog; the route is unchanged) —
ewe-settings' "Dock options".

### App names (decision 108)

Display names are **one plain word**: Settings, Sync, Files, Player, Viewer, Web, Safe,
Mail, Mobile, Cast, Komble, Shaun ("ewe + Word" until 2026-12-30, decision 50). They are
NOT contracts and may be reworded; what other code matches stays dashed and frozen:
binaries, packages, desktop-file names, app ids / `StartupWMClass`, window classes, IPC
targets, D-Bus and keyring names. Matching a window by **title** breaks on a rename:
`hyprland.lua`'s settings-window rule has to match "ewe Settings" and "Settings" for that
reason; match by class.

### Manifest additions in ewe 0.39 (additive, API 3)

`desktopWidget.visible` (bool, default `true`) — a widget can start hidden;
a stored `place --visible` wins. `quickPage.key` `remote` and `power` are
refused (they are the shell's pages). `quick-page` is shown as a shortcut
tile or its tile's arrow — the rail is gone; the manifest is unchanged.

### Apps' entry points that changed in the 0.39 wave

- ewe Browser 0.8: `app://newtab` is retired (redirects to Home); Settings
  sections are URL anchors `#appearance … #shortcuts`.
- Sync 0.16: `--pane` also accepts `computers` and `settings`
  (aliases; the old ids stay).

### The 0.44 wave (2026-11-19) — ewe's own apps, password sign-in

Everything here is **added**; nothing renamed (rule 4). Decisions 56–59.

- **Three new binaries**, package `ewe-apps` ([[ewe-apps]]): `ewe-files-app`
  (desktop id `ewe-files-app.desktop`), `ewe-player` (`ewe-player.desktop`),
  `ewe-viewer` (`ewe-viewer.desktop`); `StartupWMClass` = app_id = the
  binary. **`--version`** → `{"ok":true,"name":"<binary>","product":"<ewe
  Name>","version":"0.1.0-beta"}`, exit 0. Flags take their value as
  `--key=value` only (never a separate token); `--` ends flags; `file://`
  accepted. **Callers in ewe:** the launcher runs `ewe-files-app
  --open-with=<path>` (Open with…) and `ewe-files-app <dir>` /
  `--select=<path>` (Open containing folder); `hyprland.lua`'s
  `fileManager = "ewe-files-app"` (Super+E); `warmup.sh` warms all three.
  ewe Browser's *Play in Player* runs **`$EWE_PLAYER_BIN`** (default
  `ewe-player`), mpv as the fallback. Other flags: Files `--properties`,
  `--tab`, `--folders`; Player `--enqueue`, `--scene=<name>`; Viewer
  `--page=N`, `--find=`, `--sidebar=`, `--mode=`, `--zoom=`, `--night`,
  `--present`, `--fill=`, `--toc`, `--flow=`, `--theme=`, `--spread`,
  `--source`, `--sheet=N`, `--info`, `--slideshow`. Environment:
  `EWE_BIN` (where ewe's tools are), `EWE_MUSIC_DIR`,
  `EWE_APPS_MEDIA_SERVER_FILE` (tests). D-Bus: Files owns
  `org.freedesktop.FileManager1`; Player is
  `org.mpris.MediaPlayer2.ewe-player` (WebKitGTK also publishes an
  `org.mpris.MediaPlayer2.org.webkit.*` player the shell must skip —
  not done in 0.44).
- **`ewe-cloud login <server-url> --user <login> --password-stdin`**
  ([[Password Sign-in — a reversal]]): the password on stdin, one https
  request to the typed server (`/ocs/v2.php/core/getapppassword`, no
  redirects), the reply `{"ok": true, "server", "user", "login_name",
  "display_name", "email", "quota", "keyring"}` — the same as the browser
  flow's; errors `no-user no-password unauthorized forbidden too-many-tries
  redirected not-nextcloud bad-reply http-<n> network`, with `browser: true`
  where the browser flow would succeed. Sync 0.17 and the ewe-os 0.16
  installer call it; `login <server>` alone is still Login Flow v2.
- **`ewe-settings --page <id>`** / `--page=<id>` honoured by a running
  instance too (single-instance `open-page`); `Shell.openSettings(page)`
  always passes it ([[ewe-settings]]).
- **ewe Browser 0.8.4:** permission kind **`apps`** ("Open apps" — other
  schemes such as `mailto:`, `claude://`) joins camera, microphone, …
  in `permissions.json`; `EWE_PLAYER_BIN`; folder give-back
  `ewe-files-app.desktop` ([[ewe-browser]]).
- **Sync 0.17:** the bar's `qs ipc call sync state <state> <detail>`
  (states `signed-out offline syncing conflict idle`) now comes from Rust
  (`bar.rs`) — same verb, same states; the `tray_state` /
  `tray_pause_label` Tauri commands are gone (internal). The window is not
  declared in `tauri.conf.json`; `--pane` / `--add-folder` still reach a
  running app ([[Apps Are Not Resident]]).
- **Komble 0.23:** quits on close unless a transaction runs; the
  `minimizeToTray` setting is gone; `komble --…` routes unchanged.
- **Packaging:** `vulkan-swrast` is **first** in `ewe`'s depends and the
  publish gate blacklists `nvidia-utils`; `ewe-cast`, `kdeconnect`,
  `qt5-wayland`, `base-devel`, `tesseract-data-eng`, `nemo`, `engrampa`,
  `imv`, `zathura`, `zathura-pdf-mupdf`, `mpv`, `mpv-mpris` left the lists;
  `ewe-apps` joined ([[The Package Diet]]). Phase 90 checks `apps:
  Files`, `apps: Player + Viewer`, `codecs: FFmpeg in GStreamer`.
- **Launch globals:** `ewe_launched(hint, here)` gained a second argument
  (`here = true` → the window is focused where it opens, the view does not
  move: `Globals.markLaunch(hint, true)`, `system/bin/ewe-terminal-here`
  for Nemo's / Files' *Open in terminal*). The dconf key Nemo reads is
  `/org/cinnamon/desktop/applications/terminal` `exec` + `exec-arg` (0.43
  wrote `default-applications/terminal`, a path nothing reads).

### The 0.46 wave (2026-11-21) — media + languages (released 2026-11-21)

Everything here is **added**; nothing renamed (rule 4). Decisions 65–70.
Branches: ewe `feat/media-languages`, ewe-apps `feat/player-links`,
Settings `feat/media-languages`, ewe Browser `feat/spell-play` (staged),
Komble `feat/stremio`.

- **`ewe-ime`** (new CLI in `ewe/bin`, `/usr/bin/ewe-ime`; one JSON object,
  exit 0, errors `{"ok": false, "error", "code"}`): `status` (`enabled`,
  `installed`, `on`, `running`, `engines` [{id, language, native, method,
  label, glyph, package, installed}], `missing`, `current`, `active`,
  `glyph`, `layout`, `needs_signout`, `cloud_pinyin`, `catalog`) ·
  `catalog` · `sizes` (`{id: bytes}` to download here, `pacman -Sp
  --needed`, cached in `~/.cache/ewe/ime-sizes.json` until the pacman
  databases change) · `current` (the bar's reading) · `add <id>` ·
  `remove <id>` · `enable` · `disable` · `apply [--login]` · `toggle`
  (Ctrl+Space) · `configure` (`fcitx5-configtool`). Writes go through
  `ewe-conf` (`[desktop.ime]` as one table). Test env: `EWE_IME_ROOT`,
  `EWE_IME_PACDB`, `EWE_IME_CONF`, `EWE_IME_NO_SESSION=1`,
  `EWE_IME_NO_SCOPE=1`; `EWE_IME_SELF=1` stops ewe-conf re-applying.
  Callers: Settings' Typing in other languages, the bar
  (`ImeState.qml`), later Shaun ([[Typing in Other Languages — fcitx5 on demand]]).
- **ewe.conf:** `[desktop.ime]` {`enabled`, `engines`} (domain `ime`;
  `ewe-conf apply` re-runs `ewe-ime apply` after a `desktop.ime` **or
  `desktop.input`** write — only on a machine that has or had
  `[desktop.ime]`) and `[desktop.language]` {`spellcheck`,
  `check_spelling`} (domain `language` — applies nothing; ewe Browser
  watches the file) — [[EWE-CONF Schema Reference]].
- **Settings 0.26:** `install_packages(names: Vec<String>)` →
  `{"ok": true, "installed": [...]}` or `{"ok": true, "installed": [],
  "already": [...]}`, errors as plain strings (cancelled prompt, pacman
  lock, "not in the official repositories: …") — the ONE on-demand install
  path (families `hunspell-*`, `firefox-i18n-*`, `thunderbird-i18n-*`,
  `libreoffice-fresh-*`, `libreoffice-still-*`, `fcitx5`, `fcitx5-*`;
  official repos only; `pkexec pacman -S --needed --noconfirm`). New page id
  **`language`** (`ewe-settings --page=language`; ewe Browser's "Change in
  Settings" opens it). Internal commands: `spell_info`,
  `komble_search` (→ `komble --search=<q>`), `formats_info`,
  `set_formats`, `language_packs`.
- **ewe-apps 0.2:** **`ewe-player <http(s)-url>`** plays a web page's video
  (yt-dlp; a second launch forwards it) — the public entry ewe Browser and
  Shaun bind to; `--scene=subs|subs-encoding` added; Viewer
  `--encoding=<WHATWG label>` (not remembered) and `--encoding-menu`;
  Files `--shot=grid`. Media server routes **`/text/<name>?path=&t=[&enc=][&max=]`**
  (UTF-8 out; `X-Ewe-Encoding`, `X-Ewe-Encoding-Confident`,
  `X-Ewe-Truncated` exposed through CORS) and **`/picture/<name>?path=&t=`**
  (HEIC → cached JPEG). Player Tauri commands `media_support` →
  `{libav, ytdlp, mpv}`, `resolve_link` → `{kind: direct|stream|playlist|page|failed,
  url, route: file|hls|dash|progressive, title, …}`, `subtitle_vtt {path,
  encoding?}` → `{vtt, encoding, confident}`, `open_in_browser`,
  `open_in_mpv`. Env: `EWE_PLAYER_YTDLP=<path>` (another yt-dlp; a missing
  path = not installed), `EWE_PLAYER_LIBAV=0|1` (forces the answer) —
  [[ewe Player Plays Links — yt-dlp]].
- **ewe Browser 0.9:** page menu rows *Play in Player* (`player.link`
  on a video link, `player.media` on a video/audio element, `player.page`
  on a video page; `isPlayableUrl` in `@ewe/shared` `player.ts` — 22 site
  rules + media file extensions) → `$EWE_PLAYER_BIN <url>` (default
  `ewe-player`), mpv outside ewe; IPC `ewe:spelling` (`app://settings`
  only: status, `{enabled}` → `ewe-conf set desktop.language.check_spelling`,
  `{open: 'settings'}`) — [[Spell Checking — hunspell and Chromium]].
- **Komble 0.24:** Tauri commands `app_needs(id)` → `{"needs": [{id,
  title, detail, action, ok}]}` and `fix_app_need(need)` → `{"ok": true,
  "need", "version", "bytes"}`; need `stremio-server` for
  `stremio-enhanced`, `stremio-enhanced-bin`, `stremio-enhanced-git`;
  curated *Stremio* = `stremio-linux-shell` (AUR), *IntelliJ IDEA* =
  `intellij-idea-oss` — [[What an Installed App Still Needs]].
- **Packaging:** `ewe`'s depends gain `hunspell`, `hunspell-en_us`,
  `webp-pixbuf-loader`, `libdvdcss` (through `common.list`; the PKGBUILD
  computes depends from it) and the package installs `/usr/bin/ewe-ime`;
  `ewe-apps` depends gain `yt-dlp` (pulls `yt-dlp-ejs` + `deno`) and
  `libheif`, optdepends `mpv`. **On demand only, never in a list:** fcitx5
  and its engines, other `hunspell-*` dictionaries, apps' language packs.

### The 0.57 wave (2026-12-13) — games, quiet laptop power (decisions 96, 97)

Added, nothing renamed. `ewe-game --help` and `ewe-power --help` are the contracts;
Settings 0.29 and Shaun 0.5 read exactly these.

- **`ewe-game status`** adds `level` (configured: `auto`|`balanced`|`ultra`),
  `effective_level`, `laptop`, `display` (the game display or null), `displays`
  `[{name, description, width, height, refresh, scale, vrr_capable, vrr, external}]`,
  `fullscreen`, `fps_cap` (the cap in force or null), `fps_cap_ready`, `fps_cap_why`,
  `windowed_apps`, `ready.mangohud`, `ready.ntsync`; `ready.boost_allowed` now asks
  `pkcheck`. **`scan`** adds `games` (null when Hyprland did not answer, with
  `"hyprland": false` — then nothing changes), `placed`, `pending`. New verb **`trace
  [--seconds N] [--out FILE]`**; `on --level` takes `auto`. The shell's tile shows
  `effective_level`, never `Globals.gameLevel`.
- **`hyprland.lua`:** `render.direct_scanout = 2`; window rules `ewe-game-class`
  (class `^(steam_app_[0-9]+|gamescope)$`) and `ewe-game` (tag `ewe-game`, which
  `ewe-game scan` sets), each `content = "game"`, `idle_inhibit = "fullscreen"`. The
  tag's name is shared by the two repos' files.
- **`ewe-conf`:** `desktop.game.*` is its own domain **`game`** (a `set`, or an
  `absorb` whose only changes are game keys, writes `user-theme.json` and nothing else —
  no theme, no `colorscheme.sh`, no Hyprland reload); `apply --only game --no-hooks`
  (ewe-setup, phase 60) refreshes the shell's copy. `system.power` is the domain
  **`power`** (a write hands off to `ewe-power sync`; a full apply never does).
  `desktop.game.display` is LOCAL_ONLY.
- **`ewe-power`** (new): `status` →
  `{ok, supported, reason, on, mode, mechanism, profile, base_w, pl1_w, pl2_w,
  firmware_pl1_w, firmware_pl2_w, laptop, zones:[{name, locked, pl1_w}], errors:[…]}`
  — `mode` (`auto`|`off`) is the choice in effect (bind a switch to it), `on` is
  whether ewe holds a lower limit right now (never say "on" from `mode`), `reason` one
  plain sentence whenever `on` is false or something is off, `mechanism`
  `ewe`|`thermald`|`throttled`|`firmware`, watts with one decimal; `set auto|off`
  and `sync` answer the same shape; errors `{ok:false, error, code}` with `bad-arg`,
  `conf`, `not-applied` (saved, the system side did not follow).
  `ewe-power-helper check` (root half, read-only, anyone) adds each zone's `held`.

### The libewe wave (2026-12-14) — the same contracts, and what changed

Decisions 99–103 ([[Safe's Window Is a libewe App — the prompts fail closed]],
[[ewe Mobile Is a libewe App — a look grants nothing]],
[[ewe Viewer Is a libewe App — poppler and Blitz]],
[[ewe Player Is a libewe App — the video under the window]],
[[ewe Mail Is a libewe App — Blitz behind one gate]]): the toolkit changed; binaries, desktop
entries, flags, JSON verbs, MPRIS names and files on disk did not. What a caller can see:

- **Safe:** `ewe-safe-app` keeps every flag; the main window's app id is `ewe-safe` (as 0.5.x's
  class), the prompts' `ewe-safe-unlock`; **a prompt's exit code is its answer** — 0 only for
  an explicit yes, and `--approve`'s Allow also prints the line `allow` (the agent wants both,
  since 0.5.4). A panic's journal tag moved from `ewe-safe-app` to `ewe-safe`.
- **Mobile:** the class `ewe-mobile-app-<package>` is gone (C3′, above); the new verbs
  `--send`, `--send-text`, `--watch-here`, `--watch-on-phone` (C7, C8); the phone's
  runcommand list gains `ewe-watch-on-phone` ("Watch here (ewe)"), merged, never overwriting.
- **Viewer and Player:** `--version` adds `"toolkit"`; the Player's MPRIS is
  `org.mpris.MediaPlayer2.ewe-player` only (WebKit's second player is gone); the media server
  of `ewe-app-core` is gone.
- **Mail:** `ewe-mail-app` and its verbs unchanged; drafts in
  `$XDG_STATE_HOME/ewe-mail-app/drafts.json`.
- **Internal, not contracts:** each app's state under `$XDG_STATE_HOME/<app id>/`, one instance
  over `org.ewe.<app id>` ([[Storage Map]]).
- **For libewe apps (libewe#12):** one `wl_data_device` per app — patch `clipboard_wayland`
  from libewe at its rev, and never create a second data device ([[libewe]]).

### ewe Browser retired, ewe's apps on every new install (2026-12-14, ewe 0.57.1, ewe-os 0.19 — decision 104)

[[Every New Install Has ewe's Apps — ewe Browser retired]]. What changed for a caller:

- **The `ewe` package** `conflicts` with and `replaces` `ewe-browser` (and `strongswan`). Never
  drop it: ewe-repo's publish **gate** wants `replaces = ewe-browser` in the `.PKGINFO`, and `[ewe]`
  no longer carries ewe-browser.
- **`ewe-install`'s `EWE_PACKAGES=(ewe ewe-safe ewe-mobile)`** is the installers' one app list
  (the graphical installer's `layer` verb runs `ewe-install --layer-only`); the Apps screen's
  line (`installer/src/lib/firstparty.js`) must match it. `ewe` must **not** depend on ewe-safe or
  ewe-mobile.
- **Marker** `~/.local/state/ewe/startup-ewe-browser-gone.done` (local, never synced): the 0.55
  startup-entry sweep, once more. The login sweep in `start-hyprland.sh` removes only entries whose
  `Exec` runs ewe-browser.
- **The dock** (1.7.2) reads only `~/.config/ewe-web/downloads.json`; `~/.config/ewe-browser/downloads.json`
  has no reader.
- **Sync 0.19.2:** `sync.browser` is no longer a key its window may set; the key stays in
  libewe's ewe-conf schema (open) and in a person's file. `~/.local/state/ewe/sync-now` is still
  written.
- **Player 0.9.1:** `browser_command` = `ewe-web`, else `xdg-open`.
- **Komble 0.29.2:** `first_party::DISCOVER` has no `ewe-browser`; `ewe-web` displays as "ewe Web".

### Files on libewe (ewe-apps 0.8.0-beta, 2026-12-06) — the same contracts

Decision 93 ([[ewe Files Is a libewe App — drawn in software]]): the
toolkit changed, **no contract did**. `ewe-files-app` keeps its binary,
desktop id, app id / `StartupWMClass`, every flag (`--select=`,
`--open-with=`, `--properties`, `--tab`, `--folders`, `--install=`,
`--shot=`, `--shot-width=`, `--shot-height=`), `org.freedesktop.FileManager1`
(`ShowFolders`, `ShowItems`, `ShowItemProperties`) and the files it reads and
writes (Trash 1.0, `recently-used.xbel`, the thumbnail cache,
`sync-folders.json`, GTK bookmarks, eep cards and `activity.json`).
**Additive:** `--version` carries `"toolkit":"libewe 0.1.0-alpha.1"` beside
`ok name product version`. **Internal, not a contract:** one instance is
libewe's `org.ewe.ewe_files_app` (`org.ewe.App1.Activate(as argv, s cwd)`)
instead of `tauri-plugin-single-instance` — callers still just run the
binary; the view prefs live in `$XDG_STATE_HOME/ewe-files-app/prefs.json`. **Packaging:**
`ewe-apps` depends gain `gstreamer`, `gst-plugins-base-libs`, `glib2`,
`wayland`, `libxkbcommon`, `poppler-glib`, `cairo`.

### `ewe-conf held` · `allow`, `ewe-tidy` (ewe 0.61)

- **`ewe-conf held [--ask]`** → `{ok, held: [{kind, name, command}]}`: what another computer added and
  waits here; `--ask` also sends the notification. **`ewe-conf allow <command> | --all`** says yes and
  applies it.
- **`ewe-tidy list | review | offer`** → `{ok, packages: [{name, why, size}], size, command}`: what an
  older ewe left installed. `review` opens pacman's question in a terminal, `offer` asks once per set.
- **`sync-folders.json` gains `waiting[]`** (ewe-sync): folder pairs that wait for a yes. They are not
  in `folders`, which Files lists.

### `ewe-conf sync-status` (D12)

Adds **`conflict`** (`"remote-newer"` | `"remote-exists"` | null — what a
push would answer now) and **`remote_is_this_machine`** (true/false, null for
a stamp older than machine ids). `error` stays the transport error only. A
push that stored the file but whose meta stamp was refused answers `ok`
with `"warning": "stamp-missing"`. ewe-sync, the shell and ewe-settings read
`conflict`.

Since ewe 0.57.3-beta a push may also answer `ok` with **`"warning":
"etag-unknown"`** and an empty `id`: the file was stored, but the server's
ETag for it could not be learned (no `ETag` in the reply, and the question
after it got no answer). Nothing needs doing — the next `sync`, `push` or
`sync-status` adopts the ETag by the bytes. A reader must not treat an empty
`id` on an `ok` push as a failure.

### Safe's protocol additions (Safe 0.3.0-beta, released 2026-10-18)

Still **v1**, everything added (rule 4). Contract: `ewe-safe/docs/SYSTEM.md`;
decision: [[RFC-008 — ewe Safe]] → Amendment 2026-10-18.

- **Verbs.** `login-status` / `login-enable {login_password, password?}` /
  `login-disable` (CLI `ewe-safe login status|enable|disable`); `unlock`
  takes `login_password` instead of `password` (CLI `unlock --login`);
  `confirm {password | login_password}` → `confirmed_for` (CLI `confirm
  [--ask] [--login] [--reason TEXT]`); `fields {item_id}` (socket only, for
  ewe browser: a card's or an address's fields); `convert --from-1password
  [--dry-run]`; `keyring-status|repair|list|import` (CLI `ewe-safe keyring
  …`; `adopt|release|unlock|rm` need the parked login module).
- **Kinds:** `card` and `address` join `login`, `note`, `ssh-key`; the
  summary gains `card` (`{brand, last4, expiry, holder}`, never the number)
  and `address` (`{name, line1, city, country}`); `add`/`edit` take `card` /
  `address` objects (CLI `--card-stdin`, `--holder`, `--expiry`, the address
  flags); `reveal --field number|security_code|pin`. `status` gains `login`
  (`{enabled, session_open}`) and `keyring`; `unlock_methods` lists `login`
  when it is on. The import report gains `cards` and `addresses`.
- **Error codes:** `not-enabled`, `too-many-tries`, `confirm-needed` (a
  card's `fields` without a password typed in the last 5 minutes),
  `no-login-keyring`, `keyring-locked`, `needs-login-module`, `pam-missing`,
  `not-adopted`; `cancelled` also answers `confirm --ask`.
- **ewe.conf:** `[safe] unlock_at_login`, `confirm_cards` (bools, default
  true; ewe 0.31.0-beta).
- **Files** (never synced, `0600`): `login.key`, `master.wrap`, and — only
  after the parked adopt — `keyring.safe`, `keyring.index`, `keyring.on`;
  one carrier item in gnome-keyring's `login` ([[Storage Map]]).

### Safe's protocol additions (Safe 0.2.0-beta, released 2026-10-15)

`ewe-safe/docs/PROTOCOL.md` stays **v1**: everything below is added, nothing
renamed (rule 4). Contract between the repos: `ewe-safe/docs/TRIO.md`;
decision: [[RFC-008 — ewe Safe]] → Amendment 2026-10-15.

- **Verbs.** `resolve` (socket only; the CLI's face is `read --json`) ·
  `passkey-list` / `passkey-create` / `passkey-get` (socket only, for ewe
  browser) and `ewe-safe passkey list [--rp R]`, `edit <id> --remove-passkey`
  (#11) · `ssh list|add|new|adopt|enable|disable|status` (socket verbs
  `ssh-<sub>`, #13) · `read`, `run`, `inject`, `git-credential get|store|erase`
  (#10).
- **Rule-5 exceptions** (they copy `op` and git): `read` prints the bare
  value, exit 1 and nothing when there is none (`--json` = the rule-5 answer);
  `run` exits with its command's code (125 = ewe-safe's own failure);
  `inject` prints the template (with `-o`, JSON); `git-credential` speaks
  git's `key=value` lines and exits 0.
- **References:** `safe://<folder>/<title>/<field>` (`safe://GitHub/password`
  = any folder, `safe:///GitHub/…` = the top, `safe://<item-id>/<field>`);
  fields `password username otp notes url public_key private_key` or a custom
  field's name; `/` in a title is `%2F`. In `run`/`inject`: a whole value, or
  `{{ safe://… }}` inside text.
- **Item and summary field `sign_in_with`** (Safe 0.7.0-beta, decision 106): the account a login goes
  through — null, or `{provider, name}` (`google`, `apple`, `microsoft`, `github`, …). Added,
  nothing renamed; an older Web ignores it.
- **Summary fields:** `passkey` (`{rp_id, username}` or null — never the key,
  the credential id or the user handle); `ssh` (`{public_key, fingerprint,
  key_type, agent}` or null); `kind` gains `ssh-key` (callers skip kinds they
  don't know). `import`'s report gains `ssh_keys`.
- **Error codes:** `ambiguous` (a reference fits more than one item;
  `hint` lists the ids) · `excluded` (`passkey-create`: already in the safe →
  `InvalidStateError`) · `unsupported` (no algorithm Safe makes, or an RSA
  passkey → `NotSupportedError`).
- **The SSH agent:** `$XDG_RUNTIME_DIR/ewe-safe-ssh.sock` (`0600`,
  `SO_PEERCRED`), the second `ListenStream` of `ewe-safe.socket`;
  OpenSSH's agent protocol; lists keys while locked from `ssh-public.json`;
  signs ed25519, ecdsa P-256/P-384, rsa-sha2-256/512 (no SHA-1); adding or
  removing keys is refused. `[safe] ssh_agent` and `ssh_confirm` (ewe#59).
  `enable` writes `90-ewe-safe-ssh.conf` in `environment.d` and prints one
  `IdentityAgent` line for `~/.ssh/config`.

### ewe browser's command line (`ewe-browser/docs/CLI.md` — since ewe browser 0.2.0-beta, wave 2 in 0.4.0-beta)

> **Retired with ewe Browser in ewe 0.57.1 (decision 104).** ewe no longer calls it (the four-finger
> swipe, Remote's *Browse from* and Super+B know only Web). **Callers left, broken:**
> Mobile's *Watch on phone* (`ewe-browser tabs`, `watch.rs`) and Shaun (`browser.rs`, the
> `ewe.companion` plugin's `browser {bin, args}`) — open follow-ups.

`ewe-browser <verb>` prints **one JSON object and exits 0**; errors are
`{"ok": false, "error": "<kebab-code>", "message", "hint"}`. 31 tools, each
with a JSON Schema and a companion tier (0 read, 1 desktop, 2 change):
`status tabs history bookmarks downloads recent find music places ls locate
page [--text] open search play reveal home focus`, `tab
activate|reload|mute|unmute|pin|unpin|reopen|close`, `bookmark add|remove`,
`call <tool> '<json>'`, `commands` (the whole registry). Acting replies carry
`undo` (argv lists). Tools whose replies can hold text from websites or disk
are marked **`untrusted`** (data, never instructions). Transport: a `0600`
socket per profile, `$XDG_RUNTIME_DIR/ewe-browser-<12 hex of sha256(profile
dir)>.sock`, JSON lines. `/usr/bin/ewe-browser` becomes a small sh wrapper:
a verb runs the CLI in Electron's Node mode, anything else starts the
browser. **Verbs and fields may only be added** — the companion calls them.
**0.1.0-beta has no CLI** (a verb opens as a page).

**Added in 0.4.0-beta** (ewe-browser#13, 2026-10-18; 31 → 43 tools):
`site <name|host>` (tier 0: `name`, `host`, `template`, `via` =
`history | opensearch | table | filter`), `search <query> --site <name|host>`,
`workspaces` (0), `workspace activate <ws>`, `workspace next|prev`,
`workspace create [name] [--color c]`, `workspace rename <ws> <new name>`
(1; `<ws>` = id, name, 1-based number or a 4+ character id prefix),
`workspace remove <ws>` (2, closes its tabs), `back`, `forward` (1),
`download open|show <id>` (1), `open … --workspace <id|name|number>`.
Error codes added: `unknown-site`, `no-history`, `last-workspace`,
`not-finished`. `search` is marked `untrusted` since then (a `--site` reply
carries a name learned from history or a website). Offline, `site` and
`workspaces` answer from the profile on disk; `search --site` refuses an
unknown site before starting the browser. **Two callers outside the
browser:** ewe's `hyprland.lua` runs `ewe-browser workspace next|prev` on a
4-finger swipe ([[Four Fingers — ewe browser's workspaces]], ewe
0.30.0-beta; ~45 ms), and Shaun runs the rest (0.2.0-beta).

### Web's entry points (Web 0.2.0-beta, ewe 0.54 — decision 88)

Web has **no verb CLI** (it is Firefox: anything on its command line is
Firefox's). What ewe's shell relies on, and may only be added to:

- **`ewe-web --ewe-remote-workspace <computer>`** — the computer's id or
  name as `ewe-remote status` lists it; opens (or makes) the workspace that
  browses from it in the window used last. A running Web gets it from
  the second launch and opens no window of its own; one it cannot browse
  from (not paired, not sharing, this computer) is a toast. Caller: ewe's
  `RemoteState.qml` *Browse from*.
- **Ctrl+Alt+→ / ←** — the next / previous workspace. Caller: ewe's
  four-finger swipe, by `hl.dsp.send_shortcut({ mods = "CTRL ALT", key,
  window })` to an `ewe-web` window.
- **Desktop id, binary, WM class `ewe-web`**; the profile
  `~/.mozilla/ewe-web`; the dock's downloads record
  `~/.config/ewe-web/downloads.json` (decision 87).
- **Its sidecar's tools** are `ewe-remote` (`status`, `tunnel <id>`; JSON,
  `EWE_REMOTE_BIN`) and Safe's socket (`generate` for "Use a strong
  password"); it never talks SSH itself.

### The companion's protocol additions (P2.9 — ewe-companion#1, released in 0.1.0-beta)

`ewe-companion/docs/PROTOCOL.md`: `chat.reply` gains **`rows`** (what a
command found: `{title, detail, icon: folder|file|web|key, actions}`; an
action is a catalog `command` or a `copy` that never leaves the island; a
Safe row's action is `safe_copy {id, field, title, username}` — never a
value). `do` gains **`browser {bin, args}`** (the island runs ewe browser's
CLI, so a browser it starts belongs to the desktop) and **`safe_unlock
{bin}`** (`ewe-safe unlock --ask`); both check the binary's name, argv only.
`env` gains `wayland`. New catalog commands `find_files open_file
browser_history browser_tabs browser_tab safe_copy safe_login safe_lock
safe_unlock safe_status`; CLI verb `ewe-companion find`. Environment
`EWE_COMPANION_SAFE` / `EWE_COMPANION_BROWSER` name the binaries (tests:
the fakes). A proposed command that would print a password manager's
values (`ewe-safe read/reveal`, `op read`, `ewe-pass`, `bw`, `pass`, …) is
refused. Plugin `ewe.companion` 0.3.0 (ewe-plugin-companion#1).

**Wave 2** (ewe-companion#3 → 0.2.0-beta, ewe-plugin-companion#3 → 0.5.0,
2026-10-18; added, nothing renamed): row `icon` gains `download`,
`workspace`, `timer`, `bluetooth` (an island that does not know one draws a
chevron). `web_search` gains `site?` (ewe browser's `search --site`;
`unknown-site` or an older browser → a plain search of "query on site") and
`open_url` gains `workspace?`. New catalog commands: `browser_bookmark`,
`browser_bookmarks`, `browser_nav`, `browser_tab_do`, `browser_workspace`,
`browser_downloads`, `browser_download`, `browser_page`; `wifi`
(`nmcli radio wifi`), `bluetooth` and `bluetooth_device` (`ewe-bt`),
`airplane_mode`, `keep_awake` (`qs ipc call ewe.insomnia`); `calc`;
`timer`, `timers`, `timer_cancel` (`companion.db` migration `002_timers`,
`notify-send` as Shaun); and **`theme_mode`, `power`, `empty_trash`, which
— like `run_shell` — never run from a call** (`commands::PROPOSALS`: the
reply carries `confirm`, only the Run click runs them). Socket verb
`debug.undo {token}` (debug daemon only; `ewe-companion debug undo`). Names
of tabs, bookmarks, downloads, workspaces and Bluetooth devices stay on the
island (`tests/canary.sh` 9).

**0.3 / P2.11** (feat/shaun-wiser, ewe-companion + ewe-plugin-companion 0.6.0,
built 2026-11-08; **released 2026-11-21** in ewe-companion 0.3.0-beta and
`ewe.companion` 0.7.0, ewe 0.47.0-beta; added, nothing renamed): `hello` gains **`caps`** (`partial`: the
island draws a streaming answer); `welcome.caps` gains `stream` and `warm`;
`chat.reply` gains the kind **`partial`** (the answer so far, never an
ACTION line, at most every 80 ms, only while every island says `partial`);
island → daemon **`chat.warm`** (the first keystroke: start whoever answers;
an older daemon ignores it). Row `icon` gains `battery`, `cpu`, `memory`,
`disk`, `network`, `trash`, `remember`. New catalog commands: `clock`,
`date_math`, `convert`, `system_info`, `disk_usage`, `workspace`, `window`
(close only from a one-time token's button), `remember`, `memories`,
`forget`, and **`force_quit`, a proposal like `run_shell`** (refused for the
desktop's own processes, `commands::SESSION`). A model's reply may carry up
to three ACTION lines; a reply of *looks* (`persona::LOOKS`) runs them and
asks again with their `facts`. `companion.db` migration `003_memory`.

**The Assistant / P2.13** (`feat/assistant`, ewe-companion + ewe-plugin-companion
0.8.0, **released 2026-12-12** in ewe-companion 0.4.0-beta and ewe 0.56.0-beta; added, nothing renamed;
`ewe-companion/docs/ASSISTANT.md` is the whole contract): `state` gains
**`assistant`** (`on`, `paused`, `ready`, `reason`, `next`, `running`, `brief`,
`checkin`, `suggestions`, `recent`, `routines`, `connectors`, `rules` …);
island → daemon **`assistant {act, id?, text?, name?, tool?, do?, on?}`**; card
kind **`assistant`** (`payload {app, action, danger, private, fields, run}`,
actions `allow` · `deny` · `always` only when private; ended only by a click,
the run's end, Off or 30 minutes, never by a lock); a row button whose command
starts with `assistant.` is that act (not a catalog command). CLI verbs
**`assistant`**, **`assistant.gate`** (Claude Code's permission prompt through
`ewe-companion mcp`; `{behavior: allow, updatedInput}` or `{behavior: deny,
message}`), **`assistant.facts`**, **`assistant.suggest`** (each needs a live
run's token) and `debug.pending`; **`ewe-companion mcp --token`**, the MCP
server (stdio JSON-RPC: `approve`, `facts`, `suggest`). IPC `ewe.companion
assistant <act>`. `companion.db` migration `004_assistant`.

**Setup ideas, jobs and the terminal / 0.5** (`feat/advisor-terminal`,
ewe-companion 0.5.0-beta + `ewe.companion` 0.9.0, **released 2026-12-13** in ewe
0.57.0-beta; added, nothing renamed; decision 98,
[[Shaun's Setup Ideas and Terminal — reads in a sandbox, the rest a card]]):
`state` gains **`advice`** (`{items: [{id, title, why, action, source, reworded?}],
checking, checked_ms, version, hidden}`; `action.kind` `conf` {key, value — only
`ADVICE_KEYS`} · `settings` {page} · `command` {command, terminal, undo?} · `call`
{command, args — only `ADVICE_CALLS`}; `source` `rule`|`assistant`) and **`jobs`**
(`[{id, command, about, mode run|terminal, owner you|assistant, handed, status
running|done|failed|stopped|timed-out|lost, code, started_ms, ended_ms,
lines}]`). Island → daemon **`advice {act: check|do|later|never|reset, id?}`**
and **`job {act: stop|dismiss, id}`**; row buttons `advice.do|later|never` (not
catalog commands). `chat.reply` gains `job?`; `do term` gains `watch {log, exit, pid,
in}` (four paths in the daemon's jobs folder; the island runs `script -qfec … -O log -I
in` with `SUDO_PROMPT` fixed and answers `data: {watched: true}`) and `dir`. A
suggestion in `state.assistant` gains `command`; an `assistant` card with
`payload.command: true` has the actions `allow` ("Allow once"), `terminal`, `deny` —
never `always`. CLI verbs **`advice [state|check|do|later|never|reset] [<id>]`**,
**`jobs`**, **`job stop|dismiss <id>`**; socket verbs **`assistant.run {token,
command, why, folder?}`** and **`assistant.job {token, id}`**; `assistant.suggest`
takes `command?`, `page?`, `advice?` (setup runs); the MCP server adds the tools `run`
and `job`; run kind **`setup`**. IPC `ewe.companion advice`. `companion.db`
migration `005_advisor`.

**Knowledge 2.0** (P2.12, `feat/shaun-knowledge`; **released 2026-11-21** in
ewe-companion 0.3.0-beta, ewe-companion#9, with `ewe.companion` **0.7.0**,
ewe-plugin-companion#7, vendored in ewe 0.47.0-beta, ewe#89; added, nothing
renamed — [[Knowledge 2.0 — Shaun follows ewe]]):

- **`do app {bin, args}`** (plugin 0.7.0): the island starts one of ewe's
  own apps with arguments, detached. `bin`'s name must be `ewe-player`,
  `ewe-files-app` or `ewe-viewer`; `args` is argv (songs or a link for
  Player, `--select=<path>` / `--open-with=<path>` for Files). An older
  island answers "The island cannot do app." and the daemon falls back to
  `launch` with one argument. `open {what: files}` opens Files, else
  Nemo. Row `icon` gains `music`, `note`, `book`, `news`; answers are drawn
  as plain text (`Text.PlainText`).
- **15 catalog commands:** `whats_new`, `wiki`, `man_page`, `now_playing`,
  `why_no_play` (all five also *looks*), `learn`, `notes`, `play_local`,
  `play_link`, `keyboard_layout`, `typing_add`, `show_file`, `open_with`, and
  **`dock_display`, `bar_fold`, which, like `theme_mode`, never run from a
  call** (`commands::PROPOSALS` is now `run_shell theme_mode power
  empty_trash force_quit dock_display bar_fold`). After the Run click,
  `dock_display`, `bar_fold` and `theme_mode` offer Undo (the old value,
  read by the daemon).
- **What Shaun calls** (their argv is now a contract with these repos):
  `ewe-player <path…|url>` ([[ewe Player Plays Links — yt-dlp]]),
  `ewe-files-app --select=|--open-with=`, `ewe-ime catalog|add|remove`
  ([[Typing in Other Languages — fcitx5 on demand]]), `ewe-plugin set
  ewe.dock display primary|all|none`, `ewe-conf set desktop.bar.collapse
  true|false`, `ewe-theme scheme apply`, `hyprctl switchxkblayout`,
  `wiki-search` (arch-wiki-lite), `man`, `ffprobe`, `gst-inspect-1.0`,
  `yt-dlp -J`, `playerctl`, `plocate`, `wl-paste`; it reads
  `/usr/share/ewe/VERSION` and Player's music index
  (`$XDG_CACHE_HOME/ewe-player/music-index.json`).
- **Package:** `ewe-companion` **depends on `arch-wiki-lite`** (21 MB);
  optdepends `arch-wiki-docs`, `ewe-apps`, `playerctl`, `ffmpeg`, `plocate`,
  `man-db`.
- **Environment:** `EWE_COMPANION_NOTES` (the notes folder instead of
  `~/Documents/Shaun`), `EWE_COMPANION_EWE_VERSION` (the ewe version
  `whats_new` reads instead of `/usr/share/ewe/VERSION`); the daemon also
  reads `EWE_MUSIC_DIR` and `XDG_CACHE_HOME` as Player does.
- **The pack's contract:** `knowledge/coverage.json` (written by
  `scripts/coverage.py`, never by hand) lists every Settings page, `ewe-*`
  tool, app and built-in plugin; `every_shipped_feature_has_a_topic` fails
  the build until each has a topic. `knowledge/news.md` topics are titled
  exactly "What's new in ewe X.Y" (`Pack::news` parses it).

### The 0.50 wave (2026-11-26) — Mobile, one ecosystem

Everything here is **added**; nothing renamed (rule 4). Decisions 78–81
([[ewe Mobile — one ecosystem]]). The contracts were written first and every part
built against them: `ewe-mobile/docs/ECOSYSTEM.md` (C1–C6) — that file wins if
this one lags.

- **C1 — the apps list (phone → PC), through `kdeconnectd`'s `remotecommands`.**
  The phone announces `kdeconnect.runcommand` (out) and
  `kdeconnect.runcommand.request` (in) and sends
  `{"commandList": "<JSON string>", "canAddCommand": false}`. `commandList` is one
  object: the key **`"ewe"`** =
  `{"name": "ewe Mobile", "command": "", "v": 1, "count": N, "app": "<versionName>", "sdk": N}`
  marks the list as ours (**a list without it is someone else's: ignore it**; `v`
  versions it), and one entry per launchable app (`ACTION_MAIN` +
  `CATEGORY_LAUNCHER`; Mobile itself left out) keyed by package:
  `{"name", "command": "<package>", "icon": "<base64 PNG>", "sys": bool}`. The icon is
  the app's launcher icon, square, 96 px (72 if the list would pass ~700 KB), never
  WebP. Sent on connect, on `ewe:refresh` and when a package is added, removed or
  changed (debounced). PC → phone, `triggerCommand(key)` arrives as `{"key": key}`:
  **`<package>`** starts that app on the phone; **`ewe:refresh`** sends the list again;
  every other `ewe:` key is reserved, unknown keys are ignored. A device **is
  Mobile** when `/modules/kdeconnect/devices/<id>/remotecommands` exists and its
  `commands` (bytes, UTF-8 JSON) parse with an `"ewe"` key whose `v` ≥ 1. Keys, names
  and icons are strings someone else wrote: package `[A-Za-z0-9._]{1,255}`, name ≤ 200
  characters, icon a PNG ≤ 256 KB.
- **C2 — the apps cache on the PC**: `$XDG_CACHE_HOME/ewe-mobile/<deviceId>/apps.json`
  (`{"v": 1, "device", "deviceName", "updated": ms, "apps": [{"package", "name", "sys",
  "icon": "<path>"}]}`, sorted by name, case-insensitive) and
  `icons/<package>.png`. Written atomically by **both** Mobile (Rust) and the
  ewe.phone bridge (Python); read by the dock popup, the launcher entries and the Apps
  page. It is what keeps the dock and launcher useful while the phone is away.
- **C3 — `ewe-mobile` command line** (JSON, exit 0 — rule 5). Since 0.1: `--page <id>`,
  `--status`, `--version`. New in 0.2.0: **`--apps [--device <id>]`**
  (`{"ok":true,"device","reachable","adb","apps":[C2 entries]}`),
  **`--open-app <package> [--here|--phone] [--device <id>]`** (`--here`: its own window
  on this PC through scrcpy, needs adb; `--phone`: start it on the phone, no adb;
  neither: here when adb is connected, else the phone), **`--screen [--device <id>]`**,
  **`--adb-status`** (`{"ok":true,"tools","paired","connected","serial"}`). **New public
  page ids: `screen` and `apps`.** Headless verbs never open the window and never start
  `kdeconnectd`; they spawn scrcpy detached and return at once. Failures:
  `{"ok":false,"error":"<code>","message":"<words>"}` with the codes `no-device`,
  `away`, `no-adb-tools`, `adb-not-paired`, `adb-not-connected`, `unknown-app`,
  `scrcpy-failed`. **Since 0.3.0 (C3′):** `--open-app <pkg> --here` opens the app **inside the
  phone's screen window** (started over adb, the mirror focused, or the mirror opened with it);
  the JSON gains `"window":"screen"`. **New in 0.3.0:** `--send <path|url>… [--device <id>]`
  (C7: `{ok,device,name,sent:[…],failed:[{target,error}]}`; errors `no-device`, `away`,
  `nothing-to-send`; Files', Viewer's and Player's "Send to <phone>"),
  `--send-text <text> [--device <id>]` (C7: the phone's clipboard), `--watch-here` and
  `--watch-on-phone [--device <id>]` (C8). `--apps` and `--screen` also grant the phone's
  clipboard permission when the adb link is up — they are not read-only verbs.
- **C4 — the phone's windows and launcher entries.** scrcpy runs with `SDL_APP_ID`, so
  the classes are stable: **`ewe-mobile-screen`** (title = the phone's name; floats,
  centred, at a phone's aspect, ~80 % of the screen height — a rule in
  `hyprland.lua`) and, until 0.2.x, **`ewe-mobile-app-<package>`** (dots kept; title = the
  app's name; tiled like any app) — **gone since 0.3.0** (C3′: an app opens inside the screen
  window; no rule matches the old class; ewe's `hyprland.lua` and `CLAUDE.md` still name it in
  comments). One entry per phone app:
  `$XDG_DATA_HOME/applications/ewe-mobile-app-<package>.desktop` — `Name=<App>`,
  `GenericName=On <phone name>`, `Icon=<C2 icon path>`, `Exec=ewe-mobile --open-app
  <package>`, `StartupWMClass=ewe-mobile-app-<package>`, `Categories=X-EweMobilePhone;`,
  `X-Ewe-Mobile-App=<deviceId>`, `NoDisplay=false` while the setting "Show the phone's
  apps in the launcher" is on (default), `true` otherwise — plus
  `ewe-mobile-screen.desktop` (`NoDisplay=true`). Packages that left the list lose their
  entry; all go when the phone is unpaired.
- **eep: `X-Eep-Skip=true`** (eep 0.4.1-beta) on a launcher entry means eep never finds
  it — no card. Written by Mobile on every phone-app entry; the PKGBUILD says
  `conflicts=('eep<0.4.1beta')` ([[eep]]).
- **C5 — phone notifications in the shell** (ewe 0.50.0-beta). `kdeconnectd` posts through
  `org.freedesktop.Notifications` with the hints `x-kde-origin-name` and
  `x-kdeconnect-source-device` (both the phone's name) and the app's icon as
  `image-data`. The shell's server now advertises **`x-kde-display-appname`** (then the
  summary is the sender, the body the text and the hint the app's name; without it the
  summary is the app and the body "title: text") and **inline reply**
  (`NotificationServer.inlineReplySupported`; `Notification.hasInlineReply`,
  `inlineReplyPlaceholder`, `sendInlineReply()`). `Globals.phoneNote(n)` says whether a
  notification is the phone's and gives app ("ewe Mobile" for the daemon's own, never
  "KDE Connect"), phone name and group key (phone + app). The card: accent outline, the
  app's icon tile, a phone chip; a click runs `ewe-mobile --page notifications`, else the
  Mobile page. `Globals.hasPicture` tells a real picture from the fallback.
- **C6 — no KDE Connect window anywhere.** ewe.phone 1.2.0: a **`dock-item`**
  (`ewe.phone.toggle`, order 60, kind `panel` = `Popup.qml`) and the setting
  **`hide_kdeconnect`** (bool, default `true`, reversible — [[Phone Plugin]]). The plugin's
  IPC target `ewe.phone`: `toggle · show · hide · tab <apps|files> · search <text> ·
  pick <folder-key>`.

## The ewe.conf schema

See [[EWE-CONF Schema Reference]].

## Cloud layout (your Nextcloud)

```
ewe/ewe.conf                 the one file
ewe/ewe.conf.meta.json       {machine, machine_id, saved_at, schema}   machine_id = sha256("ewe-conf:"+/etc/machine-id)[:16]
ewe/machines/<name>.json     per-machine ewe version + app count
ewe/safe/passwords.kdbx      Safe (RFC-008): the encrypted KDBX 4 file, written only by ewe-safed (If-Match)
ewe/browser/                 ewe browser: bookmarks.json, history.json (+ clear records since 0.2.0-beta), settings.json — left as they are since ewe 0.57.1; nothing writes them
ewe/browser/tabs-<id>.json   ewe browser (since 0.2.0-beta): this machine's open tabs; <id> = 16 hex, salted sha256 of machine-id + profile
```

## The compositor's launch globals (0.43)

`workspaces.lua` defines two Lua globals that other code calls — renaming them breaks
the shell and every machine's generated `keybinds.lua`:

- `ewe_launched(hint[, here])` — "the user just launched this app": the shell sends
  `Hyprland.dispatch('function() if ewe_launched then ewe_launched("<hint>") end end')`
  (a Lua function through the dispatch socket; the hint is a StartupWMClass / desktop id /
  binary, kept to `[A-Za-z0-9._-]`). The next window of that app within 30 s is focused
  and the view follows a Window Rules workspace ([[Who May Move You — launches, toasts and activation]]).
  Since 0.44 `here = true` (`Globals.markLaunch(hint, true)`, `ewe-terminal-here`) focuses
  the window where it opens and leaves the view alone — a terminal opened "here".
- `ewe_launch(cmd[, hint])` — a bind dispatcher that marks the launch and runs `cmd`.

The shell's own global shortcut `ewe:logout` (0.43; Super+Ctrl+Q, Ctrl+Alt+Delete) opens
the Sign out confirmation, beside `ewe:power`.

## Calendar (2027-01-01 — Calendar 0.1.0-beta, for ewe 0.63; built, not released)

Everything here is **added**; nothing renamed (rule 4). The source of truth is
`ewe-calendar/docs/PLAN.md` (it wins if this one lags). Decision 114
([[Calendar Owns the Desktop's Calendar]]), [[ewe Calendar]].

- **`ewe-calendar --agenda [--days N] [--cached]`** — **public API: the shell
  depends on it.** One JSON line, exit 0, no window. N 1–62 (default 14), from
  today's local midnight. It syncs first (`--cached` does not), within 50 s.
  `{ok, connected, offline, fetched_at, waiting, accounts:[{source,name,state}],
  events:[{id,summary,start,end,allDay,location,video,color,calendar,calendarId,
  source,reminders}]}`. `source` is `nextcloud` | `google` | `local`; `state` is
  `connected` | `read-only` | `sign-in-again` | `offline`. A timed event has an
  offset; an all-day one has dates, with the end **exclusive**. Hidden calendars
  and what already ended today are left out. `connected`: there is an account,
  or a local calendar with something in it. Wrong arguments:
  `{ok:false,error}`.
- **`ewe-calendar --status`** — no network: `{ok,
  accounts:[{source,name,state,synced}],
  calendars:[{id,source,name,color,writable,visible}], waiting}`.
- **Launches:** `--version`; `--new [YYYY-MM-DD[THH:MM]]`; `--date YYYY-MM-DD`;
  `--open <event id>`; `<file.ics>` (asks which calendar); a second launch hands
  over to the running window. Package, binary and window class `ewe-calendar`,
  desktop file `io.github.prj786.ewe-calendar`, opens `text/calendar`.
- **Calendar ids:** `nextcloud:<folder>`, `google:<calendar id>`, `local:<folder>`;
  stable, and used in `ewe.conf`.
- **IPC target `agenda`** (the shell's): `refresh`, which the app calls after a
  change, and `status`, one JSON line `{source, connected, offline, count,
  fetched_at}` ([[IPC Verb Reference]]).
- **`ewe-auth status`** gains `calendar: none|read|full`; personal clients ask
  for `calendar.events` ([[Auth Broker]]).
- **Paths:** cache `$XDG_CACHE_HOME/ewe-calendar/calendar.sqlite`, queue
  `$XDG_STATE_HOME/ewe-calendar/queue.sqlite` (never delete), local calendars
  `$XDG_DATA_HOME/ewe-calendar/`, lock in `$XDG_RUNTIME_DIR/ewe-calendar/`
  ([[Storage Map]]).
- **`ewe.conf`:** `apps.ewe-calendar.*` ([[EWE-CONF Schema Reference]]).

## Mail (2026-11-27 — Mail 0.1.0-beta, ewe 0.51.0-beta)

Everything here is **added**; nothing renamed (rule 4). The source of truth is
`ewe-mail/docs/PLAN.md` (it wins if this one lags). Decision 83
([[ewe Mail — a window over your mail]]), [[ewe Mail]].

- **`ewe-mail-app --inbox [--limit N]`** — **public API: the Mail plugin 2.0.0
  depends on it.** One JSON line, exit 0, no window; N 1–50 (default 10). Every
  account's inbox looked at now (Gmail by its history, IMAP by the newest
  window), then read from the cache the window shares:
  `{ok, unread, accounts:[{id,kind,email,name,state,message,can_send,unread,
  host?,user?}], google:{client,signed_in,mail}, list:[{account,folder,id,
  thread,from,subject,snippet,date,unread}], fetched_at}` (`list` newest first,
  `id` = the thread's newest message; errors as `{ok:false,error,message}`; a
  hung server costs only that account, 30 s; 50 s in all). Fields are added,
  never renamed (rule 4); `ewe-mail/docs/PLAN.md` §4.8 wins.
- **`ewe-mail-app`** — the binary of the app (the core's `ewe-mail` is the CLI;
  never swap them). `--version` / `--status` (one JSON line, exit 0, no
  network, no window), `--open <account> <folder> <id>`, `--compose [mailto:…]`,
  a `mailto:` address; id `io.github.prj786.ewe-mail`, window class
  `ewe-mail-app`, the `mailto:` handler. The `ewe.mail` plugin's rows and
  notifications call `--open` (from 2.0.0 the plugin requires the package).
  Preinstalled and seeded as the `mailto:` default from ewe 0.51.0-beta (only
  where no mail app was chosen: `_mime io.github.prj786.ewe-mail.desktop
  x-scheme-handler/mailto`); crash lines go to the journal
  (`journalctl -t ewe-mail-app -p crit`).
- **Account ids**: `google:<email>` (Gmail) and `imap:<email>` (lowercase; an
  old record with no address is `imap:<user>@<host>`). Stable keys everywhere,
  the plugin's rows included.
- **`ewe-mail` verbs** (JSON, exit 0): `accounts`, `login … [--email E] [--name
  N] [--smtp-host H] [--smtp-port N] [--smtp-security tls|starttls]
  [--smtp-user U]` (password on stdin line 1, an optional line 2 = a different
  SMTP password; tests IMAP and SMTP before storing; without `--smtp-host` the
  old call keeps working — a failing SMTP test then only says
  `smtp:{ok:false,…}`), `logout [<id>]` (`not-found`, `which`), `set <id> name`,
  `autoconfig <email>` (`source` builtin|ispdb|domain|guess), `unseen
  [--account ID | --all]`; `status` keeps its fields for the first account.
  Test overrides: `EWE_MAIL_FAKE_KEYRING`, `EWE_MAIL_INSECURE=1`,
  `EWE_MAIL_ISPDB`, `EWE_MAIL_AUTOCONFIG_URL`, `EWE_MAIL_GMAIL_API`.
- **`ewe-auth status`** gains `scopes: [...]` and `mail: none|read|full`;
  personal clients ask for `gmail.modify` ([[Auth Broker]]).
- **`ewe.conf`**: `accounts.mail` (a list; a single table still reads) and
  `[mail]` (`remote_images`, `mark_read`, `signatures`) — two **store-only**
  domains (`accounts`, `mail`); [[EWE-CONF Schema Reference]].
- **Cache**: `$XDG_CACHE_HOME/ewe-mail/mail.sqlite` (a cache, deletable) and
  `$XDG_CACHE_HOME/ewe-mail/open/<random>/` (opened attachments, mode 0600);
  [[Storage Map]].
- **`ewe-sync --pane mail|google`** is how the app sends you to add or fix an
  account (existing public pane ids).

## Related

- [[Rules of the House]] · [[The One File]] · [[IPC Verb Reference]] ·
  [[Storage Map]]
