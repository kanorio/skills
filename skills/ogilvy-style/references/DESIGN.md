---
# Values below are generated from references/tokens (W3C DTCG 2025.10): edit the tokens, then run the generator. name and description are written by hand.
version: alpha
name: "Quillfield"
description: "A coral-red first screen scattered with small pictures of the work, one huge white serif wordmark that docks into the header as you scroll, a serif statement on red that fades into white, then an endless justified mosaic of work under a tiny sans menu, with ruled labels, hairline lists and red italic serif for whatever is chosen."
colors:
  primary: "{colors.light.red}"
  on-primary: "{colors.light.on-red}"
  surface: "{colors.light.surface}"
  on-surface: "{colors.light.text}"
  palette:
    neutral-0-a60: "oklch(0% 0 0 / 0.6)"
    neutral-120: "oklch(12% 0.006 290)"
    neutral-185: "oklch(18.5% 0.006 290)"
    neutral-185-a80: "oklch(18.5% 0.006 290 / 0.8)"
    neutral-200: "oklch(20% 0.01 20)"
    neutral-240: "oklch(24% 0.006 10)"
    neutral-250: "oklch(25% 0.006 290)"
    neutral-260: "oklch(26% 0.008 290)"
    neutral-380: "oklch(38% 0.008 265)"
    neutral-410: "oklch(41% 0.008 265)"
    neutral-480: "oklch(48% 0.006 285)"
    neutral-530: "oklch(53% 0.004 285)"
    neutral-600: "oklch(60% 0.004 285)"
    neutral-730: "oklch(73% 0.005 285)"
    neutral-860: "oklch(86% 0.003 90)"
    neutral-950: "oklch(95% 0.003 90)"
    neutral-955: "oklch(95.5% 0 0)"
    neutral-970: "oklch(97% 0 0)"
    neutral-1000: "oklch(100% 0 0)"
    neutral-1000-a76: "oklch(100% 0 0 / 0.76)"
    orange-520: "oklch(52% 0.2 28)"
    orange-555: "oklch(55.5% 0.19 25)"
    orange-620: "oklch(62% 0.2 25)"
    orange-670: "oklch(67% 0.15 20)"
    orange-700: "oklch(70% 0.16 25)"
    orange-740: "oklch(74% 0.15 28)"
  light:
    bg: "{colors.palette.neutral-1000}"
    surface: "{colors.palette.neutral-955}"
    text: "{colors.palette.neutral-240}"
    muted: "{colors.palette.neutral-480}"
    line: "{colors.palette.neutral-240}"
    red-ink: "{colors.palette.orange-555}"
    band: "{colors.palette.neutral-260}"
    k-watch: "{colors.palette.neutral-380}"
    k-news: "{colors.palette.neutral-600}"
    veil: "{colors.palette.neutral-1000-a76}"
    error: "{colors.palette.orange-520}"
    red: "{colors.palette.orange-620}"
    on-red: "{colors.palette.neutral-200}"
    white: "{colors.palette.neutral-1000}"
    band-text: "{colors.palette.neutral-970}"
    k-read: "{colors.palette.orange-620}"
    k-listen: "{colors.palette.orange-670}"
  dark:
    bg: "{colors.palette.neutral-185}"
    surface: "{colors.palette.neutral-250}"
    text: "{colors.palette.neutral-950}"
    muted: "{colors.palette.neutral-730}"
    line: "{colors.palette.neutral-860}"
    red-ink: "{colors.palette.orange-700}"
    band: "{colors.palette.neutral-120}"
    k-watch: "{colors.palette.neutral-410}"
    k-news: "{colors.palette.neutral-530}"
    veil: "{colors.palette.neutral-185-a80}"
    error: "{colors.palette.orange-740}"
    red: "{colors.palette.orange-620}"
    on-red: "{colors.palette.neutral-200}"
    white: "{colors.palette.neutral-1000}"
    band-text: "{colors.palette.neutral-970}"
    k-read: "{colors.palette.orange-620}"
    k-listen: "{colors.palette.orange-670}"
typography:
  display:
    fontFamily: "Newsreader"
    fontSize: 196px
  h1:
    fontFamily: "Newsreader"
    fontSize: 60px
  h2:
    fontFamily: "Newsreader"
    fontSize: 24px
  h3:
    fontFamily: "Newsreader"
    fontSize: 22px
  body:
    fontFamily: "Archivo"
    fontSize: 16px
  small:
    fontFamily: "Archivo"
    fontSize: 13px
rounded:
  card: 0px
  control: 0px
  media: 0px
  panel: 0px
spacing:
  "1": 4px
  "2": 8px
  "3": 12px
  "4": 16px
  "5": 20px
  "6": 32px
  "7": 56px
  "8": 64px
  "9": 96px
  "10": 128px
---

## Overview

