---
tags:
  - ewe-map
  - component
title: eep
up: "[[Home]]"
---

# eep — the app manager: apps live in /Applications

`~/Projects/ewe/eep` · [github.com/prj786/eep](https://github.com/prj786/eep)
(Rust workspace, GPL-3.0; **0.7.0-beta** released 2026-12-30 — the cards of
ewe's packages follow the plain names (decision 108); **0.6.1-beta** released 2026-12-28 — the
watcher of `/Applications` survives the burst of cards at a first login;
**0.6.0-beta** released 2026-12-03 — an archive becomes an app, [[An Archive Becomes an App — Toolbox stays yours]],
decision 86; **0.5.0-beta** released 2026-11-30 — apps live in
`/Applications`, three sources, [[Apps Live in Applications — libraries do not]],
decision 85; 0.4.1-beta 2026-11-26 `X-Eep-Skip`; 0.4.0-beta 2026-11-23
AppImage cards; 0.3.0-beta 2026-11-23 installing shows; 0.2.0-beta
2026-11-23 every app is a card, [[Every App Is a Card — eep finds what is installed]],
decision 75; 0.1.0-beta 2026-11-22 — [[RFC-010 — eep]], decision 74).
Data site: **<https://prj786.github.io/eep>** (the repo's `gh-pages`).
Contract: `eep/docs/CARD.md` (the card, for Files, Komble and the website)
and `eep/docs/SOURCES.md` (where apps come from, the root step).

ewe's app manager, the macOS way: **applications live in `/Applications`**
— one folder for the whole computer. An app eep installed is a root-owned
folder `GIMP.eep/` with its `card.toml` and the app's own files; its
libraries are pacman's, in the system. An app that was on the computer
already (pacman, Steam, the user's own entries, ewe's apps) gets a small
card file beside them (`source = "system"`): removing that card hides the
app, restoring shows it, nothing is uninstalled. Install from Komble, with
`eep install`, or by dropping a card, an `.AppImage` or an archive into
`/Applications`; remove with `eep remove` (a password). pacman stays the
system's manager (Rule 10); ewe depends on eep (`eep>=0.5.0beta` since ewe
0.53).

```mermaid
flowchart LR
    CI["publish-index.yml (daily)<br/>eep-build: index · cards · patches"] -->|"orphan gh-pages commit"| SITE["prj786.github.io/eep<br/>channel · index · cards · icons · patches"]
    SITE -->|"eep index update"| CLI["eep (the client, as the user)"]
    ARCH["Arch mirrors<br/>(this system's package lists)"] -->|"pacman -Sp, download"| CLI
    GH["GitHub releases<br/>(AppImages)"] -->|"download, unpack as the user"| CLI
    NIX["cache.nixos.org<br/>signed NARs"] -->|"nix-store --realise"| CLI
    ARC["a downloaded archive<br/>(Make an app)"] -->|"eep add"| CLI
    CLI -->|"pkexec: a password"| HELP["eep-helper (root)<br/>pacman · twin package eep-&lt;id&gt;"]
    HELP --> APPS["/Applications/&lt;Name&gt;.eep/<br/>root's folder: card.toml + the app"]
    CLI --> CARDS["/Applications/&lt;Name&gt;.eep<br/>card files: found apps, Nix apps, Toolbox"]
    K["Komble 0.27"] --> CLI
    F["ewe Files 0.7<br/>Applications · Delete · Make an app"] --> CLI
```

## The pieces

