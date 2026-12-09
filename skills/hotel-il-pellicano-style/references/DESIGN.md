---
# Values below are generated from references/tokens (W3C DTCG 2025.10): edit the tokens, then run the generator. name and description are written by hand.
version: alpha
name: "Mezzombra"
description: "A pale blush page that reads like an album kept from one long summer."
colors:
  primary: "{colors.light.accent}"
  on-primary: "{colors.light.accent-text}"
  surface: "{colors.light.surface}"
  on-surface: "{colors.light.text}"
  palette:
    amber-400: "oklch(40% 0.03 60)"
    neutral-100-a45: "oklch(10% 0.01 40 / 0.45)"
    neutral-150-a78: "oklch(15% 0.01 30 / 0.78)"
    neutral-200-a6: "oklch(20% 0.01 40 / 0.06)"
    neutral-200-a14: "oklch(20% 0.01 40 / 0.14)"
    neutral-200-a20: "oklch(20% 0.01 40 / 0.2)"
    neutral-200-a32: "oklch(20% 0.01 40 / 0.32)"
    neutral-200-a45: "oklch(20% 0.01 40 / 0.45)"
    neutral-200-a50: "oklch(20% 0.01 40 / 0.5)"
    neutral-200-a55: "oklch(20% 0.01 40 / 0.55)"
    neutral-300: "oklch(30% 0.01 40)"
    neutral-300-2: "oklch(30% 0.01 60)"
    neutral-300-a55: "oklch(30% 0.01 60 / 0.55)"
    neutral-400: "oklch(40% 0.006 60)"
    neutral-450: "oklch(45% 0.006 60)"
    neutral-450-a55: "oklch(45% 0.006 60 / 0.55)"
    neutral-500: "oklch(50% 0.006 60)"
    neutral-520: "oklch(52% 0.006 60)"
    neutral-740: "oklch(74% 0.016 60)"
    neutral-820: "oklch(82% 0.016 70)"
    neutral-820-a40: "oklch(82% 0.016 70 / 0.4)"
    neutral-840: "oklch(84% 0.016 70)"
    neutral-890: "oklch(89% 0.016 70)"
    neutral-900: "oklch(90% 0.014 80)"
    neutral-993: "oklch(99.3% 0.008 95)"
    orange-180-a40: "oklch(18% 0.02 40 / 0.4)"
    orange-200-a14: "oklch(20% 0.02 20 / 0.14)"
    orange-200-a18: "oklch(20% 0.02 20 / 0.18)"
    orange-200-a20: "oklch(20% 0.02 20 / 0.2)"
    orange-210: "oklch(21% 0.03 20)"
    orange-235: "oklch(23.5% 0.03 20)"
    orange-250-a12: "oklch(25% 0.02 30 / 0.12)"
    orange-260: "oklch(26% 0.022 40)"
    orange-280: "oklch(28% 0.028 22)"
    orange-400: "oklch(40% 0.04 22)"
    orange-420: "oklch(42% 0.155 24)"
    orange-730: "oklch(73% 0.125 22)"
    orange-800: "oklch(80% 0.11 22)"
    orange-840-a60: "oklch(84% 0.03 22 / 0.6)"
    orange-930: "oklch(93% 0.021 22)"
    yellow-630: "oklch(63% 0.115 82)"
    yellow-845: "oklch(84.5% 0.155 90)"
    yellow-966: "oklch(96.6% 0.02 88)"
  light:
    bg: "{colors.palette.orange-930}"
    surface: "{colors.palette.neutral-993}"
    cream: "{colors.palette.yellow-966}"
    text: "{colors.palette.neutral-450}"
    text-muted: "{colors.palette.neutral-500}"
    border: "{colors.palette.neutral-450}"
    hair: "{colors.palette.neutral-450-a55}"
    accent: "{colors.palette.orange-420}"
    accent-text: "{colors.palette.neutral-993}"
    solid: "{colors.palette.neutral-450}"
    stripe: "{colors.palette.yellow-845}"
    stripe-2: "{colors.palette.yellow-966}"
    frame: "{colors.palette.neutral-993}"
    veil: "{colors.palette.neutral-200-a32}"
    focus: "{colors.palette.orange-420}"
    on-photo: "{colors.palette.neutral-993}"
  dark:
    bg: "{colors.palette.orange-235}"
    surface: "{colors.palette.orange-280}"
    cream: "{colors.palette.orange-260}"
    text: "{colors.palette.neutral-890}"
    text-muted: "{colors.palette.neutral-740}"
    border: "{colors.palette.neutral-820}"
    hair: "{colors.palette.neutral-820-a40}"
    accent: "{colors.palette.orange-730}"
    accent-text: "{colors.palette.orange-210}"
    solid: "{colors.palette.neutral-840}"
    stripe: "{colors.palette.yellow-630}"
    stripe-2: "{colors.palette.orange-260}"
    frame: "{colors.palette.neutral-900}"
    veil: "{colors.palette.neutral-100-a45}"
    focus: "{colors.palette.orange-800}"
    on-photo: "{colors.palette.neutral-993}"
