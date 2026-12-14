---
tags:
  - ewe-map
  - component
title: ewe-sync
up: "[[Home]]"
---

# ewe-sync — the account & sync app

`~/Projects/ewe/ewe-sync` · [github.com/prj786/ewe-sync](https://github.com/prj786/ewe-sync) ·
native on [[libewe]] since **0.19.0-beta** (a Tauri v2 + Svelte 5 app until 0.18;
`docs/SYNC-LIBEWE.md` in the repo tells the port) · **0.19.2-beta released 2026-12-14**
(ewe-sync#23, release run @@SYNC_RUN@@: ewe Browser retired from the Overview — its row and
switch, `Need::Browser` and its alert, `browser_status`, the Welcome back look at `ewe/browser/`
and "browser" in the Account pane's words are gone; `sync.browser` is no longer a key the window
may set; `folder_open` always uses `xdg-open`. Nothing of the person's is touched: `ewe/browser/`
on the server, `~/.config/ewe-browser/` and a `sync.browser` value stay. ewe Web has no account
sync yet; *Sync now* still writes `~/.local/state/ewe/sync-now` —
[[Every New Install Has ewe's Apps — ewe Browser retired]]) · **0.19.1-beta released 2026-12-14**
(ewe-sync#22, merge `75b50f2`, release run 49223405653: libewe `ddb04cb` + the
`clipboard_wayland` patch — one Wayland data device, so drops and the clipboard work on
Hyprland; nothing else changed) · RFC-006 (drafted under the
working name **Flock**)

**Your ewe account, in one place** — sign in once and everything follows:
settings and apps (the one file, `ewe.conf`), passwords (Safe)
and folders, on every computer you sign in to. The bar shows the state; the
window opens on the Overview ([[Sync — sign in once, everything follows]]).

**Division of labour:** Komble installs apps and records them in the one
file; ewe-settings edits the one file; **ewe-sync moves the one file and
your folders between your machines**. Nothing else in ewe has a sync button.

## The panes

| pane | what |
|---|---|
| Overview | (2026-10-31) everything the account keeps: settings & apps, browser, passwords, folders — state + this computer's switches (`sync.enabled`, `sync.browser`), one Sync now for everything; **Bring everything back** on a new computer (`restore_preview` reads the backup with `ewe-conf pull --out` first); the folders worth keeping on the first computer |
| Account | sign in to *your* Nextcloud (any provider, or your own server) through the server's own login page; who you are, storage; sign out; links to provider signup pages |
| Mail | any IMAP mailbox — add, change, remove, check unread. Password → keyring; only host/user/port reach `ewe.conf` |
| Google | the optional extra: where your own `oauth-client.json` goes, connect/disconnect, Gmail + Drive state. ewe ships no Google client |
| Settings & apps | (was "This machine"; route id `machine`) the one file: backup saved by which machine and when, last sync, auto-sync switch, Sync now / Back up / Restore |
| Machines | every machine that backed up to the account, with its ewe version and app count |
| Folders | every connected folder: ewe-sync's (open, sync now, pause on this computer, change, stop syncing), suggested user folders (one click), the Nextcloud app's (*Let ewe-sync take over*), the whole account (`~/Nextcloud`); a picker for the account's folders; conflicts resolved in place |

**The bar's sync glyph** (signed-out · offline · syncing · conflict · idle;
`qs ipc call sync state <state> <detail>`, public API — IpcHub.qml) is fed
from Rust since 2026-11-19: `crates/sync-core/src/bar.rs` (0.18: `src-tauri/src/bar.rs`) reads `ewe-cloud status`
and `ewe-conf sync-status` every 2 min, the folder runner reports every
change, Sync now / Bring everything back hold a busy guard. Until 0.16.2 the
page's Svelte store derived it and poked the shell, which is why
`ewe-sync --hidden` had to keep a WebKit page alive all session (~180 MB
idle). **The window exists only while it is on screen**: built on demand
(`tray.rs show_main`, not declared in tauri.conf.json), destroyed on close
with its web process terminated (`terminate_web_process` — WebKit would
otherwise cache the page-less process for 30 min), and the process stays
(`RunEvent::ExitRequested` → `prevent_exit`). Hidden it costs ~20 MB. A
deep link (`--pane`, `--add-folder`, the conflict notification) is stored
first and the page told to take it, so a window built for it opens on the
right pane (decision: [[Apps Are Not Resident]], ewe Sync 0.17.0-beta). No
tray icon since 0.13. **Since 0.19 (libewe)**: one cargo workspace —
`crates/sync-core` (the back end, no UI toolkit: the account, the one file,
the folder runner, the bar's state machine, `Service`) and `app/` (the
window); the resident process is 9 MB hidden and 21 MB with the window (0.18:
28 / 317 MB), a painted window in 131 ms (0.18: 481 ms); one folder runner per
user (`~/.local/state/ewe/ewe-sync.lock`, a second process only reads). The
window says "ewe Sync was updated — log out and back in" while the 0.18
process from before `pacman -Syu` still runs (it takes no lock; the guard
compares `/proc/<pid>/exe`'s file). Command line:
`--hidden`, `--pane <id>`, `--add-folder <path>` (both reach a running
app), `--status` (prints `sync-folders.json`), `--check`.

**The conflict banner** (This machine: *Restore… / Push anyway*) and the
bar's conflict state key on `sync-status`'s **`conflict`** (an older
ewe-conf: `!in_sync` with a remote). Until 2026-10-10 they keyed on
`error`, which `sync-status` never set to a conflict — a refused machine
had **no way out** in the UI ([[Sync Conflicts Are About Content]]). The
banner says "this computer" when `remote_is_this_machine`; *Sync now* on a
conflict jumps to This machine. dev-mock: `?mock=1&conflict=newer|mine|exists`.

## How it works — a thin UI over the ewe tools

```mermaid
flowchart LR
    SY["ewe-sync (libewe)"] -->|"argv, never a shell"| CLOUD["ewe-cloud<br/>Login Flow v2 · account facts · app password"]
    SY -->|"push / pull / sync-status<br/>+ sync.folders"| CONF["ewe-conf"]
    SY -->|"folder engines"| NCC["nextcloudcmd (two-way)<br/>rclone copy (one-way)"]
    SY -->|"keyring playbook"| AUTH["ewe-auth keyring-reset"]
    SY -->|"keep the shell card in step"| QS["qs ipc call cloud refresh"]
    SY -->|"sync-folders.json · sync-now"| BR["apps that sync by themselves<br/>(ewe Browser until 0.19.2)"]
    SY -->|"ewe-safe status / sync"| SF["Safe"]
```

Nothing needs root; there is no privileged helper. Storage layout and
conflict rules: [[Account and Sync]].

## What it cannot do

**Create accounts.** Nextcloud's user-creation API needs administrator
credentials, and a provider's signup form is theirs. ewe-sync links to
signup pages; you create the account in the browser and sign in here.

## Related

- [[Account and Sync]] · [[The One File]] · [[Sync and Backup Flow]] ·
  [[Auth Broker]] · [[Roadmap and Status]]

> **Build guard:** ewe-sync drives the ewe tools as argv — never through a
> shell; it needs no root; and it cannot (by design) create accounts. The
> whole division of labour: [[RFC-006 — ewe-sync App]]. Since 0.19 it is
> one cargo workspace on libewe: pin libewe by rev in `app/Cargo.toml` (both
> lines) and the root `[patch.crates-io] iced_tiny_skia`; a local
> `.cargo/config.toml` patch is for development only, never committed.
