---
# Values below are generated from references/tokens (W3C DTCG 2025.10): edit the tokens, then run the generator. name and description are written by hand.
version: alpha
name: "The Wrenfield Ledger"
description: "A dense white broadsheet under a centred blackletter nameplate, light and bold serif headlines, small capital kickers, hairline column rules, slab section titles over a 2px rule, and dark video and magazine pages."
colors:
  primary: "{colors.light.accent}"
  on-primary: "{colors.light.accent-text}"
  surface: "{colors.light.surface}"
  on-surface: "{colors.light.text}"
  palette:
    blue-480: "oklch(48% 0.09 245)"
    blue-780: "oklch(78% 0.08 240)"
    neutral-0-a16: "oklch(0% 0 0 / 0.16)"
    neutral-0-a50: "oklch(0% 0 0 / 0.5)"
    neutral-1000: "oklch(100% 0 0)"
    neutral-180: "oklch(18% 0 0)"
    neutral-180-a60: "oklch(18% 0 0 / 0.6)"
    neutral-220: "oklch(22% 0 0)"
    neutral-260: "oklch(26% 0 0)"
    neutral-330: "oklch(33% 0 0)"
    neutral-360: "oklch(36% 0 0)"
    neutral-450: "oklch(45% 0 0)"
    neutral-560: "oklch(56% 0 0)"
    neutral-700: "oklch(70% 0 0)"
    neutral-800: "oklch(80% 0 0)"
    neutral-870: "oklch(87% 0 0)"
    neutral-900: "oklch(90% 0 0)"
    neutral-955: "oklch(95.5% 0 0)"
    neutral-975: "oklch(97.5% 0 0)"
    red-540: "oklch(54% 0.19 27)"
    red-700: "oklch(70% 0.15 25)"
    slate-560: "oklch(56% 0.05 240)"
    slate-680: "oklch(68% 0.05 240)"
    stone-975: "oklch(97.5% 0.003 95)"
  light:
    bg: "{colors.palette.neutral-1000}"
    surface: "{colors.palette.stone-975}"
    surface-2: "{colors.palette.neutral-955}"
    text: "{colors.palette.neutral-180}"
    text-2: "{colors.palette.neutral-330}"
    soft: "{colors.palette.neutral-450}"
    text-muted: "{colors.palette.neutral-560}"
    border: "{colors.palette.neutral-900}"
    rule: "{colors.palette.neutral-180}"
    accent: "{colors.palette.neutral-180}"
    accent-text: "{colors.palette.neutral-1000}"
    promo: "{colors.palette.slate-560}"
    promo-text: "{colors.palette.neutral-1000}"
    link: "{colors.palette.blue-480}"
    flag: "{colors.palette.red-540}"
    band-bg: "{colors.palette.neutral-180}"
    band-surface: "{colors.palette.neutral-260}"
    band-text: "{colors.palette.neutral-975}"
    band-muted: "{colors.palette.neutral-700}"
    band-rule: "{colors.palette.neutral-360}"
    play: "{colors.palette.neutral-180-a60}"
    scrim: "{colors.palette.neutral-0-a50}"
  dark:
    bg: "{colors.palette.neutral-180}"
    surface: "{colors.palette.neutral-220}"
    surface-2: "{colors.palette.neutral-260}"
    text: "{colors.palette.neutral-975}"
    text-2: "{colors.palette.neutral-870}"
    soft: "{colors.palette.neutral-800}"
    text-muted: "{colors.palette.neutral-700}"
    border: "{colors.palette.neutral-360}"
    rule: "{colors.palette.neutral-975}"
    accent: "{colors.palette.neutral-975}"
    accent-text: "{colors.palette.neutral-180}"
    promo: "{colors.palette.slate-680}"
    promo-text: "{colors.palette.neutral-180}"
    link: "{colors.palette.blue-780}"
    flag: "{colors.palette.red-700}"
    band-bg: "{colors.palette.neutral-180}"
    band-surface: "{colors.palette.neutral-260}"
    band-text: "{colors.palette.neutral-975}"
    band-muted: "{colors.palette.neutral-700}"
    band-rule: "{colors.palette.neutral-360}"
    play: "{colors.palette.neutral-180-a60}"
    scrim: "{colors.palette.neutral-0-a50}"
