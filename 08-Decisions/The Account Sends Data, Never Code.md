---
tags:
  - ewe-map
  - decisions
title: The Account Sends Data, Never Code
up: "[[Decision Index]]"
---

# The account sends data, never code (111)

**Decided 2026-12-31** (owner: "because we have sync and one file rule, maybe we have security issues
on ewe side. work on it detect and fix"). **Released 2027-01-01** in ewe 0.61.0-beta (ewe#128),
Sync 0.21.0-beta (ewe-sync#26) and Settings 0.32.0-beta (ewe-settings#41), on libewe `ebc2c5f`.

## The finding

`ewe.conf` syncs, and ewe turns it into files that programs run: Lua for Hyprland, an ssh config, a
list of commands at sign-in, folders to copy. So whoever could write the account's copy (a stolen app
password, a shared or badly run server) could run code on every computer signed in to it. All of
these worked before:

| in the account's file | on your computer |
|---|---|
| a number, colour, curve or name with Lua in it | Hyprland ran it |
| an ssh host with a line break in it | an option of the attacker's own, a command included |
| a start-up app or a custom shortcut | ran at the next sign-in, without a word |
| a synced folder `~/.ssh`, or `~/.config/autostart` | keys uploaded, a start-up entry downloaded |
| a synced folder called `:sftp,ssh="…":` | rclone ran the program it named |
| Shaun's server address | your questions and your API key went there |

## The rule

**Writing the account's copy must never be enough to run something, or to read your files, here.**

1. **Every generator checks what it writes.** Numbers are finite, colours six hex digits, curves and
   styles come from a list, a string cannot leave its quotes or its line. The same in `bin/ewe-conf`,
   its Rust twin in [[libewe]], `HyprMon.qml` and Settings.
2. **A command from another computer is held.** It stays in the document and is off here until
   somebody at this computer says yes: Settings → Startup apps, or `ewe-conf allow`. One
   notification says so. Not held: what was here before, what you add here, and the plain start of an
   app that is installed here, so ordinary use never meets it.
3. **A folder that matters waits too**: a hidden one, `~/bin`, anything outside home, a link to one of
   those. Ordinary folders start by themselves, which is what [[ewe-sync]] is for.
4. **What decides where secrets go never comes from the account:** Shaun's address, the ssh options
   that weaken the host check or run a command.
5. **The account's password goes to the account's server only.** A redirect or a calendar address on
   another server is refused.
6. **Text is text.** Qt reads anything that looks like HTML as HTML and fetches its pictures; window
   titles, songs, messages, file and package names are `Text.PlainText` everywhere in the shell.

The yes is per computer (`~/.local/state/ewe/commands-allowed.json`; for folders in
`ewe-sync.json`) and for the exact command or path: a changed one is asked about again.

## What it does not cover

- An ordinary folder pair from the account still syncs without asking, `~/Desktop` and
  `~/Applications` included: a launcher can arrive there, and it needs your click.
- Programs that already run as you can do what you can. This is about the account, not about malware.
- `nmcli` still gets Wi-Fi and VPN passwords as arguments, which other users of the same computer can
  read while it runs. Known, not fixed: it needs a test on real hardware first.

> **Build guard:** a new key in `ewe.conf` that ends up in Lua, a shell line, an ssh option, a path or
> a URL gets a hostile case in `ewe/tests/ewe-conf-untrusted-test.sh` and the same check in the Rust
> twin. *Breaks if violated:* the account becomes a remote shell again.

> **Build guard:** a page that writes `apps.startup` back passes the `held` mark along untouched.
> Marked and still off is no answer; marked and on is the yes. *Breaks if violated:* saving the page
> allows a command nobody looked at.

## Related

- [[Security Posture]] · [[The One File]] · [[Account and Sync]] · [[Sync — sign in once, everything follows]] ·
  [[ewe.conf v2 — one file, every setting, synced like a Mac]] · [[Contracts and Public API]]
