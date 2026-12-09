---
# Values below are generated from references/tokens (W3C DTCG 2025.10): edit the tokens, then run the generator. name and description are written by hand.
version: alpha
name: "Tidemark"
description: "Paper white and black ink, tall condensed headlines over bold sans story lists, small monospaced labels in capitals, and black tabs sitting on heavy rules over a ruled, many-column magazine grid."
colors:
  primary: "{colors.light.accent}"
  on-primary: "{colors.light.accent-text}"
  surface: "{colors.light.surface}"
  on-surface: "{colors.light.text}"
  palette:
    indigo-500: "oklch(50% 0.17 252)"
    indigo-750: "oklch(75% 0.13 245)"
    indigo-780: "oklch(78% 0.12 245)"
    lime-900: "oklch(90% 0.2 122)"
    neutral-0-a50: "oklch(0% 0 0 / 0.5)"
    neutral-0-a55: "oklch(0% 0 0 / 0.55)"
    neutral-0-a60: "oklch(0% 0 0 / 0.6)"
    neutral-0-a70: "oklch(0% 0 0 / 0.7)"
    neutral-0-a85: "oklch(0% 0 0 / 0.85)"
    neutral-100: "oklch(10% 0 0)"
    neutral-140: "oklch(14% 0 0)"
    neutral-150: "oklch(15% 0 0)"
    neutral-205: "oklch(20.5% 0 0)"
    neutral-270: "oklch(27% 0 0)"
    neutral-310: "oklch(31% 0 0)"
    neutral-320: "oklch(32% 0 0)"
    neutral-420: "oklch(42% 0 0)"
    neutral-740: "oklch(74% 0 0)"
    neutral-750: "oklch(75% 0 0)"
    neutral-760: "oklch(76% 0 0)"
    neutral-870: "oklch(87% 0 0)"
    neutral-950: "oklch(95% 0 0)"
    neutral-965: "oklch(96.5% 0 0)"
    neutral-970: "oklch(97% 0 0)"
    neutral-1000: "oklch(100% 0 0)"
    orange-510: "oklch(51% 0.2 28)"
    orange-730: "oklch(73% 0.15 28)"
  light:
    bg: "{colors.palette.neutral-1000}"
    surface: "{colors.palette.neutral-965}"
    text: "{colors.palette.neutral-140}"
    text-muted: "{colors.palette.neutral-420}"
    border: "{colors.palette.neutral-870}"
    rule: "{colors.palette.neutral-140}"
    accent: "{colors.palette.indigo-500}"
    accent-text: "{colors.palette.neutral-1000}"
    danger: "{colors.palette.orange-510}"
    footer: "{colors.palette.neutral-140}"
    footer-text: "{colors.palette.neutral-970}"
    footer-muted: "{colors.palette.neutral-760}"
    footer-border: "{colors.palette.neutral-320}"
    mark-line: "{colors.palette.lime-900}"
    band-accent: "{colors.palette.indigo-780}"
  dark:
    bg: "{colors.palette.neutral-150}"
    surface: "{colors.palette.neutral-205}"
    text: "{colors.palette.neutral-950}"
    text-muted: "{colors.palette.neutral-750}"
    border: "{colors.palette.neutral-310}"
    rule: "{colors.palette.neutral-950}"
    accent: "{colors.palette.indigo-750}"
    accent-text: "{colors.palette.neutral-150}"
    danger: "{colors.palette.orange-730}"
    footer: "{colors.palette.neutral-100}"
    footer-text: "{colors.palette.neutral-950}"
    footer-muted: "{colors.palette.neutral-740}"
    footer-border: "{colors.palette.neutral-270}"
    mark-line: "{colors.palette.lime-900}"
    band-accent: "{colors.palette.indigo-780}"
typography:
  display:
    fontFamily: "Sofia Sans Extra Condensed"
    fontSize: 3.375rem
  h1:
    fontFamily: "Sofia Sans Extra Condensed"
    fontSize: 4rem
  h2:
    fontFamily: "Sofia Sans Extra Condensed"
    fontSize: 3rem
  h3:
    fontFamily: "Sofia Sans Extra Condensed"
    fontSize: 1.625rem
  body:
    fontFamily: "Newsreader"
    fontSize: 1.1875rem
  small:
    fontFamily: "Newsreader"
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
  "8": 72px
  "9": 96px
---

## Overview

