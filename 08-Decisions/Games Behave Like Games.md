---
tags:
  - ewe-map
  - decisions
title: Games Behave Like Games
up: "[[Decision Index]]"
---

# Games behave like games — the game display, fullscreen once, a steady frame rate (96)

**Decided 2026-12-13** (owner: Dota 2 "opens as a normal window where my cursor is",
Super+F makes it laggy, 15–16 GB of RAM, a loud performance mode; "make ewe best
gaming … like cachy"; then "fix general issues … new release … not for just me").
**Released 2026-12-13 in ewe 0.57.0-beta** with ewe Settings 0.29.0-beta (Power →
Gaming) and `ewe.sysmon` 2.2.0. Amends [[Game Mode — one, owned by the desktop]]
(decision 53): the level's default is now `auto`, and Ultra no longer touches direct
scanout. The research, measured on the owner's laptop, is the artifact
`Be1dcotqct8Z5dJnPYqAQB` ("Smooth gaming on ewe"); the code is `ewe/bin/ewe-game`
(its `--help` is the contract), `docs/EWE-CONF.md`, `docs/MANUAL.md`,
`docs/TROUBLESHOOTING.md`.

## What was wrong (measured on the ASUS Zenbook S 14, Lunar Lake, external Samsung S60D)

- **A window, not a game.** Dota's own setting is a borderless 1600×1000 window, and
  its `dota.sh` sets `SDL_VIDEO_DRIVER=x11`, so it runs under XWayland (ewe exports
  only SDL2's `SDL_VIDEODRIVER`). To Hyprland that is an ordinary window: it opens on
  the display under the cursor, at its own size. `ewe-game scan` saw the game but only
  turned game mode on.
- **Super+F was the lag.** Fullscreen resizes the X11 window to 2560×1440 and Dota
  follows: 2.3× the pixels per frame on an integrated GPU. Leaving fullscreen gave back
  a tiled window almost as big.
- **"15–16 GB" was mostly not Dota.** An integrated GPU keeps its memory in RAM:
  `GPUActive` (held now) and `GPUReclaim` (the driver's cache it gives back) count as
  used. Dota also leaks memory every match (Valve's Dota-2 #3586, open).
- **Loud.** Ultra switched the laptop to Performance — only a louder fan curve on
  Linux, since the firmware's power limit is 37 W in every profile
  ([[Quiet Laptop Power — the sustained limit follows the profile]], decision 97).

## What ewe does now (with game mode on or off)

- **A game opens on the game display, fullscreen, once.** `ewe-game scan` (the shell
  runs it when a window opens, and on close or fullscreen while a game is on screen)
  sends a game's main window to the game display's active workspace and fullscreens it
  (mode 0, Super+F's), tagged `ewe-game` — once per window. The game display is
  `[desktop.game] display`: `auto` = the largest lit external display, else the
  built-in one, or a connector (`DP-1`).
- **What counts as a game:** the class `steam_app_N` or `gamescope`, or `SteamAppId`
  in the window's process (or its parent) **and** that process is the game's own — a
  program under a Steam library's `steamapps/common`, or Wine's (Proton). Everything a
  game starts inherits `SteamAppId`, so a browser for a sign-in or a helper is no game.
- **The main window:** one Hyprland tiles, or a floating one at least half the game
  display, or a common game shape of 1280×720 or more — never one titled like a
  launcher, setup, configuration, updater or crash reporter (or EA, Ubisoft Connect,
  Battle.net, Riot Client). A smaller one is `pending` and looked at again.
- **Your choice to play in a window is kept.** Take a game out of fullscreen (after 5 s
  of fullscreen) and that game's kind of window (Steam app id + the window's first
  class) opens windowed from then on, until you fullscreen one again
  (`$XDG_STATE_HOME/ewe/game-windowed.json`). Minimising, or another window taking the
  fullscreen, is not leaving. `[desktop.game] fullscreen = false` turns it all off.
- **Straight to the display.** `hyprland.lua` ships `render.direct_scanout = 2` (only
  content type "game") and a rule that gives `steam_app_N` and gamescope windows
  `content = "game"` and keeps the screen awake while they are fullscreen. **Hyprland
  0.57.2 cannot set a window's content type after it opened** (setprop has no
  `content`; a tag added later does not re-run the rule), so for a game known only by
  `SteamAppId` (Dota 2, class `dota2`) scan sets `direct_scanout = 1` while that game is
  fullscreen and back to 2 after.
- **Level `auto`** (the new default): Balanced on a laptop (a battery that powers the
  computer, or a laptop chassis in DMI), Ultra on a desktop. A level the person picked
  is kept. Shaun's setup idea `game-level-quiet` offers Auto to a laptop on Ultra.
- **A steady frame rate** (`fps_cap` = `off` default, `auto`, or 30–360): on a screen
  without VRR an even 50 fps on 100 Hz looks smoother than 55–75. ewe writes a marked
  `~/.local/bin/steam` (starts `/usr/bin/steam` with MangoHud's no-display layer and
  ewe's `mangohud.conf`) and a marked copy of Steam's entry that runs `steam` from
  PATH — only what Steam starts is capped; Steam needs one restart; a copy eep keeps to
  hide Steam's card is eep's and never touched.
- **Settings without a reload.** Every `desktop.game.*` key is its own `ewe-conf`
  domain: a `set` writes the shell's copy and nothing else — no theme rebuild, no
  Hyprland reload (a reload mid-game brings back what game mode turned off). ewe
  Settings writes one key per `ewe-conf set`, never through `absorb`.
  `desktop.game.display` names a connector, so it stays on this computer.
- **A smoother system underneath** (every machine, `system/tuning/apply.sh`):
  `70-ewe-responsive` — dirty pages 256 MB / 64 MB instead of 20 % / 10 % of RAM (a copy
  to a slow USB stick no longer stalls a game loading a level), `vfs_cache_pressure`
  50, no proactive compaction, no watermark boost, no NMI watchdog. **`ntsync-autoload`**
  in `packages/gaming.list` (Proton finds `/dev/ntsync`).
- **Honest status:** `boost_allowed` asks polkit (`pkcheck`) — `/etc/polkit-1/rules.d`
  is unreadable to a user, so it always said false. `status` adds `effective_level`,
  `display`, `displays` (with VRR), `fps_cap`, `fps_cap_ready`, `fps_cap_why`,
  `windowed_apps`, `ready.mangohud`, `ready.ntsync`.
- **Proof, not guesses:** `ewe-game trace` writes one JSON line a second (the window,
  direct scanout, VRR, memory with the graphics share, GPU clock and throttling,
  temperature, fan) and a summary; the System monitor 2.2.0 shows the graphics share of
  memory (`GPUActive`) on its own.

> **Build guard:** `ewe-conf set desktop.game.*` must never reload Hyprland or rebuild
> the theme. *Breaks if violated:* changing a game setting during a game brings back
> animations, blur and shadows that game mode turned off.

> **Build guard:** a failed `hyprctl clients`/`monitors` is "no answer", never "no
> windows". *Breaks if violated:* one missed answer ends game mode mid-game and forgets
> every placed window.

> **Build guard:** never treat `SteamAppId` alone as a game. *Breaks if violated:* a
> browser a game opens for a sign-in is moved and fullscreened.

## Left out, and why

- **gamescope around every game:** another compositing step, and freezes reported on
  Hyprland after a workspace switch; Dota has its own render scale and FSR.
- **Tearing:** Hyprland blocks it while a hardware cursor shows, and Dota always shows
  one; a forced software cursor brings back a ghost-cursor bug on this GPU.
- **linux-cachyos / BORE and its -O3 builds:** stock Arch already runs the same
  scheduler (EEVDF), timer and preemption; BORE measured "nothing too special"; a
  kernel of ewe's own would be one more thing to maintain.
- **ananicy-cpp:** "no real difference" in tests, and stutter reports.
- **proton-cachyos:** its own README says most people should use Steam's Proton.
- **sched_ext (`scx_lavd`):** later, as an opt-in measured on this laptop first — an
  open stall bug on hybrid Intel chips (sched_ext #3739).
- Also not in this wave: native Wayland for SDL3 games (Valve keeps X11 as Dota's
  default; `dota.sh` is left as it is), VRR on the laptop panel, a Show FPS switch
  (MangoHud's own Shift_R+F12 shows its overlay), the laptop screen off while gaming.

## Related

- [[Game Mode — one, owned by the desktop]] ·
  [[Quiet Laptop Power — the sustained limit follows the profile]] ·
  [[System Monitor Plugin]] · [[EWE-CONF Schema Reference]] · [[CLI Tools]] ·
  [[Troubleshooting Knowledge]] · [[Roadmap and Status]]
