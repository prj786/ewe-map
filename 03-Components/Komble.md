---
tags:
  - ewe-map
  - component
title: Komble
up: "[[Home]]"
---

# Komble — the software manager

`~/Projects/ewe/komble-arch` · [github.com/prj786/komble-arch](https://github.com/prj786/komble-arch)

A compact app store for **Arch Linux** — your repositories, the **AUR**, and
**AppImages**, in one window. Native Rust on [[libewe]] since 0.29.0-beta
(`crates/komble-core` the back end, `app/` the window); a Tauri v2 + Svelte 5
app until 0.28.0-beta (the tag `tauri-final`). The ewe desktop's app store,
served from `[ewe]` as `komble-arch`; `ewe` depends on it. **0.30.0-beta released 2026-12-30**
(a Papirus icon and the apps' plain names, decision 108). **0.29.3-beta released 2026-12-18**
(komble-arch#33, release run 50261210892, libewe `57391a9`): opened again while its window was
closed mid-install, Komble made two windows — the runtime's and `ops::reopen`'s own
`WindowSpec::new(MAIN)` — every dialog in both; `reopen` now asks `core.open_main_window()`.
**0.29.2-beta released 2026-12-14**
(komble-arch#32, release run 49296741029): the retired Electron `ewe-browser` leaves
`first_party::DISCOVER` (search, the Installed page's first-party rows and Updates never offer
it; test `the_retired_electron_browser_is_never_offered`), and `ewe-web` displays as "ewe Web"
— Web is not added to that list: it is an `ewe` dependency served by `[ewe]`, like
ewe-apps ([[Every New Install Has ewe's Apps — ewe Browser retired]]). **0.29.1-beta released 2026-12-14**
(komble-arch#31, merge `68dfdd2`, release run 49223974386): libewe `ddb04cb` + the
`clipboard_wayland` patch — one Wayland data device, so drops and the clipboard work on Hyprland
([[libewe]]); nothing else changed.

## What it does

```mermaid
flowchart LR
    K["Komble window"] --> REPO["Repositories<br/>browse + search enabled repos<br/>filter by repo · install / remove"]
    K --> AUR["AUR<br/>search → read the PKGBUILD → build<br/>makepkg as YOU, only pacman -U is root"]
    K --> AI["AppImages<br/>AppImageHub catalog (~1600)<br/>→ ~/.local/share/appimages<br/>menu integration, no root ever"]
    K --> UPD["Updates<br/>repo + AUR + AppImage in one view<br/>the bar's own indicator counts (updates-check.sh)"]
    K --> ONEFILE["the one file<br/>ewe.conf [apps.installed]<br/>source: repo | aur | first-party"]
    ONEFILE -->|"For you"| K
```

- **The one file** — every install/removal is recorded through `ewe-conf`
  (as you, no root) with its source. **For you** reads that list back and
  offers whatever another ewe machine recorded that is missing here.
- **Komble quits when its window closes** (2026-11-19). It has no tray and
  no background duty the desktop relies on — the bar's update indicator is
  the shell's own (`updates-check.sh`, live before Komble ever ran), Komble
  only pokes `qs ipc call updates refresh` after a transaction. Until 0.22.1
  "Minimize to tray on close" (default on) kept a windowless process with a
  live WebKit page (~250 MB) after every `komble --updates`. The one
  exception: a transaction in flight (`util::Working` — pacman under pkexec,
  makepkg, an AppImage download/extraction) finishes windowless, then the
  process leaves; a second launch meanwhile rebuilds the window
  (`show_main`, `WebviewWindowBuilder`; routes and opened files are stashed
  and the page told to take them). Decision: [[Apps Are Not Resident]]
  (Komble 0.23.0-beta).
- **Build tools come when needed** (0.23.0-beta): `base-devel` and `git`
  left ewe's `depends` with [[The Package Diet]]; before the first AUR build
  Komble's `ensure_build_tools` installs them through the same polkit helper
  (deps, not apps — no `[apps.installed]` entry), so a fresh machine that
  never builds from the AUR never carries a compiler.
- **Komble never syncs** — it never fetches or restores the file itself;
  the account and the restore live in [[ewe-sync]] (RFC-005). A restore done
  there shows up in For you on the next look.
- **Apps you picked while installing ewe** (0.25.0-beta, komble-arch#23):
  the ewe-os 0.17 installer's Apps screen installs repo apps itself and
  leaves AUR / AppImage picks (and any repo app that failed) in
  `~/.local/state/ewe/install-picks.json`
  (`{"version":1,"at":…,"picked":[{"pkg","source"}]}`). `picks.rs` reads
  it, drops a pick once it is installed or dismissed and deletes the file
  when none are left; For you shows the card (Install; Review… = the
  PKGBUILD gate for the AUR; Dismiss), the sidebar counts the picks and
  Komble opens on For you while any wait. `dev-mock.html?picks` for
  screenshots. Decision: [[Language First — the installer asks in your words]].

## The Plugins catalogue (0.25, branch `feat/addons`)

Komble is the **one-click installer for ewe's plugins** — the sidebar entry
is **Plugins** (the page was titled *Add-ons* in 0.25.0 —
[[One Name — Plugins]]; first group *From ewe*), and the core shell
deep-links to it: `Shell.openStore("addons")` → `komble --addons` (alias
`--plugins`); ewe-settings' "Open Plugins" does the same, and its "Dock
options" runs `komble --options=ewe.dock`.

```mermaid
flowchart LR
    LIST["ewe-plugin list --json<br/>available[] · removed[]"] --> CARDS["cards: name · description ·<br/>Theme icon (THEME_ICONS snapshot, unknown → puzzle) ·<br/>installed / enabled · missing packages"]
    CARDS -->|"Install"| PKGS{"missing.packages?"}
    PKGS -->|yes| HELPER["pacman helper: install-repo<br/>batch install_packages_named<br/>(NO [apps.installed] entry — deps, not apps)"]
    PKGS -->|no| INST["ewe-plugin install <id>"]
    HELPER --> INST
    INST --> SHELL["shell restarts, plugin live"]
    CARDS -->|"Options dialog · enable/disable · remove"| TOOL["ewe-plugin set · bar · place · enable · disable · remove"]
```

- Komble **never decides what is missing** — the catalogue (`missing`) does
  ([[Add-on deps declared, not split]]); an older ewe without `available`
  hides the group.
- **Options… opens a Dialog** (`PluginOptions.svelte`, bits-ui, the
  AppDetail pattern; 2026-10-10, D10): *Settings* (manifest schema — bool
  Toggle, int, choice as a segmented control (≤3) or Select, colour,
  string; `description` under the label), *In the bar* (Show in bar →
  `plugin_bar` → `ewe-plugin bar`), *On the desktop* (Pinned, When pinned
  top/overlay, Lock position, Shown, Position Reset / Arrange… →
  `plugin_place` → `ewe-plugin place --pinned/--pin-level/--locked/
  --visible/--reset`). Changes apply at once; *Done* closes; Esc/✕ close,
  the scrim does nothing. It used to open inline under the WHOLE card grid
  — off-screen. Toasts name the setting's label, not its key.
- Public CLI flags: `--updates --settings --search[=q] --addons --plugins
  --options[=]<id>` (`komble --search` is also the desktop's gnome-software
  stand-in; `--options` opens a plugin's Options dialog).
- dev-mock: `?options=<id>` opens a dialog (`acme.clock`, `ewe.dock`,
  `ewe.sysmon`).
- Open: `plugin_create` KINDS in `plugins.rs` still list API 2 kinds — add
  the four API 3 kinds. Untested in a real Tauri window (dev-mock only).

## What an installed app still needs (0.24.0-beta, released 2026-11-21)

Branch `feat/stremio`, decision 69 ([[What an Installed App Still Needs]]).
`needs.rs`: `app_needs(id)` → `{"needs": [{id, title, detail, action,
ok}]}`, `fix_app_need(need)` → `{"ok": true, "need", "version", "bytes"}`;
`AppNeeds.svelte` shows an unmet need as a warning card on the app's page and
under its row in Installed, with one button. First need: **Stremio
Enhanced's streaming server** — it looks for a Flatpak `com.stremio.Service`
(ewe has no Flatpak) or `~/.config/stremio-enhanced/streamingserver/server.js`;
Komble fetches Stremio's own `server.js` (≈ 7 MB, the version from
`version.txt` or stremio-service's `Cargo.toml`), checks size and that it is
not HTML, writes beside and renames. Curated Popular → Media: **Stremio** =
`stremio-linux-shell` (AUR, the official app, server + mpv inside);
*IntelliJ IDEA* = `intellij-idea-oss` (community edition left the repos).

## eep apps (0.26.0-beta, released 2026-11-22)

Where `eep` is on PATH, Komble gets **eep apps** as a source ([[eep]],
[[RFC-010 — eep]]): an "eep" source in Discover (also searched under All),
an "eep apps" group in Installed and Updates (Update, Update all), the app
page installs, updates, removes and links the homepage, and Settings ›
System shows "eep apps — Ready / Not ready" (`eep doctor`). Everything runs
through the `eep` CLI as the user (`crates/komble-core/src/eep.rs`), no password;
eep always exits 0, so the JSON reply decides, never the exit status.
Without eep nothing shows and nothing is spawned. Scenes since 0.29:
`--shot=discover-eep`, `discover-eepdown`, `discover-noeep`,
`settings-eepnotready` (the 0.28 dev mock's `?noeep` etc. went with the page).

## Apps go through eep (0.27.0-beta, released 2026-11-30)

komble-arch#28 (`v0.27.0-beta` on the merge `75acf92`), with eep 0.5.0-beta
— owner: "komble and eep should be behaving same way"
([[Apps Live in Applications — libraries do not]], decision 85). An app
eep's catalog offers is installed and removed with `eep install` / `eep
remove`, whichever tab it was found in; any other AppImage is handed to
`eep add`. So the app lands in `/Applications` either way. Libraries,
command-line packages, AUR builds and system upgrades stay Komble's own.
eep asks for the password itself (polkit); Komble never wraps it in its
own `pkexec`. An app eep installed (pacman knows it as `eep-<id>`) counts as
installed; progress comes from eep's activity file; readiness per source
from `eep doctor`. Without eep, or with an eep older than 0.5, everything
is as before. Not yet tried against a real eep 0.5.

## Installed is the Applications folder (0.28.0-beta, released 2026-12-05)

Decision 91, [[Komble Installed Is the Applications Folder]]: the Installed
page is a grid of the cards `eep list --all` lists (`eep_apps` reads each
card's `icon_data`, cached per card), one quiet source line under each name;
a click runs `eep run <id>` (`eep_start`, id-checked, its own process
group); ⋯ / right-click: Open, then Remove (eep / Komble AppImage / pacman
package — nothing for what `ewe` depends on, `pacman.rs` asks) or Hide (a
found app). Packages without a card are listed under the grid; without eep
the old lists (`InstalledLists.svelte`). `dev-mock.html`: `?nocards`,
`?eepfail=start`.

## Native on libewe (0.29.0-beta, released 2026-12-07)

komble-arch#30 (merge `e0832ed`, release run 47748839996, `[ewe]` publish run
47749758131); the port's record is `komble-arch/docs/KOMBLE-LIBEWE.md`.
Painted in ~150 ms instead of ~470, ~58 MB instead of ~390. Nothing that
calls Komble changed: `/usr/bin/komble`, every flag (`--updates`,
`--search=`, `--plugins`/`--addons`, `--options=`, `--settings`, a file to
install), `komble.desktop` (`StartupWMClass=komble`, the AppImage MIME
types), the polkit action and `komble-helper`, the files under
`io.github.komble.arch`, the `ewe-conf` writes. Single instance is the bus
name `org.ewe.komble`; a second launch hands its flags to the first window.
The package depends on `wayland`, `libxkbcommon`, `polkit`, `pacman`,
`pacman-contrib`, `fakeroot` (no WebKit, GTK or appindicator); `cargo build
--release --locked -p komble`. With it, the VM pass's fixes (also bugs in
0.28): `fakeroot` for `checkupdates`, pacman's `error:` lines first in a
failed run's reason, Relaunch Komble offered after Komble updates itself
(the restart table names `komble-arch`), a catalogue AppImage eep keeps
reads as installed. `--shot=<scene>` draws any page on demo data (115
scenes; `scripts/shots.sh` all of them in both themes, headless).

**Build-guard:** one `.tmp` name per icon download (`services/icons.rs`
`tmp_name()`) — a shared `.{pid}.tmp` let two downloads finishing together
store one app's icon under another's address, kept on disk from then on.
`src/lib/curated.js` stays at that path: ewe-os' `sync-curated.sh` copies it
and the app `include_str!`s it. komble-core finds `ewe-conf`/`ewe-plugin`/
`ewe-theme` in `$HOME/bin` or `/usr/bin`, not on PATH (a test must stub
there). `checkupdates` without `fakeroot` exits 1 with "Cannot find the
fakeroot binary" — every update count then reads "up to date".

## What Arch forced (not stylistic choices)

Structural differences vs the earlier Debian-targeted build — Arch is not
Debian with different command names:

1. **There is no per-package upgrade** — upgrading one package against a
   newer sync database is a *partial upgrade*, unsupported on Arch. Updates
   mean: refresh the databases, upgrade everything.
2. **AUR builds are user builds** — `makepkg` runs as *you*; only the final
   `pacman -U` is privileged (via a polkit helper). Reading the PKGBUILD
   first is a first-class part of the flow.
3. **AppImages are per-user by nature** — `~/.local/share/appimages`,
   no root at any point. Since 0.22 each runs from an unpacked copy in
   `.komble-run/<id>/` beside it (Exec `env APPIMAGE=… APPDIR=… <run dir>/AppRun`;
   the `.AppImage` is the fallback for one that refuses to unpack) — a FUSE mount
   and decompression on every launch cost Chrome 0.7 s.
4. *(the fourth lives in the README's "four things" section — see the repo
   for the full accounting)*

## Related

- [[The One File]] · [[ewe-sync]] · [[Update Flow]] · [[ewe-repo]] ·
  [[Roadmap and Status]] · [[Plugin System]] · [[Add-ons — opt-in, not preinstalled]]

> **Build guard:** no per-package upgrades, no shell in the privilege
> path, PKGBUILD on screen before any AUR build, and Komble never syncs
> the file. The full reasoning: [[Komble — Arch Forced Decisions]].
> One window: a reopen asks `core.open_main_window()`, never its own
> `WindowSpec::new(MAIN)` ([[libewe]]).
> Plugins: Komble never decides what is missing (the catalogue does) and
> never records a plugin's package dependencies as apps.
> Dialogs open in place and the scrim fades its colour, never its opacity —
> an opacity fade blinks in WebKitGTK (0.20.1; [[Troubleshooting Knowledge]]).
> An app's needs (0.24) are named per app id and fetched only from that
> app's vendor, version and size checked — no Flatpak, no guesses.
