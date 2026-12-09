---
# Values below are generated from references/tokens (W3C DTCG 2025.10): edit the tokens, then run the generator. name and description are written by hand.
version: alpha
name: "Tumbletree"
description: "A deep blue page tiled with small-cornered squares of flat yellow, orange, green, brown and white, each holding one drawing in a single heavy black line and almost no words; inner pages open on a full-bleed colour band with a lowercase rounded heading and one drawing standing on the band's lower edge, and the only control in the header is a small `menu` button."
colors:
  primary: "{colors.light.accent}"
  on-primary: "{colors.light.accent-text}"
  surface: "{colors.light.surface}"
  on-surface: "{colors.light.text}"
  palette:
    amber-340: "oklch(34% 0.025 45)"
    amber-430: "oklch(43% 0.06 55)"
    amber-430-2: "oklch(43% 0.065 55)"
    amber-490: "oklch(49% 0.075 55)"
    amber-600: "oklch(60% 0.03 45)"
    amber-760: "oklch(76% 0.14 52)"
    amber-800: "oklch(80% 0.12 55)"
    green-440: "oklch(44% 0.1 148)"
    green-440-2: "oklch(44% 0.11 148)"
    green-480: "oklch(48% 0.12 147)"
    indigo-150-a45: "oklch(15% 0.02 262 / 0.45)"
    indigo-150-a55: "oklch(15% 0.06 262 / 0.55)"
    indigo-180-a72: "oklch(18% 0.06 262 / 0.72)"
    indigo-190: "oklch(19% 0.035 262)"
    indigo-220: "oklch(22% 0.035 262)"
    indigo-250: "oklch(25% 0.035 262)"
    indigo-260: "oklch(26% 0.075 262)"
    indigo-360: "oklch(36% 0.035 262)"
    indigo-420: "oklch(42% 0.12 256)"
    indigo-445: "oklch(44.5% 0.13 255)"
    indigo-640: "oklch(64% 0.03 262)"
    indigo-800: "oklch(80% 0.02 262)"
    neutral-0-a28: "oklch(0% 0 0 / 0.28)"
    neutral-210: "oklch(21% 0.012 262)"
    neutral-210-a16: "oklch(21% 0.012 262 / 0.16)"
    neutral-233: "#1d1d22"
    neutral-235: "oklch(23.5% 0.005 0)"
    neutral-480: "oklch(48% 0 0)"
    neutral-480-2: "oklch(48% 0.012 262)"
    neutral-550: "oklch(55% 0.004 17)"
    neutral-890: "oklch(89% 0.002 17)"
    neutral-910: "oklch(91% 0.012 95)"
    neutral-952: "oklch(95.2% 0.002 17)"
    neutral-965: "oklch(96.5% 0.006 95)"
    neutral-990: "oklch(99% 0 0)"
    neutral-990-a45: "oklch(99% 0 0 / 0.45)"
    neutral-1000: "oklch(100% 0 0)"
    neutral-1000-a20: "oklch(100% 0 0 / 0.2)"
    neutral-1000-a88: "oklch(100% 0 0 / 0.88)"
    orange-500: "oklch(50% 0.2 27)"
    orange-540: "oklch(54% 0.18 38)"
    orange-620: "oklch(62% 0.17 42)"
    orange-640: "oklch(64% 0.19 40)"
    orange-660: "oklch(66% 0.18 40)"
    orange-660-2: "oklch(66% 0.195 40)"
    orange-790: "oklch(79% 0.13 27)"
    yellow-790: "oklch(79% 0.15 86)"
    yellow-800: "oklch(80% 0.15 86)"
    yellow-850: "oklch(85% 0.16 88)"
    yellow-850-2: "oklch(85% 0.17 85)"
    yellow-880: "oklch(88% 0.16 90)"
  light:
    bg: "{colors.palette.neutral-1000}"
    surface: "{colors.palette.neutral-952}"
    field: "{colors.palette.neutral-1000}"
    text: "{colors.palette.neutral-235}"
    text-muted: "{colors.palette.neutral-480}"
    border: "{colors.palette.neutral-890}"
    border-strong: "{colors.palette.neutral-550}"
    accent: "{colors.palette.indigo-445}"
    accent-text: "{colors.palette.neutral-990}"
    canvas: "{colors.palette.indigo-445}"
    pop: "{colors.palette.orange-640}"
    link: "{colors.palette.orange-540}"
    focus: "{colors.palette.indigo-445}"
    error: "{colors.palette.orange-500}"
    yellow: "{colors.palette.yellow-850-2}"
    orange: "{colors.palette.orange-660-2}"
    green: "{colors.palette.green-480}"
    brown: "{colors.palette.amber-490}"
    white: "{colors.palette.neutral-990}"
    taupe: "{colors.palette.amber-600}"
    band-yellow: "{colors.palette.yellow-850-2}"
    band-orange: "{colors.palette.orange-660-2}"
    band-green: "{colors.palette.green-480}"
    band-blue: "{colors.palette.indigo-445}"
    band-brown: "{colors.palette.amber-490}"
    ink: "{colors.palette.neutral-210}"
    paper: "{colors.palette.neutral-990}"
  dark:
    bg: "{colors.palette.indigo-190}"
    surface: "{colors.palette.indigo-250}"
    field: "{colors.palette.indigo-220}"
    text: "{colors.palette.neutral-965}"
    text-muted: "{colors.palette.indigo-800}"
    border: "{colors.palette.indigo-360}"
    border-strong: "{colors.palette.indigo-640}"
    accent: "{colors.palette.yellow-850}"
    accent-text: "{colors.palette.neutral-210}"
    canvas: "{colors.palette.indigo-260}"
    pop: "{colors.palette.amber-760}"
    link: "{colors.palette.amber-800}"
    focus: "{colors.palette.yellow-880}"
    error: "{colors.palette.orange-790}"
    yellow: "{colors.palette.yellow-790}"
    orange: "{colors.palette.orange-620}"
    green: "{colors.palette.green-440}"
    brown: "{colors.palette.amber-430}"
    white: "{colors.palette.neutral-910}"
    taupe: "{colors.palette.amber-340}"
    band-yellow: "{colors.palette.yellow-800}"
    band-orange: "{colors.palette.orange-660}"
    band-green: "{colors.palette.green-440-2}"
    band-blue: "{colors.palette.indigo-420}"
    band-brown: "{colors.palette.amber-430-2}"
    ink: "{colors.palette.neutral-210}"
    paper: "{colors.palette.neutral-990}"
