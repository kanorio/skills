---
# Values below are generated from references/tokens (W3C DTCG 2025.10): edit the tokens, then run the generator. name and description are written by hand.
version: alpha
name: "Overtone"
description: "A white news page whose every head is a flat block of saturated color (electric violet, mint or lime), with poster-tall condensed titles, bold geometric sans headlines over serif text, tiny monospaced capitals, a giant wordmark used as a watermark, and a timeline of short posts running beside the stories."
colors:
  primary: "{colors.light.accent}"
  on-primary: "{colors.light.accent-text}"
  surface: "{colors.light.surface}"
  on-surface: "{colors.light.text}"
  palette:
    lime-910: "oklch(91% 0.2 117)"
    lime-950: "oklch(95% 0.15 116)"
    neutral-0-a35: "oklch(0% 0 0 / 0.35)"
    neutral-0-a40: "oklch(0% 0 0 / 0.4)"
    neutral-0-a45: "oklch(0% 0 0 / 0.45)"
    neutral-0-a55: "oklch(0% 0 0 / 0.55)"
    neutral-190: "oklch(19% 0 0)"
    neutral-190-a25: "oklch(19% 0 0 / 0.25)"
    neutral-190-a35: "oklch(19% 0 0 / 0.35)"
    neutral-235: "oklch(23.5% 0 0)"
    neutral-250: "oklch(25% 0 0)"
    neutral-310: "oklch(31% 0 0)"
    neutral-340: "oklch(34% 0 0)"
    neutral-410: "oklch(41% 0 0)"
    neutral-770: "oklch(77% 0 0)"
    neutral-880: "oklch(88% 0 0)"
    neutral-930: "oklch(93% 0 0)"
    neutral-965: "oklch(96.5% 0 0)"
    neutral-980: "oklch(98% 0 0)"
    neutral-1000: "oklch(100% 0 0)"
    neutral-1000-a16: "oklch(100% 0 0 / 0.16)"
    orange-520: "oklch(52% 0.21 25)"
    orange-730: "oklch(73% 0.16 25)"
    teal-300: "oklch(30% 0.06 172)"
    teal-890: "oklch(89% 0.16 170)"
    teal-930: "oklch(93% 0.1 172)"
    teal-940: "oklch(94% 0.1 172)"
    violet-270: "oklch(27% 0.07 292)"
    violet-350: "oklch(35% 0.2 281)"
    violet-410: "oklch(41% 0.25 281)"
    violet-430: "oklch(43% 0.26 281)"
    violet-490: "oklch(49% 0.29 281)"
    violet-560: "oklch(56% 0.25 281)"
    violet-620-a60: "oklch(62% 0.18 281 / 0.6)"
    violet-940: "oklch(94% 0.035 298)"
  light:
    bg: "{colors.palette.neutral-1000}"
    surface: "{colors.palette.neutral-965}"
    chip: "{colors.palette.neutral-930}"
    text: "{colors.palette.neutral-190}"
    muted: "{colors.palette.neutral-410}"
    border: "{colors.palette.neutral-880}"
    accent: "{colors.palette.violet-490}"
    accent-text: "{colors.palette.neutral-1000}"
    link: "{colors.palette.violet-490}"
    lilac: "{colors.palette.violet-940}"
    danger: "{colors.palette.orange-520}"
    violet: "{colors.palette.violet-490}"
    mint: "{colors.palette.teal-890}"
    lime: "{colors.palette.lime-910}"
    ink: "{colors.palette.neutral-190}"
    paper: "{colors.palette.neutral-1000}"
  dark:
    bg: "{colors.palette.neutral-190}"
    surface: "{colors.palette.neutral-235}"
    chip: "{colors.palette.neutral-310}"
    text: "{colors.palette.neutral-980}"
    muted: "{colors.palette.neutral-770}"
    border: "{colors.palette.neutral-340}"
    accent: "{colors.palette.teal-890}"
    accent-text: "{colors.palette.neutral-190}"
    link: "{colors.palette.teal-890}"
    lilac: "{colors.palette.violet-270}"
    danger: "{colors.palette.orange-730}"
    violet: "{colors.palette.violet-490}"
    mint: "{colors.palette.teal-890}"
    lime: "{colors.palette.lime-910}"
    ink: "{colors.palette.neutral-190}"
    paper: "{colors.palette.neutral-1000}"
typography:
  display:
    fontFamily: "League Gothic"
    fontSize: 10rem
  h1:
    fontFamily: "League Gothic"
    fontSize: 4.0625rem
  h2:
    fontFamily: "League Gothic"
    fontSize: 2.125rem
  h3:
    fontFamily: "League Gothic"
    fontSize: 1.1875rem
  body:
    fontFamily: "Source Serif 4"
    fontSize: 1.1875rem
  small:
    fontFamily: "Source Serif 4"
    fontSize: 0.6875rem
  mono:
    fontFamily: "Geist Mono"
