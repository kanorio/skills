---
# Values below are generated from references/tokens (W3C DTCG 2025.10): edit the tokens, then run the generator. name and description are written by hand.
version: alpha
name: "Tendwell"
description: "A black header of pill links over a black hero with a booking form of stacked grey fields joined by a route line, then black and white bands that take turns, with a wide rounded picture straddling each change, grey cards with small white pill buttons, plain bold headlines at normal tracking, mostly white inner pages with light grey bands, pictures as the only color, and underlined text links."
colors:
  primary: "{colors.light.accent}"
  on-primary: "{colors.light.accent-text}"
  surface: "{colors.light.surface}"
  on-surface: "{colors.light.text}"
  palette:
    green-500: "oklch(50% 0.13 155)"
    green-760: "oklch(76% 0.15 155)"
    neutral-0: "oklch(0% 0 0)"
    neutral-0-a0: "oklch(0% 0 0 / 0)"
    neutral-0-a16: "oklch(0% 0 0 / 0.16)"
    neutral-0-a50: "oklch(0% 0 0 / 0.5)"
    neutral-0-a72: "oklch(0% 0 0 / 0.72)"
    neutral-0-a78: "oklch(0% 0 0 / 0.78)"
    neutral-140: "oklch(14% 0 0)"
    neutral-170: "oklch(17% 0 0)"
    neutral-180-a72: "oklch(18% 0 0 / 0.72)"
    neutral-210: "oklch(21% 0 0)"
    neutral-240: "oklch(24% 0 0)"
    neutral-250: "oklch(25% 0 0)"
    neutral-300: "oklch(30% 0 0)"
    neutral-310: "oklch(31% 0 0)"
    neutral-320: "oklch(32% 0 0)"
    neutral-330: "oklch(33% 0 0)"
    neutral-440: "oklch(44% 0 0)"
    neutral-760: "oklch(76% 0 0)"
    neutral-780: "oklch(78% 0 0)"
    neutral-890: "oklch(89% 0 0)"
    neutral-915: "oklch(91.5% 0 0)"
    neutral-930: "oklch(93% 0 0)"
    neutral-965: "oklch(96.5% 0 0)"
    neutral-970: "oklch(97% 0 0)"
    neutral-980: "oklch(98% 0 0)"
    neutral-1000: "oklch(100% 0 0)"
    orange-520: "oklch(52% 0.2 27)"
    orange-720: "oklch(72% 0.17 25)"
  light:
    paper: "{colors.palette.neutral-1000}"
    surface: "{colors.palette.neutral-965}"
    surface-2: "{colors.palette.neutral-915}"
    text: "{colors.palette.neutral-0}"
    text-muted: "{colors.palette.neutral-440}"
    border: "{colors.palette.neutral-890}"
    accent: "{colors.palette.neutral-0}"
    accent-text: "{colors.palette.neutral-1000}"
    ink-field: "{colors.palette.neutral-965}"
    ink-field-text: "{colors.palette.neutral-0}"
    signal: "{colors.palette.green-500}"
    danger: "{colors.palette.orange-520}"
    soft: "{colors.palette.neutral-970}"
    bg: "{colors.palette.neutral-1000}"
    ink: "{colors.palette.neutral-0}"
    field: "{colors.palette.neutral-965}"
    field-text: "{colors.palette.neutral-0}"
    chip: "{colors.palette.neutral-965}"
  dark:
    paper: "{colors.palette.neutral-170}"
    surface: "{colors.palette.neutral-240}"
    surface-2: "{colors.palette.neutral-310}"
    text: "{colors.palette.neutral-980}"
    text-muted: "{colors.palette.neutral-760}"
    border: "{colors.palette.neutral-320}"
    accent: "{colors.palette.neutral-1000}"
    accent-text: "{colors.palette.neutral-0}"
    ink-field: "{colors.palette.neutral-250}"
    ink-field-text: "{colors.palette.neutral-980}"
    signal: "{colors.palette.green-760}"
    danger: "{colors.palette.orange-720}"
    soft: "{colors.palette.neutral-210}"
    bg: "{colors.palette.neutral-170}"
    ink: "{colors.palette.neutral-0}"
    field: "{colors.palette.neutral-240}"
    field-text: "{colors.palette.neutral-980}"
    chip: "{colors.palette.neutral-240}"
