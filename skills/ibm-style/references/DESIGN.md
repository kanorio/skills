---
# Values below are generated from references/tokens (W3C DTCG 2025.10): edit the tokens, then run the generator. name and description are written by hand.
version: alpha
name: "Varrow"
description: "White pages on a strict grid, one corporate blue with a purple kept for highlights, large light headlines, outlined cards with 4px corners and a blue arrow in the corner, a thin masthead with a mega menu, dark photo heroes on inner pages, grey \"next step\" bands and a near-black footer."
colors:
  primary: "{colors.light.accent}"
  on-primary: "{colors.light.accent-text}"
  surface: "{colors.light.layer}"
  on-surface: "{colors.light.text}"
  palette:
    green-520: "oklch(52% 0.14 148)"
    green-740: "oklch(74% 0.16 150)"
    indigo-280: "oklch(28% 0.13 266)"
    indigo-330: "oklch(33% 0.12 263)"
    indigo-400: "oklch(40% 0.17 264)"
    indigo-420: "oklch(42% 0.17 264)"
    indigo-420-2: "oklch(42% 0.2 264)"
    indigo-470: "oklch(47% 0.22 263)"
    indigo-525: "oklch(52.5% 0.235 263)"
    indigo-725: "oklch(72.5% 0.14 262)"
    indigo-810: "oklch(81% 0.09 262)"
    indigo-820: "oklch(82% 0.085 262)"
    indigo-830: "oklch(83% 0.08 262)"
    indigo-905: "oklch(90.5% 0.045 260)"
    neutral-0: "#000000"
    neutral-0-a20: "oklch(0% 0 0 / 0.2)"
    neutral-0-a60: "oklch(0% 0 0 / 0.6)"
    neutral-120: "oklch(12% 0 0)"
    neutral-120-a0: "oklch(12% 0 0 / 0)"
    neutral-120-a70: "oklch(12% 0 0 / 0.7)"
    neutral-145: "oklch(14.5% 0 0)"
    neutral-205: "oklch(20.5% 0 0)"
    neutral-205-a50: "oklch(20.5% 0 0 / 0.5)"
    neutral-268: "oklch(26.8% 0 0)"
    neutral-318: "oklch(31.8% 0 0)"
    neutral-340: "oklch(34% 0 0)"
    neutral-435: "oklch(43.5% 0 0)"
    neutral-580: "oklch(58% 0 0)"
    neutral-640: "oklch(64% 0 0)"
    neutral-830: "oklch(83% 0 0)"
    neutral-910: "oklch(91% 0 0)"
    neutral-935: "oklch(93.5% 0 0)"
    neutral-967: "oklch(96.7% 0 0)"
    neutral-968: "oklch(96.8% 0.018 300)"
    neutral-1000: "oklch(100% 0 0)"
    orange-520: "oklch(52% 0.2 27)"
    orange-710: "oklch(71% 0.17 22)"
    purple-830: "oklch(83% 0.09 300)"
    violet-280: "oklch(28% 0.11 297)"
    violet-450: "oklch(45% 0.17 295)"
    violet-555: "oklch(55.5% 0.25 293)"
    violet-700: "oklch(70% 0.17 296)"
  light:
    bg: "{colors.palette.neutral-1000}"
    layer: "{colors.palette.neutral-967}"
    layer-hover: "{colors.palette.neutral-935}"
    layer-on: "{colors.palette.neutral-1000}"
    text: "{colors.palette.neutral-205}"
    text-2: "{colors.palette.neutral-435}"
    border: "{colors.palette.neutral-910}"
    border-card: "{colors.palette.neutral-830}"
    border-strong: "{colors.palette.neutral-640}"
    link: "{colors.palette.indigo-525}"
    focus: "{colors.palette.indigo-525}"
    tint: "{colors.palette.indigo-905}"
    tint-text: "{colors.palette.indigo-420-2}"
    accent-2: "{colors.palette.violet-555}"
    tint-2: "{colors.palette.neutral-968}"
    line-2: "{colors.palette.purple-830}"
    band: "{colors.palette.neutral-205}"
    danger: "{colors.palette.orange-520}"
    success: "{colors.palette.green-520}"
    m2: "{colors.palette.indigo-820}"
    m3: "{colors.palette.indigo-280}"
    m4: "{colors.palette.neutral-935}"
    m5: "{colors.palette.neutral-205}"
    accent: "{colors.palette.indigo-525}"
    accent-hover: "{colors.palette.indigo-470}"
    accent-text: "{colors.palette.neutral-1000}"
    promo: "{colors.palette.neutral-340}"
    m1: "{colors.palette.indigo-525}"
    m6: "{colors.palette.violet-555}"
  dark:
    bg: "{colors.palette.neutral-205}"
    layer: "{colors.palette.neutral-268}"
    layer-hover: "{colors.palette.neutral-318}"
    layer-on: "{colors.palette.neutral-318}"
    text: "{colors.palette.neutral-967}"
    text-2: "{colors.palette.neutral-830}"
    border: "{colors.palette.neutral-340}"
    border-card: "{colors.palette.neutral-435}"
    border-strong: "{colors.palette.neutral-580}"
    link: "{colors.palette.indigo-725}"
    focus: "{colors.palette.neutral-1000}"
    tint: "{colors.palette.indigo-330}"
    tint-text: "{colors.palette.indigo-905}"
    accent-2: "{colors.palette.violet-700}"
    tint-2: "{colors.palette.violet-280}"
    line-2: "{colors.palette.violet-450}"
    band: "{colors.palette.neutral-145}"
    danger: "{colors.palette.orange-710}"
    success: "{colors.palette.green-740}"
    m2: "{colors.palette.indigo-400}"
    m3: "{colors.palette.indigo-810}"
    m4: "{colors.palette.neutral-318}"
    m5: "{colors.palette.neutral-967}"
    accent: "{colors.palette.indigo-525}"
    accent-hover: "{colors.palette.indigo-470}"
    accent-text: "{colors.palette.neutral-1000}"
    promo: "{colors.palette.neutral-340}"
    m1: "{colors.palette.indigo-525}"
    m6: "{colors.palette.violet-555}"