typography:
  display:
    fontFamily: "M PLUS Rounded 1c"
    fontSize: 2.75rem
  h1:
    fontFamily: "M PLUS Rounded 1c"
    fontSize: 2.625rem
  h2:
    fontFamily: "M PLUS Rounded 1c"
    fontSize: 2.25rem
  h3:
    fontFamily: "M PLUS Rounded 1c"
    fontSize: 1.5rem
  body:
    fontFamily: "Public Sans"
    fontSize: 1.125rem
  small:
    fontFamily: "Public Sans"
    fontSize: 0.9375rem
rounded:
  block: 10px
  card: 12px
  control: 6px
  media: 6px
  pill: 999px
spacing:
  "1": 4px
  "2": 8px
  "3": 12px
  "4": 16px
  "5": 22px
  "6": 28px
  "7": 40px
  "8": 56px
  "9": 72px
  "10": 88px
---

## Overview

The look in one sentence: a deep blue page tiled with small-cornered squares of flat yellow, orange, green, brown and white, each holding one drawing in a single heavy black line and almost no words; inner pages open on a full-bleed colour band with a lowercase rounded heading and one drawing standing on the band's lower edge, and the only control in the header is a small `menu` button.

## Colors

All values live as CSS custom properties on `:root` in `assets/template.html`, written as `light-dark(light, dark)` so one line holds both themes; `references/tokens/` has the same values as W3C design tokens. Change them there, never inline. `:root` uses `color-scheme: light dark` (the system setting), and `data-theme="light"` or `"dark"` on `<html>` pins one.

