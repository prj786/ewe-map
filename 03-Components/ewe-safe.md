---
tags:
  - ewe-map
  - component
title: ewe-safe
up: "[[Home]]"
---

# ewe-safe — Safe, the password manager

`~/Projects/ewe/ewe-safe` · [github.com/prj786/ewe-safe](https://github.com/prj786/ewe-safe) ·
Rust workspace (keepass-rs, vendored with one fix) · the window native on [[libewe]] since
**0.6.0-beta** (2026-12-14; Tauri v2 + Svelte 5 before — the tag `tauri-final`) ·
[[RFC-008 — ewe Safe]] · **0.7.0-beta released 2026-12-29** (sign in with, smooth scrolling,
below); 0.6.0-beta 2026-12-14 (the window on libewe, decision 99, below); 0.5.4-beta 2026-12-13 (a closed approve prompt is Deny); 0.4.0-beta 2026-11-01 (Safe is
the SSH gate, `docs/GATE.md`); 0.3.0-beta 2026-10-18; 0.2.0-beta and 0.1.0-beta 2026-10-15 ·
**on every new install since ISO 0.19.0-beta** (decision 104 — the installer's pacman run, not
an `ewe` dependency; before it the app came only with the ewe Safe plugin; an older machine:
`sudo pacman -S ewe-safe`; the desktop plugin stays opt-in: [[Safe Plugin]]) — every
version in [[Version Ledger]], the plan in [[Roadmap — ewe-safe]].

One KDBX 4 file in a **place** you pick, held unlocked by a small daemon,
filled into any app with `Super+P` through the [[Passwords Plugin]]
(provider `ewe`). KeePassXC and the phone apps open the same file.

## The parts

```mermaid
flowchart LR
    PICK["Super+P picker<br/>ewe-pass provider ewe"] -->|"argv: ewe-safe match / reveal --json"| CLI["ewe-safe (CLI)"]
    CLI -->|"NDJSON v1, ewe-safe.sock 0600"| D["ewe-safed"]
    D --> CORE["safe_core<br/>KDBX, guard, merge"]
    D --> STORE["safe_store<br/>places + Syncer"]
    STORE --> LOCAL["this computer"]
    STORE -->|"ewe-cloud token --json"| NC["your Nextcloud<br/>ewe/safe/passwords.kdbx"]
    D -->|"LockedHint, PrepareForSleep"| LOGIND["logind"]
    D -->|"ewe-conf get/set safe.*"| CONF["ewe.conf [safe]"]
    SSH["ssh / git"] -->|"ssh-agent protocol, ewe-safe-ssh.sock"| D
    BR["ewe browser"] -->|"passkey-*, match"| D
```

| crate | what |
|---|---|
| `core` (`safe_core`) | open/create/save a KDBX file with a verified atomic write; the item model (Login, Note); the **write guard** (anything keepass-rs would drop → read-only); search; generator; TOTP; **Safe's own merge** |
| `store` (`safe_store`) | places (`local`, `nextcloud`/WebDAV) with their conflict guard; the `Syncer`: cache, 20 backups, `sync.json`, stale → fetch, merge, verify, retry, pending offline, rollback warning |
| `daemon` (`ewe-safed`) | socket-activated user service; holds the key only while unlocked; opens once per power-on and locks on `lock`, logout and power-off (screen lock, sleep and idle are switches, off by default — decision 51); syncs on change, unlock, nudge, every 5 min |
| `cli` (`ewe-safe`) | the JSON verbs of `docs/PROTOCOL.md` v1 |
| `login` (`safe_login`, 0.3.0) | this computer's session key W under Argon2id(login password) (`login.key`), blobs under W (`master.wrap`, `keyring.safe`); XChaCha20-Poly1305 |
| `secrets` (`safe_secrets`, 0.3.0) | a Secret Service client (`keyring repair`, `status`, `list`, `import`, the carrier that keeps W in gnome-keyring's `login`) and Safe's own Secret Service server (built, parked: `adopt` refuses until the login module ships) |

The contract is `ewe-safe/docs/PROTOCOL.md` (verbs, shapes, error codes,
socket, events); the format and merge rules are `docs/FORMAT.md`; the
places and sync engine are `docs/PLACES.md`.

The window is `ewe-safe-app` (a libewe app since 0.6.0-beta — below; Tauri v2 + Svelte 5
before; single instance, app id `ewe-safe`; `--unlock`, `--confirm --reason`, `--approve` = the
compact prompts, app id `ewe-safe-unlock`, floated by `hyprland.lua`, the exit code the answer;
`--show <id>`, `--new`, `--import`, `--ssh`). `ewe-safe unlock --ask`
opens it (the kitty prompt only when the window isn't installed). Import
from 1Password: `.1pux`, CSV, or live through `op` (`docs/IMPORT.md`).

## Sign in with, smooth scrolling (0.7.0-beta, released 2026-12-29)

ewe-safe#29 (merge `3ee1d91`, tag `v0.7.0-beta`, release run 52486315539), decision 106
([[Safe Is ewe Web's Account Manager]]).

- **A login can go through another account**: `sign_in_with` in the file, the protocol and the
  CLI (`--sign-in-with`), a choice in the editor, a line in the list and the detail. The window's
  daemon link has an allow-list of item keys (`window/src/back/mod.rs`, `ITEM_KEYS`): **a new
  field that is not in it is dropped without a word**.
- **Scrolling**: 97–119 ms a frame became 5.4–5.6 (median, 2880×1800 at 1.8, 190 to 5000 items);
  the fix is libewe's (`2f9da52`).
- **After the update, once**: `systemctl --user daemon-reload && systemctl --user restart
  ewe-safe.socket` (this locks the safe).

## The window on libewe (0.6.0-beta, released 2026-12-14)

[[Safe's Window Is a libewe App — the prompts fail closed]] (decision 99). ewe-safe#28 (merge
`2062ebb`, tag `v0.6.0-beta`, release run 49233132777); the plan and every number:
`docs/SAFE-LIBEWE.md`. The last commit with the Tauri window: `tauri-final` (`e42ed22`).

- **Only the window moved:** `window/` is its own Cargo project (libewe at `ddb04cb`, own lock);
  the daemon, the CLI, the store and the protocol are unchanged. It asks the daemon for
  everything through `safe-client`, off the UI thread.
- **Same contracts:** `/usr/bin/ewe-safe-app`, every flag, the app ids `ewe-safe` (window; bus
  `org.ewe.ewe_safe`) and `ewe-safe-unlock` (prompts), the `[safe]` keys. Callers changed
  nothing (the CLI's `unlock --ask`, the agent's `--approve`, the plugins, ewe Web, ewe Sync).
- **Safer:** the prompts fail closed — exit 0 only for an explicit yes, `--approve`'s Allow also
  prints `allow` and is armed after 500 ms, outside names cleaned; the prompts read only
  `status`; secrets are zeroed `Secret`s that leave only through the daemon's `copy`; **Edit
  shows a login's password and a card's number, code and PIN masked, with an eye**.
- **The Emergency Kit** prints as a one-page PDF through the portal's Print.
- **Measured** (vs 0.5.3, release, headless): first frame 153 vs 569 ms; PSS 19.7 vs 207 MB;
  `--unlock` takes typed keys in 182 vs 619 ms. One process, no WebKit or GTK.
- **Package:** depends `wayland libxkbcommon wl-clipboard` (no `webkit2gtk-4.1`, `gtk3`);
  makedepends `rust cargo git`; the window is always built `--release` (`panic = "abort"`: a
  panic never unwinds past a prompt's answer).
- **After the update, once:** `systemctl --user daemon-reload && systemctl --user restart
  ewe-safe.socket` (this locks the safe). A window's panic is in `journalctl -t ewe-safe -p crit`
  (0.5.x: `-t ewe-safe-app`), a prompt's in `-t ewe-safe-unlock`.
- **Open:** a throwaway-VM pass with the real daemon (the owner tests on their laptop instead);
  the Emergency Kit on a real printer; libewe asks (a zeroizing secure field, print to PDF, an
  app exit code in the runtime — `docs/SAFE-LIBEWE.md` → "libewe asks").

## New in 0.2.0-beta (released 2026-10-15)

The owner's "a real safe" ([[RFC-008 — ewe Safe]] → Amendment 2026-10-15;
contract `docs/TRIO.md`). The four PRs landed together through ewe-safe#14
(`integrate/trio`); bump #15, tag `v0.2.0-beta` on `a3fcc5e` (after #16, a test-race fix, and #17, openssh for the package check; the tag moved twice, before any package was made), package
`ewe-safe-0.2.0beta-1`; published to `[ewe]` on 2026-10-15. After the
upgrade: `systemctl --user daemon-reload && systemctl --user restart
ewe-safe.socket` (the socket unit gained the agent's socket; this locks the
safe).

| what | PR | in short |
|---|---|---|
| a CLI like `op` | ewe-safe#10 | `read "safe://Personal/GitHub/password"`, `run --env-file .env -- cmd`, `inject -i tpl -o out` (0600), `git-credential` (strict host match; asks before saving; never deletes). Socket verb `resolve`; error `ambiguous` |
| passkeys | ewe-safe#11 | KeePassXC's `KPEX_PASSKEY_*` fields + tag `Passkey`; ES256, EdDSA; socket verbs `passkey-list/create/get` for ewe browser; `ewe-safe passkey list`, `edit --remove-passkey`; summary `passkey`; errors `excluded`, `unsupported`; the window shows a passkey row |
| the window's edit fix | ewe-safe#12 | 0.1.0-beta threw `ReferenceError` on every save of an edited login; after Add it selected the request id instead of `item_id`. Fixed in 0.2.0-beta |
| SSH keys + agent | ewe-safe#13, ewe#59 | kind `ssh-key` (KeeAgent format); `ewe-safe ssh add/new/list/adopt/enable/disable/status`; the agent on `ewe-safe-ssh.sock`, lists keys while locked from `ssh-public.json`, asks per program (`ssh_confirm`); 1Password's SSH Keys now import as keys, `ssh adopt` converts the notes an earlier import made |

`ewe-safe ssh enable` writes `~/.config/environment.d/90-ewe-safe-ssh.conf`;
an `IdentityAgent` line in `~/.ssh/config` (1Password's, on the owner's
machine) still wins over `SSH_AUTH_SOCK` — put the line `enable` prints there.

## New in 0.3.0-beta (released 2026-10-18)

The owner's "unlock with my sudo password, no keyring prompt, cards and
addresses" ([[RFC-008 — ewe Safe]] → Amendment 2026-10-18; contract
`docs/SYSTEM.md`). ewe-safe#18 (`integrate/system`: `feat/system-base`,
`feat/login`, `feat/cards`, `feat/keyring`), tag `v0.3.0-beta`, package
`ewe-safe-0.3.0beta-1`; with ewe 0.31.0-beta (ewe#64) and ewe browser
0.5.0-beta.

| what | in short |
|---|---|
| login unlock | `ewe-safe login enable|disable|status`, `unlock --login`; Settings → Security; five tries then the master password; Safe opens at login (W carried in gnome-keyring's `login`, `[safe] unlock_at_login`) |
| `confirm` | the login or master password, good for 5 minutes; the Confirm window (`ewe-safe-app --confirm --reason …`) |
| the keyring | `ewe-safe keyring status|repair|list|import --dry-run`; Settings → Keyring with "Fix the keyring password prompt"; `adopt`/`release` need the parked login module |
| cards and addresses | kinds `card`/`address`; `add`/`edit` objects and flags (`--card-stdin`), `reveal --field number|security_code|pin`, socket `fields` behind the confirm (`confirm-needed`, `[safe] confirm_cards`), `convert --from-1password`; 1Password's Credit Card and Identity import as cards and addresses; the window's Cards and Addresses |

## What 0.3.0-beta cannot do yet

No greeter handoff of its own (the PAM module is parked) and so no Safe as
the keyring; no fingerprint unlock; places other than this computer and
Nextcloud say "Coming soon"; no export; not in Komble's lists yet. Not yet
tried for real: the repair on the owner's machine (gnome-keyring's own
window), a card fill on a real shop, a passkey on a real site, `git push`
through the agent.

## Related

- [[RFC-008 — ewe Safe]] · [[Roadmap — ewe-safe]] · [[Passwords Plugin]] ·
  [[Account and Sync]] · [[Storage Map]]

> **Build guard:** PROTOCOL.md is public API (rule 4) — add fields, never
> rename; the master password never enters the shell; tests run only in XDG
> sandboxes against the mock WebDAV server, never the live account, the live
> safe, `~/.ssh` or a live browser profile. Passkeys and SSH keys keep
> KeePassXC's formats (checked against its source; the passkey fixture is
> KeePassXC-made, an SSH one is still to add); Safe never trusts an origin a
> page sent; `ssh_confirm` is not a security boundary. A prompt's exit code is
> its answer: every path but the explicit yes exits non-zero, and the agent also wants `allow`
> on stdout (0.5.4). The window (libewe, 0.6) never puts a secret on the clipboard itself and
> keeps secrets in `Secret`s only.
