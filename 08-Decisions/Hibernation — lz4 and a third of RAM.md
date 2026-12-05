---
tags:
  - ewe-map
  - decisions
title: Hibernation — lz4 and a third of RAM
up: "[[Decision Index]]"
---

# Hibernation images: lz4, at most a third of RAM (90)

**Decided 2026-12-05** (owner: "sometimes it took long to turn on after
hibernation").

"Sometimes" was deterministic: a lid shut for longer than
`HibernateDelaySec` (2 h) turns suspend-then-hibernate into a real
hibernation, and the image was the kernel's default cap — 2/5 of RAM, about
12.5 GB on a 30 GB laptop, ~3 GB of it plain file cache — read back through
LZO. Six hibernations measured 2026-11-23 … 12-05: 5.7–12.6 GB each.

**The decision.** `system/tuning/70-ewe-hibernate.tmpfiles.conf`, installed
by `system/tuning/apply.sh` (phase 60 and the package's post_install /
post_upgrade, so every pacman install gets it) as
`/etc/tmpfiles.d/70-ewe-hibernate.conf` and applied at once and at every
boot:
- `/sys/module/hibernate/parameters/compressor` = **lz4** (~1.5× faster to
  decompress; `CONFIG_CRYPTO_LZ4=y` is enough on Arch's kernel; the image
  header names the algorithm, so an older image still resumes);
- `/sys/power/image_size` = **MemTotal / 3**, written for this machine —
  the file cache stays out without pushing open apps to swap at hibernate
  time (a quarter would; 0 means a long hibernate and cold apps).
`--remove` takes it out. Not a kernel parameter: the pacman path never edits
the boot entries. `HibernateDelaySec` and zram are left as they are.

> **Build guard:** keep the image cap generated per machine (never a
> literal size), and keep it at or above a third of RAM. *Breaks if
> violated:* hibernation swaps the session out on the way down, or the
> image grows back to 2/5 of RAM. Test: `tests/ewe-tuning-test.sh`.

Check on a machine: `cat /sys/module/hibernate/parameters/compressor`
(`[lz4]`), and after the next long sleep `journalctl -k -b -g Allocated`.

## Related

- [[Decision Index]] · [[Troubleshooting Knowledge]]
