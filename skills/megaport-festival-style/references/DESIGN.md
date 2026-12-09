---
# Values below are generated from references/tokens (W3C DTCG 2025.10): edit the tokens, then run the generator. name and description are written by hand.
version: alpha
name: "Loud Harbour"
description: "The look is a festival gate after dark: black ground, one hot orange, grey hairlines and frames, and type that is wide, heavy and plain almost everywhere."
colors:
  primary: "{colors.dark.accent}"
  on-primary: "{colors.dark.on-accent}"
  surface: "{colors.dark.surface}"
  on-surface: "{colors.dark.text}"
  palette:
    amber-630: "oklch(63% 0.19 46)"
    amber-700: "oklch(70% 0.18 52)"
    amber-720: "oklch(72% 0.18 52)"
    blue-640: "oklch(64% 0.13 240)"
    green-700: "oklch(70% 0.15 150)"
    neutral-0: "#000000"
    neutral-0-a7: "oklch(0% 0 0 / 0.07)"
    neutral-0-a14: "oklch(0% 0 0 / 0.14)"
    neutral-0-a28: "oklch(0% 0 0 / 0.28)"
    neutral-0-a35: "oklch(0% 0 0 / 0.35)"
    neutral-0-a55: "oklch(0% 0 0 / 0.55)"
    neutral-0-a82: "oklch(0% 0 0 / 0.82)"
    neutral-0-a86: "oklch(0% 0 0 / 0.86)"
    neutral-120: "oklch(12% 0 0)"
    neutral-155: "oklch(15.5% 0 0)"
    neutral-160: "oklch(16% 0 0)"
    neutral-180: "oklch(18% 0 0)"
    neutral-195: "oklch(19.5% 0 0)"
    neutral-200: "oklch(20% 0 0)"
    neutral-260: "oklch(26% 0 0)"
    neutral-290: "oklch(29% 0.003 250)"
    neutral-340: "oklch(34% 0 0)"
    neutral-360: "oklch(36% 0 0)"
    neutral-420: "oklch(42% 0.005 85)"
    neutral-500: "oklch(50% 0 0)"
    neutral-600: "oklch(60% 0 0)"
    neutral-720: "oklch(72% 0 0)"
    neutral-740: "oklch(74% 0 0)"
    neutral-780: "oklch(78% 0.006 85)"
    neutral-800: "oklch(80% 0.004 85)"
    neutral-820: "oklch(82% 0 0)"
    neutral-820-2: "oklch(82% 0.006 85)"
    neutral-870: "oklch(87% 0.006 85)"
    neutral-880: "oklch(88% 0.004 85)"
    neutral-930: "oklch(93% 0.003 85)"
    neutral-950: "oklch(95% 0.005 85)"
    neutral-960: "oklch(96% 0 0)"
    neutral-990: "oklch(99% 0 0)"
    neutral-1000: "#ffffff"
    neutral-1000-a16: "oklch(100% 0 0 / 0.16)"
    neutral-1000-a62: "oklch(100% 0 0 / 0.62)"
    orange-500: "oklch(50% 0.19 27)"
    orange-530: "oklch(53% 0.165 44)"
    orange-640: "oklch(64% 0.2 25)"
    orange-720: "oklch(72% 0.17 25)"
    purple-620: "oklch(62% 0.14 300)"
    red-680: "oklch(68% 0.15 15)"
  light:
    bg: "{colors.palette.neutral-950}"
    surface: "{colors.palette.neutral-990}"
    band: "{colors.palette.neutral-870}"
    text: "{colors.palette.neutral-180}"
    muted: "{colors.palette.neutral-420}"
    line: "{colors.palette.neutral-820-2}"
    line-2: "{colors.palette.neutral-600}"
    accent: "{colors.palette.amber-630}"
    ink: "{colors.palette.orange-530}"
    on-accent: "{colors.palette.neutral-160}"
    frame: "{colors.palette.neutral-260}"
    tag: "{colors.palette.neutral-780}"
    on-tag: "{colors.palette.neutral-200}"
    concrete: "{colors.palette.neutral-880}"
    deep: "{colors.palette.amber-630}"
    poster: "{colors.palette.neutral-880}"
    st1: "{colors.palette.green-700}"
    st2: "{colors.palette.purple-620}"
    st3: "{colors.palette.red-680}"
    st4: "{colors.palette.blue-640}"
  dark:
    bg: "{colors.palette.neutral-155}"
    surface: "{colors.palette.neutral-200}"
    band: "{colors.palette.neutral-360}"
    text: "{colors.palette.neutral-960}"
    muted: "{colors.palette.neutral-740}"
    line: "{colors.palette.neutral-340}"
    line-2: "{colors.palette.neutral-500}"
    accent: "{colors.palette.amber-720}"
    ink: "{colors.palette.amber-720}"
    on-accent: "{colors.palette.neutral-160}"
    frame: "{colors.palette.neutral-820}"
    tag: "{colors.palette.neutral-720}"
    on-tag: "{colors.palette.neutral-200}"
    concrete: "{colors.palette.neutral-290}"
    deep: "{colors.palette.amber-630}"
    poster: "{colors.palette.neutral-880}"
    st1: "{colors.palette.green-700}"
    st2: "{colors.palette.purple-620}"
    st3: "{colors.palette.red-680}"
    st4: "{colors.palette.blue-640}"
