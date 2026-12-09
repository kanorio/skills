---
# Values below are generated from references/tokens (W3C DTCG 2025.10): edit the tokens, then run the generator. name and description are written by hand.
version: alpha
name: "Corvo"
description: "A plain white page with one narrow centred column of small lowercase typewriter text under a typed, underlined wordmark and a live local clock; seasons shown as dense walls of unlabelled close-ups, black slab buttons, and one row of words where the page you are on is bold."
colors:
  primary: "{colors.light.accent}"
  on-primary: "{colors.light.accent-ink}"
  surface: "{colors.light.surface}"
  on-surface: "{colors.light.ink}"
  palette:
    neutral-80: "oklch(8% 0 0)"
    neutral-150: "oklch(15% 0 0)"
    neutral-160: "oklch(16% 0 0)"
    neutral-200: "oklch(20% 0 0)"
    neutral-310: "oklch(31% 0 0)"
    neutral-340: "oklch(34% 0 0)"
    neutral-460: "oklch(46% 0 0)"
    neutral-620: "oklch(62% 0 0)"
    neutral-700: "oklch(70% 0 0)"
    neutral-720: "oklch(72% 0 0)"
    neutral-800: "oklch(80% 0 0)"
    neutral-820: "oklch(82% 0 0)"
    neutral-870: "oklch(87% 0 0)"
    neutral-930: "oklch(93% 0 0)"
    neutral-940: "oklch(94% 0 0)"
    neutral-960: "oklch(96% 0 0)"
    neutral-965: "oklch(96.5% 0 0)"
    neutral-980: "oklch(98% 0 0)"
    neutral-1000: "oklch(100% 0 0)"
    neutral-1000-a12: "oklch(100% 0 0 / 0.12)"
    orange-520: "oklch(52% 0.2 28)"
    orange-550: "oklch(55% 0.21 27)"
    orange-680: "oklch(68% 0.19 27)"
    orange-700: "oklch(70% 0.19 27)"
    orange-740: "oklch(74% 0.16 28)"
  light:
    bg: "{colors.palette.neutral-1000}"
    surface: "{colors.palette.neutral-965}"
    ink: "{colors.palette.neutral-160}"
    muted: "{colors.palette.neutral-460}"
    line: "{colors.palette.neutral-870}"
    tile: "{colors.palette.neutral-1000}"
    accent: "{colors.palette.orange-550}"
    accent-ink: "{colors.palette.neutral-1000}"
    slab: "{colors.palette.neutral-160}"
    slab-ink: "{colors.palette.neutral-1000}"
    off: "{colors.palette.neutral-820}"
    off-ink: "{colors.palette.neutral-980}"
    error: "{colors.palette.orange-520}"
  dark:
    bg: "{colors.palette.neutral-150}"
    surface: "{colors.palette.neutral-200}"
    ink: "{colors.palette.neutral-930}"
    muted: "{colors.palette.neutral-700}"
    line: "{colors.palette.neutral-310}"
    tile: "{colors.palette.neutral-940}"
    accent: "{colors.palette.orange-680}"
    accent-ink: "{colors.palette.neutral-150}"
    slab: "{colors.palette.neutral-930}"
    slab-ink: "{colors.palette.neutral-150}"
    off: "{colors.palette.neutral-340}"
    off-ink: "{colors.palette.neutral-720}"
    error: "{colors.palette.orange-740}"
typography:
  display:
    fontFamily: "Courier Prime"
    fontSize: 1.5rem
  h1:
    fontFamily: "Courier Prime"
    fontSize: 0.8125rem
  h2:
    fontFamily: "Courier Prime"
    fontSize: 0.8125rem
  h3:
    fontFamily: "Courier Prime"
    fontSize: 0.8125rem
  body:
    fontFamily: "Cutive Mono"
    fontSize: 0.75rem
  small:
    fontFamily: "Cutive Mono"
    fontSize: 0.6875rem