typography:
  display:
    fontFamily: "Albert Sans"
    fontSize: 3.25rem
  h1:
    fontFamily: "Albert Sans"
    fontSize: 3.25rem
  h2:
    fontFamily: "Albert Sans"
    fontSize: 2.25rem
  h3:
    fontFamily: "Albert Sans"
    fontSize: 1.125rem
  body:
    fontFamily: "Albert Sans"
    fontSize: 1rem
  small:
    fontFamily: "Albert Sans"
    fontSize: 0.875rem
rounded:
  block: 32px
  card: 8px
  control: 8px
  media: 0px
  panel: 16px
  pill: 999px
spacing:
  "1": 4px
  "2": 8px
  "3": 12px
  "4": 16px
  "5": 24px
  "6": 32px
  "7": 48px
  "8": 64px
  "9": 88px
---

## Overview

The look in one sentence: a black header of pill links over a black hero with a booking form of stacked grey fields joined by a route line, then black and white bands that take turns, with a wide rounded picture straddling each change, grey cards with small white pill buttons, plain bold headlines at normal tracking, mostly white inner pages with light grey bands, pictures as the only color, and underlined text links.

## Colors

All values live as CSS custom properties on `:root` (light), on `:root[data-theme="dark"]` and in the `prefers-color-scheme` block of `assets/template.html`, and as W3C design tokens in `references/tokens/`. Change them there, never inline.