typography:
  display:
    fontFamily: "Big Shoulders Display"
    fontSize: 168px
  h1:
    fontFamily: "Big Shoulders Display"
    fontSize: 60px
  h2:
    fontFamily: "Big Shoulders Display"
    fontSize: 32px
  h3:
    fontFamily: "Big Shoulders Display"
    fontSize: 22px
  body:
    fontFamily: "Overpass"
    fontSize: 17px
  small:
    fontFamily: "Overpass"
    fontSize: 13px
rounded:
  card: 0px
  control: 0px
  media: 0px
spacing:
  "1": 4px
  "2": 8px
  "3": 12px
  "4": 16px
  "5": 20px
  "6": 24px
  "7": 32px
  "8": 48px
  "9": 64px
  "10": 96px
---

## Overview

The look is a festival gate after dark: black ground, one hot orange, grey hairlines and frames, and type that is wide, heavy and plain almost everywhere. Only the year's poster and the wordmark use a tall condensed face. Nothing is rounded, nothing glows, nothing floats. The orange is a marker, not a fill: it outlines, underlines and points.

The values below are the template's CSS custom properties; `references/tokens/` holds the same values as W3C design tokens.

## Colors

<!-- generated:colors:start -->
| Token | Dark (default) | Light | Use |
|---|---|---|---|
| `--bg` | `oklch(15.5% 0 0)` | `oklch(95% 0.005 85)` | Page ground. Dark is near-black, light is a pale concrete. |
| `--surface` | `oklch(20% 0 0)` | `oklch(99% 0 0)` | Fields, the site map, card backs. |
| `--band` | `oklch(36% 0 0)` | `oklch(87% 0.006 85)` | The hashtag band, the film frame, stage headers in the timetable, news image frames. |
| `--text` | `oklch(96% 0 0)` | `oklch(18% 0 0)` | Body and headlines. |
| `--muted` | `oklch(74% 0 0)` | `oklch(42% 0.005 85)` | Leads, notes, card excerpts. |
| `--line` | `oklch(34% 0 0)` | `oklch(82% 0.006 85)` | Header and footer rules, tool rows. |
| `--line-2` | `oklch(50% 0 0)` | `oklch(60% 0 0)` | Hairlines under ruled rows, field borders, chips (3:1 against the ground). |
| `--accent` | `oklch(72% 0.18 52)` | `oklch(63% 0.19 46)` | Orange for outlines, underlines, the bracket, filled buttons. |
| `--ink` | `oklch(72% 0.18 52)` | `oklch(53% 0.165 44)` | Orange used as text (units, dates, prices, tag words); darker in light so it passes 4.5:1. |
| `--on-accent` | `oklch(16% 0 0)` | `oklch(16% 0 0)` | Text on orange fills: always near-black. |
| `--frame` | `oklch(82% 0 0)` | `oklch(26% 0 0)` | The 10px frame around the poster, artist photographs and the lightbox. |
| `--tag` | `oklch(72% 0 0)` | `oklch(78% 0.006 85)` | The slanted grey half of a label tag. |
| `--on-tag` | `oklch(20% 0 0)` | `oklch(20% 0 0)` | The slanted grey half of a label tag. |
| `--concrete` | `oklch(29% 0.003 250)` | `oklch(88% 0.004 85)` | Grainy concrete sections (`.concrete`), for a slogan or a story. |
| `--deep` | `oklch(63% 0.19 46)` | `oklch(63% 0.19 46)` | The date block under white heavy type, the poster's numerals and mark. |
| `--poster` | `oklch(88% 0.004 85)` | `oklch(88% 0.004 85)` | The poster's concrete ground; the poster looks the same in both themes. |
| `--st1` | `oklch(70% 0.15 150)` | `oklch(70% 0.15 150)` | One color per stage. Only in the stripe under banners, the top edge of timetable stage headers and the site map. |
| `--st2` | `oklch(62% 0.14 300)` | `oklch(62% 0.14 300)` | One color per stage. Only in the stripe under banners, the top edge of timetable stage headers and the site map. |
| `--st3` | `oklch(68% 0.15 15)` | `oklch(68% 0.15 15)` | One color per stage. Only in the stripe under banners, the top edge of timetable stage headers and the site map. |
| `--st4` | `oklch(64% 0.13 240)` | `oklch(64% 0.13 240)` | One color per stage. Only in the stripe under banners, the top edge of timetable stage headers and the site map. |
<!-- generated:colors:end -->

