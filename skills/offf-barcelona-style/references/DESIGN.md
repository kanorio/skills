---
# Values below are generated from references/tokens (W3C DTCG 2025.10): edit the tokens, then run the generator. name and description are written by hand.
version: alpha
name: "Trama"
description: "A white page cut into a fixed grid, with every label, link and small button drawn as a thin bar of flat colour."
colors:
  primary: "{colors.light.red}"
  on-primary: "{colors.light.ink}"
  surface: "{colors.light.soft}"
  on-surface: "{colors.light.ink}"
  palette:
    amber-745: "oklch(74.5% 0.165 52)"
    blue-805: "oklch(80.5% 0.135 222)"
    green-755: "oklch(75.5% 0.17 146)"
    neutral-120: "oklch(12% 0 0)"
    neutral-130: "oklch(13% 0 0)"
    neutral-140: "oklch(14% 0 0)"
    neutral-310: "oklch(31% 0 0)"
    neutral-400: "oklch(40% 0 0)"
    neutral-740: "oklch(74% 0 0)"
    neutral-875: "oklch(87.5% 0 0)"
    neutral-960: "oklch(96% 0 0)"
    neutral-980: "oklch(98% 0 0)"
    neutral-1000: "oklch(100% 0 0)"
    orange-410: "oklch(41% 0.075 38)"
    orange-655: "oklch(65.5% 0.215 31)"
    pink-765: "oklch(76.5% 0.165 345)"
    yellow-800: "oklch(80% 0.045 75)"
  light:
    bg: "{colors.palette.neutral-1000}"
    ink: "{colors.palette.neutral-140}"
    soft: "{colors.palette.neutral-875}"
    muted: "{colors.palette.neutral-400}"
    box: "{colors.palette.neutral-140}"
    on-box: "{colors.palette.neutral-1000}"
    red: "{colors.palette.orange-655}"
    pink: "{colors.palette.pink-765}"
    brown: "{colors.palette.orange-410}"
    orange: "{colors.palette.amber-745}"
    green: "{colors.palette.green-755}"
    cyan: "{colors.palette.blue-805}"
    on-color: "{colors.palette.neutral-140}"
    night: "{colors.palette.neutral-120}"
  dark:
    bg: "{colors.palette.neutral-130}"
    ink: "{colors.palette.neutral-960}"
    soft: "{colors.palette.neutral-310}"
    muted: "{colors.palette.neutral-740}"
    box: "{colors.palette.neutral-960}"
    on-box: "{colors.palette.neutral-130}"
    red: "{colors.palette.orange-655}"
    pink: "{colors.palette.pink-765}"
    brown: "{colors.palette.orange-410}"
    orange: "{colors.palette.amber-745}"
    green: "{colors.palette.green-755}"
    cyan: "{colors.palette.blue-805}"
    on-color: "{colors.palette.neutral-140}"
    night: "{colors.palette.neutral-120}"
typography:
  display:
    fontFamily: "Inter Tight"
    fontSize: 72px
  h1:
    fontFamily: "Inter Tight"
    fontSize: 72px
  h2:
    fontFamily: "Inter Tight"
    fontSize: 36px
  h3:
    fontFamily: "Inter Tight"
    fontSize: 16px
  body:
    fontFamily: "Inter Tight"
    fontSize: 16px
  small:
    fontFamily: "Inter Tight"
    fontSize: 13px
rounded:
  card: 0px
  control: 0px
  media: 0px
spacing:
  "1": 1px
  "2": 5px
  "3": 20px
  "4": 40px
  "5": 56px
  "6": 80px
  "7": 120px
  "8": 168px
---

## Overview

A white page cut into a fixed grid, with every label, link and small button drawn as a thin bar of flat colour. Big, tight grotesque type sits in blocks of red, orange, pink, green and cyan placed on the grid with a lot of empty white between them. Tables are dense and numbered, arrows point down and to the right, and one heavy wordmark waits in the bottom-left corner. Nothing is rounded and nothing has a shadow.

## Colors

`references/tokens/` holds the values as W3C design tokens; the template declares them as CSS custom properties on `:root` and `[data-theme="dark"]`.