<!-- generated:colors:start -->
| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--paper` | `oklch(100% 0 0)` | `oklch(17% 0 0)` | white bands; `--bg` is whatever band you are in |
| `--surface` | `oklch(96.5% 0 0)` | `oklch(24% 0 0)` | fields, cards, chips / hover and pressed |
| `--surface-2` | `oklch(91.5% 0 0)` | `oklch(31% 0 0)` | fields, cards, chips / hover and pressed |
| `--text` | `oklch(0% 0 0)` | `oklch(98% 0 0)` | headlines and body / card text, captions, meta |
| `--text-muted` | `oklch(44% 0 0)` | `oklch(76% 0 0)` | headlines and body / card text, captions, meta |
| `--border` | `oklch(89% 0 0)` | `oklch(32% 0 0)` | table rows, FAQ rows, the sub-nav edge |
| `--accent` | `oklch(0% 0 0)` | `oklch(100% 0 0)` | the main button and solid pills; flips to white on black bands |
| `--accent-text` | `oklch(100% 0 0)` | `oklch(0% 0 0)` | the main button and solid pills; flips to white on black bands |
| `--ink-field` | `oklch(96.5% 0 0)` | `oklch(25% 0 0)` | fields on a black band (the hero form) |
| `--signal` | `oklch(50% 0.13 155)` | `oklch(76% 0.15 155)` | availability dots ("Few left") and the success check; on the home page also the thin centred line and the picture card frames |
| `--danger` | `oklch(52% 0.2 27)` | `oklch(72% 0.17 25)` | form errors only |
| `--soft` | `oklch(97% 0 0)` | `oklch(21% 0 0)` | `.soft` bands (steps, the closing question) and the grey `.panel` (book ahead) |
| `--bg` | `oklch(100% 0 0)` | `oklch(17% 0 0)` | white bands; `--bg` is whatever band you are in |
| `--ink` | `oklch(0% 0 0)` | `oklch(0% 0 0)` | header, footer and black bands, the same in both themes |
<!-- generated:colors:end -->

**`.ink` flips everything.** Any element with the `ink` class becomes a black band and redefines `--bg`, `--surface`, `--text`, `--accent` and the field tokens, so buttons, cards, pills and forms work unchanged on black. Build a black band by adding `ink`, never by setting colors on its children.

The interface has no brand color. Black, white and two light greys do all the work; the pictures bring the color. Red is for errors only. Green marks status, and on the home page it may also be a thin accent: the centred line joining the black sections and the 3px frame on one pair of picture cards. Inside a `.soft` band, fields and cards turn white.

## Typography

- **Albert Sans** for everything, one variable file (`fonts/albert-sans-latin-wght.woff2`, weights 100 to 900).
- Headlines at weight 700, **normal tracking** (letter-spacing 0, never negative) and a line height of 1.2. `text-wrap: balance`. The look is plain and sturdy, not condensed.
- Display and H1 share one size, 36 to 52px: every page opens with one 52px headline (the hero, the service name, a cover title). The same size may return once lower down for a cover band or a closing question ("Ready to take bookings?").
- Section titles (H2) are 28 to 36px with a 1.22 line height, on the left above their content. Only a lone statement band and an article head are centred.
- Column and step titles are 18px at 500; card titles 16px at 500; link card titles 20px bold; a list label ("Neighbourhoods") 24px bold. Card text is 13px, muted. Body is 16px at 400 with a line height of 1.5.
- Buttons and text links are 16px at 500; pills and chips are 14px at 500. Footer column titles are 18px at 500.
- The wordmark is plain text at 24px weight 400, no symbol beside it.
- Write in sentence case. No uppercase labels, no eyebrows above headlines; numbered steps say "1. Apply" in the title, not as big numerals.

## Layout

- One content column of 1152px plus a fluid 16 to 48px gutter (`.wrap`); the header spans 1280px. Text and forms align to the left edge of the column.
- Bands carry 56 to 88px of padding. Consecutive bands of the same color drop the top padding (`.flush-top`) so they read as one long black or white stretch with section titles as the only breaks.
- The home page is mostly black; inner pages are mostly white, with one black band (a hero, a statement or related cards) and light grey `.soft` bands for numbered steps and the closing question.
- Grids: three columns of cards with an 18px gap, three text columns with 36px, two picture cards with 36px. Everything collapses to one column under 720px.
- Radius: 8px for fields, buttons and cards; 999px for pills, chips and round arrows; 16px for panels and the floating hero card; 32px for the seam picture; 12px for the framed picture cards on the home page. Every other picture is square: inner-page heroes, splits, columns, steps, covers, link cards and article pictures.
- No shadows at rest, except the floating card over the hero mosaic and the icon tiles of the circle portrait.

## Signature elements

Keep at least six on the home page, and the header, sub-nav and footer on every page.

1. **The route form.** A pill-shaped "when" select with a clock icon, then stacked 56px grey fields (address, then service) with a dot in the first, a square in the last, and a line joining them: dark inside the fields, band-colored in the gap. Under it a rectangular "See times" button beside an underlined text link. It lives in the hero, on service pages and in the booking flow (where a moving job adds a middle stop). On phones the form leads straight into the service tiles; the mosaic is hidden.
2. **Black header with pill links.** A 64px black bar: the wordmark, five pill links on near-black pills, then Help, the theme toggle and a white solid "Book now" pill. Under 960px the links go into a full-screen black menu with 28px links.
3. **Black and white bands that take turns.** The home page starts with a long black stretch (hero, services, steps, more ways), turns white, then black again. Inner pages stay mostly white and switch to black or light grey directly.
4. **The seam picture.** On the home page, at each change of band a wide picture (32:9, 32px corners) sits half on each color, so the page seems to pass through it.
5. **Grey service cards.** Small title, one muted line, a white (or black) "Details" pill at the bottom left and a small flat spot drawing on the right; the whole card is the hit area.
6. **Editorial illustrations as the only color.** Flat scenes of people doing the work, in a fixed palette with halftone-dot shadows, arranged as a 2 by 2 mosaic in the hero with a floating blurred card ("Moving this month? Plan ahead").
7. **Steps carousel.** Square pictures set to the right with a white square holding a 2px line icon on their lower left, a title and a line, a "1/2" counter and two round arrow buttons at the bottom right; the previous arrow greys out at the start. A thin centred green line joins the black home sections above and below it. The "more ways" columns set their pictures the same way, with a grey rounded square holding a spot drawing.
8. **Sub-nav.** On section pages a white 64px bar under the header: the section name in 24px bold on the left, small grey text links to anchors on the right.
9. **Underlined text links.** Secondary actions are text with a 1px underline set 7px below the baseline ("Manage a booking", "See open areas"), never outline buttons.
10. **White cards on black.** Contact cards ("Call us", "Send a message") are white rectangles with a black rounded icon tile, a big line of text and an arrow at the right; the circle portrait with three icon tiles marks the business offer.
11. **Cover pictures.** About pages open on a full-bleed picture with the 52px title in white on its lower left; the same cover returns mid-page as a feature band with a line and a white button.
12. **Thin-framed link cards and arrow rows.** "More from us" links are white boxes with a 1px hairline, a square picture or spot drawing, a bold title and an arrow; a pair of big bold arrow rows over a black rule ("Book a visit", "Join as a pro") closes a page.
13. **Light grey bands.** Numbered steps ("1. Apply in ten minutes") and the closing question with its grey line and text link sit on a light grey band.

## Components

- **Buttons:** `.btn` is a 48px rectangle with 8px corners, black on white bands and white on black ones; `.btn.alt` is grey; `.btn.wide` fills the form. Hover lightens or darkens it slightly; nothing moves.
- **Pills:** `.pill` is 36px, 14px text, on `--chip` (near-black in the header, light grey on white); `.pill.solid` is the accent; `.pill.round` is a 36px circle for icons; `.chip[aria-pressed="true"]` inverts to black on white or white on black. Filter rows are chips in a wrap.
- **Fields:** 56px grey boxes with 8px corners and no border until focus, when a 2px border in the text color appears. On a black sign-up hero the single field may be dark grey instead (`.field.dim`). Labels sit above in 14px medium. Errors float under the field in red, so the button below never moves.
- **Options:** days and arrival windows are grey 56px tiles with a bold line and a small muted line; the chosen one inverts. A green dot marks scarce slots.
- **Summary card:** a grey 16px panel beside the booking form that updates as you choose, with the total separated by a hairline.
- **Price rows:** hairline-separated rows with the label on the left and tabular figures on the right.
- **FAQ:** hairline rows with a chevron that turns; answers in muted text.
- **Membership:** a black split with the headline, a line, the membership name and price between two hairlines and a button beside a text link; then three benefit columns with spot drawings; then the price table on white. No plan cards, no billing switch, no "popular" tags.
- **Picture cards (home):** 3px green frame with 12px corners.
- **Footer:** black, the wordmark, an underlined help link, five equal columns (the last a compact newsletter form), then one row with plain line icons for the channels on the left and the language and area pills on the right, then the copyright and legal links.
- **Cover:** `.cover.ink` with an absolutely placed picture, a dark gradient from the bottom (from the left on `.cover.mid`) and the title, line and white button in the wrap.
- **Statement band:** `.band.ink.statement`, one centred H2, a muted line and a white button beside a grey `.btn.alt`.
- **Closing band:** `.band.soft.closing`, a 52px question, a 24px grey line and one underlined link.
- **Link cards:** `.links2 > a.xcard`, two across, 1px `--border` frame with no corners or shadow; the frame darkens and the arrow nudges on hover.
- **Arrow rows:** `.go-rows > a`, two across, 24px bold text with an arrow, a 1px rule in the text color underneath.
- **Breadcrumbs:** `ol.crumbs` above a section page title, 14px muted, joined by ">".
- **Area list:** `.listblock`, a 24px bold label on the left and three columns of underlined links.
- **Topic tiles:** `.topics > button.topic`, square grey tiles with a line icon and a short label under a centred help headline; the chosen one inverts.
- **On phones:** home service cards become tiles three across (drawing on top, title below); the sub-nav shows the section name with a chevron that opens the anchor links.

## Do's and Don'ts

- Do keep the chrome black, white and grey. Don't add a brand color to buttons, links, headings or backgrounds; color comes from the pictures, plus the thin green accents on the home page.
- Do put the booking form in the first screen. Don't replace it with a single big button.
- Do alternate black and white on the home page with a seam picture at each change, and use light grey bands for steps and the closing question on inner pages. Don't separate sections with borders, gradients or colored backgrounds.
- Do use pills for navigation, chips and small buttons, and rectangles for the main action. Don't round the main button into a pill.
- Do keep headlines short, bold and at normal tracking, with section titles on the left. Don't tighten the letter-spacing, and centre only a lone statement band or an article head.
- Don't use emoji, icon fonts, outline buttons (thin frames belong to link cards only) or drop shadows on cards.

## Voice

Plain, direct and helpful, like a dispatcher who knows the area. Lead with what the person gets ("Home help, sorted", "Know the price before we knock"), then one short line of how. Use verbs on every button ("See times", "Book assembly", "Plan a move"). Talk about prices, windows and what happens next in concrete terms ("You pay after the visit", "a text when they are on the way"). Speak to "you"; the business says "we" in support, about and booking copy.