| crate / file | job |
|---|---|
| `crates/eep-core` | formats: store paths, nix-base32, narinfo, `.ls` listings, index, card, catalog, patch manifest, desktop entries, GitHub releases, HTTP (IPv4/IPv6 race) |
| `crates/eep` | the client CLI — JSON on stdout, exit 0 (Rule 5): `ops/` (the commands), `pacman.rs`, `appimage/`, `archive/` (0.6), `nix.rs` (the ways an app comes), `system/` (found apps), `fetch.rs` (downloads) |
| `crates/eep-helper` | the one root step, `/usr/lib/eep/eep-helper` through polkit: `install`, `adopt`, `remove` (an administrator's password, kept a few minutes) and `refresh` (the system's own); builds the twin packages (`twin.rs`). No network code |
| `crates/eep-build` | the server side: `releases`, `index` (one Nix eval; Arch's package lists; each AppImage's newest release), `patches`, `cards`, `publish` |
| `catalog/apps.toml` | the apps eep offers and which way each comes: **285** (0.5) — 139 `arch`, 114 `appimage`, 32 `nix` |
| `packaging/` | the `eep` pacman package: `/Applications` (tmpfiles, root's, 1777), the helper and its polkit actions, `eep-refresh.service` (a pacman hook after every upgrade + a path unit on `/Applications`), the driver timer (system), the watcher + update timer (every user), the card MIME type + handler, `/var/cache/eep/local`, `/var/lib/eep/twins` (0700), `!include /etc/nix/eep.conf` |
| `test/` | `sandbox.sh`: a throwaway Arch system in bubblewrap (`sources.sh` 28 checks, `archives.sh` 24); container tests through podman (`e2e.sh`, `update.sh`, `install-flow.sh`) |
| `.github/workflows/` | `ci.yml`; `release.yml` (tag `v*` → `eep-*.pkg.tar.zst` + the bare binary); `publish-index.yml` (daily data site) |

## Three sources, one folder (0.5.0-beta, released 2026-11-30)

eep#6 (`v0.5.0-beta` on the merge `b0a3d1e`), with ewe 0.53.0-beta,
Komble 0.27.0-beta and ewe-apps 0.6.0-beta; `[ewe]` publish run
46425133417. Decision 85.

| `source` | from | where it lives |
|---|---|---|
| `arch` | Arch's repositories (and ewe's) | `/Applications/<Name>.eep/`; links in `/usr`; libraries by pacman |
| `appimage` | its makers' GitHub releases | `/Applications/<Name>.eep/app/` |
| `nix` | cache.nixos.org (AUR-only and command-line apps) | `/nix/store`; a card file in `/Applications` |

