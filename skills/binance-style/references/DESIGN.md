---
# Values below are generated from references/tokens (W3C DTCG 2025.10): edit the tokens, then run the generator. name and description are written by hand.
version: alpha
name: "Spinrank"
description: "A near-black dashboard where one huge yellow number and two or three heavy white capital words carry the first screen, rounded charcoal panels beside it hold a live table and a list of headlines, and everything below is figures, small tables and square yellow buttons."
colors:
  primary: "{colors.dark.accent}"
  on-primary: "{colors.dark.accent-text}"
  surface: "{colors.dark.surface}"
  on-surface: "{colors.dark.text}"
  palette:
    neutral-0-a4: "oklch(0% 0 0 / 0.04)"
    neutral-0-a18: "oklch(0% 0 0 / 0.18)"
    neutral-0-a30: "oklch(0% 0 0 / 0.3)"
    neutral-0-a60: "oklch(0% 0 0 / 0.6)"
    neutral-0-a70: "oklch(0% 0 0 / 0.7)"
    neutral-100-a85: "oklch(10% 0.01 262 / 0.85)"
    neutral-155: "oklch(15.5% 0.008 262)"
    neutral-200: "oklch(20% 0.01 262)"
    neutral-205: "oklch(20.5% 0.009 262)"
    neutral-210: "oklch(21% 0.01 262)"
    neutral-240: "oklch(24% 0.012 258)"
    neutral-250: "oklch(25% 0.011 258)"
    neutral-310: "oklch(31% 0.013 258)"
    neutral-320: "oklch(32% 0.013 258)"
    neutral-520: "oklch(52% 0.018 255)"
    neutral-690: "oklch(69% 0.018 255)"
    neutral-915: "oklch(91.5% 0.005 255)"
    neutral-930: "oklch(93% 0.004 255)"
    neutral-945: "oklch(94.5% 0.004 255)"
    neutral-970: "oklch(97% 0 0)"
    neutral-976: "oklch(97.6% 0.002 255)"
    neutral-980: "oklch(98% 0 0)"
    neutral-1000: "oklch(100% 0 0)"
    orange-550: "oklch(55% 0.2 22)"
    red-670: "oklch(67% 0.2 17)"
    teal-530: "oklch(53% 0.13 162)"
    teal-710: "oklch(71% 0.15 162)"
    yellow-565: "oklch(56.5% 0.12 78)"
    yellow-630: "oklch(63% 0.135 83)"
    yellow-720: "oklch(72% 0.15 85)"
    yellow-815: "oklch(81.5% 0.16 89)"
    yellow-865: "oklch(86.5% 0.165 93)"
    yellow-865-a28: "oklch(86.5% 0.165 93 / 0.28)"
    yellow-865-a35: "oklch(86.5% 0.165 93 / 0.35)"
    yellow-865-a50: "oklch(86.5% 0.165 93 / 0.5)"
  light:
    bg: "{colors.palette.neutral-1000}"
    surface: "{colors.palette.neutral-976}"
    surface-2: "{colors.palette.neutral-945}"
    text: "{colors.palette.neutral-240}"
    text-muted: "{colors.palette.neutral-520}"
    border: "{colors.palette.neutral-915}"
    accent-text: "{colors.palette.neutral-210}"
    figure: "{colors.palette.yellow-630}"
    hover: "{colors.palette.yellow-565}"
    up: "{colors.palette.teal-530}"
    down: "{colors.palette.orange-550}"
    accent: "{colors.palette.yellow-865}"
    accent-hover: "{colors.palette.yellow-815}"
    cover: "{colors.palette.neutral-155}"
    gold: "{colors.palette.yellow-865}"
  dark:
    bg: "{colors.palette.neutral-205}"
    surface: "{colors.palette.neutral-250}"
    surface-2: "{colors.palette.neutral-310}"
    text: "{colors.palette.neutral-945}"
    text-muted: "{colors.palette.neutral-690}"
    border: "{colors.palette.neutral-320}"
    accent-text: "{colors.palette.neutral-205}"
    figure: "{colors.palette.yellow-865}"
    hover: "{colors.palette.yellow-865}"
    up: "{colors.palette.teal-710}"
    down: "{colors.palette.red-670}"
    accent: "{colors.palette.yellow-865}"
    accent-hover: "{colors.palette.yellow-815}"
    cover: "{colors.palette.neutral-155}"
    gold: "{colors.palette.yellow-865}"
