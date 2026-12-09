---
# Values below are generated from references/tokens (W3C DTCG 2025.10): edit the tokens, then run the generator. name and description are written by hand.
version: alpha
name: "Pocket Comet"
description: "A bright white page with one signal red, a red tab holding the wordmark at the top left, semibold titles over light body text, rounded cards with small coloured tags, product cards under a red platform strip, full-width red and graphite bands on shop pages, and a red footer band."
colors:
  primary: "{colors.light.accent}"
  on-primary: "{colors.light.accent-text}"
  surface: "{colors.light.surface}"
  on-surface: "{colors.light.text}"
  palette:
    indigo-250: "oklch(25% 0.07 255)"
    indigo-340: "oklch(34% 0.09 255)"
    indigo-420: "oklch(42% 0.16 272)"
    indigo-460: "oklch(46% 0.17 272)"
    indigo-500: "oklch(50% 0.17 272)"
    indigo-520: "oklch(52% 0.16 272)"
    indigo-760: "oklch(76% 0.11 272)"
    neutral-0-a10: "oklch(0% 0 0 / 0.1)"
    neutral-0-a20: "oklch(0% 0 0 / 0.2)"
    neutral-0-a28: "oklch(0% 0 0 / 0.28)"
    neutral-0-a45: "oklch(0% 0 0 / 0.45)"
    neutral-0-a60: "oklch(0% 0 0 / 0.6)"
    neutral-125: "oklch(12.5% 0 0)"
    neutral-150-a50: "oklch(15% 0 0 / 0.5)"
    neutral-185: "oklch(18.5% 0 0)"
    neutral-225: "oklch(22.5% 0 0)"
    neutral-270: "oklch(27% 0 0)"
    neutral-300: "oklch(30% 0 0)"
    neutral-330: "oklch(33% 0 0)"
    neutral-405: "oklch(40.5% 0 0)"
    neutral-460: "oklch(46% 0 0)"
    neutral-520: "oklch(52% 0 0)"
    neutral-550: "oklch(55% 0 0)"
    neutral-720: "oklch(72% 0 0)"
    neutral-780: "oklch(78% 0 0)"
    neutral-890: "oklch(89% 0 0)"
    neutral-910: "oklch(91% 0 0)"
    neutral-920: "oklch(92% 0 0)"
    neutral-945: "oklch(94.5% 0 0)"
    neutral-970: "oklch(97% 0 0)"
    neutral-972: "oklch(97.2% 0 0)"
    neutral-1000: "oklch(100% 0 0)"
    neutral-1000-a18: "oklch(100% 0 0 / 0.18)"
    orange-450: "oklch(45% 0.18 27)"
    orange-480: "oklch(48% 0.2 27)"
    orange-500-a35: "oklch(50% 0.2 28 / 0.35)"
    orange-535: "oklch(53.5% 0.22 28)"
    orange-540: "oklch(54% 0.21 28)"
    orange-575: "oklch(57.5% 0.235 28)"
    orange-575-a20: "oklch(57.5% 0.235 28 / 0.2)"
    orange-720: "oklch(72% 0.16 25)"
    orange-950: "oklch(95% 0.02 28)"
    purple-500: "oklch(50% 0.2 318)"
    purple-520: "oklch(52% 0.19 318)"
  light:
    bg: "{colors.palette.neutral-1000}"
    surface: "{colors.palette.neutral-972}"
    surface-2: "{colors.palette.neutral-945}"
    text: "{colors.palette.neutral-405}"
    text-strong: "{colors.palette.neutral-270}"
    text-muted: "{colors.palette.neutral-520}"
    border: "{colors.palette.neutral-890}"
    border-strong: "{colors.palette.neutral-780}"
    accent: "{colors.palette.orange-575}"
    accent-deep: "{colors.palette.orange-480}"
    link: "{colors.palette.orange-535}"
    indigo: "{colors.palette.indigo-500}"
    indigo-text: "{colors.palette.indigo-460}"
    violet: "{colors.palette.purple-500}"
    ink: "{colors.palette.neutral-270}"
    event: "{colors.palette.indigo-340}"
    band: "{colors.palette.neutral-550}"
    focus: "{colors.palette.orange-535}"
    accent-text: "{colors.palette.neutral-1000}"
    ink-text: "{colors.palette.neutral-920}"
  dark:
    bg: "{colors.palette.neutral-185}"
    surface: "{colors.palette.neutral-225}"
    surface-2: "{colors.palette.neutral-270}"
    text: "{colors.palette.neutral-910}"
    text-strong: "{colors.palette.neutral-970}"
    text-muted: "{colors.palette.neutral-720}"
    border: "{colors.palette.neutral-330}"
    border-strong: "{colors.palette.neutral-460}"
    accent: "{colors.palette.orange-540}"
    accent-deep: "{colors.palette.orange-450}"
    link: "{colors.palette.orange-720}"
    indigo: "{colors.palette.indigo-520}"
    indigo-text: "{colors.palette.indigo-760}"
    violet: "{colors.palette.purple-520}"
    ink: "{colors.palette.neutral-125}"
    event: "{colors.palette.indigo-250}"
    band: "{colors.palette.neutral-300}"
    focus: "{colors.palette.orange-720}"
    accent-text: "{colors.palette.neutral-1000}"
    ink-text: "{colors.palette.neutral-920}"
