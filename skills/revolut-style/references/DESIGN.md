---
# Values below are generated from references/tokens (W3C DTCG 2025.10): edit the tokens, then run the generator. name and description are written by hand.
version: alpha
name: "Tidepass"
description: "Full-bleed photographs with a large white headline and a glass phone frame floating over them, alternating with pure black, white and pale grey bands, each carrying one centred idea, a pill button and a row of pill tabs that swap the picture, the card or the phone above them, and every page ends on a charcoal footer that offers the plans again."
colors:
  primary: "{colors.light.accent}"
  on-primary: "{colors.light.accent-text}"
  surface: "{colors.light.surface}"
  on-surface: "{colors.light.text}"
  palette:
    blue-800: "oklch(80% 0.12 215)"
    indigo-160: "oklch(16% 0.03 266)"
    indigo-220-a18: "oklch(22% 0.03 255 / 0.18)"
    indigo-290: "oklch(29% 0.06 252)"
    indigo-320: "oklch(32% 0.02 265)"
    indigo-360: "oklch(36% 0.07 247)"
    indigo-460-a90: "oklch(46% 0.08 245 / 0.9)"
    indigo-520: "oklch(52% 0.06 250)"
    indigo-520-2: "oklch(52% 0.21 266)"
    indigo-600: "oklch(60% 0.19 262)"
    indigo-740: "oklch(74% 0.14 262)"
    neutral-0-a0: "oklch(0% 0 0 / 0)"
    neutral-0-a5: "oklch(0% 0 0 / 0.05)"
    neutral-0-a10: "oklch(0% 0 0 / 0.1)"
    neutral-0-a12: "oklch(0% 0 0 / 0.12)"
    neutral-0-a20: "oklch(0% 0 0 / 0.2)"
    neutral-0-a25: "oklch(0% 0 0 / 0.25)"
    neutral-0-a30: "oklch(0% 0 0 / 0.3)"
    neutral-0-a34: "oklch(0% 0 0 / 0.34)"
    neutral-0-a50: "oklch(0% 0 0 / 0.5)"
    neutral-0-a60: "oklch(0% 0 0 / 0.6)"
    neutral-80: "oklch(8% 0 0)"
    neutral-85: "oklch(8.5% 0.003 265)"
    neutral-120: "oklch(12% 0 0)"
    neutral-130: "oklch(13% 0.01 265)"
    neutral-145: "oklch(14.5% 0.004 265)"
    neutral-150: "oklch(15% 0 0)"
    neutral-165: "oklch(16.5% 0.006 265)"
    neutral-170: "oklch(17% 0.004 265)"
    neutral-180-a88: "oklch(18% 0.004 265 / 0.88)"
    neutral-200: "oklch(20% 0.005 265)"
    neutral-205: "oklch(20.5% 0.005 265)"
    neutral-215: "oklch(21.5% 0.006 250)"
    neutral-225: "oklch(22.5% 0.006 265)"
    neutral-270: "oklch(27% 0.006 265)"
    neutral-280: "oklch(28% 0.004 265)"
    neutral-310: "oklch(31% 0.008 265)"
    neutral-320: "oklch(32% 0.008 265)"
    neutral-340: "oklch(34% 0 0)"
    neutral-460: "oklch(46% 0.012 265)"
    neutral-560: "oklch(56% 0.006 265)"
    neutral-730: "oklch(73% 0.01 265)"
    neutral-880: "oklch(88% 0 0)"
    neutral-880-2: "oklch(88% 0.004 265)"
    neutral-880-3: "oklch(88% 0.005 265)"
    neutral-895: "oklch(89.5% 0.004 265)"
    neutral-915: "oklch(91.5% 0.004 265)"
    neutral-964: "oklch(96.4% 0.003 265)"
    neutral-975: "oklch(97.5% 0.002 265)"
    neutral-990: "oklch(99% 0 0)"
    neutral-1000: "oklch(100% 0 0)"
    neutral-1000-a14: "oklch(100% 0 0 / 0.14)"
    neutral-1000-a22: "oklch(100% 0 0 / 0.22)"
    neutral-1000-a62: "oklch(100% 0 0 / 0.62)"
    orange-520: "oklch(52% 0.2 25)"
    orange-720: "oklch(72% 0.16 40)"
    orange-740: "oklch(74% 0.16 25)"
    red-520: "oklch(52% 0.2 12)"
    violet-400: "oklch(40% 0.2 292)"
    yellow-900: "oklch(90% 0.09 75)"
  light:
    bg: "{colors.palette.neutral-1000}"
    surface: "{colors.palette.neutral-964}"
    surface-2: "{colors.palette.neutral-915}"
    mist: "{colors.palette.neutral-895}"
    text: "{colors.palette.neutral-165}"
    text-muted: "{colors.palette.neutral-460}"
    border: "{colors.palette.neutral-880-3}"
    accent: "{colors.palette.indigo-520-2}"
    accent-text: "{colors.palette.neutral-1000}"
    error: "{colors.palette.orange-520}"
    ink: "{colors.palette.neutral-85}"
    charcoal: "{colors.palette.neutral-215}"
  dark:
    bg: "{colors.palette.neutral-145}"
    surface: "{colors.palette.neutral-205}"
    surface-2: "{colors.palette.neutral-270}"
    mist: "{colors.palette.neutral-225}"
    text: "{colors.palette.neutral-975}"
    text-muted: "{colors.palette.neutral-730}"
    border: "{colors.palette.neutral-320}"
    accent: "{colors.palette.indigo-740}"
    accent-text: "{colors.palette.indigo-160}"
    error: "{colors.palette.orange-740}"
    ink: "{colors.palette.neutral-85}"
    charcoal: "{colors.palette.neutral-215}"
