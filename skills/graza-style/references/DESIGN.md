---
# Values below are generated from references/tokens (W3C DTCG 2025.10): edit the tokens, then run the generator. name and description are written by hand.
version: alpha
name: "Combsy"
description: "A warm peach-cream page that reads like a pantry label written by someone funny."
colors:
  primary: "{colors.light.lime}"
  on-primary: "{colors.light.on-lime}"
  surface: "{colors.light.surface}"
  on-surface: "{colors.light.ink}"
  palette:
    amber-180-a18: "oklch(18% 0.03 60 / 0.18)"
    amber-180-a35: "oklch(18% 0.03 60 / 0.35)"
    amber-180-a62: "oklch(18% 0.03 60 / 0.62)"
    amber-800: "oklch(80% 0.02 70)"
    amber-930: "oklch(93% 0.024 62)"
    amber-934: "oklch(93.4% 0.026 62)"
    amber-940: "oklch(94% 0.024 62)"
    green-800: "oklch(80% 0.14 141)"
    green-865: "oklch(86.5% 0.155 141)"
    lime-190: "oklch(19% 0.024 123)"
    lime-200-a35: "oklch(20% 0.02 120 / 0.35)"
    lime-250: "oklch(25% 0.028 123)"
    lime-300: "oklch(30% 0.032 123)"
    lime-300-2: "oklch(30% 0.04 123)"
    lime-320: "oklch(32% 0.04 123)"
    lime-355: "oklch(35.5% 0.042 123)"
    lime-360: "oklch(36% 0.03 110)"
    lime-400: "oklch(40% 0.035 120)"
    lime-470: "oklch(47% 0.035 120)"
    lime-850: "oklch(85% 0.18 112)"
    lime-875: "oklch(87.5% 0.19 112)"
    neutral-970: "oklch(97% 0.015 62)"
    neutral-976: "oklch(97.6% 0.012 62)"
    orange-480: "oklch(48% 0.17 32)"
    orange-500: "oklch(50% 0.17 32)"
    orange-740: "oklch(74% 0.14 35)"
    yellow-180-a55: "oklch(18% 0.03 80 / 0.55)"
    yellow-800: "oklch(80% 0.03 80)"
    yellow-820: "oklch(82% 0.14 92)"
    yellow-885: "oklch(88.5% 0.16 92)"
  light:
    bg: "{colors.palette.amber-934}"
    surface: "{colors.palette.neutral-976}"
    ink: "{colors.palette.lime-355}"
    muted: "{colors.palette.lime-470}"
    lime: "{colors.palette.lime-875}"
    green: "{colors.palette.green-865}"
    sun: "{colors.palette.yellow-885}"
    band: "{colors.palette.lime-355}"
    on-band: "{colors.palette.amber-940}"
    photo: "{colors.palette.amber-800}"
    error: "{colors.palette.orange-500}"
    on-lime: "{colors.palette.lime-320}"
  dark:
    bg: "{colors.palette.lime-250}"
    surface: "{colors.palette.lime-300}"
    ink: "{colors.palette.amber-930}"
    muted: "{colors.palette.yellow-800}"
    lime: "{colors.palette.lime-850}"
    green: "{colors.palette.green-800}"
    sun: "{colors.palette.yellow-820}"
    band: "{colors.palette.lime-190}"
    on-band: "{colors.palette.amber-930}"
    photo: "{colors.palette.lime-360}"
    error: "{colors.palette.orange-740}"
    on-lime: "{colors.palette.lime-320}"
typography:
  display:
    fontFamily: "Instrument Serif"
    fontSize: 116px
  h1:
    fontFamily: "Instrument Serif"
    fontSize: 72px
  h2:
    fontFamily: "Instrument Serif"
    fontSize: 60px
  h3:
    fontFamily: "Instrument Serif"
    fontSize: 36px
  body:
    fontFamily: "Courier Prime"
    fontSize: 16px
  small:
    fontFamily: "Courier Prime"
    fontSize: 13px
rounded:
  card: 16px
  control: 10px
  media: 20px
  pill: 999px
spacing:
  "1": 4px
  "2": 8px
  "3": 12px
  "4": 16px
  "5": 24px
  "6": 40px
  "7": 60px
  "8": 90px
---

## Overview