<!-- generated:colors:start -->
| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--bg` | `oklch(100% 0 0)` | `oklch(19% 0.035 262)` | inner pages / cards, the table of contents, chips, the grey row of picks, header buttons |
| `--surface` | `oklch(95.2% 0.002 17)` | `oklch(25% 0.035 262)` | inner pages / cards, the table of contents, chips, the grey row of picks, header buttons |
| `--field` | `oklch(100% 0 0)` | `oklch(22% 0.035 262)` | inputs |
| `--text` | `oklch(23.5% 0.005 0)` | `oklch(96.5% 0.006 95)` | all text / card titles, leads, meta, captions |
| `--text-muted` | `oklch(48% 0 0)` | `oklch(80% 0.02 262)` | all text / card titles, leads, meta, captions |
| `--border` | `oklch(89% 0.002 17)` | `oklch(36% 0.035 262)` | quote rules, book frames, white tiles on paper / inputs |
| `--border-strong` | `oklch(55% 0.004 17)` | `oklch(64% 0.03 262)` | quote rules, book frames, white tiles on paper / inputs |
| `--accent` | `oklch(44.5% 0.13 255)` | `oklch(85% 0.16 88)` | the primary button |
| `--accent-text` | `oklch(99% 0 0)` | `oklch(21% 0.012 262)` | the primary button |
| `--canvas` | `oklch(44.5% 0.13 255)` | `oklch(26% 0.075 262)` | the home page from top to bottom (header, wall and footer line), memory-card backs' edge |
| `--pop` | `oklch(64% 0.19 40)` | `oklch(76% 0.14 52)` | circled arrows on card links and FAQ rows, the back button's chevron |
| `--link` | `oklch(54% 0.18 38)` | `oklch(80% 0.12 55)` | links in running text and the table of contents |
| `--focus` | `oklch(44.5% 0.13 255)` | `oklch(88% 0.16 90)` | the 3px focus ring; inside bands, the canvas and the drawer it takes the region's text colour |
| `--error` | `oklch(50% 0.2 27)` | `oklch(79% 0.13 27)` | form errors |
| `--yellow` | `oklch(85% 0.17 85)` | `oklch(79% 0.15 86)` | tiles, covers, date tiles, framed drawings |
| `--orange` | `oklch(66% 0.195 40)` | `oklch(62% 0.17 42)` | tiles, covers, date tiles, framed drawings |
| `--green` | `oklch(48% 0.12 147)` | `oklch(44% 0.1 148)` | tiles, covers, date tiles, framed drawings |
| `--brown` | `oklch(49% 0.075 55)` | `oklch(43% 0.06 55)` | tiles, covers, date tiles, framed drawings |
| `--white` | `oklch(99% 0 0)` | `oklch(91% 0.012 95)` | tiles, covers, date tiles, framed drawings |
| `--taupe` | `oklch(60% 0.03 45)` | `oklch(34% 0.025 45)` | the menu drawer |
| `--ink` | `oklch(21% 0.012 262)` | `oklch(21% 0.012 262)` | the line of every drawing, text on yellow, orange and white fills |
<!-- generated:colors:end -->

These are not single color tokens, so they are described by hand:

| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--band-*` | the same five colours plus blue at full strength | the same flat colours, a touch deeper | the band that opens every inner page |

**Six colours, no more.** Yellow, orange, green, blue, brown and white, plus the quiet greys and the taupe drawer. No pink, purple, teal, gradients or tints between them. A drawing uses the same six plus a pale grey and a cream.

**Ink on light fills, white on deep fills.** Yellow, orange and white tiles and bands carry ink text; green, brown and blue carry white. Bands keep this in dark too: they stay flat and bright on the dark page, so yellow and orange bands keep ink text.

**The canvas is blue in both themes.** It is a brand colour, not a light-mode background: in dark it becomes night navy, and the tiles on it stay bright.

## Typography

- Two faces. **M PLUS Rounded 1c** at 800, a rounded bold, for the wordmark, every heading, buttons, chips, labels, prices, captions, the drawer links, the table of contents and quotes. **Public Sans** at 400, a plain open grotesque, for reading text: paragraphs, leads, card excerpts, fields and the book's spec rows.
- **Lowercase headings and interface.** The wordmark, H1 to H3, buttons, chips, labels, captions and book titles are written in lowercase in the source (not with `text-transform`), so the copy reads the same everywhere. FAQ questions and empty-state lines are headings too and stay lowercase; body copy and names of people stay in sentence case.
- Sizes are modest; the pictures are the loud part. Home wordmark `clamp(2.25rem, …, 2.75rem)`, under the hero drawing. H1 (band headings) up to 2.625rem (42px). H2 up to 2.25rem. H3 and card titles up to 1.5rem. Letter-spacing is 0 everywhere.
- Reading text 18px with a loose line-height of 1.85; leads and card excerpts 16 to 17px. No italics, no tracked capitals, no uppercase.

