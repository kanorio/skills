---
# Values below are generated from references/tokens (W3C DTCG 2025.10): edit the tokens, then run the generator. name and description are written by hand.
version: alpha
name: "saltern"
description: "A photograph of a garden fills the first screen, a thin lowercase wordmark and one or two serif links sit on it in white, a small serif title and an outlined box that says \"Book a table\" sit at its lower left, and under it a pale cream strip asks for your email in one line, so the site feels like a gate opening onto a place rather than a page about one."
colors:
  primary: "{colors.light.accent}"
  on-primary: "{colors.light.accent-text}"
  surface: "{colors.light.surface}"
  on-surface: "{colors.light.text}"
  palette:
    green-150-a0: "oklch(15% 0.02 150 / 0)"
    green-150-a25: "oklch(15% 0.02 150 / 0.25)"
    green-150-a42: "oklch(15% 0.02 150 / 0.42)"
    green-150-a62: "oklch(15% 0.02 150 / 0.62)"
    green-250: "oklch(25% 0.03 155)"
    green-270: "oklch(27% 0.026 140)"
    green-280: "oklch(28% 0.02 150)"
    green-310: "oklch(31% 0.036 155)"
    green-370: "oklch(37% 0.022 150)"
    green-410: "oklch(41% 0.035 135)"
    green-450: "oklch(45% 0.09 150)"
    green-460: "oklch(46% 0.03 150)"
    green-840: "oklch(84% 0.08 130)"
    green-845: "oklch(84.5% 0.02 130)"
    green-860: "oklch(86% 0.025 130)"
    lime-760: "oklch(76% 0.022 120)"
    lime-800: "oklch(80% 0.045 125)"
    lime-932: "oklch(93.2% 0.024 118)"
    neutral-205: "oklch(20.5% 0.016 155)"
    neutral-235: "oklch(23.5% 0.018 155)"
    neutral-930: "oklch(93% 0.016 105)"
    neutral-973: "oklch(97.3% 0.008 115)"
    neutral-986: "oklch(98.6% 0.006 100)"
    neutral-990: "oklch(99% 0.004 115)"
    orange-500: "oklch(50% 0.14 30)"
    orange-750: "oklch(75% 0.12 35)"
  light:
    bg: "{colors.palette.neutral-973}"
    surface: "{colors.palette.neutral-990}"
    strip: "{colors.palette.lime-932}"
    text: "{colors.palette.green-310}"
    text-muted: "{colors.palette.green-460}"
    border: "{colors.palette.green-845}"
    line: "{colors.palette.green-310}"
    accent: "{colors.palette.green-310}"
    accent-text: "{colors.palette.neutral-973}"
    sheet: "{colors.palette.neutral-990}"
    moss: "{colors.palette.green-410}"
    moss-text: "{colors.palette.neutral-973}"
    error: "{colors.palette.orange-500}"
    focus: "{colors.palette.green-450}"
    photo: "{colors.palette.green-860}"
    on-photo: "{colors.palette.neutral-986}"
  dark:
    bg: "{colors.palette.neutral-205}"
    surface: "{colors.palette.neutral-235}"
    strip: "{colors.palette.green-270}"
    text: "{colors.palette.neutral-930}"
    text-muted: "{colors.palette.lime-760}"
    border: "{colors.palette.green-370}"
    line: "{colors.palette.neutral-930}"
    accent: "{colors.palette.neutral-930}"
    accent-text: "{colors.palette.neutral-205}"
    sheet: "{colors.palette.neutral-205}"
    moss: "{colors.palette.lime-800}"
    moss-text: "{colors.palette.neutral-205}"
    error: "{colors.palette.orange-750}"
    focus: "{colors.palette.green-840}"
    photo: "{colors.palette.green-280}"
    on-photo: "{colors.palette.neutral-986}"
typography:
  display:
    fontFamily: "Fraunces"
    fontSize: 2.25rem
  h1:
    fontFamily: "Fraunces"
    fontSize: 2.25rem
  h2:
    fontFamily: "Fraunces"
    fontSize: 2.25rem
  h3:
    fontFamily: "Fraunces"
    fontSize: 1.5rem
  body:
    fontFamily: "Fraunces"
    fontSize: 1.125rem
  small:
    fontFamily: "Fraunces"
    fontSize: 0.9375rem