A warm peach-cream page that reads like a pantry label written by someone funny. Headlines are tall condensed serifs set tight; everything else is typed on an old typewriter. Buttons are fat lime pills outlined in dark olive, each sitting on a small checkerboard shadow, and whole sections switch to lime, sunflower or soft green blocks. Photography is real-looking jars and kitchen tables, solid-ink cartoon mascots do the explaining, dotted rules separate every band, and a giant chubby lowercase wordmark fills the bottom of every page.

## Colors

<!-- generated:colors:start -->
| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--bg` | `oklch(93.4% 0.026 62)` | `oklch(25% 0.028 123)` | The peach-cream page, folder tab backs |
| `--surface` | `oklch(97.6% 0.012 62)` | `oklch(30% 0.032 123)` | Cards, option tiles, form fields, tags, cream buttons |
| `--ink` | `oklch(35.5% 0.042 123)` | `oklch(93% 0.024 62)` | All text, every 1px border, dotted rules, mascots: a dark olive, never black |
| `--muted` | `oklch(47% 0.035 120)` | `oklch(80% 0.03 80)` | Card subtitles, captions, small print |
| `--lime` | `oklch(87.5% 0.19 112)` | `oklch(85% 0.18 112)` | Filled buttons, the Shop panel, the phone menu, active tabs, the big uses block |
| `--green` | `oklch(86.5% 0.155 141)` | `oklch(80% 0.14 141)` | Selected option and quantity tiles, step numbers, map pins, the contact block |
| `--sun` | `oklch(88.5% 0.16 92)` | `oklch(82% 0.14 92)` | The promo block and the subscription panel |
| `--band` | `oklch(35.5% 0.042 123)` | `oklch(19% 0.024 123)` | The journal masthead |
| `--on-band` | `oklch(94% 0.024 62)` | `oklch(93% 0.024 62)` | The journal masthead |
| `--photo` | `oklch(80% 0.02 70)` | `oklch(36% 0.03 110)` | The placeholder behind a photo while it loads |
| `--error` | `oklch(50% 0.17 32)` | `oklch(74% 0.14 35)` | Field errors |
| `--on-lime` | `oklch(32% 0.04 123)` | `oklch(32% 0.04 123)` | Text on lime, green and sunflower in both themes |
<!-- generated:colors:end -->

Lime, sunflower and green blocks keep the light-theme ink, surface and page values in both themes (the template resets them on `.block.lime`, `.block.sun`, `.block.green`, `.so`, `.split-copy`, `.feat`, `.mega`, `.sheet` and `.upsell`). Dark is the pantry after hours: the cream becomes a deep olive, text turns cream, and the coloured blocks stay bright with dark ink, like labels under a lamp.

## Typography

Three open faces, SIL Open Font License, shipped in `assets/fonts/`.

- **Instrument Serif** (400 and italic) for every headline, card title on rich cards, recipe title, big button and timeline year. Set tight: line-height 1.0, letter-spacing -0.03em, `text-wrap: balance`. Italic is a spice: one phrase per page at most ("thanks, really", "Tell us about it").
- **Courier Prime** (400 only) for body, navigation, buttons, labels, tags and every form. Labels and tags are 11 to 13px, uppercase with 0.02em tracking; hierarchy comes from size and case, never from bold. Body is 16px on 1.5; card subtitles 14 to 15px.
- **Fraunces** at 900 only, for the lowercase wordmark (header, journal masthead, footer) and the subscription sticker; the file is fixed at 900 and cut down to basic Latin.

Scale: display `clamp(56px, 8vw, 116px)`, h1 `clamp(46px, 5vw, 72px)`, h2 `clamp(40px, 4.2vw, 60px)`, h3 `clamp(28px, 2.5vw, 36px)`. The footer wordmark is 24vw and must fit the width.

## Layout

- Full-bleed bands with side padding `clamp(16px, 2.6vw, 40px)`; no centred max-width column except the legal text and the tag cloud.
- Sections are separated by dotted 1px rules (`.dots`, `border-top: 1px dotted`), not by gaps alone. Tab bars and option tiles use solid 1px rules.
- Product grids: three across on home, four on the shop, two on phones; gaps 20px across, 28px down.
- Text blocks next to photos are centred and narrow (300 to 460px) with the button underneath.
- Header 64px (58px on phones), sticky, transparent over the home photo until the page scrolls.

## Elevation & Depth

There are no soft shadows. Depth comes from three things only: the checkered offset shadow under filled pills (a 4px checkerboard of ink and surface, offset 3px right and down), the 1px ink outline on cards and tiles, and colour blocks. Photos sit on 20px corners, cards on 16px, option tiles and folder tabs on 10px.

## Signature elements

1. **The checkered pill.** `.btn` is a transparent button whose `::before` is the face (lime or surface, 1px ink border, radius 999px) and whose `::after` is the checkerboard offset 3px. Hover presses the face 1.5px towards the shadow, active presses it flat. Variants: `.cream`, `.ghost` (outline only, no shadow), `.wide` (full width), `.big` (a 76px serif pill that ends a product section).
2. **Giant chubby wordmark.** Lowercase Fraunces 900 at 24vw, spanning the full width at the foot of every page.
3. **Solid-ink mascots.** Simple cartoon characters built from solid shapes in `currentColor`, with eyes, stripes and veins cut out in the ground colour (`--cut`, which follows the block they sit on); only antennae, legs and trails are 4px round strokes. The sample uses bees: flying with a dotted trail, carrying a jar, napping on a flower, riding a dipper. They sit beside statements, in feature columns, in the colour guide, beside the pairing table and on the 404.
4. **Colour guide.** Five honey swatches strung on a dotted line from pale to dark; the chosen one gets an ink ring and fills a bordered note card that carries a mascot.
5. **Scattered verbs.** Big serif verbs placed loosely on a lime block, each a toggle; the selected one gets a dotted oval and swaps the how-to card beside it (a jar photo, a small-caps title, a serif line and a link).
6. **Ticker and marquee.** A thin uppercase ticker between dotted rules under the hero, and a slow marquee across the top of the lime uses block.
7. **Option and quantity tiles.** Bordered 10px tiles; the selected tile turns green; a dark header strip carries "New" or a saving.
8. **Folder tabs.** Tabs with 10px top corners sitting on a bordered panel; the active tab is filled with ink.
9. **Rotated sticker.** A lime blob with Fraunces text rotated 14 degrees over the subscription photo.

## Components

- **Header:** wordmark left, typewriter links in the middle, round outlined icon buttons and a `Bag (n)` pill on the right. The Shop link opens a full-width lime panel with two link columns and four featured cards.
- **Phone menu:** a full-screen lime sheet with the wordmark centred, a Shop accordion holding two cards and a cream wide pill, then rows separated by dotted rules.
- **Bag drawer:** right-side panel with dotted row dividers, round quantity buttons, a lime add-on offer and a full-width checkout pill.
- **Product card:** rounded photo with an outlined oval flag and the price inside the photo corners, a meta row in small caps, the name, a subtitle and, on the shop, a full-width add pill.
- **Product view:** a sticky gallery flush with the left edge and as tall as the first screen, with round thumbnails over the photo, a centred buy column with an underlined serif name, a bordered card for size and quantity tiles and two pills, a mini cross-sell card and folder tabs.
- **Pairing table:** foods down the side, products across the top, outlined circles that fill green where a pairing works, dotted row rules, and a mascot with the heading in a sticky column beside it.
- **Forms:** bordered 8px fields on surface, labels above, errors in a reserved line under each field so the submit button never moves; a success panel replaces the form.
- **Inline email field:** a bordered row with a typewriter "Join" and a small green square arrow.
- **FAQ:** native `<details>` rows between 1px rules with an outlined circle that fills green when open; topics as a left list with the same circles.

## Do's and Don'ts

- Do keep every headline in the condensed serif and every other word in the typewriter face.
- Do put the checkered shadow under every filled pill; never use a blurred shadow anywhere.
- Do use dotted rules to divide sections and solid 1px rules inside components.
- Do keep dark ink on lime, sunflower and green in both themes.
- Do use photo-real product and kitchen pictures in photo slots; keep solid-ink drawings for mascots and diagrams.
- Don't use pure black or pure white; the darkest colour is the olive ink, the lightest the cream surface.
- Don't add a second display face or bold the serif.
- Don't round photos less than 20px or put borders on them.
- Don't let the mascots cover copy, prices or buttons.
- Don't use emoji or icon fonts.

## Voice

Dry, warm and specific, like a producer who knows the numbers and doesn't take themselves too seriously. Short sentences, concrete facts (months, weights, distances), the odd joke at their own expense. Product names are plain nouns, never quoted. Buttons say what happens ("Add to bag", "Start my order", "Send the request"). No exclamation marks except on the sticker.
