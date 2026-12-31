---
tags:
  - ewe-map
  - how-we-work
title: Troubleshooting Knowledge
up: "[[Home]]"
---

# Troubleshooting Knowledge — known failure classes

Distilled from `ewe/docs/TROUBLESHOOTING.md` and the project's history.
**Before debugging anything new, scan this list** — most hard bugs here are
repeats.

## Cast to TV (the 2026-08-21 investigation — in the order it bit)

1. **Frozen picture / TV drops ~10 s after connect.** `xdg-desktop-portal-hyprland`
   1.4.1 screencopy retry bug (`Out of buffers` → `Retrying screencopy` →
   `tried scheduling on already scheduled cb` → never asks again). ewe ships
   a patched build from `packages/patched/`: first **1.4.1-1.1**, then —
   after Arch's stock **`1.4.1-2` replaced it and the freeze came back
   (2026-09)** — **`1.4.1-2.1`**, which is the threshold now (`vercmp` in
   phase 90; ewe-cast 0.12.3). Check: `pacman -Q xdg-desktop-portal-hyprland`
   (must be ≥ 1.4.1-2.1) +
   `journalctl --user -u xdg-desktop-portal-hyprland | grep -c "Out of buffers"`.
   Measured: stock delivered 7 frames then froze; patched ran indefinitely.
2. **Lag/stutter.** Software x264 → install `gst-plugin-va` (`vah264enc`);
   or Wi-Fi Direct sharing a crowded 2.4 GHz channel; or no regulatory
   domain (`iw reg get` → `country 00` makes 5 GHz receive-only) — phase 30
   installs `wireless-regdb` + GeoIP country.
3. **TV drops after ~3.5 min (working stream).** Wi-Fi power saving on the
   group owner — dispatcher `50-ewe-cast-powersave` turns power_save off
   while any `p2p-*` is up. Live check: `iw dev wlan0 get power_save`.
4. **No sound on TV.** The null sink was made but audio wasn't moved —
   `hypr/scripts/cast-audio.sh` makes it default while casting. Check
   `pactl get-default-sink`.
5. **"Connection failed" with nothing else.** Read the journal: the shell
   narrates NM + wpa_supplicant into toasts; raw:
   `journalctl -f -u NetworkManager -u wpa_supplicant`; app trace:
   `~/.local/state/ewe/cast.log`. `supplicant-timeout` with no GO-negotiation
   = the TV wasn't listening (open Source → Screen Mirroring first).

**The preflight checks all of the above and prints the fix for each.** Since
0.25 it lives with the [[Cast Plugin]]: `sh
~/.config/ewe/plugins/ewe.cast/cast-check.sh` (the old
`~/.config/hypr/scripts/cast-check.sh` is gone — `ewe-diag`'s `diag.sh`
must point at the new path). The `cast` IPC target is an alias of
`ewe.cast`; `qs ipc call ewe.cast legacy` is the gnd door.

## Sign-in / keyring

- **No keyring prompt, "keyring not showing up"** — the account credential
  (Nextcloud app password / Google refresh token) lives in the Secret
  Service keyring; a missing gnome-keyring or an unlocked-at-boot problem is
  the usual cause. Boot-race safe probes retry with backoff (the keyring
  may come up after the shell). Keyring playbook: `ewe-auth keyring-reset`.

## Settings sync

- **"Another machine ("<this machine's name>") saved newer settings", and
  no push ever succeeds** (the home laptop, 2026-09-13 → 10-10) — an upload
  the server stored but whose reply was lost (lid closed mid-push; the
  display `lastKey` changes on every dock/undock, so auto-push runs often),
  or whose meta stamp PUT failed, left `~/.local/state/ewe/sync.json` on the
  old ETag: every later push = `remote-newer`, forever. Check: `ewe-conf
  sync-status` (`in_sync: false` while `remote_modified ==
  recorded_remote_modified`) and compare the record's `id` with
  `remote.etag`. Fixed in ewe-conf (D12 —
  [[Sync Conflicts Are About Content]]): bytes this machine sent/saw are adopted, a stored upload is
  recorded. A machine stuck from BEFORE the fix has no hashes on record:
  ewe-sync → This machine → **Push anyway** (or Restore) once.
- **ewe-sync shows no Push anyway / Restore** — pre-fix ewe-sync keyed the
  banner on `sync-status`'s `error`, which never carries a conflict. Now
  `conflict`. Same for the tray's conflict state.
- **Two machines with one hostname** — the stamp said `emoh` for both and
  `machines/<name>.json` is shared. Since D12 the stamp carries a hashed
  `machine_id` (`remote_is_this_machine`); still give each machine its own
  hostname.
- **The Nextcloud desktop client syncs `~/Nextcloud/ewe` too** — a
  same-bytes re-upload moves the ETag; adopted since D12 (different bytes
  stay a conflict). Don't edit `~/Nextcloud/ewe/ewe.conf` by hand.

## Settings

- **"Top bar settings do nothing" (0.12.7)** — prefs the Settings app
  writes MUST be in ewe-conf's `THEME_MAP`, or `absorb` drops them on the
  next write. When adding a setting: add it to `THEME_MAP` in the same
  change.
- **A change vanished** — you edited a `generated/` file; it's a build
  artifact. Change the source (`ewe.conf`), then `apply`.

- **"The shell isn't running" in Settings while it is** — `shell_running`
  was asked once, at open; a shell restart then (login, update, plugin
  install) left the note up for the window's life. Since 2026-10-10:
  re-asked on focus + every 10 s, two misses before it shows, 3 s timeout,
  a failed `--pid` call retried by config path. The User pane flipped to
  "isn't running" on ANY unreadable reply too (stderr was appended to
  `qs_ipc` replies) — now stdout only, last good status kept.
- **Glass looked "weird"** (2026-10-10,
  [[Glass — the slider moves the bar only]]): Overview chips / widget cards followed the bar slider (80 % with
  Glass off, invisible at 25), the dock's shadow showed through its pill,
  `xray` blurred the wallpaper instead of the window behind, Glass blurred
  every translucent window, Window transparency's live eval turned windows
  solid under App blur, and Reduce transparency silently overrode the
  controls. All fixed; see the decision.

## Plugins (0.25)

- **"My dock / clipboard / Cast tile is gone" on a fresh install** — not a
  bug: nothing in the payload is installed on a fresh machine
  ([[Add-ons — opt-in, not preinstalled]]). Komble → Plugins, the Welcome
  Plugins step, or `ewe-plugin install <id>`. On an **upgrade** the features
  the user had are installed once by `ewe-plugin migrate`
  (`~/.local/state/ewe/addons-migrated`); the dock is skipped only when
  `[desktop.dock] enabled = false`, and anything in `[plugins].removed` stays
  out.
- **Re-adding a removed first-party plugin with `ewe-plugin add
  https://github.com/prj786/ewe-plugin-<x>.git` failed** (reserved `ewe.`
  id) — since 0.25 that URL/id installs the payload copy; the honest
  command is `ewe-plugin install <id>`.
- **Every first-party plugin INVALID — "the "ewe." namespace is reserved for
  ewe's own (bundled) plugins" — and no switch turns one on** (0.25.0–0.25.1,
  2026-10-11). `[plugins.sources]` had lost its `"ewe.<x>" = "bundled"`
  records: a Restore from the account (`ewe-conf pull` — look for
  `~/.config/ewe/ewe.conf.<stamp>.bak`, only a pull writes one) or a file
  synced from another machine. The check trusted only that synced table.
  Fixed in **0.25.2-beta**: an installed copy of an id the payload ships is
  first-party (`payload_ships`); `enable` / `seed` write the records back.
  On an older ewe, `ewe-plugin install <id>` re-records one. A Restore also
  brings back that copy's `[plugins].enabled`, so plugins come back **off**.
- **`seed --restore <id>` silently seeded nothing** (pre-0.25) —
  `PAYLOAD_PLUGINS` didn't resolve; now realpath with fallbacks
  (`/usr/share/ewe/plugins`, `~/.local/share/ewe/plugins`).
- **A plugin's legacy IPC target / QS key / layer namespace stopped
  working** — the plugin is not installed or not enabled (`ewe-plugin
  list`); when installed, `cast launcher places player mail` and
  `quicksettings tab ssh|vpn|mobile|mail|cast` behave exactly as before.
  ewe-settings treats a missing `mail` target as "plugin absent", not an
  error.
- **Komble shows no Plugins group** — the shell's `ewe-plugin list --json`
  has no `available` key = an ewe older than 0.25.
- **A tile won't hide** — hide the host slot (`parent.visible`), never
  `Tile.visible`; the home grid collapses empty slots.
- **A `dock-item` shows nothing** — no dock installed: the item simply has
  no host (by design, not an error). With the dock: check
  `Shell.dockItemShown(id)` (the Music plugin hides its own button).
- **`kdeconnectd` appeared as a new device on the network during a test
  run** — D-Bus **auto-activation starts it on ANY proxy call**. A harness
  needs `EWE_PHONE_NO_DAEMON=1` **and** a private bus (`HS_PRIVATE_BUS=1`).

- **Komble → Options seemed to do nothing** — the first-party plugins'
  form opened under the WHOLE card grid, off-screen. It is a Dialog now
  (D10).
- **A setting a plugin moved out of ewe-settings came back reset** — it
  must declare `legacy: "<old.ewe.conf.key>"` (first-party only); the
  old value then stands until the user sets the new one.
- **`ewe-plugin bar <id> off` refused** — the plugin's manifest says
  `toggle: false` (Music, Places: their `button` setting places them).
- **`Super+P` says "make sure 1Password CLI is installed"** (the owner's
  machine, 2026-10-15) — the Passwords plugin's `provider` is still
  `1password`. `ewe-plugin set ewe.passwords provider ewe` (or `auto`).
  Since ewe 0.28.0-beta, Passwords 1.3.0 offers **Use Safe** in that error
  row.
