---
tags:
  - ewe-map
  - decisions
title: Safe's Window Is a libewe App — the prompts fail closed
up: "[[Decision Index]]"
---

# Safe's window is a libewe app — the prompts fail closed (99)

**Decided 2026-12-13** (owner: "fix the hostname bug and start on Safe"); **released 2026-12-14
as Safe 0.6.0-beta** (owner: "release everything that's missing, I will test it on my laptop";
ewe-safe#28, merge `2062ebb`, tag `v0.6.0-beta`, release run 49233132777). The fifth app on
[[libewe]], after ewe Files ([[ewe Files Is a libewe App — drawn in software]], 93), ewe Sync,
Komble and ewe Settings ([[ewe Settings Is a libewe App — one writer, the shell's display file]],
95). The plan, the contract inventory, the parity shots, the security review and every
measurement are in `ewe-safe/docs/SAFE-LIBEWE.md`. The last commit with the Tauri window is the
tag `tauri-final` (`e42ed22`).

- **Only the window moves.** `ewe-safed`, the `ewe-safe` CLI, the store, the protocol
  (`docs/PROTOCOL.md`, public API), the units and the plugins do not change. The window is its
  own Cargo project, `window/` (its own lock, outside the daemon's workspace, so building the
  daemon never needs a UI toolkit). It asks the daemon for everything through `safe-client`,
  off the UI thread.
- **Same contracts.** Binary `ewe-safe-app`. `--show <id>`, `--new`, `--import` and `--ssh` go to
  the running window. The compact prompts `--unlock`, `--confirm --reason TEXT` and `--approve`
  are their own processes, app id `ewe-safe-unlock` (`hyprland.lua` floats it at 560×200), and
  **the exit code is the answer**. The main window's app id is **`ewe-safe`** (0.5.x's window
  class and the desktop entry's `StartupWMClass`), not the binary's name — the one exception to
  libewe's "app id = binary". It also names the bus `org.ewe.ewe_safe` and the state folder.
- **The prompts fail closed** (0.5.4 started it, [[Troubleshooting Knowledge]] → "A closed SSH
  approve prompt allowed the key"): exit 0 only for an explicit yes. `--approve`'s Allow also
  prints `allow` on stdout, and the daemon wants both. Esc, Deny, the 60 s, a close by the
  compositor, an error or a panic (`panic = "abort"`) → exit 1, nothing printed. Allow takes a
  press only 500 ms after the question shows. Names that come from outside
  (`EWE_SAFE_APPROVE_*`, `--reason`) are cleaned: one line, no control or direction characters,
  at most 64 characters.
- **The prompts read only what they show:** `--unlock` and `--confirm` ask the daemon for
  `status` only, `--approve` for nothing. The unlock field has the focus in its first frame —
  it is on the path of every fill and every `git push`.
- **Secrets are safer, never looser.** In the window a secret is a `Secret` (zeroed when
  dropped, never printed). A typed one moves into its one request and is wiped once sent. A
  shown value cannot be selected: it leaves the window only through the daemon's `copy`.
  **Edit loads its secrets masked** (lead): a login's password and a card's number, code and PIN
  come with one `reveal` each into fields shown as dots, with an eye; they are hidden again on
  Save, Cancel, a lock and another item.
- **The Emergency Kit prints as a PDF** through the portal's Print (there is no web page to
  print any more).
- **A panic's journal tag is `ewe-safe`** (`journalctl -t ewe-safe -p crit`; 0.5.x used
  `-t ewe-safe-app`). A prompt's panic is under `ewe-safe-unlock`. libewe names the tag after
  the app id.
- **After the update, once:** `systemctl --user daemon-reload && systemctl --user restart
  ewe-safe.socket` (this locks the safe).

**Measured** (release build, headless cage, a stand-in daemon, against the installed 0.5.3, a
quiet box): the main window's first frame **153 ms vs 569**; PSS **19.7 MB vs 207** (one process
instead of four); `--unlock`: typed keys land in the field in 182 ms vs 619. On a busy box (phase
3): 364 vs 1011 ms, 20.3 vs 282.5 MB. Binary 16.5 MB stripped, no WebKit or GTK.

**Review:** a read-only security review (Fable) — nothing failed open, no secret leaked; its
seven findings (the approve prompt's names, Edit's late reveal, Allow live from the first frame
…) fixed, each with a test.

**Not done:** the pass on a throwaway VM with the real daemon (the owner tests on their laptop);
the Emergency Kit on a real printer.

## Related

- [[ewe-safe]] · [[Roadmap — ewe-safe]] · [[RFC-008 — ewe Safe]] · [[libewe]] ·
  [[libewe — ewe's own toolkit on iced]] · [[Troubleshooting Knowledge]]
