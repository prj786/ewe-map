---
tags:
  - ewe-map
  - decisions
title: Every New Install Has ewe's Apps — ewe Browser retired
up: "[[Decision Index]]"
---

# Every new install has ewe's apps — ewe Browser retired (104)

**Decided 2026-12-14** (owner: "update installer, it had some UI bugs. i want ewe browser to be
deleted and replace it ewe web. every app we ported from tauri to libewe should be preinstalled
on newly installed hardware. a vm for demo.", then "Release everything"). **Released
2026-12-14**: ewe-os **0.19.0-beta** (ewe-os#25, merge `4af3034`, ISO run 49307521638 — built after
the `[ewe]` publish, so the image carries ewe 0.57.1 and the apps below),
ewe **0.57.1-beta** (ewe#118, merge `0f17081`), ewe-repo#13 (merge `8c7db58`), ewe.dock **1.7.2**
(ewe-plugin-dock#8, `ad7d421`, merged in `8b05c55`; the repo has no tags), Komble **0.29.2-beta** (komble-arch#32, run
49296741029), ewe-apps **0.9.1-beta** (ewe-apps#16, run 49296745958), ewe Settings
**0.29.2-beta** (ewe-settings#37, run 49296753261), ewe Sync **0.19.2-beta** (ewe-sync#23,
run 49296759369); `[ewe]` publish run 49300078159.

Two halves, one wave: what a **new** computer gets, and what an **updated** one loses.

## What was decided

**1 · Every new install comes with ewe's ten apps** — ewe Web, ewe Files, ewe Player, ewe
Viewer, ewe Mail, **ewe Safe**, **ewe Mobile**, ewe Sync, ewe Settings and Komble.

- Eight of them come as dependencies of the `ewe` package, as before. **ewe Safe and ewe Mobile**
  are installed by the installer, **in the same pacman run as `ewe`**: `ewe-install`'s
  `EWE_PACKAGES=(ewe ewe-safe ewe-mobile)`. The graphical installer's `layer` verb runs
  `ewe-install --layer-only`, so that array is the one list both installers take it from.
- **The `ewe` package does not depend on ewe-safe or ewe-mobile.** An upgrade never installs
  them on a machine that does not have them; `sudo pacman -S ewe-safe ewe-mobile` adds them by
  hand. Both stay separate packages in `[ewe]`.
- **The Apps screen has nothing of ewe's to tick.** Its *From ewe* tiles are gone; one quiet line
  names the ten apps, and the Summary's *ewe's apps* row repeats it
  (`installer/src/lib/firstparty.js`, held to `EWE_PACKAGES` and to the `ewe` package's
  `.PKGINFO` by `installer/tests/firstparty-test.mjs`).
- **The Safe and Phone plugins stay opt-in** ([[Add-ons — opt-in, not preinstalled]] stands):
  the app is there; its bar glyph, Quick settings page and dock button are picked on the
  Plugins screen or in Komble → Plugins.

**2 · ewe Browser is retired.** The Electron `ewe-browser` leaves every machine and `[ewe]`.

- **ewe 0.57.1-beta `conflicts` with and `replaces` `ewe-browser`** (the strongswan pattern,
  [[ewe Desktop]]). `pacman -Syu` asks *Replace ewe-browser with ewe/ewe?*, default yes, so the
  same upgrade removes it; under `--noconfirm` (Komble, Welcome) it simply does. Proven in an
  Arch container with the real `conflicts=`/`replaces=` lines, with and without ewe-browser
  still in the db; asking for ewe-browser afterwards is an unresolvable conflict.
- **The get.sh path:** phase 20 removes ewe-browser once ewe Web is installed (never before, so
  a machine is never without a browser).
- **At the next login** `start-hyprland.sh` removes what pointed at the old browser: its
  folder handler `~/.local/share/applications/ewe-browser-folders.desktop` (when it was the
  folder default, a folder opened nothing), a pre-0.5 `ewe-browser.desktop` copy (only entries
  whose `Exec` runs ewe-browser), and defaults naming either. Folders go back to ewe Files,
  links to ewe Web. A new marker, **`startup-ewe-browser-gone.done`**, runs the 0.55 sweep of
  its "Start with ewe" entry once more.
- **The shell knows only ewe Web**: Super+B, the four-finger swipe, `browser_classes`,
  `open-url.sh`, Remote's *Browse from* (`RemoteState.qml` runs `ewe-web
  --ewe-remote-workspace` only) and the dock's dead-pin repair. Game mode's Ultra closes only
  ewe Sync (ewe Web has no windowless process).
- **The apps follow:** ewe.dock 1.7.2 reads only `~/.config/ewe-web/downloads.json`; Komble
  0.29.2 drops ewe-browser from its first-party list and shows `ewe-web` as "ewe Web"; ewe
  Player 0.9.1 says *Open in ewe Web* (`ewe-web`, else `xdg-open`); ewe Settings 0.29.2 drops
  "Not in ewe Browser yet" (ewe Web checks with `/usr/share/hunspell`) and the Ultra text names
  only ewe Sync; ewe Sync 0.19.2 drops the Overview's ewe Browser row, `Need::Browser`,
  `browser_status` and the Welcome back look at `ewe/browser/`.
- **`[ewe]` stops carrying ewe-browser** (ewe-repo#13), and its publish has a **gate**: the
  `ewe` package's `.PKGINFO` must say `replaces = ewe-browser`. Until ewe's newest release does,
  the publish refuses (the cron too) and the old repo stays up.
- **Nothing of the person's is touched.** The profile `~/.config/ewe-browser/` stays; on the
  account, `ewe/browser/{bookmarks,history,settings,tabs-<machine>}.json` stay; a
  `sync.browser` value in `ewe.conf` stays. ewe Web imports none of it yet.
- **The repo `prj786/ewe-browser` stays as it is** — public, not archived.

## What it replaces

- **Amends 82** ([[ewe Mobile — public and opt-in]]): ewe Mobile is no longer an unchecked
  *From ewe* pick on the Apps screen — it is on every new install. Still public, still its own
  package in `[ewe]`, still not a dependency of `ewe`.
- **Changes how Safe arrives** ([[RFC-008 — ewe Safe]], [[Safe Plugin]]): until ISO 0.18 the
  ewe-safe package came only with the ewe Safe plugin (the plugin requires it). Now the app is
  on every new install and the plugin is the optional part.
- **Completes 88** ([[ewe Web Is the Browser — a pacman package]]): 0.54 made ewe Web the
  browser and left ewe-browser "opt-in in `[ewe]`", kept and updated on machines that had it;
  0.57.1 removes it from those machines and from `[ewe]`.

## Why

- **A new computer should have every app ewe made.** Since the libewe wave they are small and
  quick (Safe 19.7 MB / 153 ms, ewe Mobile 23.6 MB / 56 ms — decisions 99, 100); "opt-in" asked
  a person to know an app exists before they had seen it.
- **An install and an upgrade are different promises.** At install the person is choosing a
  system and sees the list; an upgrade must not add an app someone did without — so the two apps
  ride in the installer's pacman run, not in `ewe`'s `depends`.
- **Two browsers were one too many.** Nothing started the Electron browser since 0.54, but it
  kept its folder handler (folders opened nothing), its downloads in the dock (a "running" row
  forever), its place in Komble and its row in ewe Sync, all for an app nobody maintained.
  Leaving it "opt-in" left those on every machine that had it.

## What breaks if violated

- **ewe-safe or ewe-mobile in `ewe`'s `depends`** → every existing machine gets them on its next
  `pacman -Syu`, against the promise of 82 to people who left them out.
- **An app list in one installer only** → the graphical and terminal installers drift.
  `EWE_PACKAGES` is the one list; the Apps screen's line must match it (the test checks).
- **`[ewe]` without ewe-browser while `ewe` does not replace it** → every machine that has it
  keeps an orphan that never updates again. The publish gate refuses this.
- **Dropping `replaces`** → no *Replace?* prompt; the old browser stays on machines for good.
- **Unnamed providers in the layer's pacman run or the ISO list** → pacman picks the first
  offer: `org.freedesktop.secrets` brought **chipass** (a second password manager), `ttf-font`
  brought **gnu-free-fonts**, and without `webkit2gtk-4.1` the live installer does not start
  ([[Troubleshooting Knowledge]] → "ewe's apps on every install").
- **Deleting or rewriting the person's browser data** → their bookmarks and history are gone;
  only an import may read them.

## Not decided / open

- **ewe Web imports nothing of ewe Browser's.** Bookmarks would be easy (an HTML file);
  history needs ewe Web code.
- **The spelling switch** (ewe Settings → Language → *Check spelling as you type*, the language
  list): nothing reads `desktop.language.check_spelling` / `spellcheck` any more. The owner
  picks: ewe Web follows the keys, or the switch goes.
- **Still naming ewe Browser:** ewe Mobile's *Watch on phone* for browser video asks
  `ewe-browser tabs` (`crates/mobile-core/src/watch.rs`) — broken now; Shaun's `browser.rs`,
  knowledge pack and plugin description (`ewe.companion` `Service.qml`); libewe's ewe-conf schema
  still has `sync.browser`.
- In the live session some text shows behind the dock (source unknown, the desktop's side).
- The installer is untested on bare metal; the boot-stick exclusion is untested on a real stick.

## Related

[[ewe-os ISO]] · [[Install Flow]] · [[ewe-browser]] · [[ewe-web]] · [[ewe-safe]] ·
[[ewe Mobile]] · [[ewe-repo]] · [[Decision Index]]
