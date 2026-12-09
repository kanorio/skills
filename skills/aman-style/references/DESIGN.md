---
# Values below are generated from references/tokens (W3C DTCG 2025.10): edit the tokens, then run the generator. name and description are written by hand.
version: alpha
name: "Veyra"
description: "A warm limewash page, small regular-weight serif titles centred above wide photographs, tiny tracked capitals on cards, square charcoal and outlined buttons, words with a thin underline, and hairlines instead of boxes, so the site feels like a quiet house rather than a brochure."
colors:
  primary: "{colors.light.accent}"
  on-primary: "{colors.light.accent-text}"
  surface: "{colors.light.surface}"
  on-surface: "{colors.light.text}"
  palette:
    amber-420: "oklch(42% 0.05 70)"
    neutral-205: "oklch(20.5% 0.008 65)"
    neutral-220-a55: "oklch(22% 0.01 60 / 0.55)"
    neutral-230: "oklch(23% 0.009 65)"
    neutral-238: "oklch(23.8% 0.008 65)"
    neutral-255: "oklch(25.5% 0.01 68)"
    neutral-270: "oklch(27% 0.01 65)"
    neutral-305: "oklch(30.5% 0.006 60)"
    neutral-360: "oklch(36% 0.008 60)"
    neutral-360-2: "oklch(36% 0.01 65)"
    neutral-465: "oklch(46.5% 0.012 65)"
    neutral-488: "oklch(48.8% 0.006 40)"
    neutral-725: "oklch(72.5% 0.012 75)"
    neutral-840: "oklch(84% 0.012 72)"
    neutral-885: "oklch(88.5% 0.012 75)"
    neutral-905: "oklch(90.5% 0.012 80)"
    neutral-914: "oklch(91.4% 0.01 82)"
    neutral-951: "oklch(95.1% 0.011 77)"
    neutral-965: "oklch(96.5% 0.009 80)"
    neutral-970: "oklch(97% 0.006 80)"
    neutral-986: "oklch(98.6% 0.006 75)"
    neutral-998: "oklch(99.8% 0.002 80)"
    orange-490: "oklch(49% 0.11 35)"
    orange-730: "oklch(73% 0.1 40)"
    yellow-820: "oklch(82% 0.05 75)"
  light:
    bg: "{colors.palette.neutral-951}"
    surface: "{colors.palette.neutral-986}"
    surface-2: "{colors.palette.neutral-914}"
    surface-3: "{colors.palette.neutral-998}"
    text: "{colors.palette.neutral-305}"
    text-muted: "{colors.palette.neutral-465}"
    border: "{colors.palette.neutral-840}"
    line: "{colors.palette.neutral-305}"
    accent: "{colors.palette.neutral-305}"
    accent-text: "{colors.palette.neutral-965}"
    bar: "{colors.palette.neutral-488}"
    error: "{colors.palette.orange-490}"
    focus: "{colors.palette.amber-420}"
    photo: "{colors.palette.neutral-885}"
    scrim: "{colors.palette.neutral-220-a55}"
  dark:
    bg: "{colors.palette.neutral-205}"
    surface: "{colors.palette.neutral-230}"
    surface-2: "{colors.palette.neutral-255}"
    surface-3: "{colors.palette.neutral-238}"
    text: "{colors.palette.neutral-905}"
    text-muted: "{colors.palette.neutral-725}"
    border: "{colors.palette.neutral-360-2}"
    line: "{colors.palette.neutral-905}"
    accent: "{colors.palette.neutral-905}"
    accent-text: "{colors.palette.neutral-205}"
    bar: "{colors.palette.neutral-360}"
    error: "{colors.palette.orange-730}"
    focus: "{colors.palette.yellow-820}"
    photo: "{colors.palette.neutral-270}"
    scrim: "{colors.palette.neutral-220-a55}"
typography:
  display:
    fontFamily: "Cormorant Garamond"
    fontSize: 5.25rem
  h1:
    fontFamily: "Cormorant Garamond"
    fontSize: 2.375rem
  h2:
    fontFamily: "Cormorant Garamond"
    fontSize: 2.375rem
  h3:
    fontFamily: "Cormorant Garamond"
    fontSize: 1.4375rem
  body:
    fontFamily: "Cormorant Garamond"
    fontSize: 1.0625rem
  small:
    fontFamily: "Cormorant Garamond"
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
  "7": 48px
  "8": 64px
  "9": 88px
  "10": 104px
  "11": 128px
---

## Overview

The look in one sentence: a warm limewash page, small regular-weight serif titles centred above wide photographs, tiny tracked capitals on cards, square charcoal and outlined buttons, words with a thin underline, and hairlines instead of boxes, so the site feels like a quiet house rather than a brochure.

## Colors

All values live as CSS custom properties on `:root` in `assets/template.html`, and as W3C design tokens in `references/tokens/`. Change them there, never inline.