## Layout

- Page width 1180px for bands and sections, 1440px for the header and the wall, and a 925px reading column on long pages, all with a 20px gutter (16px on phones). Bands and the canvas are full-bleed.
- **The wall:** five columns at desktop widths, three below 700px, 10 to 18px gaps, square tiles; a wide tile spans two columns at the row's height. `grid-auto-flow: dense` packs them. 15 cells fill both grids exactly.
- Sections 48 to 88px apart. After a band, the next block adds about a quarter of the band drawing's height so the drawing never touches text.
- Radius: 6px for every button, chip, field, image and the header buttons (`control`, `media`); 10px for tiles and date tiles (`block`); 12px for grey cards, the table of contents and framed drawings (`card`); a full pill only for the search field; circles for the logo, round arrows and play buttons. The book sheet's close tab is a half pill attached to its right edge.

## Elevation & Depth

- Flat. Tiles, covers, cards and bands have no shadow and no gradient. The only shadow is the film dialog's.
- Cards are neutral pale grey (`--surface`) on the white page. Books on the shelf sit in thin white frames (1px `--border`, 6px); white tiles on paper get a 2px inset rule so they keep their edge.
- Overlays dim or tint what is behind: the drawer has a dark scrim, the book sheet a yellow veil (deep yellow in dark).
- Hover: tiles lift 4px and tilt one degree (alternating left and right), covers lift and tilt, card links lift 3px and their grey title darkens, buttons lift 2px. Nothing glows.

## Signature elements

The home page uses the first three; every inner page keeps the header, the band and the footer line.

