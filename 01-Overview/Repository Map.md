---
tags:
  - ewe-map
  - overview
title: Repository Map
up: "[[Home]]"
---

# Repository Map

The project is **12 product repos + 16 plugin repos** (14 plugins in the
payload, `ewe.companion`, and the example; plus this vault, the `design-mockups/` folder and dev worktrees in
`.wt/`). All under the `prj786` GitHub org; checked out locally at
`/home/scubba/Projects/ewe/`. The ten `ewe-plugin-*` repos created
2026-10-04 exist locally (`main`, one or two commits each); the lead
creates the GitHub remotes and pushes.

| repo | role | stack |
|---|---|---|
| [`ewe`](https://github.com/prj786/ewe) | the desktop environment + `ewe` package + CLI tools + design system | Hyprland, Quickshell/QML, Bash, Python |
| [`ewe-os`](https://github.com/prj786/ewe-os) | the distro: archiso profile → live/install ISO | archiso, bash |
| [`ewe-repo`](https://github.com/prj786/ewe-repo) | the `[ewe]` pacman repository (published to GitHub releases) | pacman, GitHub Actions |
| [`ewe-cursors`](https://github.com/prj786/ewe-cursors) (public) | ewe's own cursor themes, Delta Sight and Facet Spine; package `ewe-cursor-theme`, a dependency of `ewe` since 0.62 (decision 113) | Python, rsvg-convert, xcursorgen |
| [`komble-arch`](https://github.com/prj786/komble-arch) | Komble — the software manager | Rust on libewe (iced 0.14) since 0.29.0-beta; Tauri v2 + Svelte 5 before |
| [`ewe-settings`](https://github.com/prj786/ewe-settings) | the Settings app | Rust on libewe (iced 0.14) since 0.28.0-beta; Tauri v2 + Svelte 5 before |
| [`ewe-sync`](https://github.com/prj786/ewe-sync) | the account & sync app (RFC-006, ex-"Flock") | Rust on libewe (iced 0.14) since 0.19.0-beta; Tauri v2 + Svelte 5 before |
| [`ewe-cast`](https://github.com/prj786/ewe-cast) | `ewe-castd` — headless casting daemon (RFC-004) | Python on GLib, GStreamer (C) |
| [`ewe-browser`](https://github.com/prj786/ewe-browser) | ewe browser — the Electron browser, files and music app ([[ewe-browser]], last 0.9.0-beta); **retired in ewe 0.57.1** (`ewe` replaces it, `[ewe]` dropped it); repo kept, not archived | Electron 44 (castlabs) + Solid, TypeScript |
| [`ewe-web`](https://github.com/prj786/ewe-web) (public; was `ewe-browser-next`; checkout `ewe-browser-next/`, `ewe-web/` links to it) | Web — ewe's browser on Firefox's engine: a thin patch queue over the release tarball, ewe's chrome in JS/CSS, the `ewe-web-core` sidecar; an eep app (AppImage) beside ewe-browser ([[ewe-web]], 0.1.0-beta, RFC-013) | Firefox 162 (Gecko) + chrome JS/CSS, Rust sidecar; MPL-2.0 |
| [`libewe`](https://github.com/prj786/libewe) (public) | libewe — ewe's UI toolkit: upstream iced 0.14 + the design system + an app runtime (+ a patched `iced_tiny_skia`); ewe's apps moved to it one at a time — the first was Files (ewe-apps 0.8.0-beta); since 2026-12-14 all nine of RFC-014's list ([[libewe]], 0.1.0-alpha.1, unreleased, taken from git by rev; RFC-014) | Rust, iced 0.14; GPL-3.0-or-later |
| [`ewe-apps`](https://github.com/prj786/ewe-apps) | Files, Player, Viewer — the desktop's file manager, media player and viewer, one package `ewe-apps`, a dependency of `ewe` ([[ewe-apps]], 0.1.0-beta, 2026-11-19; replaced Nemo/Engrampa/imv/Zathura/mpv; 0.8.0-beta, 2026-12-06: Files on libewe; 0.9.0-beta, 2026-12-14: Viewer and Player on libewe) | Rust on libewe (iced 0.14, tiny-skia) for all three; GStreamer (`waylandsink`), poppler-glib, Blitz, calamine |
| [`ewe-mobile`](https://github.com/prj786/ewe-mobile) (public) | Mobile: your phone in one window — phone, messages, contacts, notifications, media, files, screen, apps, remote, devices — over KDE Connect's daemon; the bar glyph, the Quick settings page and the dock button stay the `ewe.phone` plugin's ([[ewe Mobile]], 0.3.0-beta released 2026-12-14; opt-in package in `[ewe]`) | Rust on libewe (iced 0.14) since 0.3.0-beta, zbus; Tauri v2 + Svelte 5 before |
| [`ewe-mail`](https://github.com/prj786/ewe-mail) (public) | Mail: Gmail and any other account in one inbox — read, reply, forward, write, search; binary `ewe-mail-app`; accounts stay in Sync, notifications stay the `ewe.mail` plugin's ([[ewe Mail]], 0.1.0-beta released 2026-11-27; preinstalled since ewe 0.51.0-beta, the Mail plugin 2.0.0's one source; 0.2.0-beta 2026-12-14 on libewe) | Rust on libewe (iced 0.14) + Blitz since 0.2.0-beta; Tauri 2.12 + Svelte 5 before; Rust (async-imap, lettre, ammonia, rusqlite) |
| [`ewe-calendar`](https://github.com/prj786/ewe-calendar) (public) | Calendar: Nextcloud, Google and on-this-computer calendars in one window; the one source of the desktop's calendar ([[ewe Calendar]], 0.1.0-beta built 2027-01-01, not released; a dependency of `ewe` from 0.63) | Rust on libewe (iced 0.14), SQLite; GPL-3.0-or-later |
| [`ewe-companion`](https://github.com/prj786/ewe-companion) | the desktop companion: `ewe-companiond` daemon, `ewe-companion` CLI + Claude Code hook relay, the Claude Code plugin; later a window (RFC-007; shown as Shaun; 0.2.1-beta, released, package in [ewe]) | Rust (tokio, rusqlite) |
| [`ewe-plugin-companion`](https://github.com/prj786/ewe-plugin-companion) | plugin `ewe.companion`: the island in the bar's centre + the card drop (0.5.0, API 3; vendored in ewe 0.30.0-beta) | QML |
| [`ewe-safe`](https://github.com/prj786/ewe-safe) | Safe, the password manager: `ewe-safed` daemon, `ewe-safe` CLI, the `ewe-safe-app` window, passkeys, an SSH agent ([[ewe-safe]], RFC-008, 0.6.0-beta) | Rust (keepass-rs); the window on libewe (iced 0.14) since 0.6.0-beta, Tauri v2 + Svelte 5 before |
| [`eep`](https://github.com/prj786/eep) | eep, the app manager: apps live in `/Applications` — an installed app is a root-owned folder, every other app a small card; apps come from Arch's repositories (through pacman, by `eep-helper`), their makers' AppImages, the Nix binary cache, or an archive you downloaded; a server-made index on its GitHub Pages ([[eep]], RFC-010, decisions 85–86, 0.6.1-beta; a dependency of `ewe` since 0.49) | Rust (client `eep`, root helper `eep-helper`, server `eep-build`), pacman and Nix underneath |
| [`prj786.github.io`](https://github.com/prj786/prj786.github.io) | the website | SvelteKit 2 + Svelte 5, static |
| [`ewe-plugin-clipboard`](https://github.com/prj786/ewe-plugin-clipboard) | plugin: clipboard history + emoji (1.1.1, API 2) | QML |
| [`ewe-plugin-screenshot`](https://github.com/prj786/ewe-plugin-screenshot) | plugin: screenshots (1.1.0, API 2) | QML |
| [`ewe-plugin-passwords`](https://github.com/prj786/ewe-plugin-passwords) | plugin: password fill (1.3.0, API 2) | QML, bash |
| [`ewe-plugin-insomnia`](https://github.com/prj786/ewe-plugin-insomnia) | plugin: Insomnia / keep awake (1.0.0, API 3) | QML |
| [`ewe-plugin-sysmon`](https://github.com/prj786/ewe-plugin-sysmon) | plugin: CPU + memory meters (1.0.0) | QML, sh |
| [`ewe-plugin-ssh`](https://github.com/prj786/ewe-plugin-ssh) | plugin: SSH hosts + tunnels (1.0.0) | QML |
| [`ewe-plugin-vpn`](https://github.com/prj786/ewe-plugin-vpn) | plugin: NetworkManager VPNs (1.0.0) | QML |
| [`ewe-plugin-media`](https://github.com/prj786/ewe-plugin-media) | plugin: Music / MPRIS card (1.0.0) | QML |
| [`ewe-plugin-places`](https://github.com/prj786/ewe-plugin-places) | plugin: Places file browser (1.0.0) | QML |
| [`ewe-plugin-phone`](https://github.com/prj786/ewe-plugin-phone) | plugin: Phone / KDE Connect (1.0.0) | QML, Python |
| [`ewe-plugin-mail`](https://github.com/prj786/ewe-plugin-mail) | plugin: Mail — IMAP + Gmail visuals (1.0.0) | QML |
| [`ewe-plugin-cast`](https://github.com/prj786/ewe-plugin-cast) | plugin: Cast to TV — the shell end of ewe-castd (1.0.0) | QML, sh |
| [`ewe-plugin-dock`](https://github.com/prj786/ewe-plugin-dock) | plugin: the Dock + pinned-apps popup (1.0.0) | QML |
| [`ewe-plugin-safe`](https://github.com/prj786/ewe-plugin-safe) | plugin: Safe — bar lock, Quick Access, tile (1.0.0, API 3) | QML |
| [`ewe-plugin-example`](https://github.com/prj786/ewe-plugin-example) | the reference plugin to copy (API 2) | QML |

## How they depend on each other

```mermaid
graph LR
    subgraph plugins["14 plugin repos (vendored into ewe/plugins/ by vendor-plugins.sh)"]
        P1["clipboard · screenshot · passwords"]
        P2["insomnia · sysmon · ssh · vpn"]
        P3["media · places · phone · mail · cast · dock · safe"]
    end
    P4["ewe-plugin-example"]

    P1 -->|"vendored, installed on request"| EWE["ewe<br/>desktop + package"]
    P2 --> EWE
    P3 --> EWE
    P4 -.->|"third-party style: ewe-plugin add"| EWE

    CAST["ewe-cast"] -->|"driven by the<br/>ewe.cast add-on's IPC"| EWE

    K["komble-arch"] -->|"packaged into"| REPO["ewe-repo<br/>[ewe] pacman repo"]
    S["ewe-settings"] --> REPO
    SY["ewe-sync"] --> REPO
    APPS["ewe-apps<br/>Files · Player · Viewer"] --> REPO
    EEP["eep<br/>apps in /Applications"] --> REPO
    EWE --> REPO
    CAST --> REPO

    REPO -->|"pinned in"| OS["ewe-os<br/>ISO / installed system"]
    EWE -->|"preinstalled in"| OS

    WEB["prj786.github.io"] -.->|"documents"| OS
    WEB -.->|"documents"| EWE
    WEB -.->|"vendors tokens.css from"| EWE
```

Notes on the graph:

- The ISO **pins nothing** — it preconfigures the `[ewe]` repo so live and
  installed systems roll forward with plain `pacman -Syu`. See [[Packaging and Updates]].
- The 14 plugins ship **inside the ewe payload** but are **not installed on
  a fresh machine**; `ewe-plugin install <id>` (Komble → Plugins) puts one
  in, `remove` takes it out, `migrate` keeps upgraders' features. Fix an
  plugin in its repo, then re-vendor ([[One repo per add-on]]).
- ewe-cast is a separate daemon repo but ships in the same package flow and
  is driven entirely from the `ewe.cast` plugin. See [[ewe-cast]] · [[Cast Plugin]].

## Per-repo deep dives

[[ewe Desktop]] · [[ewe-os ISO]] · [[ewe-repo]] · [[Komble]] ·
[[ewe-settings]] · [[ewe-sync]] · [[ewe-cast]] · [[ewe-apps]] · [[eep]] · [[ewe Mobile]] · [[ewe Mail]] · [[ewe Calendar]] · [[Website]] ·
the plugins under [[Plugin System]]