`.night` re-applies the dark values, so the header, footer, banners, media strip and lightbox stay black in the light theme. Keep orange as the only interface color: stage colors are keys, never buttons, links or text.

## Typography

- **Two faces, two jobs.** Overpass, a wide plain sans, sets almost everything. Big Shoulders Display, a tall condensed face, is kept for the poster hero (`.p-name`, `.p-date`, `.p-place`, `.ghost`) and the two-line wordmark (`.brand-name`). Never use the condensed face for tags, headings, numbers or buttons.
- **Tags and big words:** Overpass 900, uppercase, no tracking: tag words `clamp(40px, 4.4vw, 60px)`, the month in the date band, poster captions, the pair label. The tag's grey half is Overpass 800 at 16 to 23px, two uppercase lines aligned left.
- **Headings:** Overpass 800 to 900 in sentence case: artist names and article titles up to 72px, shout lines up to 72px in orange, tier and card titles 20 to 30px, stage headers 20px.
- **Countdown:** numbers in Overpass 400 at 32 to 42px, white; units in Overpass 500 at 15px, orange, uppercase.
- **Body and interface:** Overpass 400 for text at 17px with 1.6 line-height; 500 at 20px for names on grey plates; 700 at 15px with light tracking for navigation; 700 at 16px, uppercase and untracked, for buttons; 800 small uppercase for chips, field labels and meta lines.
- **Ruled headings** (`.ruled`): Overpass 700 at 22 to 32px in the muted color, centered between two hairlines; `.ruled.start` keeps only the trailing hairline.
- Numbers use `font-variant-numeric: tabular-nums` where they tick or line up (countdown, set times).

## Layout

- Content width 1440px with a `clamp(16px, 3.5vw, 50px)` gutter; sections breathe with `clamp(56px, 7vw, 96px)` above and below.
- Home sections are centered on their label tag. Every inner view opens with a banner: a dimmed crowd photograph with the view's label tag in the middle and the stage stripe along its bottom edge, then (when the view has sections or filters) the grey sub-nav band, then one centered intro line.
- Grids: name plates 3 / 1, posters 4 / 2 columns, news 4 / 2 / 1 on its own view, news 3 / 2 / 1, timetable stages 4 / 2 / 1, the bracket's names 3 / 1.
- **Radius is zero** on every button, field, card, frame, photograph and dialog. The round social buttons in the footer are the only circles.

## Elevation & Depth

- Flat. No shadows on cards, no blur, no glass. The footer sits one step lighter than the page.
- Concrete (`.concrete`): a mid-grey ground with fine grain only (the `#grainy` SVG filter) and a faint darkening toward the edges, for the first section under a banner and for slogans. No clouds or blotches. Depth comes from frames: a 10px light grey frame around the poster and photographs, a thick `--band` frame around the film, 6px `--band` frames on news pictures.
- The only gradients are photo scrims (poster captions, the film still) and the orange date block's slight light-to-deep fall.
- The media strip sits on a dimmed crowd photograph (`opacity: .28`) inside `.night`.
- Grain: one SVG `feTurbulence` filter (`#grainy`) laid over the poster and the date block, never over text-heavy areas.

## Signature elements

1. **The framed poster hero.** A concrete-grey poster inside a 10px frame, over a warm stage photograph that fades into the black page. On the poster: two huge pale ghost words cropped at opposite corners, the mark in deep orange with a hard offset shadow, then three stacked lines between heavy black rules: year and name, the date in giant orange numerals (month, a thin black divider, first day, a black play triangle, last day), the place.
2. **The four-box countdown.** A ruled heading, then four boxes sharing 3px orange rules, thin white numerals over small orange unit labels, and a 2px orange line running from the boxes to the ticket button.
3. **Label tags.** A section title is one or two heavy uppercase words in orange inside a 2px orange outline; a grey tag with a slanted left edge overlaps the outline's right side and holds two short uppercase lines, aligned left.
4. **Ruled names in an orange bracket.** Names on grey hairlines, each with an 82px orange stroke at its start; on home they sit in three columns inside a 6px orange L (bottom and right), and a 2px orange line runs out of the bracket under the "View all" button.
5. **The date band.** A full-width row: the month and year in white heavy type on deep orange with a faint mark, then a grey band of hashtags over a strip of six photographs.
6. **The dark media strip.** A film still in a thick grey frame with an orange play block, a grid of eight photographs on near-black, two buttons below, all over a dimmed crowd photograph.
7. **Banner, stripe and band.** Inner pages open on a dimmed crowd photograph with the label tag centered on it, a 5px stripe of seven color blocks (the stage colors, repeated) along its bottom, and a grey band of bold tabs, each with a small boxed caption; the selected one turns orange and a notch cuts into the band below it.
8. **The offset bracket.** Boxed content (the photo gallery, a story box) sits in a hairline frame with an orange L offset 10px to its right and bottom, the same 6px stroke as the line-up bracket.

