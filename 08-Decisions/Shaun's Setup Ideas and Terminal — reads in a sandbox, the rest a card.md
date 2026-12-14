---
tags:
  - ewe-map
  - decisions
title: Shaun's Setup Ideas and Terminal — reads in a sandbox, the rest a card
up: "[[Decision Index]]"
---

# Shaun's setup ideas and terminal — reads in a sandbox, the rest a card (98)

**Decided 2026-12-13** (owner, in the gaming wave: Shaun should **suggest what to set
up after an install and after every update**, and should **run and watch terminal
commands**). **Released 2026-12-13** as ewe-companion **0.5.0-beta** and the island
`ewe.companion` **0.9.0** in ewe 0.57.0-beta. Amends
[[Shaun's Assistant — one gate before every action]] (decision 94): "no shell, no
files" becomes "no shell **of its own**, and every command through one tool whose
decision lives in the daemon". The whole contract is `ewe-companion/docs/ASSISTANT.md`
(rules 13 and 14) and `docs/PROTOCOL.md` (`state.advice`, `state.jobs`, the `advice`
and `job` messages, `assistant.run` / `assistant.job`).

## What you can do — Shaun's setup ideas

- **14 local rules** (`companion_core::advisor`), no AI needed: `game-level-quiet`,
  `game-fps-cap`, `game-fullscreen`, `game-auto`, `power-limits`, `mangohud`,
  `ntsync`, `charge-limit`, `display-refresh:<connector>`, `disk-full`, `updates`,
  `firmware`, `safe-setup`, `sync-setup`. Facts come from `ewe-game status`,
  `ewe-power status`, `ewe-conf get`, `hyprctl -j monitors`, `/sys`, fwupd, Safe and ewe
  Sync — each optional, each with a time budget.
- **When:** two minutes after the daemon first runs with an ewe version it has not
  looked at (`$EWE_HOME/VERSION` against `advised_version` in companion.db) — so after
  an install and after every update — and on demand ("what can I do", "check my
  setup", the list button, `qs ipc call ewe.companion advice`, `ewe-companion advice
  check`). The notification says only a count ("Shaun has 4 ideas for this computer").
- **Each idea:** one sentence about this machine and **Do it** · **Not now** · **Don't
  suggest again** (kept per id). Do it is one of four things: an `ewe-conf set` of a key
  in `ADVICE_KEYS` (only `desktop.game.level|fps_cap|fullscreen|auto`) with Undo; an ewe
  Settings page; a command shown first with **Run** (e.g. `ewe-power set auto`, Undo
  `ewe-power set off`); or one catalog read/opener (`ADVICE_CALLS`). The model's
  catalog can never reach an idea.
- **With the Assistant on**, an update also starts a run of kind **`setup`**: read-only,
  5 minutes, **no connectors at all** (the gate refuses every connector tool and the run
  starts with all of them taken away), not at 90 % of the plan's week. It may say
  Shaun's ideas better (title and words only; the action stays Shaun's, the idea is
  marked `reworded` and starred) or add its own (a command or a page, only ever run
  from your click).

## Commands Shaun watches

- A proposal's **Run** that has not ended in 8 s carries on as a **job**: its last
  lines, its time, **Stop**, a 30-minute cap, a notification with no content when it
  ends, and Shaun's words about how it went (a failure explained by the model with the
  output marked untrusted).
- **In terminal is watched:** kitty runs the command through `script -qfec … -O log -I
  in`, with sudo's prompt fixed (`SUDO_PROMPT`, any language). Every line typed — at a
  password prompt or ahead of it — is taken out of the output before anything reads it;
  the input log and the raw log are deleted when it ends. Cleaned output lives in the
  runtime dir (tmpfs, 0700) for three hours — never in companion.db, never in a log.

## The Assistant's terminal — the security model

1. **Refused everywhere, before the tool runs:** `shell::assess`'s refused list;
   Shaun's own switches; other agents (`claude`, `codex`, `opencode` …); anything that
   names keys, keyrings, password stores, shell histories, cloud or agent credentials
   or browser data (`~/.ssh`, `*_history`, `~/.claude/`, `~/.aws/`, `.netrc`,
   `/etc/shadow`, a path ending in `/environ` …).
2. **A read runs at once only from an exact allowlist** (`core/inspect.rs`): parsed to
   argv, never a shell; flags parsed like getopt (a long option takes a value only
   after `=`); each program with its own argument rules, read in its source (ewe's
   tools as exact pairs: `ewe-game status`, `ewe-power status`, `ewe-bt status`,
   `ewe-conf get|path` — never by prefix); every file operand checked by its name and
   again where it really points; a relative path is never a read.
3. **Every allowed read runs in bubblewrap:** a read-only root, no network, no IPC, its
   own pid namespace (except `systemctl --user`), a clean environment, an **empty tmpfs
   home** with only a few settings folders bound back read-only, `/tmp`, removable
   disks, other homes and Shaun's runtime folder hidden, an empty working folder. A
   parsing slip still cannot read a key, write or reach the network. No working `bwrap`
   → reads become cards.
4. **Everything else is a card** with the exact command, the folder it runs in
   (resolved first — missing or relative is an error, never home), the Assistant's
   reason and the risk: **Allow once** or **Deny**, **never Always**; `sudo` gets only
   **Open in terminal**. A command that can reach the network never runs unasked.
5. **Briefs, check-ins and setup runs only read:** any other command becomes a
   suggestion with **Run** (counted in the run's five); one carrying a token or
   password is refused.
6. **Output to the model** is the last 8 KB, cleaned (`core/redact.rs`) and marked as
   data; commands shown to a model are cleaned too.
7. **Budgets:** 20 commands a run; 30 s a read, 10 minutes an allowed command, 30
   minutes a watched terminal. **A run's end hands its commands to you** (a `sudo
   pacman -Syu` never stops mid-way because the model ended its turn); only Off, Pause
   or Stop end them. The log keeps the tool, kind and decision, never the command or
   its output.

**Reviewed:** independent security reviews (2026-12-13) found twelve problems, each
fixed with a regression test — `grep --color` reading a home file (Claude Code's OAuth
tokens reached the model), `ewe-* status` by prefix (`ewe-setup` redeploys), the
card's folder falling back to home, environments leaking through `systemctl` and
`journalctl`, setup runs that could read mail, redaction gaps, typed-ahead passwords,
a run's end killing an allowed command.

> **Build guard:** never allow a tool by prefix. *Breaks if violated:* `ewe-setup
> status` (it ignores its arguments) redeploys the desktop from a "read".

> **Build guard:** an agent's read never runs in `$HOME` and never takes a relative
> path. *Breaks if violated:* `.zsh_history` or `.claude/.credentials.json` is one
> argument away from the model.

> **Build guard:** never test a password prompt with the real `sudo`. *Breaks if
> violated:* faillock counts every made-up password; three in 15 minutes lock sudo for
> 10.

## Not taken

"Always allow" for a command; a shell or Bash tool of the Assistant's own; a command
from an idea that runs without a click; ideas synced between machines (they are per
machine, in companion.db).

## Related

- [[Shaun's Assistant — one gate before every action]] · [[RFC-007 — ewe Companion]] ·
  [[Roadmap — ewe-companion]] · [[Security Posture]] · [[Contracts and Public API]] ·
  [[Games Behave Like Games]] · [[Quiet Laptop Power — the sustained limit follows the profile]]
