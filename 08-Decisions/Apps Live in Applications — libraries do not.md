---
tags:
  - ewe-map
  - decisions
title: Apps Live in Applications — libraries do not
up: "[[Decision Index]]"
---

# Apps live in /Applications — libraries do not

**Decided 2026-11-30** (owner: "i want every apps to be installed in
applications directory. even official arch repos and appimages. now its
cluncky and slow, i want fast deliverable packages", then, on the first
version: "the design is simple. applications live in /Applications. libs
and dependencies dont. we can have password for install and for removing
it. but komble and eep should be behaving same way … also if i download
appimage just drag and dropping in /Applications should be doing same".
Asked, he chose the system-wide `/Applications` and a small card for apps
pacman already had; decision 85). **Released 2026-11-30** as eep
0.5.0-beta, ewe 0.53.0-beta, Komble 0.27.0-beta and ewe-apps 0.6.0-beta.
**Amends decisions 74 and 75**: the folder was `~/Applications`, and every
app eep installed came from the Nix cache. Contract: `eep/docs/SOURCES.md`
and `eep/docs/CARD.md`.

## What lives where

```text
/Applications/              made by eep's package: root's, 1777, sticky
  GIMP.eep/                 an installed app: a FOLDER, root's
    card.toml               who it is (the card)
    usr/bin/gimp …          the app's own files
  Zen Browser.eep/          an AppImage, unpacked: card.toml + app/AppRun …
  Kitty.eep                 a small card FILE: an app pacman already had

/usr/bin/gimp -> /Applications/GIMP.eep/usr/bin/gimp     links only
/usr/lib/…                                               libraries: pacman's
```

- **An installed app is a folder** `/Applications/<Name>.eep/`, owned by
  root, with its `card.toml` and the app's own files. A file manager shows
  it as one app and never opens it as a folder.
- **An app that was on the computer already** (pacman, Steam, the user's
  own entries, ewe's apps) keeps a small card file beside the folders
  (`source = "system"`, decision 75). Its Trash still hides it.
- **An app from the Nix cache** is still a card file: its files are in
  `/nix/store`.
- **Libraries and dependencies are pacman's**, in the system, shared.
- **Anyone may drop a file into `/Applications`** (sticky, like `/tmp`): a
  dropped card or `.AppImage` is a request to install, never a program to
  run. ewe never makes the folder; eep's package does (a tmpfiles rule).

## Three ways an app comes, one folder it lands in

| `source` | from | downloaded | where it lives |
|---|---|---|---|
| `arch` | Arch's repositories (and ewe's) | the package, and the libraries not here yet | `/Applications/<Name>.eep/`; libraries in `/usr` |
| `appimage` | its makers' GitHub releases | one file | `/Applications/<Name>.eep/app/` |
| `nix` | cache.nixos.org | the closure; updates as binary patches | `/nix/store`; a card file in `/Applications` |

The catalog names the fastest way that has the app: in Arch's
repositories → `arch`; not there but its makers publish an AppImage →
`appimage`; the rest (AUR-only apps, command-line apps) → `nix`. The
catalog grew from 43 to 285 apps (139 Arch, 114 AppImages, 32 Nix).
Nothing is ever built on the person's computer.

## The one root step

`/usr/lib/eep/eep-helper`, through polkit (`pkexec`), is the only part of
eep that runs as root. Install (`install`, `adopt`) and remove (`remove`)
ask for an administrator's password, kept a few minutes
(`auth_admin_keep`); `refresh` is the system's own.

- **The twin package.** For every app the helper builds `eep-<id>`: a
  pacman package of nothing but symlinks from `/usr/…` into the app's
  folder, depending on the app's libraries, installed with `pacman -U`.
  The app is native (no sandbox), pacman's hooks run, the libraries can't
  be taken for orphans. An installed `eep-<id>` is eep's record.
- **Install (arch):** `pacman -Sp` plans with no root; eep downloads; the
  helper copies the files into pacman's cache, pacman installs the
  libraries (`--asdeps`) and checks the app's package, the checked file is
  unpacked into the folder, the twin goes in. Any failure undoes all of it.
