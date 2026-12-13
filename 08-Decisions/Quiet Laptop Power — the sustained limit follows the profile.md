---
tags:
  - ewe-map
  - decisions
title: Quiet Laptop Power — the sustained limit follows the profile
up: "[[Decision Index]]"
---

# Quiet laptop power — the sustained limit follows the power profile (97)

**Decided 2026-12-13** (owner: the laptop is loud in every mode — "make ewe best
gaming … like cachy", then "new release … not for just me"; and, for who gets it:
**on by default for new installs only**). **Released 2026-12-13 in ewe 0.57.0-beta**
with ewe Settings 0.29.0-beta (Power → Performance → **Quiet power limits**). The
design, the thermald study and the owner's test are `ewe/docs/POWER-LIMITS.md`; the
tool is `ewe/bin/ewe-power`, the root half `ewe/system/power/`.

## Why

Measured on the owner's ASUS Zenbook S 14 (Core Ultra 7 258V, Lunar Lake): the
firmware's sustained limit **PL1 is 37 W** (PL2 40 W) in Quiet, Balanced *and*
Performance, on both RAPL interfaces. On Linux the ASUS profiles change only the fan
curve and EPP. On Windows, Intel's DTT holds PL1 to **12 / 17 / 24 W** (Whisper /
Standard / Performance; Notebookcheck). Intel rates the chip at 17 W base power. So on
Linux the laptop ran hot and loud in every mode. Many recent Intel laptops are built
this way: the firmware sets the most the cooling can take and leaves the rest to a
Windows service.

## What ewe does

On an Intel laptop the root service `ewe-power.service` (`ewe-power-helper daemon`)
sets **PL1 — and only PL1** — by the power profile:

| profile | PL1 | the owner's laptop |
|---|---|---|
| Power saver | 0.7 × base power, not below 8 W | 11.9 W (Windows 12) |
| Balanced | the base power (`PKG_POWER_INFO`, published as the zone's `constraint_<long_term>_max_power_uw`) | 17 W (Windows 17) |
| Performance | the firmware's own, untouched | 37 W |

- **Never above the firmware's value**, on every package zone (`intel-rapl:N` and
  `intel-rapl-mmio:N`; a locked zone is left and recorded). PL2 and the time windows
  are never written.
- **The firmware's values come back** on off, on stop (`ExecStopPost`), on Performance
  and when another owner appears. Re-applied on a profile change, a wake, a charger
  change and once a minute.
- **Scope:** Intel (`GenuineIntel`), laptops only, RAPL present, a base power the chip
  reports. AMD, desktops and the rest: `ewe-power status` says why and nothing runs.

## Own helper, not thermald

thermald in adaptive mode reads the laptop's own DTT tables the way Windows does — but
its result depends on how each maker wrote them: this laptop's tables pick the mode
from an ASUS firmware variable (`ODVP0`), not from the power slider thermald follows;
when no condition matches, thermald falls back to the table with the **highest** PL1;
laptops without tables get nothing; it takes exclusive control of RAPL, intel_pstate
limits and passive cooling. Arch does not install it by default. ewe's helper works
the same on every Intel chip with RAPL, **can only lower one thing**, and is one small
Python file with no firmware parsing as root. It gives up the maker's fine tuning (this
laptop's Standard range reaches 22 W when cool). A later version could read the
tables' PL1 values as targets, still never above the firmware.

**One owner per knob.** thermald or `throttled` running (their unit active, or a
process root started by hand — never a user's process of that name) → ewe puts the
firmware's values back and steps aside (`mechanism: "thermald"`). A drop-in gives
thermald an `ExecCondition` that skips it while ewe manages; ewe's unit is
`Before=thermald`.

## Who has it on: new installs only (the owner's decision)

A **new install** holds the limit from the first boot. A computer that **updates** to
this version keeps the firmware's limits until its person turns it on — in ewe
Settings, or by accepting Shaun's setup idea `power-limits` (`ewe-power set auto`,
Undo `set off`). The **system side is the default's source** (ewe.conf is per user
and only `ewe-conf` writes it, so a package scriptlet cannot): `apply.sh --upgrade`
(the package's `post_upgrade`, or phase 30 when `~/.config/ewe/ewe.conf` already
exists) records `/var/lib/ewe-power/mode = off` the first time; a new install records
nothing (= auto). Either way the service is enabled once
(`/var/lib/ewe-power/enabled-once`), so later upgrades change nothing and an admin's
`disable` stands.

## How the choice reaches root

The person's only choice is on or off: `[system.power] limits = auto | off` (unset =
no opinion, the machine's default stands; under `[system]`, so never synced).
`ewe-power set auto|off` saves it through `ewe-conf`, then starts
`ewe-power-set@auto.service` or `ewe-power-set@off.service` — the **only** units
`70-ewe-power.rules` lets a local, active session start without a password (the same
people power-profiles-daemon lets pick Performance, which raises the limit far more).
No argument of the user's reaches root but that one word, which the helper checks
again. A direct `ewe-conf set system.power.limits …` hands off to `ewe-power sync`.

> **Build guard:** a UI shows `mode` as the switch and says "on" only from `on`.
> *Breaks if violated:* Settings says "17 W, like Windows" while nothing is limited
> (Performance, a locked zone, thermald, a stopped service).

> **Build guard:** an upgrade never turns quiet power on by itself. *Breaks if
> violated:* an existing machine gets slower under load after `pacman -Syu` without
> its person having asked.

> **Build guard:** only a copy carrying `# ewe: managed copy, removed on upgrade` is
> refreshed or removed by `apply.sh`. *Breaks if violated:* an admin's
> `systemctl edit --full` unit or tightened polkit rule is overwritten.

## Not taken

thermald adaptive (above); writing PL2 or the time windows (the short bursts that
make the desktop feel quick); a per-profile number the person types (the only choice
is on or off); a raise above the firmware's value.

## Related

- [[Games Behave Like Games]] · [[Game Mode — one, owned by the desktop]] ·
  [[Security Posture]] · [[Contracts and Public API]] · [[EWE-CONF Schema Reference]] ·
  [[Troubleshooting Knowledge]]