- **`ewe-conf set 'plugins.settings."ewe.passwords".provider' ewe` wrote a
  stray `[plugins.settings."\"ewe"]` table** and left the setting alone —
  ewe-conf split a quoted key on every dot (fixed in ewe 0.28.0-beta,
  ewe#58; it now refuses a broken key with `bad-key`). Change a plugin setting with
  `ewe-plugin set <id> <key> <value>`; it also checks the schema.
- **The Passwords plugin's `test.sh` answered from the real 1Password** —
  never: it runs on a PATH of fakes only (`op`, `wtype`, `hyprctl`,
  `ewe-conf`, `ewe-safe`). A new provider test must keep a fake on that PATH
  and check the real binary is *not* found.

## Shell / QML

- **Lid-open blinks 3–4× before the password field** (fixed 2026-10-04,
  0.25 — [[Quiet Lid — touch only a disabled panel]]). Four stacked causes:
  an unconditional `after_sleep_cmd` dpms-on (hypridle.conf, the
  Settings.qml generator **and** ewe-settings `hypr.js`), `Lid._open`
  sending `preferred/auto` + dpms to every output, `HyprMon._reassertT`
  re-applying the whole set, and the Lock surface's `sourceSize` bound to
  the surface. Rule: never `hl.monitor` for an output that already matches
  (`verifyOne` per output in `applyMatching`; `force` = Reset only); never an
  unconditional dpms-on except Reset displays.
- **Machine re-sleeps 0.1–0.7 s after a hibernate resume** — a stale
  `HyprMon.lidClosed` plus Qt timers elapsing through the hibernate
  transition. Every sleep decision re-reads
  `/proc/acpi/button/lid/*/state` (`HyprMon.probeLid()`); `Lid` logs `lid:
  going to sleep: <reason>` at WARN — look for that line first.
- **Every lid-close suspend waits the full delay** — the logind bridge
  called `readline()` once per wakeup; buffered `os.read` now
  (`tests/logind-bridge-test.py`, 17 checks).
- **Overview: keys die / the wrong output takes the keyboard** — per-screen
  layer windows must not all request keyboard focus (last-mapped wins):
  `Exclusive` only on the field's window while open, `None` otherwise; keys
  die without an `activeFocusItem` → root `FocusScope` `focus: true` +
  `Keys.onPressed` fallback.
- **A Hyprland `global` shortcut fires twice / never** — Hyprland 0.56
  signal matrix: a *release* bind → `released` only; a *press* bind →
  `pressed` + `released`; a `dispatch` → `pressed` only. Toggle on
  `released`. `ewe:overview` is a release bind on Super.
- **A touchpad gesture does nothing, and Hyprland says nothing** (ewe
  0.30.0-beta, the 4-finger swipe) — Hyprland's Lua `hl.gesture` accepts
  **any** `direction` string when the config loads: no validation, no
  `configerrors`, so a typo (`"lft"`) is a gesture that never fires. Use
  only the documented words (`left`, `right`, `up`, `down`, `horizontal`,
  `vertical` …), and check on a real touchpad: the nested harness has
  none. A gesture whose action depends on the focused window
  (`hl.get_active_window().class == "ewe-browser"`) also does nothing
  elsewhere, by design ([[Four Fingers — ewe browser's workspaces]]).
- **A `Loader` whose `visible` binds to `item.visible`** — effective-
  visibility cycle (the item is invisible because the Loader is, because
  the item is …). Drive visibility from state, not from the child.
- **Reading an attached property (`QsWindow.window`) from another object**
  returns nothing — attached properties live on the attachee; pass the
  window explicitly (`Shell.anchorFor(item, window)`).
- **`AnchoredPopup` opened over the bar** — a top-edge card must clear the
  bar (fixed by B1); a bottom-edge one clears `Shell.bottomInset`.
- **`pgrep -f <pattern>` matches itself** when run inside `sh -c` (the
  wrapper's command line contains the pattern) — use `pgrep -x` or anchor
  the pattern; same family as the clipboard guard bug below. **`pkill -f
  <pattern>` from an agent's Bash tool kills the calling shell** when the
  pattern is in its own command line.
- **`hyprctl` with no `HYPRLAND_INSTANCE_SIGNATURE` errors out** — so
  `env -u HYPRLAND_INSTANCE_SIGNATURE` is a real guard against touching the
  live compositor, not a cosmetic one.
- **The whole shell vanishes at random, Hyprland keeps running** (0.23–0.24,
  fixed 0.24.1-beta). Journal: `wl_display#1: error 0: invalid object N` →
  `The Wayland connection experienced a fatal error: Invalid argument` →
  `ewe.service: … status=255`. Hyprland 0.56 bug: `captureToplevel()` returns
  without creating the frame when the window closed that instant, and qs's
  later `frame.destroy()` names an id the server never had. Trigger = a live
  toplevel `ScreencopyView` (the Overview cards). Fix: cards capture only
  while the Overview is mapped, ✕ drops the capture before closing, and
  `qs-launch.sh` turns "255 after ≥ 15 s with Hyprland still answering" into
  exit 1 so the unit restarts it. Still racy by design while the Overview is
  open → the restart is the safety net. Repro: nested harness, open kitty
  windows, Overview open, `pkill` them → dead in round 1 (`WAYLAND_DEBUG=client`
  shows the id). Never capture toplevels in a hidden surface.
- **`qs` dies on `up`** — read `driver.sh log`; QML errors name file:line.
  Ignore benign "already registered" D-Bus / PolkitAgent /
  "hyprland-guiutils not installed" warnings (nesting artifacts).
- **Surface didn't open** — a ~15 KB driver shot = bar only; a real window
  is ~40–57 KB.
- **`onAccent:` parses as a signal handler** beside a property called
  `accent` — declare the token bare and fill it with a `Binding`.
- **Plugin widget renders nothing** — inside a `Scope` use `Variants`,
  never `Repeater` (needs an Item parent, silently creates nothing).
- **`qs ipc call <t> show` no-ops** — collides with the `qs ipc show`
  subcommand; bind `toggle`.
- **Shell aborts at start with "pure virtual method called"** (2026-09-20)
  — Quickshell 0.3.1's icon loader on its image thread, when a themed icon
  misses (`QIcon::pixmap → QPlatformPixmap::fromFile`). Intermittent (≈1 in
  3) in the driver's sandbox until it linked the live `qt6ct` (icon theme);
  a machine with a broken icon theme would see it too. Not the polkit
  warning that happens to precede it.
- **Never destroy a refused `PolkitAgent`** — a Loader flip on a failed
  registration also crashes 0.3.1; `Auth.qml` parks refused agents and caps
  the retries.
- **"Plugins disabled for this session" after a few manual restarts** —
  the crash guard used to count every start; since 2026-09-20 `ewe-plugin
  list --boot` counts only starts that follow a Quickshell crash report or
  a systemd automatic restart (`NRestarts` resets on `systemctl restart`).
- **Clipboard history records nothing** — the `wl-paste --watch` guard was
  `pgrep -f "wl-paste …"`, which matched its own `sh -c` wrapper; the
  pattern must be anchored (`^wl-paste`). Plugin ewe.clipboard ≥ 1.1.1.
- **Low-battery warnings / hibernate never fire** — Quickshell's
  `UPowerDevice.percentage` is a 0–1 fraction; `Battery.qml` refused every
  reading as "ambiguous" until 2026-09-20.
- **Settings app: Glass / bar opacity / corners / accessibility persist but
  the desktop does not repaint** — `set_conf` wrote with `--no-hooks` and
  never poked the shell; it now sends `settings reload` + `hyprctl reload`.
- **`nmcli` state strings** — device states carry a parenthetical
  (`connecting (getting IP configuration)`, `connected (externally)`): match
  the word, never the whole string. `nmcli -t` escapes `:` and `\` in
  values (SSIDs): unescape after splitting.
- **`Behavior on y` animates the map** — an item whose `y` depends on
  `parent.height` inside a lazily-mapped `PanelWindow` slides across hundreds
  of pixels the first time the window maps. Put the motion on a
  `transform: Translate`, or drop it. Bit `LauncherPanel.qml`, `Places.qml`,
  `AppStore.qml` and `Launcher.qml`.
- **A surface's backdrop image arrives late** — `sourceSize` bound to a
  `PanelWindow`'s `width`/`height` re-keys Qt's pixmap cache on every map and
  re-decodes. Bind it to `screen.width`/`height` and warm it in
  `Wallpaper.qml`.
- **Never put a state-dependent duration (`cond ? a : b`) inside a Behavior's
  animation** — the Behavior fires before the binding re-evaluates and plays
  the other direction's value. Sequence with an explicit flag + Timer.
- **X11 apps (Steam, Java/ProjectLibre) huge on a 1x external** — X11 has
  one scale for all screens. `start-hyprland.sh` decides it at login: it used
  the PRIMARY display of the `lastKey` profile, and `lastKey` only moves when
  Settings → Displays saves, so a docked login sized X11 for the 1.8x laptop.
  Since 2026-10-04 it reads the connected set from `/sys/class/drm`, picks
  that set's profile and takes the SMALLEST lit scale (soft on the laptop,
  right size everywhere). Check with `env | grep -E 'GDK_SCALE|STEAM_FORCE|EWE_X11'`
  and `hyprctl getoption xwayland:force_zero_scaling`. Docking after login still
  needs a re-login. Test: `tests/x11-scale-test.sh`.
- **Java/Swing apps with jagged text** — outside GNOME the JDK gets no font
  hints, so Swing draws un-antialiased. Fix per app with
  `-Dawt.useSystemAAFontSettings=on` (ProjectLibre: `JAVA_OPTS` in
  `~/.projectlibre/run.conf`). Not exported globally on purpose:
  `JDK_JAVA_OPTIONS`/`_JAVA_OPTIONS` print a "Picked up" line on every `java` run.

- **A layer window's `mask: Region { regions: [] }` is CLICK-THROUGH** —
  Quickshell sets `WindowTransparentForInput` for an empty region. Arrange
  mode used it while it wanted every click: the drag, the chips and Esc
  never arrived (until 2026-10-10). Use the union of the items that take
  input.
- **A drag assigns `x`/`y` and breaks their binding** — re-bind
  (`Qt.binding`) after persisting, or later placement changes never show.
- **`property var settings` already has a `settingsChanged` signal** —
  declaring `signal settingsChanged()` beside it is a duplicate-signal
  error.

## The nested harness (`run-ewe/driver.sh`) and agent tooling

- **A PR merged on a red CI run** (Safe 0.1.0-beta, 2026-10-15): `gh pr
  checks --watch … | tail && gh pr merge …` — the pipe's exit status is
  `tail`'s, so the merge ran after a failed check. Poll until nothing is
  `pending`, then merge only if every check says `pass`.
- **A release build fails: "install file … does not exist"**: `makepkg`
  reads `install=` from beside the PKGBUILD, not from `packaging/`. Test a
  release by running its workflow's steps locally (`git archive` the source,
  `makepkg -d --skipchecksums`) from a clean folder — a build in a folder
  where someone copied the file proves nothing.
- **"Disk quota exceeded" mid-build**: the session scratchpad lives in the
  16 GB `/tmp` tmpfs; release builds of a Rust + Tauri tree take ~2.5 GB each.
  Delete old build folders first. A Unix socket path over 108 bytes (deep
  scratchpad sandboxes) fails with SUN_LEN: give `XDG_RUNTIME_DIR` a short
  symlink.

- **A window rule "does nothing" in the harness**: the nested compositor
  runs `hypr-min.lua`, not `hyprland.lua` — no window rules at all. Apply
  the rule live with `driver.sh hc eval 'hl.window_rule({…})'`, spawn the
  window through a small launcher script (`spawn` splits quoted
  arguments), and read `hc -j clients` after ~3 s: kitty maps at its own
  size first. The nested output is only ~792×474, so a big floater clamps
  to it (2026-10-14, Safe's unlock prompt).

- **`ewe-plugin … --no-restart` still touched the LIVE Hyprland** — the
  keybind writer runs `hyprctl reload` against
  `$HYPRLAND_INSTANCE_SIGNATURE`, and `set`/`place` poke `qs ipc plugins
  reload` on `$WAYLAND_DISPLAY`; the driver's install step inherited the
  host's values (2026-10-04: `HS_PLUGINS=1` reloaded the real session — no
  persistent change, but a live touch). The driver now runs every tool call
  as `env -u HYPRLAND_INSTANCE_SIGNATURE -u WAYLAND_DISPLAY ewe-plugin …`.
  **Rule for any wrapper: unset both before calling `ewe-plugin`.**
- **`ewe-plugin set/place` reloads nothing in the harness** — `qs` matches
  `plugins reload` by config path, so the poke never reaches `qs -p
  <checkout>`; use `driver.sh ipc plugins reload`. With the host display
  set it hits the live shell instead.
- **`HS_PLUGIN_DIRS` refuses `ewe.*` ids** (reserved) and the driver forces
  `EWE_PAYLOAD_PLUGINS=$REPO/plugins` — to test a first-party plugin from
  its repo, copy it into a private payload dir and use
  `HS_PAYLOAD=<dir> HS_PLUGINS=1` (or an `EWE_PLUGIN_TOOL` wrapper).
- **Two headless outputs must not share a position** — `HS_HEADLESS` puts
  SHOT at `1920x0`; a second headless output goes to `3840x0` or the shots
  overlap.
- **`wtype` cannot trigger binds in the nested compositor** unless
  `input:resolve_binds_by_sym = true`; a Super *tap* is `wtype -M logo -k
  Super_L -m logo`.
- **Headless screenshots of the Tauri UIs on this box** — Brave
  `--headless=new` hangs; the chrome-devtools MCP wants
  `/opt/google/chrome`. What works: **Helium** `--headless=new
  --ozone-platform=headless --virtual-time-budget=6000`, or a WebKit shot
  under a headless cage: `env -u WAYLAND_DISPLAY -u DISPLAY
  WLR_BACKENDS=headless WLR_LIBINPUT_NO_DEVICES=1 cage -- python3
  webkit-shot.py URL out.png` (WebKit2 GI; broadway is unusable for WebKit).
  ewe-settings' mocks are inline in `dev-mock.html`
  (`?addons=fresh|dock|legacy`, `?komble=0`).

- **`$(curl …)` drops the trailing newline** — a test that re-uploads "the
  same bytes" that way uploads different bytes. Use `curl -o file` +
  `--data-binary @file`.
- **`tests/ewe-conf-roundtrip.sh` fails on `user.lua` after a generator
  change** — its golden is THIS machine's live `generated/user.lua`, written
  by the installed (older) ewe-conf. Expected until the new build is
  deployed; run with `EWE_TEST_GEN=/nonexistent EWE_TEST_QS=/nonexistent`
  to check everything else.
- **No pointer injection in the harness** (`/dev/uinput` is root-only, no
  ydotool) — drive pin/lock/place through `ewe-plugin place` + `driver.sh
  ipc plugins reload`; move the pointer with `driver.sh hc dispatch
  'hl.dsp.cursor.move({ x = X, y = Y })'` (SHOT starts at x = 1920).
- **`pkill -f vite…` killed the calling shell** — the pattern was in its own
  command line; anchor it (`pkill -f "[v]ite --port N"`). The same for
  `pgrep -f`: it matches your own shell. Better: find the PID and check
  `readlink /proc/PID/exe` (the companion's `tests/island.sh down` does).
- **Headless Electron (castlabs) crashes with `--ozone-platform=headless`.**
  For a Playwright check of a page (the Safe window's dev mock, 2026-10-15),
  open a hidden window instead (`show: false`).

## Installer

- **`sudo /usr/share/ewe/install.sh` exits 2** — on purpose
  (`install.sh:38-50`): under sudo `$HOME` is `/root`, the desktop would
  install into root's home and the session entry would point there, so
  login dies silently. Run `bash /usr/share/ewe/install.sh --no-packages` as
  your user; it escalates itself where root is needed.
- **A single missing package must never abort the run** — installers
  warn-and-skip and return 0 (this was the root cause of a past "no
  greeter" failure). Don't regress `lib/pkg.sh`.
- **A plugin must never abort the ISO install** (ewe-os 0.13.0-beta) —
  the helper's `addons` verb and `ewe-install`'s `install_addons` report
  `!! add-on <id>: why` / `{"addon":id,"ok":false}` and exit 0; only a
  malformed id list or an unmounted target is an error.
- **Plugins in the target chroot** — run `ewe-plugin install <id>
  --no-restart` **as the new user** (`arch-chroot … runuser -u $u -- env -u
  HYPRLAND_INSTANCE_SIGNATURE -u WAYLAND_DISPLAY -u DBUS_SESSION_BUS_ADDRESS`):
  `--no-restart` keeps the tool away from `systemctl --user`, and the
  keybind writer only runs `hyprctl reload` when the signature is set.
  Prefer the copy `ewe-setup` just deployed (`~/.local/share/ewe/bin/
  ewe-plugin`) over `/usr/bin`'s. `ewe-setup` on a fresh home already ran
  `migrate --fresh` (marker = all ids considered, nothing installed), so
  installing picks afterwards migrates nothing — proven in a sandbox
  (`EWE_INSTALL_LIB=1 . ewe-install` sources only the functions; override
  `chroot_user`/`chroot_root`, set **`EWE_INSTALL_MNT`** — the script
  derives `MNT` from it, a plain `MNT=` export is overwritten).
- **The live ISO has no dock since ewe 0.25 unless `ewe-live-deploy`
  installs it** — a fresh account has no plugins; the live user gets
  `ewe.dock` (only that) so the pinned *Install ewe* has a surface. The
  installer also autostarts (`apps.startup`) and is first in the launcher
  (`apps.pinned` is still read by the core Launcher).
- **Everything through `run()`/`sudo_run()`** — direct `cp`/`ln`/`pacman`/
  `systemctl` in a phase breaks `--dry-run` honesty.
- **Hyprland config silently ignored** — Hyprland < 0.55 ignores Lua
  config (`VERSIONS` documents the floor).
- **Screen sharing / file pickers / app handoff silently fail** — the
  `hyprland-session.target` user unit (`BindsTo=graphical-session.target`)
  is missing or not enabled; it's what activates `xdg-desktop-portal` on a
  non-uwsm session. It is "the single most important step" of the install
  (MANUAL.md).

- **Blue text flashes on tty1 while the greeter loads and again right
  after login** (2026-09-20) — greetd hands the greeter its VT as stdio and
  cage runs wlroots at INFO, whose lines are bold blue on a tty. The
  `ewe-greeter` wrapper (phase 30) now clears the VT and logs to
  `$XDG_CACHE_HOME/greeter.log` (`/tmp/ewe-greeter/`). Before 0.25 a
  packaged install got the new wrapper only when `install.sh` (the system
  side) was re-run; **since 0.25 `pacman -Syu` refreshes the greeter wrapper
  (shipped as `system/greeter/ewe-greeter`), `shell.qml` and
  `theme-tokens.json` via the package's `post_upgrade`** where phase 30 had
  run before. Fonts, greetd `config.toml` and PAM still need `install.sh`
  (as the user, `--no-packages`). `uninstall.sh` never removes
  `/usr/local/bin/ewe-greeter` (open).
- **Anything with the old `#0a84ff` blue is stale** — the v3 default accent
  is `#eeb407`; `colorscheme.sh`'s fallback, `ewe-setup`, phase 60,
  kitty.conf and ewe-os's `os-release ANSI_COLOR` were updated 2026-09-20.

## VPN

- **"Only the VPN works" — no internet on home Wi-Fi without it.** DNS, not
  routing: `/etc/resolv.conf` was a plain file and Tailscale (MagicDNS)
  rewrote it to `nameserver 100.100.100.100`; resolved was disabled. Check
  `ls -l /etc/resolv.conf` (must → `/run/systemd/resolve/stub-resolv.conf`)
  and `resolvectl status`. Phase 30 (0.24.1-beta) enables resolved, drops
  `/etc/NetworkManager/conf.d/10-ewe-dns.conf` (`dns=systemd-resolved`) and
  relinks resolv.conf; phase 90 checks it.
- **Every L2TP profile fails with "The VPN service failed to start"** —
  strongSwan 6.1 (as Arch ships it) no longer speaks IKEv1, and L2TP/IPsec
  *is* IKEv1. The installer ships libreswan with `ikev1-policy=accept`;
  re-run `install.sh` (or `--check-only` to look) to swap the backend.
  See [[Phone and VPN]].

## The companion (RFC-007, 2026-10-14)

- **Shaun takes 5–8 s to answer with Claude Code** (before 0.3). Each
  question started `claude -p`, which loaded the user's own plugins, skills
  and MCP servers (~94k tokens) and took ~4 s to start. 0.3 runs it lean
  (`--disable-slash-commands --strict-mcp-config --setting-sources ""`)
  and warm (started on the first keystroke and after an answer): ~1 s.
  `--bare` is no fix: it refuses OAuth.
- **A `claude` process sits idle at ~190 MB** (0.3): the warm one waiting
  for a question. It goes after 3 idle minutes, or when the provider or
  model changes.
- **An offline answer picks the wrong topic** ("how do I use rsync to
  exclude a folder" → ewe Sync; "what is ewe-bt" → ewe). The pack's search
  treats a key phrase said whole as a confident match, and a one-word key
  is a phrase: ewe Sync's "folders" stems to "folder". Since 0.3, with no
  model, "how do I use <program>" goes to its manual first, a typo fix needs
  six letters ("rsync" is not "sync"), and a phrase never ends inside a
  hyphenated name. Probe a change with `QS="q1|q2" cargo test -p
  companion-core calibrate -- --ignored --nocapture`. Keep one spelling per
  key: "ewe-browser" and "ewe browser" count twice.
- **`cargo test` fails `every_shipped_feature_has_a_topic`** (0.3): an item
  in `knowledge/coverage.json` (a Settings page, `ewe-*` tool, app or
  built-in plugin) has no topic whose title or keys name it. Write the
  topic; never drop the item. Re-run `scripts/coverage.py` when ewe gains
  one (`--check` says the file is out of date; for the newest facts pass
  `--facts` a copy of `origin/main:ewe-facts.json`).
- **"What's new" talks about an older ewe**: `knowledge/news.md` has no
  "What's new in ewe X.Y" topic for the installed version
  (`/usr/share/ewe/VERSION`). `scripts/news.sh` lists the owed ones; write
  them by hand, in the user's words.
- **A word vanished from an answer** (an `<url>` in a topic showed as
  nothing): Qt guessed rich text. The island draws answers as plain text
  since `ewe.companion` 0.7.0; keep angle brackets out of a row's title
  anyway (the shell's `ListRow` is not the plugin's).
- **"wiki …" hangs or a dialog flashes**: `wiki-search` opens `dialog` when
  it is installed and waits on a terminal; Shaun sets `wiki_width` on every
  call. It also writes `/tmp/.wiki-search.$USER.tmp` (the tool's own file,
  shared with the user's searches). "Find arch-wiki-lite in Komble" means
  the dependency is missing (installed without its dependencies).
- **"man rsync" shows `--help`**: no `man-db` (an optdepend; the dev box has
  none). Programs on `lookup::NO_HELP` get neither.
- **"play this link" says a Vimeo or Netflix link is locked**: by design
  (DRM or a sign-in); ewe Player would show "This video is locked".
  `why_no_play` reads yt-dlp's `has_drm`.
- **"add japanese typing" opens ewe Settings instead of offering a
  command**: `typing_add` proposes `ewe-ime add <id>` only when `ewe-ime
  catalog` says nothing is missing (`installed`, `core`, `packages`);
  otherwise Keyboard and mouse → Add a language… installs it. Before ewe
  0.46 (no `ewe-ime`) it offers Updates.
- **A music search in the island harness shows the owner's library**: the
  harness daemon reads the real home. Set `EWE_MUSIC_DIR`, `XDG_CACHE_HOME`
  and `EWE_COMPANION_NOTES` in a scratch dir before `tests/island.sh up`.
- **"Remember my pin is …" was refused but stayed in the conversation**
  (before 0.3's release): the store refused it, but the user's words went
  into the history. A command line that `memory::looks_secret` is kept as a
  placeholder now (`tests/brain.sh` checks the next request).
- **A reminder's text came back changed** ("take a break" → "make a
  break", 0.3 before release): the typo pass touched free text. Everything
  after remind, remember, open, search, close, kill … is never corrected,
  and "lock" is out of the vocabulary so "look" never becomes it.
- **A CPU row offered Quit for Hyprland** (0.3 before release): the busiest
  programs included the compositor and the shell. `commands::SESSION`
  refuses them, so their rows carry no Quit. `pkill -x` matches the
  15-character process name; names with spaces are skipped.
- **`tokio::spawn` refuses a future "not `Send`"**: a `libc::tm` (it holds a
  raw pointer) lived across an `.await`. Read its fields into numbers
  first.
- **A fake process exits at once in CI** ("coreutils: unknown program"):
  the runner's coreutils is multi-call (uutils), so a renamed `sleep` dies.
  A fake process with a name is `python3` through a link of that name.
- **The window commands may be wrong on a live desktop**: never run on a
  live compositor by rule. Close (`{ window = "address:…" }`) and
  fullscreen's `action` arguments come from Hyprland 0.57.1's error
  strings; `windows::dispatch` counts only error-looking output as a
  failure. Check them on a real desktop before trusting a bug report.

- **The notch looks darker or greyer than the bar** (Glass on). From ewe 0.60
  that is as decided ([[Glass Everywhere — one slider, every surface]]): it blurs what is
  behind it, as the dock does; do not add `xray` back. Before 0.60: its blur
  rule lacks `xray`: the notch shows the window under it through the
  translucent ground, the bar shows the wallpaper. `ewe.companion` ≥ the
  2026-10-17 fix adds `xray = true` (`Service.applyBlur`). Measure, do not
  eyeball: a light window under the notch, then compare the bar's pixel with
  the notch's in a shot. The nested harness has no `user.lua`, so give the
  bar its blur by hand first (`driver.sh hc eval 'hl.layer_rule({ name =
  "ewe-bar-blur", match = { namespace = "^quickshell:(bar|dock)$" }, blur =
  true, ignore_alpha = 0.05 })'`). Re-registering a named layer rule without
  a field keeps the old value: restart the nested Hyprland to compare.
- **A 1-px line across the top of the notch** (darker in light mode,
  lighter in dark): a half-covered row of the notch's fill over the bar gets
  the whole xray blur under it. The fill is clipped at the bar's edge (a
  scissor, whole pixels); keep that clip.
- **`tests/island.sh restart` keeps the old daemon** after a rebuild
  (before 2026-10-17): the old process's exe link ends in " (deleted)", so
  the binary check missed it. Fixed in `daemon_pid`; on an old checkout,
  find the PID (`pgrep -x ewe-companiond`, check `readlink /proc/PID/exe`
  and its `EWE_COMPANION_SOCK`) and stop it.

- **No permission card ever appears.** Check the session's permission mode:
  in `bypassPermissions` (the owner's `defaultMode` on the dev machine)
  Claude fires no `PermissionRequest` at all. Questions, finished peeks and
  sessions still work. `claude --permission-mode default` or Shift+Tab.
- **A card shows, but Claude asks in the terminal anyway.** The island did
  not ack within 800 ms (`journalctl --user -u ewe-companion`: `no ack from
  the island`). Usually the overlay failed to compile: `driver.sh log` or
  the shell journal shows `ewe.companion/overlay: … Type … unavailable`.
- **The island is missing from the bar.** Its `screen` setting names an
  output that is not there: it falls back to the first screen since
  2026-10-14. In the nested harness with `HS_HEADLESS=1` the output is
  `SHOT`.
- **`bind …: path must be shorter than SUN_LEN`.** A Unix socket path is at
  most 108 bytes; put test sockets in `$XDG_RUNTIME_DIR`
  (`EWE_COMPANION_SOCK=$XDG_RUNTIME_DIR/ewe-companion-smoke.sock`).
- **Jump to terminal focuses nothing.** Hyprland 0.56 only takes
  `hl.dsp.focus({ window = "address:…" })` (the old `focuswindow pid:` is
  rejected). The daemon uses the signature the island sends in `env`. For
  the exact kitty tab, `$KITTY_LISTEN_ON` must be set in the agent's shell
  (ewe's `kitty.conf` from 2026-10-14).
- **The notch looks like clear glass.** (From ewe 0.60 the shell's own rule
  covers it: look at `generated/user.lua` for `^quickshell:.*$`.) Before: with Glass on (`bar_opacity` < 100)
  ewe blurs only `^quickshell:(bar|dock)$`; the plugin adds
  `ewe-companion-blur` for `quickshell:companion` through `hyprctl eval` at
  load and after each `configreloaded`. With `EWE_NO_BLUR=1` it adds none.
- **The chat answers "pick a provider".** The question was not about ewe
  (ewe questions are answered from the built-in knowledge pack with no
  provider). Komble → Plugins → Companion → Options → *Who answers
  questions*. Key providers then ask for the key in the notch (it goes to
  the keyring as `service ewe-companion provider <id>`); `claude-code` needs
  `claude` logged in once in a terminal.
- **The notch is gone.** Since P2.6 it shows only while something runs (an
  agent working or waiting, a card, a line, a question, game mode) or when
  opened: Super+A.
- **The notch blinks or stretches when it opens.** The window grew while it
  showed something (Hyprland stretches the old buffer). `Drop.qml` sizes
  the window first and comes out after; check nothing resizes it while
  `out` is true.
- **Something grows or jumps on hover.** A slot that holds text only on
  hover (the quick-action hint) must have an explicit width: a Qt Column
  skips zero-width children, so the empty slot collapses and the hover
  pushes everything down.
- **The home panel opens and shuts at once.** The focus grab started with
  the Exclusive keyboard and Hyprland cleared it; it must start a beat later
  (`grabTimer`).
- **"There is no app called … here."** The island looks the name up in the
  shell's desktop-entry index: a `.desktop` name, id, program, or whole
  words of the name. An app with no `.desktop` file (a bare binary) is not
  found; "the browser" and "file manager" follow `xdg-mime` (Settings →
  Default apps).
- **"Open a folder" opens a terminal.** Before 2026-10-14 it used
  `xdg-open`, which follows `inode/directory` and fell to kitty where
  nothing was set. It now launches the default file manager (`xdg-mime
  query default inode/directory`), else Files.
- **"I won't run …" in the chat.** `shell::assess` refused it: a machine
  killer, a partial upgrade, or a hand write to ewe.conf / `generated/`.
  The reason is in the line; the safe way (`sudo pacman -Syu`, `ewe-conf
  set`) is named there.
- **"That command is no longer waiting."** A proposal's token works once
  and for 15 minutes; ask again.
- **A command runs in the chat but finds no display or the wrong
  compositor.** The runner uses the daemon's environment (systemd's user
  environment) plus the island's `HYPRLAND_INSTANCE_SIGNATURE`; check
  `systemctl --user show-environment`.
- **An answer names the wrong page or label.** The knowledge pack lags ewe:
  fix `ewe-companion/knowledge/*.md` (`EWE_COMPANION_KNOWLEDGE=<dir>` loads
  an edited pack without a rebuild).
- **The chat history is model context** (P2.9). A reply's text goes into
  the next question, so anything that shows Safe's titles or usernames must
  set `Outcome::private` ("done", a count). `tests/canary.sh` fails
  otherwise — run it after any change near Safe, the conversation, logs or
  the store.
- **The browser the companion started closed when the daemon stopped.** An
  app a command line starts joins the caller's cgroup, so from
  `ewe-companiond`'s unit it dies with the unit. Acts (`search`, `open`,
  `play`, tab switches) go through the island (`do browser`); reads stay in
  the daemon.
- **"commands" opened as a web search in ewe browser.** ewe browser
  0.1.0-beta has no command line: `ewe-browser <verb>` opens the verb as a
  page. The companion asks `ewe-browser commands` only when the binary is a
  `#!` script (ewe-browser#3's wrapper); otherwise it opens a URL as before.
- **"I won't run …" for `ewe-safe read`, `op read`, `pass show` …** —
  refused on purpose: a run's output goes back into the conversation, so a
  command that prints a password manager's values never runs from the chat.
- **Tests must not reach the real Safe or browser:** point
  `EWE_COMPANION_SAFE` / `EWE_COMPANION_BROWSER` at `tests/fakes/`
  (`tests/island.sh` does). Since 0.2.0-beta the same holds for `nmcli`,
  `ewe-bt`, `qs`, `notify-send`, `ewe-theme` and `gio`: the test scripts
  put `tests/fakes` first on the daemon's `PATH` and refuse to run
  otherwise.
- **The daemon hung the first time a timer fired** (0.2.0-beta, before the
  release) — a rusqlite store guard lives to the end of its statement:
  `hub.store().list().into_iter().filter(|t| hub.store().remove(..))`
  locked the store's mutex twice on one thread. Bind the list with `let`
  first, then remove. Any `hub.store()` twice in one expression is the
  same bug.
- **"search men's shoes on zara" opened a plain web search** — the browser
  is older than 0.4.0-beta (no `site` in `commands`' schema) or answered
  `unknown-site`; the reply says so. "search gifts for mum" is meant to be
  a plain search ("search Y for X" needs a known site or a domain).
- **Test hooks in a scratch project, never in `~/.claude`:** hooks in the
  project's `.claude/settings.local.json` pointing at
  `target/debug/ewe-companion`; `EWE_COMPANION_HOOK_LOG=<file>` records the
  real payloads.

## Safe (RFC-008, phase 0 spike 2026-10-14)

Details and the rerun recipe: `ewe-safe/docs/SPIKE-0.md`.

- **Every password decrypts to garbage after a save**: quick-xml's
  `overlapped-lists` feature was on. It "fixes" files whose entry fields are
  not one contiguous block, but it breaks the order of protected values in
  the inner stream. ewe-safe's CI fails if anything in the dependency tree
  enables it. Such a file is opened read-only instead.
- **A deleted entry comes back after a sync**: it was removed with
  keepass-rs's plain `EntryMut::remove`, which records no `DeletedObjects`.
  Delete through the tracked path (`EntryTrack::remove`) or the recycle bin.
- **An edit from the other machine vanished in a merge**: keepass-rs's
  `_merge` (0.15.x) drops the older side instead of moving it to history,
  and skips attachments added to an existing entry. Safe owns its merge
  (`safe_core::merge`); don't switch back to `_merge`.
- **An attachment vanished from another item (or from history)**: stock
  keepass-rs 0.15.2 keeps no attachment back-references after a file is
  opened, so removing an attachment or an entry deleted a file another
  item still used. ewe-safe builds against the patched copy in
  `vendor/keepass/` (`PATCHED.md`) — never drop the patch before upstream
  fixes it.
- **A safe opens read-only with a reason**: the write guard found an element
  or attribute keepass-rs would drop on save (another app's extension). The
  guard is right; teach keepass-rs the element or keep it read-only.
- **The one-time code is wrong or the secret is refused**: keepass-rs's TOTP
  gives 8 digits and rejects unpadded base32; Safe computes codes itself
  (`safe_core::otp`).

### SSH hosts from the account — data, never code (ewe-conf, 2026-11-01)

- **A host with `ProxyCommand` (or `LocalCommand`, `Match`, `Include` …)
  doesn't come back on a second computer** — by design since the SSH-gate
  security review: `[network.ssh] hosts` travel through the account, so
  ewe-conf (`ssh_host_clean`, `SSH_NEVER_SYNC`) never adopts, stores or
  writes an option that runs something, and refuses a host or value with a
  newline. Your own lines keep them on the computer where you wrote them.
  Test: `ewe/tests/ewe-conf-network-test.sh` step 7. Branch
  `docs/safe-ssh-gate` (ewe), not released.

### Safe — 2026-10-15 (passkeys, SSH agent, CLI; Safe 0.2.0-beta)

- **Saving an edited login in the Safe window does nothing** (0.1.0-beta,
  released): `ItemEdit.svelte` shadowed `was` inside its own initializer, so
  every save threw `ReferenceError`. Fixed in Safe 0.2.0-beta (ewe-safe#12).
- **`ssh` ignores Safe's agent although `SSH_AUTH_SOCK` points at it** — an
  `IdentityAgent` line in `~/.ssh/config` (1Password's
  `~/.1password/agent.sock` on the owner's machine) wins over
  `SSH_AUTH_SOCK`. `ewe-safe ssh status` lists them (`ssh_config_agents`);
  replace that line with the one `ewe-safe ssh enable` prints. **Since Safe
  0.4.0-beta (building, `docs/GATE.md`)** `ssh enable` puts Safe's gate on
  top of `~/.ssh/config` (first value wins) and `ssh takeover` cleans the
  ewe.conf hosts — the owner's `work`/`work-proxy` had exactly this.
- **"Too many authentication failures" with Safe's agent** — the agent
  offers every key and the server stops after `MaxAuthTries` (6). Point the
  host at one key: `IdentityFile ~/.ssh/ewe-safe/key-<tag>.pub` +
  `IdentitiesOnly yes` (`ewe-safe ssh host set <alias> --key <id>`; Connect
  does it). Safe 0.4.0-beta.
- **After upgrading Safe the agent's socket is missing** — the socket unit
  gained a second `ListenStream`: `systemctl --user daemon-reload &&
  systemctl --user restart ewe-safe.socket` (this locks the safe). The
  package's `post_upgrade` prints it.
- **A passkey from Safe doesn't show in KeePassXC/KeePassDX, or theirs
  doesn't sign in Safe** — check the five `KPEX_PASSKEY_*` fields and their
  protected flags: the **credential id is protected** (KeePassXC and
  KeePassDX write it so; TRIO.md's first table said no). KeePassDX needs all
  five fields.
- **A merge test passes alone and fails in a run** — KDBX times have
  one-second steps; two edits in one second tie. Tests that need "newer"
  wait a second.
- **A password edited on two machines before they synced "went back"** —
  not lost: Safe's merge is per entry, newest wins, and the older version is
  in the item's history. Passkey fields merge on their own (#11, FORMAT.md
  rule 3a). See [[Open Questions]].
- **The release build's `check()` fails "nothing to save" but CI was
  green**: a test read the safe file's time right after an edit answered.
  An edit is in the cache when it answers; a local place's file gets it
  moments later, so on a slow builder the test caught that late write. Wait
  for `status.sync.pending` to clear (and the time to settle) before
  measuring a file (ewe-safe #16). The `v0.2.0-beta` tag moved for it
  (and for the next one), before any package was made.
- **The release build's `check()` fails "ssh-keygen: No such file or
  directory"**: the SSH agent's tests drive OpenSSH's own `ssh-add` and
  `ssh-keygen`, and the release container (archlinux:base-devel) has no
  openssh. The PKGBUILD lists `checkdepends=('openssh' 'git')` and
  release.yml installs openssh (ewe-safe #17). The host and CI have it, so
  only the release build failed: run a release's steps in an
  `archlinux:base-devel` container (podman) before tagging, not on the host.

### Safe — 2026-10-18 (login unlock, keyring repair, cards; Safe 0.3.0-beta)

- **"Enter the keyring password" at every start** — `~/.local/share/keyrings/default`
  names a second keyring (`Default_keyring`, made by the 2026-09-03 bug).
  PAM unlocks only `login`, apps use the `default` → locked → a prompt. On
  the owner's machine the same boot showed gnome-keyring dying on
  `gkd-secret-unlock.c:244 perform_next_unlock: assertion failed` (two apps
  asked at once) and the D-Bus-started replacement had no password. Fix:
  `ewe-safe keyring repair` (Safe 0.3.0+; copies everything into `login`,
  points `default` at it, deletes nothing). Check:
  `ewe-safe keyring status` → `needs_repair: false`.
- **A right login password is refused** by a `unix_chkpwd` check —
  pam_unix's helper reads a **NUL-ended** password; without the NUL it sees
  none. Use `safe_client::chkpwd`. A fake helper in tests won't catch this:
  make it read up to the NUL too.
- **Safe doesn't open at login although login unlock is on** — the carrier
  item is missing from `login` (it was locked when login unlock was turned
  on), or `login` didn't open at the greeter. Unlocking once with the login
  password stores it again; `secret-tool search application ewe-safe`.
- **A user D-Bus service file is ignored** — dbus-broker never re-reads
  service files on its own: call `org.freedesktop.DBus.ReloadConfig`.
  dbus-run-session sandboxes use dbus-daemon, so they don't show this.
- **An agent stopped while writing a PAM module** — a safety filter cut it
  off twice: code that takes the login password at the greeter and passes it
  on looks like a credential stealer out of context. The module is parked
  for the owner's review (`.wt/parked-pam/`); don't hand it to an agent
  again without the owner.
- **Screenshots of the Safe window's dev mock** — Brave headless dumps core
  here; puppeteer's `chrome-headless-shell` works
  (`~/.cache/puppeteer/chrome-headless-shell/…`, `--screenshot`,
  `--virtual-time-budget=4000`, `http://localhost:<vite>/?mock=1&…`).

## ewe browser (2026-10-15, e2e and Safe)

- **Chromium aborts: "Socket path too long"** in an e2e run — its
  singleton socket lives under `TMPDIR`; a long temp path breaks it. Use a
  short one (`TMPDIR=/tmp/x`).
- **Two e2e runs in sibling worktrees switch each other's window rule off**
  — give each run its own Hyprland rule: `EWE_TEST_RULE=<lua name>`.
- **The nested compositor's output shrank mid-run** when the host
  rearranged its windows — give the e2e nest a fixed-size output.
- **A stateful Playwright suite went strange after one failure** —
  Playwright re-runs `beforeAll` after a failure; such suites need serial
  mode.
- **The smoke bookmarks test fails offline** — it needs the network.
- **Gmail: "This browser version is no longer supported"** (2026-10-15) —
  pages saw the engine's Chromium major (152) while Chrome stable was 155,
  and Gmail supports the two newest. Chrome ships every two weeks since 153,
  so Electron always trails; the browser reports the schedule's current
  major instead (`identity.ts`, `preload/chrome-version.ts`). Check in a
  page: `navigator.userAgent` and `navigator.userAgentData.brands` must name
  the same major as chromiumdash's current stable; if not, the schedule
  constants in `identity.ts` drifted.
- **"Some clicks on a website do nothing"** (2026-10-16) — one patch of a
  page is dead: no hover, no click, for good, while the rest works. The
  page marked it `app-region: drag`; Electron reports a tab's drag regions
  to the frameless window, which swallows the input there (Chrome ignores
  the property on ordinary sites). ewe browser 0.2.2-beta forces `no-drag`
  as a user-origin `!important` sheet from the page preload. To check one:
  `getComputedStyle(el).getPropertyValue('-webkit-app-region')` in the page
  must say `no-drag`. Proving a click fix needs a real pointer (nested
  Hyprland + `ewe-companion/tests/vptr.py`): `sendInputEvent` skips the
  window's hit test. (The companion island's tall transparent window was
  ruled out the same day: its input mask is the notch alone, checked with
  clicks through it in every state.)
- **"Use a security key instead" hangs** — Electron's own WebAuthn has no
  window and ignores its timeout; 0.2.0-beta (ewe-browser#4) adds its own
  timeout. Not yet tried with a real key.

## ewe browser 0.4.0-beta (2026-10-18, wave 2)

- **A site never asks for the camera / notifications** — Electron reports
  **"denied"** for every permission it was not told to grant, so
  `navigator.permissions.query` and `Notification.permission` said denied
  and sites skipped their own "allow" step. The page preload patches
  `Permissions.prototype.query` and `Notification.permission` in the main
  world to `prompt` / `default` for the undecided kinds of that origin (the
  `ask` list of `ewe:privacy-frame`); a document keeps the values it
  started with until it reloads. Check in a page:
  `(await navigator.permissions.query({name: 'camera'})).state` must be
  `prompt` on a site with no decision ([[Site Permissions — ask per site]]).
- **A browser shortcut ate a web app's key** (review, 2026-10-18: Ctrl+U
  in Gmail opened the page source instead of underlining) —
  `before-input-event` runs **before** the page. The keys a web app may use
  (`PAGE_FIRST_SHORTCUTS`, `PAGE_FIRST_CHORDS`) are left to http(s) pages;
  the preload's capture `keydown` reports them after dispatch and main acts
  only when the page did not `preventDefault` (within 1 s). `app://` pages
  and the shell layers stay browser first. Tests send keys with
  `webContents.sendInputEvent` (Playwright's CDP keyboard bypasses
  `before-input-event`).
- **OpenSearch discovery is an SSRF vector** — a page names its own
  descriptor url, and the browser fetches it. Fetch only https on the
  default port, without credentials, on the page's registrable domain
  (private suffixes on, so one github.io tenant never speaks for another),
  never a local name or private address, `redirect: 'error'`, 64 KiB, 8 s;
  keep a template only if it is https on the page's own host or its
  `www.` (`acceptDescriptor`, `acceptTemplate`).
- **"Block third-party cookies" changed nothing** — Electron 44 has no
  cookie-settings API; the Chromium feature
  `ForceThirdPartyCookieBlockingEnabled` is appended to
  `--enable-features` at startup only (`bootstrap()`, from `settings.json`
  read synchronously). The change applies after a restart, and Settings
  says so. To check: a cross-site iframe's `Set-Cookie` (`SameSite=None;
  Secure`) must not be stored.
- **Location allowed, but no position** — Electron on Linux has no location
  provider (it needs a Google API key); expected, and the prompt says so.
- **Four fingers do nothing in ewe browser** — the browser is older than
  0.4.0-beta (`ewe-browser workspace next` answers `unknown-verb`), or ewe
  is older than 0.30.0-beta; see also the gesture entry under *Shell / QML*.
- **A password-manager extension "is off"** (toast "… is off: Safe fills
  passwords") — refused on purpose ([[Browser Passwords — Safe only]]);
  its files stay in `<userData>/Extensions`, not listed in Settings.

## Overview and dock (2026-10-23)

- **Every window shows twice while the Overview flies** — the wallpaper
  patches under each window's real rectangle are missing or misplaced
  (`lastIpcObject.at` minus the monitor's `x/y`); see
  [[Overview Spreads the Windows]].
- **The Overview's windows re-arrange when the workspace strip opens** —
  something re-ran the spread with the smaller field; the strip must only
  scale the card layer (one `Scale` transform), never change the layout.
- **The dock's Downloads button never appears** although the browser
  downloaded — a FileView cannot watch a file that does not exist yet;
  `Downloads.qml` re-tries every 5 s while `downloads.json` is missing.
  Check `$XDG_CONFIG_HOME/ewe-browser/downloads.json` exists. **No progress
  while it runs, only when it ends** — ewe browser older than 0.5.2-beta wrote
  the file through a trailing debounce (fixed: throttled). A download
  stuck "running" after a browser crash clears on the browser's next start
  (it rewrites `progressing` as `interrupted`).
- **Minimized tiles are app icons, not pictures** (the icon on black) —
  Hyprland 0.57 refuses a toplevel capture of a window on a hidden special
  workspace: `qs log` says `Ending recording due to screencopy failure`
  (0.56 still rendered it). Since Dock 1.8.0 / ewe 0.57.2 the picture is
  taken BEFORE the move (Super+Z → `ewe.dock:minimize` → the dock claims,
  grabs, moves — [[Dock Plugin]]). Still icons: the window went to
  `special:minimized` some other way (a script's own move; a hyprland.lua
  from before 0.57.2 — `hyprctl binds` shows Z as `HL.Dispatcher(move)`,
  not a function), the dock is not on screen, the toplevel has no Wayland
  handle, or no frame came within `shotWait` (250 ms). Reproduce in the
  nest: `hc eval` the Super+Z block with `hl.bind(...)` turned into a
  global function, then `hc dispatch 'function() <it>() end'`.
- **Window tiles crowd their workspace box at Text size 130 %** — the
  tiles were sized from `control-*`, which Text size grows, while the dock
  cell does not; since Dock 1.8.0 they come from the cell (`tileInset`).
- **A minimized tile changed shape** — Hyprland tiles `special:minimized`
  like any workspace, so a minimized window is resized as others join it;
  the tile keeps the aspect captured with its picture (`thumbs[addr].aspect`),
  never the window's current size.
- **Restarting only the nested shell** — never find its pid with
  `pgrep -n -x qs`: that can be the LIVE shell, and `driver.sh down` kills
  the state file's `QS_PID`. Pick the qs whose environ has the nest's
  `WAYLAND_DISPLAY` (and `HOME=/tmp/hs-driver/home`). The first click
  after `vptr` starts is dropped; click again.
- **Testing pointer moves in the run-ewe nest** — the promo's `vptr`
  (`promo/capture2/vptr`) maps commands onto a 1920×1080 frame whatever the
  output is: scale X by 1920/width and Y by 1080/height, and pass the
  button (`down left`) explicitly.

## Workspaces on several displays (2026-10-23)

- **A display shows "11" instead of "1"** — something shows a raw Hyprland
  id; use `Globals.wsNumber(id)` / `Shell.workspaceNumber(id)`
  ([[Workspaces Per Display]]).
- **Shared mode: the other display does not follow** — `_G.ewe_workspaces_mode`
  is not "shared" in the compositor (`generated/user.lua`, then `hyprctl
  reload`), or the switch never fired `workspace.active`.
- **Hyprland segfaults on `--verify-config` / at a reload** — an `hl.timer`
  started from `config.reloaded` (it fires during the first parse, before the
  event loop). Settle at once there.
- **Testing two displays without hardware** — in the run-ewe nest
  `hyprctl output create headless HEADLESS-2` adds one (`output remove` unplugs
  it); `HS_EXTRA_LUA` appends Lua (e.g. `require` the repo's workspaces.lua
  with `package.path` set) to the minimal config; Lua can write probe output
  with `io.open` through `hyprctl eval`.

## Theming

- **A colour ignores the accent** — a raw literal in QML; only tokens
  allowed (rule 8).
- **A `control*` got double-grown** — never wrap a `control*` in
  `Theme.grow()`; it has grown already.
- **GTK stays light while the shell is dark** — `colorscheme.sh` is
  `set -u` (not `-e`) on purpose; a stray non-zero line must not abort
  before all files are written. Check the log it prints.
- **A Tauri app's dialog blinks as it opens** (Komble Options, 2026-10-11):
  WebKitGTK puts an `opacity` animation on a GPU layer and, tearing it
  down when the animation ends, sometimes presents one frame without the
  dialog and the scrim. Komble 0.20.1: dialogs open in place, the scrim
  animates `background-color` — never animate `opacity`/`transform` on a
  full-window overlay there. To SEE it: the app's `dev-mock.html` in a
  WebKit2 4.1 window inside `WLR_BACKENDS=headless cage`, `grim` in a loop,
  per-frame brightness (Chromium never shows it). ewe-settings and
  ewe-sync carry the same `.ewe-dialog[data-state="open"]` fade.
- **A closed Tauri window still leaves `WebKitWebProcess` (~90 MB) behind**
  (ewe-sync / Komble, 2026-11-19): destroying the window finalises the
  `WebKitWebView` (checked with a weak ref), but WebKitGTK 2.54 parks the
  page-less web process in its process cache for up to 30 min and a new
  window gets a fresh one anyway — so idle RAM did not fall after close.
  There is no env knob any more (`WEBKIT_USE_SINGLE_WEB_PROCESS` is gone).
  Fix: `webview.with_webview(|w| w.inner().terminate_web_process())` from
  inside `WindowEvent::CloseRequested` (it runs synchronously on the main
  thread before the teardown), then `malloc_trim(0)` a few seconds after
  `Destroyed` (~20 MB back). `WebKitNetworkProcess` (~13 MB) stays: Tauri
  keeps the web context for the app's lifetime on Linux (tauri#14626).
  Measure with the sum of `Pss` over `/proc/<pid>/smaps_rollup` of the
  app's process tree; close a window in headless cage with a tiny
  wlr-foreign-toplevel client (cage speaks it; nested Hyprland does not
  start under cage — xdg_wm_base v6 vs v5).

## ~/Nextcloud "configured, not mounted"; files sync twice (2026-10-31)

**Seen:** `ewe-files status` → `configured: true, mounted: false` forever,
while `~/Nextcloud` was full of files — the official Nextcloud desktop app
(`nextcloud --background`, its own autostart) was syncing it, and rclone
refuses a non-empty mountpoint. ewe-sync's old "Get started" card would have
put a THIRD engine there. **Now:** `ewe-files` reports `occupied`/`synced`
and never mounts over files; ewe-sync lists the app's folders as connected,
refuses a pair on them, and *Folders → Let ewe-sync take over* quits the app,
moves its autostart entry to `~/.local/state/ewe/nextcloud-app/` and syncs
the same folders. Check `~/.local/state/ewe/sync-folders.json` — every
engine is in it. [[Sync — sign in once, everything follows]]

## A Tauri app's release build fails "Found version mismatched Tauri packages" (2026-10-31)

**Seen:** ewe-sync's `v0.15.0-beta` package build (makepkg → `npm run tauri
build`) failed while the PR's CI was green. `npm install
@tauri-apps/plugin-dialog` had let the `^` ranges float: `@tauri-apps/api`
2.12.4 against the `tauri` crate 2.11.5, `plugin-dialog` 2.8.4 against
`tauri-plugin-dialog` 2.7.3 — `tauri build` refuses any major.minor
difference, and PR CI only runs `npm run build` + clippy. **Fix:** pin
`@tauri-apps/*` with `~` to the crates' major.minor (ewe-sync#9); ewe-sync's
CI now checks package-lock vs Cargo.lock. Before tagging a Tauri app after
adding a plugin, run the release build itself (`npm run tauri build --
--no-bundle`) — the dev build skips the check. The unreleased tag was moved
to the fix (no release had been made).

## "The cable is connected but there's no internet" (2026-11-01)

**Seen (owner's work PC, ewe 0.35.2, Intel `igc`):** 28 Oct 18:15 the kernel
OOM-killed ewe browser — **no swap at all** (phase 60 wrote the zram config
only on laptops) — Tailscale's relay timed out, resolved flushed. After two
reboots the cable had a link (at **100 Mb/s** on a 2.5G port) but **DHCP never
answered**: `ip-config-unavailable` every 45 s, then NetworkManager **blocks the
connection for 5 minutes after 4 failures**; the lease came at 18:38, right
after a block. The bar knew only "ethernet connected or not". **Check:**
`journalctl -b -1 -u NetworkManager | grep -E 'enp|dhcp4'`, `cat
/sys/class/net/<dev>/speed`, `swapon --show`, `nmcli -t -f CONNECTIVITY
general`. **Now:** `20-ewe-wired.conf` (a cable keeps asking, never fails
into the block), honest Quick Settings states (waiting for an address · N
min / no internet / sign in / 100 Mb/s hint) + Reconnect, zram everywhere.
Also seen there: a Btrfs checksum error (ino 1227510) — `btrfs scrub`.
The owner's laptop dock (RTL8153, `r8152`) never reported a carrier on any
boot since 18 Oct — if a cable is in it, it's the dock or the cable.
[[RFC-009 — ewe Remote]]

## Tailscale "breaks the internet" / drops after resume or a VPN (2026-11-01)

**Seen (owner's laptop):** in a month, 44 `no-derp-connection` and 34
`captive-portal-detected` health errors, clustered at resume and at the work
L2TP VPN's start (it takes the default route + DNS); the work network blocks
UDP (`netcheck: UDP is blocked`), so Tailscale rides its relays over 443.
**Check:** `journalctl -u tailscaled | grep 'health(warnable'`, `tailscale
status --json | jq .Health`, `tailscale debug prefs` (ExitNodeID — an
offline exit node takes ALL traffic down; RouteAll — an accepted subnet
route can swallow a `192.168.1.0/24` LAN, and home and work both use it).
**Now:** `ewe-tailscale status` + Quick Settings show health, relay-only and
the exit node (one click off); ewe's setup sets `--accept-routes=false`.

## The UI revamp's build lessons (2026-11-01)

- **`node --test <dir>/` fails on Node 22** ("Cannot find module …/tests") but
  passes on Node 26 — ewe Safe's new `npm test` went red in CI. Name the files
  (`node --test tests/ui.test.js`) or a glob.
- **mise's node shim refuses to run under a test's temp `HOME`** — put
  `~/.local/share/mise/installs/node/lts/bin` first on `PATH` (ewe-sync's
  `tests/*.sh` "frontend builds" step). Rust under a temp HOME needs
  `RUSTUP_HOME`/`CARGO_HOME` pointed at the real ones.
- **A Tauri `productName` with a space renames nothing that matters**: the
  binary, app id and window class come from the crate name — "ewe Settings" is
  still class `ewe-settings`. Never match a window by title (see
  [[Contracts and Public API]] → App names).
- **QML: never bind a size to a Row's implicit width that depends on that size**
  — Quick settings' account plate spun the shell at 100 % CPU.
- **Test notifications into the nest only:** `HS_PRIVATE_BUS=1` +
  `driver.sh notify …`; the host bus would put them on the real desktop.
- **Vendored-only fixes get lost:** ewe 0.35.2 patched `plugins/ewe.dock` but not
  `ewe-plugin-dock`; a `vendor-plugins.sh --clone` would have dropped it (Dock
  1.3.1 upstreamed it). Before vendoring, diff each `plugins/<id>` against its
  recorded commit.
- **Headless Brave on this box** works with `env -u WAYLAND_DISPLAY -u DISPLAY
  brave --headless=new --ozone-platform=headless`, one warm profile, runs in
  sequence (parallel or fresh profiles hang); `--screenshot` hangs — drive it
  over the DevTools protocol.

## "Safe asks Allow all the time" (2026-11-04)

**Seen:** the log says `ssh (its file can't be seen) (not a system program)` for
every program, including `git` and `systemd`, and every signature asks. **Cause:**
a mount-namespace directive in a **user** unit (`PrivateTmp=`, `ProtectSystem=`,
…) puts the service in its own user namespace, and the kernel then hides
`/proc/<pid>/exe` of everything outside it (`ptrace_may_access`). `comm` and
`stat` still work, so nothing looks broken. **Check:** `readlink
/proc/$(systemctl --user show -p MainPID --value ewe-safe.service)/ns/user`
against `/proc/self/ns/user`: they must match. **Lesson for any ewe user unit:**
these directives aren't free, and a test outside systemd can't catch this. Run
the unit's directives through `systemd-run --user` when a daemon looks at other
processes.

## "<computer> can't be reached" while plain ssh works (2026-11-05)

**Symptom:** after a reboot, a computer that only joins others says its paired
computer can't be reached: the browser's remote workspace shows that page, and
the terminal says "Not connected. Trying again..." forever. Plain `ssh` to the
same computer works, and the shared computer is fine. **Cause:** `ewe-remote`'s
runtime directory (`$XDG_RUNTIME_DIR/ewe-remote`) is on tmpfs, and only sharing
and pairing made it. `tunnel` then failed opening its log (`error: internal`,
`FileNotFoundError`, which the browser shows under the same headline as a real
network failure), and `ssh -F` logged in, then exited 255 at `unix_listener:
cannot bind to path` because the generated `ControlPath` lived in that directory.
**Check:** `ls -d /run/user/$UID/ewe-remote`, then `ewe-remote tunnel <name>`.
**Fixed:** `main()` makes the directory for every verb, and the `ControlPath` sits
beside it, so `ssh -F` needs no earlier `ewe-remote` call. **Lesson:** a file that
survives a reboot can't point at a directory that doesn't, and a test that pairs
and connects in one sitting can't see this. `tests/ewe-remote-test.sh` now empties
the runtime directory between the steps.

## The browser's Recent keeps reappearing; ewe Sync runs `ewe-conf` all day (2026-11-05)

**Symptom:** Home's Recent cards blink every 2 to 3 seconds. **Cause, two bugs:**
`ewe-sync`'s `watch_conf` watched `~/.config/ewe` and ran `ewe-conf get`, and the
`notify` crate reports `OPEN` too (`WatchMask::OPEN` in its inotify backend), so
reading `ewe.conf` woke the watcher: forever, every 2.3 s (the 2 s debounce plus the
tool's run time), with two Python processes and a `pgrep` each round and a rewrite of
`sync-folders.json` where only `updated_at` moved. And Home's `<For>` got new objects
on every refresh, so it rebuilt every card and replayed the entrance. **Check:** watch
that file's mtime, and sample the children of `ewe-sync` for `ewe-conf get sync.folders`.
**Fixed:** ewe-sync 0.16.1 `is_real_change` (both watchers ignore every access event
except a close after writing); ewe browser 0.8.2 announces `folders` only when the
snapshot says something new, and reconciles Recent by key. **Lessons:** a `notify`
watcher that reads what it watches wakes itself, so filter by event kind. And
`Close(Write)` is an access event too, so don't drop all of them. A test of events
must wait for them to stop: a write reports its own open first.

## "ewe uses too much RAM" / Chrome opens slowly (2026-11-08)

**Symptom:** the memory meter read ~12 GB used on an idle 30 GB laptop; Chrome took
over a second to open. **Causes, measured:** (1) `GPUReclaim` in `/proc/meminfo` — the
xe/TTM pool of freed GPU buffers, 4.47 GB, outside `MemAvailable` (it fell to 62 MB on
its own once memory was needed); (2) Chrome was a Komble AppImage — FUSE mount and
decompression per launch, 1.1–1.3 s vs 0.5 s unpacked; (3) idle churn: 11 `hyprctl`
per focus change (kb-per-window), a 1.5 s sysmon tick with 4 forks, two `nmcli
monitor`, a 30 s global-shortcut sync, ewe Sync's hidden page polling every 30 s.
**Check:** `grep -E 'MemAvailable|GPU' /proc/meminfo`; PSS per program (the loop in
`ewe/docs/TROUBLESHOOTING.md`); a child sweep of `/proc/<pid>/task/*/children` at
30 ms catches the spawns (a 100 ms `pgrep` loop misses a 5 ms `sh`). **Fixed:** ewe 0.41,
Komble 0.22, ewe Sync 0.16.2, System monitor 2.0.1, VPN 1.0.3 ([[Roadmap and Status]]).
**Lessons:** Qt's pixmap cache keys on `fillMode` too (the provider options), so a warm
`Image` must match the drawing one in url, `sourceSize` AND `fillMode`. A Chrome you
start with `gio launch` and close with `hyprctl closewindow` can keep running — time
launches with a throwaway profile and kill the browser process by its profile path
after. `dbus-run-session` starts a second `xdg-desktop-portal-hyprland` on the live
compositor (it exits with the bus); `ewe-cloud status` waits ~10 s for a keyring that
the sandbox bus does not have. Testing in `/tmp` costs RAM (tmpfs) — and a deleted
file stays resident while a process holds it.

## Chinese, Japanese or Korean text shows as boxes (2026-11-08)

**Symptom:** CJK characters drew as hex boxes everywhere (shell, apps, browser).
**Cause:** no CJK font was installed at all — `packages/common.list` had
`noto-fonts` (no CJK) and nothing else; `fc-list :lang=zh` was empty. **Fixed (ewe
0.42):** `adobe-source-han-sans-otc-fonts` (the Noto Sans CJK design, 112 MB vs
299 MB, no serif) becomes an `ewe` dependency, and `dotfiles/fontconfig/fonts.conf`
+ `system/fontconfig/60-ewe-geist.conf` put **Source Han Sans SC** after Geist and
Noto Sans Georgian, with rules that put `Source Han Sans` (JP), `… K`, `… TC`,
`… HC` first for `lang` ja / ko / zh-tw / zh-hk. **Check without installing:**
download the package into a scratch dir and point `FONTCONFIG_FILE` at a config
that includes `/etc/fonts/conf.d/*` with the repo's `fonts.conf` in place of
`50-user.conf`; `fc-match 'Geist:lang=ja:charset=3042'` and a `pango-view
--no-display -o x.png` render show it. **Trap:** in a **monospace** context
fontconfig 2.18 prefers the one cut it classes as monospace (`genericfamily` 3),
the half-width **HW SC**, whatever the language — kana and hangul are right, a
shared Han character keeps its Simplified shape. The family names in the OTC are
`Source Han Sans` (Japanese), `… K`, `… SC`, `… TC`, `… HC` (+ `HW` cuts) —
not `… JP`/`… KR`, which are the subset OTFs' names.

## "Game mode does nothing" (2026-11-08)

**Symptom:** the owner's game mode (Shaun's, then) changed nothing a game could
feel. **Cause:** GameMode's polkit rule allows its helpers only to the
`gamemode` group, which no ewe installer adds anyone to — `journalctl --user -u
gamemoded` shows `pkexec … Not authorized` for `cpugovctl set performance` and
`procsysctl split_lock_mitigate`. What did run: DND and animations off. **Fixed
(ewe 0.42):** `system/tuning/70-ewe-gamemode.rules` (wheel), and game mode moved
into the desktop as `ewe-game` with an Ultra level ([[Game Mode — one, owned by
the desktop]]). **Trap:** RAPL energy (`/sys/class/powercap/intel-rapl*/energy_uj`)
is root-only, so GameMode's own iGPU governor logic is blind — once allowed, its
default would pin an integrated-GPU laptop's CPU at full speed; `ewe-game setup`
writes `desiredgov` = the current governor there. **Test without touching the
machine:** `tests/ewe-game-test.sh` (fakes for hyprctl, busctl, systemctl,
gamemoded, a fake /proc and /sys); in the nest, `EWE_GAME_TOOL=<wrapper>` with
the same fakes on PATH and `EWE_GAME_NO_SCOPE=1` — a real toggle there would set
the REAL power profile, stop the REAL ewe Sync and kill the REAL browser.

## The polish pass (2026-11-19, ewe 0.43)

- **A rule-placed window still pulled the view with `follow = false`.** Hyprland focuses
  a new window when it maps and switches to its workspace to do it. Quiet placement is a
  static `no_initial_focus` rule; ewe focuses the window itself on `window.open` when the
  user launched it ([[Who May Move You — launches, toasts and activation]]).
- **Static rules and tags:** a rule matches a tag that an EARLIER rule set in the same
  pass (`ewe-ws-quiet-N` after the generated `windowrules.lua`), by the exact tag only (a
  pattern never matched); a tag added from `window.open_early` comes too late, and
  `hl.dsp.window.set_prop` cannot set a static prop such as `no_initial_focus`.
- **`hl.dispatch` takes a Lua function**, so the shell runs compositor Lua with no process:
  `Hyprland.dispatch('function() … end')`. Globals persist between dispatches; `hyprctl
  eval` prints nothing back. `Hyprland --verify-config --config <file>` parses the whole
  Lua config and DOES report unknown config keys and rule fields — use it before a release.
- **The nest is not ewe's compositor config** (`hypr-min.lua`): to test `workspaces.lua`
  there, `driver.sh hc eval 'package.path = "<repo>/dotfiles/hypr/?.lua;" .. package.path;
  require("workspaces").setup()'`, then `hc output create headless X` / `output remove X`
  so its settle pass assigns the displays.
- **The nest changed the owner's real cursor.** It shares the host's session bus, and
  Hyprland's `cursor.sync_gsettings_theme` (default on) wrote the nest's startup cursor into
  the live `org.gnome.desktop.interface cursor-theme` (black → white). The driver turns the
  sync off since 0.43 — but an agent worktree branched from an OLDER commit runs the old
  driver: check `gsettings get … cursor-theme` after parallel nests.
- **Quickshell 0.3.2:** `HyprlandToplevel.urgent` is declared but never raised (track the
  raw `urgent` / `activewindowv2` / `closewindow` events); `Notification.expireTimeout`
  arrives in MILLISECONDS despite the docs. `notify-send` with `-A` blocks until an action
  is chosen — background it in a test.
- **Files' "Open in Terminal" does nothing:** cinnamon-desktop 6.8's schema default is
  `velocitty`; ewe's dconf system db (kitty) reached only install.sh machines until 0.43.
- **Merging parallel agent worktrees:** `git apply --3way` refuses files whose index
  differs from the working tree; export with `git add -N . && git diff`, apply plainly or
  with `--reject`, resolve the rejects (manifest versions: keep the higher bump).

## ewe's own apps and the package diet (2026-11-19, ewe 0.44 / ewe-apps 0.1)

- **"Why is `nvidia-utils` on my Intel laptop?"** `zed` depends on the virtual
  `vulkan-driver`; `pacman -S ewe` ran before the installer's GPU phase, and with no
  provider installed pacman takes the first alphabetical one — `nvidia-utils` (1 GB,
  **blacklists nouveau** — the live ISO then had no GPU driver on NVIDIA, which is why
  `nvidia-open` rode along). **Check:** `pacman -Qi nvidia-utils` → *Required By: zed*, or
  `pacman -Sp --print-format %n ewe | grep nvidia` against a fresh database. **Fixed:**
  `vulkan-swrast` first in the `ewe` depends, in `common.list` and the ISO list; the
  publish gate blacklists `nvidia-utils` ([[The Package Diet]]). **Lesson:** every virtual
  dependency (`vulkan-driver`, `jack`, `ttf-font` …) needs an explicit provider *before*
  the package that asks, or the gate must name the wrong provider.
- **A closed Tauri window's `WebKitWebProcess` (~90 MB) stays for 30 min** — WebKitGTK
  2.54 caches page-less web processes; `terminate_web_process()` from
  `CloseRequested`, then `malloc_trim(0)`; the network process (~13 MB) stays for the
  app's life (details above, [[Apps Are Not Resident]]).
- **`notify` reports `OPEN` events** — a watcher that reads what it watches wakes itself
  (ewe-sync 0.16.1, and again in ewe-apps): drop `EventKind::Access` except
  `Close(Write)` (the 2026-11-05 entry above).
- **"Load failed" from pdf.js in a Tauri window:** WebKitGTK refuses a **module worker
  from `tauri://`**. Bundle pdf.js's worker into the main bundle; pdf.js uses
  `globalThis.pdfjsWorker` when it is already there (ewe Viewer).
- **DOM `drop` never fires in a Tauri window:** Tauri's drag-drop handler returns true
  for any uri-list drop and swallows it. Handle drops from `onDragDropEvent` by
  hit-testing `[data-drop]` under the pointer; keep DOM `dragover` for the highlight and
  DOM `drop` as a deduped fallback (ewe Files).
- **`fetch()` to the loopback media server fails with a bare "Load failed"** while
  `<img>`/`<video>` work: the webview origin is `tauri://localhost`, the server
  `http://127.0.0.1` — CORS. The server must **echo the app's own origins** (never `*`
  with a token in play), answer the `Range` preflight (OPTIONS 204) and expose
  `Content-Range`/`Accept-Ranges`/`ETag` (ewe Viewer's text, PDF, book and sheet loads).
- **`tauri build` refuses "version mismatched Tauri packages"** — pin the npm
  `@tauri-apps/api` and `@tauri-apps/cli` to the crate's major.minor (2.12.x);
  pinning the crate alone does not work (the 2026-10-31 entry, again in ewe-apps).
- **`du` says the icon theme is 416 MiB (1.9 GB on btrfs):** Reversal's 24 colour variants
  are full copies differing in ~285 of ~10,660 files. `hardlink -q -c usr/share/icons` in
  the PKGBUILD → ~14 MiB; icon loaders see regular files. **Check:** `pacman -Qi
  reversal-icon-theme` → *Installed Size*.
- **WebKitGTK publishes its own MPRIS player** (`org.mpris.MediaPlayer2.org.webkit.app-<hash>.Sandboxed.instance-N`)
  beside ewe Player's `org.mpris.MediaPlayer2.ewe-player`: the shell's now-playing
  shows two players until it skips `org.webkit.*` (open in ewe 0.44).
- **Videos with audio (5–20 MB) never start in a WebKitGTK `<video>`:** WebKit's media
  download buffer; ewe Player sets `WPE_SHELL_MEDIA_DISK_CACHE_SIZE_BYTES=536870912`,
  `…_NSEC=600000000000`, `WEBKIT_GST_ENABLE_HLS_SUPPORT=1`,
  `WEBKIT_GST_ENABLE_DASH_SUPPORT=1` (only if unset). MPEG-4 Part 2, WMV/WMA, ALAC, AC-3,
  DTS need `gst-libav`: `gst-inspect-1.0 avdec_h264` is phase 90's codec check.
- **"Show in folder" from another app opens Nemo, not Files:** while Files is closed nobody owns D-Bus
  `org.freedesktop.FileManager1`, and D-Bus starts the program registered for it: Nemo, on a computer
  that had ewe before 0.44. Since ewe 0.61 `ewe-show-in-files` answers per user; check
  `~/.local/share/dbus-1/services/org.freedesktop.FileManager1.service`. `ewe-tidy review` removes the
  old apps ([[One Files — what nothing uses goes]]).
- **A start-up app or shortcut works on one computer and not on another** (ewe 0.61): it came
  with the account and is held. `ewe-conf held` lists it, `ewe-conf allow --all` or Settings → Startup
  apps lets it in ([[The Account Sends Data, Never Code]]).
- **`<b>` or an empty gap in a title, a song, a file name:** a QML `Text` without `textFormat` guesses,
  reads HTML and fetches its pictures. Say `Text.PlainText`; the shell's `Text*` components do. And a
  notification server that draws plain text must not claim `bodyMarkupSupported`: apps then escape
  their text and "Q&A" arrives as "Q&amp;A".
- **An app ignores Geist though `fc-list` shows it:** it reads the font folders itself and cannot open a
  woff2 (Zed: `failed to load font … no font found` in `~/.local/share/zed/logs/Zed.log`). The TTF cuts
  in `dotfiles/quickshell/fonts/geist-ttf/` are for those.
- **pacman's "Required By" is not an answer to "can this go?":** it names every package that needs any
  of the things this one provides. Ask `pacman -Rsp --print-format %n <names>`.
- **A PDF still opens in Zathura after the upgrade:** the one-time take-over
  (`_mime_take`) moves only an explicit default that *is* the old app and only once —
  marker `~/.local/state/ewe/default-apps-0.44.done`; delete it and run `ewe-setup`
  again, or pick the app in ewe Settings → Default apps (the rows Document viewer /
  Music player / Archives are new in 0.24).
- **Nemo's "Open in Terminal" ran `velocitty` even after 0.43:** 0.43's dconf file wrote
  `/org/cinnamon/desktop/default-applications/terminal/` — **the path is not the schema
  id**; Nemo reads `/org/cinnamon/desktop/applications/terminal` `exec` + `exec-arg`.
  0.44 writes `exec='ewe-terminal-here'`, `exec-arg='-e'`; check with `gsettings get
  org.cinnamon.desktop.default-applications.terminal exec`.
- **`ewe-cloud login` answers `unauthorized` with `browser: true`** for a correct
  password: the account has two-step verification or single sign-on — the OCS exchange
  cannot do those; use *Sign in with the browser instead* (Login Flow v2). `redirected`
  means the typed server answered with a redirect — the password is **not** sent on;
  type the final address.
- **Measuring the apps' memory:** sum `Pss` over `/proc/<pid>/smaps_rollup` of the
  process tree (ewe Files ~213 MB PSS / 540 MB RSS, ewe Player ~189 MB PSS) — RSS
  double-counts WebKit's shared pages.

## The milestone polish (2026-11-20, ewe 0.45)

- **"The external monitor goes black for a second when something goes fullscreen"**
  (+ Hyprland's notice *"Monitor DP-1: wide color gamut is enabled but the display is not
  in 10-bit mode"*): Hyprland's `render:cm_auto_hdr` (default 1) switched the output's
  colour management for a fullscreen client asking for HDR / wide gamut, so the output
  was committed again. Check `hyprctl getoption render:cm_auto_hdr` (0 from 0.45 →
  [[No Automatic HDR]]); the aquamarine log shows `Modesetting DP-1 …` twice with no
  hotplug when it happens.
- **"Now playing lists the same song twice" / the wrong player:** WebKitGTK publishes
  `org.mpris.MediaPlayer2.org.webkit.*` beside the app's own entry (ewe Player is both).
  Music 1.1.0's `MprisPick` takes a WebKit entry only when nothing else qualifies (by
  `dbusName`). Shaun's `NowPlaying` (ewe-plugin-companion) still lacks the filter.
- **The clipboard says "cliphist isn't installed" on a fresh install:** `cliphist list`
  exits 1 with "please store something first" until the first copy. Clipboard 1.3.0
  runs `command -v cliphist || exit 127; cliphist list` and says "isn't installed" only
  on 127.
- **A row's grey icon tile vanished on hover** (Komble, ewe Sync, Safe, ewe Settings):
  `.ewe-row__lead--tile` wears `surface-hover`, the hovered row's own fill. Fixed once in
  `design/components.css` (+ `bundle.css`): the tile steps to `surface-pressed` with the
  row; the app copies are refreshed (`design/check-tokens.sh`).
- **Vendor plugins by id:** `scripts/vendor-plugins.sh ewe.dock ewe.clipboard …` — a
  blanket run takes every `../ewe-plugin-*` checkout as it is, and the local
  `ewe-plugin-companion` (0.2.0, dirty) is older than the bundle's 0.5.2: Shaun would
  be downgraded.
- **Dock: which display a minimized window came from** — `special:minimized` is ONE
  workspace, so `hyprctl clients` reports the monitor that workspace last sat on, not
  where the window was minimized. Dock 1.5.0 records it before the move
  ([[Dock On Every Display]]).
- **Harness:** a plugin under test runs from a scratch payload — `cp -a
  ewe/plugins /tmp/<x>`, swap in the working tree, `HS_PLUGINS=1 HS_PAYLOAD=/tmp/<x>
  HS_HEADLESS=1 driver.sh up` (headless keeps 1920×1200 when several nests run). Two
  nests at once: separate `HS_WORK`. A shell edit hot-reloads every nest running that
  checkout.

## Media + languages (2026-11-21, the ewe 0.46 wave )

- **ewe Player: "Cannot play watch … comes with the next update; install
  gst-libav"** — the promise had been kept (gst-libav ships since 0.44); the
  sentence was hard-coded and shown for *any* remote URL with no probe.
  "watch" was the last path segment of a YouTube `watch?v=` page. Two bugs:
  (1) the wrong blame — fixed by `media_support` (gst-libav named only when
  it is missing) and the sentence removed from the repo; (2) the page link
  itself — ewe-apps 0.2 plays it through yt-dlp
  ([[ewe Player Plays Links — yt-dlp]]).
- **Every remote video "format not supported"** even when it was an `.mp4`:
  the `<video>` carried `crossorigin` (needed for the loopback server's
  files), and CDNs (googlevideo, Twitch, BBC) send no
  `Access-Control-Allow-Origin` — WebKit refuses the load. `crossorigin`
  only for loopback files; links stay ≤ 100 % volume (Web Audio plays a
  cross-origin source as silence).
- **"A video link won't play"** — what the Player says next decides it:
  *web page with no video* (not a video page), *needs yt-dlp* (`pacman -Qi
  yt-dlp`), *locked (DRM)* (Vimeo's anonymous player), yt-dlp's own
  sentence ("Private video."), *connection broke* (nothing loaded in 20 s
  twice — one YouTube start in nine stalled with no error). Sites that serve
  only split video + audio offer *Open in mpv* (no remux route yet).
  Reproduce: `EWE_PLAYER_YTDLP=<path>`, `EWE_PLAYER_LIBAV=0|1`,
  `GST_DEBUG=webkitmediaplayer:6`. A server that sends headers and then never
  a byte froze the whole WebProcess in a test (one that never answers is
  caught by the stall watchdog).
- **Auto-picked subtitles never drew:** WebKit's automatic caption
  selection flips a track set to `showing` back off when more tracks arrive
  (in-band after the sidecars) — re-apply on the textTracks `change` event.
  **Bottom subtitles under the control bar:** move the cue container with a
  `transform` (`--vp-cue-lift`), not `cue.line` (it jumps and re-lays every
  cue).
- **Russian / Arabic / Chinese subtitles as mojibake:** `subs.rs` read
  "UTF-8, else Latin-1". Since ewe-apps 0.2 one decoder (BOM → UTF-8 →
  chardetng + encoding_rs, hinted by `Movie.ru.srt` or the locale); the
  *Subtitle encoding* menu overrides a wrong guess.
- **"Stremio doesn't play"** (Stremio Enhanced from Komble): it needs
  Stremio's streaming server and on Linux looks for it only as a Flatpak
  (`com.stremio.Service`) or as `server.js` in
  `~/.config/stremio-enhanced/streamingserver/` — the owner's folder had
  only `version.txt`, nothing on :11470, so no torrents and no
  transcoding. Komble 0.24: the app's page → *Get the streaming server*,
  then restart Stremio Enhanced; or install **Stremio**
  (`stremio-linux-shell`, server + mpv inside)
  ([[What an Installed App Still Needs]]).
- **Arabic drawn unjoined, typewriter-spaced (Hebrew in FreeSans):**
  `system-ui` is not a fontconfig family on Arch; WebKitGTK falls to
  whatever fontconfig matches first, and with GNU FreeFont installed that is
  FreeMono. Name Noto faces before `system-ui` (apps' `withScriptFonts`,
  ewe's Geist stacks, the CSS tokens).
- **LinOffice's Word/Excel/Outlook/OneNote/PowerPoint missing from the
  launcher** + hundreds of `invalid line "[Desktop Entry]\r"` in the log:
  Quickshell drops a CRLF `.desktop` file **entirely**.
  `scripts/desktop-entries.py` writes LF copies to
  `$XDG_CACHE_HOME/ewe/desktop-entries/applications` (on the shell's
  `XDG_DATA_DIRS`); the warning for the originals stays. Test:
  `tests/ewe-desktop-entries-test.sh`.
- **Quickshell 0.3.2 crashed when fcitx5 started (in the nest):** fcitx5's
  hidden tray item asked for an icon name the theme lacks (`fcitx-rime`) →
  a QSocketNotifier from another thread. The tray delegate for fcitx5's
  item loads no icon (a Loader) and the bar reads the engine through
  `ewe-ime current`.
- **Typing in other languages: nothing happens in an X11 or Qt 5 app** —
  they read `XMODIFIERS` / `QT_IM_MODULE` at start, and the shell hands its
  own environment to what it launches: sign out and back in after the first
  language (`ewe-ime status` → `needs_signout`). Chromium/Electron apps need
  a restart (the flags block). A placeholder showing through composed
  letters = the field ignores `preeditText`.
- **Pinyin asked "Enable Cloudpinyin?"** — never again: `ewe-ime apply`
  seeds `CloudPinyinEnabled=False` + `FirstRun=False` in `conf/pinyin.conf`
  where absent (privacy: typed text would go to an online service). The
  user can still turn it on in fcitx5's Language options.
- **fcitx5's profile reverts after `ewe-ime apply`:** fcitx5 rewrites
  `~/.config/fcitx5/profile` when it exits — stop it first, then write,
  then start (what `apply` does).
- **ewe Browser doesn't underline Georgian:** Chromium has no Georgian
  `.bdic`; the system's `hunspell-ka` (AUR) serves other apps only. Settings
  says "isn't checked in ewe Browser yet" ([[Spell Checking — hunspell and Chromium]]).
- **The Player's preferred language reads as en-US under `LANG=de_DE.UTF-8`:**
  WebKit takes `navigator.language` from the *installed* locale
  (`setlocale`); for a test build one with `localedef -i de_DE -f UTF-8
  <dir>/de_DE.UTF-8` and pass `LOCPATH=<dir>`.
- **Testing fcitx5 safely:** in the nest, run fcitx5 from a `pacman -Sp`
  root overlaid on /usr with the shell's PRIVATE bus (`HS_PRIVATE_BUS=1`),
  `DISPLAY` unset, `EWE_IME_NO_SCOPE=1 EWE_IME_NO_SESSION=1` — never against
  the live bus or X server. `tests/ewe-ime-test.sh` uses fakes.

## The installer in your language (2026-11-21, ewe-os 0.17)

- **"command not found: sudo" on an installed ewe** — systems installed
  with the graphical installer up to ISO 0.16 have no `sudo`: `base` does
  not carry it and the installer only wrote `/etc/sudoers.d/wheel`. Fix:
  `pkexec pacman -S sudo` (your password). 0.17's `pacstrap` adds it, and
  `sudo` is an ewe dependency after 0.47.0 (ewe#90), so the next ewe
  update brings it too. Found by the 0.17 QEMU pass.
- **The Disk screen preselects nothing on a one-disk machine** (ISO ≤
  0.16): the probe listed the live system's `zram0` swap as a second disk;
  0.17 drops `zram*` names.
- **The login screen is always US English** (ISO ≤ 0.16): cage reads
  libxkbcommon's `XKB_DEFAULT_*`, which nothing set. 0.17's greeter wrapper
  reads `/etc/X11/xorg.conf.d/00-keyboard.conf` (localectl's X11 keymap) at
  every start; change it with `sudo localectl set-x11-keymap us,ge` and
  `sudo systemctl restart greetd`.
- **Apps marked "Komble" were not installed** — by design: the installer
  never builds from the AUR or fetches AppImages. Komble → For you → *Apps
  you picked while installing ewe* (`~/.local/state/ewe/install-picks.json`).
- **Testing the installer in QEMU on a slow link:** a stalled GitHub
  download kills `pacstrap`; serve packages from a host cache through
  pacman's `CacheServer` (ewe-os `docs/TESTING.md`). `scripts/vm.sh` keeps
  its work folder off tmpfs and gives each ISO boot fresh UEFI variables.

## One file picker (2026-11-22, ewe 0.48)

- **A file dialog looks like GTK again, or opens behind the app.** Since
  0.48 every app's Open, Save and "Open with" is ewe's own picker, drawn by
  the shell on an overlay layer, so it cannot be under the app. A GTK dialog
  means one of three things:
  - the shell couldn't answer (restarting, a QML error), so `ewe-portal` handed
    THAT request to the GTK dialog on purpose (`journalctl --user -u ewe-portal`:
    "GTK dialog for … — <why>");
  - the app never asks the portal: GIMP, JetBrains, Steam, Wine and Java draw
    their own; Firefox and GTK 3 need `GTK_USE_PORTAL=1` (a new session after
    upgrading); Qt needs qt6ct `standard_dialogs=xdgdesktopportal`;
  - the routing isn't deployed: `ewe-portal status` → `routing.ewe` false →
    run `ewe-setup`, then `systemctl --user restart xdg-desktop-portal`.
- **`qs ipc call` to a target the shell doesn't have exits 0** (it prints
  "Target not found."). Never trust the exit code: ewe-portal checks the word
  each verb returns (`ok`, `open`, `idle`). ewe-share-picker still trusts it
  and waits 300 s when the `picker` target is missing.
- **Testing the portal without touching the session:** `dbus-run-session` with
  `XDG_DESKTOP_PORTAL_DIR=<dir>` holding `ewe.portal` AND the
  `hyprland-portals.conf` (in that mode the frontend reads its config from
  that folder only), a fake `qs` on PATH, `ewe-portal serve`, then
  `ewe-portal test open …` (tests/ewe-portal-test.sh). For the nested shell:
  `HS_PRIVATE_BUS=1 HS_HEADLESS=1 driver.sh up`, run the daemon with the
  nested qs's environment and `EWE_QS_IPC="--pid <pid>"` — it goes between
  `ipc` and `call`. Editing a QML file reloads the nested shell and drops an
  open pick; the GTK dialog then appearing is the fallback working.
- **Proving a toolkit reaches the portal:** Qt's portal theme asks for the
  portal's FileChooser version asynchronously at start, so a test that opens
  `QFileDialog` immediately gets Qt's own dialog. Wait about a second first;
  `QT_QPA_PLATFORM=offscreen` loads no platform theme at all.


## eep and Applications (2026-11-22, eep 0.1 / ewe 0.48.1)

- **Applications "becomes laggy, not functional, breaks the UI"** (owner,
  2026-11-23, ewe-apps 0.3.1). Not eep and not the icons (SVG vs PNG
  measured the same): ewe Files' windowed grid took its row height from the
  FIRST RENDERED row. App names are one or two lines, so rows differed,
  each window measured another height, each height asked for another
  window — an endless microtask loop, the page frozen at 100 % CPU. The
  `WebKitWebProcess` SIGABRT core dumps are only the 10 s watchdog of a
  closed window whose page was stuck. Repro (headless): `--shot=applications
  --shot-height=656`, eight Down keys. Fixed in ewe-apps 0.4 (one tile
  height; measurement independent of what is rendered).
- **"I moved the card in, it looks installed, the first start takes
  forever"** (same day). Nothing showed that the app was still downloading,
  and `eep open` waited for the watcher's lock — a click on ANY card hung
  until the download ended, and three clicks started the app three times.
  eep 0.3 + ewe-apps 0.4: the activity file and the ring; a ready app
  starts with no lock.
- **The Install window covers the whole screen.** A window that cannot be
  resized floats on Hyprland by itself, but at the size of the screen (GTK
  takes the first size it is offered). It is an ordinary window; ewe's
  `eep-install` rule (title `Install an app`) gives it 400×380, centred.
  The rule and ewe-apps' `INSTALL_TITLE` / `INSTALL_SIZE` change together.
- **The first key of a `wtype` session is lost** in the cage harness: send
  a harmless key (`wtype -k Shift_L`) before the one that matters.

- **An app's card opened as text, or something other than the app ("GIMP
  opens as file manager")** (owner, 2026-11-22). eep was not installed on
  the machine, so `GIMP.eep` was a plain TOML file to everything: the
  launcher's file result went to `xdg-open` (text/plain → the editor), ewe
  Files to the GIO default. Fixed in ewe 0.49 / ewe-apps 0.3.1 / eep 0.2:
  ewe depends on eep (its package registers `application/x-eep` →
  `eep open`), the launcher leaves `~/Applications/*.eep` out of file
  results, Files says "update ewe" when eep is missing. Check: `xdg-mime
  query filetype ~/Applications/GIMP.eep` says `application/x-eep`.
- **An app vanished from the launcher but is still installed** (eep 0.2):
  its card went to the Trash, so eep hides it — `~/.local/share/applications/<entry>`
  carries `NoDisplay=true` + `X-Eep-Hides=sys-…`. Restore the card from the
  Trash (or `eep install sys-…`); a permanently deleted card stays hidden
  until then. Never delete an `X-Eep-Hides` file by hand while
  `~/.local/share/eep/hidden/<entry>` holds the user's own original — `eep
  install sys-…` puts it back.

- **Searching "firefox" in the launcher listed hundreds of files from
  `~/.local/share/containers`, `~/.config/zen`, Komble's AppImage prefixes**
  (owner, 2026-11-22). The launcher's plocate index (`~/.cache/ewe/files.db`)
  covered all of `$HOME`; only a short noise list was filtered, so apps'
  insides (podman storage alone: 326k files) came back as results. Fixed in
  ewe 0.48.1-beta: every hidden folder at the top of `$HOME` is pruned
  (`updatedb --add-prunepaths`), and results inside any hidden folder show
  only for a query that starts with a dot (`.zshrc`, `.env`). Check: search
  a name that only exists under `~/.local` — nothing comes back.
- **An eep app doesn't start or has no GL** — `eep doctor` first. Its usual
  causes, all handled by the package, are worth knowing when it says
  not-ready: the driver farm `/run/opengl-driver` comes from
  `eep-driver.timer` (system); ewe's session exports Arch's
  `__EGL_VENDOR_LIBRARY_FILENAMES`/Vulkan pins, which `eep run` clears; a
  command-line app must go through its shim in `~/.local/share/eep/bin`
  (it calls `eep run`), never the store path.
- **Firefox from eep took 8.7 s to open** — Nix's glibc can't use Arch's
  NSS modules, so the machine's own hostname didn't resolve until a timeout.
  The driver step adds the hostname to `/etc/hosts`; `.local` mDNS names
  still don't resolve for Nix apps.
- **After a power cut an eep app crashes with an empty library** — Nix had
  marked store paths valid whose files never reached the disk. eep keeps a
  crash journal and `syncfs` after every fetch; to repair an older store:
  `nix-store --verify --check-contents --repair`.
- **An app installed by eep has no bar title or icon, or the app writes a
  `userapp-*.desktop`** — the launcher entry must keep the app's own
  desktop-file name (eep marks its entries with `X-Eep-Id`, never renames
  them).
- **eep updated but the old watcher kept running** — `eep watch` re-execs
  itself when its binary is replaced; if a watcher predates that,
  `systemctl --user restart eep-watch`.
- **A card in the Trash keeps its app's disk** — on purpose: `eep gc` keeps
  apps whose card is in the Trash so a restore needs no download; emptying
  the Trash frees them on the next gc.

## The apps were slow to open, and small bugs (2026-11-23, ewe-apps 0.4.1)

Measured with `scripts/perf.sh` (ewe-apps) and strace unpacked into a temp
folder (`pacman -Sp strace`, nothing installed).

- **All three apps re-applied the theme five times a second** — the theme
  watcher (notify) took its own read of `theme-tokens.json` for a change:
  inotify reports OPEN and CLOSE_NOWRITE. Every notify watcher must drop
  `EventKind::Access(_)` (Files' folder watcher and ewe Sync's already did).
- **~40 ms of every start went to a title bar nobody sees** — tao shows a
  window before it turns the decorations off; on Wayland GTK builds its own
  title bar for that moment and loads three symbolic icons, and since
  gdk-pixbuf 2.44 an image is decoded by a sandboxed glycin loader that has
  to be spawned (bwrap). Build the window hidden, then show it. Never load
  a pixbuf on a start-up path.
- **150–250 ms went to fonts** — the faces are web fonts; text laid out
  before they arrive is measured with fallbacks, and WebKit finds a fallback
  by trying every family of the stack in turn, opening each file: eighteen
  Noto script faces, none with a Latin letter. Render after
  `document.fonts.load()`, preload the files, and keep a Latin-capable face
  ("Noto Sans") second in the stack — a single character Geist lacks (the
  narrow no-break space in "5:45 PM") walked the same list.
- **The first answers over Tauri's IPC come ~45 ms after the first call** —
  what a window needs to draw its first screen (theme, launch, media
  server) goes into an initialization script instead.
- **"Ctrl+C does nothing"** on the Georgian layout or with Caps Lock —
  `e.key` is the character typed, not the key. Match shortcuts on the Latin
  letter, falling back to the physical key (`comboKey`).
- **A file vanished after copy + paste in the same folder** — "Replace"
  removed the destination, which was the source. The same queue could lock
  up when a job finished while the page asked for the list (two locks taken
  in opposite orders).
- **A two-finger swipe zoomed a picture to 800 %** — a touchpad sends tens
  of small wheel events per swipe; one step per event is wrong for it.
- **`on(() => props.x.y, fn)` in Solid** runs `fn` whenever the source is
  re-evaluated, not when the value changes: every folder was listed twice.
  Give it a memo.

## KDE Connect over D-Bus (ewe Mobile, 2026-11-23)

What the daemon really does, found by asking a running `kdeconnectd` 26.08
with a paired phone (`busctl --user introspect org.kde.kdeconnect <path>`;
the daemon object itself needs `gdbus introspect` — busctl says "duplicate"):

- **SMS is on the device object.** `org.kde.kdeconnect.device.conversations`
  is an interface of `/modules/kdeconnect/devices/<id>`; a `/conversations`
  child does not exist (`No such object path`). The `/sms` child is the
  plugin's own, lower-level interface.
- **A message is a struct, not a dict:** `(i s a(s) x i i x i x a(xsss))` in
  a variant — event, body, addresses (each a struct `(s)`), date in ms, type
  (1 received, 2 sent, 5 failed), read, thread id, uid, SIM id, attachments
  (part id, mime, base64 thumbnail, unique id). A recipient for
  `sendWithoutConversation(av s av)` is that same struct `(s)` in a variant.
- **`replyToConversation` can do nothing, silently:** it looks the thread up
  in the daemon's cache and returns when it is not there. Check
  `activeConversations()` first, fall back to the addresses.
- **`requestAllConversationThreads` twice:** the first time each thread's
  newest message arrives as `conversationCreated`; asked again the daemon
  only emits `conversationLoaded(thread, count)` per thread. Read
  `activeConversations()` for what it already holds.
- **Contacts are files, not D-Bus:** vCard 2.1 in
  `~/.local/share/kpeoplevcard/kdeconnect-<id>/<uid>.vcf` — names as
  `CHARSET=UTF-8;ENCODING=QUOTED-PRINTABLE` (soft line breaks end in `=`),
  photos as folded `BASE64`.
- **The daemon never says a call ended** (`telephony.callReceived` has
  `ringing`, `talking`, `missedCall` and nothing after), and never reports
  back on a sent message: the UI must not claim more than it knows.
- **`busctl --user list` names services that COULD be started** (activatable)
  beside the running ones; a test that asks "did this start kdeconnectd?"
  wants `--acquired`.
- **A match rule's `sender` does not keep strangers out.** The bus delivers a
  signal sent straight at a client (a destination set) whatever that
  client's rules say, and a client-side filter cannot resolve a well-known
  name. Compare each signal's sender with `GetNameOwner` of the service
  (ewe Mobile's `pump`; `tests/origin.sh` proves it with an impostor).
- **A call to a unique name (`:1.42`) never starts a service** — the way to
  talk to a daemon only if it is already there, with no race.
- **Any method call on `org.kde.kdeconnect` starts the daemon** (D-Bus
  activation). `EWE_MOBILE_NO_DAEMON=1` / `EWE_PHONE_NO_DAEMON=1` and a
  private bus for every test, or the test is a new device on the network.
- **The Remote page does nothing on the phone** (2026-11-26) — before it is
  a bug it is the phone: Android takes a pointer and keys from KDE Connect
  only as an **accessibility service**, and drops them silently until it is
  one. Check `busctl --user get-property org.kde.kdeconnect
  …/devices/<id>/remotekeyboard org.kde.kdeconnect.device.remotekeyboard
  remoteState` with the phone in reach: `false` = switched off on the phone
  (KDE Connect for Android 1.36+; older ones say `true` only while their own
  keyboard is up). The page says so while it is false.
- **`sendKeyPress` has seven arguments since 26.08** — `super` came in
  before `sendAck`. Qt exports one D-Bus method per number of arguments, so
  six still "works" and the last one lands in `super`. Introspect before
  trusting a signature from an older note; `tests/remote.sh` holds it.
- **A phone's `scroll` is not a distance.** KDE Connect for Android adds
  `dy` up and turns ONE page when the sum passes 500, forward when positive
  — the opposite sign from a wheel, and a wheel notch (111 px in WebKitGTK)
  sent as it comes never gets there. Send whole pages.
- **A phone's storage, as the daemon tells it** (ewe Files 0.5.0, 2026-11-26,
  a Pixel): `…/devices/<id>/sftp` only exists while the phone is in reach;
  `mountAndWait()` → `b`, and the mount is sshfs at `mountPoint()` =
  `/run/user/1000/<id>`; `getDirectories()` → `a{sv}`, folder → its name
  (`/run/user/1000/<id>/storage/emulated/0` → "Internal shared storage").
  GIO's volume monitor never sees it (it hides `$XDG_RUNTIME_DIR`). The
  folders are the phone's words glued onto the mount point: take one only
  when it is inside the mount with no `..` (`phones.rs`, `dir_ok`). A paired
  device's `supportedPlugins` is remembered while it is away — that is how to
  know a phone offers storage before it is back.
- **Ask for a tool only when the thing it serves has failed.** ewe Files
  checked for `sshfs` before asking the daemon anything: on a machine without
  it (CI) a phone that was away read as "needs sshfs" and a stand-in daemon
  could not be connected at all. Name the missing tool after the mount fails.
- **What the phone makes of a click:** `singleclick` taps, `singlehold` /
  `singlerelease` put the finger down and lift it, `middleclick` Home,
  `backclick` Back, `forwardclick` and `doubleclick` Recents, `rightclick`
  the menu key on Android 16+ (Back before). The phone answers none of them;
  only a key is acknowledged (`sendAck` → `keyPressReceived`).

Building the app:

- **Svelte 5:** `const list = obj[k] ?? (obj[k] = [])` hands back the plain
  array, not the reactive one — pushes to it are never seen (the compiler
  warns `assignment_value_stale` in dev). Assign, then read it back. The same
  for an object pushed into a `$state` array: mutate the one read back from
  the array, not the literal.
- **`node --test tests/` works on Node 26 and fails on Node 22**
  (`MODULE_NOT_FOUND`: the older one takes the folder for a module to run).
  CI sets up 22: name the files, `node --test tests/*.test.js`.
- **A private repo's release is invisible to ewe-repo's publish workflow** —
  its `github.token` reads its own repo and public ones. A first-party app
  in a private repo is installed from its own release until it goes public
  (or the workflow is given a token of its own).
- **`gh repo create --public` is public at once**: ask which before creating
  (ewe Mobile was public for two minutes before the owner said "private").
- **A module imported from outside the page's graph is a second copy** — a
  screenshot script that `import()`s `state.svelte.js` drives nothing. The
  dev mock exposes the page's own (`window.__EWE_MOBILE_MOCK__.state`).
- **Screenshots without a window on the desktop:** a GTK window with a
  WebKit2 4.1 `WebView` inside `WLR_BACKENDS=headless cage`, then
  `get_snapshot` — the engine Tauri uses, at any size. The real binary runs
  in the same cage with `grim`. **The nested Hyprland harness does not start
  inside a headless cage** (`CBackend::create() failed`, with pixman and with
  the GPU renderer) — it needs the host session, and each failed try leaves
  a crash report in `~/.cache/hyprland/`.
- **Real input without a window on the desktop** (2026-11-26): in that
  headless cage, `wtype` types (also `-k dead_acute -k e`, a real
  composition) and a forty-line client of `wlr-virtual-pointer-unstable-v1`
  moves, presses, holds and scrolls — real pointer events in WebKitGTK, with
  pointer capture. The page under test is `MiniBrowser
  --enable-write-console-messages-to-stdout=true` on the dev mock
  (`trace=1`), or the built binary on `dbus-run-session` with a stand-in
  daemon. Three things the harness does that the app does not: the first key
  after a click is lost when no keyboard was on the seat at the click (keep
  one alive: `wtype -s 3000 -k Shift_L &`); `wl-copy` needs that keyboard
  too; and Ctrl+V / Shift+Insert from `wtype` never reach GTK's key
  bindings — paste with the middle button (`wl-copy --primary`).
- **WebKitGTK and paste:** a `paste` event's `clipboardData` is EMPTY for a
  pasted selection, on a text field and on anything else — the text arrives
  afterwards as the field's `input`. Take pasted text from a real, unseen
  `<textarea>`'s `input` event, never from the paste event; the same field
  gets dead keys and input methods as composition events.
- **`pkill -f <pattern>` kills the shell that runs it** when the pattern is
  in that shell's own command line. Stop test processes by pid, or by exact
  name (`pkill -x`).

## The phone as one ecosystem (2026-11-26, ewe 0.50 / ewe Mobile 0.2)

- **82 phone-app launcher entries became 82 `~/Applications` cards within a
  minute.** Cause: ewe Mobile 0.2.0 writes one
  `ewe-mobile-app-<package>.desktop` per phone app on any run (even
  `--apps`), and eep older than 0.4.1 finds every launcher entry and gives it
  a card (decision 75). **Fix: deploy eep first** — eep 0.4.1-beta skips
  entries marked `X-Eep-Skip=true`, and ewe-mobile's PKGBUILD says
  `conflicts=('eep<0.4.1beta')` so pacman refuses the wrong order. **Clean-up
  if it happened:** delete the marked entries (`~/.local/share/applications/
  ewe-mobile-app-*.desktop`, or unpair the phone) and eep retires the cards by
  itself; deleting the *cards* instead makes eep's watcher **hide the apps**
  (a card leaving = app hidden). Done the same evening: 71 cards left, no hide
  copies.
- **A phone notification has the app's name as title and "title: text" as
  body** — `kdeconnectd` sets `x-kde-display-appname` (and the sender as the
  summary) only when the notification server **advertises** that capability
  in `GetCapabilities`. The shell advertises it since 0.50; a server that does
  not gets the old layout.
- **KDE Connect's logo on a phone card.** Quickshell's `Notification.image`
  falls back to `image://icon/<appIcon>` when the notification carries no
  picture, so a card with no `image-data` drew the sender's `appIcon` — KDE
  Connect's logo. `Globals.hasPicture` tells a real picture from the fallback;
  with none the card shows ewe Mobile's entry icon, else the phone glyph, never
  `appIcon`.
- **"Initials" instead of the app's icon on a phone card** — the picture the
  PC shows is the notification's **large icon** on Android, and an app picks
  it (Google Messages sets a letter avatar of the contact). The fork now sends
  the app's launcher icon first (`AppIcons.launcherIconBitmap`, 96 px, rounded
  like the apps list) and falls back to the large or small icon only when that
  returns nothing.
- **`adb install -r` of an update keeps Android 17's accessibility service
  on; force-stopping the app switches it off.** Update over `install -r` and
  the pairing and the service survive (checked on the Pixel); `am force-stop`
  (or "Force stop" in settings) turns the service off and the Remote page and
  "open on the phone" from the background stop working until it is switched on
  again. Never force-stop to make the app reload.
- **Never `cat` the Android app's `shared_prefs`** — they hold the pairing's
  private key.
- **Two paired devices with one name** while the stock app and ewe Mobile for
  Android are both on the phone: pick by id; a device is ewe Mobile when its
  `remotecommands` list carries the `"ewe"` key. The stock app is uninstalled
  from the owner's phone and its entry unpaired.
- **Developer options on the phone is the price of "open here" and the
  screen**: some banking apps refuse to open while it is on (others open).
- **A phone app opened "here" shows a black window (2026-11-27, ewe Mobile
  0.2.1).** The app does start — on scrcpy's virtual display — but on
  Android 17 that display sits in the phone's display group 0 (`dumpsys
  display`: `displayGroupId 0`, `state OFF`), so while the phone dozes on the
  desk nothing is drawn. scrcpy's default power-on does not wake it for a
  `--new-display`. ewe Mobile now asks `mWakefulness` + `isKeyguardShowing`
  in one `adb shell`, sends `KEYCODE_WAKEUP` to a sleeping phone, and runs
  scrcpy with `--keep-active` (the phone stays awake while the window is
  open; `--stay-awake` only works on a charger) and `--turn-screen-off` when
  the phone is asleep or locked. The virtual display has
  `FLAG_ALWAYS_UNLOCKED`, so a locked phone still draws the app.
- **"There is no plugin" on the second display (2026-11-27, dock 1.5.1).**
  With `[plugins.settings]."ewe.dock".display = "all"`, the displays other
  than the primary (the owner's: eDP-1 primary, work on DP-1) got the
  reduced dock, which had no plugin buttons until 1.5.1. The owner said it
  twice; the first time it was only explained.

## Small windows, a vanishing Komble, a new machine's restore (2026-11-27, the 0.50.2 wave)

- **Komble disappeared five minutes after it started** (0.25.1 to 0.26.0; 14
  core dumps in two days). The panic text was nowhere in the journal (a
  desktop app's stderr goes nowhere) but sat on the crashed thread's stack in
  the core: "Cannot start a runtime from within a runtime". The "updates are
  ready" note went through `tauri-plugin-notification` → notify-rust →
  `zbus::block_on` from a task of the async runtime; since Open and Save went
  through the portal (0.25.1) zbus is built with its `tokio` feature (via
  tauri-plugin-dialog → rfd → ashpd), and that call panics there; the release
  profile aborts. **Fix (Komble 0.26.1):** the note is one async zbus call; the
  plugin is gone. **Never add `tauri-plugin-notification` to an ewe app.**
  How the text was found: `coredumpctl dump <pid>`, then gdb on the core,
  reading (pointer, length) pairs off the panicking thread's stack.
- **A panic in any ewe Tauri app is now one line in the journal** before the
  abort: `journalctl -t <binary> -p crit` (`crash.rs` in Komble, ewe Settings,
  ewe Sync, ewe Mobile, ewe Safe's window, and ewe-apps' core). **A libewe app logs under its
  app id**, which is not always the binary (Safe's window: `-t ewe-safe`) — the list is in
  "The libewe wave" below.
- **In a small tile, hover and clicks landed beside what was drawn** (every
  ewe Tauri app). Hyprland gives a tiled window its tile's size whatever
  minimum it asks for; GTK keeps drawing at its minimum, and on a scaled
  output Hyprland draws that bigger surface **squeezed** into the tile (at
  scale 1: **cropped**), while the pointer is not squeezed. **Fix: no minimum
  window size** on a resizable window, and the page must take any size. A
  fixed-size, non-resizable prompt keeps its size (Hyprland floats it).
- **A row stayed lit after the pointer left the window.** A Wayland pointer
  leave carries no position; GDK fills the leave event with the last position
  (inside the window), WebKit forwards it and the page keeps `:hover`. **Fix:**
  `pointer.rs` moves the leave event's point outside the view before WebKit's
  handler reads it (connect `leave-notify-event` on the web view).
- **A file dropped in ewe Files at scale 2 went to the wrong folder.** Tauri
  calls the drag position `PhysicalPosition`, but on Linux wry hands GTK's
  coordinates through unchanged, and they are already CSS pixels; Files divided
  by `devicePixelRatio` and hit-tested half the coordinates. **Fixed in
  ewe-apps 0.5.1.** Look again after a wry bump.
- **`ewe-safe-app` aborted at every login** (seven dumps since 2026-11-22): the
  SSH agent is asked for a signature before the compositor is up, and the
  unlock prompt had no display. **Fix (ewe Safe 0.5.3):** no prompt without a
  display; it counts as an unanswered one (no signature, the same pause).
- **Flat grey desktop after sync.** `ewe.conf` carries a wallpaper as a path;
  a path chosen on another computer (`/home/<other user>/…`) does not exist
  here, and `wallpaper.sh` fell back to a flat colour. **Fix (ewe 0.50.2):**
  the fallback is the shipped wallpaper, and at `apply` a dead path never
  replaces a working one. A fresh install also gets the shipped wallpaper on
  first deploy (it came up grey too).
- **A new machine merged into the account about 2 s after sign-in**, before
  the restore question, and pushed its empty app list over the backup's.
  **Fix (ewe 0.50.2):** a never-synced machine gets `remote-exists`
  (`never_synced: true`) while the account holds a file; `sync --join` is the
  explicit merge. A restore on the desktop now brings back the backup's
  first-party plugins (`ewe-plugin restore --bundled`), and ewe Sync 0.17.3
  calls it too: a restored desktop had no dock.
- **One emoji anywhere in `ewe.conf` made every later write fail** (the
  emitter wrote a surrogate pair TOML refuses). **Fixed in ewe 0.50.2.**
- **Testing an app's window without touching the session:** a nested Hyprland
  (Wayland backend) whose host window is moved to a special workspace at once,
  `hyprctl output create headless SHOT` at any mode and scale, a private
  session bus with **no service directories** (nothing can be D-Bus
  activated: ewe Mobile and ewe Files would otherwise start a second
  `kdeconnectd`, a new device on the network), a private short
  `XDG_RUNTIME_DIR` (socket paths over 108 bytes fail), a scratch `HOME`, and
  `promo/capture2/vptr` for the pointer. A headless cage cannot host Hyprland
  (wlroots offers `xdg_wm_base` 5, aquamarine binds 6). A unit test that talks
  to the session bus puts a real notification on the owner's desktop: point
  it at a dead bus address.

## ewe Mail (2026-11-27, 0.1.0-beta)

- **`tauri build` refused: the npm and the crate versions differ.** The
  skeleton copied ewe Mobile's pin `@tauri-apps/api ~2.11` while cargo resolved
  `tauri` 2.12. Keep the npm package and the crate on the same major.minor
  (here 2.12) — [[ewe Mail]].
- **A headless live run of the real window** (the way it was checked):
  `WLR_BACKENDS=headless WLR_RENDERER=pixman cage -s -- ewe-mail-app` on a
  private `dbus-daemon`, the tools on a temporary `EWE_REPO`, the stand-ins as
  the servers. Set **`GIO_USE_VFS=local GVFS_DISABLE_FUSE=1`**: otherwise gvfsd
  and the document portal mount FUSE inside the sandbox's `XDG_RUNTIME_DIR` and
  `rm -rf` of the sandbox fails.
- **"Reconnect Google in ewe Sync to send and organise mail".** The Google
  token predates `gmail.modify` (`ewe-auth status` says `mail: read`). Disconnect
  and Connect once in ewe Sync → Google; nothing is wrong with the account
  ([[Auth Broker]]).
- **Name clash:** `ewe-mail` is the core's CLI (`/usr/bin/ewe-mail`), the app is
  `ewe-mail-app`. A package or script that runs `ewe-mail` expecting a window
  gets JSON.

## Before the demo: a nil workspace, a lost preview, Drive, a sleeping phone (2026-11-27, ewe 0.51.1)

- **"Runtime error in lua: hl.timer callback: workspaces.lua:114: attempt to
  compare number with nil" on a workspace switch.** `HL.Workspace.id` is
  `integer|nil`: a workspace being torn down comes back with no id, and the
  `workspace.created` timer compared it with `>= 1`. Read ids through
  `wsid()`, never compare `w.id` directly ([[Workspaces Per Display]]).
- **The screenshot preview "disappeared".** Two causes. (1) Quickshell
  restarts itself after a crash as `/usr/bin/quickshell`, so `pgrep -x qs`
  stopped matching and `screenshot.sh` never called `pop`; ask the shell
  (`qs ipc call …`) instead of looking for a process name. A self-restarted
  shell also logs DEBUG to the journal (~12 lines/s) until `ewe.service`
  restarts. (2) A `PanelWindow` with no `screen` goes to the FIRST output:
  the preview sat on the laptop while the owner worked on DP-1 — set `screen`
  from `Hyprland.focusedMonitor` (ewe.screenshot 1.1.2).
- **Quickshell crashes in `QIcon::pixmap` (SIGSEGV, twice that day).** Arch's
  quickshell 0.3.2-1 is built against Qt 6.12.0 and the system had 6.12.1;
  its own startup warning says to rebuild. Quickshell uses private Qt API, so
  a patch-level Qt update needs a rebuild; until Arch ships one, a local
  `makepkg` of the Arch PKGBUILD (`pkgrel=1.1`) fixes it.
- **Google Drive empty after reconnecting in ewe Sync.** `rclone-drive.conf`
  was a ONE-TIME copy of the client + refresh token (`ewe-drive setup`); the
  owner later deleted that OAuth client → rclone: `deleted_client`. And ewe
  Sync runs the HOME copy of `ewe-auth` (`~/.local/share/ewe/bin`), which
  `ewe-setup` refreshes only at login: a reconnect right after
  `pacman -Syu` ran the old one (no Drive scope, `gmail.readonly`). Since
  0.51.1 every sign-in keeps the Drive scope when Drive is set up and
  `ewe-drive refresh` rewrites the remote and remounts; `mount` re-reads the
  sign-in too. `ewe-drive status` says `drive_scope` yes/no/unknown.
- **rclone mount hangs about one start in eight** (on a futex, no
  `/dev/fuse` open, never mounts; the same command again mounts in ~1 s).
  `ewe-drive` gives each try 6 s, ends a hung rclone and tries again (three
  tries), and waits for the old rclone to EXIT before a remount.
- **The phone "needs reconnect".** KDE Connect drops the link when the phone
  dozes and waits for the PHONE to announce itself; a phone that wakes on
  the same Wi-Fi often does not. The Phone plugin (1.2.1) calls it back while
  it is away: `forceOnNetworkChange` every 20 s for five minutes, then 90 s,
  and the phone's last address in the daemon's `customDevices` (Wi-Fi power
  saving drops broadcasts first) — [[ewe Mobile]].

## The merged bar (2026-11-28, ewe 0.52)

- **The bar opens at the top, then jumps to the bottom.** The prefs file is
  read by a process (`_themeLoad`) that lands after the bars are mapped.
  `Globals.barLayout` is read SYNCHRONOUSLY once (`FileView`,
  `blockLoading: true`, `$HOME/.config/quickshell/user-theme.json`) while
  Globals is built; the process reading still re-assigns it on every
  `settings reload` — [[The Merged Bar]].
- **Places and Music twice in the merged bar** (a dock button and a bar
  widget). Their "auto" mode shows the bar widget only without a dock
  (`Shell.dockPresent`), and a merged dock publishes no inset. `dockPresent`
  also counts a bar slot that holds a dock.
- **A reparented item never shows.** Binding a container's `visible` to its
  child's `visible` loops: `visible` reads back the EFFECTIVE visibility,
  which the container's own decides. Key on the child's presence (the
  slot's `held !== null`) instead.
- **`ewe-plugin-test.sh` fails two `list --json` checks after a plugin's
  description gains an apostrophe** ("ewe's merged bar"): the checks pasted
  the JSON into single quotes. They print `"$j"` at eval time since 0.52.
- **Testing the shell's prefs in the nest:** `HS_PREFS=<json>` copies a
  user-theme.json into the sandbox (`{"barLayout":"merged"}`); switch live by
  rewriting it and `driver.sh ipc settings reload`. `driver.sh shot` always
  shoots `SHOT` under `HS_HEADLESS` (the state file overrides `SHOT_OUT`):
  grim another output with the nest's `WAYLAND_DISPLAY` from `state`.

## Shaun in the air, a search that scrolled the wrong page (2026-11-28, ewe 0.52.1)

- **Shaun's notch floats under the merged bar**, its fillets joined to
  nothing: `Drop.qml` kept `Theme.barHeight` above the notch whenever
  `Globals.barVisible`, but the merged bar is at the bottom. The gap is the
  top bar's height only while `!Shell.barMerged` (ewe.companion 0.7.1) —
  [[The Merged Bar]]. Test: `ewe-companion/tests/island.sh up --scale 1.8`
  with `HS_PREFS={"barLayout":"merged"}` (the driver passes it through).
- **A Settings page jumps back to the top a few seconds after Find a
  setting.** `reveal()` polls 4 s for its row; opening another result (or
  leaving by the rail) did not stop it, and its fallback scrolled the page
  then on screen to the top. It now stops once `found` no longer holds its
  target (ewe-settings 0.27.1); `npm run check` has the case.
- **"The heading changes really fast" (not reproduced).** Ruled out:
  wheel scrolling in WebKitGTK 2.54 (the dev mock under `cage` at 1x; the
  real ewe-settings in the nest at 1.8, wheel through
  `ewe-companion/tests/vptr.py`) and 23 real Ctrl+F → Enter jumps (keys via
  `WAYLAND_DISPLAY=<nest> wtype`); every heading state lasted 40+ frames.
  Ask for a recording. Recipe gotchas: `cage` needs a short
  `XDG_RUNTIME_DIR` (a socket path is ≤ 108 bytes); synthetic GDK `SMOOTH`
  scroll events sent to the WebView act as a wheel.

## ewe Web: the home page, downloads, the eep release (2026-12-03, ewe Web 0.1.0)

[[ewe-web]] · [[ewe Web — Firefox's engine, an eep app]] ·
`ewe-web/docs/FEATURES.md`.

- **Words typed in ewe Web's address field did nothing** — Firefox 161 has
  no `Services.search` (a TypeError in an async handler, so nothing showed).
  The service is `moz-src:///toolkit/components/search/SearchService.sys.mjs`.
- **Replacing Firefox's about:newtab component breaks its newtab start-up**
  (it calls `wrappedJSObject.promiseBuiltInAddonInitialized` on it). Keep
  the object; give it ewe's `newChannel` / `getURIFlags` / `getChromeURI`.
- **A download button 358 px wide** — it shared a class with the panel's
  box (`.ewe-dl`). One name, one element.
- **A tool's `gh pr merge` merged into the wrong branch** — a PR stacked on
  another branch (ewe-web#2 on `feat/safe-save`) merges there, not into
  `main`. Check `baseRefName` before merging, and merge the base PR too.
- **A release asset named with a space** is renamed by GitHub (`ewe
  Web.eep` → `ewe.Web.eep`); SHA256SUMS then names a file nobody has. Name
  cards without spaces (`ewe-web.eep`).
- **eep sees no update / the index skips an app** whose newest GitHub
  release is a pre-release: eep asks `releases/latest`, which skips them.
  ewe Web's releases are normal releases.

## ewe Web on a new Firefox (2026-12-29, ewe Web 0.3.1)

[[ewe-web]] · `ewe-web/docs/UPSTREAM.md` (the log, one entry per move).

- **A closed tab stood still, then dropped out of the sidebar** — Firefox 162
  animates a vertical tab's height (`height-animating`), and ewe's
  `min-height … !important` held it. An `!important` size on Firefox's own
  elements blocks whatever Firefox animates next: exempt the moving state.
- **New Mozilla cards turn up in Settings** (162: the newsletter). Compare
  what each pane shows in the old and the new build, not only the source;
  hide by `groupid` in `pages.css` and add it to `GONE` in `tests/pages.py`.
- **A Marionette test hangs for ever** after `Marionette:Quit` inside
  `with Browser(...)`: leaving the block sends a second command to a closed
  socket. Quit by leaving the block, or do not use the block.

## ewe Web becomes the browser: Share, split by dragging, Safe (2026-12-04, ewe Web 0.2.0, ewe 0.54)

[[ewe-web]] · [[ewe Web Is the Browser — a pacman package]] ·
`ewe-web/docs/FEATURES.md` (0.2.0-beta).

- **ewe Web forgot its workspaces at every restart** (0.1.0 too): tabs got a
  workspace on `TabOpen`, before session restore put their saved one back,
  and the window's list was read before it came back. Read both again on
  SessionStore's `SSWindowRestored` (custom window and tab values are there
  by then).
- **A tab dropped on the page opened a new window** — Firefox detaches a tab
  for any drop away from the strip whose `dropEffect` is `none`. ewe's drop
  zone takes the drop and sets `move`.
- **A `dragstart` listener on the document never heard a tab drag** —
  Firefox's tab strip calls `stopPropagation()` in its own handler. Listen in
  the capture phase and take the tab from the event's target (the data is
  filled after you).
- **The dragged tab was already the page in view** — Firefox selects a tab
  on `mousedown`, before any drag. Remember the tab in view before the press.
- **`tab.ownerGlobal` is undefined in Firefox 161 chrome code too** (not
  only in actors): `tab.ownerDocument.defaultView`.
- **A synthetic `dragend` at 0,0 with no drop effect tears the tab into a
  window** in a test — set `dropEffect` as a drop on the strip would.
- **A new release ran the old ewe chrome** — Firefox keeps compiled chrome
  scripts in the profile's startupCache until the build ID changes, and a
  release from the same engine build keeps it. `tools/package.sh` writes a
  new `BuildID` into `application.ini` for every package.
- **118 `ewe-remote tunnel` calls in a few seconds** — the tunnel came back
  "ok" on a port that no longer answered; every failed load asked again and
  reloaded. A tunnel that fails again within 5 s of opening is reported
  ("Can’t reach …" + Try again), never retried by itself.
- **A test ran the owner's real `ewe-remote`** (the sidecar finds it on
  PATH / `~/.local/bin`) and wiped a hand-set tunnel. `tests/marionette.py`
  now points `EWE_REMOTE_BIN` at nothing unless a test brings a stand-in.
- **An explicit `userContextId: 0` must stay local** — only a new tab with
  no container named (the command bar, New tab) takes the remote
  workspace's; restore passes `bulkOrderedOpen` / `insertTab: false` /
  `skipLoad`, links from other apps `fromExternal`.
- **`hyprctl dispatch 'hl.dsp.send_shortcut({...})'` says `ok` for any
  modifiers**, even nonsense — check what the window did (done in the nest
  with the packaged ewe Web: Ctrl+Alt+→ → →, ← moved 0 → 1 → 2 → 1).
- **Proactive Safe lists use Gecko's own events** (`DOMFormHasPassword`,
  `DOMInputPasswordAdded`, `DOMPossibleUsernameInputAdded`): they fire
  whatever `signon.*` says (only the username-only one needs
  `signon.usernameOnlyForm.enabled`).
- **eep's catalog cannot point at `[ewe]`**: `source = "arch"` resolves
  against Arch's own repositories only, so ewe Web stays an AppImage there.

## Apps in /Applications, apps made from archives (2026-11-30 / 2026-12-03, eep 0.5 / 0.6)

[[Apps Live in Applications — libraries do not]] ·
[[An Archive Becomes an App — Toolbox stays yours]] · `eep/PROTOTYPE.md`
§10 and the progress log (gotchas 44–60).

- **Applications in ewe Files is still `~/Applications`** — ewe Files is
  older than 0.6 (it does not know `/Applications`), or eep was not
  installed from its package (no `/Applications`; Files falls back).
  `sudo pacman -Syu`; `eep doctor`.
- **An app's folder can't be deleted or moved to the Trash** — on purpose:
  it is root's. Delete in ewe Files (or Komble's Uninstall) runs `eep
  remove <id>`, which asks for an administrator's password.
- **I closed the password dialog and nothing happens now** — a closed
  dialog is a no: the dropped file stays, and the watcher does not ask
  again by itself. A click on it, `eep add <file>` or `eep install <id>`
  asks again. pkexec answers 126 for a dismissed dialog and 127 for a
  refusal — neither is "try again in 20 seconds".
- **"The system has to be updated first"** (`eep doctor` →
  `pacman.behind`) — an app of Arch's repositories is installed from the
  package lists the system was last upgraded with; eep never runs
  `pacman -Sy`. `sudo pacman -Syu`, then install.
- **A `.eep` folder in `/Applications` that is not root's is not an app**
  (someone copied one in): Files shows it as a plain folder and nothing is
  started from it. Only eep's helper makes app folders.
- **A timer must never open a password dialog.** `eep gc` asks `pkcheck`
  first and leaves packages `waiting` when a question would be needed
  (gotcha 48; a systemd *user* service counts as the active session, so it
  may remove).
- **Helper gotchas (security):** pkexec hands the caller's umask on — every
  mode is said outright (54); root reading a user's download folder follows
  links and waits on pipes — `O_NOFOLLOW | O_NONBLOCK`, regular files of the
  caller's own, never more bytes than planned (55); never `pacman -U` a
  user's file (46: `LocalFileSigLevel = Optional` is Arch's default).
- **bsdtar fails on a package with UTF-8 file names under `LC_ALL=C`** —
  pacman and bsdtar run with `C.UTF-8` (58).
- **Never rename an app's folder away** — for an instant its name is free in
  a folder anybody can write to, while `/usr`'s links point at it. An
  update swaps the folder's contents (59).
- **A dropped card has the name its app's folder wants** (`GIMP.eep`): the
  helper moves the caller's card aside, and puts it back if the install
  fails (60).
- **`pacman -Qo` names packages a repository no longer has** — a found
  card's `package` is a note, never checked when the card is read, or a
  card eep 0.4 wrote becomes a "bad card" (56).
- **"Text file busy" in tests that write a program and then run it** — a
  child forked by another test thread inherits the open file. Write test
  programs from a child process (57).

**Archives (eep 0.6):**

- **An Electron app gets the wrong version** — the tarball's own `version`
  file is Electron's, not the app's (Antigravity's says 44.9.1; the app is
  2.37.0). eep reads `package.json` inside `resources/app.asar`.
- **Finding the package for a missing library** — many Arch packages
  declare no soname provides (nss, nspr, libcups, the X libraries, mesa),
  so `pacman -Sddp <soname provide>` misses them. eep keeps a small table
  and guesses by name, each guess checked to exist in the package lists.
- **JetBrains Toolbox shows twice, or starts at login after its card was
  removed** — on first start Toolbox writes its own launcher entry over
  eep's, and an autostart entry. eep never makes a found app of an entry
  whose `Exec` points into a tree eep keeps, and deletes those entries when
  the card goes. A Toolbox installed another way (the AUR package) is left
  alone: `eep add` says so.
- **Never `ldd` an untrusted program** — `ldd` can run it. eep reads
  `DT_NEEDED` from the file itself.
- **"Which one starts it?"** — the archive holds several programs and none
  is clearly the app; pick one (`eep add <archive> --program <path>`). An
  archive dropped into `/Applications` that needs this waits for Make an
  app in Files.
- **Make an app is missing from the menu** — eep is older than 0.6.0 (Files
  asks `eep --version`), or the file is not one archive of a kind eep takes
  (`.tar.gz/.tgz/.tar.xz/.txz/.tar.zst/.tzst/.tar.bz2/.tbz2/.zip`).

**AppImages (since eep 0.4, ewe-apps 0.4.2):**

- **"… was made from a file on another computer: there is nothing to
  download"** — the card was made by dropping an `.AppImage` file, so it has
  no `url`. Drop the file again on this computer.
- **"The download is not the file its card names"** — the card pins a
  `sha256` and the address now serves another file (a "latest" link, a
  re-upload). Get a newer card, or `eep update <id>` for a card with a
  `repo`.
- **A dropped `.AppImage` stays a file** — it is not an AppImage (it does
  not unpack and is no program), or it was still being copied: eep takes it
  once it has been still for a moment, and asks about a refused file only
  once until it changes.
- **Double-clicking an `.AppImage` outside Applications** still opens ewe
  Files' Run dialog (Komble install offered); inside Applications a click
  asks eep (ewe-apps 0.6).
- **Testing `eep gc`** — never in a sandboxed home on a machine with Nix: it
  runs the real `nix-store --gc`.

## Icons in the scheme's colours (2026-12-29)

- **Stray pixels left of a picture in a libewe app** (a list switched to a
  grid, a small picture standing in for a big one): iced_tiny_skia placed an
  image in whole pixels of the IMAGE, so a 16px one drawn 64px big sat up to
  3px off its bounds, outside what is repainted. Fixed in libewe's copy
  (`third_party/iced_tiny_skia/src/raster.rs`).
- **Folders are grey silhouettes at list size**: Papirus's 16px `places` are
  panel glyphs; `ewe-icons` takes the 22px drawing (`SMALL`).
- **Building Rust under `/tmp`** hits the tmpfs quota ("Disk quota exceeded",
  `ld` dies with a bus error) with one libewe app in debug and release: leave
  the target in the worktree.

## The general bug round (2026-12-05: icons, lid, wake, hibernation, RAM)

- **An app installed while the shell runs has a generic icon** (ewe Web
  after the 0.54 upgrade: an orange Reversal icon on its dock chip, in the
  launcher and the Overview — "ewe-web has no logo"). Qt reads each icon
  theme's `icon-theme.cache` once per process and trusts that snapshot: an
  icon added later stays "missing" even after `gtk-update-icon-cache`
  (proven with PySide6 — only `QIcon.setThemeSearchPaths` drops it, and QML
  cannot call that). Fix (ewe 0.55): `desktop-entries.py` (re-run on every
  app-list change) also maps each entry's Icon name to its hicolor/pixmaps
  file (`icons`); `Globals.appIconPath(name, fallback)` — `Shell.appIconPath`
  for plugins, Dock 1.7.1's apps panel — uses it when
  `Quickshell.iconPath(name, true)` comes back empty, so a themed icon still
  wins. **Repro in the nest:** the sandbox's hicolor needs an
  `icon-theme.cache` when qs starts (`gtk-update-icon-cache -t`), else Qt
  scans the folder on every lookup and the bug does not show.
- **The built-in panel stays black after opening a docked laptop.**
  Hyprland 0.57's `hl.monitor()` MERGES into the rule it holds for the
  output; `HyprMon.luaArgs` left `disabled` out of an enabled spec, so the
  saved-layout path (`Lid._open`, the re-assert, Reset displays) kept the
  lid's `disabled = true`. Only the preferred/auto fallback (which says
  `disabled = false`) ever relit it — when the set's key missed because
  Hyprland's `FALLBACK` output was in the list. Fix:
  [[Full Monitor Rules — never a dark desk]] (89). Journal: `lid: opened —
  re-enabling eDP-1 with the saved layout` (now WARN), and an ERROR
  `… is still disabled — forcing it on` if it ever happens again.
- **"Hyprland crash screen" after waking** is `/usr/share/hypr/lockdead.png`
  ("the lockscreen app died"), not a crash (no Hyprland coredump in 10
  boots). Hyprland paints it on any output without a lock surface once the
  lock is older than `misc:lockdead_screen_delay` — counted from the lock's
  creation, so always after a sleep. A wake into no display (panel blanked
  + dock unplugged while asleep; qs logs `There are no outputs - creating
  placeholder screen`) produced it. Fixed by never sleeping with every
  output dark (89); `allow_session_lock_restore` + Lock retaking the lock
  cover a shell that dies while locked.
- **Testing lid/display logic:** nested outputs cannot really be disabled.
  `tests/ewe-lid-nest-test.sh` fakes the monitors (`HS_FAKE_MONITORS`), the
  logind bridge (`HS_FAKE_LOGIND`, FIFO `$HS_WORK/logind.ctl`) and the lid
  sensor (`EWE_LID_STATE` — every re-check otherwise reads the dev laptop's
  real, open lid and flips the simulated close back) and checks the
  statements the shell asks for. **Always `HS_NO_SYSTEMCTL=1`:** a lid
  close on battery runs `zzz.sh` → `systemctl suspend-then-hibernate`.
- **Slow to turn on after hibernation, "sometimes"** = a lid shut longer
  than `HibernateDelaySec` (2 h): the image was ~12.5 GB (the kernel's 2/5
  RAM cap) read through LZO. Fix: [[Hibernation — lz4 and a third of RAM]]
  (90). Check: `cat /sys/module/hibernate/parameters/compressor` shows
  `[lz4]`; after a long sleep `journalctl -k -b -g Allocated` ≈ a third of
  RAM. Resume time itself is not in the journal (the loading kernel's log
  is discarded) — a stopwatch.
- **The old Electron browser running at every login** (≈740 MB RSS, ≈410 MB
  PSS, ewe-browser 0.9 an orphan since 0.54): its own "Start with ewe"
  wrote `…/ewe-browser --background` into `apps.startup`. ewe-setup and
  phase 60 drop that entry once (`startup-ewe-browser.done`,
  `ewe-conf set --no-hooks` — it still regenerates `startup-apps.json`);
  post_upgrade says `sudo pacman -Rns ewe-browser`. Test:
  `tests/ewe-startup-migration-test.sh`. qs (HWM 356 MB vs 276 MB after 37 h)
  and Hyprland showed no leak.
- **ewe Web: a split half, a pair or a group label dragged onto the page
  opened a new window.** Firefox's `handle_dragstart` puts the
  `tab-split-view-wrapper` (not the pressed tab) in the DataTransfer, and a
  label is no tab at all, so `EweSplit` hid its drop zone, the drop landed
  unhandled and `handle_dragend` tore the pair/group off. Now the page takes
  EVERY strip drag: a pairable tab pairs, anything else snaps back
  (tearing a tab out still works by dropping outside the window). Grouping
  had no cue because ewe.css blanks `.tab-background`; the target and the
  held tab now take the group colour. The pin indicator sat in the flow and
  pushed every row 53–107 px under the pointer — now it lies over the top
  rows. A COLLAPSED group's hover painted the whole row (a XUL vbox
  stretches `.tab-group-label-hover-highlight`): it hugs the label now.
  Tests `tests/tab_drag.py` 6, `tests/groups.py` 4 (1/6 and 1/4 on 0.2.0).
  Synthetic drags: one ExecuteAsyncScript per gesture (Firefox drops
  `_dragData` after 1 s without a drag session), lock `:active`, screen
  coordinates; Marionette turns `browser.tabs.unloadOnLowMemory` off in
  test profiles, so read the shipped prefs file, not the live pref.
- **ewe Web memory:** `ewe-web.js` turns on Firefox's low-memory tab
  unloader (Linux ships it off), calls memory low at 10 % free, keeps 4
  back/forward pages. The unloader skips tabs used in the last 10 min, the
  tab in view, tabs with sound / PiP / a call, pinned tabs until last.
- **Komble's Installed page** is the Applications folder's cards since
  [[Komble Installed Is the Applications Folder]] (91): a card missing there
  is a card `eep list --all` does not list.

## A second libewe window instead of the first one raised (2026-12-05)

**Symptom:** launching a libewe app twice gives two windows; `busctl --user
list` shows `org.ewe.<id>` owned by the NEWER process. **Cause:** zbus 5's
`BitFlags::<RequestNameFlags>::default()` is `AllowReplacement |
ReplaceExisting | DoNotQueue`, and `connection::Builder::name()` uses it:
every new launch replaced the owner instead of getting `EXISTS`. **Fix:**
`.allow_name_replacements(false).replace_existing_names(false)` on the
builder (libewe `app/single.rs`). Watch `NameOwnerChanged` with
`dbus-monitor` to see a replacement (old → new in one signal). ([[libewe]])

## libewe rows 26px instead of 32; animations twice as fast at speed 2 (2026-12-05)

**Rows:** iced_widget 0.14.2 silently drops a `space()` whose width or
height is zero, so the zero-width min-height strut libewe used vanished and
List rows, badges, key caps and toasts lost their minimum sizes. A
1px-wide strut survives. **Speed:** `ewe-theme` writes the motion table
already divided by `[desktop.animations] speed` (and, under Reduce motion,
`durBase`/`durSlow` equal `durFast`); libewe divided again and zeroed fades.
Read the durations as written; only movement is cut under Reduce motion
(`Motion::travel`). ([[libewe]])

## ewe Files on libewe (2026-12-06, ewe-apps 0.8)

What the port of ewe Files to [[libewe]] ran into
([[ewe Files Is a libewe App — drawn in software]]); more in
`ewe-apps/docs/FILES-LIBEWE.md` ("Gotchas met …": iced buttons top-align
their content, no min-width, the `svg` widget parses its file in layout, a
PNG handle is decoded while drawing, a cache that evicts by load time
thrashes when the screen holds more than it does).

- **No drag and drop with other apps:** winit 0.30 has no Wayland data
  device — `FileDropped` never fires and nothing can start a drag — so
  libewe's `transfer` joins the app's own `wl_display` on its own event
  queue with its own `wl_data_device`, as smithay-clipboard does for iced's
  text clipboard. Test it with libewe's `tools/transfer-peer` in a headless
  cage; hold Ctrl as a modifier state (`wtype -M ctrl`), because a virtual
  keyboard that exits releases its keys.
- **Toasts, menus and dialogs went darker frame by frame:** iced_tiny_skia
  0.14.1 drew a quad's shadow unclipped and outside the damage, so every
  partial redraw painted it again over pixels nobody cleared; libewe vendors
  the crate patched (`third_party/iced_tiny_skia`) and every app patches it
  in at libewe's rev.
- **Scrolling at 47 fps:** under `opt-level = "s"` tiny-skia's pixel
  pipelines were 77 % of a frame and about twice as slow (21.9 vs 9.6 ms a
  frame), so the release profile gives `tiny-skia`, `tiny-skia-path` and
  `iced_tiny_skia` `opt-level = 3`. The grid was worse (24 fps) because it
  damaged 47–89 rectangles a frame and the renderer walks every layer once
  per rectangle — the patched renderer merges more than 8 into their
  bounding box and fills the clip mask once per clip (`EWE_TS_TRACE=1`
  prints what a frame redraws).
- **wgpu looked slow and heavy in the harness:** headless cage on
  `WLR_RENDERER=pixman` offers no `linux-dmabuf`, which Mesa's Intel Vulkan
  WSI needs, so wgpu ran on llvmpipe (software Vulkan); run cage with
  `WLR_RENDERER=gles2` to measure the real GPU.
- **A hung network mount froze the window:** `inotify_add_watch` resolves
  its path, and on a FUSE/sshfs mount that waits for the server, so watches
  are set by one worker thread in order — never on the UI thread (a second
  launch's `stat`s and the prefs file too).
- **Eject said "busy" after a PDF was looked at:** poppler documents hold
  their file open, and the PDF worker kept the last three for the life of
  the process; `pdf::release(root)` closes them when the quick look or the
  window closes and before an unmount or eject.
- **libewe's gallery goldens failed in CI (2026-12-06):** the Arch container
  had no CJK face, so the focus page's Japanese line drew as boxes, and with
  no locale cosmic-text chose another CJK fallback (the line sat 2 px
  higher); CI installs `adobe-source-han-sans-otc-fonts` (the face ewe
  ships) and runs tests and shots under `LANG=en_US.UTF-8`, the locale the
  goldens were drawn in.

- **Every menu's icon and words sat 4px high** (0.8.0, fixed in 0.8.1 /
  libewe#1): a widget that gives its content a fixed height and then
  centres it (libewe's menu row) laid a Shrink `row![]` out under limits
  whose minimum was that height. iced resolves the row to the minimum but
  centres its children only inside the tallest child (a Shrink length
  *compresses* the cross axis), so the row filled the 28px and its items
  sat in its top 20px — and the parent's own centring had nothing to move.
  Lay such content out with `limits.loose()` (or give the row
  `.height(Fill)`), then centre it. Same family as "iced buttons top-align
  their content" in FILES-LIBEWE.md.

- **An app update leaves the old process running** (found at ewe Sync's
  switch to libewe, 0.19): `pacman -Syu` replaces `/usr/bin/ewe-sync`, but the
  session's `ewe-sync --hidden` from before keeps running the old code until
  log-out — and 0.18 took no runner lock, so a 0.19 window opened meanwhile
  would have run a second folder runner on the same folders. Tell an older
  build from this one by the file, not the name: `/proc/<pid>/exe` of a
  process started before the update points at the replaced (deleted) file,
  another inode than `/proc/self/exe`. Don't treat a process of the same file
  as "another" — a second launch that has not handed over to the single
  instance yet would turn the first one passive; the runner lock answers for
  those. Any resident app whose new version changes how instances agree needs
  this for one release.

## "Up to date" with updates waiting; the wrong app's icon (2026-12-07, ewe 0.55.1, Komble 0.29)

- **Every update count says "up to date" on a fresh install** (bar, Welcome,
  Komble's Updates, `update.sh --check`): `checkupdates` runs
  `fakeroot -- pacman -Sy` into its own database and, without `fakeroot`,
  stops with `==> ERROR: Cannot find the fakeroot binary`, exit 1 — the bar
  then keeps its last count (none on a new install) and Komble reads an
  empty list. base-devel brought `fakeroot` until ewe 0.44 dropped
  base-devel (decision 57). Fixed: `fakeroot` in ewe's
  `packages/common.list` (0.55.1) and Komble's depends (0.29). Check:
  `pacman -Q fakeroot`; `checkupdates; echo $?` (0 = updates, 2 = none,
  1 = error). A machine without it gets it with its next `pacman -Syu`.
  Dropping a package group: list what its members did for us.
- **A Komble card shows another app's icon, every time** (komble-next, found
  before 0.29 shipped): each icon download wrote `.{pid}.tmp` and renamed it
  to the address's hash; with six downloads at once, two finishing together
  renamed one's bytes under the other's name, and the disk cache served the
  wrong picture from then on (LM Studio drew Spotify's). Fixed: a temp name
  per download (`services/icons.rs` `tmp_name()`), a test that fails on the
  shared name. Clear a bad cache:
  `rm -r ~/.cache/io.github.komble.arch/icons`. Any write-then-rename cache
  with parallel writers needs a name per writer, not per process.

## ewe Settings on libewe (2026-12-13, ewe Settings 0.28)

- **A late answer lands on a page that was shown again** (found by the review before release):
  a page's state starts over each time it is shown, so an async answer from the previous visit
  (Keyboard and mouse's `hyprctl eval`) wrote the fresh state's defaults — every per-device
  input override would have been wiped. Tag every job with the page's sequence number and drop
  a mismatch; never write before the page has loaded what it writes back.
- **iced's `pick_list` publishes `on_selected` for the value already shown** (bits-ui did not):
  re-picking the current resolution re-applied it and opened the revert dialog; re-picking the
  time zone ran `pkexec`. Guard every select's write on "is it a new value".
- **tiny-skia leaves cached text unclipped** when a widget's clip lies inside its layer: a
  select scrolled just above the page's scroll area drew its value over the page header. Draw
  such a widget in a layer of its own visible part (libewe ask).
- **The nested harness's `spawn` does not sandbox the app's HOME**: an app started with
  `driver.sh spawn <cmd>` inherits the nested Hyprland's environment — the real `HOME` (only
  the shell gets the sandbox). Start test apps as `driver.sh spawn "env HOME=$HS_WORK/home
  XDG_CONFIG_HOME=… <cmd>"`; the nest also runs `hypr-min.lua`, not `hyprland.lua`, so add a
  window rule under test with `driver.sh hc eval 'hl.window_rule({…})'`.
- **Settings floats by its title**: `hyprland.lua` matches `^ewe [Ss]ettings$`, not the class
  — a port's window must keep that exact title whatever its binary is called.

## Shaun's Assistant (2026-12-12, ewe-companion 0.4.0-beta, ewe 0.56)

- **An Assistant run sees no Gmail at all, at random:** Claude Code in `-p`
  may start the first turn before the claude.ai connectors connect (the
  init message lists them `pending`). The run sets
  `CLAUDE_CODE_MCP_CONNECTOR_PREWAIT_MS=20000` and
  `MCP_CONNECTION_NONBLOCKING=false`; check them in `ewe-companion/crates/
  daemon/src/assistant.rs` `claude_command`. `--setting-sources ""` keeps
  the connectors (they come from the account); `--strict-mcp-config` drops
  them.
- **"The assistant needs Claude Code":** `claude` is not on PATH, or not
  logged in with the claude.ai account (`claude` once in a terminal).
  `claude mcp list` must show `claude.ai Gmail: … ✔ Connected` lines; the
  panel's "look again" reruns it.
- **A card waits and nothing happens:** the Assistant's cards wait for a
  click up to 30 minutes, even across a lock; `ewe-companion assistant log`
  shows each decision (`asked denied`, `asked timeout` …), never content.
  Off stops every run and refuses the cards.
- Test it with `ewe-companion/tests/assistant.sh` (a fake `claude` that
  starts the real `ewe-companion mcp`), never a script against the real
  `claude` (it spends the plan and reads the mail). [[Shaun's Assistant — one gate before every action]]

## A closed SSH approve prompt allowed the key (2026-12-13, Safe 0.5.4)

- **Symptom:** none visible — closing Safe's "Allow ssh (from git) to use GitHub key?" prompt
  with Super+Q signed anyway. Found by reading the window's code for the libewe port, then
  proven in the nested harness (`driver.sh spawn` the prompt with a sandboxed HOME and
  `XDG_RUNTIME_DIR`, `hc dispatch 'hl.dsp.window.close()'`, read the exit code): 0.5.3 → 0.
- **Why:** Tauri ends the process with 0 when its last window closes; the agent took exit 0 as
  Allow. Deny, Esc and the countdown called `quit(1)` and were right.
- **Fix (0.5.4):** the agent allows only on the line `allow` on the prompt's stdout AND exit 0;
  the line is read on a thread while the prompt runs (a helper process holding the pipe can't
  hold the agent); every compact prompt exits 1 on `RunEvent::ExitRequested { code: None }`.
  Check: `ewe-safe-app --approve` closed → exit 1, nothing printed; Allow → 0 + `allow`.
- **Lesson:** an exit code that means "yes" must be the only path to 0 — test the window
  manager's close, not just your own buttons.

## Games, quiet laptop power, Shaun's terminal (2026-12-13, ewe 0.57)

From the owner's Dota 2 report and the wave that answered it ([[Games Behave Like Games]],
[[Quiet Laptop Power — the sustained limit follows the profile]],
[[Shaun's Setup Ideas and Terminal — reads in a sandbox, the rest a card]]).

- **Dota 2 runs under XWayland whatever ewe exports:** its `game/dota.sh` sets
  `SDL_VIDEO_DRIVER=x11` unless already set, and ewe exports only SDL2's name
  `SDL_VIDEODRIVER=wayland`. As an X11 window, Super+F resizes it to the display (2560×1440)
  and Dota renders at that size: 2.3× the pixels of its 1600×1000 borderless window, which an
  integrated GPU feels as lag. Check: `hyprctl clients -j` (`xwayland: true`) and Dota's
  `video.txt`. ewe 0.57 does not change `dota.sh`; it fullscreens the game once on the game
  display, and a game you take out of fullscreen stays windowed.
- **Hyprland 0.57.2 cannot set a window's content type after it opened:** `setprop` has no
  `content`, and a tag added later does not re-run a static rule (checked in the nest and the
  source). So `content = "game"` (and `direct_scanout = 2`) works only for windows a class rule
  knows at open (`steam_app_N`, gamescope); for a game known only by `SteamAppId` (Dota, class
  `dota2`) `ewe-game scan` sets `render.direct_scanout = 1` while it is fullscreen and back to 2
  after. Check: `ewe-game trace` (`directScanoutTo`).
- **"The game takes 15–16 GB":** an integrated GPU's memory is RAM. `/proc/meminfo`
  `GPUActive` (held now) and `GPUReclaim` (the driver's cache, given back under pressure)
  count as used in most meters; on the owner's laptop 3.5 GB with no game running. Dota also
  leaks per match (Valve's Dota-2 #3586, open: restart it after 2–3 matches). System monitor
  2.2.0 shows the graphics share on its own; `GPUReclaim` was already left out (2.0.1).
- **An ASUS laptop is loud in every power mode on Linux:** `platform_profile` changes only the
  fan curve and EPP; the firmware's PL1 stays 37 W in Quiet, Balanced and Performance (Windows'
  DTT holds 12/17/24 W). Check: `cat /sys/class/powercap/intel-rapl{,-mmio}:0/constraint_0_power_limit_uw`
  and `ewe-power status`. Fix: Quiet power limits (Settings → Power, `ewe-power set auto`) — off
  on a machine that updated to 0.57, on for a new install.
- **`ewe-game status` said `boost_allowed: false` on every machine:** it looked for the polkit
  rule in `/etc/polkit-1/rules.d`, which only root and polkit can read. Never test for a rule's
  file as a user — ask polkit: `pkcheck --action-id <id> --process $$` (exit 0 = allowed).
- **A game setting during game mode brought the effects back:** `ewe-conf set desktop.game.*`
  ran the theme hook and `hyprctl reload`, which undid game mode's animations/blur/shadows off.
  Since 0.57 `game` is its own domain (writes `user-theme.json` only); ewe Settings' `set_conf`
  skips the reload for `desktop.game` keys. Any new game key must stay in that domain.
- **The tile said Ultra while game mode ran Balanced:** older versions wrote the default
  `"gameLevel": "ultra"` into every `user-theme.json`, and Settings saved that whole file back.
  The tile now shows `ewe-game status`'s `effective_level`; ewe-setup and phase 60 run `ewe-conf
  apply --only game --no-hooks`; Settings never absorbs a game key.
- **One missed `hyprctl` answer ended game mode mid-game** (found by review): a failed or
  timed-out `hyprctl clients` read as "no windows". It is "no answer" now — scan changes
  nothing and says `"hyprland": false`.
- **`SteamAppId` is inherited by everything a game starts** (a browser for a sign-in, helpers
  Steam's reaper adopts): a game is its class, or `SteamAppId` AND its own program under
  `steamapps/common` or Wine's.
- **eep's hidden `.desktop` copies carry the original's marks:** to hide Steam's card, eep
  copies the entry in force — which may be ewe's frame-cap copy with `X-Ewe-Game=frame-cap` —
  and adds `NoDisplay=true` + `X-Eep-Hides`. A mark alone does not make a file ewe's: check for
  `NoDisplay`/`X-Eep-Hides` before rewriting or deleting (ewe-game and `uninstall.sh` do).
  ewe's entry runs `steam` from PATH, so eep's copy still starts Steam once the shim is gone.
- **Testing game placement in the nest:** the nest loads `hypr-min.lua`, not `hyprland.lua`
  (pass the game rules with `HS_EXTRA_LUA`); a second display is `hyprctl output create
  headless DP-9`; give `ewe-game` its own `EWE_GAME_STATE`, HOME and XDG dirs and fake
  busctl/systemctl/gamemoded (`EWE_GAME_TOOL`, `EWE_GAME_NO_SCOPE=1`) — the default state file
  is the LIVE `game.json`, and a real toggle changes the live power profile.
- **Never run the real `sudo` in a test** (Shaun's watched terminal, 2026-12-13): a probe of
  what `script` keeps sent a made-up password to the real sudo twice, and faillock counted both
  — three in 15 minutes lock sudo for 10. Probe a silent prompt with bash's `read -s`
  (`ewe-companion/tests/advisor.sh`).
- **An agent's read must not run in `$HOME`:** a relative path is then a home file
  (`grep --color . .zsh_history` sent a history, and Claude Code's OAuth tokens, to the
  model). The Assistant's reads take absolute paths only, run in an empty working folder inside
  bubblewrap with an empty tmpfs home, and a card's folder is resolved first — a missing one is
  an error, never home.
- **`systemctl --user` needs the host's process ids inside bwrap** (the user manager checks who
  asks: "No data available" under `--unshare-pid`); every other read gets its own pid namespace.
- **`script` logs more than the screen:** a "Script started on … [COMMAND=…]" header and
  COMMAND_EXIT_CODE even with `-q`, and type-ahead echoed before a silent prompt. Shaun drops
  both, logs typed input with `-I` and takes every typed line out of the output.

## The libewe wave (2026-12-14: drops on Hyprland, Mail pictures, Safe 0.6, ewe Mobile 0.3, ewe-apps 0.9, ewe Mail 0.2)

- **Drops from other apps do nothing on Hyprland, but work in cage** (every libewe app until
  libewe#12). *Symptom:* drag a file from another app onto ewe Files (0.8.1) or any libewe
  window on Hyprland — nothing happens, the source sees `cancelled`; files copied in another
  app do not paste. The same drag in a headless cage works. *Why:* Hyprland 0.57.2 gives a drag
  and the selection only to a client's **first** `wl_data_device` (`DataDevice.cpp`
  `dataDeviceForClient()` is a find-first; `PrimarySelection.cpp` the same). A libewe app had
  two: smithay-clipboard's (iced's text clipboard, made first) and libewe's transfer worker's.
  wlroots sends to every device, so cage hid it. Then Hyprland sends an offer's only `action`
  *before* `enter` and ignores `set_actions`, so a drop came with no settled action and was
  refused silently. *Fix* (libewe#12, `ddb04cb`): the transfer worker is the app's only data
  device and serves iced's text clipboard through a patched `clipboard_wayland`
  (`third_party/`); a drop with no settled action takes what the source allows; a text paste
  gives up after 2.5 s. *Rules:* every libewe app adds `[patch.crates-io] clipboard_wayland = {
  git = libewe, rev }` beside `iced_tiny_skia` (it does not build without); an app with its own
  runtime calls `ewe::transfer::serve_text_clipboard()` first in `main` and
  `transfer::attach`/`detach` per window (libewe#13); **never make a second
  `wl_data_device`**. Test drops in the nested Hyprland, not only in cage. Shipped in ewe
  Settings 0.29.1, ewe Sync 0.19.1, Komble 0.29.1, Safe 0.6, ewe Mobile 0.3, ewe-apps 0.9 and
  ewe Mail 0.2. [[libewe]]
- **Mail pictures loaded on open** (ewe Mail 0.1.0, fixed in 0.1.1-beta). *Symptom:* none you
  see — a crafted newsletter's tracking picture loaded the moment it was opened, with no
  "Pictures are hidden" bar, even with `remote_images = "ask"`. *Why:* "pictures allowed" was
  decided from a **text scan** (`clean.rs` `names_remote`): when it found no remote address,
  the frame's CSP allowed `http(s)` pictures. The scan missed spellings the engine still
  fetches: a CSS escape (`url(\68ttp://…)`), a leading space, a CSS line continuation,
  entities (`url(&quot;http…&quot;)`), `image-set()`. *Fix:* pictures load only on Show,
  Always for the sender or `remote_images = "always"`; the scan only decides whether the bar
  shows (and now reads those spellings too). *Lesson:* **never decide "remote content allowed"
  from a text scan** — a scan may offer a choice, never grant it; the engine always reads more
  spellings than a scan. ewe Mail 0.2 (libewe) keeps the rule: its gate answers only `data:`
  and the pictures the person allowed, and never fetches. [[ewe Mail]]
- **Where a libewe app's panic is** — libewe logs it under the **app id**:
  `journalctl -t <id> -p crit` with `ewe-files-app`, `ewe-viewer`, `ewe-player`,
  `ewe-settings`, `ewe-sync`, `komble`, `ewe-mobile`, `ewe-mail-app`, and for Safe **`ewe-safe`**
  (the window; 0.5.x used `-t ewe-safe-app`) and `ewe-safe-unlock` (a prompt).
- **ewe Viewer: a Kindle book says "cannot show this"** (0.9, a known regression). MOBI, AZW3
  and KF8 books opened in 0.8.1 (foliate's `mobi.js`); the Rust `mobi` crate cannot read them
  (no KF8, broken trailing entries) and there is no port yet. Use Open with on that page. The
  owner decides: a Rust port of `mobi.js`, verified on real books, or the gap.
- **ewe Viewer forgot its small settings once** (0.9): the PDF sidebar, night mode, book theme
  and font, comic spread … were in WebKit's localStorage and start at their defaults. Reading
  places (`positions.json`) are kept. Not a bug.
- **ewe Mobile asks which phone again** (0.3): the phone in use and the Screen options were in
  WebKit's localStorage; pick them once, they are now in `$XDG_STATE_HOME/ewe-mobile/`.
- **After Safe 0.6, once:** `systemctl --user daemon-reload && systemctl --user restart
  ewe-safe.socket` (locks the safe).
- **A flaky ewe Files test in CI:** `apps::tests::takes_archives_asks_eep_once_per_binary`
  writes a fake `eep` script and runs it at once with a 2 s limit; under load it times out.
  Rerun; harden it (a longer limit, or wait for the script).

## ewe's apps on every install, ewe Browser retired (2026-12-14, ewe-os 0.19, ewe 0.57.1)

- **The live ISO shows an empty desktop: no installer window** (the first 0.19 test ISO, CI run
  49262592863). *Why:* `ewe-installer` is a Tauri app and links WebKitGTK 4.1; it used to arrive
  as a dependency of ewe's own Tauri apps, and since the libewe wave none of them pulls it —
  the installer died at start ("cannot open libwebkit2gtk-4.1.so.0", on tty3). *Fix:*
  `webkit2gtk-4.1` named in `iso/packages.x86_64`; `installer/tests/helper-test.sh` guards it.
  The terminal installer (`ewe-install` on tty3) works on such an image. *Lesson:* when an app
  leaves a toolkit, check what else silently relied on its dependencies. [[ewe-os ISO]]
- **chipass on a new install** — "There are 5 providers available for org.freedesktop.secrets"
  in the install log and an app called chipass (a whole second password manager) beside the
  gnome-keyring ewe uses (ISO ≤ 0.18 and their live sessions). *Why:* qtkeychain (Nextcloud's
  client) wants any `org.freedesktop.secrets`; unclaimed, pacman took its first offer. *Fix:*
  `gnome-keyring` named in the layer's pacman run (`ewe-install`) and in `packages.x86_64`. On an
  old install: `sudo pacman -Rs chipass` (gnome-keyring stays; ewe depends on it).
- **gnu-free-fonts on a new install** — "There are 11 providers available for ttf-font" (ISO ≤
  0.18): ewe Web asks for any `ttf-font`. `noto-fonts` (an ewe dependency anyway) is named in the
  same run now; `sudo pacman -Rs gnu-free-fonts` cleans an old one. *Rule for both:* **name every
  virtual's provider** in an install's pacman run (`jack` → pipewire-jack too).
- **ewe Safe or ewe Mobile is missing** — a computer installed from ISO 0.18 or older got them
  only when picked (ewe Mobile on the Apps screen, ewe Safe with its plugin), and an upgrade
  never adds them (`ewe` does not depend on them, on purpose — decision 104). `sudo pacman -S
  ewe-safe ewe-mobile`.
- **"Replace ewe-browser with ewe/ewe?"** on `pacman -Syu` (ewe 0.57.1) — expected, answer yes
  (the default): ewe Browser is retired. Its bookmarks, history and settings stay in
  `~/.config/ewe-browser/` and on the account under `ewe/browser/`; ewe Web imports none of it
  yet. **Folders opened nothing** on a machine where ewe Browser's *Use ewe browser for folders*
  was on (`ewe-browser-folders.desktop` the folder default, its program gone) — the next login's
  `start-hyprland.sh` removes the entry and gives folders back to ewe Files, links to ewe Web.
- **ewe Mobile's *Watch on phone* does nothing for a browser video** (since ewe 0.57.1, open):
  `watch.rs` asks `ewe-browser tabs` for the page's address; ewe Web has no such verb.
- **`vm.sh shot` says "no surface" under `--video`** (ewe-os `scripts/vm.sh`): QMP's screendump
  cannot read a GL scanout (virgl). Check the guest with `vm.sh ga`; install headless, then boot
  the disk with `--video` only for the take. Without a window rule QEMU's window tiled to 784×872
  and the guest took that mode — hold the window at 1920×1080 (`docs/RECORDING.md`).
- **A local `file://` pacman repo rewritten within the same second gives "there is nothing to
  do"** (the *Replace ewe-browser?* test in a podman container). *Why:* `pacman -Sy` fetches a
  repo's db only if it is newer than the copy it has, and the comparison is by modification time
  to the second; a db rebuilt in the same second as the last sync counts as unchanged, so the
  new package is never seen. *Fix:* `pacman -Syy` (force the refresh), or let a second pass (or
  `touch` the db a second later) before syncing. A test that "proves nothing changes" may be
  proving only this. [[ewe-repo]]
- **In QEMU the installer's "Restart now" boots the ISO again, not the new disk** (ewe-os
  `scripts/vm.sh`): `-boot d` makes OVMF rebuild BootOrder from fw_cfg and drop the disk's
  entry. A VM quirk — on real hardware `bootctl install` writes the NVRAM entry and the
  fallback `BOOTX64.EFI`. `vm.sh down`, then `vm.sh reboot-disk` (the owner's demo
  `start.sh --after` does that).
- **Ctrl+A selects the whole installer page** when no text field has focus (0.19, open: a
  one-line CSS fix).
- **An installer from ISO ≤ 0.18 stopped after the disk was erased** with "invalid username" /
  "invalid hostname": "2pac" or "My PC" passed *Your login* and failed the helper's own check.
  0.19 refuses them on the screen; on an old stick use lowercase letters and digits, a letter
  first, then *Retry*. The same old images list alias time zones twice (Asia/Ulan_Bator beside
  Asia/Ulaanbaatar) — either works.

## A dialog in every window; Komble twice (2026-12-18, ewe-apps 0.9.2, Komble 0.29.3)

- **ewe Files: Properties (any dialog) showed in every Files window** (ewe-apps ≤ 0.9.1).
  *Why:* one `files.dialog` slot, and every window's view drew it; toasts and the Install card
  too, and Esc, the arrows and type-ahead were held in all windows while it was up. *Fix:* the
  dialog keeps its window (`Files::show_dialog(d, win)`, `dialog_over(id)`); a closed window
  takes its dialog along (a *Connect* card moves on). On 0.9.1: close the dialog with *Done*.
- **Komble: two identical windows, each dialog in both** — after opening Komble while its window
  was closed mid-install (Komble ≤ 0.29.2). *Why:* libewe opens the main window for a second
  launch before `App::activate`, and `ops::reopen` opened another `WindowSpec::new(MAIN)`; a
  window that is not the main one draws `view_window`, whose default is the main view. *Fix:*
  `reopen` asks `core.open_main_window()`; libewe#14 (`57391a9`) makes `Core::open_window`
  refuse a second main-kind window while one is opening. On 0.29.2: close either window.
- *Rule for a libewe app with more than one window:* what is over a window (a dialog, a menu,
  toasts, key handling) is that window's, drawn in its view only — check with two windows
  rendered in a test (`test::simulator_sized` per window id). [[libewe]]
- **libewe's "Gallery goldens" failed on a PR that changed no drawing** (from 2026-12-14): the
  focus page's Japanese line takes its fallback face from the machine, and CI's Arch container
  changed it — untouched `origin/main` gave the same two hashes. Run the check on a detached
  main worktree before blaming the change; CI is the reference (`b56fd2e`, as `411dac7`).

## Settings sync stopped for good, and nothing said so (2026-12-18, ewe 0.57.3)

- **Symptom.** Changes on one computer never reach the others, with no message anywhere.
  `ewe-conf sync-status` → `"conflict": "remote-exists"` **with**
  `"remote_is_this_machine": true`; the `id` in `~/.local/state/ewe/sync.json` is empty; every
  line of `sync.log` is `remote-exists` (298 in a row on the owner's desktop, 2026-12-15 → 18).
- **Why.** `ewe-conf` read the reply's `ETag` header in that exact spelling
  (`dict(resp.headers)` keeps the case the server sent). A Nextcloud behind Cloudflare answers
  `etag`, so every save asked for the ETag in a second request; the one time that request
  failed, the record got an empty `id`. "Has this machine synced?" was `bool(rec["id"])`, and a
  machine that never synced is refused while the account holds a file — for good.
- **Fix.** ewe 0.57.3: `_hdr` reads a header in any case; `_synced_here` counts a record with
  a `sha256` as a machine that synced, so the next `sync`, `push` or `sync-status` adopts the
  ETag by the bytes (a stuck machine heals itself); an ETag is recorded only when it came with
  this machine's bytes, else the push is ok with `"warning": "etag-unknown"`. On 0.57.2 and
  earlier, once: `ewe-conf push --force` — safe while `remote_is_this_machine` is true.
- **Is a server behind such a proxy?** `curl -s --http1.1 -D - -o /dev/null
  https://<server>/status.php`: header names in lower case (`content-security-policy`,
  `x-frame-options`) and `Server: cloudflare`.
- **In the tests:** `tests/mock-nextcloud.py` switches `lower_headers`, `no_etag`,
  `refuse_get`, `foreign_after_put`, and the `asked` counter (how often a client had to ask
  about `ewe.conf`); `tests/ewe-conf-sync-test.sh` 15–19, `tests/ewe-conf-merge-test.sh` 8e.
- *Still open:* nothing on screen says that sync has stopped — RFC-017 §5.7
  ([[ewe.conf v2 — one file, every setting, synced like a Mac]]).

## Insomnia says on, and the computer still sleeps after the lid was closed (2026-12-28, ewe 0.57.4)

- **Symptom.** Insomnia on, the lid closed and opened (or a display unplugged and back): the eye is
  still in the bar, `qs ipc call ewe.insomnia status` says `"on":true`, and hypridle fires anyway.
  Off and on changes nothing; restarting the shell does.
- **Why, first half.** An `IdleInhibitor` belongs to a surface. Hyprland closes a layer surface for
  good when its output goes; a lone `PanelWindow` is not made again. One surface on one display =
  one lid from holding nothing. Same in `Screensaver.qml` (media, calls, fullscreen).
- **Why, second half.** Hyprland 0.57.2's `IdleInhibitor.cpp` looks at inhibitors only when one is
  made or destroyed, and skips one whose surface is not mapped; mapping it later checks nothing. An
  inhibitor made together with its window therefore holds nothing.
- **Fix.** ewe 0.57.4 / Insomnia 1.0.3: the surface inside `Variants { model: Quickshell.screens }`,
  and `IdleInhibitor.enabled` only 1 s after the surface's first `frameSwapped`. Copy both halves
  for any new inhibitor.
- **Test.** `tests/ewe-insomnia-nest-test.sh` (a Wayland session, `hypridle`, `jq`): a real hypridle
  with a 3 s stage while nested outputs go and come back. The 0.19.2 ISO pass did the same on an
  installed system in QEMU, with a real suspend (`rtcwake -m no -s 25`, then `systemctl suspend`;
  the VM's own picture stays dark after it: virtio-gpu loses its buffers in S3). A real lid is not
  covered.

## Two things a first or slow start left behind (2026-12-28, fixed in eep 0.6.1 and ewe 0.57.5)

- **`eep-refresh.path` failed, `unit-start-limit-hit`** (eep 0.6.0). The first login writes a card
  for every app it finds (27 in the live session); each change of `/Applications` started
  `eep-refresh.service`, five starts in 10 s are systemd's limit, and the path unit fails with the
  service it starts. Until the next boot a card's folder deleted by hand kept its links in `/usr`.
  **Fix** (0.6.1): `StartLimitIntervalSec=0` and `ExecStartPre=sleep 2` on the service, so a burst
  is one or two looks. The upgrade also starts a path unit that had failed. **Any unit a `.path`
  starts on a folder others write to needs its start limit lifted.** Test: eep's
  `test/refresh-path.sh`, a real systemd, in CI. An older eep, by hand: `sudo systemctl reset-failed
  eep-refresh.path eep-refresh.service && sudo systemctl start eep-refresh.path`.
- **A flat dark desktop, no wallpaper.** `wallpaper.sh` started awww's daemon, waited 0.4 s and asked
  once; on a slow start the daemon was not ready and nothing asked again. `awww query` then says
  `color: 000000`. **Fix** (0.57.5): it asks `awww query` which displays the daemon has and draws each
  as it appears, for up to half a minute; a display the daemon does not have holds up no other.
  `awww query` itself waits 0.5 s for a daemon that is not there, so a first question sent at once
  costs more than the short sleep before it. Tests: `tests/ewe-wallpaper-test.sh`, and
  `tests/ewe-wallpaper-nest-test.sh` with the real daemon 0 to 8 s late. By hand:
  `~/.config/hypr/scripts/wallpaper.sh --reapply`.

## A click on a row does nothing in a libewe list (2026-12-28, ewe Mail 0.3.0)

- **Symptom.** ewe Mail 0.2.0: a click selects the row's hover and opens nothing; Enter opens.
- **Why.** libewe's virtual list takes the press itself (rows can be dragged and range-selected), so
  a button or `mouse_area` inside a row never sees a click. A test that sends the row's message
  passes; only one that clicks fails.
- **Fix.** Give the list `.selection(&sel).on_select(…)` and answer `Pick::Click` / `Pick::Move`.
  Test with a real click (`app/tests/flows.rs`, `a_click_on_a_row_opens_its_conversation`).

## A libewe app scrolls in steps, the processor busy (2026-12-29, libewe `2f9da52`)

- **Symptom.** Safe's list of logins lagged on the owner's 2880×1800 screen; 190 items as much as
  5000, so the list was not the cause.
- **Why.** The software renderer filled each quad's whole path for every damaged region: the pane's
  background over the whole window, again and again, about 100 ms a frame.
- **Fix.** A quad is cut to what the clip can see (libewe#15). An app that still lags is on an older
  rev: compare its pin with the table in [[libewe]]. Measure with Safe's `window/tests/scroll.rs`.

## The new logo: a boot screen too fast, a wallpaper with the old sheep, a name that would not change (2026-12-30, ewe 0.59)

- **The boot loop ran 2.3 times too fast.** Plymouth's `two-step` module plays `throbber-*.png` in two
  seconds a round whatever their number (`THROBBER_DURATION`, `ply-throbber.c`), and shows 30 of them
  a second. Compose the loop for two seconds: 60 frames. The `script` module has no such limit, but
  its password box cannot show the keyboard layout.
- **The wallpapers kept the old logo.** Nobody had listed them: they are named after their colours.
  List every image (`git ls-files`), make a contact sheet, look.
- **Web still called itself "ewe Web" after the build.** `ewe/branding` is read at configure time:
  `tools/build.sh dev configure`, then build.
- **Watching a boot:** `scripts/vm.sh up <iso>` and a QMP `screendump` four times a second from
  power-on. To replay the splash without a restart: stop greetd, `plymouthd --mode=boot
  --tty=/dev/tty1`, `plymouth show-splash`, `plymouth ask-for-password`, `plymouth quit`.
- **A publish that says success while `ewe.db` has the old version** is GitHub's cache, up to an hour.
  Wait for it before the ISO ([[Release Checklist]]).
- **The Android repo's CI is red though its code passed:** the artifact storage of private repos is
  full; only the two upload steps fail.

## The control centre or a popup ignores the Glass slider (2026-12-30, ewe 0.60)

- **Symptom.** The dock is glass, the control centre, Shaun and the menus are solid.
- **Why.** By design until 0.60 (D13). Since then every `surface*` role is glass
  ([[Glass Everywhere — one slider, every surface]]). Still solid: a `solid*` role, a literal colour,
  Reduce transparency or Increase contrast. Clear but sharp: `EWE_NO_BLUR=1`, or a `user.lua` from
  before 0.60.
- **A fill turned black?** `Theme._f()` answers a string; `withAlpha()` on it is black. Go through a
  `color` property first.

## The nested shell reached the live companion (2026-12-30)

- **Symptom.** A nested shell with `HS_PLUGINS=1` started; the owner's own Shaun lost its open
  conversation and its settings.
- **Why.** `ewe.companion` connects to `$XDG_RUNTIME_DIR/…`, which the nest shares with the host, and
  sends its settings at once; the sandbox's said "no provider".
- **Fix.** `driver.sh` sets `EWE_COMPANION_SOCK` to a path in the sandbox (ewe 0.60). On an
  older checkout set it yourself. To see a real notch use `ewe-companion/tests/island.sh`.

## "Is a window fullscreen?" answers wrong (2026-12-30, Quickshell 0.3.2)

- The Wayland toplevel's `fullscreen` is true for a **maximized** window too, and
  `HyprlandWorkspace.hasFullscreen` was true over two tiled ones. Use the activated Hyprland
  toplevel's `lastIpcObject.fullscreen >= 2` (`PointerClick.qml`, `overFullscreen`).

## Three small QML traps (2026-12-30)

- A `FileView` on a file that does not exist yet is **not watched**: when it appears nobody hears.
  Remember the failed load and `reload()` at the next use.
- A tooltip placed from its size in a handler uses the **previous** label's size (layout comes
  after): bind `x` and `y` to the real width and height instead (`TooltipHost.qml`).
- `hyprctl setcursor` reads the whole theme on the compositor's main thread: about 30 ms for Mocu
  at 48 px. Anything that changes the pointer often needs a trimmed theme (`bin/ewe-cursor`).

## A shadow in an SVG changes the drawing's own colours (2027-01-01, librsvg)

- A shape sent through `feDropShadow` came out `#0d0d0d` instead of `#0b0a08`;
  `color-interpolation-filters="sRGB"` did not help. Draw the shadow from a copy of the shape and the
  shape itself outside the filter (`ewe-cursors/build.py`, `Pen.svg`).

## Related

- [[Testing and QA]] · [[Development Loops]] · [[Rules of the House]] ·
  [[Roadmap — ewe-cast]] · [[Plugin System]] · [[Quiet Lid — touch only a disabled panel]] ·
  [[Overview Takes the Screen]] · [[Roadmap — ewe-safe]] · [[libewe]] ·
  [[Games Behave Like Games]]
