---
tags:
  - ewe-map
  - decisions
title: Shaun's Assistant — one gate before every action
up: "[[Decision Index]]"
---

# Shaun's Assistant — one gate before every action

**Decided 2026-12-12 (owner): "we have shaun and claude has app duet. cant
we really give the power of duet to shaun? … exactly same power"**, then
**"lets implement this add new toggler, assistent and give the same power
shaun. also i want to take care about security. so we need this thing
importantly."** Decision 94 in the [[Decision Index]]; amends a non-goal of
[[RFC-007 — ewe Companion]].

**Released 2026-12-12** (the owner: "release it, so i can test it"):
ewe-companion **0.4.0-beta** (ewe-companion#11, `docs/ASSISTANT.md` is the
design, the 12 security rules and the protocol) and `ewe.companion`
**0.8.0** (ewe-plugin-companion#10) in **ewe 0.56.0-beta** (ewe#116). Under
RFC-016 the Assistant lives in the daemon; ewe-shell's Shaun plugin draws
the same `state.assistant` and card when it comes. Status in [[Roadmap — ewe-companion]]
(P2.13).

**Amended 2026-12-13 (decision 98, ewe-companion 0.5.0-beta in ewe 0.57.0-beta):**
rule 3's "no shell, no files" became **no shell of its own**: the Assistant runs
commands only through Shaun's `mcp__shaun__run` — an exact read allowlist inside
bubblewrap runs at once, everything else is a card (Allow once / Deny, never Always),
and a setup check after an ewe update runs with no connectors at all. See
[[Shaun's Setup Ideas and Terminal — reads in a sandbox, the rest a card]].

## What it is

Claude Duet (Anthropic, out of preview 2026-12-10) is a proactive agent on
Anthropic's cloud computer: a morning brief, check-ins, routines, tasks,
approval cards. Shaun's **Assistant** gives the same powers through the
user's **own Claude Code** and their **own claude.ai connectors** (Claude
Code loads them under the user's login: Gmail, Google Calendar, Slack,
Drive …). It cannot be Duet itself: Duet has no API, its memory and
payments stay Anthropic's, and a computer that is off runs nothing.

- **The toggle:** a star in Shaun's quick actions, "assistant on/off" in
  the chat, `ewe-companion assistant on|off`. Off by default, **per
  machine** (the store, not `ewe.conf`: two machines would brief twice, and
  each login has its own connectors).
- Brief (08:00, caught up within 6 h of waking), check-ins (every 3 h
  until 20:00, silent when nothing is time-sensitive), routines in words,
  background tasks, suggestions with Do it, Opus by default.

## The security model (why it is safe to turn on)

1. **One gate sees every action.** Claude Code runs with
   `--permission-prompt-tool mcp__shaun__approve` (Shaun's MCP server,
   `ewe-companion mcp`): every tool call, reads included, asks the daemon
   first. Checked against the real Claude Code 2.1.319 and the owner's
   connectors before a line was written.
2. **Default deny:** a read of a connector the user switched on runs; a
   write is a card; everything else (shell, files, other MCP servers,
   switched-off connectors, unknown tools) is refused. An unknown verb
   counts as one that sends.
3. **Least privilege:** `--tools WebSearch,WebFetch` (no shell, no file
   tools), an empty private working directory, `--setting-sources ""`
   (none of the user's plugins, hooks or `bypassPermissions`),
   `--disallowedTools` for the connectors that are off; only Gmail,
   Google Calendar and Slack start on.
4. **Reads inform, actions need a click:** a brief or a check-in may only
   read and suggest (RFC-007's "watchers inform; they never act" kept for
   what runs by itself); a task or a routine acts only through a card that
   shows exactly what goes out. Sending, sharing, inviting, deleting:
   always asked, never "always"; only private writes (a draft, a label)
   offer Always allow, listed to take back.
5. Mail and pages are data (the system prompt says so; the gate does not
   rely on it). Web pages are asked every time with the full address (a
   URL can carry data out). Codes and card numbers in what a run found are
   dots; notifications carry no content; the gate's log keeps tool and
   decision, never input; nothing synced; no transcript kept.
6. **Only the user controls it:** none of it is in the command catalog, so
   the chat's model cannot turn it on, add a routine or start a task; the
   gate's verbs need a live run's one-time token. Off is a kill switch.
7. Budgets: 40 turns, a time limit per kind, 24 runs a day, one scheduled
   run at a time, scheduled runs wait at 90 % of the weekly plan, a card
   waits 30 minutes then counts as Deny.

## Rejected for now

- **A browser it drives** (Duet's cloud browser): a logged-in browser
  steered by a model is the widest door for injected instructions. Web
  search and asked-for page reads instead; revisit with an isolated
  profile and the same gate.
- **Payments**: never.
- **"Always" for sending**: never; Duet allows standing rules, Shaun does
  not.

## Related

- [[RFC-007 — ewe Companion]] · [[Roadmap — ewe-companion]] ·
  [[Shaun 0.3 — faster and wiser]] · [[Security Posture]] ·
  [[Contracts and Public API]]
