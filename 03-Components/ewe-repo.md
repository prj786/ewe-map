---
tags:
  - ewe-map
  - component
title: ewe-repo
up: "[[Home]]"
---

# ewe-repo — the pacman repository

`~/Projects/ewe/ewe-repo` · [github.com/prj786/ewe-repo](https://github.com/prj786/ewe-repo)

The pacman repository for the ewe desktop. The rolling **x86_64** release of
this repo *is* the repository: `ewe.db` plus every package, rebuilt by the
`publish` workflow and hosted as a GitHub release.

## Use it

```ini
[ewe]
SigLevel = Required DatabaseRequired
Server = https://github.com/prj786/ewe-repo/releases/download/x86_64
```

(`ewe`'s `install.sh` — phase 10 — trusts the signing key and appends this to
`/etc/pacman.conf` for you; the ISO and both of its installers carry the same
stanza and key.)

```sh
sudo pacman -Syu        # updates the DE like any other package
sudo pacman -S ewe      # or: pull the whole desktop onto a fresh Arch install
```

## What `pacman -S ewe` pulls

```mermaid
flowchart LR
    EWE["ewe package"] --> PAY["payload → /usr/share/ewe"]
    PAY --> TOOLS["ewe-cloud · ewe-caldav ·<br/>ewe-mail · ewe-conf (WebDAV sync)"]
    PAY -.->|"no Google client"| G["Google: optional,<br/>user's own OAuth client file"]
    EWE --> DEPS["dependencies"]
    DEPS --> VK["vulkan-swrast, FIRST<br/>(claims vulkan-driver for zed —<br/>else pacman picks nvidia-utils)"]
    DEPS --> K["Komble"]
    DEPS --> S["ewe-settings"]
    DEPS --> SY["ewe-sync"]
    DEPS --> BR["ewe-web (0.54)<br/>ewe Web, the browser"]
    DEPS --> MAIL["ewe-mail (0.51)"]
    DEPS --> CAL["ewe-calendar (0.63, not released yet)"]
    DEPS --> APPS["ewe-apps (0.44)<br/>ewe Files · Player · Viewer"]
    DEPS --> AUR["prebuilt AUR packages<br/>(aur-packages.txt)"]
```

`ewe-safe` and `ewe-mobile` are **not** dependencies: they are separate
packages in `[ewe]` that the ISO's installers add in the same pacman run
(ISO 0.19, decision 104), so only new installs get them. Since 0.57.1 the
`ewe` package also `conflicts` with and `replaces` **`ewe-browser`** (and
`strongswan`), so `pacman -Syu` removes the retired Electron browser
([[Every New Install Has ewe's Apps — ewe Browser retired]]).

Since 0.44 ([[The Package Diet]]) `ewe-cast`, `gnome-network-displays`,
`kdeconnect`, `qt5-wayland`, `base-devel`, the old GTK apps and `mpv-uosc-git`
are **not** pulled by `ewe`: plugins' `requires` (Komble installs them with
the plugin) and Komble's `ensure_build_tools` cover them.

## Publish

`ewe-calendar` joins with ewe 0.63 (built, not released; [[ewe Calendar]]): its
release must exist before an `ewe` that depends on it is published.

The `publish` workflow rebuilds everything from the latest releases and AUR
PKGBUILDs and recreates the x86_64 release. Triggers:

- manual `workflow_dispatch`
- a `repository_dispatch` of type `publish`
- the **Monday cron**

Run it after any ewe / komble-arch / ewe-settings / ewe-sync / ewe-web /
ewe-apps / ewe-mail / ewe-calendar / ewe-safe / ewe-mobile release (ewe-browser until
0.57.1: ewe-repo#13 stopped carrying it). Since 2026-11-19 (ewe-repo#6) it downloads the newest
`prj786/ewe-apps` release too (`gh release download … --pattern
'*.pkg.tar.zst'`; a missing release is a warning the gate then turns into a
refusal).

**The fresh-install gate** resolves `pacman -Sp … gate/ewe` against the
freshly built database and refuses the publish when the tree contains
`jack2`, `tesseract-data-afr`, `papirus-icon-theme`, `iwd` or — since
2026-11-19 — **`nvidia-utils`** (the `vulkan-driver` pull, [[The Package Diet]]).
`papirus-icon-theme` left the list on 2026-12-29 (ewe-repo#14): ewe 0.58 depends on it (decision 107).

**The ewe-browser gate** (ewe-repo#13, 2026-12-14): the ewe contents gate
also wants **`replaces = ewe-browser`** in the `ewe` package's `.PKGINFO`.
A db without ewe-browser beside an `ewe` that does not replace it would
leave every machine that has it with an orphan that never updates; until
ewe's newest release replaces it, the publish refuses (the Monday cron too)
and the old repo stays up.

> **Build guard:** a db without ewe-browser needs an `ewe` that `replaces`
> it (the publish gate); testing an upgrade against a local `file://` repo,
> rebuild the db at least a second after the last `pacman -Sy` or use
> `pacman -Syy` — pacman compares the db's time to the second and otherwise
> answers "there is nothing to do" ([[Troubleshooting Knowledge]]).

## Known state

- **Signed since 2026-08-27** (ewe-repo `ff9d4e2`): the publish signs every
  package and `ewe.db` with the key `639CA544…0763C1` (an Actions secret;
  the public key ships as `ewe.gpg`). New installs require signatures:
  ewe's phase 10 since 2026-08-28 (`0b3950a`: the key first, then
  `SigLevel = Required DatabaseRequired`), the ISO and both its installers
  since 2026-08-28 (ewe-os `c89bf7a`). A machine whose `pacman.conf`
  already had an `[ewe]` stanza keeps it (phase 10 never rewrites it).
  ewe-repo's own README still says "unsigned" — stale (recorded
  2026-12-14, [[Unsigned Repo — for now]]).
- `pkgbuilds/` holds the package recipes; the `aur-packages.txt` list names
  the AUR packages that get prebuilt so users never build them
  (`mpv-uosc-git` left it 2026-11-19; `gnome-network-displays` stays, for
  the Cast plugin's `requires`).
- `reversal-icon-theme` **pkgrel 2** (2026-11-19): `hardlink -q -c
  usr/share/icons` — the 24 colour variants are full copies differing in
  ~285 of ~10,660 files; hard-linked they take **~14 MiB installed instead
  of 416 MiB** (~1.9 GB on a btrfs disk), and every icon is still a regular
  file to the loaders.

## Related

- [[Packaging and Updates]] · [[Update Flow]] · [[Komble]] ·
  [[ewe-os ISO]]