rounded:
  card: 0px
  control: 0px
  media: 0px
spacing:
  "1": 2px
  "2": 4px
  "3": 8px
  "4": 12px
  "5": 16px
  "6": 24px
  "7": 28px
  "8": 40px
  "9": 48px
  "10": 64px
---

## Overview

The look in one sentence: a plain white page with one narrow centred column of small lowercase typewriter text under a typed, underlined wordmark and a live local clock; seasons shown as dense walls of unlabelled close-ups, black slab buttons, and one row of words where the page you are on is bold.

The site behaves like a shop counter with a printed price list taped to it. Nothing is decorated. The pictures and the clock carry the energy; the type stays small, typed and lowercase, and the visitor is trusted to look.

## Colors

All values live as CSS custom properties on `:root` in `assets/template.html`, and as W3C design tokens in `references/tokens/`. Change them there, never inline.

<!-- generated:colors:start -->
| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--bg` | `oklch(100% 0 0)` | `oklch(15% 0 0)` | the page; on wide screens also the header and the footer (phones: see Layout) |
| `--surface` | `oklch(96.5% 0 0)` | `oklch(20% 0 0)` | hovered rows, quantity buttons, the header bar on phones |
| `--ink` | `oklch(16% 0 0)` | `oklch(93% 0 0)` | all type and rules |
| `--muted` | `oklch(46% 0 0)` | `oklch(70% 0 0)` | counts, the cart and theme words in the header corners, dates in rows, optional notes |
| `--line` | `oklch(87% 0 0)` | `oklch(31% 0 0)` | hairlines between rows, field borders, cart lines |
| `--tile` | `oklch(100% 0 0)` | `oklch(94% 0 0)` | behind every product picture. In dark the pictures stay on paper-white tiles, like prints laid on a dark table |
| `--accent` | `oklch(55% 0.21 27)` | `oklch(68% 0.19 27)` | thin marks only (see below) |
| `--slab` | `oklch(16% 0 0)` | `oklch(93% 0 0)` | the slab buttons |
| `--slab-ink` | `oklch(100% 0 0)` | `oklch(15% 0 0)` | the slab buttons |
| `--off` | `oklch(82% 0 0)` | `oklch(34% 0 0)` | a sold-out slab |
| `--off-ink` | `oklch(98% 0 0)` | `oklch(72% 0 0)` | a sold-out slab |
| `--error` | `oklch(52% 0.2 28)` | `oklch(74% 0.16 28)` | field errors |
<!-- generated:colors:end -->

Every grey has zero chroma. The accent appears only as a thin mark: the 3px rule under the wordmark, a 1px frame around the picked lookbook thumbnail, the word "new" in the category list, "open now" on the stores page, "(live now)" during a drop. The one filled use is the small send button on forms (contact, mailing list). It is never a background behind text, and the wordmark itself stays ink: only its rule is red.

## Typography

- Two open typewriter fonts, each with one job. Body text and every regular word: **Cutive Mono** 400 (thin, even strokes, like a typed label). Everything bold, the wordmark, titles and "you are here": **Courier Prime** Bold 700. The CSS loads both under one family name (`Typewriter`, 400 from Cutive Mono, 700 from Courier Prime Bold), so `font-weight` alone picks the font: the wordmark, navigation, titles, body text, prices, the clock, fields and buttons all use that one stack. "Sold out" leans by the browser; there is no italic file. Add no third font.
- Body `--fs-body` 12px (15px on touch screens), line-height 1.45, letter spacing -0.02em. Small `--fs-small` 11px for dates, counts, captions, descriptions and the footer. The type is tiny on purpose; it reads like a typed label.
- Titles are not bigger, they are bold: an `h1` is 13px at 700. Story and product names are the exception: 16px at 400 (`--fs-title`), like a typed heading on a spec sheet.
- Display `--fs-display` 24px, used twice: the wordmark and the 404 number. Nothing else on the site is bigger.
- Everything is lowercase, including names of things, buttons ("add to cart"), the navigation and the wordmark. Field errors are full sentences in sentence case.
- "Sold out" is italic. Bold means "you are here" or "this is the name"; it never means emphasis inside a sentence.
- Figures (prices, dates, the clock, sizes) use `font-variant-numeric: tabular-nums`. Dates are written day/month/year with slashes (`20/11/2026`), times on a 24-hour clock with the place code after them (`11:00 lis`).

## Layout

- **One centred column.** Grids, the navigation row and the footer sit in a 768px column (`--wide`); text pages and forms in a 600px column (`--col`); both centred with 16px gutters. Nothing runs edge to edge, nothing is full-bleed.
- **Header (wide screens):** three cells. "cart (n)" at the left corner and the theme word ("dark" or "light") at the right corner, both small and in `--muted`, and in the centre the wordmark with the clock one line under it. 24px from the top. It never wraps.
- **Header (phones, 640px and under, every page but home):** a 48px bar in `--surface` with a hairline under it: a back arrow (to the front page, or to the shop from a product) and the wordmark at 18px at the left, "cart (n)" and the theme word at the right. No clock. Home keeps its black screen with the name and clock centred.
- **The row:** under the content, not under the header: one line of words across the column, the shop at the left end, the season (preview, lookbook, news) at the right end, then three short columns of the remaining pages under it. On phones the season label shortens to "preview". The home page has neither; it has its own list.
- **Pairs:** most content views are a pair of columns centred together: a picture (300 to 360px) and a narrow typed column (252 to 320px), 28 to 64px apart. They stack on phones, picture first.
- **Walls and tiles:** the preview wall is six columns of close-ups a little wider than tall (23:16) with 2px gaps (four on phones); `#/shop` with no category opens the shop front, a row of tall strips beside the category list (the list alone on phones); a category shows five columns of about 120px with 14px gaps beside a 112px category list (three columns on phones, with the categories above as a wrapped line).
- Spacing steps: 2, 4, 8, 12, 16, 24, 28, 40, 48, 64px. Views start 48px under the header.
- Radius 0 everywhere. No shadows. The only borders are hairlines and field outlines.
- With a mouse, words stay small (28 to 32px targets); one `@media (pointer: coarse)` block raises every word link, button and field to 44px on touch screens without changing how they look.