<!-- generated:colors:start -->
| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--bg` | `oklch(100% 0 0)` | `oklch(13% 0 0)` | the page |
| `--ink` | `oklch(14% 0 0)` | `oklch(96% 0 0)` | text, rules, field underlines |
| `--soft` | `oklch(87.5% 0 0)` | `oklch(31% 0 0)` | neutral strips, logo boxes, the menu |
| `--box` | `oklch(14% 0 0)` | `oklch(96% 0 0)` | black strips, the ticket box, the footer's link column |
| `--on-box` | `oklch(100% 0 0)` | `oklch(13% 0 0)` | black strips, the ticket box, the footer's link column |
| `--red` | `oklch(65.5% 0.215 31)` | `oklch(65.5% 0.215 31)` | strips and colour blocks |
| `--pink` | `oklch(76.5% 0.165 345)` | `oklch(76.5% 0.165 345)` | strips and colour blocks |
| `--brown` | `oklch(41% 0.075 38)` | `oklch(41% 0.075 38)` | strips and colour blocks |
| `--orange` | `oklch(74.5% 0.165 52)` | `oklch(74.5% 0.165 52)` | strips and colour blocks |
| `--green` | `oklch(75.5% 0.17 146)` | `oklch(75.5% 0.17 146)` | strips and colour blocks |
| `--cyan` | `oklch(80.5% 0.135 222)` | `oklch(80.5% 0.135 222)` | strips and colour blocks |
| `--on-color` | `oklch(14% 0 0)` | `oklch(14% 0 0)` | text on every colour except brown |
| `--night` | `oklch(12% 0 0)` | `oklch(12% 0 0)` | the tickets page, in both themes |
<!-- generated:colors:end -->

Text on brown is white; text on the other five colours is near-black. Colour blocks reset `--ink`, `--box` and `--soft` to their light values, so a black strip or an underlined field inside a block looks the same in both themes.

## The grid

Five columns: one wide column of 29 percent, then four of 17.75 percent (`--cols`). Content is named by the span it takes:

- `.a` the wide first column; `.b` the next two; `.c` the last two.
- `.ab` first three, `.bc` last four, `.ab1`, `.bc1`, `.b2c` and `.c2` for the odd spans.

The header strips sit on `.a`, `.b` and `.c`. Page titles start in `.a`. Colour blocks take `.ab` (left two thirds) or `.bc` (right two thirds) and alternate sides down the page. Reading text sits in `.b` or `.c`, never across the full width. Below 760 px the grid has two columns and everything spans both.

Content runs edge to edge: the only inner padding is 5 px. There is no centred container and no side margin.

## Typography

One open grotesque (Inter Tight) does every job.

| Role | Size | Line height | Tracking | Weight |
|---|---|---|---|---|
| Display: page titles, block text, ticket box, prices, arrow rows | `clamp(34px, 3.4vw, 72px)` | 0.9 | -0.03em | 620 |
| Card and question titles | `clamp(20px, 1.75vw, 36px)` | 1.0 | -0.03em | 620 |
| Strips, table rows, navigation | 16 px | 1.0 | -0.01em | 620 |
| Short text inside colour blocks | 16 px | 1.02 | -0.01em | 600 |
| Reading text, articles | 16 px | 1.4 | -0.01em | 460 |
| Chips, field labels, captions, table numbers | 13 px | 1.15 | -0.01em | 620 |

There are only two big sizes: the display size and the card size. Labels and big type are semibold (620), long reading text is lighter (460), and nothing is heavier than 700; contrast comes from size, weight and colour. Display lines are set at 0.9, so descenders of one line nearly touch the next; short text inside blocks and tables is set solid at about 1.0, and only long articles open up to 1.4. Titles break by hand (`Speakers<br>2027`). No uppercase transforms, no letter-spaced labels.

## Signature elements

1. **Colour strips.** Twenty pixels tall, full column width, label flush left at 5 px, an arrow or chevron flush right. They are the navigation (two rows of three: red, pink, brown over orange, green, cyan), every section label (light grey), every "see all" link (black), every filter button (black), "Clear all" (red) and every submit button (black). The footer ends with the same two rows of colour, without words.
2. **Colour blocks with giant type.** One flat field per section, display-size text set at the bottom (`.blk.tall`) or the top (`.text-top`), a grey label strip directly above it. On the home and community pages the blocks sit in a stack (`.stack > .layer`): each layer is one screen tall and holds a block about half a screen high, pins under the header, and the next one slides up over it, so the layer below shows under the new block; a photograph can be one of the layers, so later blocks slide over it and leave it showing beside them. On phones a block under a label turns white and hands its colour to the label strip.
3. **The ticket box.** A black box 56 px tall on the right two columns, under the strips, with "Get Tickets" at display size and a diagonal arrow. It stays with the header while the page scrolls.
4. **Numbered tables.** `[01]`-style numbers, names, places and fields on the grid columns, 1 px light grey rules, no zebra stripes, no cell borders. The number is one size smaller (13 px) and sits at the top of the row. Short rows (22 px) on the home page, tall rows (44–64 px) on the full list.
5. **Diagonal arrows.** Every link that leads somewhere ends with the same down-right arrow, drawn as an SVG with square caps. Hover moves it 2–4 px along its own direction.
6. **The corner wordmark.** A heavy geometric wordmark fixed to the bottom-left, as wide as the first column, on screens 760 px and wider only; phones keep just the one in the footer. It steps aside while the home hero and the footer are on screen.
7. **The sliced hero.** A full-bleed photograph with the wordmark's letters cut into it at giant size, each cut showing a second photograph.

## Components

- **Header** (`.top`): sticky, 40 px of strips. The "More" strip opens a panel of the same green underneath. On phones the strips give way to a bar of two halves, "Get Tickets" in black and "Menu" in grey, and a single page-name strip below it in that page's colour.
- **Menu** (phones): a full-screen grey `<dialog>`, items at 30 px separated by ink rules, sub-items indented.
- **Arrow rows** (`.arrows`): display-size links in a block, each with a rule above and an arrow at the right.
- **Work strip** (`.works`): on a speaker page, four of the speaker's pictures side by side at different widths, about 630 px tall; on phones one wide picture over two halves.
- **Cards** (`.card`): title on top at card size, a brown strip with the reading time, then a wide picture. On the news page cards sit in two halves with the right column dropped by 64 px.
- **Logo grid** (`.lgrid`): grey boxes in the four narrow columns, 1 px apart, a small caption in the top-left corner.
- **Filters**: a grey search field, black strips that open chip panels, a red "Clear all", a live count, and an empty state with its own "Clear all".
- **Chips**: 20 px, 13 px text, grey; pressed chips turn black. Topic tags on a speaker page are red; session formats are pink.
- **Ticket cards** (`.tcard`): red blocks on a black page, display-size name and price, a grey quantity select. A sticky total bar (white "Total", grey "Continue") runs along the bottom.
- **Forms**: labels in 13 px above an underlined field with no box; errors float under the field so nothing moves; the submit button is a black strip.
- **Footer**: three columns. White with the wordmark and the newsletter form; grey with a short paragraph and the contact address; black with the links in two lists. Then the two rows of colour strips, flush with the bottom of the page; the copyright line sits in the grey column.

## Do's and Don'ts

### Do

- Put each colour block on a different side from the one before it.
- Use a strip for every label, even a single word.
- Number every list of people, sessions or steps.
- Keep the empty white: a page is mostly white with a few loud fields.
- Keep strips, chips and boxes square.

### Don't

- Don't round corners, add shadows, gradients or outlines to boxes.
- Don't add a second typeface or a heavier weight for emphasis.
- Don't centre headlines or set text across all five columns.
- Don't use colour blocks back to back without white between them, or two blocks of the same colour on one screen.
- Don't replace the diagonal arrow with chevrons or "read more" text alone.

## Voice

Short, concrete and factual: numbers, dates, rooms and names. Sentences explain how the work is made, not how great it is. Labels are plain verbs and nouns ("Write to us", "Clear all", "Reserve a place"). No exclamation marks, no superlatives, no emoji.