typography:
  display:
    fontFamily: "Newsreader"
    fontSize: 8.5rem
  h1:
    fontFamily: "Newsreader"
    fontSize: 2.75rem
  h2:
    fontFamily: "Newsreader"
    fontSize: 1.875rem
  h3:
    fontFamily: "Newsreader"
    fontSize: 1.25rem
  body:
    fontFamily: "Libre Franklin"
    fontSize: 1rem
  small:
    fontFamily: "Libre Franklin"
    fontSize: 0.75rem
rounded:
  card: 0px
  control: 3px
  media: 0px
  panel: 6px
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
  "9": 64px
---

## Overview

The look in one sentence: a dense white broadsheet under a centred blackletter nameplate, light and bold serif headlines over small capital kickers and bylines, stories packed into columns split by hairline vertical rules, heavy slab section titles over a 2px black rule, a dated stream with square pictures, and dark video and magazine pages with giant capitals.

The page reads like the front of a printed daily. Almost everything is type, rules and photographs: black ink on white, three greys, one steel blue for the two buttons in the header, one red for flags. Hierarchy comes from the serif's weight and size, from where a story sits in the grid, and from rules of different weights (a hairline between stories, a double rule under the section row, 2px under a section title). News is never boxed, shadowed or rounded.

The sample is a fictional regional daily for a river valley (six towns, a reservoir, a harbour). Its views: front page, section front, topic page, article, video, magazine feature, subscribe, search, reader services, about, privacy and 404.

## Colors

