---
# Values below are generated from references/tokens (W3C DTCG 2025.10): edit the tokens, then run the generator. name and description are written by hand.
version: alpha
name: "Obra"
description: "Three tall stripes of saturated color fill every page, a new trio for each page, white type sits straight on them in big geometric letters, titles are set on blocks of a neighboring color, and every action is an outlined oval."
colors:
  primary: "{colors.light.accent}"
  on-primary: "{colors.light.accent-text}"
  surface: "{colors.light.text}"
  on-surface: "{colors.light.text}"
  palette:
    amber-350: "oklch(35% 0.07 70)"
    amber-570: "oklch(57% 0.115 70)"
    blue-250: "oklch(25% 0.05 228)"
    blue-330: "oklch(33% 0.085 242)"
    blue-400: "oklch(40% 0.075 228)"
    blue-560: "oklch(56% 0.13 242)"
    cyan-330: "oklch(33% 0.06 190)"
    cyan-545: "oklch(54.5% 0.095 190)"
    green-330: "oklch(33% 0.08 150)"
    green-545: "oklch(54.5% 0.14 150)"
    neutral-80-a62: "oklch(8% 0.01 285 / 0.62)"
    neutral-100: "oklch(10% 0.005 285)"
    neutral-100-a72: "oklch(10% 0.01 285 / 0.72)"
    neutral-100-a78: "oklch(10% 0.01 285 / 0.78)"
    neutral-120-a50: "oklch(12% 0.01 285 / 0.5)"
    neutral-130: "oklch(13% 0.005 285)"
    neutral-190: "oklch(19% 0.012 285)"
    neutral-940: "oklch(94% 0.006 70)"
    neutral-970: "oklch(97% 0.006 70)"
    neutral-1000: "oklch(100% 0 0)"
    orange-350: "oklch(35% 0.11 42)"
    orange-580: "oklch(58% 0.175 42)"
    pink-330: "oklch(33% 0.12 340)"
    pink-575: "oklch(57.5% 0.2 340)"
    purple-330: "oklch(33% 0.08 318)"
    purple-575: "oklch(57.5% 0.115 318)"
    red-330: "oklch(33% 0.12 5)"
    red-585: "oklch(58.5% 0.2 5)"
    violet-150: "oklch(15% 0.02 285)"
    violet-200: "oklch(20% 0.02 285)"
    violet-330: "oklch(33% 0.1 282)"
    violet-575: "oklch(57.5% 0.14 282)"
    yellow-890: "oklch(89% 0.165 96)"
  light:
    c-orange: "{colors.palette.orange-580}"
    c-pink: "{colors.palette.red-585}"
    c-blue: "{colors.palette.blue-560}"
    c-lilac: "{colors.palette.purple-575}"
    c-green: "{colors.palette.green-545}"
    c-teal: "{colors.palette.cyan-545}"
    c-peri: "{colors.palette.violet-575}"
    c-ochre: "{colors.palette.amber-570}"
    c-magenta: "{colors.palette.pink-575}"
    text: "{colors.palette.neutral-1000}"
    accent: "{colors.palette.neutral-1000}"
    accent-text: "{colors.palette.violet-200}"
    tag: "{colors.palette.neutral-1000}"
    tag-text: "{colors.palette.violet-200}"
    paper: "{colors.palette.neutral-1000}"
    ink: "{colors.palette.violet-200}"
    night: "{colors.palette.neutral-130}"
    deep: "{colors.palette.blue-400}"
    shade: "{colors.palette.neutral-120-a50}"
    s1: "{colors.palette.orange-580}"
    s2: "{colors.palette.red-585}"
    s3: "{colors.palette.blue-560}"
    bg: "{colors.palette.red-585}"
    border: "{colors.palette.neutral-1000}"
    focus: "{colors.palette.yellow-890}"
  dark:
    c-orange: "{colors.palette.orange-350}"
    c-pink: "{colors.palette.red-330}"
    c-blue: "{colors.palette.blue-330}"
    c-lilac: "{colors.palette.purple-330}"
    c-green: "{colors.palette.green-330}"
    c-teal: "{colors.palette.cyan-330}"
    c-peri: "{colors.palette.violet-330}"
    c-ochre: "{colors.palette.amber-350}"
    c-magenta: "{colors.palette.pink-330}"
    text: "{colors.palette.neutral-970}"
    accent: "{colors.palette.neutral-970}"
    accent-text: "{colors.palette.violet-150}"
    tag: "{colors.palette.neutral-970}"
    tag-text: "{colors.palette.violet-150}"
    paper: "{colors.palette.neutral-190}"
    ink: "{colors.palette.neutral-940}"
    night: "{colors.palette.neutral-100}"
    deep: "{colors.palette.blue-250}"
    shade: "{colors.palette.neutral-80-a62}"
    s1: "{colors.palette.orange-350}"
    s2: "{colors.palette.red-330}"
    s3: "{colors.palette.blue-330}"
    bg: "{colors.palette.red-330}"
    border: "{colors.palette.neutral-970}"
    focus: "{colors.palette.yellow-890}"
