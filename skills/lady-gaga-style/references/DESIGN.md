---
# Values below are generated from references/tokens (W3C DTCG 2025.10): edit the tokens, then run the generator. name and description are written by hand.
version: alpha
name: "Nadja Velour"
description: "Black stage pages where the current record is an era, announced by one roughened serif word over grainy full-bleed art, with the whole year told as a scattered scrapbook below it, every record in its own colour block, and plain white pages for the shop and help."
colors:
  primary: "{colors.dark.stage-accent}"
  on-primary: "{colors.dark.stage}"
  surface: "{colors.palette.neutral-160}"
  on-surface: "{colors.dark.stage-text}"
  palette:
    neutral-0: "oklch(0% 0 0)"
    neutral-0-a20: "oklch(0% 0 0 / 0.2)"
    neutral-0-a25: "oklch(0% 0 0 / 0.25)"
    neutral-0-a50: "oklch(0% 0 0 / 0.5)"
    neutral-0-a55: "oklch(0% 0 0 / 0.55)"
    neutral-0-a60: "oklch(0% 0 0 / 0.6)"
    neutral-0-a70: "oklch(0% 0 0 / 0.7)"
    neutral-0-a85: "oklch(0% 0 0 / 0.85)"
    neutral-80: "oklch(8% 0 0)"
    neutral-120: "oklch(12% 0 0)"
    neutral-140: "oklch(14% 0 0)"
    neutral-160: "oklch(16% 0 0)"
    neutral-220: "oklch(22% 0 0)"
    neutral-250: "oklch(25% 0 0)"
    neutral-260: "oklch(26% 0 0)"
    neutral-300: "oklch(30% 0 0)"
    neutral-400: "oklch(40% 0 0)"
    neutral-450: "oklch(45% 0 0)"
    neutral-620: "oklch(62% 0 0)"
    neutral-720: "oklch(72% 0 0)"
    neutral-760: "oklch(76% 0 0)"
    neutral-870: "oklch(87% 0 0)"
    neutral-910: "oklch(91% 0 0)"
    neutral-915: "oklch(91.5% 0 0)"
    neutral-920: "oklch(92% 0 0)"
    neutral-948: "#f2ede4"
    neutral-958: "oklch(95.8% 0 0)"
    neutral-960: "oklch(96% 0 0)"
    neutral-960-a80: "oklch(96% 0 0 / 0.8)"
    neutral-970: "oklch(97% 0 0)"
    neutral-1000: "oklch(100% 0 0)"
    neutral-1000-2: "#ffffff"
    neutral-1000-a24: "oklch(100% 0 0 / 0.24)"
    orange-500: "oklch(50% 0.2 27)"
    orange-610: "oklch(61% 0.22 27)"
    yellow-920-a55: "oklch(92% 0.02 85 / 0.55)"
  light:
    bg: "{colors.palette.neutral-1000}"
    surface: "{colors.palette.neutral-958}"
    surface-2: "{colors.palette.neutral-915}"
    text: "{colors.palette.neutral-80}"
    text-muted: "{colors.palette.neutral-450}"
    border: "{colors.palette.neutral-870}"
    border-strong: "{colors.palette.neutral-80}"
    accent: "{colors.palette.orange-500}"
    accent-text: "{colors.palette.neutral-1000}"
    ink: "{colors.palette.neutral-80}"
    ink-text: "{colors.palette.neutral-1000}"
    footer: "{colors.palette.neutral-958}"
    stage: "{colors.palette.neutral-0}"
    stage-text: "{colors.palette.neutral-970}"
    stage-muted: "{colors.palette.neutral-760}"
    stage-accent: "{colors.palette.orange-610}"
  dark:
    bg: "{colors.palette.neutral-1000}"
    surface: "{colors.palette.neutral-958}"
    surface-2: "{colors.palette.neutral-915}"
    text: "{colors.palette.neutral-80}"
    text-muted: "{colors.palette.neutral-450}"
    border: "{colors.palette.neutral-870}"
    border-strong: "{colors.palette.neutral-80}"
    accent: "{colors.palette.orange-500}"
    accent-text: "{colors.palette.neutral-1000}"
    ink: "{colors.palette.neutral-80}"
    ink-text: "{colors.palette.neutral-1000}"
    footer: "{colors.palette.neutral-958}"
    stage: "{colors.palette.neutral-0}"
    stage-text: "{colors.palette.neutral-970}"
    stage-muted: "{colors.palette.neutral-760}"
    stage-accent: "{colors.palette.orange-610}"