<!-- generated:colors:start -->
| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--bg` | `oklch(95.1% 0.011 77)` | `oklch(20.5% 0.008 65)` | the page |
| `--surface` | `oklch(98.6% 0.006 75)` | `oklch(23% 0.009 65)` | feature bands, the menu's side panel |
| `--surface-2` | `oklch(91.4% 0.01 82)` | `oklch(25.5% 0.01 68)` | quiet bands ("Getting here") |
| `--surface-3` | `oklch(99.8% 0.002 80)` | `oklch(23.8% 0.008 65)` | the footer, card bodies under pictures, booking boxes, the menu |
| `--text` | `oklch(30.5% 0.006 60)` | `oklch(90.5% 0.012 80)` | headings, body and eyebrows / captions, footer links, the inactive menu items |
| `--text-muted` | `oklch(46.5% 0.012 65)` | `oklch(72.5% 0.012 75)` | headings, body and eyebrows / captions, footer links, the inactive menu items |
| `--border` | `oklch(84% 0.012 72)` | `oklch(36% 0.01 65)` | every hairline: lists, rows, fields, the property row |
| `--line` | `oklch(30.5% 0.006 60)` | `oklch(90.5% 0.012 80)` | underlines, outlined buttons, booking box edges, the progress line |
| `--accent` | `oklch(30.5% 0.006 60)` | `oklch(90.5% 0.012 80)` | solid buttons, the booking summary head |
| `--accent-text` | `oklch(96.5% 0.009 80)` | `oklch(20.5% 0.008 65)` | solid buttons, the booking summary head |
| `--bar` | `oklch(48.8% 0.006 40)` | `oklch(36% 0.008 60)` | the phone's fixed Reserve bar |
| `--error` | `oklch(49% 0.11 35)` | `oklch(73% 0.1 40)` | field errors only |
<!-- generated:colors:end -->

These are not single color tokens, so they are described by hand:

| Token | Limewash (default) | Evening | Use |
|---|---|---|---|
| `--photo`, `--photo-filter` | stone, none | dark stone, slightly dimmed | behind pictures while they load, and the sea on the map |

There is no brand colour. The palette is limewash, paper, stone, white and charcoal; colour comes only from the photographs. If a brand insists on a colour, use it for nothing larger than the wordmark or a single small mark.

## Typography

- Two families. **Cormorant Garamond** (a fine, high-contrast serif with true italics) sets everything you read: titles, headings, body, captions, quotes and the property name. **Mulish** (a plain, open sans) sets the things you press or scan: the wordmark, navigation, menu links, text links, buttons, tabs, eyebrows, field labels and footer links.
- Titles are small and regular, never light and never bold. Page titles (H1) and section titles (H2) share one size, 38px on desktop and 29px on phones, at weight 500 (Cormorant runs light, so 500 reads like a regular text weight) with +0.02em tracking. H3 on cards is 23px. The display size (up to 84px, weight 400) is used once on the whole site: the title of a feature article. Never put display type on the home page or over a picture.
- Body copy is the serif at 17px, weight 500, line-height 1.62, tracked +0.02em: small words beside large pictures. Lists, captions and footer text are 15px.
- Eyebrows (`.eyebrow`) are Mulish 10.5px, uppercase, tracked 0.2em, in the same charcoal as the text. They sit above card titles and feature blocks ("Wellness", "Featured experience", "Place | October 2026"); page titles and centred section titles have none.
- Text links (`.tlink`) are Mulish 13px tracked 0.06em with a 1px underline the full width of the words.
- The property name in the second header row and the footer is the serif in tracked capitals (`.prop`, `.foot-name`).
- The wordmark is live text: Mulish 300, uppercase, tracked 0.32em.

## Layout

- The page is almost full width: a 24px gutter on every screen and a 1600px ceiling. Sections have 72 to 128px of space above and below (`--sec`).
- Inner pages share one skeleton: a centred title, an optional row of sub-tabs, a wide 2:1 picture, a centred introduction of two or three sentences with one text link, then picture modules that swap sides down the page, a two-column hairline list, a sideways rail of related things and an action row between two hairlines.
- Picture modules carry the asymmetry: two pictures beside a text column (`.mod`, three equal columns), or one picture over two thirds with a text column (`.split`). The next module mirrors the last. Text columns start at the top and end with a hairline and the action at the bottom.
- Centre the page title, the introduction, section titles over lists and rails, the progress line and the gallery controls. Keep body text left-aligned everywhere else.
- Radius is 0 everywhere: pictures, cards, fields, buttons and booking boxes. The only round things are the booking step dots (`swatch`).

## Elevation & Depth

- The page is flat limewash. Depth comes from whitespace and hairlines, never from shadows.
- Bands change the ground in three steps: paper (`.paper`) for a band of featured cards, stone (`.stone`) for "Getting here", and white for the footer and for the bodies of cards in a rail (`.sheet`).
- No gradients, no glass, no blur. The menu dims the page behind it; nothing else overlays anything. Text never sits on a picture.

## Signature elements

These make the style recognisable. Home uses all of them; every other view keeps at least four.

1. **The two-row header.** "Menu" with a three-line icon on the left, the spaced sans wordmark in the centre, an underlined control and a square charcoal "Reserve" on the right; below it, a hairline row with the property name in tracked serif capitals and the property's own pages, the current one underlined. It shrinks a little once the page scrolls.
2. **Small serif titles centred over wide photographs.** One size for page and section titles, regular weight, with the picture doing the talking.
3. **Two pictures beside a text column.** The three-column module, mirrored down the page, with a hairline and an underlined action at the foot of the text.
4. **Square buttons in three ranks.** Solid charcoal for Reserve, Sign up and the booking step; outlined 1px for Check availability, Make an enquiry and Contact us; underlined words for Discover more.
5. **Hairline lists and rails.** "All stays include" in two columns of hairline rows, and rails of cards that scroll sideways above a centred progress line.
6. **The phone's Reserve bar.** A full-width soft charcoal button fixed to the bottom of the screen on phones.

## Components

- **Header:** `.bar` (Menu, wordmark, theme control, Reserve; a magnifier beside Menu only when the site has search) and `.subnav` (property name and up to ten links). `fitNav()` hides the property row whenever its links do not fit on one line, and it is hidden below 1100px; the menu then carries everything. On phones the bar is the icon, the wordmark and the theme icon.
- **Menu:** `#menu`, a `<dialog>` drawer from the left. A white column with the wordmark and plain sans links at 24px, in two groups; items with an arrow open a second column of links behind a vertical hairline and grey out their siblings. A paper panel on the right holds the close button, one "New and noteworthy" feature card and two outlined buttons. On phones the drawer is full screen with the close button and wordmark over a hairline.
- **Reserve bar:** `.reserve-bar`, phones only, fixed to the bottom, with the page colour around the button.
- **Hero:** one picture across the page, nothing on it. Below it: a centred eyebrow, the property name as H1, and a short centred paragraph.
- **Photo strip:** `.strip`, pictures of different shapes (landscape, portrait, square) on one centred line, scrolled to the middle, with the progress line.
- **Sub-tabs:** `.subtabs`, small sans words centred under the title; the chosen one underlined. They filter lists, switch tabs or jump to sections.
- **Card:** picture, eyebrow, H3, one or two lines, "Discover more". In rails the picture can sit on a white body with centred text (`.sheet`).
- **Pavilion card:** `.cards3`, three equal columns: a small slider with two thin arrows under the picture's right edge, the kind as an eyebrow, the name, one line, an outlined "Check availability" and an underlined "Discover more".
- **Slider:** `[data-slides]`, a track that scrolls by touch, a caption in tracked serif capitals on the left, "1/4" and two arrows on the right.
- **Hairline list:** `.incl`, a centred H2 and two columns of 15px rows with a hairline above each.
- **Fold rows:** `.fold`, `<details>` between hairlines with a thin plus on the left that loses its vertical stroke when open. Used for opening hours, sample menus and questions.
- **Action row:** `.action-row`, a centred block between two hairlines: H2, one sentence, an outlined button. `.info-row` is the same frame with a title and a bulleted list.
- **Rail:** `[data-rail-wrap]` holds the `.rail` and its `.progress`. Rails run off the right edge of the page, scroll by touch, trackpad or mouse drag, and show 2.6 cards on desktop; cards that are not wholly in view, like the half-shown one at the edge, fade to 0.4 until they scroll in. The photo strip does the same. `.rail-split` puts a title and a sentence in the left third.
- **Gallery:** "Grid" and "Single" with their icons; the grid is three columns of mixed shapes, "Single" one picture per row with its caption.
- **Booking:** `.steps` (four numbered dots on a line), a white box with a charcoal edge for the current step, and a side column with the dark-headed Arrival and Departure summary and boxed selects. One submit button reads "Continue" until the last step.
- **Forms:** tracked labels above fields that are a single hairline; errors float under the field in small clay text; the success panel replaces the form and repeats the details.
- **Footer:** white. The property name, address, telephone and email with "Get directions"; a hairline; "Letters" with a field and a solid "Sign up"; a hairline; "More information" with quiet sans links and an outlined "Contact us" beside three columns of links; a hairline; the wordmark, an optional "Follow us on" with thin line icons, the copyright and the legal links.

## Do's and Don'ts

- Do centre titles and introductions and let the pictures be wide. Don't set titles large or light, and don't put display type on the home page.
- Do use the three button ranks: solid for reserving and signing up, outlined for second actions, underlined words for going further. Don't use pills, rounded corners, shadows or coloured buttons.
- Do put eyebrows on cards and feature blocks. Don't put them over every heading.
- Do keep photographs unframed and square-cornered. Don't put text, gradients or logos over them.
- Do keep colour in the pictures. Don't add accent colours, badges, ratings or price tags.
- Do use a muted, text-free hero video when the user has footage. Don't autoplay sound, add controls over the picture, or auto-advance carousels.
- Don't use emoji, icon fonts or parallax.

## Voice

Calm, sparse and sensory, like a host who does not need to persuade. Describe what is there (cedar floors, a stone bath, the tide) and what happens (we meet every train). Short sentences, few adjectives, no superlatives, no exclamation marks and no hype ("luxury", "world-class", "unparalleled", "curated", "experience the"). Prices and rates are often "on enquiry"; times and distances are exact. Button words are plain verbs: Reserve, Check availability, Make an enquiry, Discover more.
