---
tags:
  - ewe-map
  - decisions
title: One Files — what nothing uses goes
up: "[[Decision Index]]"
---

# One Files — what nothing uses goes (112)

**Decided 2026-12-31** (owner: "detect duplicated or not needed packages, for example i still have
nemo it opens sometimes, using dock or something. its called files while i should have only one
files"). **Released 2027-01-01** in ewe 0.61.0-beta (ewe#128).

## Why Nemo still opened

pacman never removes a package because the one that brought it stopped asking for it. So every
computer that had ewe before 0.44 kept Nemo, and Nemo calls itself "Files" too. "Show in folder" asks
D-Bus for `org.freedesktop.FileManager1`; Files answers only while it runs, and while it was closed
D-Bus started the one program that had registered for the name: Nemo.

## What changed

1. **ewe answers for the name.** `bin/ewe-show-in-files` (a user unit and a per-user D-Bus file, which
   wins over the system's) opens the folder in Files, or in the file manager you chose, and leaves the
   name to Files when Files runs.
2. **One entry per job in the launcher.** `system/applications/hidden.list` names entries that only
   came along with a package; ewe hides them, only while the package is a dependency. An app you
   installed yourself always shows.
3. **`ewe-tidy` offers what is left over.** `packages/retired.list` names every package ewe dropped,
   and what took over. One notification offers to remove those that are still installed as a
   dependency, that pacman says nothing needs, and that neither open your files nor sit in your dock.
   It removes nothing by itself: *Review* opens pacman's own question in a terminal.
4. **NVIDIA's driver on a computer without NVIDIA** is on that list (1.6 GB with the 32-bit half;
   [[The Package Diet]] stopped new installs from getting it, old ones kept it).
5. **Four more left the lists:** `blueman` (Settings → Bluetooth), `socat` (nothing calls it),
   `gnome-themes-extra` (adw-gtk-theme) and `ttf-ubuntu-font-family` (Geist).

Nemo's right-click actions (`system/nemo-actions/`) are gone; its dconf defaults stay for whoever
keeps it.

> **Build guard:** dropping a package from `common.list` or `aur.list` means adding it to
> `packages/retired.list`. *Breaks if violated:* it stays on every computer that has it, for good.

> **Build guard:** ask pacman (`-Rsp`) whether a package can go, never "Required By": that names
> hyprland for `nvidia-utils`, because it is one of several packages that provide a driver.

## Related

- [[The Package Diet]] · [[ewe's Own Apps — Files, Player, Viewer]] · [[Packaging and Updates]] · [[ewe-apps]]