typography:
  display:
    fontFamily: "Crimson Pro"
    fontSize: 15rem
  h1:
    fontFamily: "Crimson Pro"
    fontSize: 2.5rem
  h2:
    fontFamily: "Crimson Pro"
    fontSize: 1.75rem
  h3:
    fontFamily: "Crimson Pro"
    fontSize: 1.125rem
  body:
    fontFamily: "Hanken Grotesk"
    fontSize: 1rem
  small:
    fontFamily: "Hanken Grotesk"
    fontSize: 0.625rem
  mono:
    fontFamily: "Fragment Mono"
rounded:
  card: 4px
  control: 4px
  media: 4px
  pill: 999px
spacing:
  "1": 4px
  "2": 8px
  "3": 12px
  "4": 16px
  "5": 24px
  "6": 32px
  "7": 48px
  "8": 64px
  "9": 96px
  "10": 128px
---

## Overview

The look in one sentence: black stage pages where the current record is an era, announced by one roughened serif word over grainy full-bleed art, with the whole year told as a scattered scrapbook below it, every record in its own colour block, and plain white pages for the shop and help.

## Colors

All values live as CSS custom properties on `:root` (paper) and `:root[data-theme="dark"]:not([data-surface="paper"])` (the default black) in `assets/template.html`, and as W3C design tokens in `references/tokens/`. Change them there, never inline.

<!-- generated:colors:start -->
| Token | Dark (default) | Light | Use |
|---|---|---|---|
| `--bg` | `oklch(100% 0 0)` | `oklch(100% 0 0)` | the page |
| `--surface` | `oklch(95.8% 0 0)` | `oklch(95.8% 0 0)` | product cards, form fields, night rows, figures / pressed states |
| `--surface-2` | `oklch(91.5% 0 0)` | `oklch(91.5% 0 0)` | product cards, form fields, night rows, figures / pressed states |
| `--text` | `oklch(8% 0 0)` | `oklch(8% 0 0)` | headings and body / dates, venues, captions |
| `--text-muted` | `oklch(45% 0 0)` | `oklch(45% 0 0)` | headings and body / dates, venues, captions |
| `--border` | `oklch(87% 0 0)` | `oklch(87% 0 0)` | row dividers / the success box |
| `--border-strong` | `oklch(8% 0 0)` | `oklch(8% 0 0)` | row dividers / the success box |
| `--accent` | `oklch(50% 0.2 27)` | `oklch(50% 0.2 27)` | the wordmark, city names, doodles, moment icons, fan replies, errors, the strip marker |
| `--accent-text` | `oklch(100% 0 0)` | `oklch(100% 0 0)` | the wordmark, city names, doodles, moment icons, fan replies, errors, the strip marker |
| `--ink` | `oklch(8% 0 0)` | `oklch(8% 0 0)` | the one solid button per view |
| `--ink-text` | `oklch(100% 0 0)` | `oklch(100% 0 0)` | the one solid button per view |
| `--footer` | `oklch(95.8% 0 0)` | `oklch(95.8% 0 0)` | the inset footer panel |
<!-- generated:colors:end -->

These are not single color tokens, so they are described by hand:

| Token | Light | Dark (default) | Use |
|---|---|---|---|
| `--stage-*` | black, white, gray, bright red | the same | `.stage` sections: the hero, the route map, the menu, 404, the lettering tile |

Two scopes switch the tokens:

- **Paper pages.** The router sets `data-surface="paper"` on `<html>` for the shop, product, join, help and legal views, so the header, the page and the footer turn white in every theme. Shopping and help read like a clean store; the stage is for the music.
- **`.stage`** redefines the surface tokens for artwork sections, so every button, chip and tag works on black without a second version. The hero, the route map, the phone menu and 404 stay black in the light theme too.

Each era has its own colour pair, set on the era article as `--era-a` (the head block behind the cover and the name) and `--era-b` (the introduction block). Both are light or saturated enough for near-black text, and they are the same in both themes. The site accent is the current era's colour: when the next record comes out, change `--accent` and `--stage-accent` and the whole site moves into the new era.

## Typography

