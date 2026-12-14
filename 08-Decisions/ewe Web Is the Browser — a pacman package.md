---
tags:
  - ewe-map
  - decisions
title: ewe Web Is the Browser — a pacman package
up: "[[Decision Index]]"
---

# ewe Web Is the Browser — a pacman package

> **Since ewe 0.57.1-beta (2026-12-14) ewe Web is the only browser**
> ([[Every New Install Has ewe's Apps — ewe Browser retired]], decision 104):
> `ewe` `conflicts` with and `replaces` the Electron `ewe-browser`, so
> `pacman -Syu` removes it, and `[ewe]` no longer carries it. "ewe-browser stays
> in `[ewe]`" below no longer holds. The person's ewe Browser data stays
> (`~/.config/ewe-browser`, `ewe/browser/` on the account); ewe Web imports none
> of it yet.

**Decided 2026-12-04** (owner: "now i want you to update ewe web. so
basically ewe web becomes main default browser for ewe, so we need sharing
feature in here too … also it needs a bit refactor. i want split view with
drag and dropping not with button click. als we need to work on popups
better safe integration"; decision 88). Asked how ewe Web reaches every
install, the owner picked **a pacman package in `[ewe]`** over the eep card,
and **release when done**. **Released 2026-12-04**: ewe Web 0.2.0-beta
(ewe-web#4, `v0.2.0-beta` on the merge `1017bf0`), ewe 0.54.0-beta
(ewe#109, `v0.54.0-beta` on the merge `b62bece`), ewe-repo#11 (the publish
gate). This is RFC-013's cut-over (Phase 6) and replaces the "ships from
eep, not from `[ewe]`" part of [[ewe Web — Firefox's engine, an eep app]]
(decision 87); RFC-013's answer 2 — "the browser stays a pacman package,
`ewe` depends on it" — stands again, under the name ewe Web.

## What was decided

- **`ewe` depends on `ewe-web`**, the pacman package, in place of the
  Electron `ewe-browser`. ewe-browser stays in `[ewe]` (machines that have
  it keep its updates) but nothing pulls it in; it keeps every name.
- **The package is made on the owner's machine** — `tools/package.sh`
  (`packaging/arch/PKGBUILD`, makepkg on the AppImage's AppDir): Firefox
  does not build in CI (an hour, 30 GB). The release carries the package,
  the AppImage, `ewe-web.eep` and `SHA256SUMS`; ewe-repo's publish takes the
  package from the newest release; its content gate wants `depend = ewe-web`.
  It conflicts with `eep-ewe-web` (eep's copy, the same launcher entry);
  both share the profile `~/.mozilla/ewe-web`.
- **Every package gets a new build ID** — Firefox keeps compiled chrome
  scripts in the profile until the build ID changes.
- **The default moves once**: `ewe-setup` and phase 60 seed
  `ewe-web.desktop` first and move a default — and the dock's pin — that was
  on `ewe-browser.desktop` over once (markers `default-browser-ewe-web.done`,
  `pin-ewe-web.done`); a browser the user picked stays.
- **The shell knows it**: Super+B falls back to `ewe-web`; the four-finger
  swipe sends ewe Web Ctrl+Alt+→/← (`hl.dsp.send_shortcut`); Remote's
  *Browse from* runs `ewe-web --ewe-remote-workspace <id>`.
- **ewe Share in ewe Web**: a workspace that browses from another paired
  computer (one container per computer, the tunnel from `ewe-remote`, fail
  closed from start-up) — what the Electron browser had ([[RFC-009 — ewe Remote]]).
- **Split view by dragging** a tab onto the page; no button.
- **Safe offers by itself**: its logins on a sign-in form of a site it
  knows; "Use a strong password" on sign-ups, kept as the page's draft
  until saved or the page is left ([[Browser Passwords — Safe only]]).

## Why

- The default browser is part of the desktop: it must be there on every
  install and ISO without a prompt, and update with `pacman -Syu` like the
  rest of the system (rule 10). An eep card would need a password at first
  login and leave the default to chance until then.
- ewe Web had everything the Electron browser did that the owner uses,
  except ewe Share — which this release brings.

## Not decided / open

- eep's catalog still lists ewe Web as an AppImage (`source = "appimage"`):
  its index only resolves `source = "arch"` against Arch's own repositories,
  not `[ewe]`.
- A remote tab that cannot connect shows Firefox's proxy error page.
- The ISO follows only when the owner asks (standing rule).

## Related

[[ewe-web]] · [[ewe-browser]] · [[ewe browser replaces Helium]] ·
[[Four Fingers — ewe browser's workspaces]] · [[Decision Index]]
