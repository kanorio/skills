---
# Values below are generated from references/tokens (W3C DTCG 2025.10): edit the tokens, then run the generator. name and description are written by hand.
version: alpha
name: "Kordo"
description: "A white, quiet retail frame of black type, small pills and gray product tiles, broken open every few scrolls by a full-bleed color campaign photograph that carries one condensed uppercase headline."
colors:
  primary: "{colors.light.accent}"
  on-primary: "{colors.light.accent-text}"
  surface: "{colors.light.surface}"
  on-surface: "{colors.light.text}"
  palette:
    blue-300: "oklch(30% 0.05 235)"
    blue-860: "oklch(86% 0.05 230)"
    green-280: "oklch(28% 0.04 145)"
    green-500: "oklch(50% 0.13 158)"
    green-720: "oklch(72% 0.15 158)"
    green-890: "oklch(89% 0.06 145)"
    green-950: "oklch(95% 0.02 145)"
    neutral-0-a0: "oklch(0% 0 0 / 0)"
    neutral-0-a16: "oklch(0% 0 0 / 0.16)"
    neutral-0-a18: "oklch(0% 0 0 / 0.18)"
    neutral-0-a50: "oklch(0% 0 0 / 0.5)"
    neutral-0-a55: "oklch(0% 0 0 / 0.55)"
    neutral-0-a60: "oklch(0% 0 0 / 0.6)"
    neutral-160: "oklch(16% 0 0)"
    neutral-178: "#111111"
    neutral-180: "oklch(18% 0 0)"
    neutral-180-a25: "oklch(18% 0 0 / 0.25)"
    neutral-220: "oklch(22% 0 0)"
    neutral-230: "oklch(23% 0.015 145)"
    neutral-260: "oklch(26% 0 0)"
    neutral-280: "oklch(28% 0 0)"
    neutral-340: "oklch(34% 0 0)"
    neutral-350: "oklch(35% 0 0)"
    neutral-400: "oklch(40% 0 0)"
    neutral-520: "oklch(52% 0.004 286)"
    neutral-550: "oklch(55% 0 0)"
    neutral-720: "oklch(72% 0.002 286)"
    neutral-720-2: "oklch(72% 0.004 286)"
    neutral-820: "oklch(82% 0 0)"
    neutral-840: "oklch(84% 0.002 286)"
    neutral-860: "oklch(86% 0 0)"
    neutral-920: "oklch(92% 0 0)"
    neutral-965: "oklch(96.5% 0 0)"
    neutral-970: "oklch(97% 0 0)"
    neutral-1000: "oklch(100% 0 0)"
    neutral-1000-2: "#ffffff"
    neutral-1000-a92: "oklch(100% 0 0 / 0.92)"
    orange-540: "oklch(54% 0.2 33)"
    orange-640: "oklch(64% 0.21 38)"
    orange-660: "oklch(66% 0.2 40)"
    orange-700: "oklch(70% 0.17 35)"
  light:
    bg: "{colors.palette.neutral-1000}"
    surface: "{colors.palette.neutral-965}"
    tile: "{colors.palette.neutral-965}"
    text: "{colors.palette.neutral-180}"
    text-muted: "{colors.palette.neutral-520}"
    border: "{colors.palette.neutral-840}"
    border-strong: "{colors.palette.neutral-180}"
    accent: "{colors.palette.neutral-180}"
    accent-text: "{colors.palette.neutral-1000}"
    accent-hover: "{colors.palette.neutral-400}"
    disabled: "{colors.palette.neutral-920}"
    disabled-text: "{colors.palette.neutral-720}"
    sale: "{colors.palette.orange-540}"
    ok: "{colors.palette.green-500}"
    member: "{colors.palette.orange-640}"
    map-land: "{colors.palette.green-950}"
    map-park: "{colors.palette.green-890}"
    map-water: "{colors.palette.blue-860}"
    map-road: "{colors.palette.neutral-1000}"
    member-text: "{colors.palette.neutral-1000}"
  dark:
    bg: "{colors.palette.neutral-160}"
    surface: "{colors.palette.neutral-220}"
    tile: "{colors.palette.neutral-260}"
    text: "{colors.palette.neutral-970}"
    text-muted: "{colors.palette.neutral-720-2}"
    border: "{colors.palette.neutral-350}"
    border-strong: "{colors.palette.neutral-970}"
    accent: "{colors.palette.neutral-970}"
    accent-text: "{colors.palette.neutral-160}"
    accent-hover: "{colors.palette.neutral-820}"
    disabled: "{colors.palette.neutral-280}"
    disabled-text: "{colors.palette.neutral-550}"
    sale: "{colors.palette.orange-700}"
    ok: "{colors.palette.green-720}"
    member: "{colors.palette.orange-660}"
    map-land: "{colors.palette.neutral-230}"
    map-park: "{colors.palette.green-280}"
    map-water: "{colors.palette.blue-300}"
    map-road: "{colors.palette.neutral-340}"
    member-text: "{colors.palette.neutral-1000}"
