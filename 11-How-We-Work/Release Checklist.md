---
tags:
  - ewe-map
  - how-we-work
title: Release Checklist
up: "[[Home]]"
---

# Release Checklist

How a release travels through the repos. The rule of thumb: **the ewe-repo
publish is the last step of every wave.**

## 1. The DE (ewe repo)

- [ ] `VERSION` (semver + `-alpha`/`-beta`) **and** `Globals.version`
      (shown in the Settings sidebar) **bumped together** — this is a
      contract, they drift apart otherwise.
- [ ] `release.sh` builds the artefact:
      `git archive HEAD → dist/ewe-<VERSION>.tar.zst` (zstd -19).
- [ ] `release.sh --publish` creates the GitHub release
      (tag `v<VERSION>`, `--prerelease` for alpha/beta).
- [ ] `get.sh` (the curl one-liner) installs that artefact into
      `~/.local/share/ewe` — the non-git install path.
- [ ] PKGBUILD/binary-release notes if the package changed (Komble,
      ewe-settings ships as GitHub releases installed by phase 20).
- [ ] **Plugins (0.25+):** every changed `ewe-plugin-<name>` repo has its
      `manifest.json` version bumped and is pushed; then
      `scripts/vendor-plugins.sh` re-vendors `plugins/<id>/` and updates
      `plugins/bundle.json` (repo, commit, version, `default`, `migrate`) in
      the same ewe commit. Never hand-edit `plugins/<id>/`
      ([[One repo per add-on]], [[Add-ons — vendored payload and bundle.json]]).
- [ ] `apiVersion` moved? Only if `Shell`, the public components or the
      manifest schema changed — then every plugin manifest moves with it.

## 2. The Tauri apps (komble-arch, ewe-settings, ewe-sync, ewe-apps)

- [ ] their own releases (GitHub releases; phase 20 installs from prebuilt
      binaries; the PKGBUILD is Komble's packaging path). `ewe-apps`
      (ewe Files · Player · Viewer, since 0.44) releases on a `v*` tag the
      same way — `VERSION` and the workspace `Cargo.toml` carry the version
      (since 0.9 all three are [[libewe]] apps built with cargo; until 0.8.1
      also the root `package.json`, Player's and Viewer's `package.json` and
      `tauri.conf.json`) ([[ewe-apps]]); the publish gate refuses a wave
      without an ewe-apps release.
- [ ] **every libewe app** (since 2026-12-14 all of ewe's apps): libewe and
      every `[patch.crates-io]` line (`iced_tiny_skia`, `clipboard_wayland`,
      `softbuffer` where used) at **one rev**; no `.cargo/config.toml` patch
      left in; drops checked in the nested Hyprland, not only in cage.
- [ ] remember: ewe-settings' footer shows **ewe's** version, not its own —
      don't "fix" that.

## 3. Cross-repo waves

- [ ] Features touching several repos merge as **one wave** (the RFC-005
      `nextcloud` branch wave set the pattern: ewe, komble-arch,
      ewe-settings, ewe-os, website — then publish).
- [ ] Public API changes (`qs ipc` verbs, ewe.conf schema, manifest
      `apiVersion`, keyring service names) are announced in the wave and
      updated in [[Contracts and Public API]].

## 4. ewe-repo publish

- [ ] Run the `publish` workflow after any ewe / komble-arch /
      ewe-settings / ewe-sync / ewe-web / ewe-apps / ewe-mail / ewe-calendar / ewe-safe / ewe-mobile release
      (ewe-browser until it was retired in 0.57.1) (triggers: manual `workflow_dispatch`,
      `repository_dispatch` type `publish`, Monday cron).
- [ ] It rebuilds everything from the latest releases + AUR PKGBUILDs and
      recreates the x86_64 release (`ewe.db` + packages).
- [ ] Read `ewe.db` as a computer gets it before the next step. GitHub keeps the old file for up to
      an hour when somebody just asked for it, and an ISO built meanwhile installs the old versions:
      `curl -fsSL …/releases/download/x86_64/ewe.db | tar -tz | grep '^ewe-'`.
- [ ] The publish signs every package and the db (`EWE_SIGNING_KEY`,
      key `639CA544…0763C1`) — new installs require signatures since
      2026-08-28 (see [[Unsigned Repo — for now]], now the history).

## 5. The ISO (ewe-os)

- [ ] `VERSION` (distro's own line) bumped.
- [ ] `sudo ./build.sh` → `out/ewe-<v>-x86_64.iso`; `./run-iso.sh` smoke
      test in QEMU/KVM (UEFI).
- [ ] Installer path re-tested in a throwaway VM (`ewe-install`).
- [ ] Plugins step (0.13.0-beta+): lists the payload's plugins, nothing
      pre-checked; pick a few → they, and only they, are installed and
      enabled on the target; the live session has the dock (`ewe-live-deploy`).

## 6. The website

- [ ] Pushing to `main` deploys via `.github/workflows/deploy.yml`
      (Pages → Source: GitHub Actions).
- [ ] Screenshots for changed surfaces: `docs/capture.sh` in the real DE
      → `docs/media/` → the site (screenshots live on the website, not in
      the repo).
- [ ] `src/tokens.css` re-vendored from `ewe/design/tokens.css` if the
      design system changed.

## 7. The vault

- [ ] Update `01-Overview/Roadmap and Status.md` + [[Version Ledger]].
- [ ] Any decision/contract change → `08-Decisions/`, `09-Rules/`,
      `12-Reference/`.
- [ ] Any new gotcha → the note's Build guard + [[Troubleshooting Knowledge]] if it exists.

## Related

- [[Packaging and Updates]] · [[Roadmap — Distro and Repo]] ·
  [[Development Loops]] · [[Conventions]]
