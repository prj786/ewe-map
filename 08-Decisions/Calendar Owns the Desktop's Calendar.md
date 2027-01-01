---
tags:
  - ewe-map
  - decisions
title: Calendar Owns the Desktop's Calendar
up: "[[Decision Index]]"
---

# Calendar owns the desktop's calendar (114)

**Decided 2027-01-01** (owner: "create new default ewe app calendar, which will be owner of calendar
plugin … default calendar app, with some powers to read from google add into google … create repo also.
open sourced, part of ewe").

**Built 2027-01-01, waiting for the owner's go to release.** The app is [[ewe Calendar]]
(`prj786/ewe-calendar`, public, GPL-3.0-or-later, 0.1.0-beta); ewe's side is meant for ewe 0.63.

## Why it reads this way

- There was no calendar plugin. The calendar page is the shell's own, and layer-shell surfaces stay in
  the shell (rule 3 of [[Rules of the House]]).
- So "owner of calendar plugin" was read as: **the app is the one source, and the shell draws it**, the
  way Mail's `--inbox` feeds the [[Mail Plugin]].
- One reader means one answer. The bar, the Calendar page in Quick settings, the reminders and the window
  all show the same events, and no calendar server is asked twice.

## What was decided

- **The source:** with the app installed, `Agenda.qml` runs `ewe-calendar --agenda` and nothing else in
  the shell reads a calendar. `ewe-caldav` and the shell's own Google fetch stay only for a machine
  without the app.
- **Preinstalled:** `ewe` depends on `ewe-calendar`. It is ewe's eleventh preinstalled app. `Super+C`
  opens it, and `text/calendar` opens with it.
- **Google is written to**, with the new scope `calendar.events` on the person's own Google client
  ([[Auth Broker]], [[Google Extras]]). No client ships (rule 7).
- **Calendar never mails anybody.** No inviting, no answering invitations. Also not in this version:
  tasks, "this and following".
- **A conflict never overwrites:** the server's version wins, and the person is told.
- **The queue lives apart from the cache.** Changes not sent yet are in `$XDG_STATE_HOME`, so deleting
  the cache loses nothing ([[Storage Map]]).
- **Plain name, Papirus icon** (decision 108,
  [[The Logo Is a Ewe of Tiled Windows — plain names, original icons]]). The owner's mockup says
  "ewe Calendar" under the ewe logo; the app says "Calendar" under its own icon.

> **Build guard:** one source. With the app installed, no part of the shell fetches a calendar.

> **Build guard:** never delete `queue.sqlite`. The cache (`calendar.sqlite`) can be deleted.

> **Build guard:** `sendUpdates=none` on every Google write.

> **Build guard:** an edit of an `.ics` changes only the lines it must. Every property the app does not
> know stays as the server wrote it.

> **Build guard:** `--agenda` is the shell's contract ([[Contracts and Public API]]). Add fields, never
> rename them (rule 4).

## Open

- A run against real accounts (Nextcloud and Google), and a real login and upgrade.
- The release: `ewe-calendar` needs its release in `[ewe]` before an `ewe` that depends on it can be
  published ([[Release Checklist]]).
- Somebody who connected Google before must reconnect it once in Sync → Google.

## Related

- [[Decision Index]] · [[ewe Calendar]] · [[ewe Mail — a window over your mail]] ·
  [[Apps Are Not Resident]] · [[Contracts and Public API]]