typography:
  display:
    fontFamily: "La Belle Aurore"
    fontSize: 3.75rem
  h1:
    fontFamily: "La Belle Aurore"
    fontSize: 3.75rem
  h2:
    fontFamily: "La Belle Aurore"
    fontSize: 2rem
  h3:
    fontFamily: "La Belle Aurore"
    fontSize: 1rem
  body:
    fontFamily: "Courier Prime"
    fontSize: 1rem
  small:
    fontFamily: "Courier Prime"
    fontSize: 0.8125rem
rounded:
  card: 0px
  control: 0px
  media: 0px
  pill: 5px
spacing:
  "1": 6px
  "2": 14px
  "3": 22px
  "4": 36px
  "5": 64px
  "6": 112px
---

## Overview

A pale blush page that reads like an album kept from one long summer. Photographs sit in thin white borders like prints back from the lab, scattered in two columns that never quite line up, and the voice is written twice: by hand, in a loose pen script, for what you would say out loud, and on a typewriter for everything you read, choose or press. One scalloped wine-red seal and one red Book button carry the brand; the rest is grey type, hairlines and sunlight. The design is unhurried and personal rather than grand, and it suits seaside and country hotels, guesthouses, beach clubs and family-run places whose charm is in their details and their history.

## Colors

All colours are OKLCH custom properties on `:root` (blush) and `[data-theme="dark"]` (night). Components only use the tokens.

<!-- generated:colors:start -->
| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--bg` | `oklch(93% 0.021 22)` | `oklch(23.5% 0.03 20)` | the canvas: header, introductions, collage, booking page |
| `--surface` | `oklch(99.3% 0.008 95)` | `oklch(28% 0.028 22)` | white bands, the drawer, the tab, sheets and forms |
| `--cream` | `oklch(96.6% 0.02 88)` | `oklch(26% 0.022 40)` | the letters band above the footer |
| `--text` | `oklch(45% 0.006 60)` | `oklch(89% 0.016 70)` | typewriter grey: every word you read |
| `--text-muted` | `oklch(50% 0.006 60)` | `oklch(74% 0.016 60)` | meta lines, counts, small print |
| `--border` | `oklch(45% 0.006 60)` | `oklch(82% 0.016 70)` | outlined buttons and fields; hairlines under list rows |
| `--hair` | `oklch(45% 0.006 60 / 0.55)` | `oklch(82% 0.016 70 / 0.4)` | outlined buttons and fields; hairlines under list rows |
| `--accent` | `oklch(42% 0.155 24)` | `oklch(73% 0.125 22)` | wine red: wordmark, seal, Book, script headings, chosen filter |
| `--solid` | `oklch(45% 0.006 60)` | `oklch(84% 0.016 70)` | the one solid grey button in the letters band |
| `--stripe` | `oklch(84.5% 0.155 90)` | `oklch(63% 0.115 82)` | the footer stripes only |
| `--stripe-2` | `oklch(96.6% 0.02 88)` | `oklch(26% 0.022 40)` | the footer stripes only |
| `--frame` | `oklch(99.3% 0.008 95)` | `oklch(90% 0.014 80)` | the white border of every print, in both themes |
<!-- generated:colors:end -->

Night is a late wine-brown evening, not black: prints keep pale borders, the red lightens to a rose that still reads as the seal.

## Typography

- **Pen script** (`--script`, La Belle Aurore 400): hero titles (`--fs-hero`, 40–60px), section headings and introductions (`--fs-script`, 26–32px, line-height 1.25), the drawer's thank-you lines and every success message. Sentence case, never capitals, never bold, never under 22px.
- **Typewriter** (`--type`, Courier Prime 400 and 700): everything else. Body 16px with line-height 1.45; labels, filters, tabs, buttons and breadcrumbs in capitals; card names in bold capitals (`.name`); small print 13px.
- **Footer and letters band** use a plain high-contrast serif from the system (`--serif`) in spaced capitals, quieter than the typewriter.
- No third family. The wordmark is drawn as SVG paths from a condensed open font with wide tracking; it is never typed.

## Layout

- One centred column, `--col` = 935px, on every page. Text blocks narrower (`.narrow`, about 62ch). Bands span the full width.
- Section rhythm `--sec` (64–112px). Gaps `--gap` (28–50px). Collage rows 64px apart.
- The collage: pairs of prints in a 1.77 : 1 grid; the next pair flips to 1 : 1.77; the narrow print is portrait (3 : 4.15), the wide one landscape (3 : 2); one of each pair starts lower (`.lift`). Cards follow the same rule: two columns, the right one starts lower.
- The header is 80px high (58px on phones), one row at every width; it never wraps. The wordmark is about 205px wide at full width; the white tab below it is about 150 × 93px with a 66px seal.
- Phones: one column, collage pairs stack, heroes shrink to a 210px band (250px on home), the Book button becomes a red bar fixed to the bottom and the shop tab a small white square above it.

## Elevation & Depth

- Flat surfaces only. Blush canvas, white bands, cream letters band, striped footer.
- Prints (`.print`): 6px white frame and a 1px, very soft shadow. Full-screen heroes have no frame.
- The drawer, the dates note and the news card are the only floating surfaces; they carry one soft shadow.
- Corners are square everywhere except the Book button (5px), the tab (18px bottom corners), the round hero arrows and the round follow icons.
- One film-grain layer (`body::after`, SVG noise in `overlay` blend) lies over the whole page; the photographs carry no grain of their own.

## Signature elements

1. **The seal** (`#stamp`): a filled wine-red rosette with a scalloped edge (no rings) and a parasol over two waves drawn in the light ink, pinned across the seam between two bands (`.seam .stamp-lg`), rotated a few degrees. It also lives in the tab, the drawer and the booking page.
2. **The white tab** (`.tab`): hangs under the header at the right edge, square on top and rounded below, carrying the seal; it links to the shop.
3. **Prints**: every photograph that is not a hero is mounted in a thin white border, scattered in two staggered columns; the gallery uses three staggered columns of large prints, many in black and white (`.bw`).
4. **Two hands**: pen script for what is said, typewriter for what is read and pressed.
5. **The awning footer**: wide vertical stripes of yellow and cream behind the small wordmark, a tagline in spaced capitals, a rule-bounded row of links and the address.
6. **The news card** (`#postcard`): on the home page, a small white card in the corner with a print, a typed kicker, the name in bold typewriter capitals and one link, closable and remembered.

