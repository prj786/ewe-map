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
laptop"; @@MAIL020@@ — the PR, its merge, tag `v0.2.0-beta`, the release run, `tauri-final`).
The ninth app on [[libewe]] and the last of RFC-014's list. The plan, the contract inventory,
the reviews and every measurement: `ewe-mail/docs/MAIL-LIBEWE.md` (the spike:
`docs/SPIKE-HTML.md`).

- **HTML bodies: Blitz `=0.3.0-beta.7`** (Stylo + Taffy + Parley), painted on the CPU into
  tiles that a libewe view scrolls, on one painter thread. **One network gate, written by the
  app:** `data:` is answered; stylesheets, `@import`, web fonts and every other scheme are
  refused; a web picture is answered only from the set the person allowed (Show, Always for
  this sender, or `remote_images = "always"`). The gate never fetches, and a tracking pixel is
  never fetched. A picture keeps its declared box while pictures are off. Mail's white "paper"
  stays in both themes.
- **Permission never comes from a text scan** (the bug 0.1.1 fixed, decided again here): the
  scan only decides whether the "Pictures are hidden" bar shows; the first paint never shows
  pictures ([[Troubleshooting Knowledge]] → "Mail pictures loaded on open").
- **Crafted mail gets text, not a crash:** nesting capped at 200; more than 25 000 elements,
  32 MB or 2 MiB of text → shown as text; pictures over 4096² refused; a painter that panics or
  stalls is replaced. Links: the real address shows at the bottom left, and a link whose words
  name another site asks "Open this link?".
- **Same contracts:** binary and app id `ewe-mail-app` (`StartupWMClass`: the dock,
  focus-or-launch), `--inbox` / `--status` / `--version` JSON (the Mail plugin's source), `--open
  <account> <folder> <id>`, `--compose`, `mailto:`. Accounts stay ewe Sync's; passwords stay in
  the keyring.
- **New: find in a message** (Ctrl+F) — hence 0.2.0. Unsent drafts live in
  `$XDG_STATE_HOME/ewe-mail-app/drafts.json` (0600); 0.1.0's (WebKit localStorage) are imported
  once. The cache folder is 0700, the database 0600.
- A panic's journal tag stays `ewe-mail-app`.

**Measured** (release build, headless cage, against the installed 0.1.0): first frame **215 ms
vs 828**; PSS **37 MB vs 273** (one process instead of five). Binary ~35 MB (Blitz, Stylo, ICU
data; no WebKit).

**Reviews:** Fable (BLOCK, 3 HIGH) and a re-review of the fixes (1 HIGH, 2 MED, 3 LOW): all
fixed, each with a test.

**Not done:** the pass on a throwaway VM with a test account (the owner tests on their laptop).

## Related

- [[ewe Mail]] · [[ewe Mail — a window over your mail]] · [[Mail Plugin]] · [[libewe]] ·
  [[libewe — ewe's own toolkit on iced]]