typography:
  display:
    fontFamily: "Host Grotesk"
    fontSize: 5.75rem
  h1:
    fontFamily: "Host Grotesk"
    fontSize: 3.75rem
  h2:
    fontFamily: "Host Grotesk"
    fontSize: 3.25rem
  h3:
    fontFamily: "Host Grotesk"
    fontSize: 1.5rem
  body:
    fontFamily: "Host Grotesk"
    fontSize: 1rem
  small:
    fontFamily: "Host Grotesk"
    fontSize: 0.875rem
rounded:
  card: 20px
  control: 12px
  media: 20px
  panel: 40px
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
  "10": 160px
---

## Overview

The look in one sentence: full-bleed photographs with a large white headline and a glass phone frame floating over them, alternating with pure black, white and pale grey bands, each carrying one centred idea, a pill button and a row of pill tabs that swap the picture, the card or the phone above them, and every page ends on a charcoal footer that offers the plans again.

## Colors

Every page color is a custom property on `:root` in `assets/template.html`, written as `light-dark(<light>, <dark>)`. The theme is the `color-scheme`: `:root` follows the system, `[data-theme="light"]` and `[data-theme="dark"]` pin it, and photo scenes (`.scene`), ink bands (`.dark`), the footer, the menu and the phone dock force dark inside themselves, so their pills and tabs turn white automatically. The same values are in `references/tokens/`.