## Components

- **Header** `.top`: burger and "Opening dates" left, wordmark centre, languages, theme and the red `.btn-book` right; the dates note `.dates-pop` drops below.
- **Drawer** `dialog.drawer`: white panel from the left, the seal, languages, large typewriter links, a small "also" list.
- **Hero** `.hero` (home: photograph only) and `.hero.titled` (inner pages: veil, breadcrumbs `.crumbs`, script `h1`).
- **Collage** `.collage > .pair(.flip) > figure.wide|.tall(.lift)`: print plus `.cap` with a bold name, a line and `.btns`.
- **Cards** `ul.cards > li`: print, `.name`, one line, `.meta`, outlined buttons.
- **Buttons** `.btn` square outline, typewriter bold capitals, 50px high; `.btn.solid` grey; `.btn.red` only for the booking request.
- **Filters** `.filters` (aria-pressed words with a red underline, a count, an empty note), **tabs** `.tabs` (tablist, arrow keys), **chips** `.chips` (gift amounts).
- **Hairline lists** `.hairs` with `.row` (name and price or time).
- **Forms** `.form` boxed fields, typewriter labels, `.err` tags floating under the field, a `.success` panel with a script line.
- **Letters band** `.letters` and **footer** `.stripes`.
- **Booking** `.book-grid`: `.sheet` with `.cal-top`, two `.month` grids and a legend; `.sheet.choices` with dates, room, guests, name, email, code and the summary.

## Do's and Don'ts

### Do

- Keep the canvas blush and the bands white; let photographs bring the colour.
- Give every print its white border, and keep the collage staggered.
- Write headings by hand and keep them short; let the typewriter do the explaining.
- Use the red only for the wordmark, the seal, Book, script headings and the chosen filter or tab.
- Keep the footer stripes wide and the footer text small.

### Don't

- Don't use the script for buttons, labels, prices, forms or long paragraphs.
- Don't round the buttons, add gradients or drop heavy shadows.
- Don't add a second accent colour or coloured section backgrounds beyond blush, white and cream.
- Don't put photographs edge to edge in grids; they are prints on a page, with air around them.
- Don't use an animal or a borrowed emblem for the seal; make the seal from the brand's own story.

## Voice

Warm, unhurried and specific, like a note left on a pillow. Short sentences, real details (the hour the bar opens, the name of the boat, the year the pines were planted), a little humour, no superlatives. Script lines are said out loud ("Long days, made slowly", "See you at the cove"); typewriter lines inform ("Open daily 10.00 to 19.00"). Use local words sparingly and only where the place really uses them.