## Elevation & Depth

- No cards, no panels, no tinted sections, with one exception: the home page turns the whole screen near-black. On wide screens the header, the row, every other view and the footer share `--bg`. On phones the header is a pale `--surface` bar and the footer a black block (`oklch(8% 0 0)`) of small white words, in both themes.
- Product pictures sit on `--tile`; in light it is the page itself, so a product seems to float on white.
- The success state after a form is two rules in ink above and below a few lines of text, not a box.

## Signature elements

Keep all four on every site built with this style.

1. **The typed wordmark and the clock.** The name, lowercase, bold, 24px, with a 3px red rule (`--accent`) under it at the full width of the word, centred at the top (smaller and at the left of the bar on phones); under it the current local date and time with a place code (`23/11/2026 09:52 lis`), updated by the script (`PLACE.zone`). The wordmark is text, never an image, never inside a box or on a coloured block.
2. **The row of words with the current page in bold.** No underline bar, no pill, no colour: the page you are on is simply bold, in the row, the category list, the footer and the filter words alike.
3. **The wall.** A season shown as a dense grid of unlabelled close-ups, six across and a little wider than tall, cropped into the product pictures (`CROP`), 2px apart. Names appear only while you point (in the line under the wall) or in the screen reader label.
4. **Slab buttons and "sold out".** Actions are flat black rectangles with small bold lowercase words ("add to cart", "keep shopping", "sign up"); sold out is the same slab in light grey and the word in italic under a tile. Nothing else looks like a button.

