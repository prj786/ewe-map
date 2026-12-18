---
tags:
  - ewe-map
  - component
title: ewe-apps
up: "[[Home]]"
---

# ewe-apps — ewe Files, ewe Player, ewe Viewer

`~/Projects/ewe/ewe-apps` · [github.com/prj786/ewe-apps](https://github.com/prj786/ewe-apps)
(one repo, one package `ewe-apps`, three binaries; **0.1.0-beta** released
2026-11-19 with ewe 0.44.0-beta — decision 56, [[ewe's Own Apps — Files, Player, Viewer]];
**0.1.1-beta** released 2026-11-20; **0.2.0-beta** released 2026-11-21;
**0.5.0-beta** released 2026-11-26; **0.6.0-beta** released 2026-11-30 —
Applications is `/Applications`; **0.7.0-beta** released 2026-12-03 — Make
an app; **0.8.0-beta** released 2026-12-06 — **ewe Files on libewe** — below;
**0.8.1-beta** released 2026-12-06 — menus centred, a tidy Properties;
**0.9.0-beta** released 2026-12-14 — **ewe Viewer and ewe Player on libewe** too, decisions
101 and 102 — below; **0.9.1-beta** released 2026-12-14 (ewe-apps#16, release run
49296745958) — ewe Player's failure card says **Open in ewe Web** and `browser_command` runs
`ewe-web`, else `xdg-open` (the retired `ewe-browser` step is gone; test
`the_browser_is_ewe_web_then_xdg_open`) — [[Every New Install Has ewe's Apps — ewe Browser retired]]);
**0.9.2-beta** released 2026-12-18 (ewe-apps#17, release run 50257944150) — ewe Files draws a
dialog, its toasts and the Install card in their own window only, and holds keys there only
(one `files.dialog` slot was drawn in every window; test
`a_dialog_shows_over_the_window_it_was_opened_in_only`)

The desktop's own file manager, media player and document/picture viewer.
They replace **Nemo, Engrampa, imv, Zathura and mpv** as the defaults
(mpv stays installed for `mpvpaper`). **All three are native Rust apps on [[libewe]]**
(iced 0.14, drawn in software): ewe Files since 0.8.0-beta
([[ewe Files Is a libewe App — drawn in software]], decision 93; the map:
`docs/FILES-LIBEWE.md`), ewe Viewer and ewe Player since 0.9.0-beta
([[ewe Viewer Is a libewe App — poppler and Blitz]], 101, `docs/VIEWER-LIBEWE.md`;
[[ewe Player Is a libewe App — the video under the window]], 102, `docs/PLAYER-LIBEWE.md`) —
the same design, binaries and contracts. Until 0.8.1 the Viewer and the Player were Tauri 2 on
the system WebKitGTK with Solid + TypeScript in the window (the tag `tauri-final`). Shared code:
the Rust crate `ewe-app-core` (`crates/core`: argv, `--version`, thumbnails, text, pictures,
eep, launching — Tauri-free since 0.9), `ewe-files-core` (ewe Files' back end), `viewer-core`
and `player-core` (the Viewer's and the Player's), `poppler` (one PDF binding for Files and the
Viewer), `ewe-html` (the Viewer's one HTML engine on Blitz, behind a gate that refuses the
network), `book` and `office` (books, Word files, sheets) and `ewe-look` (syntax colours, the
code view, Markdown, pictures on a worker — Files and the Viewer). The apps are `apps/files`, `apps/viewer-native` and `apps/player-native`. The package is three plain `cargo build`s — no Node, pnpm or WebKit.

```mermaid
flowchart LR
    PKG["ewe-apps package<br/>(served from [ewe]; the ewe package depends on it)"] --> F["ewe-files-app<br/>ewe Files"]
    PKG --> P["ewe-player<br/>ewe Player"]
    PKG --> V["ewe-viewer<br/>ewe Viewer"]
    F -->|"owns"| FM1["D-Bus org.freedesktop.FileManager1<br/>ShowFolders · ShowItems · ShowItemProperties"]
    P -->|"publishes"| MPRIS["org.mpris.MediaPlayer2.ewe-player"]
    LIB["libewe (iced 0.14, tiny-skia)<br/>pinned 6fbf2a1 (0.9)"] --> F
    LIB --> P
    LIB --> V
    CORE["ewe-app-core: argv · --version JSON ·<br/>thumbnails · text · eep"] --> F
    CORE --> P
    CORE --> V
    GST["GStreamer playbin3 → waylandsink<br/>(a sub-surface under the window)"] --> P
    PDF["poppler-glib · Blitz · calamine"] --> V
    SETUP["ewe-setup / phase 60<br/>mime defaults + one-time migration"] -->|"mimeapps.list"| F
    SETUP --> P
    SETUP --> V
```

## The three apps

| app | binary · desktop id · `StartupWMClass` | what it takes | its own flags |
|---|---|---|---|
| **ewe Files** | `ewe-files-app` · `ewe-files-app.desktop` | folders (`inode/directory`), `x-scheme-handler/trash`, archives (zip, 7z, tar.*, rar, cpio, iso, jar, deb, rpm, apk — bsdtar/7zip, `unar` for RAR bsdtar cannot open) | `--select=<path>` (reveal), `--open-with=<path>` (the Open-with dialog on the parent), `--properties`, `--tab` (a tab in the focused window, else a new one), `--folders`, `--install=<card>` (0.4), `--shot=<scene>`, `--shot-width=900`, `--shot-height=` (0.8: `--shot=scroll-list` / `scroll-grid` print a scrolling bench). Search everywhere uses `plocate` when installed. Terminal: `ewe-terminal-here`, then `$TERMINAL`, then kitty. Set as wallpaper: `ewe-conf set desktop.wallpapers.default …` + `wallpaper.sh --reapply`. Tools found through `$EWE_BIN`, then `~/.local/share/ewe/bin`, then `PATH` |
| **ewe Player** | `ewe-player` · `ewe-player.desktop` | video and audio (mp4, mkv, webm, mov, avi, wmv, flv, mpeg, ts, 3gp, ogg, m4v; mp3, m4a, flac, ogg/vorbis/opus, aac, wav, wma, aiff, mka, webm, m3u/pls playlists), folders, `http(s)://` URLs — since 0.2 (built) also web *pages* through yt-dlp | `--enqueue`, `--scene=<name>` (`controls subs-menu audio-menu playlist mini music-albums music-album music-songs music-now music-playing`). Music library from `$EWE_MUSIC_DIR`, else `XDG_MUSIC_DIR`, else `~/Music`. Idle inhibit through `org.freedesktop.ScreenSaver.Inhibit`. Until 0.8.1 (WebKit) it set (only if unset) `WPE_SHELL_MEDIA_DISK_CACHE_SIZE_BYTES=536870912`, `…_NSEC=600000000000`, `WEBKIT_GST_ENABLE_HLS_SUPPORT=1`, `WEBKIT_GST_ENABLE_DASH_SUPPORT=1`. Codecs come from GStreamer: `gst-plugins-{base,good,bad,ugly}`, `gst-libav` (MPEG-4 Part 2, WMV/WMA, ALAC, AC-3, DTS), `gst-plugin-va` |
| **ewe Viewer** | `ewe-viewer` · `ewe-viewer.desktop` | PDF (poppler since 0.9; pdf.js before), EPUB (no Kindle MOBI/AZW3 since 0.9), comics (cbz/cbr), pictures (png jpeg gif webp avif bmp svg tiff ico heif/heic jxl tga ppm xpm qoi), text and code (markdown, plain, log, csv/tsv, python, sh, c/c++, rust, go, json, yaml, toml, html), office (docx/doc/odt/rtf, xlsx/xls/ods, pptx/ppt/odp) | PDF: `--page=N`, `--find=text`, `--sidebar=pages\|contents`, `--mode=continuous\|single\|two`, `--zoom=page-width\|page-fit\|1.5`, `--night`, `--present`, `--fill=field=value`. Books: `--toc`, `--flow=paged\|scrolled`, `--theme=auto\|light\|sepia\|dark`. Comics `--spread`; Markdown `--source`; sheets `--sheet=N`; pictures `--info`, `--slideshow`, `--zoom=200`; text `--encoding=<label>`, `--encoding-menu` (0.2, built) |

Common to all three (`ewe-app-core`, **contracts** — [[Contracts and Public API]];
since 0.8 ewe Files gets the argv rule, `--version` and one instance from
libewe's runtime instead, and has no media server — it draws pictures,
PDFs and video itself):

- **`--version`** prints one JSON object and exits 0 (rule 5):
  `{"ok":true,"name":"ewe-viewer","product":"ewe Viewer","version":"0.1.0-beta"}`
  (`name` = the binary, `product` = the display name).
- **Argv:** anything starting with `--` is a flag and takes its value as
  `--key=value` — *a flag's value is never a separate token* (so
  `--select <path>` does not work; `--select=<path>` does); `--` ends the
  flags; `file://` URLs are decoded, relative paths joined to the cwd;
  `--demo` opens the kit gallery. `glib::set_prgname(id)`, so the Wayland
  `app_id` = the binary = `StartupWMClass` (the shell's
  `Shell.entryForClass` finds the entry).
- **Single instance**: libewe's `org.ewe.<app id>` (Files since 0.8, Viewer and Player since
  0.9; before: `tauri-plugin-single-instance`); a second launch hands its arguments to the running one. **Nothing stays resident** — closing
  the last window ends the process ([[Apps Are Not Resident]]).
- **The loopback media server (until 0.8.1 — gone in 0.9 with the Tauri apps):** `127.0.0.1:<random>`, a 32-byte hex token
  compared in constant time (no token → 403); routes `/raw/{name}?path=&t=`,
  `/thumb?path=&size=&t=`, `/cover?path=&t=`; single-range 206, ETag/304,
  regular files under absolute paths only. CORS: it **echoes back only the
  apps' own origins** (`tauri://localhost`, `http://tauri.localhost`,
  `http://localhost:*`, `http://127.0.0.1:*`) with `Vary: Origin`, answers
  the `Range` preflight (204, max-age 86400) and exposes `Accept-Ranges,
  Content-Range, Content-Length, ETag, Content-Type`.
  `EWE_APPS_MEDIA_SERVER_FILE=<path>` writes `{port, token}` (0600) for
  tests. (One AGENTS.md line still says `*`; the code reflects origins.)
- **Memory**, measured: ewe Files ~213 MB PSS (540 MB RSS) as a WebKit app
  (0.7), **28 MB on libewe (0.8)**; ewe Viewer 36–70 MB on libewe vs 303–863 (0.9); ewe Player
  ~80 MB playing 1080p60 vs ~325 (0.9); none at idle, since none is resident.

## Narrow windows (0.1.1-beta, built 2026-11-20)

The owner: "file manager, not truly responsive". Window-level tiers on top of
the pane's own container tiers (one `ResizeObserver` in `App.tsx` sets
`data-size`; CSS containers on the root):

| app | tiers |
|---|---|
| ewe Files | **≥ 1100** as before · **760–1100** places 168 px (chips hidden), preview ≤ 38 % · **< 760** places become a drawer (places button; closes on a place, outside click, Esc) and Preview (F9) a right-side overlay — session only, `prefs.places`/`prefs.preview` untouched; Split · Preview · Operations · New window fold into one ⋯ · **< 480** the tabs scroll, others ellipsize at 96 px. Split (F3) refused with "Not enough room for two panes" under a 600 px main area (works from ≈ 770 with places shown — a half-screen tile at 800 is two 316 px panes). Properties / Compress fit 520 × 440 |
| ewe Player | music nav: a column ≥ 720, an icon rail below, a segmented control above the list below 520; the video bar below 560 (measured on the video area, mini player excluded) moves time, speed, picture, audio into ⋯ |
| ewe Viewer | PDF toolbar icon-only below 760, Find and the page modes into ⋯ below 560; the image info panel ≤ half the window |

Also: grid thumbnails ask for the smallest of 128/256/512 that covers the tile
at the screen's scale; the open tab always keeps its name; breadcrumbs scroll to
the current folder; toasts size to their text and header tooltips open below
(the shared UI kit, all three apps). Shots: `scripts/shot.sh … --shot-width=N
--shot-height=N` (Player and Viewer take them too since 0.1.1); Files scenes
`places`, `more`, `tabs`, `compress` are new. Open: drag-and-drop onto places
in a narrow window (the drawer closes when a drag starts).

## Links, languages, encodings, phone pictures (0.2.0-beta, released 2026-11-21)

Branch `feat/player-links` (merged with `feat/text-images`); decisions 68
and 70 ([[ewe Player Plays Links — yt-dlp]],
[[Every Script Reads Right — encodings, phone pictures, right-to-left]]).
Map: the repo's `AGENTS.md` "Links", "Errors", "Languages", "Text in any
encoding", "Phone pictures", "User text direction".

- **ewe Player plays web page links** — `ewe-player <url>`, Ctrl+L
  (*Open URL…*), a dropped/pasted link, an M3U of page links, (until ewe 0.57.1)
  the retired ewe Browser's *Play in ewe Player*. `links.rs` `resolve_link`: direct media as is,
  else `yt-dlp -J` → HLS master / progressive / muxed HLS / DASH; split-only
  → *Open in mpv*; DRM → *locked*. Verified: YouTube, Twitch VOD + clip,
  BBC News, a CORS-less CDN `.mp4`, an M3U of two pages. Vimeo: DRM/login.
  No remux route yet.
- **Honest errors** — `media_support` (`{libav, ytdlp, mpv}`, once):
  gst-libav is named only when it is missing (`EWE_PLAYER_LIBAV=0|1`
  forces it); a web page is called a web page; yt-dlp's own sentence;
  the codec in words. Actions: Open with another app, Open in ewe
  Browser, Open in mpv, Try again, Next.
- **Track languages** — "English", "Русский · Commentary", "ქართული";
  *Preferred language* submenus (audio, subtitles; `auto` = the system's,
  which WebKit takes from the *installed* locale); bottom cues ride above
  the visible control bar (`--vp-cue-lift`).
- **Text in any encoding** — core `text.rs` + `/text` route (BOM → UTF-8 →
  UTF-16 → chardetng + encoding_rs, hinted by `Movie.ru.srt` or the
  locale): subtitles (*Subtitle encoding* menu), `.m3u` titles, the
  Viewer's text/Markdown/CSV (encoding button, `--encoding=`,
  `--encoding-menu`), Files' quick look + preview.
- **Phone pictures** — HEIC/HEIF/HIF through `heif-dec` into a cached
  upright JPEG (`/picture` route, `$XDG_CACHE_HOME/ewe-apps/pictures/`, LRU
  512 MB); AVIF and JPEG XL show natively; thumbnails for all three.
- **Right-to-left** — `dir="auto"` on every name/title/tag; Noto script
  faces before `system-ui` in both font stacks.
- **Packaging** — depends `+ yt-dlp` (pulls `yt-dlp-ejs` + `deno`),
  `+ libheif`; optdepends `+ mpv`.
- **Open:** the remux route for split-only sites; link drops from a
  browser (not exercised headless); ID3v1/Latin-1-frame tags in cp1251 still
  read as Latin-1 (lofty); copy / set-as-wallpaper of a HEIC uses the
  original.

## Applications and eep cards (0.3.0-beta, released 2026-11-22)

ewe Files learns eep ([[eep]], [[RFC-010 — eep]]): the card in
`~/Applications` is the app. (Since 0.6 the place is `/Applications` and an
installed app is a folder — below.)

- **Applications** sits right under Home in the sidebar (`$EEP_APPS_DIR` or
  `~/Applications`), listed even before the folder exists; opening it
  creates it. An empty Applications says where apps come from.
- **Cards** (`*.eep`) show as their app everywhere: the card's `name`
  without the extension, kind "App", the icon embedded in the card (core
  module `eep`, cached per path + size + mtime + inode, served by the media
  server's `/app-icon` route with `nosniff` + a sandbox CSP). Sort, filter
  and search go by the app's name; Trash rows too.
- **Open** runs `eep open <card>`; without eep the GIO default opens it.
- **Remove app** / **Remove N apps** replaces Move to Trash when the whole
  selection is cards in Applications (eep's watcher uninstalls). Rename
  keeps `.eep`.

## Applications is a place of apps (0.4.0-beta, released 2026-11-23)

Owner: "Applications directory becomes laggy not functional and makes UI
to broke … it should be taking long time so I know it's installing … when
I click on eep it should be opening dialog with icon and name top of the
install button." ewe-apps#6; needs [[eep]] 0.3.

- **The frozen folder (0.3.1) is fixed.** The windowed grid measured its
  row height from the first rendered row; with one- and two-line app names
  rows differed and the page never left a microtask loop. Now every tile is
  one height and the measurement does not depend on what is rendered
  (`listWindow` in `@ewe/shared`). Rule: never make a tile's height depend
  on its content.
- **A card that is still installing shows it**: its icon dims behind a ring
  that fills, "Installing 43%" under the name, "43%" beside Applications in
  the sidebar, "N installing" in the status line (eep's activity file,
  followed by the Rust side).
- **A click**: a ready app starts; one still installing says how far; a
  card anywhere else opens the **Install view** — the app's icon and name
  over **Install** ("Version x · N MB to download"). Install moves the card
  into Applications (`eep add`), shows the bar, then **Open**. The same
  view is a small window of its own for a card clicked outside Files
  (`ewe-files-app --install=<card>`, sent by `eep open --ask`).
- **Menus in Applications**: Open (or Install now / Try again) · Remove app
  (a found app: Hide app; one still installing: Cancel install) ·
  Properties. No Open with, Cut, Rename or Compress. Background: Get apps…
  (Komble), Paste, Select all, Grid/List, Refresh. An app dragged out is
  copied, never moved; only the Trash removes one.

## Faster to open, one Open with (0.4.1-beta, released 2026-11-23)

The owner's ask: Open with did not look like ewe, the Viewer and Files had to
be fast and responsive, and the small bugs had to go.

- **Open with** is one card in the kit (`OpenWith`, `AppRows` in
  `packages/ui`), the design system's "File picker → Open with" and the same
  as the shell's `AppChooser.qml`: rows with the app's own icon (the core
  hands each app's icon file from the GTK icon theme, `AppInfo.iconPath`),
  the default first and ticked, "Other apps…" (every app, a search field),
  "Always use this app for <type> files", and "Find an app in Komble…" on
  the left of the footer. ewe Files (the dialog, Properties → Open with,
  `--open-with=<path>`) and ewe Viewer (the app menu, a picture's ⋯, the
  "cannot show this" page) use it.
- **Start-up is measured**: `scripts/perf.sh` launches a build in headless
  cage with `EWE_APPS_TRACE=1` and prints the marks (Rust `main`, `setup`,
  `window`; the page's `script`, `fonts`, `listed` / `painted` / `ready`).
  2026-11-23, medians: ewe Files 568 → about 405 ms to a drawn folder, ewe
  Viewer 597 → 470–500 ms to a 4000×3000 JPEG, 686 → about 560 ms to a
  PDF's first page. What it took is in [[Troubleshooting Knowledge]] →
  "The apps were slow to open".
- **The picture view** decodes the next picture off the page and swaps it
  in with its size (no flash of the old one at 100 %); the tab, the title
  and the menus follow the picture shown; a touchpad swipe zooms as far as
  it travels, a mouse wheel still steps; the toolbar folds under 640 and
  430 px.
- **Shortcuts** are matched with `comboKey(e)` (`@ewe/shared`): the letter
  on the key, whatever the layout types — Georgian, Cyrillic, Caps Lock.
- **ewe Files' operations**: a copy pasted into its own folder gets a new
  name without a question; a merge moves child by child; a stopped copy
  removes its half file; the job list never locks a job while the queue is
  locked.

## AppImage cards (0.4.2-beta, released 2026-11-23)

ewe-apps#8 (`v0.4.2-beta` on the merge `0896c6c`), shipped with eep 0.4.0
([[eep]] → AppImages are cards). ewe Files reads eep 0.4's ready rule: a
card's app is ready when eep's link `roots/<id>` points at the card's
`out` — equal to it for an app from the Nix cache, **ending with it** (in
whole path components) for an AppImage card, whose `out` is relative
(`appimage/<id>/<key>`). An AppImage card is an eep app in every menu:
Open, Remove app, the ring while it downloads. An older ewe Files showed
such a card as installing for ever. Since 0.6 an installed AppImage is a
folder (below); JetBrains Toolbox's card (eep 0.6) is again such a card
file — per user, with a relative `out`.

## The phone is a place in ewe Files (0.5.0-beta, released 2026-11-26)

Step A1 of [[RFC-012 — ewe Mobile, both halves]]; ewe-apps#9, `v0.5.0-beta`
on the merge `c7aace4`.

A phone paired over KDE Connect ([[ewe Mobile]], the [[Phone Plugin]]) is a
row under **Devices**: `Connect` while it is in reach, dimmed with no chip
while it is away (a click says so), an eject button while its storage is
mounted. KDE Connect mounts it with sshfs under `$XDG_RUNTIME_DIR`, where
GIO's volume monitor does not look — which is why it never showed before.

- `apps/files/src-tauri/src/phones.rs` is the only file that knows KDE
  Connect: who is paired, in reach and mounted (device ids `kdc:<device>`);
  Connect = the daemon's `mountAndWait`, Disconnect = `unmount`; a watcher
  keeps the rows and emits `devices-changed` (a signal only means "look
  again").
- **It never starts the daemon.** A call to the name `org.kde.kdeconnect`
  would (D-Bus activation), and a file manager must not put a new device on
  the network by opening: every call goes to the daemon's unique bus address,
  and nobody home means no phones.
- A folder the phone names is only taken inside the phone's own mount; a
  phone with two folders (an SD card) is a row per folder.
- **Every mounted device is a crumb root and a tab title now** — "Pixel ›
  DCIM", not `/run/user/1000/<id>/storage/emulated/0/DCIM` (`deviceRoots`,
  `pathCrumbs` in `@ewe/shared`); drives too. Inside a device row "File
  system" is no longer lit as well, and disconnecting a device sends the
  panes inside it Home.
- What shows is what Android gives any app with all-files access: shared
  storage, never `Android/data`. The mount drops when the phone sleeps or
  leaves the Wi-Fi; the row then reads Connect again.

**Verified:** `scripts/test-phones.sh` (in CI) — on a private bus, looking
for phones does not start `kdeconnectd`; then a stand-in daemon through
list → Connect → Disconnect, a folder outside the mount refused. `live_mount`
against the owner's Pixel: mounted, 15 entries, unmounted clean. The built
window under a headless `cage` against the stand-in: the rows, Connect, the
crumbs, the away message, Disconnect. **Not tried:** a phone with an SD
card; the mount dropping while a pane is inside it.

## Applications is /Applications (0.6.0-beta, released 2026-11-30)

ewe-apps#11 (`v0.6.0-beta` on the merge `1c4c138`), released after eep
0.5.0-beta; `[ewe]` publish run 46425133417. ewe Files reads eep 0.5
([[Apps Live in Applications — libraries do not]], decision 85).

- **The place:** `$EEP_APPS_DIR`, else `/Applications` when it is a
  folder, else `~/Applications` (an eep not installed from its package).
  Files never makes `/Applications`.
- **An app is a root-owned folder.** A `.eep` folder is the app only when
  the folder and its `card.toml` (a regular file, never a link) are root's
  — two `lstat`s, never a walk. Anybody else's `.eep` folder is a plain
  folder, and nothing is started from it.
- **One tile:** such a folder is listed as its card — the card's name and
  icon (`/app-icon` reads `card.toml`), the card's size and date. `eep open
  <folder>` starts it; it is never entered, search does not walk into it,
  and file operations refuse it ("Apps stay in Applications").
- **Delete** and Move to Trash on app folders run one `eep remove <id>…`
  (an administrator's password); a found app's card keeps its Trash. A
  closed password dialog says nothing; eep's own words when it says no.
- **Drops:** a card or an `.AppImage` dropped or pasted into Applications
  is a plain copy into the folder (anyone may add a file); a click on an
  AppImage there asks eep again. The Trash copies a found app's card
  across file systems (`/Applications` and the home are often two).
- **No flash:** when an install ends, the dropped card becomes its folder
  under the same name; the tiles take the new activity only once the
  folder is read again, so none shows "Waiting…" in between.
- The Install window says that installing asks for an administrator's
  password.

## Make an app (0.7.0-beta, released 2026-12-03)

ewe-apps#12 (merge `de53d2f`), released after eep 0.6.0-beta
([[An Archive Becomes an App — Toolbox stays yours]], decision 86). Owner:
"what if we add right click option for make a package. so this tar.gz file
will become .eep and i can use it as normal app".

- **Right-click one archive → Make an app** (tar.gz, tgz, tar.xz, txz,
  tar.zst, tzst, tar.bz2, tbz2, zip). Shown only when `eep --version` is
  0.6.0 or newer (`apps::takes_archives`: a `-beta` counts as its release;
  asked once per eep binary — path, size, time — 2 s at most).
- It runs `eep add <archive> [--program <path>]` detached, every argument
  its own (a program starting with `-` is refused). A "Making <name> an
  app…" toast stays until eep answers, then "<name> is in Applications"
  with **Open**.
- **`choose`** → the "Which one starts <name>?" dialog (the kit's
  `AppRows`); **Make the app** runs it again with `--program`. **Missing
  libraries** → eep's error, which names the packages to install, in a
  toast that stays longer. A closed password dialog says nothing.
- Shot: `--shot=make-app`.

## ewe Files on libewe (0.8.0-beta, released 2026-12-06)

ewe-apps#13, tag `v0.8.0-beta`; decision 93
([[ewe Files Is a libewe App — drawn in software]]). Owner, 2026-12-05:
"now try to use libewe for creating ewe-files … i want better performance
and reliability, design must keep as it is now". The map — crates, module
map, the Message tree, "how to…", shots, the renderer, the parity verdicts
and every measurement — is **`docs/FILES-LIBEWE.md`** in the repo.

- **What it is:** ewe Files is a native Rust app on [[libewe]] (iced 0.14),
  `apps/files` (package and binary `ewe-files-app`); the Tauri page is gone.
  ewe Player and ewe Viewer stay Tauri.
- **The crates:** `crates/files-core` = `ewe-files-core` (the old back end,
  Tauri-free, events through an `Emit` callback, a small tokio runtime for
  phones and D-Bus); `ewe-app-core` behind a default `tauri` feature, taken
  by Files with `default-features = false` (no GTK linked). libewe from git
  pinned by rev (`eeac7a1`), and `[patch.crates-io] iced_tiny_skia` from
  libewe at the same rev.
- **Underneath:** one GLib thread (its own `MainContext` + `MainLoop`) for
  every GIO call — volumes, mounts, launching, app info; the icon theme
  lookup and the clipboard through libewe (no GTK); drag and drop with other
  apps through libewe's `transfer`; quick look draws pictures, text in any
  encoding, Markdown, PDF pages (poppler-glib → cairo → RGBA) and video and
  audio (GStreamer `playbin` → `appsink`) itself; lists and grids are virtual;
  thumbnails decode on workers into a cache bounded by bytes that never
  evicts what the last frame drew.
- **The renderer:** software (tiny-skia) unless `ICED_BACKEND` says
  otherwise — see the decision for why.
- **Measured** (release, headless cage): packaged, back to back with the
  installed 0.7.0 on 2026-12-06 — **250 ms vs 872 ms to a painted folder,
  28 MB vs 316 MB PSS** (medians of 7); 2026-12-05 — **38 MB PSS with
  10 000 entries**, list and grid scrolled at **60 fps** (13.0 / 9.3 ms of
  CPU a frame), 1080p video in the quick look 54 % of a core.
- **Packaging:** the PKGBUILD builds Files with `cargo build --release
  --locked -p ewe-files-app` and Player/Viewer with the Tauri CLI; depends
  gain `gstreamer`, `gst-plugins-base-libs` (linked), `glib2` (linked),
  `wayland`, `libxkbcommon` (winit's dlopen), `poppler-glib`, `cairo`
  (dlopen on the first PDF). CI (Ubuntu) installs GStreamer's `-dev`
  packages and runs clippy and tests `--locked`; `release.yml`
  installs `gstreamer gst-plugins-base-libs` before `makepkg -d`. Built and
  installed in `archlinux:base-devel` as the release builds it (34 min,
  Files 6 min; namcap warnings only).
- **The same contracts** (binary, app id, flags, `FileManager1`, the files on
  disk); `--version` adds `"toolkit":"libewe 0.1.0-alpha.1"`; one instance
  over `org.ewe.ewe_files_app`; the view prefs in
  `$XDG_STATE_HOME/ewe-files-app/prefs.json` — 0.7's (in the web view's
  localStorage) are not carried over.
- **Different from 0.7.0:** listed in the decision note and in
  `FILES-LIBEWE.md` → "Known differences" — the libewe-look ones (key caps
  in menus, the switch's knob, dialog titles, toasts) are the owner's to
  decide.
- **Open:** the quick look's video cost (a `waylandsink` subsurface would
  end it); no screen-reader tree; picture thumbnails have square corners on
  the software renderer; the owner's real-device check. PDF first pages in
  the grid came back before the tag (poppler-glib, written to the
  freedesktop cache, never holding the file open).

## ewe Viewer and ewe Player on libewe (0.9.0-beta, released 2026-12-14)

ewe-apps#15 (merge `315fb07`, tag `v0.9.0-beta`, release run 49228322854; `[ewe]` publish
49244378112). Decisions 101 ([[ewe Viewer Is a libewe App — poppler and Blitz]]) and 102
([[ewe Player Is a libewe App — the video under the window]]). The owner, 2026-12-13: "start
viewer, mail and player ports too" — for the engines "use poppler + Blitz"; 2026-12-14: "release
everything that's missing". The maps: `docs/VIEWER-LIBEWE.md`, `docs/PLAYER-LIBEWE.md`. The
last commit with the Tauri apps: `tauri-final` (`7532976`).

- **All three on libewe `6fbf2a1`** (main with #12 and #13): each app has one Wayland data
  device, so **drops from other apps work on Hyprland** (before, only in cage); a link dragged
  out of a browser plays.
- **ewe Viewer:** PDFs through poppler-glib (`dlopen`), pages on workers, print = the PDF
  through the print portal; EPUB/FB2, DOCX and Markdown through Blitz (`=0.3.0-beta.7`, one
  `ewe-html` engine that refuses the web); xlsx/xlsm through calamine; comics, pictures, text
  as before. First page of a 300-page PDF 248 vs 814 ms; PSS 36–70 vs 303–863 MB.
- **ewe Player:** GStreamer `playbin3` → `waylandsink` on a sub-surface below a transparent
  window (VA-API, no copy), libewe's controls and subtitles above it; gapless music; MPRIS
  `org.mpris.MediaPlayer2.ewe-player` again (WebKit's extra player is gone). 1080p60: 4.8–5.6 %
  of a core and 80 MB vs 20–22 % and 325 MB.
- **Same contracts:** names, binaries, desktop entries, flags, `positions.json`, the music index
  and art cache. The Player imports 0.8.1's prefs and resume positions once
  (`$XDG_STATE_HOME/ewe-player/state.json`). Viewer and Player gained **Send to <phone>**
  (`ewe-mobile --send`).
- **Known regressions:** **Kindle books (MOBI, AZW3, KF8)** show "cannot show this" with Open
  with; **the Viewer's small settings from 0.8.1** (PDF sidebar, night mode, book theme and font,
  comic spread …) start at their defaults once — reading positions are kept. Both are the
  owner's call.
- **Package:** `cargo build --release --locked -p ewe-files-app -p ewe-player -p ewe-viewer`;
  depends `wayland libxkbcommon fontconfig glib2 poppler-glib cairo gstreamer
  gst-plugins-base-libs gst-plugins-base gst-plugins-good gst-plugins-bad-libs gst-plugins-bad
  gst-plugins-ugly gst-libav gst-plugin-va sqlite yt-dlp ffmpegthumbnailer libheif libarchive
  7zip` — no `webkit2gtk-4.1`, `gtk3`, Node or pnpm; makedepends `rust cargo git`. A 31 MB
  package. CI runs in an Arch container (fmt, clippy `-D warnings`, 574 tests, the token lint,
  the phones / FileManager1 / MPRIS tests on private buses).
- **Flaky test:** ewe Files' `apps::tests::takes_archives_asks_eep_once_per_binary` writes a
  fake `eep` script and runs it at once with a 2 s limit — under load it can fail. Rerun; it
  should be hardened.
- **Open:** a Rust port of foliate's mobi.js (or the gap); pinch zoom (iced has no gestures);
  printing on a real portal; the owner's real-device check.

## How the desktop wires them in (ewe 0.44.0-beta)

- **Package:** `ewe-apps` is a dependency of `ewe` (`PKGBUILD`), served
  from `[ewe]` — ewe-repo's `publish.yml` downloads the newest
  `prj786/ewe-apps` release and the fresh-install gate refuses a publish
  without it ([[ewe-repo]]). Phase 20 installs it on the tarball path
  (`install_release_pkg ewe-apps prj786/ewe-apps …`). The `ewe-apps`
  PKGBUILD's own depends: `webkit2gtk-4.1 gtk3 gst-plugins-{base,good,bad,ugly}
  gst-libav gst-plugin-va ffmpegthumbnailer libarchive 7zip` (+ `yt-dlp
  libheif` in 0.2; + `gstreamer gst-plugins-base-libs glib2 wayland
  libxkbcommon poppler-glib cairo` in 0.8, for ewe Files on libewe);
  optdepends `ewe`, `plocate`, `unar` (+ `mpv`, `kdeconnect`, `sshfs`). `pkgver` = tag without the dash
  (`v0.1.0-beta` → `0.1.0beta`), like the Tauri apps; `arch=(x86_64 aarch64)`.
- **Defaults** (`packaging/ewe-setup` and phase 60, `_mime`): seeded only
  where the user has no working explicit choice —
  `ewe-files-app.desktop` for `inode/directory` and the archive types,
  `ewe-viewer.desktop` for PDF, EPUB, comics, docx/xlsx/ods, csv and the
  common picture types, `ewe-player.desktop` for the video and audio types.
  **One-time migration** `_mime_take`: a user whose explicit default *is*
  `nemo.desktop`, `engrampa.desktop`, `imv.desktop`,
  `org.pwmt.zathura.desktop` or `mpv.desktop` is moved to the new app once;
  marker `~/.local/state/ewe/default-apps-0.44.done` (local, never synced),
  gated on `/usr/share/applications/ewe-files-app.desktop` being readable.
  ewe Settings → Default apps gained the rows **Music player**, **Document
  viewer** and **Archives** (0.24.0-beta — [[ewe-settings]]).
- **The shell:** `hyprland.lua` `fileManager = "ewe-files-app"` (Super+E);
  the launcher's *Open with…* runs `ewe-files-app --open-with=<path>` and
  *Open containing folder* `ewe-files-app <dir>` / `--select=<path>`;
  `warmup.sh` warms the three binaries; `start-hyprland.sh` falls back to
  `ewe-files-app.desktop`. Phase 90 checks `apps: ewe Files`, `apps: ewe
  Player + ewe Viewer` and `codecs: FFmpeg in GStreamer (gst-libav)`
  (`gst-inspect-1.0 avdec_h264`).
- **ewe Browser 0.8.4-beta:** *Play in ewe Player* runs `$EWE_PLAYER_BIN`
  (default `ewe-player`), falling back to `mpv --force-window=immediate`;
  the folder-default give-back names `ewe-files-app.desktop` ([[ewe-browser]]).
- **D-Bus:** ewe Files owns `org.freedesktop.FileManager1` at
  `/org/freedesktop/FileManager1` (zbus) — `ShowFolders`, `ShowItems`,
  `ShowItemProperties` each open a window with `--folders` / `--select` /
  `--properties`. The name is **simply not claimed while Nemo holds it**
  (stderr `ewe-files-app: FileManager1 not claimed: …`) — one reason to
  remove Nemo after the upgrade.
- **The Nemo files that stay conditional:** phase 30/60 copy the Nemo
  actions only when `command -v nemo`; the dconf terminal key moved to the
  path Nemo actually reads (`/org/cinnamon/desktop/applications/terminal`
  `exec='ewe-terminal-here'`, `exec-arg='-e'`).

## After the upgrade (the owner, once)

The package pulls the new apps in; pacman removes nothing on its own. The
old apps keep their window classes, their `FileManager1` claim (Nemo) and
their MIME registrations until removed:

```sh
sudo pacman -Rns nemo engrampa imv zathura zathura-pdf-mupdf mpv-mpris mpv-uosc-git
```

`mpv` **stays** — `mpvpaper` (live wallpapers) uses it, and ewe Browser's
fallback player is still mpv. `kdeconnect` (Phone plugin), `ewe-cast` and
`gnome-network-displays` (Cast plugin) are now installed by Komble from the
plugin's `requires` ([[The Package Diet]]); `base-devel` comes with the first
AUR build ([[Komble]]). A machine that already has them keeps them.

## Gotchas that cost a day (from `AGENTS.md`)

Since 0.9 the WebKit and Tauri ones below are history (the tag `tauri-final`) — kept for a
Tauri app elsewhere; the libewe ones are in `docs/FILES-LIBEWE.md` ("Gotchas met …"),
`docs/VIEWER-LIBEWE.md`, `docs/PLAYER-LIBEWE.md` and [[Troubleshooting Knowledge]] → "ewe Files
on libewe" and "The libewe wave".

- **WebKitGTK refuses a module worker from `tauri://`** ("Load failed"):
  pdf.js's worker is imported into the main bundle and pdf.js falls back to
  `globalThis.pdfjsWorker` when it is already there.
- **Tauri's drag-drop swallows the DOM `drop`** (its handler returns true
  for any uri-list): drops are handled from `onDragDropEvent` by hit-testing
  `[data-drop]` under the pointer; DOM `dragover` still highlights, DOM
  `drop` is the fallback, deduped by time. Ctrl copies. Not exercised
  headless.
- **`fetch()` from the page needs CORS:** the webview is `tauri://localhost`,
  the media server `http://127.0.0.1`; `<img>`/`<video>` never cared,
  `fetch()` (text, PDFs, books, sheets) failed with a bare "Load failed"
  until `server.rs` reflected the app origins and answered the `Range`
  preflight.
- **`tauri build` refuses an npm `@tauri-apps/api` whose major.minor differs
  from the `tauri` crate** — pin both (`tauri = "2"` → 2.12.x,
  `@tauri-apps/api ~2.12.5`, `@tauri-apps/cli ~2.12.6`); `~2.11` on the
  crate alone does not work. Build with the Tauri CLI, never bare `cargo
  build`.
- `notify` reports `OPEN` — drop `EventKind::Access` or a watcher that reads
  what it watches wakes itself ([[Troubleshooting Knowledge]]). A second
  window needs `win-*` in the capability. Events emitted before `listen()`
  are lost. `Builder::setup` is replaced by a plugin's — use a plugin.
- **Player:** WebKitGTK publishes its own MPRIS player
  (`org.mpris.MediaPlayer2.org.webkit.app-<hash>.Sandboxed.instance-N`) —
  the shell's now-playing has to skip `org.webkit.*` players (**not done in
  ewe yet**; the Music plugin will show two players until it is). WebKit's
  media download buffer: 5–20 MB videos with audio never started until the
  `WPE_SHELL_MEDIA_DISK_CACHE_*` values above.
- **A `crossorigin` `<video>` cannot play links** (0.2): CDNs (googlevideo,
  Twitch, BBC) send no `Access-Control-Allow-Origin`, so every remote load
  failed as "format not supported" — the owner's "Cannot play watch". Only
  the loopback server's files get `crossorigin`; links stay ≤ 100 % volume
  (Web Audio plays a cross-origin source as silence) and a link after a
  boosted file gets a fresh `<video>`.
- **WebKit's automatic caption selection** flips a track set to `showing`
  back off when more tracks arrive; the textTracks `change` event
  re-applies the choice. Bottom cues sat under the control bar until
  `--vp-cue-lift` moved the cue container (a `transform`, not `cue.line`).
- **`system-ui` is not a fontconfig family on Arch** — WebKit drew Arabic
  in FreeMono (unjoined) and Hebrew in FreeSans; name Noto faces first.
  `text-overflow: ellipsis` follows the clipping element's direction —
  `dir="auto"` goes on that element.
- `heif-dec` writes `out-1.jpg`, `out-2.jpg` … for bursts (`picture::settle`
  keeps the first); `chardetng` 1.0 has no confidence score (`confident` =
  same guess with and without the hint, no decode errors).

> **Build guard:** **all three are libewe apps** (Files since 0.8, decision 93; Viewer and
> Player since 0.9, decisions 101, 102) — no web engine, no second browser
> ([[Process Split — Shell vs Apps]]); every libewe line and every `[patch.crates-io]` line
> (`iced_tiny_skia`, `clipboard_wayland`, `softbuffer`) at one rev; the Player's own runtime
> calls `transfer::serve_text_clipboard()` and `attach`/`detach` — never a second
> `wl_data_device`. No `std::fs`, GIO or GStreamer state change on the UI
> thread (an `inotify_add_watch` on a FUSE/sshfs path can block for good),
> PDFs closed before an eject, a dialog opened with `show_dialog(d, win)` (never
> `files.dialog = Some(..)` alone — it would show in every window), libewe and its `iced_tiny_skia` patch at one
> rev, the tiny-skia crates at `opt-level = 3`, no `.cargo/config.toml` in a
> release. The binaries, desktop ids, the
> `--version` JSON, `--select=`/`--open-with=`, `EWE_PLAYER_BIN` and the
> `FileManager1` ownership are contracts (rule 4): ewe's launcher, ewe
> Browser, `ewe-setup` and the shell bind to them. *Breaks if violated:*
> "Open containing folder", "Play in ewe Player" and every mime default on
> installed machines. Since 0.2: `ewe-player <http(s)-url>` is public too;
> never put `crossorigin` on a remote `<video>`, never blame gst-libav
> without `media_support`, decode user text only through the core's `/text`.
> Since 0.6: a `.eep` folder is an app only when it and its `card.toml`
> are root's — never start anything from another, never walk into one.
> *Breaks if violated:* anybody can drop a folder into `/Applications`
> (1777) and have Files run it.

## Related

- [[ewe's Own Apps — Files, Player, Viewer]] · [[The Package Diet]] ·
  [[Apps Are Not Resident]] · [[ewe Desktop]] · [[ewe-browser]] ·
  [[ewe-settings]] · [[ewe-repo]] · [[Contracts and Public API]] ·
  [[Version Ledger]]
