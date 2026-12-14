---
tags:
  - ewe-map
  - decisions
title: ewe Viewer Is a libewe App — poppler and Blitz
up: "[[Decision Index]]"
---

# ewe Viewer is a libewe app — poppler and Blitz (101)

**Decided 2026-12-13** (owner: "start viewer, mail and player ports too"; for the engines: "use
poppler + Blitz"); **released 2026-12-14 in ewe-apps 0.9.0-beta**, with ewe Player
([[ewe Player Is a libewe App — the video under the window]], 102) — ewe-apps#15, merge
`315fb07`, tag `v0.9.0-beta`, release run 49228322854. The seventh app on [[libewe]], beside
ewe Files in the same repo and package. **Amends 93** ("ewe Player and ewe Viewer stay Tauri").
The plan, the contract inventory and every measurement: `ewe-apps/docs/VIEWER-LIBEWE.md` (the
spike: `docs/SPIKE-VIEWER.md`). The last commit with the Tauri Viewer and Player is the tag
`tauri-final` (`7532976`).

- **PDF: poppler-glib**, opened with `dlopen` as ewe Files does. Pages are drawn on workers into
  a tile cache bounded by bytes; selection and find come from poppler's text. Links, outline,
  forms (fill + Save a copy), passwords, presentation and night mode as before. **Print** sends
  the PDF itself through the print portal.
- **Books, Word documents, Markdown: Blitz** (`=0.3.0-beta.7`, the HTML engine of ewe Mail's
  spike) through one shared `ewe-html` engine with a network gate that refuses the web.
  EPUB/FB2 chapters are laid out into pages by the app; DOCX becomes HTML in Rust, then Blitz.
  A book's own styles now apply (0.8.1's foliate setup never applied them).
- **Spreadsheets: calamine** for xlsx/xlsm (streamed, the first 5001 rows shown). `.ods`, `.xls`
  and CSV keep our own readers (calamine reads values, not the text LibreOffice wrote). Comics,
  pictures and text in any encoding as before.
- **Same contracts:** binary and app id `ewe-viewer`, the desktop entry and its MIME list, one
  instance, every flag (`--page=`, `--find=`, `--sidebar=`, `--mode=`, `--zoom=`, `--night`,
  `--present`, `--fill=`, `--toc`, `--flow=`, `--theme=` …), and `positions.json` (the reading
  places carry over). New: **Send to <phone>** (`ewe-mobile --send`).
- **Known regressions — the owner decides:**
  - **Kindle books (MOBI, AZW3, KF8) do not open.** They show "cannot show this" with Open
    with. 0.8.1 read them through foliate's `mobi.js`; the `mobi` crate cannot (no KF8, broken
    trailing entries), and there is no Rust port yet.
  - **0.8.1's small settings** (the PDF sidebar, night mode, book theme and font, comic spread
    …) start at their defaults once — they were in WebKit's localStorage. Reading positions
    are kept.
- **Limits on purpose** (the security review): a document nested deeper than 512 elements, a
  comic page over 64 MB, Word pictures over 64 MB, an xlsx part over 64 MB → a "too large / too
  deep to show" page, never a crash; an SVG never loads a file.

**Measured** (release build, headless cage, against the installed 0.8.1): the first page of a
300-page PDF **248 ms vs 814**; a scanned PDF 319 vs 1455; a 4000×3000 JPEG 216 vs 487. PSS
**36–70 MB vs 303–863** (text PDF 70 vs 407, EPUB 49 vs 311, a big xlsx 36 vs 863), one process.
Binary 31.2 MB (Blitz + Stylo; poppler by `dlopen`).

## Related

- [[ewe-apps]] · [[ewe's Own Apps — Files, Player, Viewer]] ·
  [[ewe Files Is a libewe App — drawn in software]] · [[libewe]] ·
  [[libewe — ewe's own toolkit on iced]]
