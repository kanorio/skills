---
# Values below are generated from references/tokens (W3C DTCG 2025.10): edit the tokens, then run the generator. name and description are written by hand.
version: alpha
name: "Edda"
description: "A white canvas, everything set in one small, widely tracked geometric sans, news posts as single photographs at one width whose left edge wanders across the page with wide gaps between them, long captions like wall texts, and detail pages that open on a bold title alone and then pass through near-white, charcoal and a pale tint of the work's own colour."
colors:
  primary: "{colors.light.accent}"
  on-primary: "{colors.light.accent-text}"
  surface: "{colors.light.surface}"
  on-surface: "{colors.light.text}"
  palette:
    indigo-450: "oklch(45% 0.31 264)"
    indigo-760: "oklch(76% 0.13 264)"
    neutral-110: "oklch(11% 0 0)"
    neutral-140: "oklch(14% 0 0)"
    neutral-155: "oklch(15.5% 0 0)"
    neutral-195: "oklch(19.5% 0 0)"
    neutral-210: "oklch(21% 0 0)"
    neutral-240: "oklch(24% 0 0)"
    neutral-250: "oklch(25% 0 0)"
    neutral-305: "oklch(30.5% 0 0)"
    neutral-320: "oklch(32% 0 0)"
    neutral-520: "oklch(52% 0 0)"
    neutral-700: "oklch(70% 0 0)"
    neutral-720: "oklch(72% 0 0)"
    neutral-740: "oklch(74% 0 0)"
    neutral-880: "oklch(88% 0 0)"
    neutral-930: "oklch(93% 0 0)"
    neutral-950: "oklch(95% 0 0)"
    neutral-984: "oklch(98.4% 0 0)"
    neutral-1000: "oklch(100% 0 0)"
    neutral-1000-a11: "oklch(100% 0 0 / 0.11)"
    orange-500: "oklch(50% 0.19 28)"
    orange-750: "oklch(75% 0.14 28)"
    orange-820: "oklch(82% 0.1 28)"
  light:
    bg: "{colors.palette.neutral-1000}"
    surface: "{colors.palette.neutral-984}"
    text: "{colors.palette.neutral-140}"
    text-muted: "{colors.palette.neutral-520}"
    cover: "{colors.palette.neutral-250}"
    border: "{colors.palette.neutral-880}"
    accent: "{colors.palette.neutral-140}"
    accent-text: "{colors.palette.neutral-1000}"
    link: "{colors.palette.indigo-450}"
    error: "{colors.palette.orange-500}"
    room-bg: "{colors.palette.neutral-210}"
    drawer: "{colors.palette.neutral-305}"
    room-text: "{colors.palette.neutral-930}"
    room-muted: "{colors.palette.neutral-740}"
    drawer-muted: "{colors.palette.neutral-720}"
  dark:
    bg: "{colors.palette.neutral-155}"
    surface: "{colors.palette.neutral-195}"
    text: "{colors.palette.neutral-930}"
    text-muted: "{colors.palette.neutral-700}"
    cover: "{colors.palette.neutral-950}"
    border: "{colors.palette.neutral-320}"
    accent: "{colors.palette.neutral-930}"
    accent-text: "{colors.palette.neutral-155}"
    link: "{colors.palette.indigo-760}"
    error: "{colors.palette.orange-750}"
    room-bg: "{colors.palette.neutral-110}"
    drawer: "{colors.palette.neutral-240}"
    room-text: "{colors.palette.neutral-930}"
    room-muted: "{colors.palette.neutral-740}"
    drawer-muted: "{colors.palette.neutral-720}"
typography:
  display:
    fontFamily: "Figtree"
    fontSize: 4.875rem
  h1:
    fontFamily: "Figtree"
    fontSize: 1rem
  h2:
    fontFamily: "Figtree"
    fontSize: 1rem
  h3:
    fontFamily: "Figtree"
    fontSize: 1rem
  body:
    fontFamily: "Figtree"
    fontSize: 1rem
  small:
    fontFamily: "Figtree"
    fontSize: 0.8125rem
rounded:
  card: 0px
  control: 0px
  media: 0px
spacing:
  "1": 4px
  "2": 8px
  "3": 15px
  "4": 20px
  "5": 30px
  "6": 48px
  "7": 72px
  "8": 120px
  "9": 160px
  "10": 260px
---

## Overview