rounded:
  card: 0px
  control: 0px
  media: 0px
  panel: 12px
  pill: 24px
spacing:
  "1": 4px
  "2": 8px
  "3": 12px
  "4": 16px
  "5": 20px
  "6": 24px
  "7": 32px
  "8": 40px
  "9": 48px
  "10": 64px
  "11": 80px
---

## Overview

The look in one sentence: a white news page whose every head is a flat block of saturated color (electric violet, mint or lime), with poster-tall condensed titles, bold geometric sans headlines over serif text, tiny monospaced capitals, a giant wordmark used as a watermark, and a timeline of short posts running beside the stories.

## Colors

All values live as CSS custom properties on `:root` in `assets/template.html`, and as W3C design tokens in `references/tokens/`. Change them there, never inline. Light is the default (it follows the system setting); dark turns the page near-black and keeps the color blocks as they are.

<!-- generated:colors:start -->
| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--bg` | `oklch(100% 0 0)` | `oklch(19% 0 0)` | the page, the lead card, the drawer's search field |
| `--surface` | `oklch(96.5% 0 0)` | `oklch(23.5% 0 0)` | the well behind pictures while they load, the gray band at the top of search |
| `--chip` | `oklch(93% 0 0)` | `oklch(31% 0 0)` | the track of the segmented switches |
| `--text` | `oklch(19% 0 0)` | `oklch(98% 0 0)` | headlines, body copy, icons |
| `--muted` | `oklch(41% 0 0)` | `oklch(77% 0 0)` | deks, captions, dates, bylines' second line |
| `--border` | `oklch(88% 0 0)` | `oklch(34% 0 0)` | hairlines between stories, the dotted rule beside the stream, field borders |
| `--accent` | `oklch(49% 0.29 281)` | `oklch(89% 0.16 170)` | the main buttons, pressed chips and switches, links in text, numbers in "Most popular", the focus ring |
| `--accent-text` | `oklch(100% 0 0)` | `oklch(19% 0 0)` | the main buttons, pressed chips and switches, links in text, numbers in "Most popular", the focus ring |
| `--lilac` | `oklch(94% 0.035 298)` | `oklch(27% 0.07 292)` | avatars, the numbered boxes in the front page's "Most popular" and the "follow this writer" box under articles |
| `--danger` | `oklch(52% 0.21 25)` | `oklch(73% 0.16 25)` | form errors and the small "Review" tag in lists |
| `--violet` | `oklch(49% 0.29 281)` | `oklch(49% 0.29 281)` | page heads (through `data-head`), the drawer, the score badge, the closing band, the vertical "Most popular" label |
| `--mint` | `oklch(89% 0.16 170)` | `oklch(89% 0.16 170)` | page heads (through `data-head`), the drawer, the score badge, the closing band, the vertical "Most popular" label |
| `--lime` | `oklch(91% 0.2 117)` | `oklch(91% 0.2 117)` | page heads (through `data-head`), the drawer, the score badge, the closing band, the vertical "Most popular" label |
| `--ink` | `oklch(19% 0 0)` | `oklch(19% 0 0)` | the footer, the long-read head, text on mint and lime |
| `--paper` | `oklch(100% 0 0)` | `oklch(100% 0 0)` | the footer, the long-read head, text on mint and lime |
<!-- generated:colors:end -->

Head colors are set per view with `data-head="violet|lime|mint|ink|paper"` on the view element. Each value sets three variables: `--head-bg`, `--head-fg` (white on violet and ink, ink on lime and mint) and `--head-wm`, a tone a few steps away from the head color for the watermark wordmark. "Paper" is the plain white head used by articles, search and the utility pages.

Use the block colors as whole fields, never as text color on white: violet text on white is reserved for links and the accent; mint and lime are too light to be read as text on white. Never mix two block colors inside one head.

## Typography

Four font files, each with a fixed job:

- **League Gothic** (display), weight 400, always narrowed with `font-variation-settings: "wdth" 85`. Only the very big titles: section, author, podcast and membership titles (`.mega`, 72 to 160px), the long-read title (56 to 118px), the front-page lead (44 to 76px) and the vertical "Most popular" label. It is a true poster face: at 160px the word "Tech" is about 160px wide, so a one-word section title stays a narrow column and a ten-letter word still fits a phone at 72px. Line-height 0.84 to 1, always tight. Do not swap in a wider condensed face; if the brand needs another, match that width first. Never for more than about six words.
- **Onest** (sans), variable weight. Every other headline: news titles (34 to 44px, 700), list and card headlines (16 to 24px, 700, line-height 1.15), the article dek (20 to 26px, 300), subheads inside articles (26 to 34px, 500), the wordmark and watermarks (700, -0.06em tracking), nav links, follow buttons, the score, plan names, form fields and errors.
- **Source Serif 4** (body), variable weight with a real italic. Article text at 19px with line-height 1.62 on a 680px measure, deks under list headlines, quick-post notes, intro paragraphs under big titles (22px), captions in italic and disclosure lines.
- **Geist Mono** (mono), weight 500 to 600. Every small label: kickers, bylines' role lines, dates, button text, chips, switches, tags, the footer's small links. 10 to 12px, capitals, 0.1em tracking.

Scale (from `references/tokens/`): display 72 to 160px; h1 40 to 65px for the long news title on wide screens; h2 26 to 34px for article subheads; h3 and body 19px; labels 11px. The jump from a 160px title to 11px labels is intended: there is almost nothing in the middle.

Headlines are sentence case, without a final period, specific and often long. Quick posts open with a bold sentence that does end with a period, then one or two plain serif sentences. Labels are short ("Reviews editor", "Dec 5", "8 min read").

## Layout

- **Container:** 1100px wide with a 20px gutter. Long text stops at 680px.
- **Front page:** a white masthead with the wordmark and section links in one short right-aligned block on a 1px rule, then two columns: stories on the left (the lead picture with a white card overlapping its bottom edge, then a two-by-two grid of smaller stories), and a 380px stream on the right behind a dotted vertical rule. Below them: "Most popular" (five headlines with numbers in pale lilac boxes) beside "More from the desks" (four rows with thumbnails), then a themed group under its own title (one large picture with its headline and dek on the left, three rows with thumbnails on the right), then four columns of the latest headlines from four desks, text only. On screens 1400px and wider a giant vertical wordmark in the sans runs down the left margin, bleeding off the left edge. Below 600px the masthead wordmark gets its own row under the tools and grows to about 80 percent of the screen width.
- **Hub heads (section, author, podcast):** a tall color block, the giant title at its bottom edge, then on white a follow button and a 22px serif intro. Two lead cards side by side, then a river of rows next to a sticky "Most popular" rail.
- **Article heads:** news stories use a white head with a left-aligned 34 to 44px sans title, a light sans dek, the byline and share icons, then a full-width picture. Reviews put the title and the square picture side by side on a lime block. Long reads put the picture across the full 1100px container on an ink block (edge to edge on phones), the condensed title under it, and the serif dek as one wide line of up to 62 characters.
- **Rhythm:** 48 to 56px between front-page blocks, 20px inside list rows, a hairline under every row. Big heads are tall (about 210px of color above the title on wide screens); everything below them is dense.
- **Radius:** square by default: pictures, cards, fields, buttons, the score badge and the lead card. Round things each have a job: segmented switches, chips and follow buttons are pills, avatars, the play button and social icons are circles, and plan cards use a 12px panel radius.
- **Pictures:** 5:4 for the front-page lead, 3:2 for cards, the themed group, the long read and inline figures, 16:9 for the news-article head and episodes, 1:1 for thumbnails and the review head. Cropped with `object-fit: cover`, never framed. Pictures are natural-color photographs (products in daylight, desks, streets, places); a collage is kept for the long read. In dark mode every picture gets a 1px inset light outline so a dark photo keeps its edge against the dark page.

## Elevation & Depth

- Flat color blocks and white, separated by hairlines. No gradients, no blur, no rounded cards. Saturated color belongs to heads, the drawer, badges and bands, never to card or thumbnail backgrounds; a picture that has not loaded shows the pale gray `--surface`.
- Two shadows only: the soft overlay shadow under the front-page lead card (`shadow.overlay` in `references/tokens/`), and the hard 4px offset shadow on retailer buttons, which shrinks to 2px as the button presses in on hover.
- Full-width bands: the colored head at the top of most views, the mint "More from" band before the footer on articles, and the ink footer.

## Signature elements

Every page keeps the first three; the front page shows most of the rest.

1. **Color-block heads.** The top of each view is one flat field of violet, lime, mint, ink or white, carrying the masthead links. The big title sits on its lower edge; on the membership page it straddles the edge so half the letters hang into the white below. On phones the membership title grows to half the screen width per letter height and breaks into two lines (`Member<wbr>ship`), nearly filling the width.
2. **The watermark wordmark.** The brand name set enormous in the sans at 700 with tight tracking, in a tone one step from the head color, cropped by the edges of the head and the drawer. On the front page it runs vertically down the left margin, in ink.
3. **Condensed posters over sans and serif.** One poster-tall condensed title per page, bold sans for every other headline, serif for reading, monospace capitals for labels.
4. **The stream.** A narrow right-hand column of short posts in time order: an avatar, the writer's name and time, a bold first sentence and a serif note, an optional link out with its source, and a comment count in a small speech bubble. A pill switch moves between "Latest" and "Following".
5. **Vertical labels.** "Most popular" written top to bottom in the condensed face in mint beside the numbered list, so the list reads as a block.
6. **The review scorecard.** A lime head, a mint score badge in the corner of the product picture, the product name and price, two short lists ("The good", "The bad") with round markers, and retailer buttons with a hard offset shadow.
7. **Follow everything.** Pill buttons on sections, writers and shows ("+ Follow", then "Following" with a check); followed sections feed the "Following" tab of the stream.

## Components

- **Masthead:** one header painted in the active view's head color. A thin top line with the "Subscribe" tag and "Sign in" on the right, then a compact right-aligned block on a 1px rule in the head's text color: the wordmark, up to six section links, the theme toggle and the menu button. Below 900px the links move into the menu, the rule disappears and the bar keeps a larger wordmark, the toggle and the menu button.
- **Menu drawer (`#menu`):** a violet panel that slides in from the right, 360px wide (the full screen below 600px), with the watermark cropped behind it. A search field, a light, dark and system switch, then sections as large 24px sans rows that open with a mint plus, each listing its topics, then a few secondary links.
- **Minibar (`#minibar`):** on article views, a slim white bar slides down after the reader scrolls past the head: wordmark, the article title and the comment count.
- **Lead story (`.lead-card`):** a white card that overlaps the bottom of the lead picture: kicker, condensed title (with a 0.02em stroke in its own color, so the single-weight face reads heavier at 44 to 76px), a 22px serif dek, byline.
- **Card and row (`.card`, `.row`):** card is picture, headline, meta; row is kicker, headline, serif dek and meta on the left with a 100px square thumbnail on the right. A hairline under every row. The "Review" tag is a small red block with white monospace capitals.
- **Quick post (`.quick`):** avatar and byline, bold lead sentence, serif note, an arrow link with its source, the comment bubble.
- **Most popular:** five numbered sans headlines between hairlines. On the front page (`.numbered`) each number sits in a 36px pale lilac square in the link color; on inner pages (`.popular`) the numbers are accent-colored with the vertical label on the right.
- **Themed group (`.group`):** a section title with a one-line subtitle, then two columns: a lead with a 3:2 picture, a 24 to 30px headline and a serif dek on the left, three rows with square thumbnails on the right. One column below 900px.
- **Latest from the desks (`.desk-col`):** four columns under a 2px accent rule, each with a small "Latest from" label, the desk name in the 24px sans and three headlines with dates between hairlines. No pictures.
- **Article:** byline line (avatar, "By", name as a link, date, read time), share and copy-link icons, a figure with a monospace caption, the serif column with a large sans drop cap on the first paragraph, sans subheads, a pull quote set on ruled lines, a lilac follow box and a comments button.
- **Buttons:** square, 40px (48px for large), monospace capitals. Filled accent for the main action, ink for secondary, outlined for quiet actions; retailer buttons are outlined with a hard offset shadow.
- **Switches and chips:** segmented switches are pills on a gray track with the pressed option filled with accent; topic chips are outlined pills that fill with accent when pressed.
- **Forms:** sans labels above square fields with a 1px border; errors are small red sans lines in reserved space under the field; success replaces the form with a heading and a serif paragraph.
- **Footer:** ink, the wordmark large, one row of sans links, one row of small links, round social icons, the legal line.

## Do's and Don'ts

- Do give every view one head color and keep the rest of the page white. Don't paint body sections in block colors except the closing band and the footer.
- Do use the condensed face once per page, huge. Don't set lists, buttons or paragraphs in it.
- Do run a stream of short posts beside the main stories. Don't turn quick posts into cards with pictures.
- Do let the watermark be cropped by the edge. Don't shrink it so the whole word fits.
- Do keep labels in monospace capitals. Don't use monospace for headlines or paragraphs.
- Don't add shadows to cards, round the pictures, use gradients, a fifth font or a fourth block color.
- Don't use emoji or icon fonts; icons are thin line SVGs.

## Voice

Smart, quick and a little wry, like reporters who use the products they write about. Headlines say what happened with a real noun and a twist ("The console repair shop with a two-year waiting list"). Deks give the stakes in one sentence, often a second short one for the turn. Quick posts read like a reporter's note: one bold sentence, one plain one, a link. Review verdicts are direct and specific about what is good and what is not. No exclamation marks, no clickbait questions, no lorem ipsum. Never invent quotes from real people, real companies' news, statistics presented as fact, or awards.
