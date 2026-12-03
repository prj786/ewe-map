---
tags:
  - ewe-map
  - decisions
title: An Archive Becomes an App — Toolbox stays yours
up: "[[Decision Index]]"
---

# An archive becomes an app — JetBrains Toolbox stays yours

**Decided 2026-12-03** (owner: "now i am downloading tar.gz file for
antigravity. so i was thinking what if we add right click option for make
a package. so this tar.gz file will become .eep and i can use it as normal
app", then, once the cost was laid out: "yes build it, also consider
jetbrains toolbox as other kind of app and create ability to make epp from
there too"; decision 86). **Released 2026-12-03** as eep 0.6.0-beta
(eep#8, merge `53bc2d1`) and ewe-apps 0.7.0-beta (ewe-apps#12, merge
`de53d2f`); `[ewe]` publish run 47124773455. Builds on decision
85 ([[Apps Live in Applications — libraries do not]]). Contract:
`eep/docs/CARD.md`, "Apps made from archives (eep 0.6)".

## What it does

`eep add <archive> [--program <path>]` makes a downloaded archive an app
like any other. Three ways in: ewe Files' right-click **Make an app**, the
command, or the archive dropped into `/Applications`. eep takes `.tar.gz`
`.tgz` `.tar.xz` `.txz` `.tar.zst` `.tzst` `.tar.bz2` `.tbz2` `.zip`.

1. eep unpacks it **as the person who asked** — never as root, nothing in
   it is started, a member that leaves the folder is refused.
2. It reads what the archive holds, in this order: an AppDir (`AppRun`),
   JetBrains Toolbox, a JetBrains IDE (`product-info.json`), an Electron
   app (`resources/app.asar`: name, version, window class, icon), an entry
   the archive ships, one program.
3. It checks the program's libraries (`DT_NEEDED`, read from the file)
   against the app's own folder and `ldconfig`. What is missing is answered
   with the Arch packages that hold it.
4. It writes an `AppRun`, a launcher entry and the icon, and hands the tree
   to the helper's `adopt`, like an unpacked AppImage: a root-owned folder
   in `/Applications`, its twin package, a password dialog.
5. The archive goes to the Trash.

The card says `source = "appimage"` and `archive = "<file name>"`; its
`sha256` and `size` are the archive's; `version` is the app's own.

## What eep answers

| answer | means | ewe Files |
|---|---|---|
| `{"ok":true,"id","name","version","card","bundle","archive","trashed","how"}` | it is an app | "<name> is in Applications", with Open |
| `{"ok":false,"error","name","choose":[…]}` | several programs, none clearly the app | "Which one starts <name>?", then `--program` |
| `{"ok":false,"error","name","missing":[…],"packages":[…]}` | libraries missing; `packages` bring them | the error, which names the packages |
| `{"ok":false,"error"}` | nothing in it starts, or it holds an installer (`install.sh`, `setup`, `.run`) | the error; the archive stays |

ewe Files shows **Make an app** only when `eep --version` is 0.6.0 or newer
(asked once per eep binary, 2 s at most).

## Updates

A newer archive of the same app (same id) replaces the app's folder. There
is no `url` and no `repo`, so `eep updates` never lists such an app. An app
with an updater of its own (Antigravity) can't write its sealed folder, so
its updater can't replace it: the newer archive is the way.

## JetBrains Toolbox stays yours

Toolbox installs the IDEs and updates itself in its own folder; sealed in
`/Applications` it could not. So eep keeps it **per user**, writable, with
no password: `~/.local/share/eep/appimage/jetbrains-toolbox/<key>/` (eep
0.4's per-user AppImage place). Its card is a FILE in `/Applications`
(`bundle:false`, `out` says where). Toolbox writes its own launcher entry
over eep's and an autostart entry on first start: eep never makes a found
app of an entry that starts a program inside eep's trees, and removing the
card takes those entries with it. A Toolbox already there another way (the
AUR's `jetbrains-toolbox`) is left alone.

**The IDEs Toolbox installs** are found apps (`source = "system"`) with
`from = "toolbox"` and the name and version Toolbox's own
`~/.local/share/JetBrains/Toolbox/state.json` gives: "RustRover", version
2026.2.4 (not the entry's "RustRover 2026.2.4"). A card found before is
renamed (the new file is written first). Toolbox installs, updates and
uninstalls them; the card's Trash hides one, as for every found app.

## Why

- Many apps come only as an archive: Antigravity, the JetBrains IDEs, Zed.
  Making them apps the AppImage way keeps one place for every app, and the
  same password, folder and Delete.
- Toolbox must update itself. A copy it cannot write would break it.

## Not doing

- Installers (`install.sh`, `setup`, `.run`) are refused, not run.
- No updates from the web for an archive app: no address is known.

> **Build guard:** never `ldd` a program from an archive — it can run the
> program. eep reads `DT_NEEDED` itself. *Breaks if violated:* making an
> app runs untrusted code.
>
> **Build guard:** an Electron tarball's own `version` file is Electron's,
> not the app's (Antigravity's says 44.9.1; the app is 2.37.0). eep reads
> `package.json` inside `resources/app.asar`. *Breaks if violated:* every
> Electron app gets Electron's version, and a newer archive looks older.

Verified 2026-12-03: 140 unit tests; `test/archives.sh` in
`test/sandbox.sh` with the real helper and pacman, 24 checks — made,
updated, removed, `choose`, a `../` program refused, photos and an
installer refused, a dropped archive, the real Antigravity tarball on a bare
system (21 libraries missing → 17 packages → installed → made), the real
Toolbox 3.10 tarball per user. **Not run:** a real polkit dialog, Toolbox
updating itself inside eep's tree.

## Related

- [[eep]] · [[ewe-apps]] · [[Apps Live in Applications — libraries do not]] · [[Every App Is a Card — eep finds what is installed]] · [[Troubleshooting Knowledge]]
