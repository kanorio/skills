---
# Values below are generated from references/tokens (W3C DTCG 2025.10): edit the tokens, then run the generator. name and description are written by hand.
version: alpha
name: "Elvane"
description: "A white page with a bold, centred wordmark and a row of small category links, then one photograph after another filling the screen, edge to edge, each with a small category line, a semibold uppercase name and a single white rectangle button, so the site reads like a stack of campaign plates; everything around the pictures is black, white and grey."
colors:
  primary: "{colors.light.accent}"
  on-primary: "{colors.light.accent-text}"
  surface: "{colors.light.surface}"
  on-surface: "{colors.light.text}"
  palette:
    neutral-0: "oklch(0% 0 0)"
    neutral-0-a0: "oklch(0% 0 0 / 0)"
    neutral-0-a10: "oklch(0% 0 0 / 0.1)"
    neutral-0-a16: "oklch(0% 0 0 / 0.16)"
    neutral-0-a25: "oklch(0% 0 0 / 0.25)"
    neutral-0-a38: "oklch(0% 0 0 / 0.38)"
    neutral-0-a42: "oklch(0% 0 0 / 0.42)"
    neutral-0-a55: "oklch(0% 0 0 / 0.55)"
    neutral-0-a85: "oklch(0% 0 0 / 0.85)"
    neutral-70: "oklch(7% 0 0)"
    neutral-120: "oklch(12% 0 0)"
    neutral-150: "oklch(15% 0 0)"
    neutral-200: "oklch(20% 0 0)"
    neutral-225: "oklch(22.5% 0 0)"
    neutral-240: "oklch(24% 0 0)"
    neutral-260: "oklch(26% 0 0)"
    neutral-300: "oklch(30% 0 0)"
    neutral-320: "oklch(32% 0 0)"
    neutral-420: "oklch(42% 0 0)"
    neutral-520: "oklch(52% 0 0)"
    neutral-700: "oklch(70% 0 0)"
    neutral-740: "oklch(74% 0 0)"
    neutral-850: "oklch(85% 0 0)"
    neutral-860: "oklch(86% 0 0)"
    neutral-885: "oklch(88.5% 0 0)"
    neutral-900: "oklch(90% 0 0)"
    neutral-935: "oklch(93.5% 0 0)"
    neutral-968: "oklch(96.8% 0 0)"
    neutral-970: "oklch(97% 0 0)"
    neutral-985: "oklch(98.5% 0 0)"
    neutral-1000: "oklch(100% 0 0)"
    neutral-1000-a0: "oklch(100% 0 0 / 0)"
    neutral-1000-a9: "oklch(100% 0 0 / 0.09)"
    neutral-1000-a55: "oklch(100% 0 0 / 0.55)"
    orange-520: "oklch(52% 0.19 27)"
    orange-720: "oklch(72% 0.15 27)"
  light:
    bg: "{colors.palette.neutral-1000}"
    surface: "{colors.palette.neutral-968}"
    surface-2: "{colors.palette.neutral-935}"
    text: "{colors.palette.neutral-225}"
    body: "{colors.palette.neutral-320}"
    text-muted: "{colors.palette.neutral-520}"
    border: "{colors.palette.neutral-885}"
    accent: "{colors.palette.neutral-0}"
    accent-text: "{colors.palette.neutral-985}"
    error: "{colors.palette.orange-520}"
    tile-glow: "{colors.palette.neutral-1000-a0}"
    map-road: "{colors.palette.neutral-1000}"
    map-water: "{colors.palette.neutral-850}"
    map-park: "{colors.palette.neutral-900}"
    foot-bg: "{colors.palette.neutral-0}"
    foot-line: "{colors.palette.neutral-300}"
    foot-text: "{colors.palette.neutral-985}"
    foot-muted: "{colors.palette.neutral-740}"
  dark:
    bg: "{colors.palette.neutral-0}"
    surface: "{colors.palette.neutral-150}"
    surface-2: "{colors.palette.neutral-200}"
    text: "{colors.palette.neutral-970}"
    body: "{colors.palette.neutral-860}"
    text-muted: "{colors.palette.neutral-700}"
    border: "{colors.palette.neutral-300}"
    accent: "{colors.palette.neutral-970}"
    accent-text: "{colors.palette.neutral-0}"
    error: "{colors.palette.orange-720}"
    tile-glow: "{colors.palette.neutral-1000-a9}"
    map-road: "{colors.palette.neutral-300}"
    map-water: "{colors.palette.neutral-120}"
    map-park: "{colors.palette.neutral-240}"
    foot-bg: "{colors.palette.neutral-70}"
    foot-line: "{colors.palette.neutral-260}"
    foot-text: "{colors.palette.neutral-985}"
    foot-muted: "{colors.palette.neutral-740}"
