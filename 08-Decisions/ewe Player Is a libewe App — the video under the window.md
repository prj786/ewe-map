---
tags:
  - ewe-map
  - decisions
title: ewe Player Is a libewe App — the video under the window
up: "[[Decision Index]]"
---

# ewe Player is a libewe app — the video under the window (102)

**Decided 2026-12-13** (owner: "start viewer, mail and player ports too"); **released 2026-12-14
in ewe-apps 0.9.0-beta**, with ewe Viewer ([[ewe Viewer Is a libewe App — poppler and Blitz]],
101) — ewe-apps#15, merge `315fb07`, tag `v0.9.0-beta`, release run 49228322854. The eighth app
on [[libewe]]. **Amends 93** ("ewe Player and ewe Viewer stay Tauri"). The plan, the contract
inventory and every measurement: `ewe-apps/docs/PLAYER-LIBEWE.md` (the spike:
`docs/SPIKE-PLAYER.md`). The last Tauri commit is the tag `tauri-final` (`7532976`).

- **Video: GStreamer `playbin3` → `waylandsink` on a `wl_subsurface` below a transparent libewe
  window.** libewe draws the controls and the subtitles in the hole above the picture.
  VA-API decodes, and the frames go to the compositor as dmabufs (no copy). Subtitles leave
  GStreamer as text. A transparent window on tiny-skia needs libewe's patched `softbuffer`
  (ARGB8888), patched in at libewe's rev. Checked in the nested Hyprland: ewe's look, App blur,
  both fullscreens, floating resize, scale 1.5.
- **Its own runtime.** The Player runs its own copy of `ewe::app::run` (the runtime has no
  transparent window yet). So it calls `ewe::transfer::serve_text_clipboard()` first in `main`,
  and `transfer::attach` / `detach` when a window opens and closes (libewe #13). A link dragged
  out of a browser still plays.
- **Music** goes through GStreamer too, gapless. The library scan, playlists, MPRIS
  (`org.mpris.MediaPlayer2.ewe-player`) and the idle inhibit moved out of Tauri unchanged;
  links still go through yt-dlp.
- **Same contracts:** binary and app id `ewe-player`, the desktop entry, `--enqueue`, `--scene=`,
  `ewe-player <http(s)-url>`, the MPRIS name. 0.8.1's prefs and resume positions are **imported
  once** from WebKit's localStorage (read-only) into `$XDG_STATE_HOME/ewe-player/state.json`
  (+ `imported.json`); the music index and the art cache keep their paths.
- **Changed on purpose:** "Add files…" adds to the queue (0.8.1 replaced it); "Open with another
  app" opens ewe Files' Open with card; "Open in ewe Browser" runs `ewe-web` first; a window
  that is not Wayland plays the sound only (ewe is Wayland only); WebKit's second MPRIS player
  is gone with WebKit. New: **Send to <phone>**. Hyprland rounds the letterboxed picture's
  corners (it rounds every surface of a window) — accepted.

**Measured** (release build, headless cage on the GPU, against the installed 0.8.1): 1080p60
H.264 **4.8–5.6 % of a core and 80 MB vs 20–22 % and 325 MB**; 4K HEVC 3.7 % / 79 MB vs 10 % /
335 MB; the music library idle 0 % / 38 MB vs 0.2 % / 267 MB. First frame 455 ms (0.8.1 has no
such mark). Binary 17.6 MiB.

## Related

- [[ewe-apps]] · [[ewe Player Plays Links — yt-dlp]] · [[ewe's Own Apps — Files, Player, Viewer]] ·
  [[ewe Files Is a libewe App — drawn in software]] · [[libewe]]