typography:
  display:
    fontFamily: "Sora"
    fontSize: 4rem
  h1:
    fontFamily: "Sora"
    fontSize: 2rem
  h2:
    fontFamily: "Sora"
    fontSize: 2.5rem
  h3:
    fontFamily: "Sora"
    fontSize: 1.125rem
  body:
    fontFamily: "Sora"
    fontSize: 0.875rem
  small:
    fontFamily: "Sora"
    fontSize: 0.75rem
rounded:
  card: 14px
  control: 6px
  media: 10px
  swatch: 999px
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
  "10": 120px
---

## Overview

The look in one sentence: a near-black dashboard where one huge yellow number and two or three heavy white capital words carry the first screen, rounded charcoal panels beside it hold a live table and a list of headlines, and everything below is figures, small tables and square yellow buttons.

## Colors

All values live as CSS custom properties on `:root` in `assets/template.html`, and as W3C design tokens in `references/tokens/`. Change them there, never inline. Dark is the default and does not follow the system setting; light appears only after the visitor picks it with the toggle, and has the same structure.

<!-- generated:colors:start -->
| Token | Dark (default) | Light | Use |
|---|---|---|---|
| `--bg` | `oklch(20.5% 0.009 262)` | `oklch(100% 0 0)` | the page, inputs, the inside of the phone |
| `--surface` | `oklch(25% 0.011 258)` | `oklch(97.6% 0.002 255)` | panels, the closing band, the plan cards, hover rows in tables |
| `--surface-2` | `oklch(31% 0.013 258)` | `oklch(94.5% 0.004 255)` | the quiet button, the chosen chip, tags, the phone frame, bar tracks |
| `--text` | `oklch(94.5% 0.004 255)` | `oklch(24% 0.012 258)` | headlines, figures in tables, body |
| `--text-muted` | `oklch(69% 0.018 255)` | `oklch(52% 0.018 255)` | labels, artist names, column heads, captions, footer links |
| `--border` | `oklch(32% 0.013 258)` | `oklch(91.5% 0.005 255)` | outlined mini cards, square icon buttons, table rules, inputs |
| `--accent-text` | `oklch(20.5% 0.009 262)` | `oklch(21% 0.01 262)` | text on yellow, in both themes |
| `--figure` | `oklch(86.5% 0.165 93)` | `oklch(63% 0.135 83)` | yellow as text: the counter, the second line of a two-tone headline, big figures, the wordmark |
| `--hover` | `oklch(86.5% 0.165 93)` | `oklch(56.5% 0.12 78)` | link and nav hover, the current nav item, text links |
| `--up` | `oklch(71% 0.15 162)` | `oklch(53% 0.13 162)` | rises and falls, sparklines, change chips |
| `--down` | `oklch(67% 0.2 17)` | `oklch(55% 0.2 22)` | rises and falls, sparklines, change chips |
| `--accent` | `oklch(86.5% 0.165 93)` | `oklch(86.5% 0.165 93)` | every filled primary button, the tab underline, the "New" tag, chart lines and bars |
| `--cover` | `oklch(15.5% 0.008 262)` | `oklch(15.5% 0.008 262)` | typographic news covers and picture wells; dark in both themes |
<!-- generated:colors:end -->

These are not single color tokens, so they are described by hand:

| Token | Dark (default) | Light | Use |
|---|---|---|---|
| `--line` | transparent | light hairline | panel outlines; panels only need them on white |

Yellow on white fails as text, which is why light swaps `--figure` and `--hover` to gold while `--accent` (always a fill with dark text on it) stays the same yellow. Keep that split when you change the brand colour.

Track dots take one hue each (`style="--h:210"`) and turn it into a two-stop gradient circle with the first letter. Nothing else in the interface takes those hues.

## Typography

One family, **Sora**, variable weight from 100 to 800 (the template uses 400 to 800).

- **Display** (`.display`): 700, capitals, line-height 1.08, -0.02em tracking, `clamp(2.25rem, 4.6vw, 4rem)`, so never above 64px. Each line is its own `<span>`: a figure line in `--figure`, then one or two word lines in `--text`, or two word lines with the second in `--figure`. Use it for the home hero, the home "counted in the open" statement and the 404, nowhere else: inner pages never open in display capitals.
- **Headings:** page titles on list, form and detail pages (`.h1`, the charts tabs) are `clamp(1.5rem, 2.4vw, 2rem)` at 600, so 32px on a desktop; the title of an inner page with an illustrated header (`.hero-h1`, about) is `clamp(2rem, 3.4vw, 3rem)` at 600 in sentence case; h2 `clamp(1.5rem, 2.6vw, 2.5rem)` at 600, section heads on detail and plans pages 20 to 24px at 600 (`.h2s`), h3 18px at 500, panel heads 16px at 600. Only the display lines go heavier (700).
- **Figures:** every number that is read across rows uses `font-variant-numeric: tabular-nums` (`.num`, tables, `.stats`). Home stat figures are 600 in `--figure`; the about stats are white, 20px at 600, beside a line icon; the plays figure on a detail page is white, 28 to 36px at 600, never yellow.
- **Body:** 14px at 400, line-height 1.6; leads 16 to 18px; small 12px for captions, counts, stat labels and table heads.

