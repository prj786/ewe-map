---
tags:
  - ewe-map
  - decisions
title: ewe Files Is a libewe App — drawn in software
up: "[[Decision Index]]"
---

# ewe Files is a libewe app, drawn in software (93)

**Decided 2026-12-05** (owner: "now try to use libewe for creating
ewe-files … i want better performance and reliability, design must keep as
it is now"); **released 2026-12-06 as ewe-apps 0.8.0-beta** (ewe-apps#13,
tag `v0.8.0-beta`). The first app on [[libewe]]
([[libewe — ewe's own toolkit on iced]], decision 92; RFC-014 §13,
`ewe/docs/RFC-014-libewe.md`). The plan, the architecture, the parity shots
and every measurement are in `ewe-apps/docs/FILES-LIBEWE.md`.

- **ewe Files (`ewe-files-app`) leaves Tauri + WebKitGTK + Solid** and is a
  native Rust app on libewe (iced 0.14). The Rust back end stays; the page
  (`App.tsx`, `pane.tsx`, `files.css` …) became `view` + `update`.
- **This reverses decision 56's toolkit for Files only.**
  [[ewe's Own Apps — Files, Player, Viewer]] made all three apps "Tauri 2 on
  the system WebKitGTK"; **ewe Player and ewe Viewer stay Tauri** — video,
  PDFs, books and office files want a web view or a back-end spike each, and
  RFC-014 moves them last. What 56 decided otherwise stands (one package,
  the defaults, the migration, `FileManager1`).
- **Drawn in software by default.** `main.rs` sets `ICED_BACKEND=tiny-skia`
  when the environment chose nothing; `ICED_BACKEND=wgpu` turns the GPU back
  on.
- **The crate split.** `crates/files-core` is **`ewe-files-core`** — fs, ops,
  trash, archive, search, places, props, watch, apps, misc, devices, phones,
  dbus, moved out of the old `src-tauri` as they were (tests with them);
  events go through an `Emit` callback, never a Tauri handle.
  **`ewe-app-core`** gained a **`tauri` feature** (default: app, commands,
  the media server, pointer, GTK — Player and Viewer use it); Files takes it
  with `default-features = false` (thumbs, text, picture, cover, recent,
  exif, mime, eep, launch, xdg, crash, trace) and links no GTK. `packages/ui`
  and `packages/shared` stay for Player and Viewer.
- **libewe from git, pinned by rev** (0.8.0-beta: libewe main `eeac7a1`,
  `apps/files/Cargo.toml`), and the workspace's `[patch.crates-io]
  iced_tiny_skia` takes libewe's patched software renderer at the same rev.
  The PKGBUILD builds Files with `cargo build --release --locked -p
  ewe-files-app`, Player and Viewer with the Tauri CLI as before.
- **The same contracts.** The binary, the app id / `StartupWMClass`
  `ewe-files-app`, the desktop entry, the flags (`--select=`, `--open-with=`,
  `--properties`, `--tab`, `--folders`, `--install=`, `--shot=`,
  `--shot-width=`, `--shot-height=`), `--version` JSON (one key more:
  `"toolkit":"libewe 0.1.0-alpha.1"`), `org.freedesktop.FileManager1`, and
  the files on disk (Trash 1.0, `recently-used.xbel`, the thumbnail cache,
  `sync-folders.json`, GTK bookmarks, eep cards and activity). Nothing in
  ewe, the shell or the other apps changed.
- **Under it, changed:** one instance is libewe's `org.ewe.ewe_files_app`
  (`org.ewe.App1.Activate`), not `tauri-plugin-single-instance`; the view
  prefs live in `$XDG_STATE_HOME/ewe-files-app/prefs.json` (0.7's, in the
  web view's localStorage, are not carried over — Files starts with the
  defaults once).
- **New depends:** `gstreamer` and `gst-plugins-base-libs` (linked — the
  quick look's video and audio), `glib2` (linked — GIO), `wayland` and
  `libxkbcommon` (winit opens them with dlopen), `poppler-glib` and `cairo`
  (opened with dlopen on the first PDF).

## Why

The owner asked for speed and sturdiness with the same design, and the web
view was the floor of both. Measured on the packaged build, back to back with
the installed 0.7.0 (2026-12-06, release, headless cage, medians of 7):
**a painted folder in 250 ms instead of 872 ms, 28 MB PSS instead of 316
MB**. With 10 000 entries Files holds **38 MB** and scrolls list and grid at
**60 fps**. Nothing blocks the window: every file-system and GIO call runs on
a worker, the GLib thread or a `Task`, so a hung network mount no longer
freezes it.

## Why the software renderer

Measured 2026-12-05 (release, headless cage, warm disk, the Intel Lunar Lake
dev box; wgpu with cage on `WLR_RENDERER=gles2`, the only way it reaches the
real GPU there):

| | tiny-skia | wgpu (Intel GPU) | 0.7.0 (Tauri + WebKit) |
|---|---|---|---|
| start-up to a painted folder (median of 7) | **134 ms** | 332 ms | ~405 ms |
| PSS, a small home | **29 MB** | 69 MB | ~213–230 MB |
| PSS, 10 000 entries (list / grid) | **38 / 38 MB** | 79 / 79 MB | — |
| scrolling 10 000, list / grid | 60 fps, 13.0 / 9.3 ms CPU a frame | 60 fps, 4.0 / 4.8 ms | — |
| a 1080p video in the quick look | 54 % of a core | 12–15 % | — |

wgpu spends its start setting up the adapter and the device and maps the
Vulkan driver; a file manager is text, glyphs and small thumbnails, which
tiny-skia draws the same, 2.5× sooner and in less than half the memory. wgpu
wins only while a video plays — the one case to solve on its own (a
GStreamer `waylandsink` on a subsurface; not built). The 60 fps took three
renderer fixes ([[Troubleshooting Knowledge]] → "ewe Files on libewe"): the
tiny-skia crates at `opt-level = 3` and, in libewe's patched
`iced_tiny_skia`, the clip mask filled once per clip and the damage regions
capped at 8. The 134 ms of 2026-12-05 was not reproduced on 2026-12-06
(`listed` came ~210 ms after `window`) — open.

## What is different from 0.7.0

The design was kept: every scene was shot beside 0.7.0's in both schemes
(`FILES-LIBEWE.md` → Parity). Left different on purpose:

- the first tab says "Home" (0.7.0 said `home` and never retitled it);
- an inactive pane's toolbar is not dimmed to 0.7 (its status line is muted);
- place rows and tab chips are not reached by Tab;
- row hover is `surface-hover`, not `glass-hover`;
- PDFs in the grid show the kind's glyph — thumbnails are pictures, video and
  audio only (the preview pane and the quick look draw the page);
- the quick look hides the media bar while a video plays and the pointer
  rests (0.7.0 showed WebKit's controls).

Different because libewe follows the newer design-system cards — **for the
owner to decide** (the old page or the cards): menu shortcuts as key caps
(`Ctrl` `X`, not muted `Ctrl+X`); the switch's knob carries a ✕ / a check;
the dialog title one step larger (`title-md`) and its card a touch lighter
and rounder; toasts with a timer line and a kind icon; the Operations
panel's buttons at `control-sm`. And no screen-reader tree — iced has none
yet ([[libewe]]).

## Not taken

- **wgpu by default** — 2.5× slower to the first frame, twice the memory, for
  pixels tiny-skia draws the same.
- **Porting Player and Viewer now** — they need video and documents in a
  window; RFC-014 keeps them last.
- **The whole app at `opt-level = 3`** — 9.6 instead of 13.0 ms a frame for a
  bigger binary (18.8 MB now); only `tiny-skia`, `tiny-skia-path` and
  `iced_tiny_skia` get 3. The owner's call if it should change.
- **libewe from a path or from crates.io** — a local `.cargo/config.toml`
  patch is for development only and never in a release; libewe is not on
  crates.io.

> **Build guard:** no `std::fs`, GIO or GStreamer state change in `init`,
> `update` or `view` — a `Task`, a worker or the GLib thread; every app on
> libewe that draws in software patches `iced_tiny_skia` from libewe **at
> the same rev as libewe**; the per-package `opt-level = 3` stays; a release
> builds with `--locked` and no `.cargo/config.toml`. *Breaks if violated:*
> a hung mount freezes the window; toasts and menus darken frame by frame;
> scrolling falls to 47 fps; a release builds against someone's checkout.

## Related

- [[ewe-apps]] · [[libewe]] · [[libewe — ewe's own toolkit on iced]] ·
  [[ewe's Own Apps — Files, Player, Viewer]] ·
  [[Process Split — Shell vs Apps]] · [[Decision Index]]
