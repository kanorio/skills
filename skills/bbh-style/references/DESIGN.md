---
# Values below are generated from references/tokens (W3C DTCG 2025.10): edit the tokens, then run the generator. name and description are written by hand.
version: alpha
name: "Odd Current"
description: "The look in one line: near-black pages and white case-study pages, every page title set in heavy extra-wide capitals, section heads in condensed capitals, small plain grotesque for everything else, and a row of grey square tiles as the only navigation."
colors:
  primary: "{colors.dark.paper-surface}"
  on-primary: "{colors.dark.tile-fg}"
  surface: "{colors.dark.ink-surface}"
  on-surface: "{colors.dark.ink-fg}"
  palette:
    neutral-0: "oklch(0% 0 0)"
    neutral-0-2: "#000000"
    neutral-0-a28: "oklch(0% 0 0 / 0.28)"
    neutral-0-a35: "oklch(0% 0 0 / 0.35)"
    neutral-0-a50: "oklch(0% 0 0 / 0.5)"
    neutral-0-a55: "oklch(0% 0 0 / 0.55)"
    neutral-155: "oklch(15.5% 0 0)"
    neutral-215: "oklch(21.5% 0 0)"
    neutral-310: "oklch(31% 0 0)"
    neutral-460: "oklch(46% 0 0)"
    neutral-480: "oklch(48% 0 0)"
    neutral-500: "oklch(50% 0 0)"
    neutral-660: "oklch(66% 0 0)"
    neutral-820: "oklch(82% 0 0)"
    neutral-830: "oklch(83% 0 0)"
    neutral-860: "oklch(86% 0 0)"
    neutral-870: "oklch(87% 0 0)"
    neutral-880: "oklch(88% 0 0)"
    neutral-945: "oklch(94.5% 0 0)"
    neutral-946: "oklch(94.6% 0.003 95)"
    neutral-946-a55: "oklch(94.6% 0 0 / 0.55)"
    neutral-946-a95: "oklch(94.6% 0 0 / 0.95)"
    neutral-950: "oklch(95% 0 0)"
    neutral-992: "oklch(99.2% 0 0)"
    neutral-1000: "oklch(100% 0 0)"
    orange-660: "oklch(66% 0.2 28)"
    orange-700: "oklch(70% 0.19 28)"
  light:
    ink-bg: "{colors.palette.neutral-992}"
    ink-fg: "{colors.palette.neutral-155}"
    ink-mute: "{colors.palette.neutral-480}"
    ink-line: "{colors.palette.neutral-860}"
    ink-surface: "{colors.palette.neutral-945}"
    paper-bg: "{colors.palette.neutral-946}"
    paper-fg: "{colors.palette.neutral-155}"
    paper-mute: "{colors.palette.neutral-460}"
    paper-line: "{colors.palette.neutral-820}"
    paper-surface: "{colors.palette.neutral-992}"
    black: "{colors.palette.neutral-0}"
    white: "{colors.palette.neutral-1000}"
    tile-bg: "{colors.palette.neutral-946-a95}"
    tile-hover: "{colors.palette.neutral-880}"
    tile-active: "{colors.palette.neutral-830}"
    tile-fg: "{colors.palette.neutral-155}"
  dark:
    ink-bg: "{colors.palette.neutral-155}"
    ink-fg: "{colors.palette.neutral-1000}"
    ink-mute: "{colors.palette.neutral-660}"
    ink-line: "{colors.palette.neutral-310}"
    ink-surface: "{colors.palette.neutral-215}"
    paper-bg: "{colors.palette.neutral-1000}"
    paper-fg: "{colors.palette.neutral-155}"
    paper-mute: "{colors.palette.neutral-500}"
    paper-line: "{colors.palette.neutral-870}"
    paper-surface: "{colors.palette.neutral-950}"
    black: "{colors.palette.neutral-0}"
    white: "{colors.palette.neutral-1000}"
    tile-bg: "{colors.palette.neutral-946-a95}"
    tile-hover: "{colors.palette.neutral-880}"
    tile-active: "{colors.palette.neutral-830}"
    tile-fg: "{colors.palette.neutral-155}"
typography:
  display:
    fontFamily: "Archivo"
    fontSize: 200px
  h1:
    fontFamily: "Archivo"
    fontSize: 136px
  h2:
    fontFamily: "Archivo"
    fontSize: 100px
  h3:
    fontFamily: "Archivo"
    fontSize: 70px
  body:
    fontFamily: "Hanken Grotesk"
    fontSize: 22px
  small:
    fontFamily: "Hanken Grotesk"
    fontSize: 19px