## Layout

- **Container:** 1200px with a 16 to 48px gutter (`.wrap`). The header spans the full window with 24px side padding, like an app bar.
- **Hero:** two columns, the copy on the left and a 510px column of panels on the right, 32 to 80px apart; one column under 1080px, centred under 640px.
- **Rhythm:** sections are 64 to 120px apart (`--sec`); panels stack with 16px between them and 24px inside; table rows are 14px tall padding with no zebra stripes, only a hover fill.
- **Radius:** 4px small buttons (32px tall), 6px controls, chips, pill tabs and the 40px button (`.btn-md`), 8px large buttons (48px), 10px filled fields in the action card, 12px dropdown menus, 14px panels and cards, 10px pictures and covers, full circles for dots and swatches.
- **Grids:** four mini cards in a row on the charts page (two under 1080px, one under 640px); three pictures or three cards in a row; tables scroll inside their own box, never the page.

## Elevation & Depth

- Panels are flat charcoal on the near-black page with no shadow; on white they become off-white with a hairline and a soft shadow (`--shadow-card`).
- Mini cards are outlined, not filled, so the summary row reads lighter than the main panels.
- The phone and the desktop window are the only things with a deep shadow (`--shadow-pop`).
- The closing band is one step lighter than the page. There are no gradients except the area under a chart line and the dots.

## Signature elements

Keep the first four on every home page; the template shows all of them.

1. **The counter headline.** A huge yellow number with tabular figures, then two short capital words in white ("482,906,310 / Plays / Counted"), a one-line sentence under it and two laurel badges in yellow. The number counts up once on load and is already final in the HTML.
2. **Data panels beside the headline.** A rounded charcoal panel with a small head and a "View all" link, holding five rows of dot, name, muted second name, a right-aligned figure and a green or red change; under it a second panel with four headlines as plain links.
3. **Square yellow buttons.** One filled yellow button per screen for the main action, dark text on it, 8px corners; everything else is a charcoal quiet button or a text link. An email field and the yellow button sit side by side under the headline.
4. **Figures in yellow.** Statements pair a two-tone capital headline (white line, yellow line) with stat figures in yellow and a plain label under each.
5. **Market-style tables.** Big text tabs with a muted second and third tab, four outlined mini cards (top, new, climbers, drops), text tabs with a short yellow bar under the current one, flat chips with a filled "All", then a table with right-aligned tabular figures, coloured change, a 7-day sparkline and a star.
6. **App mockups.** A CSS phone with a search field, one big figure and a yellow chip, two small cards (a sparkline, a gauge) and a list with coloured change chips; "Phone" and "Desktop" tabs with a yellow underline swap it for a browser window; a code card and three platform icons beside it.
7. **The numbered questions.** Each question opens with its number in a small outlined square and ends with a plus that turns into a cross.
8. **Inner-page header.** A row of sub-tabs under the header with a short yellow bar under the current one, a sentence-case title at 48px and 600, a grey lead and one yellow button; on the right an original line drawing in `--figure` with one solid yellow dot; under it a row of stats, each a line icon (one small yellow dot in it), a white figure and a grey label.
9. **Typographic covers.** News covers are black panels with a small yellow wordmark at the top, two words in white capitals over one in yellow, and a yellow disc, record grooves or stripes bleeding off the right edge.

## Components

