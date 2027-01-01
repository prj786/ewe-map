---
tags:
  - ewe-map
  - design
title: Theming Pipeline
up: "[[Home]]"
---

# Theming Pipeline — scheme in, whole system out

The design system v3 (`ewe/design/system/`, 86 components) is the source of
truth for every surface. The pipeline turns **one Base24 scheme + one
accent** into every colour, size, type style and motion value the shell,
GTK/Qt apps, the greeter and the website use.

```mermaid
flowchart LR
    SCHEME["scheme file<br/>Base24 YAML + accent<br/>(builtin: ewe-dark, ewe-light<br/>user: imported / written)"] --> GEN["bin/ewe-theme"]
    CONF["ewe.conf<br/>[desktop.theme]"] --> GEN
    GEN -->|"derive roles →<br/>overrides →<br/>guarantees →<br/>preset/mode remaps"| OUT["theme-tokens.json (QML)<br/>design/tokens.css (apps/website)"]
    OUT --> SHELL["Theme.qml"]
    OUT --> CSS["tokens.css + components.css<br/>copied into ewe-settings · komble-arch · ewe-sync ·<br/>vendored by the website"]
    GEN -->|"colorscheme.sh"| TK["GTK (primary: adw-gtk3 + gsettings + settings.ini)<br/>Qt (qt6ct Fusion) + kdeglobals fallback<br/>Reversal icons · Mocu cursor"]
```

## The derivation (what the generator guarantees)

- **Roles, not values** — components read `surface-*`, `text-*`, `border-*`,
  `accent*`; never raw hex. `--accent` is the person's pick, injected inline
  at runtime, and beats any rule.
- **Guarantees** — text 4.5:1, borders/focus 3:1, surfaces ≥ 2 L apart,
  `warning` ≠ accent hue; every adjustment recorded in `adjusted` and shown
  by `scheme show`.
