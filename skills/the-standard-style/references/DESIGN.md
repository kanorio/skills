---
# Values below are generated from references/tokens (W3C DTCG 2025.10): edit the tokens, then run the generator. name and description are written by hand.
version: alpha
name: "Allnighter"
description: "This style shouts in one colour."
colors:
  primary: "{colors.light.text}"
  on-primary: "{colors.light.bg}"
  surface: "{colors.light.surface}"
  on-surface: "{colors.light.text}"
  palette:
    neutral-0-a60: "oklch(0% 0 0 / 0.6)"
    neutral-120: "oklch(12% 0.01 25)"
    neutral-165: "oklch(16.5% 0.012 25)"
    neutral-200: "oklch(20% 0.01 25)"
    neutral-215: "oklch(21.5% 0.016 25)"
    neutral-940: "oklch(94% 0.01 40)"
    neutral-974: "oklch(97.4% 0.008 25)"
    neutral-990-a45: "oklch(99% 0 0 / 0.45)"
    neutral-990-a50: "oklch(99% 0 0 / 0.5)"
    neutral-990-a75: "oklch(99% 0 0 / 0.75)"
    neutral-994: "oklch(99.4% 0.002 25)"
    orange-100-a5: "oklch(10% 0.02 25 / 0.05)"
    orange-100-a8: "oklch(10% 0.02 25 / 0.08)"
    orange-100-a12: "oklch(10% 0.02 25 / 0.12)"
    orange-100-a42: "oklch(10% 0.02 25 / 0.42)"
    orange-100-a45: "oklch(10% 0.02 25 / 0.45)"
    orange-100-a50: "oklch(10% 0.02 25 / 0.5)"
    orange-100-a60: "oklch(10% 0.02 25 / 0.6)"
    orange-100-a62: "oklch(10% 0.02 25 / 0.62)"
    orange-100-a72: "oklch(10% 0.02 25 / 0.72)"
    orange-100-a75: "oklch(10% 0.02 25 / 0.75)"
    orange-240: "oklch(24% 0.03 25)"
    orange-250: "oklch(25% 0.02 25)"
    orange-330: "oklch(33% 0.04 25)"
    orange-460: "oklch(46% 0.07 25)"
    orange-570: "oklch(57% 0.215 27.5)"
    orange-620: "oklch(62% 0.2 27)"
    orange-630: "oklch(63% 0.23 27.5)"
    orange-680: "oklch(68% 0.19 26)"
    orange-760: "oklch(76% 0.04 30)"
    orange-890: "oklch(89% 0.035 25)"
  light:
    bg: "{colors.palette.neutral-994}"
    surface: "{colors.palette.neutral-974}"
    text: "{colors.palette.orange-570}"
    ink: "{colors.palette.orange-250}"
    text-muted: "{colors.palette.orange-460}"
    border: "{colors.palette.orange-570}"
    hair: "{colors.palette.orange-890}"
    focus: "{colors.palette.orange-250}"
    photo: "{colors.palette.orange-240}"
    red: "{colors.palette.orange-570}"
    on-red: "{colors.palette.neutral-994}"
    white: "{colors.palette.neutral-994}"
  dark:
    bg: "{colors.palette.neutral-165}"
    surface: "{colors.palette.neutral-215}"
    text: "{colors.palette.orange-680}"
    ink: "{colors.palette.neutral-940}"
    text-muted: "{colors.palette.orange-760}"
    border: "{colors.palette.orange-620}"
    hair: "{colors.palette.orange-330}"
    focus: "{colors.palette.neutral-940}"
    photo: "{colors.palette.neutral-120}"
    red: "{colors.palette.orange-570}"
    on-red: "{colors.palette.neutral-994}"
    white: "{colors.palette.neutral-994}"
typography:
  display:
    fontFamily: "Oswald"
    fontSize: 9rem
  h1:
    fontFamily: "Oswald"
    fontSize: 6.25rem
  h2:
    fontFamily: "Oswald"
    fontSize: 3.75rem
  h3:
    fontFamily: "Oswald"
    fontSize: 1.75rem
  body:
    fontFamily: "Karla"
    fontSize: 1.0625rem
  small:
    fontFamily: "Karla"
    fontSize: 0.875rem
rounded:
  card: 0px
  control: 0px
  media: 0px
spacing:
  "1": 4px
  "2": 8px
  "3": 14px
  "4": 24px
  "5": 48px
  "6": 112px
---

## Overview

This style shouts in one colour. Red on white does every job: type, frames, panels, shadows, the wordmark. Headlines are heavy condensed sans set very large; photographs fill whole screens; corners are square; buttons are white boxes framed in red that throw a hard red shadow and press into it when clicked. The voice is short and cheeky.

## Colors