typography:
  display:
    fontFamily: "Public Sans"
    fontSize: 3.375rem
  h1:
    fontFamily: "Public Sans"
    fontSize: 3.375rem
  h2:
    fontFamily: "Public Sans"
    fontSize: 3.375rem
  h3:
    fontFamily: "Public Sans"
    fontSize: 2rem
  body:
    fontFamily: "Public Sans"
    fontSize: 1rem
  small:
    fontFamily: "Public Sans"
    fontSize: 0.875rem
  mono:
    fontFamily: "DM Mono"
rounded:
  card: 4px
  control: 4px
  media: 0px
  pill: 999px
spacing:
  "1": 2px
  "2": 4px
  "3": 8px
  "4": 12px
  "5": 16px
  "6": 24px
  "7": 32px
  "8": 40px
  "9": 48px
  "10": 64px
  "11": 80px
  "12": 96px
  "13": 112px
---

## Overview

The look in one sentence: white pages on a strict grid, one corporate blue with a purple kept for highlights, large light headlines, outlined cards with 4px corners and a blue arrow in the corner, a thin masthead with a mega menu, dark photo heroes on inner pages, grey "next step" bands and a near-black footer.

## Colors

Every color is one custom property on `:root` written as `light-dark(<light>, <dark>)` in `assets/template.html`. The page follows the system setting; the toggle pins a theme by setting `data-theme="light"` or `"dark"` on `<html>`, which only changes `color-scheme`. The same values are in `references/tokens/`.

