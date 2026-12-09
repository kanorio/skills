---
# Values below are generated from references/tokens (W3C DTCG 2025.10): edit the tokens, then run the generator. name and description are written by hand.
version: alpha
name: "Veranne"
description: "A pale grey page with white surfaces, a centred serif wordmark between a lone menu button and a few icons, campaign films (full-bleed or set inside the page) with a small serif title and an underlined word at their foot, products alone on grey in a wide four-column grid, and slate rectangles for the actions."
colors:
  primary: "{colors.light.accent}"
  on-primary: "{colors.light.accent-text}"
  surface: "{colors.light.surface}"
  on-surface: "{colors.light.text}"
  palette:
    neutral-0-a10: "oklch(0% 0 0 / 0.1)"
    neutral-0-a12: "oklch(0% 0 0 / 0.12)"
    neutral-0-a14: "oklch(0% 0 0 / 0.14)"
    neutral-0-a16: "oklch(0% 0 0 / 0.16)"
    neutral-0-a20: "oklch(0% 0 0 / 0.2)"
    neutral-0-a34: "oklch(0% 0 0 / 0.34)"
    neutral-0-a46: "oklch(0% 0 0 / 0.46)"
    neutral-0-a50: "oklch(0% 0 0 / 0.5)"
    neutral-0-a60: "oklch(0% 0 0 / 0.6)"
    neutral-150: "oklch(15% 0 0)"
    neutral-160: "oklch(16% 0.004 240)"
    neutral-200: "oklch(20% 0.004 240)"
    neutral-220-a90: "oklch(22% 0.004 240 / 0.9)"
    neutral-240: "oklch(24% 0 0)"
    neutral-240-2: "oklch(24% 0.006 240)"
    neutral-245: "oklch(24.5% 0.004 240)"
    neutral-250: "oklch(25% 0.012 68)"
    neutral-250-2: "oklch(25% 0.012 81)"
    neutral-300: "oklch(30% 0.004 240)"
    neutral-337: "oklch(33.7% 0.01 242)"
    neutral-337-a30: "oklch(33.7% 0.01 242 / 0.3)"
    neutral-520: "oklch(52% 0.008 220)"
    neutral-530: "oklch(53% 0.012 220)"
    neutral-700: "oklch(70% 0.008 220)"
    neutral-740: "oklch(74% 0.01 220)"
    neutral-863: "oklch(86.3% 0.015 81)"
    neutral-905: "oklch(90.5% 0 0)"
    neutral-910: "oklch(91% 0.01 68)"
    neutral-940: "oklch(94% 0 0)"
    neutral-940-2: "oklch(94% 0.004 240)"
    neutral-950-a88: "oklch(95% 0 0 / 0.88)"
    neutral-979: "oklch(97.9% 0 0)"
    neutral-980: "oklch(98% 0 0)"
    neutral-1000: "oklch(100% 0 0)"
    neutral-1000-a35: "oklch(100% 0 0 / 0.35)"
    orange-500: "oklch(50% 0.16 28)"
    orange-720: "oklch(72% 0.13 28)"
  light:
    bg: "{colors.palette.neutral-979}"
    surface: "{colors.palette.neutral-1000}"
    stage: "{colors.palette.neutral-940}"
    band: "{colors.palette.neutral-910}"
    text: "{colors.palette.neutral-337}"
    text-muted: "{colors.palette.neutral-530}"
    border: "{colors.palette.neutral-905}"
    line: "{colors.palette.neutral-700}"
    accent: "{colors.palette.neutral-337}"
    accent-text: "{colors.palette.neutral-1000}"
    error: "{colors.palette.orange-500}"
    glass: "{colors.palette.neutral-950-a88}"
    sand: "{colors.palette.neutral-863}"
    film: "{colors.palette.neutral-240-2}"
    ink-bar: "{colors.palette.neutral-150}"
  dark:
    bg: "{colors.palette.neutral-160}"
    surface: "{colors.palette.neutral-200}"
    stage: "{colors.palette.neutral-245}"
    band: "{colors.palette.neutral-250}"
    text: "{colors.palette.neutral-940-2}"
    text-muted: "{colors.palette.neutral-740}"
    border: "{colors.palette.neutral-300}"
    line: "{colors.palette.neutral-520}"
    accent: "{colors.palette.neutral-940-2}"
    accent-text: "{colors.palette.neutral-200}"
    error: "{colors.palette.orange-720}"
    glass: "{colors.palette.neutral-220-a90}"
    sand: "{colors.palette.neutral-250-2}"
    film: "{colors.palette.neutral-240-2}"
    ink-bar: "{colors.palette.neutral-150}"