<!-- generated:colors:start -->
| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--bg` | `oklch(100% 0 0)` | `oklch(14.5% 0.004 265)` | the page, white bands, inputs |
| `--surface` | `oklch(96.4% 0.003 265)` | `oklch(20.5% 0.005 265)` | cards, plan cards, tiles, comparison columns / switch tracks, bars, quiet fills |
| `--surface-2` | `oklch(91.5% 0.004 265)` | `oklch(27% 0.006 265)` | cards, plan cards, tiles, comparison columns / switch tracks, bars, quiet fills |
| `--mist` | `oklch(89.5% 0.004 265)` | `oklch(22.5% 0.006 265)` | the grey band, one per page at most |
| `--text` | `oklch(16.5% 0.006 265)` | `oklch(97.5% 0.002 265)` | headlines, body and solid pills / meta lines, captions, muted eyebrows |
| `--text-muted` | `oklch(46% 0.012 265)` | `oklch(73% 0.01 265)` | headlines, body and solid pills / meta lines, captions, muted eyebrows |
| `--border` | `oklch(88% 0.005 265)` | `oklch(32% 0.008 265)` | rules between rows, input borders, outline chips |
| `--accent` | `oklch(52% 0.21 266)` | `oklch(74% 0.14 262)` | switches that are on, progress bars, focus rings, success marks, one highlighted phrase in a headline, the pale wash behind a giant figure. Never a solid band. |
| `--accent-text` | `oklch(100% 0 0)` | `oklch(16% 0.03 266)` | switches that are on, progress bars, focus rings, success marks, one highlighted phrase in a headline, the pale wash behind a giant figure. Never a solid band. |
| `--error` | `oklch(52% 0.2 25)` | `oklch(74% 0.16 25)` | form errors |
| `--ink` | `oklch(8.5% 0.003 265)` | `oklch(8.5% 0.003 265)` | ink bands, behind photographs, the plan cards in the footer; identical in both themes |
| `--charcoal` | `oklch(21.5% 0.006 250)` | `oklch(21.5% 0.006 250)` | the footer and the figure tiles on ink bands; identical in both themes |
<!-- generated:colors:end -->

The palette is monochrome on purpose: black, white, charcoal, two greys and photography. Color comes from the pictures and from the member card. The accent is a signal, used in small amounts.

## Typography

- **Host Grotesk** (variable, 300 to 800) for everything. A neutral grotesque with open apertures; there is no second family.
- Headlines are large, medium weight and only slightly tightened. Size carries the hierarchy, not weight:
  - display (`.display`, the home hero only) 48 to 92px, **weight 500**, letter-spacing -0.024em, line-height 1;
  - H1 (`.h1`, every other view) 40 to 60px at 500, -0.02em, line-height 1;
  - H2 (`.h2`, bands, including ink bands) 34 to 52px at 500, -0.012em;
  - H3 and card titles 24px at 500, -0.01em, line-height 1.17;
  - the article title (`.post-title`) is small and firm: 26 to 32px at 600.
- Giant figures (`.mega`) run to 160px at 500 for one number per page, with a small "Up to" line above. Figures in frames and phones (`.fig`, `.scr-fig`) are 500 to 600 with tight tracking.
- Body 16px at 400, line-height 1.45; leads 18px with line-height 1.35, at most three lines under a headline. Card text and meta lines in the muted color.
- **Eyebrows** (`.eyebrow`): a short sentence-case label above an inner-page H1 (18px, 400, in the text color: "Plans", "How it works", "About Tidepass"), or a muted 16px line above a centred H2 ("On Unlimited"). Never uppercase, never tracked out, never on the home hero.
- Pills and tabs 15 to 16px at 500. Sentence case everywhere.

## Layout

- Content sits in a 1040px page (`.wrap`) with 16 to 48px gutters; header, comparison and footer share it. Bands are full bleed and generous: 80 to 160px above and below (`--sec`).
- One idea per band. A band is either centred (headline, an optional small solid pill right under it, then a mockup or cards) or split (copy on one side, a phone, a card fan or a photograph on the other). Alternate the surfaces: photo, white, ink, photo, grey, white, charcoal footer.
- The home hero is a full-viewport photograph (760 to 960px tall on desktop). The display headline spans the top; the lead and a dark pill sit on the left; the glass frame stands in the middle column and runs off the bottom edge.
- Inner pages open in one of two ways: a split hero on ink or white (eyebrow, H1, lead, one pill on the left; the product, a card fan or a phone on the right, `.phero`), or a photograph with the copy low on the left (`.photo-hero`) for lists and the company page. Articles open on a rounded picture with a small title below.
- Radius: pills, tabs, chips and switches fully round; inputs 12px; cards, tiles, plan cards, comparison columns and photographs in cards 20px; role rows 12px; the glass frame and form cards 40px; the phone 50px outside and 40px inside; the member card 26px.
- Spacing steps: 4, 8, 12, 16, 24, 32, 48, 64, 96, 160px.
- On phones, centred bands align left (headline, lead and pill), while tabs and mockups stay centred.

## Elevation & Depth

- Flat. Cards on white are pale grey with no border and no shadow; cards on ink are charcoal; the footer's plan cards are black on charcoal.
- Mockups float: the member card and the phone get `--shadow-pop`, a long soft shadow. Nothing else does.
- The glass frame is a 2px white outline at 62 percent opacity over a faint dark tint and a 6px backdrop blur. It never gets a shadow.
- Photographs sit under a gradient (`.scene::before`): darker at the top for the header and headline, clear in the middle, darker at the bottom for tabs and low copy.
- The header is transparent with white text over photo and ink heroes (`[data-over]` views), then turns into the page color with a hairline once the page scrolls.
- One band per page may carry a pale accent wash (`.band-glow`, white into a hint of blue) behind a giant figure.

## Signature elements

Keep at least four of these on the home page, and the footer on every page.

1. **The photo scene** (`.scene` with `.bgimg`). A full-bleed photograph with the headline in white straight on it. No rounded corners, no inset, no card around it.
2. **The glass frame** (`.frame`). A tall rounded outline the size of a phone screen, laid over the photograph, showing one label, one big figure (`.fig`) and one white pill (`.chip-w`), with round action buttons (`.acts`) or a white strip of two assurances (`.strip`) at the bottom.
3. **Pill tabs that swap the scene** (`.tabs[data-tabs]`, `.tab[aria-pressed]`). White filled for the chosen one, outlined for the others, under the thing they change. On the home page they swap the background photograph and the numbers in the frame together, or the card for the phone.
4. **Ink showcase bands** (`.band-ink.dark.showcase`). A charcoal glow rising from the bottom of a black band, an H2 centred, one lead, one white pill, then the product at 60 to 70 percent of the content width (a fan of cards or a phone) running off the band's bottom edge, with the pill tabs laid over its lower part. No empty black above or below; on inner pages, the split hero with a card fan.
5. **Card and phone mockups** (`.pass`, `.fan`, `.phone`). A member card with a gradient, wave lines, the brand, a tier pill, a name and a tap symbol, in four finishes including a brushed-metal one; a fan of three cards in different finishes; a phone with a status time, an island and a real screen of the product.
6. **The charcoal footer** (`.site-footer`). "Choose your pass" over three black plan cards with an arrow, then link columns, the wordmark bar, legal links and honest fine print. The same on every page, in both themes.
7. **Plans at a glance** (`.compare`). One pale grey column per plan with the name, the price and a black pill on top, grouped rows with a small icon, and plain ticks.
8. **Pills.** Solid in the text color on light bands (black), solid white on photographs and ink, outline in the current color for the second action; a dark pill (`.btn-ink`) on a bright photograph.

## Components

- **Header** (`.site-header`): sticky, 72px (64px on phones): the wordmark as live text at 650, five links, then the theme toggle, a "Help" text link and one solid pill. Below 1080px the links move into `#menu`, a full-screen overlay in a deep blue wash: a "Discover" link, then groups as rows with a down arrow that open into their links (`details.menu-group`), and two pills centred at the bottom; add a row of pills at the top only when the site has separate audiences; below 560px the header pill moves into the menu too.
- **Eyebrow** (`.eyebrow`, `.eyebrow.muted`): see Typography.
- **Glass frame** (`.frame`): `.lab`, `.fig`, `.chip-w`, optional `.acts` (the first action is white), optional `.strip`. Inside a scene with tabs, wrap the contents in `.stack` and give each state a `.body[data-pane]`.
- **Pill tabs** (`.tabs`, `.tab`, `.tab-sm`): `data-tabs="<id>"` on the group and `data-show="<value>"` on each tab; every element with `data-pane="<value>"` inside `#<id>` gets `.is-on` when chosen. Panes in a `.stack` cross-fade; `.bgimg` panes fade. The same buttons with `data-chip` filter lists.
- **Member card** (`.pass`, `data-tone="tide|coral|night|metal"`): gradient from `--a` to `--b` with a `--c` glow in the top corner and the `#waves` symbol. `metal` adds fine vertical brushing and dark type. Add tones by setting the three variables.
- **Phone** (`.phone` > `.screen`): `.time`, `.scr-lab`, `.scr-fig`, `.rows` (a `.dot` icon, two lines, an `.end` value), `.switch[role=switch]`, and one `.scr-btn` pinned to the bottom. The screen follows the page theme.
- **Tiles** (`.tiles`, `.tile`, `.tile-ui`): three grey cards, each with a small piece of product UI on the page color or a numbered `.dot`, an H3 and one sentence.
- **Plans** (`.plans`, `.plan`, `.plan-art`, `.plan-body`): three grey cards of equal weight, each with the member card in that plan's finish on a pale gradient, the name, the price, one sentence and a small solid pill. No inverted card, no badge, no tick lists: the comparison carries the detail. Prices that change with the billing tabs are `.stack-inline` with a `data-pane` per period.
- **Comparison** (`.cmp-wrap` > `.compare`): plan columns as grey panels (separate borders with an 8px gap), a header cell per plan with the name, price and pill, `tbody` groups opened by a muted `.grp` row, icons in the row labels, and ticks in the text color. It scrolls sideways inside its wrapper on phones.
- **Giant figure** (`.band-glow`, `.mega`): a muted eyebrow, an H2 with one `.hl` phrase in the accent, then the figure with a small line above it and a muted footnote.
- **Session row** (`.session`): a date tile, title and meta with icons, a places-left bar (`.left .bar i` with `--w`), and a solid pill that fills the booking form.
- **Journal card** (`.post-card` > `.ph` + `.pc-body`): a grey card with the photograph flush at the top, a muted topic, a 24px title and the reading time. The first two cards are wide, the rest three to a row.
- **Help topics** (`.topics`): three grey cards with a title, three muted lines and a "See answers" link to the group. Questions (`details.qa`) sit on hairlines with a solid round plus that turns into a cross.
- **Figure tiles** (`.kpis`): four charcoal tiles on an ink band, each with an icon, a figure and a muted line.
- **Role rows** (`.roles a`): grey rows with 12px corners, the title, a meta line with a pin and an arrow; the whole row is the link.
- **Forms** (`.form-card`): labels above 52px inputs with 12px corners, radio pills (`.opt`), a checkbox line, a stepper, one solid pill to send, errors floating under each field in reserved space, and a centred success state with an accent tick.
- **Trust row** (`.trust-row` > `.trust`): under the home hero, three or four short lines with a line icon each, 14px at 500, centred; two columns on phones.
- **Article picture** (`.post-fig`): wider than the text (up to 1250px), square corners, the title and body in a 768px column below.
- **Bare 404**: the script adds `.bare`, which leaves only the wordmark in the header and drops the footer's plan cards.
- **Phone dock** (`.dock`): below 720px, a dark translucent bar fixed to the bottom of the plans view with one white pill.
- **Footer** (`.site-footer`): see Signature elements.

## Do's and Don'ts

- Do let one photograph fill the screen and put the headline straight on it. Don't box photographs in cards on the home page.
- Do keep headlines at weight 500 (600 for the article title), large but not oversized: the display size belongs to the home hero alone. Don't bold them to 700 or set them in uppercase.
- Do label inner pages with a short sentence-case eyebrow. Don't use uppercase or letter-spaced labels.
- Do show the product as numbers in a frame, a card or a phone screen. Don't use stock icons in circles as the main visual.
- Do keep the bands black, white, grey, charcoal and photographic. Don't paint a band in a solid accent or use gradients behind body text.
- Do use pill tabs to change something visible. Don't use them as decoration or navigation.
- Do keep every figure in the frames and mockups real or clearly a sample the owner will replace.
- Don't use logos of banks, payment networks, app stores, social networks or card schemes, and don't draw card numbers, chips or expiry dates on the member card.

## Voice

Confident, short and plain. Headlines are two to six words that name the benefit ("One pass. Every door.", "Pick a colour. Tap in."). Leads are one or two sentences in the second person with one concrete detail. Fine print is honest and small, but present: prices include tax, what changes, what is not included. No exclamation marks, no superlatives, no promises about money, health or results.
