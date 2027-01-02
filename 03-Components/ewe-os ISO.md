---
tags:
  - ewe-map
  - component
title: ewe-os ISO
up: "[[Home]]"
---

# ewe-os — the Distro / ISO

`~/Projects/ewe/ewe-os` · [github.com/prj786/ewe-os](https://github.com/prj786/ewe-os) ·
**0.21.0-beta** released 2027-01-02 (ewe 0.63 on it: Calendar is the eleventh app of every install; the live session sees all its fonts — ewe-os#32, merge `a5a7b74`, ISO run 53234062077); before it **0.20.0-beta** 2026-12-30 (ewe 0.59.1 on it: the installer's new logo, the boot screen as the logo's animation, plain names — ewe-os#31, merge `54309dc`, ISO run 52816663583); before it **0.19.3-beta** 2026-12-28 (0.19.2 built again with ewe 0.57.5 and eep 0.6.1: the live session has its wallpaper on a slow start and eep's watcher survives the first login; the installer unchanged — ewe-os#29, merge `1466034`, ISO run 52309175873); before it **0.19.2-beta** the same day (0.19.1 built again: the live session has ewe 0.57.4 and Mail 0.3.0; the installer unchanged — ewe-os#28, merge `70ff861`, ISO run 52266853088); before it **0.19.1-beta** 2026-12-18 (the same rebuild for ewe-apps 0.9.2 and Komble 0.29.3 — ewe-os#27, merge `a653287`, ISO run 50311613250) and **0.19.0-beta** 2026-12-14 (the ISO for ewe 0.57.1 with Komble 0.29.2, ewe-apps 0.9.1, Settings 0.29.2, Sync 0.19.2 and Dock 1.7.2 — built after the `[ewe]` publish: every new install has ewe's ten apps, Web is the only browser, the installer wears ewe's design system and 28 UI bugs are fixed — ewe-os#25, merge `4af3034`, ISO run 49307521638, [[Every New Install Has ewe's Apps — ewe Browser retired]]); before it **0.18.0-beta** 2026-11-27 (the ISO for ewe 0.50.2: the live overlay cannot fill, ewe's own login screen, Mobile on the Apps screen, `vm.sh up --video` — ewe-os#24) and **0.17.0-beta** 2026-11-21 (the ISO for ewe 0.47: the installer asks your language first, apps for day one — ewe-os#22, [[Language First — the installer asks in your words]]); before it **0.16.0-beta** 2026-11-19 (the ISO for ewe 0.44, the trim, ewe-os#21) and **0.15.0-beta** 2026-11-01 (the ISO for ewe 0.37: the installer signs you in — *Your ewe account*, ewe-os#19); before it **0.14.0-beta** released 2026-10-23 (the ISO for ewe 0.35: all 16 plugins in the installer, ewe-os#18; before it 0.13.0-beta on 2026-10-04, the ISO for ewe 0.25's plugins, ewe-os#15; distro has its own version line; the DE's `ewe` package has another)

The distro layer: the **archiso profile** that builds the live/install ISO.
The DE, apps and packaging live in their own repos — this one turns them
into a bootable distribution.

## Build

```sh
sudo pacman -S archiso
sudo ./build.sh          # → out/ewe-0.1-alpha-x86_64.iso
./run-iso.sh             # boot it in QEMU/KVM (UEFI)
```

The profile (`iso/`) derives from archiso's **releng v89**: its full rescue
toolbox is kept, networkd/iwd are swapped for NetworkManager (what the DE
uses), and greetd + the live user service are enabled on top.

## What the ISO does

```mermaid
flowchart TB
    BOOT["boot the ISO"] --> LIVE["live session<br/>greetd → autologin → full ewe desktop"]
    LIVE --> TRY["try everything before touching a disk:<br/>desktop, Komble, add-ons (the live user has the dock)"]
    LIVE --> TT3["tty3: root rescue console (Ctrl+Alt+F3)<br/>tty1: the greeter"]
    LIVE --> INSTALL["ewe-install — guided disk install"]

    INSTALL --> AI["archinstall<br/>disks · locale · users · bootloader"]
    AI --> LAYER["wrapper layers on top:<br/>[ewe] repo · ewe package · greeter stack<br/>(greetd → cage → Quickshell greeter)<br/>per-user deploy for every created account"]
    LAYER --> ADDONS["the picked add-ons, per user:<br/>ewe-plugin install id --no-restart (chroot)<br/>best-effort — never fails the install"]
    ADDONS --> REBOOT["reboot → graphical greeter, desktop ready"]

    TRY -.-> INSTALL
```

- **First start** — the DE deploys itself via `ewe-setup` from the
  preinstalled `ewe` package, at boot, under the plymouth splash.
- **Rolling forward** — the ISO pins nothing; the `[ewe]` pacman repo is
  preconfigured, so live and installed systems update with plain
  `pacman -Syu`. See [[Packaging and Updates]].
- **The trim (0.16.0-beta, 2026-11-19 — [[The Package Diet]])**:
  `packages.x86_64` lost `nvidia-open` (it rode along only because
  `nvidia-utils` was being pulled for `zed`'s `vulkan-driver` and blacklists
  nouveau; now `vulkan-swrast` is explicit at the end of the list and
  nouveau / i915 / xe / amdgpu drive the live desktop), `cloud-init` and its
  `cloud-init.target.wants` units, `clonezilla`, `partclone`, `partimage`,
  `fsarchiver`, `irssi`, `lynx`, `mc`, `nmap`, `tcpdump`, `refind`,
  `b43-fwcutter`, `darkhttpd`, `gpm`, `lftp`, `linux-atm`, `ndisc6`,
  `openpgp-card-tools`, `sequoia-sq`, `pptpclient`, `vpnc`, `wvdial`.
  `archinstall`, the VM guest tools, `brltty` and `espeakup` stay. Measured
  package sum **7.5 → 5.4 GB installed, 2.48 → 1.90 GB compressed, the ISO
  3.2 → 2.6 GB (measured: 2,591,948,800 bytes)**.
- **Every ewe app on every new install** (0.19.0-beta, decision 104):
  `ewe-install`'s layer installs **`EWE_PACKAGES=(ewe ewe-safe ewe-mobile)`**
  in one pacman run, with `pipewire-jack noto-fonts gnome-keyring fuse2`
  named beside them (an unnamed virtual goes to pacman's first offer: `jack`
  → jack2, `ttf-font` → gnu-free-fonts, `org.freedesktop.secrets` →
  chipass). The other eight apps are `ewe`'s dependencies; `ewe` does not
  depend on ewe-safe or ewe-mobile, so only new installs get them. ewe
  Browser is in no image. `packages.x86_64` names **`webkit2gtk-4.1`** (the
  installer is the last Tauri app; nothing in ewe's tree pulls WebKitGTK
  since the libewe wave) and **`gnome-keyring`**.
- **Password sign-in in the installer** (0.16.0-beta): the *Your ewe
  account* step asks *Your Nextcloud · Username or email · Password* and
  runs `ewe-cloud login <server> --user <name> --password-stdin` (the
  password + `\n` on stdin, the buffer zeroed); *Sign in with the browser
  instead* keeps Login Flow v2 for 2FA/SSO (`browser: true` bolds that link)
  — [[Password Sign-in — a reversal]].

## The installer app

`installer/` is a **Tauri GUI (`ewe-installer`)** — the guided install's
face (RFC-003 in `ewe-os/docs/`): **Language** (0.17.0-beta; it replaced
Welcome) · **Keyboard** (0.17.0-beta) · Network · Time & place (with
**Formats**, 0.17.0-beta) · Disk · Your login · **Your ewe account**
(0.15.0-beta) · **Plugins** (0.13.0-beta) · **Apps** (0.17.0-beta) ·
Summary · Install. Nothing privileged runs in the app: every step is a verb
of the pkexec'd `installer/helper/ewe-install-helper` (`partition mkfs
pacstrap hibernate settz setlocale setkeymap sethostname user layer upgrade
language account addons apps bootloader reboot`; `installer/tests/
helper-test.sh` sources it with `EWE_HELPER_LIB=1`);
`layer` and `addons` delegate to `ewe-install --layer-only` /
`--addons-only` — one implementation, two faces.

**The Plugins step** lists every plugin the live payload carries
(`/usr/share/ewe/plugins/bundle.json` + manifests, read by the backend's
`addons` command — no user config needed), grouped by category, with the
manifest's Theme icon name mapped to the bundled Lucide face. **Nothing is
pre-checked** ([[Add-ons — opt-in, not preinstalled]]); the Dock row says
*Recommended if you like a dock*. The picks are installed after
`ewe-setup` (which on a fresh account runs `migrate --fresh` and installs
nothing) as the new user in the chroot — `ewe-plugin install <id>
--no-restart`, Hyprland/Wayland/D-Bus variables dropped — each one
best-effort: `{"addon":id,"ok":false}` is shown on the Done screen and the
install still succeeds. An ISO with an older ewe (no `bundle.json`) has no
such step. TUI: `ewe-install --addons id,id`, a prompt in guided mode.
Signed in with a backup (0.15.0-beta), the backup's first-party plugins are
**pre-checked** (*From your account*) — the owner's call: bring back what
you had, turn on anything else; a skipped account keeps D1 (nothing
pre-checked).

**Your ewe account** (0.15.0-beta, [[Sync — sign in once, everything
follows]]) — sign in or skip. The backend (`installer/src-tauri/src/
account.rs`) drives the live system's `ewe-cloud login` in a private 0700
config under `$XDG_RUNTIME_DIR` with ewe-cloud's file keyring (the live
user's keyring is never involved) and reads the backup with `ewe-conf
pull --out` + `dump`. The `account` verb (after `upgrade`, before
`addons`) takes `<user> <server> <login> <yes|no>` with **both passwords
on stdin**: it creates the new user's **login keyring with the login
password** (`gnome-keyring-daemon --unlock` in a private D-Bus session,
`default` = `login`) and stores the app password there — PAM unlocks the
same keyring at the first login, so the first boot is signed in — writes
`cloud.json`, and with `yes` runs `ewe-conf pull` + `apply --no-hooks` as
the user (recorded as synced; Welcome then skips its restore step). The
TUI has no account step yet.

**Language first, apps for day one** (0.17.0-beta, ewe-os#22 —
[[Language First — the installer asks in your words]]). *Language* lists
every UTF-8 locale glibc supports in its own words and pre-fills region,
keyboards (a non-Latin layout gets `us` first), formats, the spelling
dictionary and typing (fcitx5 + engine for CJK, Vietnamese, Indic). The
helper's `setlocale <locale> [formats]` writes LANG + the five regional
formats and always generates `en_US.UTF-8`; `setkeymap <layouts>
<variants>` writes `/etc/X11/xorg.conf.d/00-keyboard.conf` and the console
keymap (the first layout that types a–z, via systemd's `kbd-model-map`);
`ewe-install` puts `XKB_DEFAULT_*` from that file into the greeter wrapper,
so the login screen types with the chosen keyboards (it was always US).
`language <user> <layouts> <variants> <ime> <dict> <pkgs>` runs one pacman
for fcitx5/engine/hunspell (only `hunspell-*` / `fcitx5*` names pass) and
writes `[desktop.input]`, `[desktop.ime]`, `[desktop.language]` through
`ewe-conf` as the user, then `ewe-ime apply` — before `account`.
`apps <user> <repo,pkgs> [aur:pkg|appimage:pkg …]` installs repo apps
(Steam: `[multilib]` + the GPU's lib32 Vulkan driver) and writes the rest
to `~/.local/state/ewe/install-picks.json` for Komble 0.25's For you.
`pacstrap` adds **`sudo`** (GUI installs up to 0.16 had none) and the Disk
screen hides zram. `release-iso.yml` has a **`test`** input: `gh workflow
run release-iso.yml --ref <branch> -f test=true` keeps the ISO as the
`ewe-test-iso` artifact and touches no release (a dispatch without it still
attaches to the newest release).

**The installer looks like ewe** (0.19.0-beta, ewe-os#25). It wore the
retired blue accent, Tailwind's cold greys, Ubuntu and no logo; it now
carries `ewe/design`'s `tokens.css` and `components.css` verbatim
(`installer/scripts/sync-design.sh [--check]`) — Ewe Dark, the ewellow
accent, Geist, the ewe mark in the rail — in Settings' shape. 28 bugs
from walking every screen (the 0.18 ISO in QEMU at 1920×1080 and 1280×800,
the dev mock at 900×640 and others) and the QEMU pass:
- the install button is the **footer's** (*Erase /dev/… and install ewe*,
  always in sight; it sat below the fold at 900×640); Next stays in one
  place and every step opens at its top;
- the rail keeps its checks after Back and **jumps** to any step reached
  before (not past one that no longer holds); a **Quit** button (the
  window has no title bar);
- *Your login* refuses what the helper refuses (a username starting with a
  digit, "2pac"; a computer name with capitals or spaces, "My PC"; names the
  system uses) **before the disk is erased**, asks the **password twice**,
  and keeps a typed username across Back (and when the optional name is
  empty);
- the Install screen shows a **progress bar** with the step in words and
  "n of N" instead of raw verbs and JSON lines; a network lost before
  anything was written says *No internet connection* / *Nothing was
  erased*, not "Install failed";
- each time zone once (no tzdata aliases); the disk the live system booted
  from is never offered (`findmnt /run/archiso/bootmnt`); disks read
  "Virtual disk … 40 GB"; the installer's window has its own icon in the
  dock; plugin descriptions and app names are whole; the language list fills
  the window;
- the Apps screen names ewe's apps in one line (ten; eleven with Calendar since
  0.21; no *From ewe* tiles);
  the Summary's *ewe's apps* row repeats it.
Checks: `installer/tests/ui-test.mjs` (Your login's checks, a disk's words,
the step names, new), `firstparty-test.mjs` (all eleven apps, none twice, no
ewe Browser; against the `ewe` `.PKGINFO`), `helper-test.sh` (guards
`webkit2gtk-4.1` in the list); the dev mock answers every screen
(`npm run dev`, `?mock&step=<key>`).

**The live session** is the one non-opt-in place: a fresh 0.25 account has
no dock, and the stick pins *Install ewe* in the dock — so
`ewe-live-deploy` installs `ewe.dock` for the live user only (the installer
also autostarts and is first in the launcher). Installed systems get
nothing they did not pick.

**The live session's fonts** (fixed in 0.21). `mkarchiso` exports
`SOURCE_DATE_EPOCH` and fontconfig caps folder times at it, so the font cache
its own install step wrote, before Noto and Source Han were unpacked, still
looked valid at the end: the live session knew 60 fonts of 728 and showed
boxes for every script but Latin, in the installer's language list too. The
pacman hook `zzz-ewe-font-cache.hook` (build only) writes the cache last with
`fc-cache -rs`, and `release-iso.yml` stops when the image has no font for
Georgian, Japanese or Arabic. Installed systems never had it: pacstrap on
the target runs without that variable.

## Testing and recording

- **`scripts/vm.sh`** — the throwaway QEMU/KVM VM: its work folder off
  tmpfs, fresh UEFI variables per ISO boot, `save` / `restore`, `ga` (the
  guest agent), `shot`. `docs/TESTING.md` has the per-release checklists
  (0.19: every screen, then `pacman -Q` of ewe's apps on the installed
  disk, no `ewe-browser`, no `chipass`, no `gnu-free-fonts`,
  `xdg-settings get default-web-browser` = `ewe-web.desktop`); a test ISO
  comes from `gh workflow run release-iso.yml --ref <branch> -f test=true`
  (the `ewe-test-iso` artifact).
- **`vm.sh up --video`** (0.18) — QEMU's GTK window with guest GL
  (`virtio-vga-gl`), for recording; `docs/RECORDING.md`. First run
  2026-12-14 (`reboot-disk --video` of a disk installed headless under
  `virtio-vga`): virgl on, 1920×1080 once a window rule holds QEMU's window
  at that size. **`vm.sh shot` answers "no surface" under `--video`** (QMP
  cannot read a GL scanout) — check the guest with `vm.sh ga`; install
  headless, then `--video` only for the take.
- **`EWE_VM_GRAB_HOVER=1`** (ewe-os#26): `vm.sh` adds `grab-on-hover=on` to the
  windowed modes (off by default).
- **"Restart now" boots the ISO again in QEMU** — `vm.sh`'s `-boot d` makes
  OVMF rebuild BootOrder from fw_cfg and drop the disk's entry. A VM quirk:
  on metal `bootctl install` writes the NVRAM entry and the fallback
  `BOOTX64.EFI`. In the VM: `vm.sh down`, then `reboot-disk`.
- **How long:** a real install takes about 8–13 minutes, almost all of it
  downloading ~2 GB.
- **The owner's demo VM** (2026-12-14, the owner's own, outside the repo):
  `~/vm/ewe-demo/start.sh` — a disk installed from a 0.19 test ISO with seven
  plugins, saved as `demo` after the first sign-in; its `start.sh --after`
  boots the installed disk (the `down` + `reboot-disk` above).

## Docs in-repo

- `docs/INSTALL.md` — the install guide
- `docs/TESTING.md` — how to test a build, per-release checklists
- `docs/RECORDING.md` — the capture VM
- `docs/TROUBLESHOOTING.md` — problems

## Related

- [[Install Flow]] · [[ewe-repo]] · [[ewe Desktop]] · [[Website]] ·
  [[Every New Install Has ewe's Apps — ewe Browser retired]]

> **Build guard:** name every virtual a package of the image or the layer
> needs (`jack`, `ttf-font`, `org.freedesktop.secrets`) by its provider —
> pipewire-jack, noto-fonts, gnome-keyring — or pacman takes its first offer
> (jack2, gnu-free-fonts, chipass); keep `webkit2gtk-4.1` in
> `packages.x86_64` while the installer is a Tauri app; the ten-app list
> lives in `ewe-install`'s `EWE_PACKAGES` and the Apps screen's line must
> match it (`firstparty-test.mjs`).
