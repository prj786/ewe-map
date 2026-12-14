---
tags:
  - ewe-map
  - decisions
title: ewe Mail Is a libewe App — Blitz behind one gate
up: "[[Decision Index]]"
---

# ewe Mail is a libewe app — Blitz behind one gate (103)

**Decided 2026-12-13** (owner: "start viewer, mail and player ports too"); **released 2026-12-14
as ewe Mail 0.2.0-beta** (owner: "release everything that's missing, I will test it on my
laptop"; ewe-mail#2, merge `6eaaf88`, tag `v0.2.0-beta`, release run 49242367520, `[ewe]`
publish run 49244378112). The ninth app on [[libewe]] and the last of RFC-014's list. The plan,
the contract inventory, the reviews and every measurement: `ewe-mail/docs/MAIL-LIBEWE.md` (the
spike: `docs/SPIKE-HTML.md`). The last commit with the Tauri app is the tag `tauri-final`
(`61c836d`).

- **HTML bodies: Blitz `=0.3.0-beta.7`** (Stylo + Taffy + Parley + vello_cpu), painted on the
  CPU into tiles that a libewe view scrolls, on a painter thread of its own. The engine
  (accounts, IMAP/SMTP, Gmail, MIME, the cleaner, the cache) moved unchanged into
  `crates/mail-core`.
- **One network gate, written by the app:** `data:` is answered; stylesheets, `@import`, web
  fonts and every other scheme are refused; a web picture is answered only from the set the
  person allowed (Show, Always for this sender, or `remote_images = "always"`). The gate never
  fetches. A tracking pixel (a box of 3 px or less by its attributes, its style or a stylesheet,
  or a hidden picture) is never fetched, even with pictures on. A picture keeps its declared
  box while pictures are off. The fetcher sends a bare user agent, no cookies and no Referer,
  and follows at most 5 redirects. Mail's white "paper" stays in both themes.
- **Permission never comes from a text scan** (the bug 0.1.1 fixed, decided again here): the
  scan only decides whether the "Pictures are hidden" bar shows (it also shows when the painter
  saw the body ask the web); the first paint never shows pictures
  ([[Troubleshooting Knowledge]] → "Mail pictures loaded on open").
- **Crafted mail cannot take the window down** (two Fable reviews: BLOCK with 3 HIGH, then a
  re-review with 1 HIGH, 2 MED, 3 LOW — all fixed, each with a test built from the reviewer's
  inputs):
  - nesting held to 200 levels; more than 25 000 elements, 2 MiB of text or 32 MB → the mail is
    shown as its text;
  - `<style>` capped at 512 KiB / 4 000 rules; a layout past **5 s** is given up on and the
    body shown as text;
  - a painter panic is caught and a fresh painter takes the queue; the painter's documents are
    held to 384 MB;
  - pictures refused from their header: over 4096 × 4096, formats that can't be sized, SVGs
    that load pictures of their own (**the SVG is parsed with roxmltree, not searched**), more
    than two oversized pictures a message;
  - a plain mail, or a body shown as its text, lays out at most its first **256 KiB** on the
    UI thread, with a line "The rest of this message is too long to show here.";
  - links: the real address shows at the bottom left; a link whose words name another site
    asks "Open this link?"; a link opens on release, so text inside it can be selected.
- **Same contracts:** `/usr/bin/ewe-mail-app`, the desktop entry, icon, app id and
  `StartupWMClass` `ewe-mail-app` (the dock, focus-or-launch; bus `org.ewe.ewe_mail_app`), the
  `mailto:` handler, every flag (`--compose`, `--open`, `--inbox [--limit N]`, `--status`,
  `--version`), the cache file, the `ewe.conf` keys through `ewe-conf`, the Mail plugin's
  `--inbox` JSON. Accounts stay ewe Sync's; passwords stay in the keyring.
- **New:** find in a message (Ctrl+F, n of m, Enter / Shift+Enter, F3, Esc) — hence 0.2.0;
  select and copy in HTML mail; closing the window does not wait for a held send (it finishes in
  the background, up to 130 s; a message that cannot go is kept as a draft); a file dragged
  from another app onto a message being written (libewe `ddb04cb`). Unsent drafts live in
  `$XDG_STATE_HOME/ewe-mail-app/drafts.json` (0600); 0.1.x's are imported once, read-only, from
  WebKit's storage. The cache folder is 0700, the database and its WAL files 0600.
- **Known differences** (`MAIL-LIBEWE.md` → "Known differences"): text drawn by cosmic-text
  runs ~2 % wider and wraps a word earlier; iced's scrollbars; focus rings show at once; From is
  libewe's select; the paper's top corners are square; highlighted search words end without
  "…". 0.1.0 bugs fixed rather than copied: the More menus float, the list fits one pane at
  narrow widths, a failed setting puts back only itself.
- A panic's journal tag stays `ewe-mail-app`.

**Measured** (release build, headless cage 1280×720, no account, against the installed 0.1.0):
first frame **215 ms vs 828**; PSS **36.5 MB vs 273** (one process instead of five); RSS 46 vs
508 MB; a heavy newsletter's first screen at ~400 ms, 51.7 MB. Binary 35.1 MB stripped
(Blitz, Stylo, ICU data); package 15.3 MB; depends `wayland libxkbcommon fontconfig python
libsecret xdg-utils` (no `webkit2gtk-4.1`, `gtk3`).

**Not done:** a pass on a real machine (the owner tests on their laptop); drops onto compose on
a real Hyprland desktop (they work in cage; libewe's fix was made for Hyprland).

## Related

- [[ewe Mail]] · [[ewe Mail — a window over your mail]] · [[Mail Plugin]] · [[libewe]] ·
  [[libewe — ewe's own toolkit on iced]]
