---
# Values below are generated from references/tokens (W3C DTCG 2025.10): edit the tokens, then run the generator. name and description are written by hand.
version: alpha
name: "Plinth"
description: "A pale gray page that turns pure black in dark mode, large regular-weight headlines tracked tight, black pill buttons, white cards and hairlines, monospace only where a machine would print, and the product's own interface as the picture."
colors:
  primary: "{colors.light.accent}"
  on-primary: "{colors.light.accent-text}"
  surface: "{colors.light.surface}"
  on-surface: "{colors.light.text}"
  palette:
    amber-660: "oklch(66% 0.16 65)"
    green-500: "oklch(50% 0.13 152)"
    green-560: "oklch(56% 0.15 150)"
    green-730: "oklch(73% 0.17 150)"
    green-760: "oklch(76% 0.14 152)"
    indigo-500: "oklch(50% 0.19 260)"
    indigo-520: "oklch(52% 0.2 258)"
    indigo-560: "oklch(56% 0.21 260)"
    indigo-680: "oklch(68% 0.17 258)"
    indigo-720: "oklch(72% 0.14 255)"
    indigo-740: "oklch(74% 0.14 255)"
    neutral-0: "oklch(0% 0 0)"
    neutral-0-2: "#000000"
    neutral-0-a4: "oklch(0% 0 0 / 0.04)"
    neutral-0-a18: "oklch(0% 0 0 / 0.18)"
    neutral-0-a20: "oklch(0% 0 0 / 0.2)"
    neutral-0-a60: "oklch(0% 0 0 / 0.6)"
    neutral-0-a90: "oklch(0% 0 0 / 0.9)"
    neutral-60: "oklch(6% 0 0)"
    neutral-85: "oklch(8.5% 0 0)"
    neutral-105: "oklch(10.5% 0 0)"
    neutral-140: "oklch(14% 0 0)"
    neutral-160: "oklch(16% 0 0)"
    neutral-200: "oklch(20% 0 0)"
    neutral-200-a16: "oklch(20% 0 0 / 0.16)"
    neutral-205: "oklch(20.5% 0 0)"
    neutral-220: "oklch(22% 0 0)"
    neutral-300: "oklch(30% 0 0)"
    neutral-320: "oklch(32% 0 0)"
    neutral-340: "oklch(34% 0 0)"
    neutral-380: "oklch(38% 0 0)"
    neutral-420: "oklch(42% 0 0)"
    neutral-560: "oklch(56% 0 0)"
    neutral-580: "oklch(58% 0 0)"
    neutral-700: "oklch(70% 0 0)"
    neutral-720: "oklch(72% 0 0)"
    neutral-780: "oklch(78% 0 0)"
    neutral-840: "oklch(84% 0 0)"
    neutral-880: "oklch(88% 0 0)"
    neutral-900: "oklch(90% 0 0)"
    neutral-925: "oklch(92.5% 0 0)"
    neutral-935: "oklch(93.5% 0 0)"
    neutral-955: "oklch(95.5% 0 0)"
    neutral-960: "oklch(96% 0 0)"
    neutral-965: "oklch(96.5% 0 0)"
    neutral-970: "oklch(97% 0 0)"
    neutral-985: "oklch(98.5% 0 0)"
    neutral-1000: "oklch(100% 0 0)"
    neutral-1000-a8: "oklch(100% 0 0 / 0.08)"
    neutral-1000-a20: "oklch(100% 0 0 / 0.2)"
    orange-560: "oklch(56% 0.21 27)"
    orange-690: "oklch(69% 0.2 25)"
    pink-500: "oklch(50% 0.2 330)"
    pink-740: "oklch(74% 0.16 330)"
    yellow-800: "oklch(80% 0.15 75)"
  light:
    bg: "{colors.palette.neutral-985}"
    bg-subtle: "{colors.palette.neutral-965}"
    surface: "{colors.palette.neutral-1000}"
    surface-2: "{colors.palette.neutral-955}"
    surface-3: "{colors.palette.neutral-925}"
    text: "{colors.palette.neutral-205}"
    text-body: "{colors.palette.neutral-320}"
    text-muted: "{colors.palette.neutral-420}"
    text-faint: "{colors.palette.neutral-560}"
    border: "{colors.palette.neutral-935}"
    border-strong: "{colors.palette.neutral-880}"
    accent: "{colors.palette.neutral-205}"
    accent-hover: "{colors.palette.neutral-340}"
    accent-text: "{colors.palette.neutral-1000}"
    link: "{colors.palette.indigo-520}"
    focus: "{colors.palette.indigo-560}"
    success: "{colors.palette.green-560}"
    warning: "{colors.palette.amber-660}"
    danger: "{colors.palette.orange-560}"
    pass: "{colors.palette.neutral-200-a16}"
    syn-key: "{colors.palette.pink-500}"
    syn-str: "{colors.palette.green-500}"
    syn-fn: "{colors.palette.indigo-500}"
    mk-1: "{colors.palette.neutral-380}"
    mk-2: "{colors.palette.neutral-60}"
    halo: "{colors.palette.neutral-1000}"
  dark:
    bg: "{colors.palette.neutral-0}"
    bg-subtle: "{colors.palette.neutral-85}"
    surface: "{colors.palette.neutral-105}"
    surface-2: "{colors.palette.neutral-160}"
    surface-3: "{colors.palette.neutral-220}"
    text: "{colors.palette.neutral-960}"
    text-body: "{colors.palette.neutral-840}"
    text-muted: "{colors.palette.neutral-700}"
    text-faint: "{colors.palette.neutral-580}"
    border: "{colors.palette.neutral-220}"
    border-strong: "{colors.palette.neutral-300}"
    accent: "{colors.palette.neutral-970}"
    accent-hover: "{colors.palette.neutral-840}"
    accent-text: "{colors.palette.neutral-0}"
    link: "{colors.palette.indigo-720}"
    focus: "{colors.palette.indigo-680}"
    success: "{colors.palette.green-730}"
    warning: "{colors.palette.yellow-800}"
    danger: "{colors.palette.orange-690}"
    pass: "{colors.palette.neutral-1000-a20}"
    syn-key: "{colors.palette.pink-740}"
    syn-str: "{colors.palette.green-760}"
    syn-fn: "{colors.palette.indigo-740}"
    mk-1: "{colors.palette.neutral-1000}"
    mk-2: "{colors.palette.neutral-720}"
    halo: "{colors.palette.neutral-200}"