typography:
  display:
    fontFamily: "Newsreader"
    fontSize: 2.5rem
  h1:
    fontFamily: "Newsreader"
    fontSize: 2rem
  h2:
    fontFamily: "Newsreader"
    fontSize: 1.5rem
  h3:
    fontFamily: "Newsreader"
    fontSize: 1.25rem
  body:
    fontFamily: "Figtree"
    fontSize: 0.875rem
  small:
    fontFamily: "Figtree"
    fontSize: 0.75rem
rounded:
  card: 0px
  control: 6px
  media: 0px
  panel: 8px
  pill: 999px
spacing:
  "1": 4px
  "2": 8px
  "3": 12px
  "4": 16px
  "5": 20px
  "6": 24px
  "7": 32px
  "8": 48px
  "9": 56px
  "10": 72px
  "11": 104px
---

## Overview

The look in one sentence: a pale grey page with white surfaces, a centred serif wordmark between a lone menu button and a few icons, campaign films (full-bleed or set inside the page) with a small serif title and an underlined word at their foot, products alone on grey in a wide four-column grid, and slate rectangles for the actions.

## Colors

All values live as CSS custom properties on `:root` in `assets/template.html`, and as W3C design tokens in `references/tokens/`. Change them there, never inline.

<!-- generated:colors:start -->
| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--bg` | `oklch(97.9% 0 0)` | `oklch(16% 0.004 240)` | the page and the header at rest |
| `--surface` | `oklch(100% 0 0)` | `oklch(20% 0.004 240)` | the footer, the product details column, the summary, fields, the filter panel, the scrolled header |
| `--stage` | `oklch(94% 0 0)` | `oklch(24.5% 0.004 240)` | behind every product picture, the swatch, the map's sea |
| `--band` | `oklch(91% 0.01 68)` | `oklch(25% 0.012 68)` | campaign bands |
| `--text` | `oklch(33.7% 0.01 242)` | `oklch(94% 0.004 240)` | titles and body / sub-lines, prices, captions |
| `--text-muted` | `oklch(53% 0.012 220)` | `oklch(74% 0.01 220)` | titles and body / sub-lines, prices, captions |
| `--border` | `oklch(90.5% 0 0)` | `oklch(30% 0.004 240)` | rows, the services strip, list dividers |
| `--line` | `oklch(70% 0.008 220)` | `oklch(52% 0.008 220)` | outlines of secondary buttons, fields, size choices |
| `--accent` | `oklch(33.7% 0.01 242)` | `oklch(94% 0.004 240)` | the solid button, pressed chips |
| `--accent-text` | `oklch(100% 0 0)` | `oklch(20% 0.004 240)` | the solid button, pressed chips |
| `--error` | `oklch(50% 0.16 28)` | `oklch(72% 0.13 28)` | field errors only |
| `--glass` | `oklch(95% 0 0 / 0.88)` | `oklch(22% 0.004 240 / 0.9)` | the floating menu panel |
| `--sand` | `oklch(86.3% 0.015 81)` | `oklch(25% 0.012 81)` | the footer on the fragrance line |
| `--film` | `oklch(24% 0.006 240)` | `oklch(24% 0.006 240)` | behind films and picture cards while they load; films and their words look the same in both themes |
| `--ink-bar` | `oklch(15% 0 0)` | `oklch(15% 0 0)` | the notice bar on the fragrance line (on the fashion line it uses `--stage`) |
<!-- generated:colors:end -->

Ink is slate, never black; the page is pale grey, never pure white, so white surfaces read as panels. There is no brand colour in the interface: the pictures carry the colour, the interface is greys plus warm beige for campaign bands. The fragrance line (the fragrance collection and fragrance product pages, `data-line="fragrance"` on `<html>`) turns the notice bar near-black and the footer sand. A real brand colour may tint the wordmark or one small mark, never a button, a band or the links.

The template follows the system setting until the visitor uses the toggle, then remembers the choice. Both themes are complete.

## Typography

- **Two families.** **Newsreader** (an open text serif with moderate contrast) sets the wordmark, page and section titles, titles on films, card titles, footer column names, quotes and the occasional quiet line (`.intro`). **Figtree** (an open, round geometric sans) sets everything else: navigation, product names, prices, buttons, labels, body text.
- **Titles are small and calm.** Weight 400, letter-spacing −0.02em, line-height about 1.3. Page titles and titles on films 26–32px (`.h1`), section titles 20–24px (`.h2`), the largest line on a page 28–40px (`.display`, used for one booking or campaign title, not for every hero). The serif is never bold and never set huge.
- **No tracked capitals.** Eyebrows (`.eyebrow`) are 13px sans in sentence case, often omitted. Buttons, chips, links and product names are sentence case with normal letter-spacing. The single uppercase element is a category label in client services (`.faq-label`), and questions there, set in 14px semibold without tracking.
- **Reading text** is the sans at 14px (interface copy, product details) or 16px (`.prose`), line-height 1.6 to 1.75, in the muted colour.
- **Product names** on tiles are 13px sans, weight 500, with the price under them in muted; on a product page the name stays sans (16px, 500), except fragrance, which takes the serif at 24px.
- Sizes: display `clamp(28px … 40px)`, H1 `clamp(26px … 32px)`, H2 `clamp(20px … 24px)`, H3 20px, intro 18px, body 14px, small 12px.

## Layout

- Page width 1440px with a fluid gutter (16 to 48px); sections take 56 to 104px of vertical space (`--sec`).
- **Two widths of picture.** Full-bleed (`.bleed`, the home threshold, a pair of tall films with an 8px seam) and inset (`.boxed`, 1188px: wide films, the campaign band, film pages, picture pairs with a 16px seam). Use both on a long page.
- **The product grid** runs edge to edge with wide gutters: four across on desktop (up to 48px between tiles), three under 1100px, two on phones. Tiles are 2:3 grey stages; an editorial film can take a whole row inside the grid.
- Most text is centred and narrow (640px): page heads, intros, film notes. Asymmetry comes from the product page (pictures left, white details right), split features (copy left, picture right), the client-services columns and the boutique locator.
- Radius: 0 for pictures, tiles, cards and bands. 6px for buttons, fields, size choices, the stepper, status labels and the film control. 8px for floating panels (the menu, the filter panel, the floating bar). Fully round only for filter chips (`.chip`).

## Elevation & Depth

- Content has no shadows, no borders around cards and no gradients on surfaces. Floating things (the menu panel, the filter panel, the floating filter bar and add bar) have one soft shadow.
- Depth comes from three greys: the page, white panels and the grey stage. Product pictures have transparent backgrounds so the stage shows through in both themes.
- The only gradient is a dark scrim at the foot of films and picture cards, so white words read.
- The menu and the filter panel blur the page behind them.
- Hairlines divide rows, the services strip, list entries and the footer columns.

## Signature elements

These make the style recognizable. Home uses all of them; every other view keeps at least three.

1. **The centred serif wordmark** in mixed case, between a lone menu button on the left and a few line icons on the right. The header is clear over the first picture (white words over films, ink over product pictures), tucks away going down, and comes back white going up.
2. **Words at the foot of the picture.** On films and picture cards: an optional small eyebrow, a serif title of 24–32px, an underlined word ("Discover", "Shop now"), centred at the bottom over a soft scrim. A small 32px translucent square with rounded corners at the bottom left pauses the film.
3. **The threshold.** Home opens on two full-height halves, one per line of the house, each with its title and "Shop now"; the wordmark sits large in the middle, and pointing at one half dims the other.
4. **Products alone on grey**, in a wide four-column grid with large gutters, names and prices small underneath, "New" in the corner of the tile.
5. **Slate rectangles.** The main action is a 48px slate rectangle with 6px corners, often carrying the price on its right; the second action is the same shape outlined; everything else is an underlined word.
6. **The floating menu panel** over a blurred page: sans rows with chevrons, a second level that widens to show two pictures, and a switch between the two lines of the house at the bottom.
7. **The services strip** at the top of the footer: three services with a chevron, divided by hairlines.

## Components

- **Notice:** one line of 12px text above the header with a close button: pale grey on the fashion line, near-black on the fragrance line; hidden over films and once closed.
- **Header:** 80px (64px on phones), sticky. Left: the menu button (icon only). Centre: the wordmark. Right: the theme toggle, appointments and the selection with a small count. No text links in the header. The boutique locator swaps the menu button for a "Back" link.
- **Menu panel:** a `<dialog>` floating 12px from the left, top and bottom edges, 380px wide, 8px corners, translucent with a blur behind. Close button, rows with chevrons, a short list of secondary links, a two-way switch at the bottom. A row with a second level opens it in place and widens the panel to 760px with two picture cards.
- **Film:** `.film` with `img.frame` stills (the first has `.on`), `.film-cap` (eyebrow, title, link) and `.film-btn`. Sizes: `.bleed` (16:9 full width), `.boxed` with `.r169` or `.r219`, `.r45` for tall films in a pair, `.half` on the threshold. A film page adds a `.player` bar: the control, the time, a thin progress line and the chapter name.
- **Picture card:** `a.lab`, a 4:5 picture with a white label at its foot; `.labs` sets four (or `.three`) in a row with 8px seams.
- **Tile:** `a.tile` with a `.stage` (2:3 grey, the picture contained), an optional `.tag` ("New") and `.tile-cap` (name, price). The tile's `data-*` attributes are the product record.
- **List head:** a serif H1, a grey line, a row of cut-out category pictures with labels (the filter), then a count.
- **Floating bar:** pinned to the bottom of the list, in two white pieces with a gap: a lone "Filter and sort" button (opens a panel from the right with sort and categories) and a bar of the categories again.
- **Fragrance line:** the list opens with an inset film, then shows the range in series of three (the bottle, two photographs) under a serif series title, each card with a small white "Add to bag" button and each series closed by an outlined "View the full … range" button. The product page turns into three columns: thumbnails, one tall picture, the details.
- **Product page:** pictures stacked down the left half (a swipe row on phones); on the right a white column, sticky, centred: "New", the name, colour and kind, a swatch, size choices, the slate add button with the price, the outlined second action, the delivery line, a two-line description with "See more", and four rows with chevrons. On phones the details align left under a solid header and a slate add bar stays at the foot while the main button is off screen. Fragrance adds a personal-touch row, a quantity stepper and the same add bar on desktop.
- **Feature:** copy centred on the left (eyebrow, serif title, a sentence, a slate and an outlined small button), a 3:2 picture on the right.
- **Film cards:** 3:4 pictures with the serif title and date at the foot and a small play square; pill chips above; "Show more" below.
- **Looks:** a sideways row of 2:3 frames, three in view, with previous and next, a count ("3/7") and a thin progress line.
- **Locator:** a white list taking about half the width (search, chips, an uppercase count, addresses with a picture as grey cards with the picture full height on the left, plain rows for the rest) beside a drawn map with numbered pins.
- **Client services:** categories with counts in rows on the left, every answer open on the right with the question in small capitals.
- **Forms:** outlined fields with a label above; choices are outlined boxes (`.pick`) or small rectangles (`.opt`); errors float under the field in reserved space, so the submit never moves; a white success panel that repeats the choices.
- **Footer:** white. The services strip, the letters (serif line, an outlined email field and a slate button), four columns with serif names and small grey links, and a base line with the legal line, the wordmark in the centre and the region on the right.

## Do's and Don'ts

- Do put a film's words at its foot, small and centred, and continue the story below in a quiet line. Don't set display type across the middle of a picture or make titles larger than 40px.
- Do mix full-bleed and inset pictures on one page. Don't box every picture to the page width or bleed every one.
- Do use slate rectangles for actions, outlined rectangles for the second action, underlined words for the rest. Don't use pill buttons; pills are for filters only.
- Do keep names, buttons and labels in sentence case. Don't add tracked capitals.
- Do keep products alone on the grey stage with wide gutters. Don't put several products on one tile or close the gutters.
- Do keep the serif for titles and a few quiet lines. Don't bold it or use it for body text, buttons or product names on tiles.
- Don't use emoji, icon fonts, auto-advancing product carousels, parallax, `background-attachment: fixed` or real video files in the single file. Don't borrow a real house's emblems (stars, insects, monograms) as ornaments; the template's small mark is an original laurel sprig.

## Voice

Quiet, precise and material. Name the cloth, the cut and the hand that made it (double-faced cashmere, cut on the bias, hems rolled by hand), give one detail, stop. Titles are two to seven words, sentence case. Links are one or two words ("Discover", "Shop now", "Watch the film"). No superlatives, no exclamation marks, no "luxury", "iconic", "exclusive" or "timeless". Placeholders stay visible as "Placeholder:".
