---
# Values below are generated from references/tokens (W3C DTCG 2025.10): edit the tokens, then run the generator. name and description are written by hand.
version: alpha
name: "Centre Varlune"
description: "A public programme printed in one narrow typeface."
colors:
  primary: "{colors.light.accent}"
  on-primary: "{colors.light.accent-text}"
  surface: "{colors.light.band}"
  on-surface: "{colors.light.text}"
  palette:
    blue-350: "oklch(35% 0.05 230)"
    blue-760: "oklch(76% 0.11 240)"
    blue-840: "oklch(84% 0.05 230)"
    green-520: "oklch(52% 0.13 152)"
    indigo-480: "oklch(48% 0.14 248)"
    indigo-556: "oklch(55.6% 0.145 246)"
    indigo-930: "oklch(93% 0.02 246)"
    neutral-0: "oklch(0% 0 0)"
    neutral-0-2: "#000000"
    neutral-0-a0: "oklch(0% 0 0 / 0)"
    neutral-0-a18: "oklch(0% 0 0 / 0.18)"
    neutral-0-a20: "oklch(0% 0 0 / 0.2)"
    neutral-0-a25: "oklch(0% 0 0 / 0.25)"
    neutral-0-a34: "oklch(0% 0 0 / 0.34)"
    neutral-0-a40: "oklch(0% 0 0 / 0.4)"
    neutral-0-a50: "oklch(0% 0 0 / 0.5)"
    neutral-0-a55: "oklch(0% 0 0 / 0.55)"
    neutral-0-a60: "oklch(0% 0 0 / 0.6)"
    neutral-0-a62: "oklch(0% 0 0 / 0.62)"
    neutral-0-a78: "oklch(0% 0 0 / 0.78)"
    neutral-0-a80: "oklch(0% 0 0 / 0.8)"
    neutral-155: "oklch(15.5% 0 0)"
    neutral-190: "oklch(19% 0 0)"
    neutral-200: "oklch(20% 0 0)"
    neutral-205: "oklch(20.5% 0 0)"
    neutral-210: "oklch(21% 0 0)"
    neutral-220: "oklch(22% 0 0)"
    neutral-240: "oklch(24% 0 0)"
    neutral-250: "oklch(25% 0 0)"
    neutral-250-2: "oklch(25% 0.01 240)"
    neutral-265: "oklch(26.5% 0 0)"
    neutral-270: "oklch(27% 0 0)"
    neutral-300: "oklch(30% 0 0)"
    neutral-321: "oklch(32.1% 0 0)"
    neutral-340: "oklch(34% 0 0)"
    neutral-350: "oklch(35% 0 0)"
    neutral-400: "oklch(40% 0 0)"
    neutral-420: "oklch(42% 0 0)"
    neutral-500: "oklch(50% 0 0)"
    neutral-720: "oklch(72% 0 0)"
    neutral-820: "oklch(82% 0 0)"
    neutral-865: "oklch(86.5% 0 0)"
    neutral-930: "oklch(93% 0.01 240)"
    neutral-940: "oklch(94% 0 0)"
    neutral-949: "oklch(94.9% 0 0)"
    neutral-965: "oklch(96.5% 0 0)"
    neutral-1000: "oklch(100% 0 0)"
    neutral-1000-a90: "oklch(100% 0 0 / 0.9)"
    orange-565: "oklch(56.5% 0.227 21)"
    yellow-850: "oklch(85% 0.17 92)"
  light:
    bg: "{colors.palette.neutral-1000}"
    band: "{colors.palette.neutral-949}"
    band-2: "{colors.palette.neutral-965}"
    card: "{colors.palette.neutral-1000}"
    text: "{colors.palette.neutral-270}"
    muted: "{colors.palette.neutral-500}"
    line: "{colors.palette.neutral-865}"
    ink: "{colors.palette.neutral-0}"
    ink-text: "{colors.palette.neutral-1000}"
    link: "{colors.palette.indigo-556}"
    charcoal: "{colors.palette.neutral-321}"
    accent: "{colors.palette.indigo-556}"
    accent-hover: "{colors.palette.indigo-480}"
    accent-text: "{colors.palette.neutral-1000}"
    black: "{colors.palette.neutral-0}"
    panel: "{colors.palette.neutral-265}"
    yellow: "{colors.palette.yellow-850}"
    red: "{colors.palette.orange-565}"
    green: "{colors.palette.green-520}"
  dark:
    bg: "{colors.palette.neutral-155}"
    band: "{colors.palette.neutral-210}"
    band-2: "{colors.palette.neutral-190}"
    card: "{colors.palette.neutral-205}"
    text: "{colors.palette.neutral-940}"
    muted: "{colors.palette.neutral-720}"
    line: "{colors.palette.neutral-340}"
    ink: "{colors.palette.neutral-1000}"
    ink-text: "{colors.palette.neutral-0}"
    link: "{colors.palette.blue-760}"
    charcoal: "{colors.palette.neutral-250}"
    accent: "{colors.palette.indigo-556}"
    accent-hover: "{colors.palette.indigo-480}"
    accent-text: "{colors.palette.neutral-1000}"
    black: "{colors.palette.neutral-0}"
    panel: "{colors.palette.neutral-265}"
    yellow: "{colors.palette.yellow-850}"
    red: "{colors.palette.orange-565}"
    green: "{colors.palette.green-520}"
