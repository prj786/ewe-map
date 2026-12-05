---
tags:
  - ewe-map
  - decisions
title: Full Monitor Rules — never a dark desk
up: "[[Decision Index]]"
---

# Every monitor rule says everything; the desk is never dark across a sleep (89)

**Decided 2026-12-05** (owner: "screen stays black if external display and i
opened laptop", "hyprland crash screen sometimes after turn laptop on"),
amending [[Quiet Lid — touch only a disabled panel]].

**What broke.** Hyprland 0.57's `hl.monitor()` **merges** into the rule it
already holds for an output (`hlMonitor()` copies the existing rule, then
sets only the keys given). `HyprMon.luaArgs()` left `disabled` out of an
enabled spec, so the saved layout — `Lid._open`, the re-assert, *Reset
displays* — never relit a panel the lid had blanked: it stayed
`disabled = true`. Only the preferred/auto fallback, which says
`disabled = false`, ever brought it back, and it ran only when the monitor
set's key missed (with Hyprland's `FALLBACK` output in the list). Waking
into **no display at all** (panel blanked, dock unplugged while asleep) left
the lock with nowhere to draw: Hyprland paints `lockdead.png` — "the
lockscreen app died" — on any output without a lock surface once the lock
is older than `misc:lockdead_screen_delay`, which counts from the lock's
creation. That picture was the "crash screen"; no Hyprland crash happened.

**The decision.**
- An enabled spec's statement says **`disabled = false`, `transform` and
  `mirror`** (`""` ends a mirror — verified in the nest). Never rely on a
  key's old value.
- Hyprland's **`FALLBACK`** output is no display: not in the set's key, not
  an external (`Lid.docked`), never saved (`HyprMon.isPlaceholder`).
- **Never a dark desk:** before a sleep, a blanked built-in panel is lit
  (Logind `holdSleep()`/`releaseSleep()`; `sleepReady()` now waits for the
  end of the event-loop turn and the last hold), and 1.5 s after the last
  external goes; a wake with the lid open lights it (`Lid.reopenIfDark`,
  Resume step 3); after an open the shell looks again 1.2 s later and
  forces preferred/auto with an error in the journal.
- A shell started while logind's **LockedHint** is true takes the lock back
  (`Lock.qml`), and `misc.allow_session_lock_restore = true` lets it.

> **Build guard:** an `hl.monitor` statement for an enabled output carries
> `disabled = false`; anything that decides from the monitor list ignores
> `FALLBACK`; nothing sleeps with every output dark. *Breaks if violated:*
> the panel stays black after opening a docked laptop, and the wake shows
> "the lockscreen app died". Test: `tests/ewe-lid-nest-test.sh` (13
> checks; 11 fail on 0.54).

## Related

- [[Decision Index]] · [[Quiet Lid — touch only a disabled panel]] ·
  [[Shell Singletons]] · [[Troubleshooting Knowledge]]