- **Header (`.site-header`, `.hdr`, `.logo`, `.nav`, `.nl`, `.dd`, `.dd-menu`, `.hdr-end`):** sticky, the wordmark in yellow capitals beside the mark, five links at most in 14px; links with more under them get a small down caret and a menu that opens on hover or focus (the link itself still goes to its page); one link may carry a yellow "New" tag. Then search, a quiet "Log in", a yellow "Sign up", a language link (`.hdr-lang`, to the footer preferences) and the theme toggle. Under 1080px the links move into the menu (`#menu`, in the flow under the bar); under 560px search, "Log in" and language go too, and a small yellow "Sign up" stays beside the theme toggle and the menu button.
- **Panel (`.panel`, `.panel-head`, `.rows`, `.news`):** the container for every data block. `.rows` is dot, name, figure and change in a grid; `.news` is a list of headline links.
- **Laurel badge (`.laurels`):** two mirrored `#laurel` symbols around a bold figure and a small label. Only for facts the owner gives.
- **Statement (`.duo`, `.display`, `.big-fig`, `.stats`):** two columns, headline and lead on the left, a dated line, one big figure and two stats on the right.
- **Scenes (`.scenes`, `.scene`, `.cap`):** three 16:9 pictures with a dark gradient caption and a yellow round arrow.
- **Device (`.device`, `.phone`, `.ph-*`, `.desk`, `.u-tabs`):** see signature 6. Panes are `[data-pane]` inside the element named by `data-tabs`.
- **Charts (`.big-tabs`, `.minis`, `.toolbar`, `.cat-tabs`, `.chips`, `.tbl`, `.spark`, `.star`):** table rows carry the data in `data-*` attributes; the script builds the sparklines, stars, mini cards and the desktop mockup from them.
- **Detail (`.crumbs`, `.t-head`, `.t-figs`, `.pills`, `.t-grid`, `.chart`, `.act`, `.bars`):** a big dot, the title, a quiet follow button; a row of labelled figures with the main one in white; grey pill tabs (`.pills`: plain words, the current one filled with `--surface-2`) that jump to the sections; an area chart with 7D, 30D and 90D chips beside an action card (`.act`: underline tabs, filled fields with small grey labels, a line of small print and one full-width yellow button; the alert form validates and shows a success state); then a grid of six stats (`.statgrid`), a panel of horizontal yellow bars, a thin red and green split bar with its two percentages (`.splitbar`), a period panel with 4W / 12W / 1Y chips over a row of figures (`.periods`, `.statrow`), and numbered questions (`.qa`).
- **News (`.feat`, `.cover`, `.cards`, `.card`, `.tag`):** a featured story with a cover and a large headline, topic chips and a three-column grid.
- **Plans (`.pcards`, `.pcard`, `.tiers`, `.subtabs.big`, `.minitabs`, `.tier-tbl`):** the title on the left, then small outlined cards in a row (a round icon, the name, a grey line, a small label and the price), never tall SaaS price cards, a picked card or a monthly and yearly switch. Under them the tier table: a section title with a quiet and a yellow small button on the right, big underline tabs (plans, station tiers, data feed), small text tabs (currencies; every price carries `data-usd`, `data-eur` and `data-gbp`), then a dense left-aligned table whose head row is a shaded strip of small grey labels, the way fee and level pages show tiers.
- **Forms (`.field`, `.input`, `.error`, `.check`, `.pick`, `.ok`):** labels above 48px fields with 8px corners that turn yellow on focus; errors float in reserved space under the field, so nothing moves; genre choices are outlined chips that fill with a yellow tint; the success state replaces the form with a yellow check in a circle.
- **About (`.pg-tabs`, `.in-hero`, `.hero-h1`, `.in-art`, `.in-stats`, `.steps`, `.timeline`, `.team`):** see signature 8; the sub-tabs jump to the method, the story and the team.
- **Band (`.band`):** one centred sentence and one yellow button, one step lighter than the page.
- **Footer (`.site-footer`, `.f-grid`, `.f-side`, `.f-social`, `.f-pref`, `.fine`, `.fab`):** a dense site map with no wordmark: on the left a "Community" grid of round icon links and "Preferences" (language, currency, a theme button); on the right five link columns with bold white heads and grey links; then one paragraph of fine print about how the figures are made. A yellow round help button (`.fab`) sits in the bottom right corner of every view.

## Do's and Don'ts

- Do lead with one real number. Don't stack several counters in the hero.
- Do keep yellow for fills, figures and the current tab. Don't use yellow text on white, yellow headlines in body copy or yellow panels.
- Do use green and red only for rises and falls. Don't use them for buttons, success or errors beyond the error text.
- Do right-align every figure with tabular numbers, and keep tables flat with hairlines. Don't add zebra stripes, card shadows in dark or rounded table rows.
- Do keep panels charcoal on near-black and the page dark by default. Don't add glows, glass or neon.
- Do open inner pages with sub-tabs and a sentence-case title. Don't reuse the home display capitals there, and don't make detail figures yellow or heavier than 600.
- Don't present anything as a financial product: no prices to buy at, no returns, no "trade now". The style shows data, it does not sell it as an investment.

## Voice

Confident, numeric and short. Lead with the figure ("482,906,310 plays counted"), then one plain sentence. Labels are literal: "Top tracks this week", "View all", "Biggest climbers", "Change", "Last 7 days", "Most picked". Headlines in the news list state the fact and the number ("Neon Orchard posts the biggest climb of the year: up 28.6% in a week"). Fine print says how the figures are made and what they are not.