typography:
  display:
    fontFamily: "Archivo"
    fontSize: 70px
  h1:
    fontFamily: "Archivo"
    fontSize: 70px
  h2:
    fontFamily: "Archivo"
    fontSize: 40px
  h3:
    fontFamily: "Archivo"
    fontSize: 24px
  body:
    fontFamily: "Archivo"
    fontSize: 18px
  small:
    fontFamily: "Archivo"
    fontSize: 13px
rounded:
  control: 0px
  panel: 0px
  pill: 15px
spacing:
  "1": 6px
  "2": 10px
  "3": 14px
  "4": 22px
  "5": 30px
  "6": 44px
  "7": 60px
---

## Overview

A public programme printed in one narrow typeface. Photographs carry the colour and the mood; the interface is white, grey and black with one square blue button. Every card says where it happens with a white pill, and every tall card has exactly one rounded corner, bottom right, as if a corner of a poster had been folded under. Pages are built like a visitor guide: picture and title, a bar of section links, then the text beside a box of practical facts, then bands of related things.

## Colors

All colours are `light-dark()` pairs on `:root`, so the page follows the system setting until the toggle pins `html[data-theme]`.

<!-- generated:colors:start -->
| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--bg` | `oklch(100% 0 0)` | `oklch(15.5% 0 0)` | page |
| `--band` | `oklch(94.9% 0 0)` | `oklch(21% 0 0)` | grey bands behind related items, hover on menu links |
| `--card` | `oklch(100% 0 0)` | `oklch(20.5% 0 0)` | event cards, journal cards, dropdowns |
| `--text` | `oklch(27% 0 0)` | `oklch(94% 0 0)` | body text (dark grey, never pure black) |
| `--muted` | `oklch(50% 0 0)` | `oklch(72% 0 0)` | dates, kinds, captions |
| `--line` | `oklch(86.5% 0 0)` | `oklch(34% 0 0)` | hairline rules |
| `--ink` | `oklch(0% 0 0)` | `oklch(100% 0 0)` | chip outlines, pressed chips, the black square and its rule |
| `--link` | `oklch(55.6% 0.145 246)` | `oklch(76% 0.11 240)` | text links and venue links |
| `--charcoal` | `oklch(32.1% 0 0)` | `oklch(25% 0 0)` | the film band |
| `--accent` | `oklch(55.6% 0.145 246)` | `oklch(55.6% 0.145 246)` | the square button, the shop band, focus rings |
| `--yellow` | `oklch(85% 0.17 92)` | `oklch(85% 0.17 92)` | the See also band, one plan block |
| `--red` | `oklch(56.5% 0.227 21)` | `oklch(56.5% 0.227 21)` | Last days flag, the map pin |
<!-- generated:colors:end -->

These are not single color tokens, so they are described by hand:

| Token | Light | Dark | Use |
|---|---|---|---|
| `--corner` | 24px | | the one rounded corner |

Motion: `--fast` 150ms, `--base` 260ms, `--slow` 520ms, easing `cubic-bezier(0.2, 0.7, 0.2, 1)`.

## Typography

One family, Archivo, used at two widths: 72% for titles and 78% for everything else, so the whole page has the narrow, upright look of a condensed grotesque. Titles are weight 500 (medium), the hero line and card titles 700. No italics except artwork titles, which are always italic, as in a catalogue.

| Role | Desktop | Phone | Notes |
|---|---|---|---|
| Page title (`.h1`) | 70px / 500 | 42px | left aligned on list pages |
| Photo head title | 70px / 500 | 42px | centred, white |
| Hero line | 46px / 700 | 32px | centred, white, soft text shadow |
| Section title (`.st`) | 70px / 500 | 40px | with the black square and the rule |
| Tall card title | 36px / 40px, 700 | 30px | white over the gradient |
| Subsection (`.h2`) | 40px | 32px | |
| Body | 18px / 1.45 | 18px | |
| Card text | 13 to 16px | same | event and journal cards |
| Crumbs, pills | 14px, 12 to 13px | same | |

## Layout

- Wide container 1412px with 14px gutters; reading container 1128px (`.mid`); text measure 688px.
- The header has no bar: logo and wordmark on the left, two right-aligned rows of links on the right (first row: the two dropdowns, Journal, search, language; second row: Venues, Membership, Tickets, Shop, Newsletter), then the theme toggle. On photographs (`data-head="over"`) it is white and transparent; elsewhere it sits on the page colour. Below 860px it becomes search, logo, theme and menu icons.
- Detail pages are three columns: a narrow picture with its caption on the left, the text in the middle at about 540px with one large picture or film still set into it, and a side box on the right with the ticket lines, the booking button, Where (venue link, address, map block) and When. Event pages keep the grid and leave the left column empty. On phones the columns stack: text, side box, then the picture.
- Bands run full width and end every detail page: grey for related events, blue for the shop, yellow for See also, black for the collection, charcoal for films.

## Signature elements

1. **The photograph hero.** Edge to edge, about 86% of the viewport, darkened by a flat 34% black veil, with a centred condensed line, a venue line under it that changes every few seconds, and one square white button with blue text.
2. **Tall cards with one rounded corner.** 5:8, `border-radius: 0 0 24px 0`, a white location pill top left, a gradient from the middle down, a small kind label and a 36px condensed title at the bottom. Three in a row on the home page.
3. **White location pills.** 28px high, 15px radius, a black pin icon and the venue's long name, on every card that sits on a picture.
4. **Outline chips.** 30px boxes with a 1px black outline and square corners; pressed chips fill black with white text. Used for venues, types and topics.
5. **The event rail.** White cards 214px wide with a soft shadow, a 16:10 picture whose bottom-right corner is rounded, a pill on the picture, the kind, a bold title, a subtitle and the date pinned to the bottom. A small white arrow button nudges the rail.
6. **The venue mosaic.** One large picture spanning two rows and four smaller ones, each with the venue name and a pin bottom right, then two centred blue buttons. On phones the pictures become one row that scrolls sideways.
7. **Section titles with a black square.** "Journal ■ Read": two words split by a square 0.42em wide, all underlined by a 1px rule the width of the words, never the full container.
8. **Photograph page heads.** The exhibition or event picture at 55% opacity on dark grey, the kind above, the title centred, the dates in bold, the venue with a pin under it. The artwork page uses the same head without a picture, the artist above and the italic title.
9. **The sticky section bar.** Text links split by thin vertical rules, sticking under the head on every detail page.
10. **The black footer.** "Follow us" with five round icons, two white buttons, four link columns and a small legal row.

## Components

- **Buttons.** `.btn`: square, 47px high, blue with white text. `.btn-w`: white with blue text, used on photographs and on dark bands. `.btn-s` for small actions in lists. A wide grey `.btn-grey` is the Show more button inside dark bands.
- **Flags.** Small rounded labels on event cards: red "Last days", black "Soon", green square "Free".
- **Listing rows.** Exhibitions list as rows: artist and title as one underlined link, dates, a short paragraph, a venue link aligned right and the picture in a 300px column with a caption.
- **Calendar groups.** One group per event type with the count in small text after the title, each a row of event cards; three selects (venue, type, audience) and Reset.
- **Collection search.** A search bar over a photograph, the result tabs and their counts on a dark strip along the photograph's bottom edge, an on-view checkbox, medium and sort selects, a grid or list switch, work cards on a pale tile with the artist, italic title and year.
- **Artwork page.** Artist and life dates, title, year, a short quote, a paragraph and a record table on the left; the work on a dark frame with a zoom button on the right; Full record and Bibliography accordions.
- **Plan blocks.** Membership plans as square colour blocks (blue, yellow, red) with the plan name in large condensed capitals at 700 and 70% width, the price under it and a blue button. On phones the blocks stack and turn 2:1.
- **Article head.** A picture strip with a white box overlapping its bottom edge, holding the kind, the title and the standfirst; pull quotes in guillemets.
- **Forms.** Labels above, underlined fields, errors in red under the field, a blue submit button and a success message that replaces the form.

## Do's and Don'ts

- Do keep one typeface. Do let photographs bring the colour. Do put the venue on every card. Do lead each detail page with the practical facts.
- Do round exactly one corner (bottom right) on tall cards and event pictures; everything else is square.
- Don't add gradients, glass, coloured shadows or rounded buttons. Don't use a second typeface for headings. Don't set titles in capitals except the plan blocks.
- Don't use stripes, pipes or building outlines as decoration; the logo mark is a plain square with a cut-out.

## Voice

Plain, factual and welcoming, like a good wall label. Start with what, where and when; then say one concrete thing about the work (what it is made of, how big, how long it took). Short sentences, no superlatives, no art-speak. Practical lines are complete: "Closed Mondays. Until 10 pm on Thursdays." Section titles pair a noun and a verb: "Films ■ Watch", "Journal ■ Read".