rounded:
  card: 0px
  control: 0px
  media: 0px
spacing:
  "1": 2px
  "2": 10px
  "3": 16px
  "4": 28px
  "5": 32px
  "6": 64px
  "7": 120px
  "8": 220px
---

## Overview

The look in one line: near-black pages and white case-study pages, every page title set in heavy extra-wide capitals, section heads in condensed capitals, small plain grotesque for everything else, and a row of grey square tiles as the only navigation.

## Colors

<!-- generated:colors:start -->
<!-- generated:colors:end -->

All values live in `references/tokens/` and as custom properties at the top of the template.

- **Two page tones, not one background.** Every view carries `data-tone="ink"` or `data-tone="paper"`. Ink is near-black `oklch(15.5% 0 0)` with white text; paper is white with near-black text. Home, about, offices, an office, news, careers, contact and 404 are ink; the work list, a case study, an article and legal are paper. The body takes the tone of the active view, so a visitor moves between dark rooms and white rooms.
- **Light theme.** The toggle keeps the alternation: ink pages turn white, paper pages turn a faint warm grey `oklch(94.6% 0.003 95)`. The footer and the tiles look the same in both themes.
- **Tile grey** `oklch(94.6% 0 0 / 0.95)` with near-black text is the one control colour: header tiles, the open menu, filter panels and the form button. Hover darkens it to `oklch(88% 0 0)`, the current page to `oklch(83% 0 0)`.
- **Footer black** `oklch(0% 0 0)` is a step darker than the ink pages, so the footer reads as the floor of the site.
- **No accent hue.** The interface is black, white and grey. All colour comes from the pictures. The only other colour is the error red on form fields.
- **Muted text** is a mid grey (`oklch(66% 0 0)` on ink, `oklch(50% 0 0)` on paper) for the second line of captions, stat labels, form labels and dates.
- **Radius 0** on everything: tiles, cards, pictures, inputs, buttons, panels. Round shapes appear only as the 4px bullet dot before text links.
- **No shadows** in the interface. The one exception is the poster mock-up on a case study, where a soft drop shadow lifts the printed piece off the wall.

## Typography

Two families, both open source and bundled in `assets/fonts/`:

- **Archivo** (variable width 62 to 125 and weight 100 to 900) carries every display line. It is used at two widths only:
  - **Wide** (`font-stretch: 125%`, weight 900, uppercase, line-height 0.86, letter-spacing about -0.005em): page titles, the home statement (larger again, at line-height 0.8), section heads on the home page, the footer name, stat numbers, case titles and the room tiles. Clocks use a slightly narrower 112% so a city code and a time fit a third of the page.
  - **Condensed** (`font-stretch: 62%`, weight 800, uppercase, line-height 0.95): section heads inside a page ("Our rooms", "The Shallows"), the about manifesto, the office list (about twice the section-head size), people's names, accordion rows and the form's success line.
- **Hanken Grotesk** at 400 (500 for the nav and lead lines) for all reading text, with letter-spacing -0.02em and line-height 1.2. Never bold inside paragraphs except a single strong line in an article.

| Role | Size at 1440px | Token |
|---|---|---|
| Home statement | 147px wide caps (10.2vw), line-height 0.8 | `display` |
| Page title | 104px wide caps | `h1` |
| Office list (condensed) | 150px (10.4vw) | none, set on `.city-list` |
| Section head (condensed) | 75px | `h2` |
| Case title, stat numbers | 54px wide caps | `h3` |
| Clock (code + time) | 66px at 112% width | `clock` |
| Lead lines, opening names | 28px | `lead` |
| Body, captions | 21px | `body` |
| Small (case text, addresses, links) | 18px | `small` |
| Micro (years, stat labels) | 10 to 12px, tracking 0.06em | `micro` |

All sizes scale with the viewport (`clamp()` with `vw`), so a 1440 screen and a 390 phone keep the same proportions. Titles stay short (one to four words a line) so they can be this large; on phones the wide caps drop to 38px and still fit "DISPATCHES" on one line.

## Layout

- **Edge padding** 32px at 1440 (`--pad`), **gutter** 16px (`--gap`). Grids run edge to edge inside that padding: two columns of 4:3 pictures for work, three columns of 4:5 pictures for news, three columns for clocks, services and rooms, four for openings.
- **Titles sit high and alone.** Inner pages start with the title centred about 120px below the top, then a large gap (`--sp-l`, about 120px) before content. The work list is the exception: one word stretched edge to edge with the filters right under it.
- **Vertical rhythm is generous and uneven on purpose**: about 220px around the home statement, about 120px between sections, 28px from a section head to its grid.
- **No containers or cards with borders** around text. Grouping comes from space, hairlines (case meta rows, accordions, the rule above openings) and the page tone.