typography:
  display:
    fontFamily: "Montserrat"
    fontSize: 2rem
  h1:
    fontFamily: "Montserrat"
    fontSize: 2.5rem
  h2:
    fontFamily: "Montserrat"
    fontSize: 1.625rem
  h3:
    fontFamily: "Montserrat"
    fontSize: 0.75rem
  body:
    fontFamily: "Inter"
    fontSize: 0.875rem
  small:
    fontFamily: "Inter"
    fontSize: 0.75rem
rounded:
  card: 0px
  control: 0px
  media: 0px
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
  "9": 80px
  "10": 104px
---

## Overview

The look in one sentence: a white page with a bold, centred wordmark and a row of small category links, then one photograph after another filling the screen, edge to edge, each with a small category line, a semibold uppercase name and a single white rectangle button, so the site reads like a stack of campaign plates; everything around the pictures is black, white and grey.

## Colors

All values live as CSS custom properties on `:root` in `assets/template.html`, and as W3C design tokens in `references/tokens/`. Change them there, never inline.

<!-- generated:colors:start -->
| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--bg` | `oklch(100% 0 0)` | `oklch(0% 0 0)` | the page, the header, the category row, the mega menu |
| `--surface` | `oklch(96.8% 0 0)` | `oklch(15% 0 0)` | product tiles, the product picture, the order summary |
| `--surface-2` | `oklch(93.5% 0 0)` | `oklch(20% 0 0)` | the map ground |
| `--text` | `oklch(22.5% 0 0)` | `oklch(97% 0 0)` | titles, labels, buttons, prices, links |
| `--body` | `oklch(32% 0 0)` | `oklch(86% 0 0)` | reading text: descriptions, answers, articles |
| `--text-muted` | `oklch(52% 0 0)` | `oklch(70% 0 0)` | references, notes, counts, small descriptions |
| `--border` | `oklch(88.5% 0 0)` | `oklch(30% 0 0)` | every hairline: rows, fields, accordions, the filter bar |
| `--accent` | `oklch(0% 0 0)` | `oklch(97% 0 0)` | the solid button, the category switch, the appointment labels |
| `--accent-text` | `oklch(98.5% 0 0)` | `oklch(0% 0 0)` | the solid button, the category switch, the appointment labels |
| `--error` | `oklch(52% 0.19 27)` | `oklch(72% 0.15 27)` | field errors, the empty-bag notice, the closed dot |
| `--tile-glow` | `oklch(100% 0 0 / 0)` | `oklch(100% 0 0 / 0.09)` | lifts dark objects off the dark tile in the black theme |
<!-- generated:colors:end -->

These are not single color tokens, so they are described by hand:

| Token | White (default) | Black | Use |
|---|---|---|---|
| `--map-*` | white roads on grey | dark roads on dark grey | the locator map |
| `--foot-*` | black footer | near-black footer | the footer is black in both themes |

There is no brand colour and no accent hue. Chrome is black, white and greys; colour comes only from the photographs (amber perfume, gold, ecru wool). Red appears only as a message: an error, the empty-bag notice, a boutique that is closed. The button on a photograph is white with black text, or white-outlined, in both themes. The presentation page (`.dark-zone`) uses the black tokens in both themes.

## Typography

- Two families. **Montserrat** (a wide geometric sans, variable 100 to 900) sets the wordmark, every title, labels, navigation, buttons, product names and prices, always in capitals. **Inter** (a neutral grotesque) sets reading text at weight 300 in `--body` grey: descriptions, answers, articles, notes.
- Titles are semibold (600), uppercase, letter-spacing 0.06em, and modest in size: plate titles (`.display`) 24 to 32px, H1 26 to 40px, H2 20 to 26px. A caption on a full-screen photograph is no larger than a page title.
- Labels (`.kicker`, the category row, chips, field labels, footer headings) are Montserrat 600 at 11 to 11.5px, uppercase, letter-spacing 0.05 to 0.06em.
- Product names (`.tile-name`, `.h3`) are Montserrat 600 at 11 to 12px, uppercase; the material follows in Inter 12px grey and the price in 12px.
- The product name on its own page (`.p-name`) is 22px with a 3px black rule under it.
- Body is Inter 300 at 14px, line-height 1.55; articles 16px at 1.75 in a 680px column.
- Buttons are Montserrat 600 at 11px, uppercase, letter-spacing 0.06em; text links (`.tlink`) the same, underlined with a wide offset.
- The wordmark is live text: Montserrat 700, uppercase, letter-spacing 0.12em, 34px (24px on phones), with matching left padding. The footer repeats it at the same size, centred, in white.

## Layout

- Page width 1440px with a fluid gutter (16 to 80px). Sections have 56 to 104px of vertical padding (`--sec`).
- Plates are full-bleed and as tall as the screen under the header and the category row; they touch, with no seam between them. On phones they turn into wide pictures about four fifths as tall as they are wide, with a 17px title, a 10px category line and a smaller button.
- The collection grid runs nearly edge to edge: four tiles across on desktop, three on tablets, two on phones, 4px apart, 36px between rows, with one editorial picture spanning two columns.
- Page titles, section titles, the list head and the bag head are centred; paragraphs, product facts, forms and lists are left-aligned.
- Radius is 0 for buttons, fields, tiles, pictures, panels and the bag count. Only the floating filter pills on the map, the theme switch and the look dots are round.

## Elevation & Depth

- Flat. No shadows on cards, no gradients in the chrome, no glass. The map pills carry a small shadow because they float over the map.
- The only overlay is a soft plate scrim: a light black gradient rising from the bottom of each photograph and a faint text shadow, so the white caption reads on bright pictures.
- Hairlines mark structure: under the category row, around the sticky filter bar, between bag lines, accordions, locator entries and timeline rows. A 3px black line marks the current category, the chosen tab and the product name.
- A client care strip on white (three columns with underlined fields) and a breadcrumb row sit above the black footer on every view.

## Signature elements

These make the style recognizable. Home uses the first three; every other view keeps the header, the strip and the footer and at least two more.

1. **Stacked campaign plates.** Photograph after photograph, each filling the screen, each with the same caption in its lower part, centred: a small tracked category line, a semibold uppercase name, and one white rectangle button (or a white-outlined one). A high-key, mostly white photograph takes a black caption and a black button instead (`.plate.light`). A plate can hold a muted, looping film instead of a still (see below).
2. **The bold centred wordmark and the category row.** A white bar with the wordmark in the middle and four line icons at the right (search, theme, saved, bag); under it a centred row of small capital links with "The house" set apart at the right and a 3px underline on the current one. The row scrolls away; the bar stays. A white mega menu (a picture and four columns) opens under it.
3. **Semibold wide capitals over light grey text.** Every title, label and button in one geometric face at small sizes; all reading text light and grey.
4. **Black and white, sharp rectangles.** Black buttons on the page, white on photographs, black-outlined secondary buttons, underlined text links, square option buttons, a square black bag count.
5. **Pale tiles with a save star.** Products centred on a pale grey ground, the name in small capitals with an outline star beside it, then the material in grey and the price.
6. **Fixed helpers.** A black category switch fixed at the foot of the collection, a booking bar at the foot of fashion product pages, a summary bar that drops under the header on fragrance pages once "Add to bag" scrolls away, and "See the looks" on the presentation. The category switch and the booking bar fade in once the page has moved, so the first screen stays clear.

## Components

- **Notice:** `.notice` with one sentence and a close button, shown only on the fragrance landing and fragrance product pages (`data-beauty` on the root); once closed it stays closed (`elvane-notice`).
- **Header:** sticky white bar (`.site-header`, `.bar`): the wordmark, then search, `#theme-toggle`, saved and the bag with `#bag-count`. On narrow screens `#menu-open` and the search move to the left and the wordmark shrinks to 18px. A hairline appears once the page scrolls. On the collection and the presentation the header is transparent over the opening picture (`data-over="light"` or `"dark"` on the root) and turns solid once the picture has scrolled past.
- **Category row:** `nav.nav` after the header, not sticky. `#mega-open` opens `#mega`; the links take `aria-current`. `fitNav()` adds `.compact` to the root when the row does not fit or under 900px; the row then hides and the menu button appears.
- **Mega menu:** `#mega` with a portrait picture and two bold links under it, then four columns with small capital headings and light links with grey notes; a close button at the top right. Closes on Escape, the close button, a click outside and any link.
- **Menu (narrow):** `<dialog class="menu">`, a drawer of about 86% of the width sliding from the left: a close button at the top right, one 44px row per link in small capitals with a chevron and no rules, a grey label before the house links, and a grey block at the foot with saved pieces, find a boutique, client care and the black theme switch, each with its icon on the right.
- **Plate:** `.plate` with `.plate-media` (an `<img>` or `<video>`), and `.plate-copy` with `.kicker`, `.display` and `.btn-plate` or `.btn-ghost`. Use `--pos` to move the crop focus.
- **Category landing:** `.split` (picture half, text half with an outlined button), a rail of white cards (`.rec`: the object on white, name and price centred, a small outlined "Add to bag"), `.feature` blocks alternating text and a contained cut-out, `.families` (cut-outs with a label under each), `.duo` (two landscape pictures with a centred title, a sentence and a text link), and `.visit`.
- **Visit block:** `.visit`: a title, a sentence, a black "Book an appointment" button and a "Find a boutique" text link beside an original drawing of a building in loose pen lines and perspective (`#i-house`).
- **Collection:** `.list-hero` (picture only, full screen under the transparent header), `.list-head` (kicker, H1, one line, centred), `.subbar` sticky under the header (Filters on the left, the category in the middle, the count on the right), `#filters` (chips, search, sort) opened by the Filters button, `#grid` of tiles with `#edit-tile`, `#see-more`, the empty state, and `.catbar`.
- **Product tile:** `li.tile[data-id][data-cat][data-price]` with `a.tile-media` (pale ground, the object contained, optional `.tag` "New") and `.tile-row` (an `a.tile-text` with name, material and price, and a `.star` toggle).
- **Rail:** `.rail` of cloned tiles with scroll snapping and two square arrow buttons (`[data-rail]`) at the right of a centred heading.
- **Product page:** `.pdp` with a large contained picture and square thumbnails on the left; on the right: a grey kicker, `.p-name` over a 3px rule, the material, an underlined "More details", the reference, the price over a hairline, "N sizes available", square option buttons, a full-width black "Add to bag", a status line, grey delivery notes, an atelier text link, and "The perfect match" between two rules with two small tiles. Under it, "Product information" accordions with a chevron, "Suggestions" with a rail, and `#pbar`, the summary bar. Ready-to-wear, jewellery and accessories use the centred variant (`.pdp.centre`): the piece alone on a full-width pale band, then a centred group (season, a 28 to 40px name, material, "More details", price, options, the black button), two large pictures side by side, and `#pbook`, a black "Book an appointment" button with two square icon buttons fixed at the foot of the screen; fragrance keeps the two columns and the summary bar.
- **Bag:** a centred head; lines with a small tile picture, name, option, a square quantity stepper and "Remove"; a grey summary with a black checkout button. Empty: a red notice and bold category links with a chevron.
- **Appointments:** a centred H1, `.appts` (three portrait pictures, each with a black label button over its lower part), a centred note, `.steps` under black rules, and the form.
- **Presentation:** `.dark-zone` view: the header turns transparent with a white wordmark and icons (`data-over` on the root; the notice and the category row hide, the bar turns black once you scroll), `.show-hero` fills the screen with a dark photograph and holds `.show-intro` in its lower part (kicker, title, a sentence, a white-outlined button with a play mark), `.looks` (one look at a time, arrows and dots), the article, `.float-cta`.
- **Locator:** `.locator` with `.loc-panel` (a small H1, a boxed search with a locate button, a count, `li.loc` entries with name, departments, a status dot and a chevron, opening to the address and hours) and `.map` (an original SVG street map, round pills, `.pin` buttons).
- **FAQ:** `.faq`: the H1 on the left; on the right an H2, topic chips with a 3px underline and `.tabpanel` sections of accordions.
- **Forms:** square 1px fields, labels in small capitals above, time slots as square radio buttons, errors floating under the field in small red text; one black submit; a success panel framed by a black line that repeats the details. In the client care strip, fields are underlined only and submit with "OK".
- **Footer:** `.care` strip (client care text, a boutique finder field, the letters signup), `.crumbs`, then the black `.site-footer`: the wordmark centred, four columns of small links, and a base row with the "Black theme" switch, the location and the copyright.