- **Install (AppImage):** unpacked as the user, never as root; the helper
  copies the tree (plain files, folders, links; root's; no setuid).
- **Remove:** `pacman -Rns eep-<id>`, then the folder.
- **Refresh:** a pacman hook after every upgrade, and a path unit on
  `/Applications`, start `eep-refresh.service`: a folder whose package
  moved is unpacked again; a twin whose folder is gone is removed.
- **No partial upgrades:** the helper never runs `pacman -Sy`; a system
  behind its own package lists is refused (`eep doctor` →
  `pacman.behind`) — Rule 10.

## Komble and eep do the same thing

Komble 0.27.0-beta (komble-arch#28) installs and removes an app eep's
catalog offers with `eep install` / `eep remove`, whichever tab it was
found in, and hands any other AppImage to `eep add`. Libraries,
command-line packages, AUR builds and system upgrades stay Komble's own.
eep asks for the password itself; Komble never wraps it in its own
`pkexec`. Without eep, or with an eep older than 0.5, Komble works as
before.

## ewe Files and ewe

- **ewe Files 0.6** (ewe-apps#11): Applications is `$EEP_APPS_DIR`, else
  `/Applications`, else `~/Applications` (an eep not installed from its
  package). A `.eep` folder is an app only when the folder and its
  `card.toml` (a regular file, never a link) are root's. Delete on an app
  is `eep remove <id>` (the password dialog); a found app's card keeps its
  Trash.
- **ewe 0.53** (ewe#107): depends on `eep>=0.5.0beta`; the launcher's file
  search drops anything inside a `*.eep/` folder, and keeps
  `~/Applications`' cards out for one more release (a migration — eep
  moves the old cards over by itself).

## Why

- It is the owner's design: one folder of apps for the whole computer, the
  macOS way.
- What was slow was not eep's code (every command answers in 2–90 ms) but
  the only way an app could come: a Nix closure (GIMP 367 MB against
  pacman's 24 MB). ewe *is* an Arch system, so the system's own package is
  the fastest thing to deliver. NVIDIA has no Nix driver farm yet.
- On the owner's machine all 71 cards were found apps: not one had come
  through eep.

## What it amends

- **Decision 74** ([[RFC-010 — eep]]): "one card per app in
  `~/Applications`, apps from the Nix cache, no password" → apps in
  `/Applications`, three sources, a password to install and remove.
- **Decision 75** ([[Every App Is a Card — eep finds what is installed]]):
  found cards now live in `/Applications`. An installed app's folder is
  root's, so a user can't trash it; Delete is `eep remove`.
- **Rule 10** ([[Rules of the House]]): pacman stays the only manager of
  the system; eep's arch apps go in through pacman itself.

> **Build guard:** a folder in `/Applications` is an app only when root
> owns it and its `card.toml` (a regular file). *Breaks if violated:*
> anybody can drop a folder there (the folder is 1777), and Files or eep
> would start a program from it as another user.
>
> **Build guard:** never `pacman -U` a user's file. The helper takes
> package NAMES and copies downloads into pacman's cache, where pacman
> checks them (`LocalFileSigLevel = Optional` is Arch's default). The only
> files installed with `-U` are the twins the helper built itself.
> *Breaks if violated:* any user installs any package as root.
>
> **Build guard:** an update swaps the folder's contents, never the folder
> (eep gotcha 59). *Breaks if violated:* for an instant the name is free in
> a folder anybody can write to, while `/usr`'s links point at it.

Verified 2026-11-30: 123 unit tests; `test/sandbox.sh` (28 checks, a
throwaway Arch system in bubblewrap, the real pacman): Galculator's files
in its folder with `/usr` links and a twin depending on gtk3, a refresh, a
remove taking folder, links and gtk3, a damaged package refused by pacman,
a dropped card and a dropped `.AppImage` becoming folders, an AppImage,
ripgrep from the Nix cache. **Not run:** a real polkit dialog, the systemd
units and the pacman hook, Komble against a real eep 0.5.

## Related

- [[eep]] · [[RFC-010 — eep]] · [[Every App Is a Card — eep finds what is installed]] · [[An Archive Becomes an App — Toolbox stays yours]] · [[Komble]] · [[ewe-apps]] · [[Rules of the House]]