Keep at least the poster, the countdown, the tags, the ruled names and the inner-page banner when you simplify.

## Components

- **Buttons** (`.btn`): square, orange fill, near-black uppercase Overpass 700 without tracking, a small play triangle before the label that nudges right on hover; `.btn-line` is a 1px outline in the text color. Minimum height 46px.
- **Header** (`.hdr.night`): 96px bar (64px on phones), the mark and a two-line wordmark split by a hairline, uppercase links divided by 16px vertical hairlines, the current page in orange with a 3px orange bar on the header's bottom edge, then cells divided by full-height rules for the theme toggle and the menu button. Below 1240px the links fold into `#menu`, an in-flow panel of ruled bold uppercase links.
- **Poster card** (`.pc`): a square photograph, an orange day chip at top left, a bottom scrim with the act's name and one heavy uppercase word (the stage, or "Confirmed").
- **News card** (`.nc`): a framed picture (square and unframed in the four-column news view), an orange meta line, a bold title, a two-line excerpt, and the ruled underline with its orange stroke.
- **Chips** (`.chip`): square, hairline border, uppercase; pressed chips fill orange.
- **Day tabs** (`.sn.tab` in the sub-nav band): bold day names with a small date caption; the selected day turns orange and its caption fills orange.
- **Timetable slot** (`.slot`): orange time range, bold name, a square star button; saved slots get a faint orange wash.
- **Ticket tier** (`.tier`): bold name and orange price on one line, a note and a square stepper on the next, a ruled underline.
- **Order box** (`.order`): 3px orange outline, line items on hairlines, the total in heavy type, then the form.
- **Fields**: square, `--surface` ground, `--line-2` border, labels in small uppercase above; errors sit in a reserved 22px line below.
- **Lightbox** (`dialog.lightbox`): the 10px frame, the photograph, a black bar with square previous, next and close buttons and the caption.
- **Banner** (`.banner.night`, `.b2` for a second photograph): 180 to 300px tall, a dark scrim over the photograph, the H1 tag centered, the stage stripe as `::after`.
- **Genre strip** (`.strip.night`): a thin near-black bar under the sub-nav band with plain text items divided by 16px hairlines; the selected one turns orange. The last item can switch the plates to posters. Use it instead of a toolbar of selects and search fields.
- **Sub-nav band** (`.subnav`, `.sn`): grey band, bold tabs with a `<small>` caption box and a notch under the selected one (`.subnav.c` when concrete follows); buttons with `aria-pressed` or `role="tab"` for filters and days, links for jumps within the page. On phones it scrolls sideways inside itself.
- **Q and A panel** (`.qa`): the question in bold 22px in a framed black panel under a 40px orange "Q", the answer in bold orange on a grey panel beside it; stacked on phones. All answers are visible; the search hides panels that do not match.
- **Year card** (`.years li`): a full-width grey card under a title bar, alternating orange and grey, stacked one per row.
- **Name plate** (`.plates`): a grey block, about 66px tall, the act's name in white; three columns with 15px gaps on desktop, one on phones. The line-up's default view.
- **Shout and kicker** (`.shout`, `.kicker`): one big heavy orange line under a small white one, for a slogan or a call to join, on `.concrete`.
- **Pair label** (`.pair`): two words as one tag, the first filled orange and the second outlined.

## Do's and Don'ts

- Do keep orange for outlines, rules, underlines, numerals, prices and filled buttons. Don't fill large areas with it except the date block.
- Do write section titles as one or two words in a tag. Don't put sentences in tags.
- Do open every inner page with the banner and stripe. Don't use the stage colors anywhere else.
- Do keep every corner square. Don't add rounded cards, pills or soft shadows.
- Do use the stage photographs as the only imagery. Don't add illustrations, gradients as decoration or neon effects.
- Do keep the header, footer and media strip black in the light theme.
- Don't use emoji, exclamation marks in headings or more than one accent color.

## Voice

Short, loud and practical, like the side of a gig poster: names, days, stages, times, how to get there. Headlines are a few words. Body copy gives facts plainly ("Boats every twelve minutes from ten in the morning"). Hashtags are allowed in the date band only.