## Plates with film

The plate is also the slot for a campaign film. Replace the `<img class="plate-media">` with `<video class="plate-media" muted loop playsinline autoplay poster="images/…">` and add a small square pause button inside `.plate-copy` (a visible control is required for anything that moves for more than five seconds). With `prefers-reduced-motion`, do not autoplay; show the poster and a play button. In a single-file delivery keep stills unless the user supplies a short, compressed film, because the film is embedded into the page.

## Do's and Don'ts

- Do let the photographs do the work: one subject, filling the frame, a quiet area where the caption sits. Don't put two buttons, a paragraph or a price on a plate.
- Do keep every plate's caption identical in structure. Don't move captions around for variety.
- Do keep titles small and semibold. Don't set captions larger than about 32px or in a light weight.
- Do keep the chrome black, white and grey. Don't add an accent colour, coloured badges, sale reds or gradients behind text.
- Do use sharp rectangles for buttons, fields, tiles and pictures. Don't round them; keep round shapes for the floating map pills, switches and dots.
- Do keep product copy factual: material, size, reference, price. Show ratings only when the user has real reviews, and never stock counters or urgency labels.
- Don't use emoji, icon fonts, monograms built from interlocking letters, carousels that advance on their own, parallax, or text in the photographs.

## Voice

Short, declarative and exact, like a label sewn into a coat. Name things (the long coat, eau de parfum, 18k recycled gold), say how they are made and how to care for them, and stop. Buttons are verbs, sometimes with an object: "Discover", "Book an appointment", "Add to bag", "See more", "Shop now". No superlatives, no exclamation marks, no hype ("iconic", "timeless", "luxury", "must-have", "curated").