typography:
  display:
    fontFamily: "Lexend"
    fontSize: 2.375rem
  h1:
    fontFamily: "Lexend"
    fontSize: 2.375rem
  h2:
    fontFamily: "Lexend"
    fontSize: 1.75rem
  h3:
    fontFamily: "Lexend"
    fontSize: 1rem
  body:
    fontFamily: "Lexend"
    fontSize: 1rem
  small:
    fontFamily: "Lexend"
    fontSize: 0.8125rem
rounded:
  card: 12px
  control: 8px
  media: 12px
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
  "9": 80px
---

## Overview

The look in one sentence: a bright white page with one signal red, a red tab holding the wordmark at the top left, semibold titles over light body text, rounded cards with small coloured tags, product cards under a red platform strip, full-width red and graphite bands on shop pages, and a red footer band.

## Colors

All values live as CSS custom properties on `:root` (light), on `:root[data-theme="dark"]` and in the `prefers-color-scheme` block of `assets/template.html`, and as W3C design tokens in `references/tokens/`. Change them there, never inline.

<!-- generated:colors:start -->
| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--bg` | `oklch(100% 0 0)` | `oklch(18.5% 0 0)` | the page, cards, the buy card, buttons on bands |
| `--surface` | `oklch(97.2% 0 0)` | `oklch(22.5% 0 0)` | promo strip, filter panel, perk tiles, help band, round icon buttons / image wells |
| `--surface-2` | `oklch(94.5% 0 0)` | `oklch(27% 0 0)` | promo strip, filter panel, perk tiles, help band, round icon buttons / image wells |
| `--text` | `oklch(40.5% 0 0)` | `oklch(91% 0 0)` | body and headings / big list titles / dates, captions, fine print |
| `--text-strong` | `oklch(27% 0 0)` | `oklch(97% 0 0)` | body and headings / big list titles / dates, captions, fine print |
| `--text-muted` | `oklch(52% 0 0)` | `oklch(72% 0 0)` | body and headings / big list titles / dates, captions, fine print |
| `--border` | `oklch(89% 0 0)` | `oklch(33% 0 0)` | card outlines, section rules, spec rows / field outlines |
| `--border-strong` | `oklch(78% 0 0)` | `oklch(46% 0 0)` | card outlines, section rules, spec rows / field outlines |
| `--accent` | `oklch(57.5% 0.235 28)` | `oklch(54% 0.21 28)` | every red fill: brand tab, platform strips, buttons, tags, bands, plan headers, the footer band |
| `--accent-deep` | `oklch(48% 0.2 27)` | `oklch(45% 0.18 27)` | every red fill: brand tab, platform strips, buttons, tags, bands, plan headers, the footer band |
| `--link` | `oklch(53.5% 0.22 28)` | `oklch(72% 0.16 25)` | red used as text: links, nav glyphs, "Read more", hearts, footer links, errors |
| `--indigo` | `oklch(50% 0.17 272)` | `oklch(52% 0.16 272)` | utility actions ("Load more"), demo and pre-order tags / help links and topic buttons |
| `--indigo-text` | `oklch(46% 0.17 272)` | `oklch(76% 0.11 272)` | utility actions ("Load more"), demo and pre-order tags / help links and topic buttons |
| `--violet` | `oklch(50% 0.2 318)` | `oklch(52% 0.19 318)` | update and add-on tags |
| `--ink` | `oklch(27% 0 0)` | `oklch(12.5% 0 0)` | graphite bands, the footer base bar |
| `--event` | `oklch(34% 0.09 255)` | `oklch(25% 0.07 255)` | the showcase band, taken from the colour of the event's key art |
| `--band` | `oklch(55% 0 0)` | `oklch(30% 0 0)` | the band behind the product buy card (or the title's own dark colour) |
| `--focus` | `oklch(53.5% 0.22 28)` | `oklch(72% 0.16 25)` | focus rings |
| `--accent-text` | `oklch(100% 0 0)` | `oklch(100% 0 0)` | every red fill: brand tab, platform strips, buttons, tags, bands, plan headers, the footer band |
| `--ink-text` | `oklch(92% 0 0)` | `oklch(92% 0 0)` | graphite bands, the footer base bar |
<!-- generated:colors:end -->

Red is the main interface colour and does all the pointing. Indigo and violet appear only in small doses: tags on cards and the one utility button that loads more. Everything else is white, neutral greys and graphite, so the game art brings the colour. Two reds exist because red text needs a little more contrast than a red fill: fills use `--accent`, text uses `--link`.

Text is never pure black. Headings use the same graphite as body text; only big list titles go one step darker.

## Typography

- **Lexend** for everything: a wide, open geometric sans on a variable weight axis. Its round, generous letters keep the page friendly without a novelty font.
- Body 16px at weight 300 with a 1.45 line height. Light body text is part of the look; raise it to 400 only for CJK.
- Headings 600, never heavier. List page titles (shop, news) 28 to 38px, product, article and 404 titles 24 to 28px, section titles 22 to 28px, card titles 15 to 16px, footer column titles 18px.
- Letter-spacing stays normal everywhere and nothing is set in capitals: tags, strips, labels and dates are sentence case.
- Dates are numeric month, day and year with slashes, `03/14/27`, in tabular figures, on cards, rows and article meta. Write long dates ("April 3") inside sentences.
- There is no display size: the largest text on a page is a 38px list title or a 38px band title.

## Layout

- Page width 1280px (1380px on the home page) plus a fluid 16 to 40px gutter (`.wrap`); promo, news, article and plans sit in a narrower 1120px column (`.wrap.narrow`), the article in 640px. The header runs full width with the brand tab flush to the left edge of the window; the spotlight runs edge to edge.
- Home sections are 32 to 48px tall paddings separated by a 1px hairline (`.rule`). Shop pages switch to full-width bands: red with white text and white buttons, then graphite. The help band and the 404 band are light grey with a scalloped edge.
- Grids: four columns for products, news and worlds on desktop, three and two below; the featured and product rails scroll sideways with a grey arrow tab at the edge.
- Radius: 8px for buttons and fields, 999px only for filter chips, the search pill and the outlined sign-up pill, 12px for cards, banners and pictures, 6px for the top of a platform strip. Full-bleed heroes and bands are square.
- Cards are flat with a hairline at rest. Raised panels (the buy card, plan cards, the success card) carry a soft shadow; cards lift their shadow on hover.

## Signature elements

Keep at least five on the home page, and the brand tab, the red buttons and the footer band on every page.

1. **The red brand tab.** The white header starts with a solid red block, flush to the left edge and the full height of the header, holding a small white mark and the wordmark in 600. Nav links follow with a small red glyph before each label; at the right sit a grey search pill, round icon buttons and a red-outlined sign-up pill. On phones the whole header turns red.
2. **The full-width spotlight.** One slide per story, edge to edge at about 16:5, the caption in large muted semibold text under it with an age box at the right, then a centred row of small square tiles and a round red pause button. The current tile gets a dark ring.
3. **Red 8px buttons.** 48px tall, 18px semibold, white text. On red and graphite bands they turn white with red text; "Load more" is the only indigo button.
4. **Rounded cards with small tags.** Featured cards: a picture, a two-line title, one 20px tag in red, violet or indigo, and a category line with a 2px red bar on its left.
5. **Product cards under a red platform strip.** A red strip across the top of the picture names the platforms or the range, then a square picture, the title, the date, tags, the price (sale prices with the old price struck through and a red percent tag), the category with a glyph and a red outlined heart.
6. **News cards with "Read more".** A rounded picture, a small red glyph for the category and the date, a semibold title, a two-line excerpt on big cards, and a red underlined "Read more".
7. **Shop bands.** A red band with two featured titles and white buttons, then a graphite band with small cards, before the filter panel and the grid.
8. **Plan cards.** A red header bar with the plan name centred, a red art block next to prices and a red button, then a grid of light grey perk tiles. The page title above is centred on a short red rule.
9. **The footer.** A full-width red band with the white mark and wordmark centred, then link columns divided by thin vertical rules with semibold titles and red links, a row of solid dark grey 26px social glyphs, and a graphite base bar with the copyright, legal links and the language.
10. **The phone dock.** Below 960px a white floating pill at the bottom of the screen with five icon-only destinations (each with an `aria-label`) and a big red circle in the middle for the main one.

## Components

- **Header:** see signature 1. The current nav link gets a 3px red underline. Below 1120px the search pill shrinks to its icon, below 1060px the sign-up pill too; below 960px only the brand and the theme toggle stay, and the dock takes over.
- **Promo strip:** a light grey bar under the header on shop pages with one or two short lines, each after a small red glyph.
- **Breadcrumbs:** centred, 12px grey, separated by `>`.
- **Art row and type band:** list pages open with four rounded square pictures between the breadcrumbs and the title; a light grey band with scalloped edges holds a row of red line icons to browse by type.
- **Buttons:** `.btn` red, `.btn.white` on bands, `.btn.indigo` for "Load more", `.btn.outline` for a quiet second action (indigo on help pages), `.btn.small` 40px, `.btn.block` full width. Buttons go full width in promo rows on phones. They press to 97%.
- **Tags and chips:** `.tag` is a 20px rounded label (`.indigo`, `.violet`, `.grey`). Filter chips are 40px pills with a red outline and red text that fill red when pressed; shortcut chips are filled red from the start.
- **Promo block:** a title, a wide rounded banner (a red flag panel with the mark can sit at its left), then one semibold line and a red button on the same row, and fine print in 12px grey.
- **Worlds grid:** rounded square art with the name under it.
- **Rails:** a sideways scroller with grey translucent arrow tabs on the edges that appear only when there is more to see.
- **Shop list:** a light grey filter panel (clear all, search, groups that fold open with checkboxes), the result count and a sort select above a four-column grid, "Load more" under it, then a row of white shortcut cards with red glyphs.
- **Product page:** a mid-grey band behind a raised white buy card: the gallery with the platform strip on top, an indigo demo tag and thumbnails underlined in red when active, and the buy box (category line, title, meta tags, edition select with a round red chevron, price and heart, a full-width red button, fine print, a red text link with a glyph). Then a description with bullets, a "Details" spec table (glyph, label, value, hairlines) and a related-titles rail.
- **Article:** a "News" bar with a link to all news, a light grey band behind the top of the picture, a 640px column with the date and a red button on one row, a 24px title, prose with plain bullets, product rows (picture with strip, name, price, heart, red button) and a "More news" grid.
- **Showcase:** a full-width band in the event's colour with the title centred, a video frame with a white border and a red play disc, filter chips and white event cards (picture, title, time and place with red glyphs, a red button).
- **Forms:** 14px semibold labels above 48px fields with a 1px grey outline and 8px radius; focus turns the outline red with a soft red halo. Selects end in a round red chevron. Checkboxes sit in outlined 8px boxes. Errors float under the field in red with a small red "!" disc, so the layout never moves. The success state is a raised card with a red round check.
- **Support:** a light grey band with a scalloped bottom edge holding the title, a search field and topic buttons outlined in indigo; topic cards with a line glyph, an indigo link and a short line with a grey bar; FAQ rows with a red chevron that turns when open; a shortcuts card and a "Can't find it?" card with an indigo outlined button.

## Do's and Don'ts

- Do keep the page white and let the art bring colour. Use indigo and violet only for tags and "Load more"; don't give sections their own colours except the red and graphite shop bands and an event's own band.
- Do use red underlined "Read more" links and chevrons in lists. Don't add arrow dots or circles after links.
- Do keep titles at 600 and body at 300. Don't use 800 or 900, capitals or letter-spacing.
- Do write dates as `03/14/27`. Don't mix date formats in cards.
- Do round cards, pictures, buttons and fields. Leave full-bleed heroes and bands square.
- Do separate home sections with a hairline. Don't centre section titles, except the plans title on its short red rule.
- Don't add emoji, icon fonts, glassmorphism, neon or dark-by-default.

## Voice

Warm, plain and a little excited, written for families: short sentences, concrete facts (dates, prices, places, ages), no hype words ("epic", "insane", "revolutionary"). An exclamation mark is fine in a short friendly line ("Off the map!", "Thanks, you're signed up!"), not in every title. Titles say what it is ("Lantern Lake is out now", "Join a play-test"); tags are one or two words. Speak to players and parents as "you" and to the studio as "we". Say what something costs and who it is for.
