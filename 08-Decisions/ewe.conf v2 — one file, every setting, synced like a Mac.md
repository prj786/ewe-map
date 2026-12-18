---
tags:
  - ewe-map
  - decisions
title: ewe.conf v2 — one file, every setting, synced like a Mac
up: "[[Decision Index]]"
---

# ewe.conf v2 — one file, every setting, synced like a Mac (105)

**Direction accepted 2026-12-18** (owner: "i want single file managing everything … maybe
current setup is missing some parts … so everything the system has might be controlled from
there. i want mac level synchronization", then, to the direction and its write-up: "yes lets do
that and release"). The full text is `ewe/docs/RFC-017-one-file-v2.md` (ewe#121, merge
`97674b3`). **Phase 0 released 2026-12-18** in ewe **0.57.3-beta** (ewe#120, merge `6d17074`).
**Phases 1–6 are not started**: each is a release of its own and starts on the owner's word.

## What was decided

1. **The format stays: TOML, one file.** No `conf.d`, no include, no code in the file.
   RFC-016 §6.2 already chose TOML; the research (YAML, JSON with comments, KDL, Lua, Nix, CUE)
   agrees. What changes is the writer and the schema, not the format.
2. **One schema, one program.** The Rust `ewe-conf` of RFC-016 §6.1 ships
   (`libewe/crates/ewe-conf`, built and not shipped on 2026-12-18): the schema is data, every
   write is checked against it, edits are made in the text so comments survive, and the schema
   is published as a JSON Schema.
3. **Every key says where it lives:** `account` (follows you), `device` (one computer's, kept
   in the account, applied only there) or `local` (never leaves). This replaces the hand-kept
   `LOCAL_ONLY` list.
4. **Each computer has its section**, `[device."<id>"]`, keyed by the machine id sync already
   stamps. A reinstall brings the computer back; a new one can start as a copy of another.
5. **Everything gets a key and something that applies it:** default apps, every keybind,
   identity, app preferences, the terminal, eep's cards, the Wi-Fi networks by name.
6. **The file points at three things and never holds them:** secrets go through Safe (rule 2
   stands), pictures go to the account as files stored by their hash, app data goes in files of
   its own.
7. **How two computers agree:** lists merge by item; the newer edit of a key wins, per key (the
   file's modified time stops deciding); conflicts are settled quietly and logged; the account
   keeps a history.
8. **When something is wrong:** a last good copy keeps the desktop running; JSON and exit 0
   always (rule 5); sync says when it has stopped working.
9. **Restore** asks one question (restore from a computer you pick, start fresh, or keep this
   computer's) and brings things back in order, with progress.

## What was NOT decided — the owner's five questions (RFC-017 §9)

1. Every computer's section in the one file (recommended), or a file per computer?
2. Does the language follow you? (recommended: the language yes, formats and time zone no)
3. Secrets need Safe: without it they stay on the computer as today — the right default?
4. Apps on restore: installed after one confirmation of the list (recommended), or unasked?
5. History: 30 saves?

## What it reopens

- **Wi-Fi password sync** ([[Parked and Rejected Ideas]]: dropped, because secrets never enter
  the file). The reason stands; the password would travel through Safe, never the file.
- [[Language Lives in Two Places — ewe.conf and the locale]] — question 2.
- [[The One File]]'s build guard on `hypridle.conf`: `desktop.power.saver` and `low_power`
  are stored and not applied on a computer that has no `generated/hypridle.conf` (the owner's
  desktop, 2026-12-18). The file stays generated; who generates it is Phase 4's question.

It keeps [[Sync Conflicts Are About Content]] (the bytes decide, amended by Phase 0) and builds
on [[Sync — sign in once, everything follows]].

## Phase 0 — what was released (ewe 0.57.3-beta)

On the owner's desktop every settings sync had been refused since 2026-12-15, `remote-exists`,
while `sync-status` said the account's copy was this computer's own: 298 refusals in
`sync.log`, nothing on screen.

- **Cause.** `ewe-conf` read the reply's `ETag` header in that exact spelling. A Nextcloud
  behind Cloudflare answers `etag`, so every save asked for the ETag in a second request; the
  one time that request failed, the record got an empty `id`. A record with no id read as "never
  synced", and such a computer is refused while the account holds a file.
- **Fix.** Header names are read in any case (`_hdr`). A record with the hash of what it synced
  is a computer that synced (`_synced_here`): the next `sync`, `push` or `sync-status` adopts
  the ETag by the bytes, and a save elsewhere merges key by key. A reply with no ETag: the tool
  asks, and takes the answer only while the server still holds the bytes it sent; no answer is
  the warning `etag-unknown` on a successful push.
- **A stuck computer heals itself** on its next sync after the update. The owner's desktop was
  put right before the release with `ewe-conf push --force` (the account's copy was its own).
- Tests: `tests/ewe-conf-sync-test.sh` 15–19, `tests/ewe-conf-merge-test.sh` 8e; they fail on
  0.57.2 with the desktop's own answer.

## Measured on 2026-12-18 (ewe 0.57.2-beta), still open

Lists merge as one value. A conflict is decided by the file's modified time. The shipped tool
has no schema (a wrong type is saved and breaks `apply`). A syntax error fails every verb with
a traceback. The writer drops comments. `schema` is never read. A sync or restore from the
shell skips the theme step (`--no-hooks`). Restore takes the whole file, the other computer's
own values included. Not in the file at all: the apps to reinstall, plugins on or off, default
apps, Wi-Fi, identity, the built-in keys, the locale, the wallpaper picture, the apps'
preferences, ewe Web's bookmarks and history, secrets.

> **Build guard:** don't change the format, split the file, or put code or a secret in it.
> Don't start a later phase without the owner's word. A schema change needs a tool that refuses
> a newer `schema` on every computer first (Phase 1) — today nothing reads it.
> *Breaks if violated:* an old computer rewrites a new file and drops what it does not know.

## Related

- [[Decision Index]] · [[RFC-001 — The One File]] · [[The One File]] · [[Account and Sync]] ·
  [[Sync Conflicts Are About Content]] · [[Sync — sign in once, everything follows]] ·
  [[RFC-008 — ewe Safe]] · [[EWE-CONF Schema Reference]] · [[Roadmap — Desktop and One File]] ·
  [[Troubleshooting Knowledge]]
