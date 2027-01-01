---
tags:
  - ewe-map
  - component
title: ewe Calendar
up: "[[Home]]"
---

# Calendar — your days in one window

`~/Projects/ewe/ewe-calendar` · `github.com/prj786/ewe-calendar` (**public**, GPL-3.0-or-later) ·
native Rust on [[libewe]] · package, binary and app id **`ewe-calendar`**, desktop file
`io.github.prj786.ewe-calendar` · people see **Calendar** · **0.1.0-beta built 2027-01-01, waiting for the
owner's go to release** · decision: [[Calendar Owns the Desktop's Calendar]]

**Nextcloud, Google and on-this-computer calendars in one window.** Read, add, change and delete events.
It is ewe's eleventh preinstalled app (`ewe` depends on it, meant for ewe 0.63), and the **one source of
the desktop's calendar**.

## What it does

- Day, week, month and agenda. Search.
- Drag an event to move it, drag its lower edge to lengthen it, drag over free time to make one.
- A repeating event asks **This event / All events**. Undo for 8 seconds.
- Works offline: changes wait in a queue and go out later.
- Opens `.ics` files and asks where to put them.
- **It never mails anybody.** No inviting, no answering invitations, no tasks, no "this and following".

## How it fits

```mermaid
flowchart LR
    NC["Nextcloud<br/>CalDAV"] <--> E["ewe-calendar<br/>crates/calendar-core"]
    GO["Google Calendar API"] <--> E
    LO[".ics on this computer"] <--> E
    AU["ewe-cloud · ewe-auth<br/>token --json"] --> E
    E --> W["the window (app/)"]
    E -- "--agenda" --> SH["shell Agenda.qml<br/>bar · Quick settings · reminders"]
    W -. "qs ipc call agenda refresh" .-> SH
```

- **Accounts are Sync's** (rule 6). The Nextcloud app password and Google's access token are asked for
  when needed and kept in memory only.
- **Google** needs the person's own Google client, the **Google Calendar API** enabled in their Google
  Cloud project, and the scope `calendar.events`. Somebody who connected Google before reconnects it once
  in Sync → Google. Until then Google calendars are read only, and Calendar says so.
- **The shell:** it asks `ewe-calendar --agenda` when the app is installed. The old sources stay for a
  machine without it. A click on a day, an event or a reminder opens Calendar.
- **Not resident** ([[Apps Are Not Resident]]): the process ends with its window.
- **Settings** are `apps.ewe-calendar.*` in `ewe.conf` ([[EWE-CONF Schema Reference]]). No event and no
  secret is ever there.
- **Files:** [[Storage Map]]. **Verbs and JSON:** [[Contracts and Public API]], [[CLI Tools]].

## Tests

`cargo test --workspace` · `tests/calendar.sh` (the engine against stand-ins) · `tests/smoke.sh` (the
release binary's verbs, a window in cage) · `cargo ewe shot` (every state, both schemes) ·
`ewe/tests/ewe-agenda-test.sh` (the shell's side). **Never** against real accounts, `ewe.conf`, keyring
or calendar folder.

## Related

- [[Calendar Owns the Desktop's Calendar]] · [[Google Extras]] · [[Auth Broker]] · [[ewe-sync]] ·
  [[ewe Mail]] · [[libewe]]