typography:
  display:
    fontFamily: "Anton"
    fontSize: 4.75rem
  h1:
    fontFamily: "Anton"
    fontSize: 2rem
  h2:
    fontFamily: "Anton"
    fontSize: 1.5rem
  h3:
    fontFamily: "Anton"
    fontSize: 1.25rem
  body:
    fontFamily: "Hanken Grotesk"
    fontSize: 1rem
  small:
    fontFamily: "Hanken Grotesk"
    fontSize: 0.875rem
rounded:
  card: 0px
  control: 999px
  media: 0px
  panel: 12px
  swatch: 4px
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
  "10": 120px
---

## Overview

The look in one sentence: a white, quiet retail frame of black type, small pills and gray product tiles, broken open every few scrolls by a full-bleed color campaign photograph that carries one condensed uppercase headline.

## Colors

All values live as CSS custom properties on `:root` (light) and `:root[data-theme="dark"]` (plus the `prefers-color-scheme` block) in `assets/template.html`, and as W3C design tokens in `references/tokens/`. Change them there, never inline.

<!-- generated:colors:start -->
| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--bg` | `oklch(100% 0 0)` | `oklch(16% 0 0)` | the page, the header, the footer |
| `--surface` | `oklch(96.5% 0 0)` | `oklch(22% 0 0)` | utility bar, promo strip, search pill, rail arrows, table heads |
| `--tile` | `oklch(96.5% 0 0)` | `oklch(26% 0 0)` | behind every product image, so products sit on one even studio sweep |
| `--text` | `oklch(18% 0 0)` | `oklch(97% 0 0)` | names and headings / categories, color counts, footer and menu links |
| `--text-muted` | `oklch(52% 0.004 286)` | `oklch(72% 0.004 286)` | names and headings / categories, color counts, footer and menu links |
| `--border` | `oklch(84% 0.002 286)` | `oklch(35% 0 0)` | dividers, fields, chips / selected size, focused field |
| `--border-strong` | `oklch(18% 0 0)` | `oklch(97% 0 0)` | dividers, fields, chips / selected size, focused field |
| `--accent` | `oklch(18% 0 0)` | `oklch(97% 0 0)` | the solid pill, pressed chips, checked choices, the switch |
| `--accent-text` | `oklch(100% 0 0)` | `oklch(16% 0 0)` | the solid pill, pressed chips, checked choices, the switch |
| `--accent-hover` | `oklch(40% 0 0)` | `oklch(82% 0 0)` | the solid pill, pressed chips, checked choices, the switch |
| `--disabled` | `oklch(92% 0 0)` | `oklch(28% 0 0)` | a button that cannot be used yet (empty bag checkout) |
| `--disabled-text` | `oklch(72% 0.002 286)` | `oklch(55% 0 0)` | a button that cannot be used yet (empty bag checkout) |
| `--sale` | `oklch(54% 0.2 33)` | `oklch(70% 0.17 35)` | "Just in", "Bestseller" and "Sale" labels, closed stores, errors. Never a button, never a heading |
| `--ok` | `oklch(50% 0.13 158)` | `oklch(72% 0.15 158)` | "20% off", the free-delivery meter, "Open" in the store list, success icons |
| `--member` | `oklch(64% 0.21 38)` | `oklch(66% 0.2 40)` | the membership marquee only |
| `--member-text` | `oklch(100% 0 0)` | `oklch(100% 0 0)` | the membership marquee only |
<!-- generated:colors:end -->

These are not single color tokens, so they are described by hand:

| Token | Light | Dark | Use |
|---|---|---|---|
| `--map-*` | pale green land, light blue water, white roads | dark equivalents | the drawn map on the store finder |

The chrome has no brand color: white, black type and one gray. Color comes from the photographs and the products, and the photographs are full, saturated color. The only other colors are retail signals (red-orange labels, green savings) and the orange membership marquee.

## Typography

- **Anton** for campaign headlines: a heavy condensed grotesque, uppercase through CSS, line-height 0.9, letter-spacing 0. `.display` runs from 40px on phones to 76px at 1440 and does not grow past that. It sits on campaign bands, on centered statements ("The everyday line", "Shoes on rotation"), on the help page ("Here to help"), on the about statement and the 404. Sizes stay modest: the photograph is the big thing, not the type.
- **Hanken Grotesk** for everything else at 400 and 500:
  - `.h1` 32px 500: big section titles with a sentence under them ("From the club"), article titles, titles on wide photo tiles.
  - `.h2` 24px 500: section titles, page titles ("Kordo Running", "Bag", the shop title with its count), titles on photo tiles.
  - `.h3` 20px 500: labels under photo cards, story card titles, the product name on the product page, accordion questions, membership perks.
  - Body 16px with a 1.5 line height; product names, prices, buttons and navigation 16px 500. Articles and the article dek are 20px. Footer and mega menu links are 12px and 14px 500 in gray.
- Labels above headlines (`.eyebrow`) are 16px 500 in sentence case, not small spaced capitals.
- Prices are 16px 500; the old price is struck through in muted gray and the saving is green.

## Layout

- Full-bleed: campaign bands run edge to edge; everything else sits in a fluid 20 to 48px gutter, up to 1920px.
- Section rhythm: a 24px title on the left, an optional "Shop all" link and two round gray arrows on the right, then the content 24px below. Sections are 40 to 64px apart; bands sit flush against each other and against the sections around them.
- Gaps between tiles and cards are tight: 12px on desktop, 8px on phones. Product rows get 40px between them so the text breathes.
- Radius: every control is a full pill (buttons, chips, search, quantity stepper, arrows, slide controls). Campaign photographs, photo cards and product tiles are square-cornered. Color swatches and size boxes take 4px; fields and the help search 8px.
- Grids: the shop is three columns beside a 240px filter column, four when filters are hidden, two below 1024px. Rails show three cards (four for sport cards and recommendations), about two on tablets and one and a bit on phones.

## Elevation & Depth

- No shadows on cards, tiles or buttons. Depth comes from photographs.
- The only shadows are the mega menu's soft edge, the added-to-bag popover and the phone menu.
- Photographs get a bottom-up black gradient so white type reads, and nothing else on top.
- The page and the footer are white in light mode. There is no black band: dark surfaces come only from photographs.

## Signature elements

Keep the first four on every page that sells, and at least six on the home page.

1. **Campaign bands.** A full-bleed color photograph, an optional label, a `.display` headline of two to six words, one 16px sentence and one or two small white pills. On the home page the copy sits bottom left; on department and membership pages it is centered (left on phones). Department pages can rotate two or three bands with round white pause, previous and next buttons in the corner.
2. **Gray product tiles.** Every product sits on the same square `--tile` gray, contained with even padding; on the shop grid a row of small color swatches sits under the tile, then a label line (red-orange for "Just in", "Bestseller" and "Sale", black for everything else), the name, the category, the color count and the price.
3. **Small pills.** White pills on photographs, one solid black pill for the main action (48px, 60px for "Add to bag" and "Checkout"), outlined pills for secondary actions and filters. Nothing is a text link pretending to be a button.
4. **Photo cards with the label below.** Three square photographs in a row with a 20px label under each, the default way into a category.
5. **Rails.** Horizontal scroll-snap rows of cards with round gray arrow buttons in the section head, disabled at the ends.
6. **The centered statement.** A `.display` heading centered on white and a row of small product shots with tiny labels under them.
7. **The sub-brand lockup.** A small centered mark with a condensed, slanted word ("Club 5:30") that opens the band below it.
8. **Department header.** A 24px page title on the left and a row of category links beside it, above everything else on department, stories and membership pages.
9. **The mega menu.** Hovering a main link opens a white panel of four or five link columns under the header.
10. **The white footer.** Four columns of 12px gray links, the country on the right, then copyright and legal links in one small row. On the home and department pages four columns of category links sit right above it.

## Components

- **Utility bar:** 36px, gray, 12px medium; a one-line promise on the left, "Stores | Help | Join us" on the right. Desktop only.
- **Header:** white, sticky, hides while scrolling down and returns on the way up. The mark and condensed wordmark on the left, five centered links that underline on hover and on the current page, then a gray search pill (icon only below 1280px), the theme toggle and the bag with its count inside the icon. Below 1024px: the mark, a search icon, theme, bag and a menu button. The menu is a right-hand drawer about 82% wide with the dimmed page showing on the left: 24px links, the search, store and help links and a join prompt; the search icon opens it with the search focused.
- **Mega menu:** a full-width white panel under the header with four or five link columns of three to five links: a 16px semibold column title and 14px medium gray links.
- **Promo strip:** gray, centered, one short offer at a time with an underlined link, rotating every six seconds.
- **Product card:** see signature 2. The whole card is the link; the image zooms 4% on hover.
- **Photo tile:** a photograph with copy on it: an optional label, a 24px or 32px title, a sentence and a white pill on the bottom left.
- **Shop:** a 24px title with the live count, "Hide filters" and "Sort by" on the right; on phones a row of underlined category tabs and a row of outlined filter pills (Filters, In stock nearby, On sale) under the title; a filter column with an "In stock nearby" switch, underlined category links, then checkbox groups separated by hairlines; one promo tile spanning two columns after the fourth product; an empty state with "Clear filters".
- **Product page:** the name (20px 500), category and price at the top of the buying column (above the gallery on phones); the gallery is a horizontal carousel of gray squares flush with the left edge of the window, the next image peeking in, a "Highly rated" pill top left, dots bottom left and round arrows bottom right; color thumbnails, a size grid of bordered boxes (sold-out sizes struck through on gray), a full-width black "Add to bag" pill, an outlined "Favorite" pill, delivery notes, a paragraph, a bullet list, "View product details" and accordions. On phones a black full-width "Add to bag" bar stays at the bottom while the main button is out of view.
- **Added popover:** drops in at the top right with the product, the size and two pills ("View bag", "Checkout"), and closes itself after six seconds.
- **Bag:** "Bag" and one plain line when empty; line items with a 150px gray tile, a pill quantity stepper whose minus turns into a trash can at one, and the line price; a free-delivery meter; a sticky summary with a promo code disclosure, totals, a member note and a 60px checkout pill (gray while disabled); a recommendations rail below.
- **Article:** a quiet editorial column: a small topic line, a 32px title, a 20px dek, the date, a photograph inside the column, 20px body text, an inline black pill, a product rail inside the article, a quote, FAQ accordions and a related stories rail.
- **Membership:** department header, a centered campaign band with one pill, benefit photo tiles, perk columns of a 20px title and a short line, the orange marquee, the sign-up form and FAQ accordions.
- **Help:** a short title centered in condensed capitals over a 56px search field, the top questions in three link columns, "Contact us" in three icon columns, then the FAQ and the message form.
- **Store finder:** a list column (title, search, count, "Open now" chip, stores with address and open or closed state) beside a drawn map with numbered black pins; on phones the map sits on top.
- **Forms:** labels above 56px fields with an 8px radius and a 1px border that thickens on focus; choice pills for multi-select; errors in red below each field, in space that is always reserved; the success state replaces the fields with a gray panel and a green check.
- **Footer:** white, a hairline, four columns of 12px links and the country, then the copyright and legal links.

## Do's and Don'ts

- Do let photographs and products bring the color. Don't add a brand accent to the chrome, gradients on buttons or tinted section backgrounds; the orange is for the membership marquee only.
- Do write headlines in normal case in the source and let CSS uppercase them. Don't type capitals.
- Do keep one display headline per screen, two to six words. Don't put a sentence in Anton, and don't push it past 76px.
- Do use the grotesque for titles on photo tiles and cards (24px or 32px); keep Anton for the band headlines and centered statements.
- Do keep product tiles one consistent gray with the product contained, never cropped. One promo tile spanning two columns is the only photograph inside the product grid.
- Don't round photographs or product tiles, add card shadows, outline cards, add black bands, use emoji or icon fonts.
- Don't use red-orange for anything but labels, sale, closed and errors; don't use green for anything but savings, open and success.

## Voice

Short, direct and physical. Headlines are imperatives or claims of two to six words ("Own every mile", "Earn the dark", "Better as a member"). The sentence under them is concrete and calm: what it is, who it is for, one specific detail. Product copy says what changed and why it matters on the run. No exclamation marks, no superlatives you cannot prove, no "revolutionary".
