---
tags:
  - ewe-map
  - component
title: Website
up: "[[Home]]"
---

# Website — prj786.github.io

`~/Projects/ewe/prj786.github.io` · [github.com/prj786/prj786.github.io](https://github.com/prj786/prj786.github.io) ·
live at **[prj786.github.io](https://prj786.github.io)**

The site for ewe — the install path, the feature tour, the philosophy, the
docs.

## Stack

SvelteKit 2 + Svelte 5, prerendered to static HTML with
`@sveltejs/adapter-static`. Every route is server-rendered **at build
time**, so GitHub Pages serves finished markup — no client-side rendering.
No analytics, no cookies, no third-party requests: Inter (the desktop's own
face) is self-hosted as two variable woff2 subsets, weight 400–700 plus the
optical-size axis.

## Routes

```mermaid
mindmap
  root((prj786.github.io))
    home
      what ewe OS is
    download
      get the ISO
      verify
      write
      boot
      the eleven screens
    features
      the OS
      the desktop
      apps
      plugins
      the look
      your account
      system
    apps
      eep cards, one per app
      how install and remove work
    theming
      one accent in
      a whole system out
      LIVE derivation
    design
      tokens
      color
      typography
      motion
      components
    how
      the one file
      sync
      why decisions are a feature
    docs
      install
      the desktop
      apps
        ewe Web (/docs/apps/browser/)
        Files, Player, Viewer
        ewe Mobile
        Safe
        Shaun
        Komble
        Settings
      account
      the one file
      plugins
        built-in plugins, seventeen
        writing
        api
      CLI reference
      shortcuts
      updates
      repositories
      troubleshooting
    privacy
      Google OAuth verification
    map
      this vault as a graph, linked from nowhere
    maps
      308 to /map
    sitemap.xml
      generated from the docs and design nav
    docs/add-ons
      308 to /docs/plugins/built-in
    philosophy
      308 to /how
    sync
      308 to /how
```

Where the content comes from: the docs sidebar, `/docs/` cards, previous/next
links and the sitemap all read `src/lib/docs/nav.js`; the plugin list
(`/features/#plugins`, `/docs/plugins/built-in/`, `/docs/repositories/`) reads
`src/lib/docs/addons.js`; the apps list on `/apps/` is generated from an eep
release (`npm run apps`); the ISO version and download links are
`src/lib/release.js` (`VERSION`, the rounded `ISO_SIZE`, `WHOLE_ISO_LIVE`
— still false: the Internet Archive upload has never run, so the button
leads to the GitHub release's parts). Mobile has a docs page,
`/docs/apps/mobile/` ([[ewe Mobile]], decision 82).

**The map** (prj786.github.io#26, deployed 2026-12-28): `/map/` draws this vault — every md file a
dot, every wikilink a line, `AGENTS.md` (the workspace file an agent session starts from) in the
middle with the seven notes it names. It is hidden, not secret: not in the menu, footer or sitemap,
`noindex`, but anyone with the path can open it, as this vault is public anyway. The data is this
vault's own `/ewe-map/static/contentIndex.json` (same origin), so publishing the vault updates it.
When `AGENTS.md` names other notes, change `READS` in `src/lib/map/graph.js`.

**Calendar** (prj786.github.io#37, deployed 2027-01-02, decision 114): `/docs/apps/calendar/` with its
pictures, eleven apps across the site, what Google and CalDAV need; `release.js` at 0.21.0-beta.

**The new logo** (prj786.github.io#32, deployed 2026-12-30, decision 108): the front page opens with
the logo's own animation instead of the desktop's screenshot (an empty desktop, Super+Enter, the
windows tile, the head, the earring; reduced motion shows the finished logo), and a section says
what the parts stand for. The docs use the plain app names; `release.js` at 0.20.0-beta. The app
screenshots still show the old names and icons.

**ISO 0.19.3** (prj786.github.io#29, deployed 2026-12-28): `release.js` at 0.19.3-beta, nothing else.

**ISO 0.19.2 and Mail 0.3** (prj786.github.io#27 and #28, deployed 2026-12-28): `release.js` at
0.19.2-beta (it never moved to 0.19.1), the Mail page's formatting and keys with four new pictures
from the libewe app, eep's line on the repositories page (`/Applications`).

**ISO 0.19 / ewe 0.57.1** (prj786.github.io#24, merge `9fb2f51`, deployed 2026-12-14; `ISO_SIZE` '2.7 GB', `WHOLE_ISO_LIVE` still false — the button opens the release's two parts): `/docs/apps/browser/`
keeps its URL and is Web's page (a box says ewe Browser is gone and its
data stays; the old `ewe-browser` command section went — Web has none);
nothing presents ewe Browser as the browser any more; the install docs,
download page and `ewe-install` page describe the 0.19 installer (ten apps,
nothing to tick, the password twice, Quit, the progress bar, the footer's
install button); the Safe and Mobile pages say every new install has them
(`sudo pacman -S ewe-safe ewe-mobile` on older ones); Shaun's page lost its
ewe Browser row. **Open:** the home page's launcher picture
(`static/img/launcher.{jpg,webp}`) still shows ewe Browser — a new capture on
the real desktop; the site has no installer screenshots (the Summary is a
drawing).

## The theme connection

`src/tokens.css` is **VENDORED from `ewe/design/tokens.css`** — the site
wears the desktop's own design tokens, with the site's own layer on top
(`src/app.css`: rhythm, type scale, components). See [[Design System]].

## Develop / deploy

```sh
npm install && npm run dev     # http://localhost:5173
npm run build && npm run preview
```

Pushing to `main` runs `.github/workflows/deploy.yml`, which builds and
publishes to GitHub Pages (repo setting: Pages → Source → GitHub Actions).

## Related

- [[Design System]] · [[ewe-os ISO]] · [[Mockups and Screenshots]]