- **The floor and ceiling** — `black` (#020202) and `neutral-0` (#fefdfc)
  bound every emitted colour (`in_range`); never add a literal hex outside
  the FOUNDATIONS tables.
- **Remaps** — look presets (`corner` medium/small/large, `density`
  comfortable/compact/roomy, `stroke` thin/none/thick) and accessibility
  modes are remaps of a few tokens, applied by the generator. Components
  never check which scheme/preset/mode is active.
- **Accent ramp** — accent roles and the `ewellow-*` scale are generated
  from the pick; `on-accent` flips black/white to hold 4.5:1. `ewellow`
  (#eeb407) stays the brand colour for logo/installer/wallpapers.
- **Glass, from ewe 0.60** ([[Glass Everywhere — one slider, every surface]]): `Theme.surface*` answer
  translucent at `panelAlpha` (= `barAlpha`, at least 0.5) while Glass is on, `solid*` keep the plain
  values, and `ewe-bar-blur` covers every `quickshell:` layer but the solid ones. The tokens did
  not change; Theme.qml does it.
- **Glass before that** ([[Glass — the slider moves the bar only]], 2026-10-10) —
  `glass-base`/`glass-raised` are the Glass *material* at `opacity-glass`
  (0.8) whatever the bar slider says (the Overview, desktop widgets, the
  Tauri apps' `--glass-*`); `surface.bar_alpha` carries `bar_opacity` and
  only `Theme.barGround`/`dockGround` (+ the lock card) apply it. Reduce
  transparency / Increase contrast hand back solid roles. ewe-conf's
  `user.lua`: blur without xray, a `no_blur` window rule unless App blur, App
  blur's 85 % inside the `EWE_NO_BLUR` guard; truthiness is one rule in both
  generators.

## ewe-theme CLI

```
scheme list · show · apply <slug> · import <file|URL> [--name --slug --accent --flavour --apply]
scheme export [slug] · set <field> <value> · from-wallpaper [--light] [--apply]
scheme duplicate · remove <slug>
set overrides.<role> <hex|none>          # edit one override
build --scheme SLUG --selector SEL       # CSS for another scheme without touching ewe.conf (website toggle)
```

Imports: Base16/24 YAML, Omarchy `colors.toml`, Catppuccin `palette.json`
(pick a flavour), Gogh YAML; wallpaper via ImageMagick histogram (Pillow
fallback). Builtin schemes refuse `set`/`remove`. User schemes live in
`ewe.conf` as `[desktop.theme.schemes]` records — so they **sync with the
rest of the file**.

## Fonts (the rules that bit before)

- Faces: **Geist** + **Geist Mono** (OFL, variable woff2, shipped in
  `dotfiles/quickshell/fonts/geist/` and to `/usr/share/fonts/ewe/` for the
  greeter — the greeter is another user and reads no dotfiles).
- **Geist has no Georgian glyphs** → every stack prefers **Noto Sans
  Georgian** next, and **Georgian is NEVER uppercased** (small headers are
  the `overline` style: letters spaced, case unchanged).
- kitty gets the Nerd PUA mapped to Symbols Nerd Font Mono.
- **Zed cannot read a woff2** (ewe 0.61): its text engine takes TTF and OTF, so it drew a face
  of its own while `settings.json` said Geist. `fonts/geist-ttf/` holds the static cuts (libewe's);
  `fonts.conf` lists the folder, which is what Zed reads, and rejects its files for fontconfig, so
  Qt, GTK and kitty keep the variable fonts.
- `mono-numeric` for values that change in place (clock, battery).

## Toolkit writing (`colorscheme.sh <mode> [accent]`)

One pass writes every toolkit's config: **GTK is primary** (adw-gtk3 +
gsettings + `gtk-3.0/4.0/settings.ini`); Qt gets the scheme's Fusion palette
via `qt6ct`; `kdeglobals` covers any KDE app added later; Reversal icon theme
hue-matched to the accent; one cursor forced everywhere (`XCURSOR_THEME`,
GTK, gsettings, qt6ct): Mocu, or from ewe 0.62 one of [[Two Cursors of ewe's Own — Delta Sight and Facet Spine|ewe's own]]. `set -u` not `-e` **on purpose** — a stray non-zero
line must never abort before all files are written. The mode argument is
accepted and ignored: **light or dark comes from the scheme's `variant`**
in `theme-tokens.json` (light mode since 2026-10-14: adw-gtk3,
prefer-light, Reversal light, Zed `appearance: light` with the scheme's
hues; ewe browser reads the tokens itself; Helium's light frame while
Helium is still installed).

**No colour from outside the scheme** (owner, 2026-12-31: "i want zed and kitty to be following ewe
color schemes, so we shouldnt be creating new colors"; built, not released): kitty gets every colour it
has (the sixteen, cursor, selection, links, borders, tabs, marks) and Zed a whole theme of its own
(`Ewe`: surfaces, text, borders, syntax, git, the terminal), all roles and palette entries of the
scheme. The prompt names the terminal's sixteen colours instead of holding hex values; `bat` and fzf
use them (`BAT_THEME=ansi`, `--color=16`), micro starts on `simple` where it has no settings yet.
`tests/ewe-theme-test.sh` fails when a colour in kitty's or Zed's file is not one of the scheme's.

**Icons, from ewe 0.58** (decision 107, 2026-12-29): `colorscheme.sh` runs
`bin/ewe-icons` after the tokens. It paints Papirus in the scheme's colours into
`~/.local/share/icons/Ewe-<hash>` and gives GTK, Qt and KDE that name; Reversal goes. The tokens
are its only input, so a scheme, an accent and light or dark all repaint the icons. See
[[Icons Follow the Scheme — Papirus, painted by ewe-icons]].

**Layers and pointers, from ewe 0.60** ([[A Click You Feel, Icons That Answer]]): `ewe-icons` also
writes the moving parts of 17 icons to `Ewe-<hash>/parts/`, and `colorscheme.sh` ends by starting
`bin/ewe-cursor`, which draws the pointer's two click themes from the chosen cursor theme.

## Wallpaper backends (per file type, picked automatically)

| content | backend | notes |
|---|---|---|
| video (mp4/webm/mkv/mov/avi/m4v) | **mpvpaper** | one instance per output, looped, muted by default |
| image / animated GIF | **swww** (Arch: `awww`) | GIFs animate; transitions |
| image, no swww | **swaybg** | static; GIFs show a warning |

Per-output resolution via `wallpapers.conf`; `backend=swaybg` forces static.
(hyprpaper was dropped in 0.3.)

## Implementation status (the phases)

1. tokens + generator ✓ · 2. fonts + icons ✓ · 3. Theme.qml ✓ · 4. shell
components ✓ · 5. app CSS + components ✓ · 6. Ewe names only ✓ (Fluent
aliases and the old `themes` block deleted; migration table in
`guidelines/20-migration.md`). Text-size scaling scales type AND control
heights; the bar steps icon size at 130, the dock keeps its cells. **Never
wrap a `control*` in `Theme.grow()` — it has grown already.**

## The guard rails for implementers

`guidelines/40-implementation.md` (written for AI sessions!): the system is
truth for **looks**, the code is truth for **behavior**; use tokens, never
raw values; if a value has no token, **add the token first**; don't remove
anything a card omits; one commit per phase; check each phase before the
next. Versioning lives in the changelog — raise the version on any token or
component change.

## Related

- [[Design System]] · [[Shell Singletons]] · [[Foundation Choices]] ·
  [[Roadmap — Desktop and One File]]