typography:
  display:
    fontFamily: "Outfit"
    fontSize: 8rem
  h1:
    fontFamily: "Outfit"
    fontSize: 4rem
  h2:
    fontFamily: "Outfit"
    fontSize: 3rem
  h3:
    fontFamily: "Outfit"
    fontSize: 1.5rem
  body:
    fontFamily: "Outfit"
    fontSize: 1rem
  small:
    fontFamily: "Outfit"
    fontSize: 0.875rem
rounded:
  card: 0px
  media: 0px
  pill: 999px
spacing:
  "1": 4px
  "2": 8px
  "3": 16px
  "4": 24px
  "5": 40px
  "6": 56px
  "7": 80px
  "8": 120px
  "9": 140px
---

## Overview

The look in one sentence: three tall stripes of saturated color fill every page, a new trio for each page, white type sits straight on them in big geometric letters, titles are set on blocks of a neighboring color, and every action is an outlined oval.

## Colors

All values live as CSS custom properties on `:root` in `assets/template.html`, and as W3C design tokens in `references/tokens/`. Change them there, never inline. The light theme is called "day" in copy and the dark theme "night"; both are complete.

<!-- generated:colors:start -->
| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--c-orange` | `oklch(58% 0.175 42)` | `oklch(35% 0.11 42)` | the palette every page draws its stripes from |
| `--c-pink` | `oklch(58.5% 0.2 5)` | `oklch(33% 0.12 5)` | the palette every page draws its stripes from |
| `--c-blue` | `oklch(56% 0.13 242)` | `oklch(33% 0.085 242)` | the palette every page draws its stripes from |
| `--c-lilac` | `oklch(57.5% 0.115 318)` | `oklch(33% 0.08 318)` | the palette every page draws its stripes from |
| `--c-green` | `oklch(54.5% 0.14 150)` | `oklch(33% 0.08 150)` | the palette every page draws its stripes from |
| `--c-teal` | `oklch(54.5% 0.095 190)` | `oklch(33% 0.06 190)` | the palette every page draws its stripes from |
| `--c-peri` | `oklch(57.5% 0.14 282)` | `oklch(33% 0.1 282)` | the palette every page draws its stripes from |
| `--c-ochre` | `oklch(57% 0.115 70)` | `oklch(35% 0.07 70)` | the palette every page draws its stripes from |
| `--c-magenta` | `oklch(57.5% 0.2 340)` | `oklch(33% 0.12 340)` | the palette every page draws its stripes from |
| `--text` | `oklch(100% 0 0)` | `oklch(97% 0.006 70)` | every word, rule and outline on the stripes |
| `--accent` | `oklch(100% 0 0)` | `oklch(97% 0.006 70)` | oval and pill hover fills, the filled "Tickets" pill, pressed filters |
| `--accent-text` | `oklch(20% 0.02 285)` | `oklch(15% 0.02 285)` | oval and pill hover fills, the filled "Tickets" pill, pressed filters |
| `--tag` | `oklch(100% 0 0)` | `oklch(97% 0.006 70)` | the small uppercase tags on pictures, error plates |
| `--tag-text` | `oklch(20% 0.02 285)` | `oklch(15% 0.02 285)` | the small uppercase tags on pictures, error plates |
| `--paper` | `oklch(100% 0 0)` | `oklch(19% 0.012 285)` | the reading surface: detail text, articles, legal text, the newsletter dialog |
| `--ink` | `oklch(20% 0.02 285)` | `oklch(94% 0.006 70)` | the reading surface: detail text, articles, legal text, the newsletter dialog |
| `--night` | `oklch(13% 0.005 285)` | `oklch(10% 0.005 285)` | the menu panel |
| `--deep` | `oklch(40% 0.075 228)` | `oklch(25% 0.05 228)` | the article head band |
| `--s1` | `oklch(58% 0.175 42)` | `oklch(35% 0.11 42)` | the three stripes of the current view; date plates, title plates, phone bands |
| `--s2` | `oklch(58.5% 0.2 5)` | `oklch(33% 0.12 5)` | the three stripes of the current view; date plates, title plates, phone bands |
| `--s3` | `oklch(56% 0.13 242)` | `oklch(33% 0.085 242)` | the three stripes of the current view; date plates, title plates, phone bands |
| `--focus` | `oklch(89% 0.165 96)` | `oklch(89% 0.165 96)` | the focus ring only |
<!-- generated:colors:end -->

These are not single color tokens, so they are described by hand:

| Token | Day (light, default) | Night (dark) | Use |
|---|---|---|---|
| `--stripes` | the gradient that paints them | the same | `body` |

**Palettes per view.** Each view sets its own trio on `:root[data-page="…"]` (the router writes `data-page`): exhibitions blue, pink, lilac; what's on blue, teal, periwinkle; magazine pink, orange, periwinkle; visit and tickets lilac, blue, teal; membership blue, magenta, lilac; and so on. The three colors are registered with `@property`, so moving between views cross-fades the stripes. Pick trios that keep a warm, a cool and a middle hue apart, and never put the same color in two stripes.

**Lightness is the accessibility rule.** White 16px text needs 4.5:1, which caps each day stripe at about 55 to 58% OKLCH lightness (greens and teals sit lower). When you change hues, keep the lightness and check white text on each one; the template's nine pass between 4.55:1 and 4.9:1.

## Typography

- One family: **Outfit**, variable weight, geometric and round. Weight 400 for every headline and every big line, whatever its tag (link rows, menu links, plan names, dates, plates); 500 only for text on color at 16px, labels, pills and captions.
- Measured ladder at 1440px, and the job of each step:

| Step | Size / weight / tracking / leading | Where |
|---|---|---|
| Display | 128px / 400 / -0.04em / 0.94 | page titles (on plates, left) and home section titles (centered) |
| H1 | 64px / 400 / -0.03em / 1.12 | the hero line, detail titles, big link rows |
| H2 | 48px / 400 / -0.021em / 1.02 | section labels in the left stripe, home card and row titles, ledes, plan names and prices |
| H3 | 24px / 400 / -0.02em / 1.33 | list card titles, compact event rows, hero cells |
| Plate | 24px / 400 | date and status plates |
| Body on color | 16px / 500 / 1.5 | every paragraph on the stripes |
| Reading | 20px / 400 / 1.625 | paragraphs on the white reading surface |
| Tag | 11px / 500 / +0.045em / uppercase | category tags on pictures only |

- Phones: display 52px, H1 36px, H2 28px; plates and body stay.
- No bold, no italics, no all-caps except the tag. Headlines are names or short descriptions without a period; full sentences only in the 404 and quotes.

## Layout

- **The stripe grid.** Three equal columns that match the stripes exactly (`.tri`), each with a 40px inside gutter at desktop (`--cell`). Content snaps to a stripe.
- **Inner pages read left to right:** the left stripe holds the section label (48px plus a one-line sub) or the facts and filters; the two right stripes hold the content (cards two per row, a wide card across both, rows, forms, the reading surface).
- **Home** is the exception: giant centered titles across all three stripes, one card or one row cell per stripe.
- **Phones:** the grid becomes one column and every cell takes the color of the stripe it sits on at desktop width, so the page becomes a stack of color bands.
- No max-width container; the reading surface keeps paragraphs to about 720px inside it.
- Hairlines are 2px white on color and 2px ink on paper. Sections are separated by space and hairlines.
- Radius: 50% for ovals (true ellipses), 999px for pills, 0 for everything else: pictures, plan boxes, the reading surface, plates, dialogs.

## Elevation & Depth

- No shadows, no blur, no gradients inside elements (except the dark fade under text on photographs).
- Type sits straight on the stripes. Short facts, lists and cards never get a box.
- Long text sits on a white reading surface (`.paper.read`) across the two right stripes: the detail view, articles and legal pages. In night it becomes deep ink.
- Membership plans are 2px outlined rectangles with an arrow, stacked in the two right stripes.
- The menu is a near-black panel over two stripes; the newsletter form is one white dialog.

## Signature elements

These make the style recognizable. Keep the first five on every page.

1. **Three full-height stripes, a new trio per page.** A three-stop gradient on `body`; the trio changes with the view and cross-fades.
2. **Title plates.** The page title at 128px, set line by line on a block of the third stripe's color, with a one-line sub plate in the second stripe's color under it, top left. Detail titles do the same at 64px over the picture.
3. **Outlined ovals.** 240 by 80px, 2px outline, 24px label, never filled. Hover fills white. A 112 by 32px mini oval next to the wordmark links back to the parent section on detail views.
4. **Header pills.** The wordmark on the left; on the right an outlined pill, a white filled "Tickets" pill (16px, 34px tall), a round theme button and a three-line menu icon. No text navigation in the header.
5. **Big link rows.** 64px labels with a small note and an arrow between 2px hairlines, at the foot of every page.
6. **The home hero.** A full-bleed dark photograph, the wordmark drawn as a hairline outline across it, the H1 on the left, status plates and an oval on the right, and three color cells along the bottom.
7. **Plates.** Dates and status in 24px on blocks of the stripe colors, stacked with no gap; white uppercase tags on pictures.

## Components

- **Header:** absolute over the page (it scrolls away), 80px tall. Detail views start their picture below it, so the stripes show behind the header.
- **Menu:** a `<dialog>` with a near-black panel over the right two stripes (full screen on phones): 48px link rows with 2px hairlines on the right and an underlined "Type to search" field under them that narrows the rows; in the middle a row of language links and a colors button, a building picture, an oval and three ticks.
- **Page head:** title plates top left across the stripes, then a 48px lede in the two right stripes, optionally with filter pills under it.
- **Exhibition card (`.xcard`):** a square-cornered picture with a tag top left and date plates bottom left; on home a centered 48px title, in listings a left-aligned 24px title (48px on the wide card, with the location on the right).
- **Event row, home (`.erow`):** when (48px, two lines), picture inset by the gutter, what (48px title and a sub), after a 2px hairline.
- **Agenda, listing (`.agenda`):** filters in the left stripe as rows with 2px rules (disclosure rows that open into pills, a checkbox); day labels at 48px; compact rows with a 150px picture, a 24px title, time and kind lines and an arrow.
- **Detail:** picture header with title plates, the left stripe with 48px dates, a facts list and an oval, and the reading surface on the right with a picture strip, a quote, link rows and related events.
- **Plans:** benefits as a dotted list in the left stripe; outlined plan boxes with name and price at 48px, a small line and an arrow.
- **Forms:** labels above underlined fields (2px), no boxes; errors are tag-colored plates that float under the field, so nothing moves while the visitor clicks. Success replaces the form with an outlined rectangle.
- **Carousel:** three cards per screen, each card on its stripe color, arrows over the pictures. **Perks:** photographs with a color title plate and one small line.
- **Footer:** "Stay in the loop" row (title, three ticks, an oval that opens the newsletter dialog), the big link rows for the view, supporters set as type, the legal line.

## Do's and Don'ts

- Do give each page its own trio. Don't reuse one trio for every page or add a fourth stripe.
- Do put page titles on plates at the top left. Don't center inner page titles; centered giant titles belong to home sections.
- Do use outlined ovals for actions and pills for the header and filters. Don't fill an oval or round a picture.
- Do set long text on the white reading surface. Don't put short facts, cards or lists in boxes.
- Do keep everything white on the stripes. Don't add gray text on color, shadows, blur or glass.
- Don't use emoji, icon fonts, filled icon sets or more than one font family. Icons are 2px line drawings with square ends; the big arrows in link rows, plans and carousels are heavier (3 to 3.5px).

## Voice

Public, plain and inviting, like a good museum label. Lead with what is on and when, then why it is worth the trip. Use real-sounding specifics (times, floors, prices, durations). Titles are names, not slogans. No exclamation marks, no em dashes, no "immersive", "world-class" or "unmissable", no lorem ipsum.
