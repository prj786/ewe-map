---
tags:
  - ewe-map
  - decisions
title: Komble Installed Is the Applications Folder
up: "[[Decision Index]]"
---

# Komble's Installed page shows the cards of /Applications (91)

**Decided 2026-12-05** (owner: "komble installed apps should be showing like
cards, imagine its from Applications directory").

Komble's **Installed** page is a grid of app cards — icon, name, one quiet
line (*Comes with ewe*, *eep*, *AppImage*, *Repository*, *AUR*, *Steam*,
*Added by you*, *Command line*) — read from `eep list --all`, the same cards
ewe Files shows in Applications, with each card's own icon (`icon_data`,
from `card.toml` for a folder). A click starts the app (`eep run <id>`);
⋯ / right-click: Open, then **Remove** or **Hide** with the usual two
presses — eep's own apps through eep, a Komble AppImage through Komble, a
pacman package by removing the package (nothing for what `ewe` depends
on), anything else is **hidden** (`eep remove sys-…` only hides a found
app). Packages Komble installed that have no card are listed under the grid
(*Other packages*). Without eep the page falls back to the old lists.

## Related

- [[Decision Index]] · [[Apps Live in Applications — libraries do not]] · [[Komble]]
