---
tags:
  - ewe-map
  - component
title: ewe Mail
up: "[[Home]]"
---

# ewe Mail — your mail in one window

`~/Projects/ewe/ewe-mail` · `github.com/prj786/ewe-mail`
(**public**) ·
native Rust on [[libewe]] since **0.2.0-beta** (decision 103; HTML bodies through Blitz);
Tauri 2.12 + Svelte 5 + Tailwind 4 until 0.1.1 (the tag `tauri-final`) · package and
repo `ewe-mail`, binary and app id **`ewe-mail-app`** (the core's `/usr/bin/ewe-mail` is
the CLI) · **0.3.0-beta released 2026-12-28** (ewe-mail#3, merge `c59e194` — a click opens a mail,
formatting when writing, below) · **0.2.0-beta released 2026-12-14** (ewe-mail#2, merge `6eaaf88` — on libewe, find in a
message, below) · **0.1.1-beta released 2026-12-14** (ewe-mail#1: pictures load only when you allow them,
below) · **0.1.0-beta, released 2026-11-27** (tag `v0.1.0-beta`, a GitHub pre-release with the
Arch package; in `[ewe]`) ·
decisions: [[ewe Mail — a window over your mail]], [[ewe Mail Is a libewe App — Blitz behind one gate]]

**Gmail and any other mailbox, one inbox.** Read, reply, reply all, forward,
write, archive, delete, star, mark unread, move and search. Gmail works
through the owner's own Google client ([[Google Extras]], no Google client
ships — rule 7); every other account is added in ewe Sync → Mail with its
address and password and the servers are found for it. Writing has bold,
italic, links, lists and quotes since 0.3.0.

**Division of labour:** the window is this app; the bar envelope, the Inbox
page and the new-mail notifications are the [[Mail Plugin]] (layer-shell
surfaces stay in the shell — rule 3), which opens the app for every row and
notification (`ewe-mail-app --open <account> INBOX <id>`). **Accounts are
ewe Sync's** (rule 6): the app's "Add account" runs `ewe-sync --pane
mail|google`. Not resident ([[Apps Are Not Resident]]): the process ends with
its window.

## Getting it

**Preinstalled and preconfigured since ewe 0.51.0-beta** (released
2026-11-27, `[ewe]` publish run 45996222052): `ewe`'s PKGBUILD depends on
`ewe-mail`, phase 20 installs it on the get.sh path, and ewe-setup and phase 60
seed it as the `mailto:` default only where no mail app was chosen. An existing
machine gets it with `sudo pacman -Syu`; the next login refreshes an installed
Mail plugin to 2.0.0. The package is built by the repo's release workflow (a
GitHub pre-release per tag); `ewe` is only an **optional** dependency of the
package (a hard one back would be a cycle). The Mail plugin 2.0.0 needs it as
its one source.

## Where the accounts come from

| kind | id | read from | note |
|---|---|---|---|
| Gmail | `google:<email>` | `ewe-auth status` (signed in + an email), tokens from `ewe-auth token --json`, kept in memory, asked again 60 s before expiry | needs `gmail.modify`; `mail: read` means "Reconnect Google in ewe Sync to send and organise mail" |
| IMAP/SMTP | `imap:<email>` | `ewe-mail accounts`; password by `secret-tool lookup service ewe-mail host <host> user <user>` (the SMTP password the same with `smtp_host`/`smtp_user`) | an old record with no address is `imap:<user>@<host>` |

The list is read at start, on window focus when older than 30 s and after
`refresh_accounts`. Tools are found like every ewe app finds them
(`$EWE_REPO/bin`, `~/.local/share/ewe/bin`, `/usr/bin`) and run with a time
limit.

```mermaid
flowchart LR
    G["Google<br/>Gmail API"] --> R["ewe-mail-app (Rust)<br/>src-tauri/src"]
    AU["ewe-auth<br/>token --json"] --> R
    MS["IMAP / SMTP servers"] <--> R
    CLI["ewe-mail CLI<br/>accounts · keyring"] --> R
    R -- "invoke · the mail event" --> W["the window (Svelte)"]
    SY["ewe Sync<br/>Mail + Google pages"] -. "adds / removes accounts" .-> CLI
    PL["ewe.mail plugin 2.0<br/>envelope · Inbox · notifications"] -- "--inbox · --open" --> R
```

## How it is built