## Signature elements

1. **The tile header.** A row of light grey squares in the top-left corner: the logo tile (a black mark centred in a 90px square), then a menu tile with three lines. On the home page the row expands into the logo tile, a three-by-two grid of half-height link cells and a wide wordmark tile, and it floats at the vertical middle of the hero until scrolling docks it at the top; once the reel has scrolled away it folds back to the logo tile and the menu tile, and unfolds again when the reel returns. Opening the menu on any other page unfolds the same grid next to the logo tile and lays a frosted grey veil over the page. The tiles are sticky; there is no other header bar. On narrow phones the half-size theme tile and the close tile step down below the row so no tile ever covers a link cell.
2. **Extra-wide capitals for every page title,** centred, white on ink or black on paper, at 7.24vw. The work list title is stretched to the full width of the page.
3. **Office clocks.** Each office is a city code over its live local time in wide capitals ("LIS / 10:43 PM"), with the address in small type and a bullet link underneath. They appear on the home page and, with emails and phone numbers, on the contact page.
4. **Two-line captions** under every picture: the client in body text, the project in muted grey. No overlay text on thumbnails.
5. **The black footer** with a white logo tile, one small line of links and the company name in wide capitals on two lines, fitted to the full width; the page edge cuts through the second line, leaving about 28 percent of the viewport height visible on a 1440 screen.

## Components

- **Tile** (`.tile`): 90px square at every width (rows of the link grid are half height, 44px). Grey fill, black icon or text, 2px gaps between tiles show the page behind.
- **Bullet link** (`.dot-link`): small text preceded by a 4px dot ("All work", "Office details", "View"). `.plus-link` swaps the dot for a "+" ("View more", "More dispatches"). Underline only on hover and focus.
- **Work card** (`.card`): 4:3 picture, then client and project on two lines. The picture scales up 3.5% on hover over 900ms.
- **Filter button** (`.filter-btn`): small text with a chevron; opens a grey panel of options under it. The chosen value appears after the label ("Service: Film"). A "Clear" text button appears when anything is chosen.
- **Case study**: full-bleed 16:9 hero, client name in body text, title in wide caps at 54px, then two columns: the story in three short labelled paragraphs on the left and a hairline meta table (Services, Office, Industry, Year) on the right. Three centred stats, a poster mock-up on a grey wall, two close crops, and a full-width "Next project" picture with a condensed caption.
- **Room tile** (`.room`): 2:1 box with a 1px border, an abstract picture filling it and the room's name centred in wide caps.
- **Person card** (`.person`): surface-grey card, square black and white portrait on the left, condensed name, "Role:" and the role in grey, and a plus button that reveals one line of bio. Cards sit in a sideways scroller with arrow buttons under it.
- **Accordion row**: condensed caps label and a plus that turns to a cross, between hairlines.
- **Logo strip**: client marks in the text colour drifting slowly sideways; static and wrapped when motion is reduced.
- **Form**: labels in muted small text above underlined fields, two columns on desktop, a grey tile button ("Send the brief"). Errors float under the field in red and never push the button.

## Do's and Don'ts

### Do

- Keep every title to a few short words so the wide capitals can stay huge.
- Alternate ink and paper by page type, as above, so case studies and articles feel like white galleries between dark rooms.
- Let pictures bring all the colour; use photographs (film stills and product still lifes) with clear subjects, each campaign in its own light and palette.
- Use bullet links and plus links for every secondary action; keep the grey tile for navigation and the one form button.
- Show offices as clocks wherever locations appear.

### Don't

- Don't add a header bar, a logo in the centre or links at the top right. The tiles are the header.
- Don't round any corner, add drop shadows to cards or put borders around text blocks.
- Don't set body text in the display face or titles in the body face.
- Don't put captions on top of thumbnails; captions go underneath.
- Don't introduce a brand accent colour into the interface.

## Voice

Short, confident and a little dry. Titles are statements or nouns in capitals ("Six rooms", "Say hello", "Come make ripples"). Body copy is plain sentences with concrete facts: a year, a number, a city, what changed. Case studies tell the brief, the turn and the result in one or two sentences each. No exclamation marks, no buzzwords, no "we are passionate about".