The look in one sentence: a coral-red first screen scattered with small pictures of the work, one huge white serif wordmark that docks into the header as you scroll, a serif statement on red that fades into white, then an endless justified mosaic of work under a tiny sans menu, with ruled labels, hairline lists and red italic serif for whatever is chosen.

The page behaves like an agency's reception: one loud colour at the door, then quiet rooms full of work. Red is the brand, not a decoration; it appears in large flat fields (the reel, the careers band, the job header) and in small type (the chosen item, the action words), almost never in between.

## Colors

All values live as CSS custom properties on `:root` in `assets/template.html`, and as W3C design tokens in `references/tokens/`. Both themes are complete; light is the default and follows the system setting until the toggle is used.

<!-- generated:colors:start -->
| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--bg` | `oklch(100% 0 0)` | `oklch(18.5% 0.006 290)` | the canvas, the header over light bands |
| `--surface` | `oklch(95.5% 0 0)` | `oklch(25% 0.006 290)` | the search field, the idea cover behind a picture, the office card |
| `--text` | `oklch(24% 0.006 10)` | `oklch(95% 0.003 90)` | headlines, body, menu |
| `--muted` | `oklch(48% 0.006 285)` | `oklch(73% 0.005 285)` | dates, the second line of captions, form hints |
| `--line` | `oklch(24% 0.006 10)` | `oklch(86% 0.003 90)` | every rule: under labels, between accordion rows, under selects and fields |
| `--red-ink` | `oklch(55.5% 0.19 25)` | `oklch(70% 0.16 25)` | red words on white or dark: chosen items, actions, links in prose, the current header link |
| `--band` | `oklch(26% 0.008 290)` | `oklch(12% 0.006 290)` | the about statement, the portrait panel, the footer strip on careers |
| `--k-watch` | `oklch(38% 0.008 265)` | `oklch(41% 0.008 265)` | the colour of an idea card by its type; Read cards use `--red` |
| `--k-news` | `oklch(60% 0.004 285)` | `oklch(53% 0.004 285)` | the colour of an idea card by its type; Read cards use `--red` |
| `--veil` | `oklch(100% 0 0 / 0.76)` | `oklch(18.5% 0.006 290 / 0.8)` | the layer over the page under an article or form panel |
| `--error` | `oklch(52% 0.2 28)` | `oklch(74% 0.15 28)` | field errors only |
| `--red` | `oklch(62% 0.2 25)` | `oklch(62% 0.2 25)` | the reel, the careers top, the job header, the Read cards, the red bands |
| `--on-red` | `oklch(20% 0.01 20)` | `oklch(20% 0.01 20)` | small text on red; the wordmark on red is white |
| `--band-text` | `oklch(97% 0 0)` | `oklch(97% 0 0)` | the about statement, the portrait panel, the footer strip on careers |
| `--k-listen` | `oklch(67% 0.15 20)` | `oklch(67% 0.15 20)` | the colour of an idea card by its type; Read cards use `--red` |
<!-- generated:colors:end -->

`--line` is the text colour itself, not a pale grey: rules in this style are firm and black, one pixel. The red bands keep their colour in dark mode; only the canvas, the charcoal and the inks change.

## Typography

- Serif: **Newsreader**, variable, weights 400 to 600, with its italic. The wordmark (500), the reel wordmark (clamp 72 to 196px), the manifesto and the about statement (clamp 30 to 60px, line-height 1.08), panel titles (34 to 60px), card and caption titles (21 to 30px), portrait names (24px), the pull quote, and every **chosen state in red italic** (the current menu link at 17px, the pressed filter at 18px, the selected capability, "Clear search", "Send another").
- Sans: **Archivo**, variable weight. The menu (16px), body (16px at 1.3, prose at 1.45), section labels (24px, regular, ruled underneath), small labels (13px), the job title (30 to 44px, regular, uppercase in the template) and the outlined capitals (weight 700, clamp 56 to 224px, line-height 0.92, a 1.25px stroke and no fill).
- No bold headlines. Weight comes from size and from the serif; the sans stays at 400 except in the outline and the prose subheads (700, 14px).
- Sentence case everywhere except the outlined word and the job title. No tracked capitals, no eyebrows.

## Layout

- Full-width canvas with 32px side padding (16px below 760px); content blocks max out at 1376px. The gap between tiles and cards is 20px.
- The header is 112px tall on desktop, 64px at 900px and below, fixed, in three columns: menu links left, the wordmark centred, Contact and the theme toggle right. Below 900px the links collapse into a Menu button that opens a full-screen sheet with 44px sans links.
- Sections start with a 24px label ruled underneath, flush left, never centred. Statements are centred in a column of about 1150px.
- Work is a justified mosaic: each tile's width is its picture's aspect ratio (`--a`) times the row height, so rows fill the width with no gaps and no cropping. Phones show one column at natural ratio.
- Ideas sit in a five-column grid of tall coloured cards (26 by 31); services and offices in three columns of accordions; portraits in five columns at 4 by 5. Grids drop to four, three, then one or two columns as the screen narrows.

## Elevation & Depth

No shadows, no radius anywhere: pictures, cards, fields, panels and the veil are all square-cornered. Depth comes from overlap only: an article or form panel rises over the page it came from, which stays visible under a pale veil; the portrait panel opens in the grid as a charcoal block beside the person or below on narrow grids. The header takes the colour of the band beneath it (red, charcoal, transparent over the fade, or white) so it never looks like a separate bar.

## Signature elements

1. **The red reel.** A full-screen coral field with a five-by-four grid of small pictures of the work, each drifting slightly, and the wordmark in a huge white serif across the middle. Scrolling shrinks the wordmark and docks it exactly onto the header wordmark.
2. **The manifesto and the fade.** One sentence of belief in a large serif on red, then the background fades from red to white over a screen height before the work begins.
3. **The justified mosaic.** Work pictures at their own proportions in full-width rows, captions (title in serif, client in sans) appearing over the picture on hover.
4. **Red italic serif for "chosen".** The current page in the menu, the pressed filter, the selected capability and every action word switch from sans to red italic serif. It is the one habit that ties every page together.
5. **Ruled labels and hairline accordions.** 24px sans labels with a black rule underneath; rows of services and offices separated by black hairlines, each ending in a plus that turns a quarter into a cross when open.
6. **Story colours.** Idea cards are flat tall blocks in four colours by type (Read red, Watch slate, Listen pink, News grey), white type, the kind and date small at the top and the title in serif at the bottom.
7. **Outlined capitals.** One word, set huge in heavy sans with only its outline drawn, over the red careers band and before the roles list.

## Components

- **Header.** Grid of three columns; links 16px sans, the current one red italic serif; the wordmark 40px serif in coral `--red` (white on red), large enough to pass contrast as large text while the small links stay in `--red-ink`; `data-mode` set from the band beneath (`[data-hdr]` on each band).
- **Menu sheet.** Full screen, background `--bg`, 44px sans links, the current one red italic; Escape and the close button return focus to Menu.
- **Tile.** Link with picture and a caption (serif title, sans client) that fades in over a dark gradient on hover and focus; the picture grows 3.5 percent.
- **Search toggle.** A magnifier that opens an underlined field across the work page; results filter as you type; "Clear search" in red italic.
- **Case bar.** The case title and client on one line under the header, Info on the right; Info opens a drawer with overview, what happened, capability, office and year.
- **Chooser.** A centred line of capability names in 22px sans; the chosen one turns red italic serif; the content below swaps without leaving the page.
- **Accordion row.** Full-width button, 22px sans title left and a plus right, a hairline under each row; open, the title turns red italic serif and the body shows 14px text and an underlined link.
- **Portrait card.** A 4 by 5 portrait; on hover a red overlay with the name in serif, the title in italic and a plus; a click opens the charcoal panel with a short biography in the same row, right beside the person, when the grid has four or more columns (the person keeps the last column or moves to the first and the rest reflow), or as a full row below it on narrower grids. Until real photographs arrive, the card shows the person's initials in grey serif on pale grey.
- **Idea card.** Tall block in its story colour, kind and date at the top, serif title at the bottom; a click opens the article panel over the list.
- **Panel.** A white sheet up to 966px wide, centred over the veiled page with a one-pixel rule round it (a plain page on phones), a close button, a title in large serif and the content.
- **Filters.** A row of words (All, Read, Watch, Listen, News); the pressed one red italic serif.
- **Underlined select.** Label in 13px sans above, the value in 16px sans with a single rule under it and a chevron; four of them filter the roles.
- **Role row.** Title, agency and city in three columns plus an arrow, 14px, a hairline under each, the whole row a link that turns red on hover.
- **Fields.** Label above, a single bottom rule, no box; errors float under the field in `--error`; the action is a 22px red word with a rule under it and an arrow.
- **Footer.** One quiet 13px line: privacy and cookies on the left; subscribe, contact, offices and the copyright on the right.

## Do's and Don'ts

- Do keep red in big flat fields and small type. Don't use it for borders, icons or medium-sized buttons.
- Do let the work fill the page at its own proportions. Don't crop pictures to a uniform grid or frame them.
- Do use red italic serif for every chosen state. Don't add underlines, pills or background fills for selection.
- Do keep every rule black and one pixel. Don't use pale grey dividers or cards with shadows.
- Don't add a filled button anywhere. Actions are words.
- Don't centre labels or put text in all caps except the outlined word and the job title.

## Voice

Confident, short and plain, like a creative director talking to a client: one idea per sentence, verbs first, no jargon. Statements are beliefs ("Work that people choose to remember"), case lines are outcomes in plain numbers, and labels are two or three words. Invite rather than sell: "Start a conversation", "See every role", "Read the essay".