- Backend modules (`crates/mail-core/src` since 0.2.0, `src-tauri/src` before): accounts, imap, smtp, gmail, mime
  (parse and build), clean (HTML), threads, cache, sync, commands, settings,
  tools, launch. Crates: async-imap with rustls (IDLE), lettre (SMTP and the
  one message builder, also for Gmail's `raw`), mail-parser, ammonia, reqwest,
  rusqlite (bundled).
- Gmail: labels are folders (system labels read like every other account's),
  `threads.list` then `threads.get` metadata, open = `messages.get raw` through
  the same MIME path, `messages.batchModify` for flags and archive,
  `messages.send` with `raw` + `threadId`, `history.list` every 60 s while the
  window is open (404 re-baselines quietly). `EWE_MAIL_GMAIL_API` overrides the
  base URL (tests).
- IMAP: TLS always (993, or STARTTLS); plain only to loopback with
  `EWE_MAIL_INSECURE=1`; SPECIAL-USE roles; IDLE on INBOX (a server without it
  is polled every 2 min); `UID MOVE` or COPY + `\Deleted` + `UID EXPUNGE`.
  Threads for IMAP are a simplified JWZ over References / In-Reply-To /
  Message-ID (pure functions, unit-tested).
- **The cache** `$XDG_CACHE_HOME/ewe-mail/mail.sqlite`: rows, the Gmail
  `historyId` / IMAP `UIDVALIDITY` + highest UID per folder, the last 500
  opened messages, people seen, trusted senders. `conversations` answers from
  it at once and refreshes in the background; offline shows it with a banner.
  A `UIDVALIDITY` change drops that folder; an account that left the list has
  its rows deleted at the next start.
- **Settings** `[mail]` in `ewe.conf`, through `ewe-conf` (store-only):
  `remote_images` ask | always, `mark_read` open | manual, `signatures.<email>`
  ([[EWE-CONF Schema Reference]]). Unsent drafts: since 0.2.0
  `$XDG_STATE_HOME/ewe-mail-app/drafts.json` (0600, at most 20; 0.1.x's in the webview's
  localStorage are imported once).
- **Command line (rule 5):** `--version`, `--status` and `--inbox` print one
  JSON line and exit 0 (`--inbox [--limit N]`, N 1–50, default 10, is the
  plugin's source: every account's inbox looked at now, then read from the
  shared cache — `{ok, unread, accounts, google, list, fetched_at}`, errors
  said in the JSON, 50 s at most; [[Contracts and Public API]]). `--status` is `{ok, accounts:[{id,kind,email,state,can_send}]}`
  from the tools alone, no network, no window). Launch arguments: `--open
  <account> <folder> <id>`, `--compose`, a `mailto:` address; a second launch
  tells the running window. See [[CLI Tools]].
- Dev (0.1.x, the tag `tauri-final`): `npm run dev`, then `http://localhost:5178/?mock=1`
  (made-up accounts; `scene=empty|scope|offline|one`, `still`, `trace=1`, `slow=<command>`).
  Since 0.2.0: `ewe-mail-app --shot=<scene>` on a demo back end (`scripts/scenes.md`).

## What it takes on trust

- Passwords and tokens stay in Rust memory: never sent to the window, logged,
  on a command line or on disk. Every error is one readable sentence.
- Ids from the window are checked: the account must be in the list, the folder
  one of its folders, an IMAP id digits only, a Gmail id `[0-9a-f]{1,32}`.
- HTML mail: ammonia (no script, iframe, object, form, link, meta, base, `on*`,
  `javascript:`), then (0.1.x) `iframe sandbox="allow-same-origin"` — never
  `allow-scripts` — with a CSP of its own (`default-src 'none'`, images
  `data:` until pictures are allowed). Clicks inside the frame are caught by the
  parent: http(s) opens in the browser, `mailto:` opens compose. Since 0.2.0 the body is
  painted by Blitz behind **one network gate** the app writes (below).
- **Pictures load only when the person allows them** — Show for this message, Always for this
  sender, or `remote_images = "always"` (0.1.1-beta). Never from a text scan: the scan
  (`clean.rs` `names_remote`) only decides whether the "Pictures are hidden" bar shows. 0.1.0
  let a mail the scan called local load its pictures ([[Troubleshooting Knowledge]] → "Mail
  pictures loaded on open").
- Attachments go out by token only; opening one writes it under
  `$XDG_CACHE_HOME/ewe-mail/open/<random>/` (mode 0600, cleaned name) and runs
  `xdg-open`, **except** anything that runs by name, type or content
  (`.desktop`, `.sh`, `.exe`, `.AppImage`, `.jar`, `.py`, executables) — those
  are Save-only.
- Every network operation has a time limit; nothing goes through a shell.

## Pictures only when you allow them (0.1.1-beta, released 2026-12-14)

ewe-mail#1 (merge `f7c8077`, tag `v0.1.1-beta`, release run 49216940467). A GitHub release
only: it never reached `[ewe]` on its own — the next publish (49244378112) carried 0.2.0-beta,
which replaced it. A privacy fix in the Tauri app. In 0.1.0, `picturesAllowed()` said yes when the
back end's text scan found no remote content, and the frame's CSP then allowed `http(s)`
pictures. The scan missed spellings the engine still fetches — a CSS escape
(`url(\68ttp://…)`), a leading space, a CSS line continuation, entities, `image-set()` — so a
crafted newsletter loaded its tracking picture on open, with no bar and no Show button. Now:

- the permission is only Show / Always for the sender / `remote_images = "always"`; a mail the
  scan calls local gets `img-src data:` like any other (`frameCsp()`, one function);
- `names_remote()` reads the HTML as the engine does (entities, CSS escapes and continuations,
  the spaces a URL parser drops, `image-set()`), so the bar is offered for those mails too —
  18 spellings tested (0.1.0 missed 15);
- checked in WebKitGTK with a probe: all six spellings fetched under 0.1.0's CSP, none under the
  new one.

## On libewe (0.2.0-beta, released 2026-12-14)

[[ewe Mail Is a libewe App — Blitz behind one gate]] (decision 103). ewe-mail#2 (merge
`6eaaf88`, tag `v0.2.0-beta`, release run 49242367520, `[ewe]` publish run 49244378112); the
last Tauri commit is `tauri-final` (`61c836d`). The plan and every number:
`docs/MAIL-LIBEWE.md`.

- **Native on libewe** (`ddb04cb`): `crates/mail-core` (the engine, moved unchanged, no Tauri
  types) and `app/`. Same `/usr/bin/ewe-mail-app`, desktop entry, icon, app id and
  `StartupWMClass` (bus `org.ewe.ewe_mail_app`), `mailto:` handler, every flag, cache file and
  `ewe.conf` keys; the Mail plugin's `--inbox` JSON unchanged. First frame 215 vs 828 ms, PSS
  36.5 vs 273 MB, one process instead of five.
- **HTML bodies through Blitz `=0.3.0-beta.7`**, painted on the CPU into tiles on a painter
  thread. **One network gate:** `data:` answered; stylesheets, `@import`, web fonts and other
  schemes refused; web pictures only from the set the person allowed; it never fetches. The
  tracking pixel is never fetched; a picture keeps its box while pictures are off; the white
  paper stays in both themes. The picture fetcher: a bare user agent, no cookies, no Referer,
  at most 5 redirects.
- **Crafted mail shows as text, never a crash** (two Fable reviews, every finding fixed with a
  test): nesting held to 200; > 25 000 elements, 2 MiB of text or 32 MB → text; `<style>` capped
  at 512 KiB / 4 000 rules; a layout past 5 s given up on → text; a painter panic caught and the
  painter restarted; documents held to 384 MB; pictures over 4096², unsizable formats and SVGs
  that load pictures (parsed with roxmltree, not searched) refused; a plain body or one shown as
  text lays out at most 256 KiB. Links: the real address at the bottom left; a link whose words
  name another site asks "Open this link?".
- **New:** find in a message (Ctrl+F); select and copy in HTML mail; closing the window does not
  wait for a held send (up to 130 s in the background; one that cannot go stays a draft); a file
  dragged from another app onto a message being written. Drafts in
  `$XDG_STATE_HOME/ewe-mail-app/drafts.json`; 0.1.x's imported once.
- **Known differences:** text ~2 % wider (cosmic-text), iced's scrollbars, focus rings at once,
  From is libewe's select, the paper's top corners square, highlighted search words without
  "…"; 0.1.0's floating-menu, narrow-list and settings-revert bugs fixed.
- **Package:** depends `wayland libxkbcommon fontconfig python libsecret xdg-utils` (no
  `webkit2gtk-4.1`, `gtk3`, Node); makedepends `rust cargo git pkgconf`; the binary 35.1 MB, the
  package 15.3 MB; a cold build ~17 min in the clean Arch container at 2 jobs. A panic is in
  `journalctl -t ewe-mail-app -p crit`.
- **Open:** a real-machine pass (the owner tests on their laptop); drops onto compose on a real
  Hyprland desktop.

## A click that opens, and formatting (0.3.0-beta, released 2026-12-28)

The owner: "clicking on a mail is not opening it … also add rich text editor for sending mail."
ewe-mail#3 (merge `c59e194`, tag `v0.3.0-beta`, release run 52241788224, `[ewe]` publish run
52243597680); details in `docs/MAIL-LIBEWE.md`.

