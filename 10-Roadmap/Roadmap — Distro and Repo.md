---
tags:
  - ewe-map
  - roadmap
title: Roadmap — Distro and Repo
up: "[[Home]]"
---

# Roadmap — distro & repo

Current: ewe-os **0.19.0-beta** (2026-12-14, the ISO for ewe 0.57.1 — every new install has ewe's ten apps, [[ewe-os ISO]]; 0.14.0-beta 2026-10-23 was the ISO for ewe 0.35); ewe-repo rolling, **signed** (since 2026-08-27).

## The one gate before standalone

**Repo signing** — **done 2026-08-27/28** (recorded 2026-12-14 from the
repos; [[Unsigned Repo — for now]] is the history). What shipped:

- [x] ewe-repo `publish` workflow signs every package + `ewe.db` (ewe-repo `ff9d4e2`)
- [x] `SigLevel = Required DatabaseRequired` in `install.sh` (phase 10, ewe
      `0b3950a`) and the ISO + both installers (ewe-os `c89bf7a`); ewe-repo's
      README still shows `Optional TrustAll` (stale)
- [x] key distribution: `pacman-key --add ewe.gpg` + `--lsign-key` (phase 10,
      the ISO's keyring, `ewe-install` hands the key to the target)
- [x] vault update: [[Unsigned Repo — for now]] flipped (2026-12-14)

## The ISO

- ISO pins nothing — live + installed roll forward via `pacman -Syu`.
- `ewe-install` wraps archinstall (disks/locale/users/bootloader) then
  layers the `[ewe]` repo, the `ewe` package, the greeter stack, per-user
  deploy.
- **0.17.0-beta (2026-11-21):** the GUI installer asks the language first,
  in its own words, and suggests keyboards, formats, spelling and typing
  from it; optional day-one apps (repo apps installed, AUR/AppImage picks
  waiting in Komble) — [[Language First — the installer asks in your words]].
  Still open: installer translations, the TUI (`ewe-install`) has no
  language/apps step.
- **Candidate polish for the standalone release:** installer progress/UX,
  a post-install first-login Welcome (already exists — verify it covers the
  Nextcloud restore offer), TROUBLESHOOTING coverage in `ewe-os/docs/`.

## The publish cadence

The Monday cron + `repository_dispatch` + manual `workflow_dispatch` (see
[[Packaging and Updates]]). Run after any ewe / komble-arch / ewe-settings /
ewe-sync release — the repo is the *last* step of every release wave.

## The one-wave merge pattern

Cross-repo features (the RFC-005 `nextcloud` branch wave) merge as **one
wave across ewe, komble-arch, ewe-settings, ewe-os and the website**, then
the repo publish rebuilds. Never merge half a wave — the apps on one side
and the shell on the other must not expect different contracts.

## Related

- [[ewe-repo]] · [[ewe-os ISO]] · [[Packaging and Updates]] ·
  [[Release Checklist]]