rounded:
  card: 0px
  control: 0px
  media: 0px
spacing:
  "1": 4px
  "2": 8px
  "3": 12px
  "4": 16px
  "5": 24px
  "6": 32px
  "7": 40px
  "8": 56px
  "9": 72px
  "10": 112px
  "11": 144px
---

## Overview

The look in one sentence: a photograph of a garden fills the first screen, a thin lowercase wordmark and one or two serif links sit on it in white, a small serif title and an outlined box that says "Book a table" sit at its lower left, and under it a pale cream strip asks for your email in one line, so the site feels like a gate opening onto a place rather than a page about one.

## Colors

All values live as CSS custom properties on `:root` in `assets/template.html`, and as W3C design tokens in `references/tokens/`. Change them there, never inline.

<!-- generated:colors:start -->
| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--bg` | `oklch(97.3% 0.008 115)` | `oklch(20.5% 0.016 155)` | the page |
| `--surface` | `oklch(99% 0.004 115)` | `oklch(23.5% 0.018 155)` | the message box (textareas) |
| `--strip` | `oklch(93.2% 0.024 118)` | `oklch(27% 0.026 140)` | the sign-up strip, chosen chips, the map |
| `--text` | `oklch(31% 0.036 155)` | `oklch(93% 0.016 105)` | headings and body / descriptions, notes, meta |
| `--text-muted` | `oklch(46% 0.03 150)` | `oklch(76% 0.022 120)` | headings and body / descriptions, notes, meta |
| `--border` | `oklch(84.5% 0.02 130)` | `oklch(37% 0.022 150)` | every hairline: rows, chips, the trio |
| `--line` | `oklch(31% 0.036 155)` | `oklch(93% 0.016 105)` | field underlines, outlines of chosen chips, the switch |
| `--accent` | `oklch(31% 0.036 155)` | `oklch(93% 0.016 105)` | the filled state of an outlined box on hover, the chosen pick |
| `--accent-text` | `oklch(97.3% 0.008 115)` | `oklch(20.5% 0.016 155)` | the filled state of an outlined box on hover, the chosen pick |
| `--sheet` | `oklch(99% 0.004 115)` | `oklch(20.5% 0.016 155)` | the full-screen menu |
| `--moss` | `oklch(41% 0.035 135)` | `oklch(80% 0.045 125)` | the one filled button: form submits |
| `--moss-text` | `oklch(97.3% 0.008 115)` | `oklch(20.5% 0.016 155)` | the one filled button: form submits |
| `--error` | `oklch(50% 0.14 30)` | `oklch(75% 0.12 35)` | field errors only |
| `--on-photo` | `oklch(98.6% 0.006 100)` | `oklch(98.6% 0.006 100)` | type, outlines and icons set on a photograph |
<!-- generated:colors:end -->

These are not single color tokens, so they are described by hand:

| Token | Garden paper (default) | Night garden | Use |
|---|---|---|---|
| `--photo`, `--photo-filter` | sage, none | moss, slightly dimmed | behind pictures while they load; night lowers picture brightness so they do not glare |

There is no brand colour. The palette is paper, cream-sage, moss and forest ink; every other colour comes from the photographs. A brand colour may tint the wordmark, never the strip, the buttons or the links.

## Typography

The scale is small and flat on purpose: four sizes do nearly all the work (18, 24, 30 and 36px), and even the title on a full-screen photograph is 36px.

- Two families. **Fraunces** (a soft contemporary serif, variable 100 to 900) sets everything you read: headings, body, header and menu links, buttons, dates, prices. **Jost** (a thin geometric sans) sets the wordmark and small print: field labels, meta values, chips, footer lists, the small underlined links under pictures.
- Headings: page titles and the title on a photograph (`.display`, `.h1`) are 36px at weight 430; section headings (`.h2`) and the centred statement 30 to 36px at 400; card and course names (`.h3`) 24px at 400. Sentence case, line-height 1.06 to 1.2, slight negative tracking. Nothing is larger than 36px.
- Row labels (`.lab`) are the serif at 18px, a little heavier than the body (460).
- Body is the serif at 18px, weight 360, line-height 1.58. The letter and the article run at 17 to 19px in a narrow column (about 36 to 64 characters).
- Header and menu links are the serif at 30px, weight 360. The booking box on the home picture is also 30px.
- The wordmark is live text: Jost at weight 300, lowercase, 40 to 52px. The footer repeats it at exactly the same size.
- Small print (`.meta`, `.slink`, `.chip`, footer lists) is Jost at 15 to 16px, sentence case. Field labels (`.label`), the sign-up placeholders and meta values (topic, date, author) are Jost at 13px in uppercase with a little tracking. Small links are underlined.

## Layout

- Full width with a fluid gutter (20 to 40px); there is no centred container. Hero and photo heads go edge to edge; the wide picture and the phone tiles keep the gutter.
- Sections breathe: 72 to 144px vertical padding (`--sec`).
- The header is a grid: the wordmark at the left edge, the links starting 60% across, the toggle and the menu button at the right. The menu sheet puts its links on the same 60% line.
- Two-up tiles sit side by side with a thin seam (10 to 14px, `--gap`) and no outer margin on desktop. Under each picture, the sentence and link start at the gutter.
- The letter is a twelve-column grid: the picture over columns 1 to 6, the text in columns 8 to 11, aligned to the top. Leave column 7 and column 12 empty.
- Inner pages are built from **labelled rows** (`.labelled`): an 18px serif label in the left sixth ("Booking and cancellation", "Working at saltern", or the article's author, topic and date), a narrow column of text beside it, and a picture that runs to the right edge of the screen. Lists (people, roles, journal entries) use the same label column with the list spanning the rest.
- The footer is a grid of a wide first column and five narrow ones; the wordmark sits under the first, the credit line under the second.
- Radius is 0 everywhere: pictures, fields, chips, buttons, the switch.

## Elevation & Depth

- The page is flat paper. Depth comes from photographs, never shadows. The header and the footer have no rules.
- The cream strip (`.strip`) is the only tinted band. Do not tint other sections.
- Photographs carry a soft dark veil at the top and bottom only (`.hero::before`), so white type reads; the middle of the picture stays clean.
- The menu sheet is plain paper with ink, like the page.

## Signature elements

These make the style recognizable. Home uses all of them; every other view keeps at least four.

1. **The full-bleed photograph with the header on it.** The first screen of the home page and of most inner pages is one photograph from edge to edge, 80% of the screen high; the wordmark, the serif links and the icons sit on it in white, and one small serif title sits at the lower left. The header is not sticky: it scrolls away with the page.
2. **A thin lowercase wordmark** in a geometric sans, the same size in the header, the menu and the footer.
3. **The outlined booking box on the picture.** A 1px white box with 30px serif words and a thin arrow, under the title. Link-buttons everywhere are this outlined box; on hover it fills. Form submits are the one filled button, in moss.
4. **The cream strip.** Directly under the hero: one line ("Sign up for …") that opens in place into email, name, a consent tick and a filled Submit.
5. **Two-up tiles with a sentence.** Two pictures side by side with a thin seam, a 30px serif sentence under each and a small underlined sans link.
6. **The paper menu sheet.** Every page in one 30px serif column on the header's link line, a tall photograph left of centre, the place in small print at the lower left, a thin ×.
7. **Labelled rows** on inner pages: a small label left, narrow text, a picture to the right edge.

## Components

- **Header:** `.header-inner` grid; wordmark; up to two serif links in `.nav` (the booking page first); the theme toggle and the menu button (three thin lines). White on views that start with a picture (`data-over`), ink on the others (`.solid`). It is absolute, not sticky. `fitNav()` hides the links (`.compact`) when they do not fit, and every page is also in the sheet.
- **Menu sheet:** a full-screen `<dialog>` on paper: the wordmark, the photograph (`.sheet-photo`), two groups of links (`.sheet-links`), the close button, and the place and days in small print (`.sheet-foot`). On phones the photograph goes and the links are 24px.
- **Hero and photo head:** `.hero` and `.photo-head` are the same height (80% of the screen, at least 480px), the picture with `object-position` set per picture, one 36px title at the lower left and, when it helps, the 30px outlined box. Any sentence that explains the page goes below the picture, as a `.statement` or the first paragraph.
- **Page head:** for views without a picture (journal, visit, FAQ, legal) and the article: a 36px title at the top left under the header.
- **Statement:** one centred serif sentence at 30 to 36px under a photo head (`.statement`).
- **Strip:** `.strip-toggle` (the one line), `.strip-open` (a filled Subscribe on phones), and `#n-form` with underlined uppercase-placeholder fields, a square tick and a filled `.btn-solid`. It opens in place and stays open.
- **Duo and tiles:** `.duo`, `.tile`, `.tile-copy` with a 30px sentence and a `.slink`.
- **Letter:** `.letter`, `.letter-copy`, `.sign`.
- **Slider:** `.slides` with `.slide`s 160px narrower than the page so the next one shows at the right, a caption under the current one (a 30px serif title and a small link) and two long thin arrows at the right (`.slide-nav`). It never moves by itself.
- **The year:** twelve serif month words in a row (`.month`, the chosen one underlined), then `.month-panel`: the month name at 36px, one sentence, and three short lists in `.trio` with uppercase labels.
- **Labelled row:** `.labelled` with `.lab` (or `.lab-meta` for stacked details), `.txt` (about 38 characters wide) and `.media`; `.no-media` with `.wide-col` for lists. On phones the parts stack.
- **Split and facts:** `.split` (seven and five columns) with a lead on one side and a `.facts` list on the other.
- **Courses:** `.courses` rows: number, 24px serif name, muted line, and the source on the right. Seasons are `.tabs`. The `.switch` swaps names to the plant menu.
- **Events:** `.events` rows: a 36px date with the month in small print, the kind and name, a line, and "Request seats".
- **Cards and journal entries:** cards are a picture (4:5), small meta, a 24px name, one line. Journal entries (`.entry`) put author, topic and date in the label column (the label in serif, the value in uppercase sans), then a title, a 3:2 picture, one line and "Read more".
- **Product page:** the label column, then name, price, description, facts and the collection form, the product picture to the right edge; below, `.explore`: a centred heading and three products with underlined names and one outlined box.
- **People and roles:** `.names` (names with a small role under each, in two columns) and `.roles` (hairline rows with "Apply").
- **Filters:** square outlined chips with `aria-pressed`, a live count, an empty state with a reset button.
- **Forms:** uppercase sans labels above fields that are only an ink underline (`.input`; the message box is a full 1px box), `.picks` of square radio boxes, errors floating under the field, a filled moss submit (`.btn-solid`), and a success panel that repeats what was asked for.
- **Footer:** a thin up arrow, five columns (an 18px serif heading and small underlined sans links in each), then the wordmark at header size and the credit line under the second column.

## Do's and Don'ts

- Do let the first picture fill most of the screen and put the header on it. Don't start with a text hero, a split hero or a picture inside a frame.
- Do keep type small and flat: 36px is the largest size anywhere, including on a picture. Don't add a display size.
- Do use the outlined box for links that act as buttons and the filled moss button for submitting a form. Don't add pill buttons or gradients.
- Do keep the cream strip right under the hero as one line that opens. Don't move the sign-up into a pop-up.
- Do keep the wordmark the same size in the header, the menu and the footer.
- Do keep pictures square-cornered, with only the top and bottom veil. Don't add rounded corners, shadows or borders.
- Don't use emoji, icon fonts, carousels that move on their own, parallax or video backgrounds.

## Voice

Plain, warm and specific, like a letter from the kitchen. First person plural ("we pick", "we close for six weeks"), short sentences, the names of ingredients and places, exact days and times. No superlatives and no hype ("world-class", "unforgettable", "elevated", "curated", "culinary journey"), no exclamation marks. Menu lines are a few words with commas ("Celeriac baked in salt"), the description one quiet sentence.