<!-- generated:colors:start -->
| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--bg` | `oklch(100% 0 0)` | `oklch(18% 0 0)` | the page, the header bars and the footer |
| `--surface` | `oklch(97.5% 0.003 95)` | `oklch(22% 0 0)` | reader services page, plan cards when chosen, the house advertisement slot, the newsletter box |
| `--surface-2` | `oklch(95.5% 0 0)` | `oklch(26% 0 0)` | picture wells before an image loads, hover rows, the opened section menu |
| `--text` | `oklch(18% 0 0)` | `oklch(97.5% 0 0)` | headlines, body copy, icons |
| `--text-2` | `oklch(33% 0 0)` | `oklch(87% 0 0)` | headlines in rows and lists, footer links |
| `--soft` | `oklch(45% 0 0)` | `oklch(80% 0 0)` | summaries under headlines and the article deck |
| `--text-muted` | `oklch(56% 0 0)` | `oklch(70% 0 0)` | read times, bylines, dates, captions, credits, field borders |
| `--border` | `oklch(90% 0 0)` | `oklch(36% 0 0)` | hairline column rules and the thin rules between stories |
| `--rule` | `oklch(18% 0 0)` | `oklch(97.5% 0 0)` | the heavy 2px rule under section titles and the double rule under the section row |
| `--accent` | `oklch(18% 0 0)` | `oklch(97.5% 0 0)` | the primary filled button (checkout, send, search go) |
| `--accent-text` | `oklch(100% 0 0)` | `oklch(18% 0 0)` | text on the primary filled button |
| `--promo` | `oklch(56% 0.05 240)` | `oklch(68% 0.05 240)` | the Subscribe and Log in buttons in the header bars |
| `--promo-text` | `oklch(100% 0 0)` | `oklch(18% 0 0)` | text on the header buttons and on the red flag |
| `--link` | `oklch(48% 0.09 245)` | `oklch(78% 0.08 240)` | links inside reading text and reader services rows |
| `--flag` | `oklch(54% 0.19 27)` | `oklch(70% 0.15 25)` | live and updated labels, the rate pill on the subscribe page, error text |
| `--band-bg` | `oklch(18% 0 0)` | `oklch(18% 0 0)` | the video and magazine pages: dark in both themes |
| `--band-surface` | `oklch(26% 0 0)` | `oklch(26% 0 0)` | the video and magazine pages: dark in both themes |
| `--band-text` | `oklch(97.5% 0 0)` | `oklch(97.5% 0 0)` | the video and magazine pages: dark in both themes |
| `--band-muted` | `oklch(70% 0 0)` | `oklch(70% 0 0)` | the video and magazine pages: dark in both themes |
| `--band-rule` | `oklch(36% 0 0)` | `oklch(36% 0 0)` | the video and magazine pages: dark in both themes |
| `--play` | `oklch(18% 0 0 / 0.6)` | `oklch(18% 0 0 / 0.6)` | the round translucent play button on video cards |
| `--scrim` | `oklch(0% 0 0 / 0.5)` | `oklch(0% 0 0 / 0.5)` | behind the menu drawer and the log-in dialog |
<!-- generated:colors:end -->

How the colors are used:

- **Ink and paper.** `--text` for headlines and kickers, `--text-2` for headlines in lists and footer links, `--soft` for summaries and decks, `--text-muted` for read times, bylines, dates, captions and credits. `--border` is every hairline; `--rule` is the heavy rule (the double rule under the section row, 2px under section titles, the rail and related-box heads).
- **Steel blue** (`--promo`) only fills the Subscribe and Log in buttons in the header bar. It is not a link color and it never fills a section of the page.
- **Red** (`--flag`) marks something time-bound or wrong: the rate pill on the subscribe page, the struck-through old price, the word "rising" in the gauge, error text and invalid fields. One red thing per screen.
- **Link blue** (`--link`) is only for links inside reading text, reader services and the focus ring. Headlines are never blue.
- **Primary buttons are ink.** `--accent` is black in light and near-white in dark: Continue, Send, Search, Go, Sign up. Secondary buttons are outlined in the text color.
- **Warm paper** (`--surface`) backs reader services, the house advertisement, the newsletter box and the subscribe page's spending ledger. **Grey** (`--surface-2`) is only for picture wells and hovers.
- **Dark pages.** Video and the magazine set `--band-*` on the body, so the header, the page and the footer turn near-black in both themes; the about page uses the same band for its newsroom strip. The play button is translucent ink (`--play`), `--scrim` sits behind dialogs and under text on pictures.
- **Dark theme** swaps paper and ink and keeps every rule above.

## Typography

| Role | Face | Size, weight | Where |
|---|---|---|---|
| Nameplate | UnifrakturMaguntia | 32–66px front page, 24px bar, 26px footer | header, footer, subscribe, log-in, 404. The only blackletter on the page |
| Section title | Bitter | `--type-h1` (32–44px), 900, -0.01em | section, topic, search, privacy |
| List heads | Bitter | 20–23px, 800 | plan list, newsletter box |
| Article headline | Newsreader Italic | about 40px, 700 italic, line-height 1.13 | article; the only italic headline |
| Lead headline | Newsreader | 23px (`--type-hed`), 700, line-height 1.17 | front-page packages, section lead |
| Story headline | Newsreader | 17–20px, 700 | text stories, lead columns, opinion (500) |
| Feature headline | Newsreader | `--type-h2` (24–30px), 300 | one per block: the front-page feature, the topic lead's text column, subscribe, about, reader services |
| Row and list headline | Newsreader | 15px, 500 | five-up rows, the index, most read |
| Stream headline | Newsreader | 20px, 500 | dated stream, search results |
| Summary and deck | Newsreader | 15px summary, 20px deck, 400, `--soft` | under headlines |
| Reading text | Newsreader | 20px, line-height 1.55 (18px on phones) | article, privacy |
| Kicker | Libre Franklin | 11px, 700, capitals, +0.07em | above headlines, section labels |
| Byline, read time | Libre Franklin | 11px, 500, capitals, +0.06em, `--text-muted` | under stories |
| Interface | Libre Franklin | 13–14px; buttons 600 | section row, sub-rows, buttons, forms, footer |
| Magazine display | Libre Franklin | scaled so the widest line fills the container (`--type-display`, 52–136px, without the script), 900, capitals, line-height 0.86, white-to-grey gradient | magazine title; 800 capitals at h1 size for its entry heads |

Rules: headlines are always serif, including the light heading on the about page's photograph (the magazine's capitals are the one sans exception), and only the article headline is italic. The light 300 weight is for one feature per block, never for a whole grid. Capitals only for kickers, bylines, read times, the sub-row, footer headings, the header buttons and the magazine. Headline sizes stay modest; size steps are small and the grid position does most of the work.

## Layout

- **Container** 1200px plus 20px gutters (16px on phones). Column gap 32px with a 1px hairline centred in the gap (`.cols`); stories inside a column are separated by hairlines with 16–18px either side.
- **Front page.** A 2:1 split under the section row. Left: story packages, each a text column (kicker, lead headline, summary, read time, a second smaller story under a hairline) beside a picture at 1 : 1.9; a topic strip (bold label then plain links); three text stories in ruled columns. Right: a feature (picture, light headline, summary) and Opinion in two ruled columns of name-plus-headline pairs. Below, a heavy-ruled head and five ruled columns, one per section, each a picture and three headlines.
- **Section front.** Slab title; a hairline, then a sub-row of capital filters split by hairlines, then a 2px rule. Lead row at 2.3 : 1.15 : 1 (large picture story, smaller picture story, text story with a small square inset). A five-up row of square pictures with headlines. A house advertisement on warm paper with a tiny "Advertisement" label. A named group (thin rule, title, "More ›"). Then the stream: a Latest tab joined to an in-section search field on a 1px rule, items laid out date (120px) | kicker, headline, summary, byline | square picture (165px), hairline between items, Show more; a 300px rail with most read.
- **Topic page.** Kicker and slab title with a round share button on the right, 2px rule, the same lead row with a light headline in the text column, a five-up row, then the stream with "Page 1 of 3" and numbered pages.
- **Article.** A centred row of related links under the bar. A 640px column for kicker, headline, deck and the action row (Listen pill with a progress line, Share pill, round Save); a picture up to 1000px wide with caption left and credit right; byline with initials; reading text; a pull quote between a 2px rule and a hairline; an inline figure; a related box on a 2px rule; a newsletter box on warm paper; a "Read next" five-up row.
- **Video and magazine.** Video: kicker and serif title, filter chips, a 2:1 player with text, five portrait (2:3) cards per row, Show more outlined. Magazine: giant capitals scaled by the script so the widest line fills the container, a full-bleed picture, a 680px intro, then two-column entries (wide capitals, serif title, text | picture) on hairlines.
- **Subscribe** is a centred 520px column (small nameplate, light headline, red rate pill, Monthly and Yearly tabs underlined, plan cards told apart by format (screen only, or screen plus the Saturday paper) with a radio, a tag naming the content and a struck price, black Continue, outlined gift button), then a ledger of where each dollar goes (item, ink bar, cents) under a 2px rule and a note from the editors beside a picture.
- **Spacing steps** 4, 8, 12, 16, 20, 24, 32, 48, 64.
- **Breakpoints.** Below 1100px the section row drops its chevrons and scrolls sideways instead of wrapping. Below 900px everything stacks, vertical rules turn into horizontal ones, editions and the gauge hide. Below 640px the nameplate sits centred with a one-line date under it, the lead picture runs edge to edge above its headline, five-up rows and video rows scroll sideways, stream pictures shrink to 92px on the right with the date above, and the promo bar spans the bottom edge.
- **Inferred, not observed.** The source's article bodies, its author pages and all of its phone layouts were not available to study. The reading column (640px, 20px serif, quote between rules, inline figure, related box, newsletter box, "Read next" row) and every phone layout above follow common practice for broadsheet sites, built from the same rules and type. Adjust them freely; keep the rules and the type.

## Elevation & Depth

Flat. The page has no card shadows and no raised panels. Only things that float above the page cast `--shadow-pop`: the open section dropdown, the log-in dialog, the promo bar and the toast. Depth comes from rules of different weights (hairline, double rule, 2px rule) and from the dark video and magazine pages.

## Shapes

- Pictures, story blocks, the stream, the index and the footer are square-cornered.
- `--radius-control` (3px) for buttons, fields and selects.
- `--radius-panel` (6px) for plan cards, the log-in dialog and the promo bar.
- `--radius-pill` for the Listen and Share pills, video chips, the rate pill and plan tags.
- Circles for icon buttons with a border (share, save), play buttons, initials and the round arrow on the about page.

## Components

- **Header** `.top`: menu and search on the left; editions (front page) or the section name (inner pages) and the small nameplate; theme toggle, Subscribe and Log in (`.btn-promo`) on the right. Front page adds `.mast-main`: date and volume, nameplate, gauge.
- **Section row** `.nav`: links with chevron buttons; the chevron opens `.dd` (sub-sections and three headlines). Sticky; the double rule runs under the links inside the container, not across the window.
- **Story** `.story`: `.kick`, headline `.hed` with a size class (`.h-lg`, `.h-md`, `.h-sm`, `.h-xs`, `.h-light`), `.sum`, `.meta` or `.by`. Packages `.pkg`, text rows `.trio`, `.feature`, `.op` with `.opgrid`, `.strip`, `.index`.
- **Fronts** `.sechead` with `.slab` and `.subnav`; `.tophead`; `.lead3`; `.row5` of `.tile`; `.adslot`; `.blockhead`; `.stream` with `.tabs`, `.feed`, `.rail` and `.mostread`; `.pager`.
- **Article** `.art-sub`, `.art-head`, `.art-h1`, `.deck`, `.acts` (`.pill.listen`, `.pill`, `.circ`), `.art-fig` with `.cap.long`, `.byline` with `.avatar`, `.prose`, `.related`, `.nlbox`.
- **Video** `.vhead`, `.chips`, `.player-wrap` with `.player`, `.playbtn` and `.progress`, `.vrow` of `.vcard`, `.vfoot`. **Magazine** `.giant`, `.mag-hero`, `.mag-col`, `.entry` with `.wide`.
- **Subscribe** `.sub`, `.flagpill`, `.terms`, `.plans` of `.plan` with `.tag`, `.price`, `.fine`, `.checkout`, `.ledger`, `.ednote`.
- **Reader services** `.svc`, `.svc-head`, `.cards` of `.card` with `<details>` answers, `.contact`. **About** `.manifesto`, `.owners`, `.stats`, `.standards`, `.darkband`. **Search** `.sform`, `.filters`, `.count`.
- **Footer** `.site-footer`: nameplate and a corrections link, `.foot-grid` (five capitalised columns and `.desk`, the newsroom's address and tip lines, behind a hairline), `.foot-base`.
- **Overlays** `.drawer` (menu and search), `.modal` (log in), `.promo-bar`, `.toast`.
- **Buttons** `.btn` (ink), `.btn-out` (outlined), `.btn-promo` (header), `.pill`, `.circ`, `.chip`, `.iconbtn`. **Forms** `.field`, `.input`, `.err` (floats under the field), `.done`, `.check`.

## Signature elements

1. **The dated nameplate.** A blackletter name centred in the masthead, the date and volume number on the left, one local reading (here the river gauge and the weather) on the right.
2. **The section row under a double rule**, with small chevrons that open a dropdown of sub-sections and headlines; it sticks to the top while the front page scrolls.
3. **Hairline column rules.** Every multi-column block is split by 1px vertical lines centred in the gap, and stories stack on 1px horizontal lines.
4. **Two weights of serif headline**: bold for news, light for the one feature in each block.
5. **Slab section titles** over a capital sub-row with hairline separators and a 2px black rule.
6. **The dated stream**: date in a narrow left column, headline and summary in the middle, a square picture on the right.
7. **Dark pages with giant type** for video and the weekend magazine.
8. **The capitalised footer index**: the nameplate, five columns of section links under small capital heads, and a newsroom column (address, front desk, tips) behind a hairline.
9. **Steel-blue header buttons and a floating dark promo bar** that the reader can dismiss.

## Do's and Don'ts

- Do keep the page white and the interface ink and grey; let photographs carry the color.
- Do separate stories with rules: hairlines between stories and columns, the 2px rule under section titles and block heads.
- Do give every story a kicker or a byline, and every picture a credit, right-aligned under it.
- Do write headlines in the serif, in title case, at modest sizes; let one light headline per block set the feature apart.
- Do use square pictures: 3:2 in packages and leads, 1:1 in rows and the stream, 2:3 for video cards.
- Don't put news in boxes, cards with borders, shadows or rounded corners.
- Don't color section backgrounds; the only tinted grounds are warm paper (reader services, the advertisement, the newsletter box) and the dark pages.
- Don't use the blackletter for anything but the nameplate, and don't use sans headlines outside the magazine.
- Don't use red as decoration or the steel blue for links.
- Don't wrap the section row or the nameplate onto two lines; scroll the row, shrink the plate.

## Voice

Plain, specific and calm. Headlines in title case say what happened with a number or a place in them ("Overnight Freight Returns to the Coast Line After Eleven Years"); features may be wry but never cute. Summaries are one or two sentences of facts. Kickers are one to three words. Dates follow newspaper style ("Apr. 14, 2026"). Buttons are short and literal ("Subscribe", "Log in", "Show more", "Send"). No exclamation marks, no emoji, no superlatives the reporting cannot back.
