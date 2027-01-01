---
tags:
  - ewe-map
  - hub
title: Home
---

# Home — the ewe project map

**ewe** *(the sheep)* is an Arch-based **operating system** built by
[scubba](https://github.com/prj786): a full desktop environment (Hyprland +
Quickshell), a software manager, a settings app, an account/sync app, a
casting daemon, its own pacman repository, an installable ISO and a website.
The whole project lives in `/home/scubba/Projects/ewe/`.

> One-line summary: **a themed, dark, Wayland desktop that treats the whole
> machine as one file (`ewe.conf`), syncs that file through your own
> Nextcloud, and installs itself from a custom ISO.**

> **Here to work on ewe?** Start at [[00 Onboarding]], then
> [[Rules of the House]] and [[Decision Index]].

## The big picture

```mermaid
flowchart TB
    YOU["you"] -->|boots the ISO| ISO["ewe-os<br/>live / install ISO"]
    YOU -->|uses| DE["ewe desktop<br/>Hyprland + Quickshell"]
    ISO -->|installs| DE
    REPO["ewe-repo<br/>[ewe] pacman repo"] -->|"pacman -Syu<br/>rolling updates"| DE

    DE --> SHELL["shell core: bar · launcher · Overview ·<br/>Quick settings · lock · OSD · Welcome"]
    DE --> PLUGINS["14 plugins (opt-in): dock · Places · music ·<br/>Insomnia · sysmon · SSH · VPN · phone · mail · cast ·<br/>clipboard · screenshot · passwords · Safe (+3rd-party plugins)"]
    PLUGINS --> CAST["ewe-castd<br/>Miracast / Chromecast"]

    KOMBLE["Komble"] -->|records installs| ONEFILE["the one file<br/>~/.config/ewe/ewe.conf"]
    SETTINGS["ewe-settings"] -->|edits| ONEFILE
    SYNC["ewe-sync"] -->|"push / pull<br/>folders"| NEXT["your Nextcloud"]
    ONEFILE --> NEXT
    DE --> ONEFILE

    WEB["prj786.github.io"] -.->|documents| ISO
```

## Index

**Start here**
- [[00 Onboarding]] — the guide for anyone (or anything) working on ewe

**01 — Overview**
- [[What is ewe]] — the pitch, in detail
- [[Repository Map]] — the 12 product repos + 16 plugin repos and how they relate
- [[Roadmap and Status]] — versions, RFCs, what's shipping vs planned
- [[Glossary]] — Quickshell, layer-shell, Komble, the one file, …

**02 — Architecture**
- [[System Architecture]] — layers, from ISO to keyring
- [[Desktop Shell]] — Hyprland + Quickshell anatomy
- [[Shell Singletons]] — Globals, Theme, AudioState, HyprMon, BtAgent, phone bridge
- [[The One File]] — `ewe.conf`, RFC-001
- [[Account and Sync]] — Nextcloud account, RFC-005/006
- [[Auth Broker]] — `ewe-auth`, tokens, Google as optional extra
- [[Packaging and Updates]] — ewe-repo publish pipeline

**03 — Components** (one note per repo)
- [[ewe Desktop]] · [[ewe-os ISO]] · [[ewe-repo]] · [[Komble]] ·
  [[ewe-settings]] · [[ewe-sync]] · [[ewe-cast]] · [[ewe-safe]] ·
  [[ewe-browser]] (retired in 0.57.1) · [[ewe-web]] (Web, the browser) · [[ewe-apps]] (Files · Player · Viewer, 0.44; Files on libewe since 0.8) · [[libewe]] (ewe's toolkit on iced) · [[Website]]
- [[Google Extras]] · [[Phone and VPN]] — the optional integrations
- [[ewe Mobile]] — your phone in one window, over KDE Connect's daemon (0.2.1-beta, 2026-11-27; public, opt-in in `[ewe]`) — the phone's screen and apps as windows, its notifications as ewe cards, an Android app with ewe's face: [[ewe Mobile — one ecosystem]], [[RFC-012 — ewe Mobile, both halves]]
- [[ewe Calendar]] — Calendar: Nextcloud, Google and on-this-computer calendars, the desktop's one calendar source (`ewe-calendar`; 0.1.0-beta built 2027-01-01, not released), [[Calendar Owns the Desktop's Calendar]]
- [[ewe Mail]] — Gmail and any other account in one inbox, one window (`ewe-mail-app`; 0.1.0-beta, 2026-11-27; preinstalled since ewe 0.51.0-beta) — accounts stay in Sync, notifications stay the plugin's, [[ewe Mail — a window over your mail]]