<!-- generated:colors:start -->
| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--bg` | `oklch(99.4% 0.002 25)` | `oklch(16.5% 0.012 25)` | The page. Plain white; at night a warm near-black, never pure black. |
| `--surface` | `oklch(97.4% 0.008 25)` | `oklch(21.5% 0.016 25)` | Behind the map and quiet bands. Use sparingly: most of the page is plain white. |
| `--text` | `oklch(57% 0.215 27.5)` | `oklch(68% 0.19 26)` | Red type: headlines, nav, labels, hours, prices and short copy. At night it lightens so it still reads on near-black. |
| `--ink` | `oklch(25% 0.02 25)` | `oklch(94% 0.01 40)` | Long reading only: article bodies, legal text, menu descriptions, what people type into fields. |
| `--text-muted` | `oklch(46% 0.07 25)` | `oklch(76% 0.04 30)` | Small print under cards and the estimate. |
| `--hair` | `oklch(89% 0.035 25)` | `oklch(33% 0.04 25)` | The only grey line: between menu items and table rows. |
| `--red` | `oklch(57% 0.215 27.5)` | `oklch(57% 0.215 27.5)` | The one red: panels, the footer, button frames and shadows, the stamp, error tags. It does not change at night. |
| `--on-red` | `oklch(99.4% 0.002 25)` | `oklch(99.4% 0.002 25)` | Type and frames on red. |
| `--white` | `oklch(99.4% 0.002 25)` | `oklch(99.4% 0.002 25)` | Type and buttons on photographs, in both themes. |
<!-- generated:colors:end -->

The red is chosen so white text on it and red text on white both pass 4.5:1. Do not brighten it to a "truer" red: the contrast drops below AA. Long passages in red tire the eye, so anything longer than three sentences is set in `--ink`.

## Typography

- **Display and headings: Oswald** (OFL), weight 600, line-height 0.9 to 1.05, a hair of negative tracking on the biggest sizes. Headlines are sentence or title case, never all capitals. `.display` (up to 9rem) is for full-screen pages, the split panel title and the footer; `.h1` for view titles; `.h2` and `.h3` below.
- **Capitals: Oswald 500**, uppercase, no extra tracking, 15 to 18px: the nav, kickers above titles (`.kicker`), labels (`.label`), facts lines under room names (`.facts-line`), opening hours (`.hours`), the hero indexes, tabs, the footer bar and the small white buttons on red.
- **Buttons: Oswald 600 at 15px in title case** ("See Details", "Book Now"), no extra tracking. Only the header button and the small buttons on red panels are capitals.
- **Reading: Karla** (OFL), 17px, line-height 1.55, in red for short copy and `--ink` for long copy. Lead paragraphs (`.lede`) are 20px.
- The place list on home is the loudest type on the site: Oswald 600 at up to 6.5rem, stacked tight (line-height 0.98).

## Layout

- Edges are tight: a 16 to 28px gutter (`--gutter`), and photographs run to the edge of the window wherever they can. The page is wide (`--page` 1680px) because headlines and pictures want the room.
- Home is a stack of full-screen pages (`.page`, `min-height: 100svh`): one idea, one photograph and one headline per screen. Each page has an index of all pages on its right edge (`.pager`), built by the script, with the current page as a white tag.
- Inner pages open on a photo hero (`.hero`, 72svh; `.hero.tall`, a full screen, on detail pages): the picture to every edge, the title bottom-left in white display type, the header floating over it. Booking, FAQ, legal and 404 open on a white head instead. Features put a big picture to one edge (two thirds) and red words in the remaining third, alternating sides (`.feature`, `.feature.flip`).
- Detail pages split in two below the hero: words on white (two thirds) and a red panel (one third) that runs the full height with the facts in big white type and the one action.
- Section rhythm is `--sec` (56 to 112px) between bands and `--gap` (28 to 48px) inside them. Red rules divide the split rows and table rows; nothing else gets a border. The footer is a small white block of centred contact lines over a thin red bar (about 70px) of capital links; it never grows into a big band.
- Breakpoints: 1100px (panels narrow), 900px (pages and splits stack, the pager and stamp go away, the promo joins the flow), 760px (the nav becomes the menu sheet), 420px (smaller wordmark).

## Elevation & Depth

- Corners are square everywhere (radius 0). The only round things are the "Book now" stamp and the slider dots.
- Shadows are hard and offset, never blurred: 4px on buttons, 8px on framed cards (`.frame`), 3px on tags. They are always red (white on red panels).
- Three surfaces only: white page, red panel, photograph. Photographs get a dark gradient where the type sits (bottom-left on heroes, the top of tiles); nothing else is laid over them.

## Signature elements

1. **The red split** (`.split`): a red panel about a third wide listing names in white condensed type between white hairlines; the active row turns white with red type and a chevron; the big photograph beside it, with a white caption and framed buttons, follows the row you point at. It carries rooms on home, offers on the rooms page and spaces on the host page. Its reversed version (`.split.reverse`) is white with red rows, the chosen row filled red, and the photograph fading to white on the left under a red title; it carries happenings.
2. **White buttons framed in red with a hard offset red shadow** (`.btn`): Oswald 600 at 15px in title case, a 1px red frame, a 4px red shadow, 44px tall; hover lifts it 2px, a press pushes it into the shadow. `.btn.solid` is red with a white gap and a red offset line. On red panels buttons become small white-framed capitals without a shadow.
3. **Full-screen pages with a page index on the right edge** (`.page`, `.pager`) and the stacked list of places on the first page (`.venues`): the open name turns red, small red round stamps appear beside it (framed buttons on touch screens) and the picture behind the list changes to that place.
4. **Photo heroes and photo tiles** (`.hero`, `.tile`): every inner page opens on a photograph with the title bottom-left in white display type, and every list is a grid of photographs with the name on the picture top-left and framed buttons at the bottom.
5. **The red facts panel** (`.detail .side`): on room and event pages, a full-height red column with When, Where, Price or From, Sleeps in big white type and one white action.
6. **The promo card** (`.promo`): solid red with a white frame inset 8px from its edge, used for the offer on home and for success messages.
7. **The red block wordmark** (`.brand`): the name in white title-case condensed type on a plain red rectangle with roomy padding (about 188 by 47px).

## Components

- **Header** (`.site-header`): wordmark left, capital nav right, theme toggle, a framed "Book" button and the menu button. Sticky. Over a home page or a photo hero it is transparent with white type; once the hero has scrolled under it, it turns white with red type and a red bottom rule (`.solid`). `fitNav()` swaps the nav for the menu button when the links do not fit.
- **Menu sheet** (`dialog.sheet`): full-screen red, giant white links, wordmark inverted.
- **Place list** (`.venues > .venue`): a `button.venue-name` and `.venue-acts` with one or two framed buttons. One item is open at a time; hover, focus or tap opens it.
- **Slider** (`[data-slider]`): one happening per screen with date, title, lede, When and Where, buttons, and arrows with dots at the bottom.
- **Halves** (`.halves > .half`): two venues side by side, each a full-height photograph with kicker, display name, hours and a button.
- **Tiles** (`.tile`): a photograph about 3:2 with a dark top gradient, the name in white Oswald top-left, a meta line (facts, date, place, a red ticket tag for the price), and one or two framed buttons bottom-left. `.tile.lead` spans the row. Lists of happenings are grouped under a red `h2` per month.
- **Filters**: list pages open on a full-screen hero whose right-edge index (`.pager.index`) is the filter, the chosen word as a white tag. Sorting and month or guest selects sit in one small capital line above the list (`.list-tools`) with the count on the right.
- **Chapter index** (`.chapters`): on long pages, the sections listed on the right edge; white words over the hero, then fixed white tags with red words once the hero has gone, the section in view in black.
- **Overview** (`.overview`): a third-wide column with the local time, underlined phone, address and email, a big red "Overview" and red text, beside a two-thirds picture.
- **Facts panel** (`.side`): `dt` in display size, `dd` in 24px Oswald, then one white button or a short form with white fields.
- **Menu tabs** (`.tabs`, `.menu-list`): capital tabs on a red rule, the selected one filled red; items with name and price in Oswald, description in ink.
- **FAQ** (`.faq`): a full-width red band; questions in white Oswald rows divided by white hairlines, a chevron on the left that turns when open.
- **Forms**: capital labels, square 2px red fields, focus draws a 4px red offset shadow, errors are small red tags floating under the field, a framed summary card (`.frame.summary`) beside the booking form, and success shown in a promo card.
- **Footer** (`.site-footer`): centred contact lines on white (a capital label, underlined phone, address and email), then a thin red bar of capital links. The newsletter lives in the page, in a red promo card (`.signup`).

## Do's and Don'ts

### Do

- Let one photograph and one headline own each screen on home.
- Keep red as the only colour. Pictures bring every other colour.
- Write hours, prices and facts in capitals; write headlines in title or sentence case and buttons in title case.
- Give every button the frame and offset shadow, and make the press visible.

### Don't

- Do not add a second accent, gradients on type, rounded corners, soft drop shadows or glassy blurs.
- Do not set long paragraphs in red, or put body text on a photograph without the gradient behind it.
- Do not pin anything with `position: fixed` or sticky bottom bars, and do not force scroll snapping on phones.
- Do not use thin weights: nothing lighter than 400 for reading and 500 for capitals.

## Voice

Short, cheeky and generous: "Check in late. Check out later." "Stay late. Pay less." "This door is locked." Headlines are three to six words, often a pun or a twist on a hotel cliche. Body copy speaks to one guest, promises little and specifically ("we confirm within the hour"), and never uses superlatives the brief cannot back up. Buttons are verbs: See rooms, Book, RSVP, Get on the list.
