# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A bilingual (EN/PL) one-page static guest site for a wedding: 5 June 2027, 15:00, Zamek Topacz, Ślęza (Wrocław). Plain HTML/CSS/JS — no framework, no dependencies, no build step, no test suite, no package.json.

## Commands

```bash
python3 -m http.server 8000   # serve locally → http://localhost:8000
```

Deployment is GitHub Pages: Settings → Pages → *Deploy from a branch* → `main` / root. `CNAME` points the site at `www.agaandjing2027.com`; `.nojekyll` stops Jekyll from processing it.

## Architecture

Three files, strictly separated by concern:

| File | Role |
|---|---|
| `content.js` | **All** data and copy. `SITE` = untranslated config; `TEXT.en` / `TEXT.pl` = parallel key→string maps. |
| `script.js` | All logic and every HTML-producing renderer. Contains no site copy. |
| `styles.css` | Design tokens in `:root`, everything else derives from them. |
| `crest.js` | Injects the A&J monogram markup into every `.crest` element. |

`index.html` is a static skeleton of seven `<section class="panel">` blocks. It holds no text: elements either carry `data-i18n="<key>"` (filled via `textContent` from `TEXT[lang]`) or are empty containers with a fixed id that `render()` fills with `innerHTML` (`#story-list`, `#travel-table`, `#hotels`, `#nearby-groups`, `#contacts`, `#registry-rows`, `#lang`, `#venue-name`, `#venue-address`, `#map-link`).

`render()` in `script.js` is the single entry point — it re-runs on every language switch and rebuilds all injected markup. There is no diffing or state beyond the `lang` variable.

### Adding or changing a section

Four places must agree, or the section half-works:

1. `index.html` — the `<section id="…" class="panel">` markup plus a nav `<a data-tab="…">`.
2. `content.js` — keys added to **both** `TEXT.en` and `TEXT.pl` (identical key sets; a missing key silently leaves the element empty).
3. `script.js` — a `$("#id").innerHTML = …` block inside `render()` for anything list-shaped.
4. `script.js` — the section id appended to the `TABS` array, which drives scroll-spy and nav highlighting.

### Conventions that matter

- **Escape interpolated content.** Every renderer passes user-facing strings through `esc()`. Keep doing it.
- **Parallel arrays.** `SITE.travelIcons[i]` maps positionally onto `TEXT[lang]["travel.items"][i]`; `SITE.scheduleIcons` and `photos.captions` work the same way against their rows/photos. Reorder one, reorder both. Icon names resolve against the `ICONS` map in `script.js` (inline 24×24 SVG paths), falling back to `sparkle`.
- **Place images hardcode `.jpg`.** `nearby.groups[].items[].img` becomes `assets/places/<img>.jpg`. Several files in that folder are `.jpeg` and cannot be referenced without renaming.
- **Cache busters.** `index.html` loads `styles.css`, `content.js`, `crest.js`, `script.js` with `?v=63`. Bump all four together after any edit, otherwise browsers and Pages serve the old file.
- **Image attribution.** `assets/places/CREDITS.json` records licence/author/source for the Wikimedia Commons place photos. Add an entry whenever you add one.

### Language handling

Selection order: `?lang=` query param → `localStorage["lang"]` → `navigator.language` prefix → `SITE.defaultLanguage` ("en"). Switching writes to `localStorage` and re-runs `render()` inside `document.startViewTransition` where supported. A third language = copy the whole `en` block in `content.js`, translate, add to `SITE.languages`.

### Design system (`styles.css`)

The palette is deliberately **two hues plus paper**: `--olive` (#8e9140) and `--wine` (#6a2131), with `--ivory`/`--paper` as ground and `--ink` for text. `--wine-deep`/`--olive-deep`/`--olive-soft` are shades of those same hues. Legacy aliases (`--burgundy`, `--sage`, `--sage-soft`, `--olive-card`, `--text`) exist only so older rules resolve onto the palette. Do not introduce a new hue.

Motion is one easing (`--ease`, out-quint) and three durations: `--dur-1` 220ms (hover/focus), `--dur-2` 600ms (element reveal), `--dur-3` 900ms (section change), with `--rise` 22px travel and `--stagger` 80ms between siblings. Animation classes: `.panel` (section entrance), `.stagger` with inline `style="--i:n"` (on-load sequence, hero only), `.reveal` (IntersectionObserver, fires once), `.reveal-group` (staggered children). `@media (prefers-reduced-motion: reduce)` disables all of it and `observeReveals()` marks everything `.in` immediately — any new animation needs to respect both paths.

The mobile hero framing is tuned via `background-size` / `background-position` on `.hero-photo` inside `@media (max-width: 760px)`; the desktop version is the base `.hero-photo` rule. Decorative `.bloom` flower PNGs are absolutely positioned with inline styles in `index.html` and hidden below 1100px.

## Dormant content

`content.js` still carries full EN/PL keys for sections that are **no longer in the page**: `schedule.*`, `attire.*`, `photos.*` (gallery + lightbox), plus `SITE.photos`, `SITE.scheduleIcons`, `SITE.attirePalette`. `styles.css` likewise keeps `.program`, `.gallery`, `.lb-*`, `.attire`, `.swatches` rules, and `script.js` keeps `scheduleIcons` in play only through the `ICONS` map. None of it renders — there is no markup and no renderer. Restoring one of those sections means re-adding markup, a `render()` block and a `TABS` entry; editing those keys alone changes nothing on the live site.