**04 — Plugins** (API 3; first-party ones not pre-installed since 0.25)
- [[Plugin System]] · [[Example Plugin]]
- Plugins: [[Clipboard Plugin]] · [[Screenshot Plugin]] · [[Passwords Plugin]] ·
  [[Insomnia Plugin]] · [[System Monitor Plugin]] · [[SSH Plugin]] ·
  [[VPN Plugin]] · [[Music Plugin]] · [[Places Plugin]] · [[Phone Plugin]] ·
  [[Mail Plugin]] · [[Cast Plugin]] · [[Dock Plugin]] · [[Safe Plugin]]

**05 — Workflows**
- [[Install Flow]] · [[Update Flow]] · [[Cast Flow]] ·
  [[Sync and Backup Flow]] · [[Settings Flow]] · [[Pairing a Phone]]

**06 — Design**
- [[Design System]] · [[Theming Pipeline]] · [[Mockups and Screenshots]]

**07 — Development**
- [[Repo Layout]] · [[CLI Tools]] · [[Worktrees and Screenshots]]

**08 — Decisions** (the "why" — don't relitigate)
- [[Decision Index]] · [[Foundation Choices]] ·
  [[RFC-001 — The One File]] · [[RFC-005 — Nextcloud Account]] ·
  [[RFC-006 — ewe-sync App]] · [[RFC-007 — ewe Companion]] · [[RFC-008 — ewe Safe]] · [[RFC-002 — Auth Broker]] ·
  [[RFC-004 — ewe-castd, Python not Rust]] ·
  [[Process Split — Shell vs Apps]] · [[Plugins Unsandboxed]] ·
  [[Komble — Arch Forced Decisions]] · [[Unsigned Repo — for now]] ·
  [[Terminal Shell — zsh in kitty, bash at login]] · [[One Mark — the line-art logo]] · [[The Logo Is a Ewe of Tiled Windows — plain names, original icons]] ·
  [[Overview Takes the Screen]] · [[App Icons — one line glyph per app]] ·
  [[Parked and Rejected Ideas]]
- 0.25 (2026-10-04): [[Add-ons — opt-in, not preinstalled]] ·
  [[Add-ons — vendored payload and bundle.json]] ·
  [[Add-ons — one-time migration for upgraders]] · [[Plugin API 3]] ·
  [[Insomnia — the name for keep awake]] · [[One repo per add-on]] ·
  [[Add-on deps declared, not split]] · [[Quiet Lid — touch only a disabled panel]] ·
  [[Gmail Split — core Google, Mail add-on]] · [[X11 Scale — smallest lit scale]]
- 2026-10-15: [[Browser History — SQLite, synced clear records]] ·
  [[Safe in the Browser — guards, not a page click]] (and the RFC-008 amendment)
- 2026-10-17/18: [[Browser Bottom Bar — workspaces and tools]] ·
  [[Browser Passwords — Safe only]] · [[Four Fingers — ewe browser's workspaces]] ·
  [[Site Permissions — ask per site]]
- 2026-11-19 (0.44): [[ewe's Own Apps — Files, Player, Viewer]] ·
  [[The Package Diet]] · [[Password Sign-in — a reversal]] ·
  [[Apps Are Not Resident]]

**09 — Rules** (the contracts)
- [[Rules of the House]] · [[Contracts and Public API]] · [[Security Posture]]

**10 — Roadmap** (what's next)
- [[Roadmap — Desktop and One File]] · [[Roadmap — Komble]] ·
  [[Roadmap — ewe-sync]] · [[Roadmap — ewe-cast]] ·
  [[Roadmap — ewe-companion]] · [[Roadmap — ewe-safe]] · [[Roadmap — Distro and Repo]] · [[Open Questions]]

**11 — How we work**
- [[Development Loops]] · [[Testing and QA]] · [[Release Checklist]] ·
  [[Conventions]] · [[Troubleshooting Knowledge]]

**12 — Reference** (the sheets)
- [[Quick Answers]] — the 30 top questions, answered in one line each
- [[IPC Verb Reference]] · [[EWE-CONF Schema Reference]] ·
  [[Keymap Reference]] · [[Plugin Manifest Reference]] ·
  [[Storage Map]] · [[Version Ledger]]