- **The click:** since 0.2.0 only Enter opened a mail; the list swallowed the press
  ([[Troubleshooting Knowledge]]). A new message being written when another mail is clicked is kept
  as a draft.
- **The text stays plain text.** `Draft.text` is what it was; `Marks` beside it are byte ranges of
  bold, italic and links (`crates/mail-core/src/rich.rs`), moved with every edit. Lists ("• ", "1. ")
  and quotes ("> ") are lines of the text itself.
- **Sent as** plain text when nothing is formatted, else `multipart/alternative`: the plain text,
  then HTML the app makes and escapes. A link goes only to http, https, mailto or tel.
- **Keys:** Ctrl+B, Ctrl+I, Ctrl+K; Ctrl+Shift+7 / 8 / 9 for numbers, bullets, quote — physical
  keys, so a Georgian layout has them too.
- **Drafts** keep their marks (`drafts.json`: `marks`, optional; older drafts still open).
- **Limits:** no underline (iced's editor draws a colour and a font per range, nothing else); while
  writing, punctuation touching a bold word looks bold too (cosmic-text 0.15) — the mail is exact.

## Where it landed (the 0.51 wave, released 2026-11-27)

| repo | PR · release | what |
|---|---|---|
| `ewe` | ewe#103 · 0.51.0-beta | `ewe-auth` (the Gmail scope, `scopes`, `mail`); `ewe-conf` store-only `accounts` and `mail` domains; `ewe-mail`: many accounts, an SMTP-tested login, `logout`, `set`, `accounts`, `autoconfig`, `unseen --all` |
| `ewe-sync` | ewe-sync#19 · 0.18.0-beta | the Mail page lists accounts with an email-first add sheet; the Google page shows the Gmail permission and a Reconnect button |
| `ewe` | (same PR) | ewe 0.51.0-beta: depends on `ewe-mail`, phase 20, the `mailto:` default seed, the MANUAL section; ewe.mail 2.0.0 vendored |
| `ewe-plugin-mail` | ewe-plugin-mail#3 (abcbb6d vendored) | **2.0.0**: ewe Mail is the one source (`--inbox`), the plugin polls nothing; rows and notifications open the app |
| `ewe-repo` | ewe-repo#10 | publish.yml carries ewe-mail (required: ewe depends on it) |
| `komble-arch` | komble-arch#27 · 0.26.2-beta | the name "ewe Mail" and the first-party DISCOVER entry |
| `prj786.github.io` | prj786.github.io#20 | the docs page `/docs/apps/mail`, the apps grid |
| `ewe-mail` | `main` · `v0.1.0-beta` | the app; crash.rs (`journalctl -t ewe-mail-app -p crit`) and pointer.rs like every ewe Tauri app |

**Existing Gmail users reconnect Google once in ewe Sync** (Disconnect → Connect):
an older token has only `gmail.readonly`, so Gmail reads but cannot send until
then.

## Tests

`npm test` 22/22 · `cargo test` 41 unit tests plus the end-to-end test ·
`tests/mail.sh` (the backend against loopback IMAP and SMTP servers and a fake
Gmail API, with fake `ewe-auth` and `ewe-mail` on a temporary `EWE_REPO`) ·
`tests/smoke.sh` (the CLI contract on the release binary) · a live run of the
real window in a headless cage against the same stand-ins. Core:
`tests/ewe-mail-test.sh` and `tests/ewe-auth-test.sh` pass. **Never** against
real mail, `ewe.conf`, keyring or Google account in automated tests; a live
run on real mail is the owner's call.

## Not done

Underline when writing; server drafts; a run against the owner's real accounts.

> **Build guard:** **never decide "remote content allowed" from a text scan** — a scan may
> offer the bar, only the person's Show / Always / `always` allows pictures (0.1.1). Since 0.2.0
> (libewe): the body's gate is the only way out — it answers `data:` and allowed pictures and
> never fetches; Blitz stays pinned `=0.3.0-beta.7`; libewe and its `[patch.crates-io]` lines at
> one rev. The binary is `ewe-mail-app`, never `ewe-mail`. (0.1.x, Tauri: keep
> `@tauri-apps/api` and the `tauri` crate on the same major.minor; never `allow-scripts` on the
> mail frame.)
> A live run in a headless cage needs `GIO_USE_VFS=local GVFS_DISABLE_FUSE=1`
> ([[Troubleshooting Knowledge]]).

## Related

- [[ewe Mail — a window over your mail]] · [[Mail Plugin]] · [[Google Extras]] ·
  [[Auth Broker]] · [[ewe-sync]] · [[ewe Mobile]] · [[Apps Are Not Resident]] ·
  [[Contracts and Public API]]