- **An app from Arch's repositories:** `pacman -Sp` plans with no root
  (from this computer's own package lists, never refreshed); eep downloads
  (5 at once, with progress); `pkexec eep-helper install` puts the files in
  pacman's cache, pacman installs the libraries (`--asdeps`) and checks the
  app's package, that checked file is unpacked into the folder, and the
  **twin package `eep-<id>`** goes in: nothing but links from `/usr/…` into
  the folder, depending on the app's libraries. The app is native, pacman's
  hooks run, the libraries leave with it. After every system upgrade
  `eep-refresh.service` unpacks a folder whose package moved; `eep updates`
  never lists such an app (its updates are the system's).
- **An AppImage:** downloaded (the index pins the sha256), unpacked **as
  the user**, copied into the folder by the helper's `adopt` (plain files,
  folders, links; root's; no setuid); the helper writes the launcher entry.
  Updates from the index. A file dropped into `/Applications` is installed
  the same way.
- **Remove:** `eep remove <id>` → `pacman -Rns eep-<id>` (links, and the
  libraries nothing else needs), then the folder. A user can't delete the
  root-owned folder.
- **Two indexes, one pointer:** `channels/<channel>.json` names the old
  format-0 index of the Nix apps (`index`, for an eep older than 0.5) and
  the full one (`full`). Firefox was a Nix app in 0.4 and is Arch's now:
  a card and an index entry with the same id but another source are two
  apps (`eep updates` lists it under `moved`).
- **What a store reads:** `eep available` has `source`, `installed` (and
  `"by": "pacman"` when pacman itself has it), `update`; `eep list` marks
  folders `"bundle": true`; `eep doctor` says `pacman.ready` and
  `pacman.behind` (system updates that must come first).
- Built by three Opus agents against one written specification, run for
  real by Fable; reviewed by two agents (the umask and ledger hole, a card
  that did not parse letting gc uninstall, and more — all fixed with
  tests).

## Apps made from archives (0.6.0-beta, released 2026-12-03)

eep#8 (merge `53bc2d1`), with ewe-apps 0.7.0-beta; decision 86.

- **`eep add <archive> [--program P]`** — Files' Make an app, or the
  archive dropped into `/Applications`. `.tar.gz/.xz/.zst/.bz2` and `.zip`
  are unpacked as the user (bsdtar, no owners, no xattrs; a member leaving
  the folder is refused), recognised (an AppDir, JetBrains Toolbox, a
  JetBrains IDE, an Electron app, an entry it ships, one program), given an
  `AppRun`, a launcher entry and an icon, and sealed like an AppImage. The
  card: `source = "appimage"`, `archive = "<file name>"`. The archive goes
  to the Trash; a newer archive of the same app updates the folder.
- **Libraries are checked first** (`DT_NEEDED`, read, never `ldd`): what is
  missing comes back as `{"ok":false,"missing":[…],"packages":[…]}`.
  Several programs → `{"ok":false,"choose":[…]}`, answered with
  `--program`. An installer or nothing to start → a plain refusal; the file
  stays.
- **JetBrains Toolbox stays the user's** (it updates itself): unpacked in
  `~/.local/share/eep/appimage/jetbrains-toolbox/<key>/`, writable, no
  password, with a card FILE in `/Applications`. **The IDEs it installs**
  get found cards `from = "toolbox"`, named from Toolbox's `state.json`
  ("RustRover", 2026.2.4).
- Tested: 140 unit tests; `archives.sh` 24 checks, the real Antigravity
  tarball on a bare system (21 libraries missing → 17 packages → made) and
  the real Toolbox 3.10.

## AppImages are cards (0.4.0-beta, released 2026-11-23)

eep#4 (`v0.4.0-beta` on the merge `1b8efa7`), with ewe-apps 0.4.2-beta
(the ready rule); `[ewe]` publish run 45230115798. Since 0.5 an AppImage
app is a folder in `/Applications` (above); what still holds:

- The card says `source = "appimage"` with `url` (https only), `sha256`
  (checked when the card names it; written once installed), `size`, and an
  optional `repo` — a GitHub repository whose newest release is the update
  (`eep updates` keeps the installed flavour of file; `eep update`
  downloads and unpacks first, then switches; no rollback).
- **A file is enough:** an `.AppImage` dropped into Applications, or given
  to `eep add`, becomes an app; the id comes from the entry inside
  (`org.gimp.GIMP.desktop` → `gimp`; `-appimage` when another kind has the
  id). A file still being copied waits until it is still. Such a card has
  no `url`: it works here and says so on another computer.
- **Run from the tree:** `eep run` becomes its `AppRun` with `APPDIR` set
  and no `APPIMAGE`, so the app does not try to replace itself. One that
  will not unpack is kept whole and run as it is (only an ELF file).
- Worth saying wherever one is offered: an AppImage shares nothing and
  gets no patches (an update is the whole file again), and is as
  trustworthy as the address in its card — the `sha256` pins the file.

## Found apps (0.2)

`crates/eep/src/system/`: one pass per watcher event (the watcher also
follows `$XDG_DATA_HOME/applications` and every `$XDG_DATA_DIRS/*/applications`),
under eep's lock, before any download. `~/.local/state/eep/found.json`
records `{id: {entry, hidden}}`; hiding writes a full copy of the entry with
`NoDisplay=true` + `X-Eep-Hides=<id>` into `~/.local/share/applications`
(a user-level entry is copied aside to `~/.local/share/eep/hidden/` first);
icons follow the icon theme spec (theme → `Inherits` → hicolor → pixmaps,
`magick` for > 96 KB). An entry marked `X-Eep-Skip=true` (0.4.1) is never
found; nor is one whose `Exec` points into a tree eep keeps (0.6: Toolbox's
own entries). The owner's machine (sandboxed HOME): 61 apps, 59 with an
icon, 0.6 s for the first pass.

**Build-guard** (`eep/PROTOTYPE.md` §10, gotchas 33–38): hide with
`NoDisplay`, never `Hidden` (GIO would forget the app — Files would
stop opening folders); a user-level entry replaces a system one entirely,
so the copy is the whole entry; never walk an icon theme (Reversal has
208,000 files); forget/hide only after a *sure* listing (a broken card or a
moved Applications folder changes nothing); every index field is validated
on fetch and load (root's driver timer reads it — Fable's review found
`release = "/etc/cron.d"` and `eep remove '../..'` reaching outside eep's
folders in 0.1); `OnlyShowIn` entries get cards (ewe's launcher shows them).

**Build-guard** (0.5 / 0.6, gotchas 54–60 in `PROTOTYPE.md` and the
2026-12-03 log): pkexec hands the caller's umask on — say every mode
outright (54); root reading a user's folder follows links and waits on
pipes — open with `O_NOFOLLOW | O_NONBLOCK`, regular files of the caller's
own, never more bytes than planned (55); `pacman -Qo` names any package a
repository ever had — a found card's `package` is a note, checked only
where a package is asked for (56); a test that writes a program and runs it
hits "Text file busy" — write it from a child (57); bsdtar under
`LC_ALL=C` fails on UTF-8 file names — use `C.UTF-8` (58); never rename an
app's folder away — an update swaps its contents (59); a dropped card has
the name its app's folder wants — the helper moves it aside and puts it
back on failure (60); never `pacman -U` a user's file (46). For archives:
never `ldd` an untrusted program; an Electron tarball's `version` file is
Electron's (read `app.asar`); many Arch packages declare no soname provide
(nss, nspr, libcups, the X libraries, mesa) — a table plus name guesses
checked to exist; Toolbox writes its own launcher and autostart entries
over eep's — entries that start a program in eep's trees are never found
and go with the card. See [[Troubleshooting Knowledge]].

## Installing shows (0.3.0-beta, released 2026-11-23)

Owner, after a day on the real machine: a card dropped into Applications
"feels like installed but 1st start takes like forever", and a click on a
card should open "a dialog with icon and name top of the install button".
eep#3, with ewe-apps 0.4.0-beta and ewe 0.49.1-beta; the contract is
`eep/docs/CARD.md`, "While an app installs".

- **Ready or not.** A root-owned folder with a `card.toml` is installed
  (0.5). A Nix app's card file is ready when
  `$XDG_STATE_HOME/eep/roots/<id>` links to the card's `out`. A found app
  always is. A dropped card or `.AppImage` is not an app yet.
- **How far.** `$XDG_RUNTIME_DIR/eep/activity.json` lists what eep fetches
  now: `id`, `card`, `what` (install/update), `state` (waiting →
  downloading → finishing, or failed + `error`), `done`/`total`/`download`
  bytes, `pid` (an entry of a dead eep is ignored).
- **`eep add <card>`** = Install: the card moves into `/Applications` and
  the app is fetched; not started. **`eep card <file>`** says what a card
  is before installing (`installed`, `ready`, `download`; `installable` for
  an arch app). **`eep open --ask`** (the card handler): an installed app
  starts; any other card goes to the installer (`ewe-files-app
  --install=<card>`, or `$EEP_INSTALLER`).
- **A card that arrives is installed as the index has the app today** —
  only an app the index does not have is fetched as its card names it.
- **Robustness:** one app that can't be fetched never stops the others; a
  failed install is tried again by `eep watch` (20 s, then less often) — but
  a closed password dialog is not asked again by itself; taking the card
  out while it downloads stops the download; starting an installed app
  never waits for eep's lock.

## Where it meets ewe

- **[[Komble]] 0.27.0-beta** (komble-arch#28): an app eep's catalog offers
  is installed and removed through `eep install` / `eep remove`, any other
  AppImage through `eep add`; never its own `pkexec` around eep. Since
  0.26.0-beta an "eep" source in Discover, Installed and Updates.
- **[[ewe-apps]] 0.7.0-beta** (Files): right-click an archive → **Make
  an app** (only with eep ≥ 0.6.0). **0.6.0-beta**: Applications is
  `/Applications`, an app's folder is one tile, Delete on it is `eep
  remove`. Earlier: the Install view and rings (0.4), the ready rule for
  AppImage cards (0.4.2), "update ewe" without eep (0.3.1).
- **ewe 0.53.0-beta**: `depends` `eep>=0.5.0beta` (phase 90 checks it and
  `/Applications`); the launcher's file search drops anything inside a
  `*.eep/` folder and, for one more release, `~/Applications`' cards. ewe
  0.49.1's Hyprland rule `eep-install` floats the small Install window,
  400×380.
- **[[ewe-repo]]**: the publish workflow takes the newest eep release's
  package — **required** since ewe 0.49 depends on it (ewe-repo#8).
- **[[Website]]** `/apps/`: Get downloads the card; `npm run apps` refreshes
  the page from an eep release.
- **`X-Eep-Skip=true`** (0.4.1-beta): Mobile's phone-app entries get no
  card ([[ewe Mobile — one ecosystem]], decision 80; the package
  `conflicts=('eep<0.4.1beta')`).

## Numbers

What was slow before 0.5 was the Nix closure, not eep: every command
answers in 2–90 ms; GIMP's closure is 367 MB, pacman's package 24 MB. For
Nix apps (`eep/bench/RESULTS.md`, [[RFC-010 — eep]]): weekly update 129 MB
vs 542 MB, warm launch within 2–5 % of pacman, delete → launcher gone in
0.5 s. The full index is 88 KB compressed (format 1).

## Open

- **Not seen yet:** a real polkit dialog (pkexec is stood in for in the
  sandbox), the podman container tests on 0.5, Komble against a real eep
  0.5, Toolbox updating itself inside eep's tree. The owner's real machine
  after `sudo pacman -Syu` is the test.
- Not yet: Komble calling `eep install` for what it installs with pacman
  itself; Files' Install window for an arch card (it gets
  `installable`); a polkit rule in ewe if installs should not ask.
- **Seen on a real boot** (2026-12-28, an installed system in QEMU): the path
  unit through a burst of cards and the pacman hook after an upgrade, both
  since 0.6.1; `test/refresh-path.sh` holds the units under a real systemd.
- **The website still describes eep 0.4** (`/apps/`: the file in
  Applications, the Trash removes it; `/docs/repositories/`:
  `~/Applications`, the Nix cache).
- Nix apps: real GPU (bench B11) not run; NVIDIA has no driver farm;
  unfree apps (Chrome, Steam, Discord) are not in the cache — Komble keeps
  them and they still get a found card.

## Related

- [[RFC-010 — eep]] · [[Apps Live in Applications — libraries do not]] · [[An Archive Becomes an App — Toolbox stays yours]] · [[Komble]] · [[ewe-apps]] · [[ewe-repo]] · [[Website]] · [[Rules of the House]] · [[Troubleshooting Knowledge]]