The look in one sentence: a white canvas, everything set in one small, widely tracked geometric sans, news posts as single photographs at one width whose left edge wanders across the page with wide gaps between them, long captions like wall texts, and detail pages that open on a bold title alone and then pass through near-white, charcoal and a pale tint of the work's own colour.

The page is a studio notice board, not a shop window. The interface stays black, white and grey so the work can be every colour; nothing is bold except cover titles, and on the lists nothing is big except the pictures.

## Colors

All values live as CSS custom properties on `:root` in `assets/template.html`, and as W3C design tokens in `references/tokens/`. Change them there, never inline. The colours are written with `light-dark()`, so one declaration covers both themes; `data-theme` on `<html>` pins one. Light is the default and follows the system setting until a toggle is used.

<!-- generated:colors:start -->
| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--bg` | `oklch(100% 0 0)` | `oklch(15.5% 0 0)` | the canvas and covers |
| `--surface` | `oklch(98.4% 0 0)` | `oklch(19.5% 0 0)` | the thumbnails band of a detail page |
| `--text` | `oklch(14% 0 0)` | `oklch(93% 0 0)` | all type, captions, dates, the solid button |
| `--text-muted` | `oklch(52% 0 0)` | `oklch(70% 0 0)` | the grey line under index titles, the header count, field labels, credits |
| `--cover` | `oklch(25% 0 0)` | `oklch(95% 0 0)` | cover titles |
| `--link` | `oklch(45% 0.31 264)` | `oklch(76% 0.13 264)` | email addresses on the contact page only |
| `--error` | `oklch(50% 0.19 28)` | `oklch(75% 0.14 28)` | field errors only |
| `--room-bg` | `oklch(21% 0 0)` | `oklch(11% 0 0)` | the pictures band of a detail page |
| `--drawer` | `oklch(30.5% 0 0)` | `oklch(24% 0 0)` | the menu drawer |
<!-- generated:colors:end -->

These are not single color tokens, so they are described by hand:

| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--tint-bg` from `--tint-h` | lightness 95%, chroma 0.035 | lightness 23%, chroma 0.03 | the information band, a pale tint of the work's own hue (`tint` in `WORKS` and `SHOWS`) |
| `--glow-a`, `--glow-b` | two pale hues 80 degrees apart from `--tint-h` | the same, softer | the glow over the page while the menu is open |

Every grey has zero chroma. Colour in the interface comes only from the tint behind a work's information and the menu glow, both derived from the work. Do not colour links (apart from the contact page's addresses), buttons or other sections.

## Typography

- **One family:** Figtree, a geometric sans, at 400 for everything and 600 only for cover titles. Spectral (a book serif) is used for the wordmark and nothing else.
- **One size on the lists and the home page.** Body, captions, index titles, H1 to H3 are all 16px (`--fs-body`), letter-spacing 0.07em, line-height 1.6 (captions and reading text 1.9 to 2). Hierarchy comes from position and grey, not size.
- **Covers** (`.cover-title`): a detail page, a text, the studio, contact, search, legal and 404 views open with the title alone, centred, Figtree 600, 44 to 78px (`--fs-cover`), colour `--cover`. The same title stays behind the thumbnails and pictures bands as a 7% ghost.
- **Small, 13px** (`--fs-small`): filters, the header count, menu group labels, detail tables, field labels, frame captions.
- **Menu group labels** are the only capitals: 11px, tracked 0.12em, grey.
- Dates on the home page are black at body size ("12 days ago").
- Captions use real punctuation: curly quotes around a statement (‘…’), an en dash before the speaker, titles in plain text with the link underlined.

## Layout

- **Full width.** A 16 to 30px gutter (`--gutter`) and no centred container. Reading text is held to 36em.
- **Header, no bar:** the wordmark left; in the middle "Search" on the home page, a grey count ("2 of 8") on indexes, or Thumbnails, Images and Information on a detail page; on the right a breadcrumb that ends in Menu: "Menu" on the home page, "Artworks ● Menu" on an index, "Paper kites for a still day ● Artworks ● Menu" on a detail page, joined by solid dots. The header is transparent and its words sit straight on the page.
- **Home rhythm:** one post per band. Every picture is the same width (`--post-w`, about 49% of the window); only its left edge moves (`--x`, 0 to 47); bands are 120 to 260px apart; pictures never sit side by side and never overlap.
- **Index grids:** three columns with a wide gap; pictures keep their own proportions and the bottoms in each row line up, so shorter pictures drop; titles under each, a grey second line on exhibitions and texts; the year in view held mid-screen, tracked 0.2em.
- **Radius is 0** on everything. No cards, borders around pictures or shadows.
- Under 900px the home posts and index tiles run full width; on phones the index pictures go edge to edge.