- **Crimson Pro** (a classic old-style serif) for the stage: the era lettering at 800 in capitals, kickers, photo captions, stamp titles, city names, the night title and section labels in capitals at 400 to 500, moment titles at 500 in sentence case with song names in curly quotes, fan notes, and the "Scroll" label in italic.
- **Hanken Grotesk** (a plain grotesk) for pages and the shop: page and record titles at 40px weight 400 with -0.01em tracking ("The collection", "Shop", "Help", the record name), card titles and questions at 18px with -0.03em, introductions at 24px, product names at 20px, navigation at 16px, body and forms at 14 to 16px.
- **Pinyon Script** (an open calligraphic script) only for the big numbers in figures and the handwritten line on a cut-out photo.
- **Fragment Mono** for every date, tag and label: tags at 10px with 0.06em tracking in outlined boxes, labels ("Introduction", "Listen") at 14px, dates at 12px, all in capitals: `MAR.06.2026`, `2026`, `SINGLE`, `FEW LEFT`.
- Era lettering is the display size, once per view at most. Nothing is bold for emphasis.
- Dates on moments are written `Mon.DD.YYYY` in the source and set in capitals by CSS.

## The era lettering

One word in heavy serif capitals (or italic lowercase for a quiet era), drawn as SVG text so it can be roughened:

```html
<svg class="lettering" viewBox="0 0 1120 190" role="img" aria-label="Saltglass"><text class="f-rough" x="560" y="170">SALTGLASS</text></svg>
```

- The script fits the `viewBox` to the word once the font has loaded, so changing the word is all you do. The height comes from `--lh` on the element.
- Five treatments live in the sprite as SVG filters: `f-rough` (torn ink edges and specks), `f-melt` (columns that slide and drip), `f-scan` (bands shifted sideways, like a bad signal), `f-rough-sm` (a light rough edge), and `f-scrawl` with class `wm` (italic capitals that wobble like a quick pen line, for the wordmark). Class `it` sets the word in italic with no filter.
- Lettering lives where the stage is: the hero (current era), the tour head (`f-melt`), the lettering tile in the shop, 404 and the wordmark. Record pages set the name in the grotesk on the era's colour block instead.

## Layout

- Page width 1360px with a 16 to 40px gutter. Navigation and the strip run edge to edge with the gutter only.
- The timeline is a scrapbook, not a grid. From 1024px up it is a sticky full-height stage: scrolling down slides the row of items to the left, items are cut off at the screen edges, each sits at its own height (`--hy`) and width (`--hw`), and feature pictures fill the whole screen height with their title in 80 to 96px serif capitals running past the picture's edge. Below 1024px, without JavaScript and with reduced motion, the same items stack down the page with their own offset (`--x`) and width (`--w`), and items marked `.up` pull up beside the one before (`--up`).
- Catalog pages (music, release, help) put a narrow left column of links or filters beside the content.
- Corners: 4px on cards, covers, product cards, panels, buttons and fields; 2px on tags; 14px on fan photos in notes; round for pills and icon buttons.

## Elevation & Depth

- No shadows. Depth comes from the art: grain, glow and vignette inside the images.
- A fine grain tile sits under the stage pages (multiplied on paper, screened on black); paper pages are clean white.
- The hero darkens toward the top and bottom with a gradient so the header and the strip read over any art.
- The footer is an inset panel with 4px corners, gray on paper and near black on black.

## Signature elements

Keep at least four on the home page and two on every other page.