typography:
  display:
    fontFamily: "Instrument Sans"
    fontSize: 4rem
  h1:
    fontFamily: "Instrument Sans"
    fontSize: 3rem
  h2:
    fontFamily: "Instrument Sans"
    fontSize: 3.5rem
  h3:
    fontFamily: "Instrument Sans"
    fontSize: 1.5rem
  body:
    fontFamily: "Instrument Sans"
    fontSize: 1rem
  small:
    fontFamily: "Instrument Sans"
    fontSize: 0.875rem
  mono:
    fontFamily: "Fragment Mono"
rounded:
  card: 2px
  control: 6px
  media: 8px
  panel: 12px
  pill: 9999px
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
  "10": 144px
---

## Overview

The look in one sentence: a pale gray page that turns pure black in dark mode, large regular-weight headlines tracked tight, black pill buttons, white cards and hairlines, monospace only where a machine would print, and the product's own interface as the picture.

## Colors

Every color is one custom property on `:root` written as `light-dark(<light>, <dark>)` in `assets/template.html`. The page follows the system setting; the header toggle and the footer switch pin a theme by setting `data-theme="light"` or `"dark"` on `<html>`, which only changes `color-scheme`. The same values are in `references/tokens/`.

<!-- generated:colors:start -->
| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--bg` | `oklch(98.5% 0 0)` | `oklch(0% 0 0)` | the page |
| `--bg-subtle` | `oklch(96.5% 0 0)` | `oklch(8.5% 0 0)` | window sidebars and table heads / hover / selected tabs, filters and badges |
| `--surface` | `oklch(100% 0 0)` | `oklch(10.5% 0 0)` | cards, plans, windows, inputs, code blocks |
| `--surface-2` | `oklch(95.5% 0 0)` | `oklch(16% 0 0)` | window sidebars and table heads / hover / selected tabs, filters and badges |
| `--surface-3` | `oklch(92.5% 0 0)` | `oklch(22% 0 0)` | window sidebars and table heads / hover / selected tabs, filters and badges |
| `--text` | `oklch(20.5% 0 0)` | `oklch(96% 0 0)` | headlines, labels that matter, icons |
| `--text-body` | `oklch(32% 0 0)` | `oklch(84% 0 0)` | long reading / leads, descriptions and nav / timestamps and placeholders |
| `--text-muted` | `oklch(42% 0 0)` | `oklch(70% 0 0)` | long reading / leads, descriptions and nav / timestamps and placeholders |
| `--text-faint` | `oklch(56% 0 0)` | `oklch(58% 0 0)` | long reading / leads, descriptions and nav / timestamps and placeholders |
| `--border` | `oklch(93.5% 0 0)` | `oklch(22% 0 0)` | every edge and rule / inputs and the ring of secondary buttons |
| `--border-strong` | `oklch(88% 0 0)` | `oklch(30% 0 0)` | every edge and rule / inputs and the ring of secondary buttons |
| `--accent` | `oklch(20.5% 0 0)` | `oklch(97% 0 0)` | the primary button and solid badges |
| `--accent-hover` | `oklch(34% 0 0)` | `oklch(84% 0 0)` | the primary button and solid badges |
| `--accent-text` | `oklch(100% 0 0)` | `oklch(0% 0 0)` | the primary button and solid badges |
| `--link` | `oklch(52% 0.2 258)` | `oklch(72% 0.14 255)` | the footer status line, the "Continue with Email" link on sign up, focus rings. Links in prose stay in the text color with a gray underline. |
| `--focus` | `oklch(56% 0.21 260)` | `oklch(68% 0.17 258)` | the footer status line, the "Continue with Email" link on sign up, focus rings. Links in prose stay in the text color with a gray underline. |
| `--success` | `oklch(56% 0.15 150)` | `oklch(73% 0.17 150)` | status dots, failed runs, form errors |
| `--warning` | `oklch(66% 0.16 65)` | `oklch(80% 0.15 75)` | status dots, failed runs, form errors |
| `--danger` | `oklch(56% 0.21 27)` | `oklch(69% 0.2 25)` | status dots, failed runs, form errors |
| `--pass` | `oklch(20% 0 0 / 0.16)` | `oklch(100% 0 0 / 0.2)` | passing runs in history strips |
| `--syn-key` | `oklch(50% 0.2 330)` | `oklch(74% 0.16 330)` | code tokens; comments use `--text-faint` |
| `--syn-str` | `oklch(50% 0.13 152)` | `oklch(76% 0.14 152)` | code tokens; comments use `--text-faint` |
| `--syn-fn` | `oklch(50% 0.19 260)` | `oklch(74% 0.14 255)` | code tokens; comments use `--text-faint` |
| `--mk-1` | `oklch(38% 0 0)` | `oklch(100% 0 0)` | the shaded hero mark and its halo |
| `--mk-2` | `oklch(6% 0 0)` | `oklch(72% 0 0)` | the shaded hero mark and its halo |
| `--halo` | `oklch(100% 0 0)` | `oklch(20% 0 0)` | the shaded hero mark and its halo |
<!-- generated:colors:end -->

The style is almost colorless. Black, white and grays do the work; blue appears only as focus rings and the status line; status colors appear only as small dots and failed-run marks inside product screens.

## Typography

- **Instrument Sans** (variable, 400 to 700) for everything readable. **Fragment Mono** (400) for code, commands, price units (`/mo.`), figures inside product screens, the industry column of the customer table, the big figure on product pages and the uppercase footer status line.
- Marketing headlines are **regular weight**: display 64px at 450 (`.display`, home, pricing, product, contact, 404) with letter-spacing -0.06em and line-height 1; section H2 56px at 450, -0.06em, line-height 1; list and article H1 48px at 450 (`.h1`); card titles 24px at 450, -0.04em (`.h3`); the customers page uses a 72px display at 400 (`.display.xl`).
- **Docs are the exception**: the docs H1 is 56px at 600, H2 24px at 600, H3 16px at 600 (`.doc-h1`, `.prose h2`). Sign-up uses a 32px heading at 600, like an app screen.
- Body 16px at 400, line-height 1.5; articles 18px with line-height 1.56; docs 16px with line-height 1.7. Leads are 16 to 18px in `--text-muted`.
- No eyebrows above headlines. A page head is the headline alone (plus a lead or buttons when needed). Article and story pages put a small gray breadcrumb (`Blog / Engineering`) above the H1. An optional small sans label (`.label`, 13px, muted, sentence case) may sit above a figure or a sub-section on product pages.
- Headlines are short claims without a closing period: "Ship on green, not on retries". Two lines at most.

## Layout

- Full-bleed layout: the page runs to 1440px with 24px gutters (16px on phones), the header spans the full width, and headings start at the left gutter. Only articles and legal pages use a centered 680px column.
- Sections are separated by air, 72 to 144px, not by rules or colored bands.
- Home hero: the headline and two pill buttons on the left, the brand mark large and shaded on a soft white halo in the middle, three short lines on the right. On phones it centers: the mark, the headline, one mono line, and the two pills full width, stacked.
- Radius: 9999px pills for every call-to-action button, filter, tab and badge in the page; 6px for header buttons, inputs and the docs search; 2px for cards and the joined plan grid; 8px for product windows, code blocks and figures; 12px for docs cards, notes and success panels.
- Spacing steps: 4, 8, 12, 16, 24, 32, 48, 64, 96, 144px.

## Elevation & Depth

- Flat. White cards sit on the pale gray page without a border; plans, tables and windows use a 1px `--border`. No shadows on cards; secondary buttons and chips use a 1px ring (`box-shadow: 0 0 0 1px`) instead of a border.
- In dark mode the page is black, cards are near-black and every card gets a hairline ring so it still separates.
- No gradients inside components, no glows, no blur except the translucent sticky header and product sub-navigation. The only shading is the hero mark and the grayscale photo slot on customer story cards.

## Signature elements

Keep at least five on the home page.

1. **Regular-weight headlines.** Big (56 to 64px), weight 400 to 450, tracked to -0.06em, solid text color, no period.
2. **Pill buttons.** The primary is a solid black pill (white in dark mode), 40px in heroes and 36px elsewhere; the secondary is a white pill with a hairline ring. Header buttons are the exception: 32px with 6px corners.
3. **The product as the picture.** Case rows pair a section headline with a product window (`.window.fade`, fading out at the bottom) and, beside it, one customer result in 24px text (`.claim`, the result in the text color, the rest muted) over a short "Features" link list.
4. **The shaded mark on a halo.** The brand's own mark, drawn large with a soft top-to-bottom shade and a drop shadow, centered in the home hero on a white radial halo.
5. **White cards on pale gray.** Blog cards, bento tiles and plans are white rectangles with 2px corners; text-only, no cover images.
6. **Monospace where a machine prints.** Code, the command pill (`$ npx …` with a copy button) beside the closing button, price units, the big product figure, and the uppercase blue `ALL SYSTEMS NORMAL.` status line in the footer.
7. **Directory footer.** Five columns of small links, then the mark, the status line and a three-way theme switch (system, light, dark).

## Components

- **Header:** sticky, translucent, full width, a hairline after scrolling. Mark and name, "Products" and "Resources" dropdowns (a white panel of icon links, each with a one-line description) and two small muted links; on the right a small theme toggle, then "Get a Demo", "Log In" (secondary) and "Sign Up" (primary), all `.btn-sm`. Under 900px only the mark, the toggle and the menu button stay; the full-screen menu puts Log In and Sign Up on top.
- **Logo row:** customer names set as type in the text color, spread across the full width, no borders.
- **Case row:** `.case` (window left) or `.case.flip` (window right), with `.claim` and `.flist`.
- **Bento:** `.bento` of `.tile` cards, one tall on the left and two stacked on the right; each has a small interface slice at the top and a 16px title and one muted line at the bottom-left.
- **Closing:** a centered H2, a primary pill and the command pill (`.cmd`). Inner pages end with `.end-row`: a 32px question on the left, two pills on the right.
- **Product page:** a sticky sub-navigation (`.subnav`: product name, pill links), a hero with the headline left and a tabbed code block right with format chips under it, a big mono figure with a claim (`.figrow`), sections headed by `.row-head` (H2 left, a short paragraph right), small pill tabs (`.seg`) for the tour, a four-column open feature list (`.feats`, icon, 14px title, one muted line, no boxes), a row of big figures (`.stats`), a centered quote (`.quote`) and the end row.
- **Pricing:** the display headline alone, then three plans joined on white (`.plans`): name at 14px with a gray `Popular` badge, a 48px price with a mono unit, a sentence, a hairline, "All Hobby features, plus:", a list where every line has its own line icon, a pill button at the bottom. A centered tax note, two explainer cards (a "Learn about" link, a small line drawing, a 24px title and a gray line), then the comparison table: no frame and no row lines, a sticky head with the search pill on the left and the plan names at 24px, and groups that open with an icon, a 20px title and a gray description. An FAQ closes the page.
- **Docs:** three columns: a sidebar with a search field (`/` focuses it) and grouped links, the article with gray breadcrumbs, code blocks, a note, a reference table, a grid of next-step cards (12px), a text pager and a feedback row, and an "On this page" list. On phones the sidebar becomes a collapsed "Documentation menu".
- **Changelog:** the H1, text filter tabs by product area (the selected one on a gray pill) and a count. A vertical timeline line runs down the left with each date hung beside it on a short tick; each entry has a 32px title, the note, an optional code block or snippet, and the authors. No rules between entries and no kind badges.
- **Blog:** the H1, text filter tabs, a count and a pill search field; three large white cards (date, category, 32px title at the top, summary and authors at the bottom) followed by plain text cards (title 24px, authors).
- **Post and story:** a gray breadcrumb, the H1, an authors row with overlapping initials avatars, a right rail with date, reading time and "Copy link", 18px prose, 32px regular H2s, figures and code in 8px frames, a large pull quote with its author.
- **Customers:** a 72px display, a reel of large dark story cards (a grayscale photo slot, the mono tag `// name` over a `_snake_case` tagline, one line at the bottom) with arrows and a thin progress bar under it, a list of stories without row lines (company, one line, the name set as type, the industry in mono capitals, "READ STORY →" in mono capitals), a centered quote and a wall of names.
- **Contact:** the display headline, a lead and four customer results on the left; the form straight on the page on the right (no card), labels above 36px fields, and a primary pill at the bottom left.
- **Sign up:** the header drops to the wordmark, the theme toggle and "Log In", and the footer goes. A white card with a hairline, centered on the page: a 32px semibold heading, a column of 40px outline provider buttons with 8px corners, "Show other options", then "Continue with Email →" as a blue text link that opens the form; the terms sit at the bottom of the card and one customer result under it.
- **Forms:** errors in a reserved line under each field so nothing moves; a success panel replaces the form.

## Do's and Don'ts

- Do let the pale page, white cards and air do the layout. Don't add colored section backgrounds, shadows on cards, gradient panes or decorative illustrations.
- Do show the product. Don't use stock photos, 3D scenes, isometric art or device mockups; customer photos only when the user supplies them.
- Do keep headlines regular weight. Don't set marketing headlines bold; save 600 for docs and app screens.
- Do use pills for buttons in the page. Don't use square or 6px buttons outside the header.
- Do use monospace for anything a machine would print. Don't set paragraphs, eyebrows or headlines in monospace.
- Don't use emoji, gradient text, glows, glassmorphism on content or bouncy motion.

## Voice

Plain, technical and exact. Lead with the outcome in a short sentence, then the mechanism ("Test files are balanced across runners by their real durations, so every shard finishes within seconds of the others"). Customer results name the customer and one number. Numbers carry units and are real or clearly marked as drafts. Commands and paths are written exactly as a developer would type them. No exclamation marks, no em dashes in sentences, no "revolutionary", "blazing fast" or "next-gen", no lorem ipsum.