The look in one sentence: paper white and black ink, tall condensed headlines over bold sans story lists, small monospaced labels in capitals, and black tabs sitting on heavy rules over a ruled, many-column magazine grid.

## Colors

All values live as CSS custom properties on `:root` in `assets/template.html`, and as W3C design tokens in `references/tokens/`. Change them there, never inline. Light is the paper edition and the default (it follows the system setting); dark is the same page printed in reverse, and both are complete.

<!-- generated:colors:start -->
| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--bg` | `oklch(100% 0 0)` | `oklch(15% 0 0)` | the page |
| `--surface` | `oklch(96.5% 0 0)` | `oklch(20.5% 0 0)` | topic chips, the sub-navigation, the well behind pictures while they load; never cards |
| `--text` | `oklch(14% 0 0)` | `oklch(95% 0 0)` | headlines, body copy, icons |
| `--text-muted` | `oklch(42% 0 0)` | `oklch(75% 0 0)` | serif deks (standfirsts), captions, dates, numbers in lists |
| `--border` | `oklch(87% 0 0)` | `oklch(31% 0 0)` | 1px hairlines between stories and columns, the frame of newsletter tiles and buy boxes |
| `--rule` | `oklch(14% 0 0)` | `oklch(95% 0 0)` | 2px heavy rules, tab labels, name tags, filled buttons, pressed chips, the edition strip and the newsletter promo box |
| `--accent` | `oklch(50% 0.17 252)` | `oklch(75% 0.13 245)` | the "Subscribe" link, the subscribe strip above the footer, the focus ring and the reading progress bar; nothing else |
| `--accent-text` | `oklch(100% 0 0)` | `oklch(15% 0 0)` | the "Subscribe" link, the subscribe strip above the footer, the focus ring and the reading progress bar; nothing else |
| `--danger` | `oklch(51% 0.2 28)` | `oklch(73% 0.15 28)` | form errors only |
| `--footer` | `oklch(14% 0 0)` | `oklch(10% 0 0)` | the always-dark surfaces: the footer, the long-read head and the author band |
| `--footer-text` | `oklch(97% 0 0)` | `oklch(95% 0 0)` | the always-dark surfaces: the footer, the long-read head and the author band |
| `--footer-muted` | `oklch(76% 0 0)` | `oklch(74% 0 0)` | the always-dark surfaces: the footer, the long-read head and the author band |
| `--footer-border` | `oklch(32% 0 0)` | `oklch(27% 0 0)` | the always-dark surfaces: the footer, the long-read head and the author band |
| `--mark-line` | `oklch(90% 0.2 122)` | `oklch(90% 0.2 122)` | the single bar inside the brand mark; nowhere else |
| `--band-accent` | `oklch(78% 0.12 245)` | `oklch(78% 0.12 245)` | writers' role lines on the dark author band |
<!-- generated:colors:end -->

The palette is deliberately black, white and gray. Color comes from pictures. Blue is kept for subscribing and for writers' role lines; links inside articles are ink with an underline, and buttons invert rather than turn blue on hover. If a second color starts creeping into labels or headlines, take it out.

Elements painted with `--rule` (tabs, name tags, the strip, the promo box, filled buttons) flip to light-on-dark automatically in the dark theme. That inversion is intended: the tabs stay the loudest thing on the page in both themes. The `--footer` surfaces stay dark in both themes.

## Typography

Three font files, plus the platform's monospace, each with a fixed job:

- **Sofia Sans Extra Condensed** (display), variable weight. The headlines that lead: page, article and review titles, the front-page lead and its secondary stories, picks and most-read lists on the front page, section leads, features and pull quotes. Weight 650, line-height 0.94 to 1.02, `text-wrap: balance`. The wordmark uses 800 with 0.08em tracking.
- **Hanken Grotesk** (sans), variable weight. Every other headline: river, card, desk and search-result headlines (20px, weight 700, line-height 1.2), short notes (16px, 500), newsletter titles and the newsletter page title, author names, article subheads (24 to 34px, 700), the review score, the verdict lists, the buy box, menu rows and every button (12px, 700, capitals, 0.1em tracking). Article and review deks under a left-aligned head are this face at 17 to 18px.
- **Newsreader** (body), weights 400 to 700 with a real italic. Article text at 19px with line-height 1.5 on a 680px measure; serif deks under front-page and card headlines in `--text-muted`; captions; form fields.
- **Monospace labels** (`--mono`: `ui-monospace`, SF Mono, Cascadia Mono, Menlo, Consolas). Kickers, bylines, dates, nav links, tab labels, name tags, chips, credits. 12px, weight 500, capitals, 0.1em tracking; tab labels 13px at 700. It loads no file.

Scale (from `references/tokens/`): display 40 to 54px for page, article, review and guide titles; h1 38 to 64px for the front-page lead and the long read; h2 32 to 48px for section leads and features; h3 24 to 26px for the condensed secondary stories; condensed lists 23px; sans list headlines 20px. Titles are not posters: a category page title is about the size of an article title, and the biggest type on any page is the front-page lead.

Headlines are written in title case, without a final period, and may be long: this style is built for two- and three-line headlines. Labels are short ("Field test", "By Maren Holt", "12 min read").

## Layout

- **Container:** 1312px wide with a 16 to 48px gutter. Long text stops at 680px; rivers stop at 864px.
- **The front page grid:** three columns at 1 : 2.35 : 1 (picks, lead story, most read), separated by 1px vertical hairlines with 24px on each side. Rows of four (`.notes`, `.cards`) use the same hairline dividers. Under 1100px the lead story goes full width with picks and most read in two columns below; under 760px everything is one column.
- **Section pages:** a centered title, then a large lead (two thirds) beside two smaller stories, rows of four cards under tabs, then the river: picture left (300px, 3:2), kicker, sans headline and byline right, a hairline under each row.
- **Article heads:** split in two, words on the left (name tags, section and date; the title; a sans dek; read time and Save), the picture on the right. The long read is the exception: a full-width dark head with everything centered, then a full-width picture.
- **Rhythm:** 72px between front-page blocks, 24px under a tab head, 16 to 24px between stacked stories, each separated by a hairline. The page is dense on purpose; space comes from rules, not from padding.
- **Radius:** square by default. Buttons, fields, chips, tabs, name tags, pictures, tiles, the promo box and the initials tile are square. Three exceptions, each with one job: retailer buy buttons are outlined pills, small status tags on newsletter tiles are pills, and the add and play buttons are circles.
- **Pictures:** 3:2 on the front page, in the river and in feature rows, 16:9 for section leads, cards, videos and the long-read picture, 4:3 in the article head and the review, 1:1 thumbnails in lists and author rows. They are cropped with `object-fit: cover` and never framed.

## Elevation & Depth

- No shadows, no blur, no rounded cards, no gradients in the interface. Structure comes from rules: 1px `--border` hairlines between items and columns, 2px `--rule` heavy rules on top of every content section.
- Filled surfaces: tabs, name tags, the edition strip, the promo box, filled buttons, the gray chips, the blue subscribe strip and the always-dark footer, long-read head and author band, so dark and light bands alternate down a page.
- Framed surfaces, only two: newsletter tiles (1px `--border`) and buy boxes and product boxes (1px `--border` with a 2px `--rule` top).

## Signature elements

Every page keeps the first three; the front page shows most of the rest.

1. **Tabs on heavy rules.** Content sections open with a 2px ink rule across their full width and a small black tab on its left end: white monospace capitals in a box that touches the rule. An optional "More" link or the reel arrows sit at the right end. On front-page desks the tab sits directly on top of the picture instead. Utility groups (newsletter groups, "Up next", "Most popular") use a quieter head: a 1px ink rule with a bold monospace label under it.
2. **Condensed leads, sans lists.** The leading headline of each block is tall and condensed; the stories listed under and beside it are bold grotesque sans. Hover underlines either with a 2px line.
3. **Monospace kickers and bylines.** A short label above every headline (topic or series) and "By Name" below, both in 12px monospace capitals. Dates, read times and credits use the same voice.
4. **Name tags.** On article, review, guide and long-read heads the writers' names sit in small black boxes (white on the dark long-read head) before the section and date.
5. **Ruled columns and the river.** Vertical hairlines between columns and horizontal hairlines between stories, so a dense page still reads as an orderly newspaper grid; inner pages list stories as a river of picture-left rows.
6. **The verdict and the buy box.** Reviews carry a score line ("Rating: 8/10"), a pair of short opposing lists with one-word uppercase heads, and a sticky box of outlined pill buttons, one per retailer.
7. **The edition strip and the dark bands.** A thin black strip above the header with one monospace line, the black newsletter box in the most-read column, and full-width dark heads on the long read and the author page.

## Components

- **Header:** edition strip, then a sticky white bar with a hairline ink border: menu button, wordmark, six section links in monospace, then search, theme toggle, "Newsletters" and the blue "Subscribe". Below 1100px the section links move into the menu; below 560px search moves into the menu too.
- **Menu (`<dialog>`):** slides in from the left, a search field that filters stories as you type (Enter opens the search page), section links as sans rows between hairlines with a small arrow, and secondary monospace links.
- **Lead story (`.lead`):** kicker, h1-size headline, serif dek, byline, 3:2 picture, then two secondary condensed stories side by side under a hairline.
- **List story (`.pick`, `.most li`):** thumbnail and text, or a number and text, separated by hairlines, condensed headlines. **Notes (`.note`):** kicker, 16px sans headline, square thumbnail on the right.
- **Desk (`.desk`):** a tab on the picture, then three sans headlines between hairlines.
- **Card (`.card`):** 16:9 picture, kicker, sans headline, serif dek, byline.
- **River (`.river`):** picture left, kicker, sans headline and byline with date right; square pictures on author pages.
- **Article:** split head with name tags, a 54px title and a sans dek; on wide screens a slim framed column of tools (write a letter, Save) sticks beside the text; caption and credit under the picture; the 680px serif column with sans subheads, a bold capital lead-in on the first words, a pull quote between two heavy rules, inline figures, an author box with an initials tile, topics as plain monospace links; a centered newsletter sign-up; "Read more" cards.
- **Review and guide:** a gray sub-navigation of chips, the left-aligned head, the picture, an affiliate note under a 1px ink rule, the verdict, then the text; a 300px rail holds the sticky buy box (review) or "Most popular" (guide). Guide picks are sans section heads over a product box with pill buttons.
- **Video:** a 16:9 player with a round play button and a duration label, "Up next" beside it, the title, a serif dek, a scrolling transcript in a 1px frame, then a reel of episodes with arrows.
- **Buttons:** square, 48px tall, sans capitals at 700 with 0.1em tracking. Filled ink for the main action, outlined for the rest; on hover a filled button turns into an outline and an outlined one fills with ink. Retailer buttons are outlined pills that fill with ink on hover.
- **Newsletter sign-up (`.band`):** centered label, a bold sans headline, a serif line, one field joined to a black button, the fine print. It closes the front page and sits before "Read more" on articles, reviews and guides.
- **Subscribe strip (`.sub-strip`):** a slim blue bar, at most 880px wide, before the footer on list pages and reviews: the brand mark on the left, one sentence in the middle, an outlined "Subscribe ›" button on the right.
- **Chips and toggles:** square gray chips with monospace labels; pressed fills with ink. Newsletter tiles add with a round plus that fills and turns into a check.
- **Forms:** monospace labels above square fields with a 1px ink border and serif input text. Errors are small red monospace lines that float in reserved space under the field, so nothing moves. Success replaces the form with a block under a heavy rule.
- **FAQ:** rows between hairlines, condensed questions, a plus that turns into a cross.
- **Footer:** dark, centered wordmark and one sentence, four link columns under monospace headings, a legal line, then a line of small print with a row of line icons for the publication's channels.

## Do's and Don'ts

- Do let rules and tabs organize the page. Don't add shadows or rounded cards; frame only newsletter tiles and buy boxes.
- Do keep the page black, white and gray and let the pictures bring color. Don't color headlines or labels.
- Do lead each block with one condensed headline and list the rest in bold sans. Don't set long lists in the condensed face, and don't blow page titles up to poster size.
- Do write long, specific headlines in title case. Don't shrink them to fit; let them wrap.
- Do use monospace capitals for every label. Don't use it for paragraphs or for the main action buttons.
- Do keep every column separated by a hairline. Don't float stories in white space without a rule.
- Don't round anything except the retailer pills, the newsletter status tags and the add and play circles.
- Don't use emoji, icon fonts, filled icon sets, a fourth font file or a second accent color.

## Voice

The voice of a good magazine: specific, curious and calm. Headlines state what happened or what is surprising, with a real noun in them ("The Harbor Town That Voted to Move Back From the Sea"). Deks add the stakes in one or two sentences. Review verdicts are short, concrete and fair. Labels are plain and short. No exclamation marks, no clickbait questions, no "you won't believe", no lorem ipsum. Bylines name real (or clearly placeholder) people; never invent experts, quotes from real people, statistics presented as fact, or awards.