1. **Era lettering over grainy art.** The hero is full-bleed art with a serif kicker ("Era VI") and the era's name in roughened serif capitals, white, centered, with a round arrow down to the year.
2. **The year as a scrapbook.** Releases, videos and nights scattered left and right: art with 4px corners, a serif title, a mono date and one accent icon for the kind; big pictures carry their title as a serif caption in capitals over the bottom of the image.
3. **Hand-framed milestones and figures.** Stamps: an arched frame drawn in thin lines around a mono date, a serif title in capitals and a tracked mono note. Figures: a big calligraphic number in a translucent gray box with a thin border, hand-drawn corners and a tracked mono line.
4. **Fan notes.** A fan's photo with rounded corners and their name in gray serif, answered by a reply box in the accent with a hooked line and an accent signature.
5. **The strip.** A row of small thumbnails, one per moment, over a hand-drawn wire with a diamond marker, docked to the bottom of the screen on home; it shrinks to the wire once you scroll into the year, and the marker follows the sideways slide.
6. **Era-colour blocks.** Every record page opens with the cover inside a solid block of the era's colour, the name in the grotesk and mono tags, and closes with a second block for the introduction.
7. **The outlined current marker.** The current page in the nav, the current era, the pressed filter, the current section and the current video wear a thin 1px box with 4px corners.
8. **The route map.** Tour cities as white nodes on a dotted land map, joined by thin curves in tour order; the city you open lights up.
9. **Accent serif places.** Tour cities in accent serif capitals, with the venue and dates in small gray type and a row of photos.
10. **Hand-drawn corners and stickers.** Thin curls in the corners of figures, quote cards, the tour panel and the merch band; solid, shaded stickers of the era's motifs, 150 to 200px, with a paper die-cut edge and grain, and a taped cut-out photo with a handwritten line.

## Components

- **Header:** Latest, Music, Shop and Live on the left, the wordmark centered (accent, `f-scrawl wm`), About, Join, the bag ("Bag (0)") and the theme toggle on the right. Transparent over the whole home page on black, solid elsewhere, white on paper pages. Below 960px a round menu button opens a full-screen black menu with large serif capitals.
- **Buttons:** the solid button is a filled 4px rectangle ("Add to bag", "Buy the record"); the outlined button is a 4px rectangle with a gray 1px border ("Send us a photo"); the pill is a rounded button with a small circled icon on the left ("Show filters", "Load more", "Tour dates", back links).
- **Moment:** `article.moment` with an image link (square, 16:9 with `.wide`, or a big 16:9 `.feature` with its title as `.cap`), an optional round play mark for videos, the title, then a row with the date and the kind icon.
- **Music:** the era index on the left, the featured cover in the middle with the next one peeking at the edge and a thin progress line, then "The collection" with vertical format filters on the left, round grid and list buttons on the right and "Load more".
- **Release:** a section index on the left (Overview, Videos, Listen now), the era head block, the video with its thumbnail row, a white listen box with icons in three columns, and the introduction block with the track list.
- **City row:** a `<details>` with the city, venue, dates, status tag, four photos and a chevron; open, it lists each night with doors time and a ticket button, and links to the night page.
- **Night page:** an italic serif "Go back to …" link with a small chevron on the same row as the city in huge gray serif capitals, the venue and dates, the nights, a photo row with italic serif outlined buttons that carry an icon and a count, quote cards on light gray with hand-drawn corners, and a dark gray merch band.
- **Product card:** a pale gray card with 4px corners, the item drawn flat, a tag in the corner, the name and price small at the bottom inside the card. Two editorial tiles may span two columns between them; a pill slider beside "Show filters" sets two to five cards per row.
- **Product page:** back pill and a vertical column of view thumbnails on the left, the big drawing in the middle, a narrow buying column on the right with sizes as plain text underlined when chosen.
- **Help:** a left column with Help, Privacy and Terms, questions grouped by topic as accordions with thin rules, then the desks and the form.
- **Forms:** labels above 46px fields on `--surface`, errors in accent mono under the field in space that is always reserved, one solid submit button, a bordered success box that replaces the fields.
- **Footer:** an inset panel with two columns of small links, a row of icons and the mono legal line.

## Do's and Don'ts

- Do give each record its own colour pair, used as blocks on its page. Don't colour anything else; the accent belongs to the current era.
- Do keep stage pages black and quiet so the art and the lettering carry the colour; keep shop and help pages plain white.
- Do use the outlined box for "current". Don't fill or bold the current item; the one exception is sizes, which are underlined.
- Do write dates in mono capitals. Don't set dates in the serif or the grotesk.
- Do use serif capitals on the stage and the grotesk on catalog and shop pages. Don't set page titles in the serif on paper pages.
- Don't add card shadows, use emoji, or put lettering over a busy part of the art.

## Voice

Plain and a little theatrical. Titles name the thing and the event: “Rust Halo” Video, Saltglass Announced, Harbour Lights Festival. Captions and stamps are short and in capitals ("Twelve nights at the hall", "To be continued"). Sentences are short and concrete ("Twelve songs about glass, salt and getting out."). Fan replies are warm and first person. No exclamation marks, no hype words, no em dashes, no lorem ipsum.