## Components

- **Home (`.home`):** the whole screen near-black (in both themes). The wordmark and clock sit lower, then one line about the next drop with its live countdown, the list of words about 30px apart (13px gaps), and a row of four small line icons, all left-aligned in the centred column (11px words in a 220px column on phones). No picture, no headline (the `h1` is visually hidden), no slideshow.
- **Story (`.story`):** picture left with a pager under it ("arrow 1 of 6 arrow"); right: the date, a 16px title, two or three short paragraphs in 12px, an optional bold availability line, and an underlined "archive" link.
- **Stores (`.stores`):** twelve square photos, four across (three on phones), 6px apart and darkened to near-black, with only the city in small white type on a faint label at the top-left corner. Picking a city (`?at=city`) lifts its square, sets it bold and writes its address, hours, phone and "open now" on one line under the grid; every address sits folded in an "every address" list below.
- **Rows (`.rows`):** date, title, kind between hairlines; the whole row is the link; filter words with counts above.
- **Wall (`.wall`):** see signature 3. A 2px ink frame marks the hovered or focused square.
- **Lookbook (`.lb`):** a 340px picture, the season as thumbnails four across, the picked one in a 1px accent frame, the pager under them (arrow keys work too); under the picture a caption: the season in bold, then the products shown, each a link.
- **Category list (`.cats`):** small right-aligned words, one per line, "new" in accent, the current one bold.
- **Shop front (`.front`, `.strips`):** `#/shop` with no category: one tall strip per category side by side (340px), each a narrow cut of that category's first picture, a 2px ink frame on point, the category's name in the line under them and "view all" at the right. On phones it is the category list alone.
- **Tile (`.tile`):** the picture on `--tile`; under it one reserved line: "sold out" in italic, and while pointing the name and price laid over it. Hover adds a 1px ink outline.
- **Spec sheet (`.pd`):** picture left; right: name (16px), colour (bold, 12px), description (12px, a few short sentences), thumbnails of the other things in the category (44px, the current one in a 1px grey frame), size select, price (16px), two slabs, "next jacket ›" at the right, then the typed status line.
- **Fields:** labels above in 12px lowercase, square inputs with a 1px line on the page colour, a 2px ink outline on focus, a red line when invalid. Errors sit in a reserved line under each field, so the submit button never moves. The send button on a form is a small red slab (`.btn.send`); add to cart, keep shopping and back stay black.
- **Typed status (`.typed`):** confirmations ("added: crow tee, m. cart (1).") appear left to right in steps, like a line being typed.
- **Footer (`.foot`):** the row (shop left, season right), then three short columns of the other pages (archive / about / stores, f.a.q. / sizing / contact, terms / privacy / mailing list) in small ink words, the current page bold, then one muted line with the name and place. On phones it turns into a black block: the same words in white, centred and wrapping, the current page bold, the name line in light grey.

## Do's and Don'ts

- Do keep the page white and the type small. Don't add a hero headline, a banner, a big display face or a coloured section.
- Do let pictures carry colour. Don't tint the interface; the accent is a thin mark, not a fill.
- Do keep the wordmark as typed text with its rule. Don't put the name in a filled box, a badge or a coloured rectangle, and don't imitate any real brand's logo.
- Do show names only where a visitor reads (the spec sheet, the cart, the caption). Don't print names and prices under every square in the wall.
- Don't use rounded corners, shadows, gradients, icon fonts, emoji, carousels that move by themselves, sticky bars or popups.

## Voice

Terse, lowercase and factual, like a label sewn into a garment or a typed price list. Materials, colours, dates, times and places ("heavyweight cotton fleece with a star embroidered on the chest", "available thursday 26/11, 11:00 lis"). No adjectives about how good things are, no exclamation marks, no hype ("iconic", "must-have", "limited edition" unless it is literally numbered), no em dashes. Navigation and buttons are one or two words.