<!-- generated:colors:start -->
| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--bg` | `oklch(100% 0 0)` | `oklch(20.5% 0 0)` | the page and outlined cards |
| `--layer` | `oklch(96.7% 0 0)` | `oklch(26.8% 0 0)` | grey cards, bands, fields, the mega menu side, hover on cards, rows and menu items |
| `--layer-hover` | `oklch(93.5% 0 0)` | `oklch(31.8% 0 0)` | grey cards, bands, fields, the mega menu side, hover on cards, rows and menu items |
| `--layer-on` | `oklch(100% 0 0)` | `oklch(31.8% 0 0)` | fields that sit on a grey card |
| `--text` | `oklch(20.5% 0 0)` | `oklch(96.7% 0 0)` | headlines and body / eyebrows, captions, labels |
| `--text-2` | `oklch(43.5% 0 0)` | `oklch(83% 0 0)` | headlines and body / eyebrows, captions, labels |
| `--border` | `oklch(91% 0 0)` | `oklch(34% 0 0)` | rules and list lines / card and plan outlines / field underlines and select boxes |
| `--border-card` | `oklch(83% 0 0)` | `oklch(43.5% 0 0)` | rules and list lines / card and plan outlines / field underlines and select boxes |
| `--border-strong` | `oklch(64% 0 0)` | `oklch(58% 0 0)` | rules and list lines / card and plan outlines / field underlines and select boxes |
| `--link` | `oklch(52.5% 0.235 263)` | `oklch(72.5% 0.14 262)` | text links, the home headline, link lists, pictograms, arrows |
| `--tint` | `oklch(90.5% 0.045 260)` | `oklch(33% 0.12 263)` | blue tags, the careers hero, text selection |
| `--tint-text` | `oklch(42% 0.2 264)` | `oklch(90.5% 0.045 260)` | blue tags, the careers hero, text selection |
| `--accent-2` | `oklch(55.5% 0.25 293)` | `oklch(70% 0.17 296)` | the featured plan's flag, fill and outline, plan check marks, "new" and report tags, soft promo cards |
| `--tint-2` | `oklch(96.8% 0.018 300)` | `oklch(28% 0.11 297)` | the featured plan's flag, fill and outline, plan check marks, "new" and report tags, soft promo cards |
| `--line-2` | `oklch(83% 0.09 300)` | `oklch(45% 0.17 295)` | the featured plan's flag, fill and outline, plan check marks, "new" and report tags, soft promo cards |
| `--band` | `oklch(20.5% 0 0)` | `oklch(14.5% 0 0)` | the footer |
| `--danger` | `oklch(52% 0.2 27)` | `oklch(71% 0.17 22)` | form errors / the success notice edge |
| `--success` | `oklch(52% 0.14 148)` | `oklch(74% 0.16 150)` | form errors / the success notice edge |
| `--m2` | `oklch(82% 0.085 262)` | `oklch(40% 0.17 264)` | the geometric art and initials blocks only |
| `--m3` | `oklch(28% 0.13 266)` | `oklch(81% 0.09 262)` | the geometric art and initials blocks only |
| `--m4` | `oklch(93.5% 0 0)` | `oklch(31.8% 0 0)` | the geometric art and initials blocks only |
| `--m5` | `oklch(20.5% 0 0)` | `oklch(96.7% 0 0)` | the geometric art and initials blocks only |
| `--accent` | `oklch(52.5% 0.235 263)` | `oklch(52.5% 0.235 263)` | primary buttons, the section bar action, active indicators, promo cards |
| `--accent-hover` | `oklch(47% 0.22 263)` | `oklch(47% 0.22 263)` | primary buttons, the section bar action, active indicators, promo cards |
| `--accent-text` | `oklch(100% 0 0)` | `oklch(100% 0 0)` | primary buttons, the section bar action, active indicators, promo cards |
| `--promo` | `oklch(34% 0 0)` | `oklch(34% 0 0)` | the promo strip under a section bar |
| `--m1` | `oklch(52.5% 0.235 263)` | `oklch(52.5% 0.235 263)` | the geometric art and initials blocks only |
| `--m6` | `oklch(55.5% 0.25 293)` | `oklch(55.5% 0.25 293)` | the geometric art and initials blocks only |
<!-- generated:colors:end -->

Blue does the work: buttons, links, indicators, arrows. Purple is a second, smaller voice for "this one is special": the featured plan, a "new" tag, a soft promo card. Everything else is a grey. Red and green appear only inside forms. Photo heroes keep white text in both themes; the footer re-maps the tokens locally (`.ft`), so components placed in it work unchanged.

## Typography

- **Public Sans** (variable, 100 to 900) for everything readable; **DM Mono** (400) for small machine-like figures: dates in lists, durations, counts, filter counts, the 404 code and the big figures in industry outcomes.
- Display and H1: weight 300, 36 to 54px, line-height 1.17, no letter-spacing. The home H1 (`.display`) is set in `--link` blue; every other H1 is near-black, or white on a photo hero.
- Large section heads (`.h2`): the same size and weight as H1. Most sections open with one.
- Mid headings (`.h3`, 24 to 32px) and `.h4` (22 to 28px) are weight 400: grey-band headings, tab panels, the featured article, mega-menu-sized titles. Card titles (`.ct`) are 20px at 400. Small section labels (`.h5`, "Latest news", "Upcoming briefings") are 20px at 600.
- Leads and split-head intros are 18 to 22px at weight 400, line-height 1.4. Body is 16px at 400, line-height 1.5; card text is 14px.
- Two kinds of label above a title. **Kickers** (`.kicker`) open sections on offering, pricing and industry pages: 14px, weight 500, uppercase, 0.05em tracking, grey ("OVERVIEW", "FEATURES", "CASE STUDIES"). **Eyebrows** (`.eyebrow`) sit inside cards and heroes: 14px, regular, sentence case, grey.
- Big figures come in two kinds. Company facts (`.stats`) are large, light and blue on white. Results in a case study (`.stats.ink`) and prices are bold: 36 to 48px at weight 600 in near-black, with a small bold caption or unit.
- Quotes in case studies and articles use a serif (`--serif`, the system's serif) at 20 to 24px with a hanging opening quote and a bold sans name under it.
- Headlines are plain statements without a full stop. Two lines at most for H1.

## Layout

- Page width 1376px with 16 to 32px gutters; columns are separated by 32px, cards in a row by 16px.
- **Split heads**: the H2 in the left half and a 22px intro (plus an optional text link or button) in the right half (`.split`). Content follows full width below.
- Section padding 64 to 112px; page heads 24px above, 40 to 64px below. Spacing steps: 2, 4, 8, 12, 16, 24, 32, 40, 48, 64, 80, 96, 112px.
- **Radius**: 4px on buttons, cards, plans, the empty state and grey form cards; pill tags are fully round; the suggested-question chips are 8px with one square corner. Fields, the masthead, the section bar, bands, photo heroes, tabs and the mega menu stay square.

## Elevation & Depth

- Flat. The default card is white with a 1px light grey outline (`.card`); the quieter grey card (`.card.grey`) has no outline. Hover fills them one grey step. No card shadows.
- Lists are separated by 1px rules, never boxed.
- Down a page: white sections, an occasional grey band (`.band-grey`), a grey "next step" band before the footer (`.next`), the Stay connected strip, the near-black footer. Inner pages for stories, the company, events and contact open on a dark photo hero.
- The only shadow (`--shadow-overlay`) is under the mega menu, the assistant button and its chips.

## Signature elements

Keep at least five on the home page and the matching ones on inner pages.

1. **Large light headlines.** 54px at weight 300 for H1 and section heads; the home H1 in blue.
2. **Blue buttons with the arrow on the right.** 48px tall, 4px corners, label left and a 20px arrow right. Primary is solid blue, tertiary a blue outline that fills blue on hover, ghost is blue text, white outline on photos. Small 40px buttons inside plans and cards.
3. **Outlined cards with the corner arrow.** White, 1px grey outline, 4px corners; eyebrow, title, a short line and a blue arrow 16px from the bottom-right corner. Variants: a small square picture on the left (`.card-h`), a picture on top (`.card-img`), a wide card with a tag on the picture (`.card-w`), a client card with a bold blue name and one big figure.
4. **The masthead and the section bar.** A 48px masthead: brand, a short vertical rule, plain grey menu items with a chevron on the one that opens a mega menu, and icon buttons (search, theme, contact) on the right. On section pages a second bar (`.l1`) carries the section name in bold, its links with a 2px blue indicator, and a full-height blue action at the right edge.
5. **The mega menu.** A full-width white panel under the masthead: a grey category column with a blue "all" button at its foot, a blue arrow link and three columns of bold names with one grey line each; the page dims behind it.
6. **Kicker, split head, content.** Uppercase grey kicker, big light H2 on the left, 22px intro and a blue arrow link on the right.
7. **Dark photo heroes.** Case study, about, events and contact open on a full-width dark picture with a white light H1 at the top left, light blue breadcrumbs and the lead at the bottom left; on phones the text sits on a dark band above the picture.
8. **The catalog.** Lists of results, notes and products: checkbox groups in collapsible sections on the left with counts, a full-width search field, "1–8 of 8 items" and a sort select, a grid of outlined cards or a ruled list, and a pager.
9. **Grey "Take the next step" band.** A 32px heading, one line and two buttons before the footer.
10. **Big figures.** Fast facts as big light blue numbers on white; case study results as bold black numbers with a bold caption.
11. **The assistant.** A round blue-to-purple button fixed bottom right that opens three suggested questions as chips.

## Components

- **Masthead:** sticky, 48px, hairline below. Under 1056px the menu moves into a full-width panel (`<dialog class="sheet">`) opened by a menu button before the brand: one 48px row per item in 16px text with a rule under each, a chevron on rows that open a sub-panel (with a Back row at its top), the close button outlined in blue where the menu button was. The mega menu is hidden there.
- **Section bar:** 56px, under the masthead on offering, pricing, industry, field notes, article and careers views. The action at the right hides under 672px; the links scroll sideways.
- **Promo strip:** dark grey, centred: a bold light blue lead-in, one sentence and an arrow (`.promo`).
- **Home hero:** three columns: the blue H1 with the lead and two buttons at the bottom, a large flat illustration, and a "Latest news" link list. Four short cards with square pictures follow.
- **Light page hero (`.lh`):** breadcrumb and H1 at the top left, the lead and buttons at the bottom left, a product picture or illustration filling the right half.
- **Feature:** a dark geometric panel with a grey card overlapping its bottom-right corner, next to a blue link list ("More client results").
- **Link lists (`.ll`):** blue text, a rule between rows, an arrow at the end. Hairline lists (`.rl`) are black text with a small grey label.
- **Accordions:** native `<details>` rows with rules and a turning chevron. Feature accordions (`.acc.big`) use 20px titles next to a sticky picture; one opens at a time.
- **Contained tabs (`.ctabs`):** grey boxed tabs; the selected one turns white with a 2px blue line on top. Used for years in the origin story and clients in industry outcomes. Arrow keys move between them.
- **Plans:** four outlined columns. Name, "Starting at", the bold price and its unit, a small blue button, then a rule, a description and a list with purple check marks. The featured plan has a purple flag above it, a pale purple fill and a lavender outline. A pale purple "Compare every plan" bar opens a table.
- **Catalog:** see the signature list. Filter groups start closed on narrow screens so the results come first.
- **Case study and contact:** a sticky table of contents on the left where the section in view gets a 3px blue bar; sections separated by rules, each opening with a big light H2. On narrow screens the contents become a sticky row of links.
- **Article:** three columns: a boxed contents list, the text with "By <name>" in blue, and a rail of promo cards (solid blue, or pale purple with a lavender outline).
- **Forms:** labels 12px above; fields are grey with a bottom rule and no radius; focus and errors are a 2px inset outline; errors sit in a reserved line so nothing moves; a success notice with a green left edge replaces the form.
- **Stay connected:** a 32px heading and the newsletter field above the footer. Home and about show the heading over a photo card instead, with "Field notes newsletter subscription" as a large blue link on the right.
- **Footer:** near-black: a large brand on the left, two by two link groups, a region and language select on the right, then a rule and the legal links. Under 1056px the groups become an accordion of 48px rows with chevrons.

## Do's and Don'ts

- Do let white space, outlined cards, rules and grey bands carry the structure. Don't add card shadows or glows; gradients belong only inside illustrations and on the assistant button.
- Do keep blue for actions and links, and purple for the few things that must stand out. Don't use other hues outside pictures and form states.
- Do keep big headlines light. Don't bold, uppercase or track a headline; kickers are the only uppercase text.
- Do pin arrows to the right edge of buttons, cards and rows. Don't centre button labels or make buttons into pills.
- Do use documentary photographs and flat illustrations as the pictures, with the geometric art as an accent. Don't use stock photos as decoration, emoji or icon fonts.

## Voice

Plain, specific and calm, like an engineer explaining a plan: short sentences, concrete nouns, numbers with units, and the reader's own vocabulary ("lines", "shifts", "stops"). Claims are measured and qualified ("typical", "usually"). No exclamation marks, no superlatives, no hype words ("revolutionary", "seamless", "cutting-edge"), no em dashes.