1. **The wall.** A full-bleed blue canvas (the header sits on it too, transparent at the top and a translucent blue bar once you scroll) tiled with flat-colour squares with 10px corners. Each tile holds one centred drawing at about 72% of its size, a book cover or a film still, and no visible text: its name is a small lowercase label that appears on hover or keyboard focus; on touch screens it stays hidden (screen readers still read it as the link's name), so the wall shows only pictures and play buttons. Neighbouring tiles never share a colour. Wide tiles hold a scene and, for films, a white round play button in the bottom-right corner.
2. **One black line.** Every picture is drawn with one 3.5-unit black line (in a 120-unit box), round caps and joins, flat fills from the six colours, front-facing, simple geometric shapes, dot eyes, no shading, no highlights, no gradients. Characters and objects are drawn the same way, and scenes are built from the same symbols.
3. **The colour band.** Every inner page opens with a full-bleed band in its section's colour: a lowercase H1, a short lead in plain text, and a translucent note box (a white wash, 6px, one bold line) or the search field. The band is tall (300 to 450px on desktop) and one large drawing (150 to 320px) stands on its lower edge at the right, about a quarter of it below the band (centred under the text on phones). Long pages and articles follow it with a grey `back to the overview` button with an orange chevron.
4. **Lowercase rounded headings over plain reading text.** Bold, lowercase and rounded for everything you read as a label; a plain grotesque for everything you read through.
5. **The badge logo and the menu drawer.** The mark is a drawing inside a filled circle next to the lowercase wordmark. At every width the header holds only that and small grey 6px buttons: bag, theme and `menu`. `menu` opens a taupe drawer from the right (full screen on phones) with the sections as large white lowercase links, three round icon links and a small print line, closed by an outlined `close` button.
6. **Grey cards with circled arrows.** Links to other pages are pale grey 12px cards with a grey lowercase title, an orange circled arrow on the right and a short plain excerpt; FAQ rows use the same arrow, turning 90 degrees when open.
7. **Long pages.** A grey table-of-contents card with numbered orange links, short headed parts in a 925px column, a centred bold quote between two grey rules, and a row of three framed drawings.
8. **No footer block.** Every page ends with one small muted line at the bottom right (privacy, contact, the copyright). The newsletter lives on the news page.

## Components

- **Header:** `.site-head` is sticky; logo and wordmark left; `.hbtn` square buttons for the bag (with an orange count) and the theme, and the `menu` button. On the home page it is transparent on the canvas with dark translucent buttons and white text, and the badge appears once you scroll; elsewhere it is white.
- **Drawer:** `nav.drawer` with a `close` button, `.drawer-links` (lowercase, 20 to 24px), `.drawer-round` (white circles with ink icons) and `.drawer-small`. It opens over a scrim, moves focus to the first link, makes the page inert, and closes on `close`, the scrim, Escape or any link.
- **Tile:** an `a` (or `button`) with a colour class, an inline SVG `<use>` of a drawing, a `.cap` label and, for films, a `.play` circle. Square or `.wide`.
- **Band:** `.band.b-<colour>` > `.wrap.band-in` (H1, `.band-date` on articles, `.lead`, `.band-note` or the search) + `.band-art`.
- **Buttons:** `.btn` 48px, 6px, cobalt with white text for the one main action; `.btn.soft` grey with ink text for everything quieter (back, new game); `.small` is 44px. Round 52px buttons only for the reader's arrows and quantities.
- **Search field:** a white pill with a search icon, 52px high, inside the band.
- **Chips and choice pills:** grey 6px rectangles that fill with the cobalt accent (yellow in dark) when pressed (`aria-pressed`) or checked.
- **Book cover:** a square in a tile colour with a darker spine strip, the lowercase title printed on the cover and the drawing at the bottom. On the shelf it sits in a thin white frame with no text below; in the grey row of picks it sits bare.
- **Book sheet:** the book view as a white sheet over the shelf on a yellow veil: the reader on the left (the cover first, then sample pages, round arrows and "page 1 of 4"), and on the right the lowercase title, the blurb, a spec list (`label : value` in plain text), the price, add to bag and a live note. A grey half-pill `x` sits on the right edge.
- **Bag line:** a mini cover, the title, unit price, round minus and plus buttons, remove.
- **Memory card:** a square button; the back is yellow with an ink edge and the logo drawing, the front a coloured tile with a drawing. Flips in 3D; matched pairs stay open.
- **Event card:** a grey card with a coloured date tile (big day number, lowercase month), title, one plain line of when, ages and place, seats left and a small "book a seat" button.
- **Forms:** 52px fields with 6px corners and a 2px mid-grey border, lowercase bold labels, errors in reserved space under the field, grey choice pills for radio groups, and a success panel with a drawing and a lowercase heading.
- **Contact card:** a grey card with a grey lowercase title, plain lines and orange underlined links.
- **Film dialog:** a native `<dialog>`, lowercase title, a round close button, a 2:1 stage with the scene and one moving character, and a caption line below.
- **Footer:** one muted line, right-aligned: privacy, contact and the copyright. On the home page it sits on the canvas in white.

## Do's and Don'ts

- Do let pictures carry the home page. Don't add headlines, paragraphs or buttons between the wall's tiles, or a sentence under the wordmark.
- Do keep every tile one flat colour with one drawing, cover or still. Don't put gradients, borders or text blocks in tiles.
- Do draw every new picture with the same line, palette and front-facing simplicity. Don't mix in icon sets, clip art, 3D renders or stock illustration.
- Do write labels and headings in lowercase. Don't uppercase anything or add letter-spacing.
- Do keep headings modest (42px at most on bands) and let the drawing be the big thing.
- Do open each inner page with one band and its drawing on the edge; a grey section may follow it. Don't stack two colour bands or put more than one control in a band.
- Do keep the header to the badge and small buttons at every width. Don't add a row of nav links or a big footer.
- Do keep cards pale grey and flat. Don't add shadows to cards or tiles.
- Don't draw a known picture-book or cartoon character, or anything that looks like one, and don't copy another studio's book covers. Use the brand's own subjects, or simple objects and animals drawn from scratch.

## Voice

Short, warm and plain, like a picture book read aloud: one idea per sentence, concrete nouns, no exclamation marks except in the game. Headings and labels are a few lowercase words ("books", "book a seat", "back to the overview"). Grown-up information (delivery, prices, privacy) is specific and calm. Never invent facts, reviews or awards; mark anything the brief does not give as a placeholder.