## Elevation & Depth

- Pictures sit straight on the canvas. Nothing overlaps them, except the cut-out object, which sits in the empty space beside the first post (and over the edge of the first picture on phones).
- A detail page is four bands in one scroll: white cover, near-white thumbnails, charcoal pictures, tinted information. Over the charcoal the header text turns light.
- The menu is a charcoal drawer 300px wide (about 60% on phones) that slides in from the right; the page slides the same distance left and takes on a two-colour glow.

## Signature elements

Keep all five; they are what make the style recognisable.

1. **The wandering feed.** One post per band on the home page: a picture at a fixed width whose left edge changes from post to post, its long caption under it, a relative date, then a wide gap. "Older" at the end shows the rest. The cut-out object (`.object`) floats in the white space beside the first post.
2. **Long captions.** A statement in quotes with its speaker, or two or three plain sentences about where the work is and how it behaves, then the place, the dates and the photographer. Thirty to ninety words is normal.
3. **The four-band detail page.** The title alone, bold and centred on white; the thumbnails scattered on near-white in three columns at three heights, the title's ghost behind them; the pictures one per screen on charcoal, a large faint keyword in the gap above each, the caption bottom-left and "1 of 7" bottom-right; then the text, keyword tags and two hairline tables (details and related) on a pale tint of the work's hue, ending with "Back to …" and the next item. A detail page should hold six to twelve pictures.
4. **The breadcrumb header and the held year.** "Item ● Section ● Menu" on the right, the count in the middle of index pages, the year in view held mid-screen.
5. **The menu drawer.** Charcoal, from the right: a search field with only an underline, grey capital group labels (Current, Work, Explore, About), white items at body size, the theme switch and the studio letter; the page moves aside under a two-colour glow.

## Components

- **Header (`.site-header`):** sticky and transparent. `fitHeader()` hides the item's title first, then the whole breadcrumb, before anything can wrap. The theme toggle is a small half-filled circle after Menu.
- **Drawer (`dialog.drawer`):** opened with `showModal()`, closed by the close button, Escape, a click on the glow or any link. The search field sends Enter to the search view.
- **Text buttons (`.tbtn`):** filters and the Images/List switch, 13px, in one line above the grid; the chosen one is underlined.
- **Solid button (`.btn`):** black rectangle (white in dark), 48px, radius 0, once per form. `.btn-line` is outlined (the studio letter in the drawer).
- **Tiles (`.tile`):** a subgrid of two rows (picture, then words) so pictures align at the bottom and titles at the top. `.is-list` turns the list into rows with a small thumbnail.
- **Keyword tags (`.keys`):** outlined rectangles in 13px, each a search for that word.
- **Detail tables (`.details`):** "Artwork details" (or "Exhibition details") and "Related", each a `dl` under a dark rule with hairlines between rows.
- **Studio page:** cover, a centred paragraph, a stack of large pictures 15px from the edges and 15px apart (some in pairs), then names in three columns without rules.
- **Contact page:** a full-screen cover, addresses stacked and centred with blue email links, then the form in a narrow centred column.
- **Forms:** labels above in grey, fields with a single bottom rule, 48px tall; errors float under the field, so the button never moves. Success replaces the form with a sentence that repeats what was sent.
- **Footer:** one small grey line. Everything else lives in the drawer.

## Do's and Don'ts

- Do keep the home page and lists at one size. Don't add a headline to the home page; the first thing on it is a picture.
- Do open detail, studio, contact and other single pages with the bold title alone. Don't use 600 anywhere else.
- Do give every home picture the same width and move only its left edge. Don't put two pictures side by side, overlap them or vary their widths.
- Do write long, specific captions. Don't reduce them to a title and a "Read more" link.
- Do keep the interface black, white and grey, with colour only in the tint and the menu glow. Don't colour links, buttons or other sections.
- Do use real photographs of the work, each with its photographer credited. Don't use mock-ups, stock photos or pictures with text in them.
- Don't add cards, borders, shadows, rounded corners, icons next to links, a navigation bar or a big footer.

## Voice

Calm, first person plural, specific. Say what the work is made of, where it is and what it does to the people in it: "Forty-two cloths run from the palest blue to almost black", not "an immersive, unforgettable experience". Statements by the artist are quoted and attributed. Dates are written out ("7 March 2027"); recent news shows a relative date. No exclamation marks, no hype words, no emoji.
