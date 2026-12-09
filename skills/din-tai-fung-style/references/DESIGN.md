---
# Values below are generated from references/tokens (W3C DTCG 2025.10): edit the tokens, then run the generator. name and description are written by hand.
version: alpha
name: "Mistpine"
description: "The first screen belongs to the brand's film or photographs; below it the page is a sheet of cool grey rice paper with a painting at its edges."
colors:
  primary: "{colors.light.accent}"
  on-primary: "{colors.light.accent-text}"
  surface: "{colors.light.surface}"
  on-surface: "{colors.light.text}"
  palette:
    amber-660: "oklch(66% 0.07 72)"
    amber-740: "oklch(74% 0.075 70)"
    neutral-0: "#000000"
    neutral-165: "oklch(16.5% 0.013 255)"
    neutral-170: "oklch(17% 0.014 255)"
    neutral-190: "oklch(19% 0.014 255)"
    neutral-220: "oklch(22% 0.015 255)"
    neutral-240: "oklch(24% 0.012 255)"
    neutral-240-a30: "oklch(24% 0.012 255 / 0.3)"
    neutral-240-a32: "oklch(24% 0.012 255 / 0.32)"
    neutral-240-a55: "oklch(24% 0.012 255 / 0.55)"
    neutral-300-a16: "oklch(30% 0.01 250 / 0.16)"
    neutral-300-a18: "oklch(30% 0.01 250 / 0.18)"
    neutral-320: "oklch(32% 0.014 255)"
    neutral-460: "oklch(46% 0.012 255)"
    neutral-730: "oklch(73% 0.016 88)"
    neutral-870: "oklch(87% 0.007 90)"
    neutral-910: "oklch(91% 0.016 88)"
    neutral-934: "oklch(93.4% 0.003 250)"
    neutral-956: "oklch(95.6% 0.007 90)"
    neutral-966: "oklch(96.6% 0.002 250)"
    neutral-980: "oklch(98% 0.01 90)"
    neutral-990: "oklch(99% 0.003 95)"
    neutral-990-2: "oklch(99% 0.005 90)"
    neutral-990-3: "oklch(99% 0.006 90)"
    neutral-990-a0: "oklch(99% 0.006 90 / 0)"
    neutral-990-a75: "oklch(99% 0.005 90 / 0.75)"
    neutral-990-a85: "oklch(99% 0.005 90 / 0.85)"
    neutral-996: "oklch(99.6% 0.001 250)"
    neutral-1000-a12: "oklch(100% 0 0 / 0.12)"
    orange-370: "oklch(37% 0.15 24)"
    orange-480: "oklch(48% 0.17 27)"
    orange-490: "oklch(49% 0.16 28)"
    orange-490-2: "oklch(49% 0.19 27)"
    orange-500: "oklch(50% 0.17 30)"
    orange-520: "oklch(52% 0.21 27)"
    orange-560: "oklch(56% 0.16 30)"
    orange-740: "oklch(74% 0.12 32)"
    yellow-500: "oklch(50% 0.03 85)"
    yellow-520: "oklch(52% 0.095 78)"
    yellow-690: "oklch(69% 0.022 82)"
    yellow-720: "oklch(72% 0.025 80)"
    yellow-800: "oklch(80% 0.02 85)"
    yellow-810: "oklch(81% 0.085 85)"
    yellow-960: "oklch(96% 0.02 80)"
  light:
    bg: "{colors.palette.neutral-966}"
    surface: "{colors.palette.neutral-996}"
    surface-2: "{colors.palette.neutral-934}"
    text: "{colors.palette.neutral-240}"
    text-muted: "{colors.palette.neutral-460}"
    border: "{colors.palette.neutral-870}"
    rule: "{colors.palette.yellow-720}"
    accent: "{colors.palette.yellow-520}"
    accent-text: "{colors.palette.neutral-990}"
    seal: "{colors.palette.orange-500}"
    tag: "{colors.palette.orange-520}"
    picked: "{colors.palette.amber-740}"
    picked-text: "{colors.palette.neutral-990}"
    error: "{colors.palette.orange-490}"
    focus: "{colors.palette.yellow-520}"
  dark:
    bg: "{colors.palette.neutral-190}"
    surface: "{colors.palette.neutral-220}"
    surface-2: "{colors.palette.neutral-165}"
    text: "{colors.palette.neutral-910}"
    text-muted: "{colors.palette.neutral-730}"
    border: "{colors.palette.neutral-320}"
    rule: "{colors.palette.yellow-500}"
    accent: "{colors.palette.yellow-810}"
    accent-text: "{colors.palette.neutral-190}"
    seal: "{colors.palette.orange-560}"
    tag: "{colors.palette.orange-480}"
    picked: "{colors.palette.amber-660}"
    picked-text: "{colors.palette.neutral-170}"
    error: "{colors.palette.orange-740}"
    focus: "{colors.palette.yellow-810}"
typography:
  display:
    fontFamily: "EB Garamond"
    fontSize: 3.5rem
  h1:
    fontFamily: "EB Garamond"
    fontSize: 2.125rem
  h2:
    fontFamily: "EB Garamond"
    fontSize: 1.875rem
  h3:
    fontFamily: "EB Garamond"
    fontSize: 1.375rem
  body:
    fontFamily: "Alegreya Sans"
    fontSize: 1.0625rem
  small:
    fontFamily: "Alegreya Sans"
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
  "6": 36px
  "7": 56px
  "8": 80px
  "9": 112px
  "10": 148px
---

## Overview

The first screen belongs to the brand's film or photographs; below it the page is a sheet of cool grey rice paper with a painting at its edges. Ink crags, a plum branch, birds and a lotus do the decorating, dishes float on the paper with a soft shadow, and a red brand tag hangs from the top edge; type and rules stay fine and calm. Read this before writing markup, then keep `assets/template.html` open: every rule here is already in its CSS.

## Colors

<!-- generated:colors:start -->
| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--bg` | `oklch(96.6% 0.002 250)` | `oklch(19% 0.014 255)` | The paper, a cool light grey. In light it carries `--paper`, a faint fibre texture; ink night is plain. |
| `--surface` | `oklch(99.6% 0.001 250)` | `oklch(22% 0.015 255)` | Form cards, the footer boxes. |
| `--surface-2` | `oklch(93.4% 0.003 250)` | `oklch(16.5% 0.013 255)` | Mist: behind photo thumbnails and the home picture. |
| `--text` | `oklch(24% 0.012 255)` | `oklch(91% 0.016 88)` | Ink, and paper-coloured words at night. |
| `--text-muted` | `oklch(46% 0.012 255)` | `oklch(73% 0.016 88)` | Diluted ink: glosses, descriptions, labels. |
| `--border` | `oklch(87% 0.007 90)` | `oklch(32% 0.014 255)` | Hairlines around fields, cards and rows. |
| `--rule` | `oklch(72% 0.025 80)` | `oklch(50% 0.03 85)` | The fine rules between title words, cells and inscription columns; dotted menu leaders. |
| `--accent` | `oklch(52% 0.095 78)` | `oklch(81% 0.085 85)` | Old gold: buttons, text links, prices, dates, the chosen chip. Nothing else. |
| `--accent-text` | `oklch(99% 0.003 95)` | `oklch(19% 0.014 255)` | Text on a filled gold button (hover only). |
| `--seal` | `oklch(50% 0.17 30)` | `oklch(56% 0.16 30)` | Cinnabar: the seal, map pins, house numbers, "hot" tags. Never text, never bands. |
| `--tag` | `oklch(52% 0.21 27)` | `oklch(48% 0.17 27)` | The brand tag hanging from the top edge. The only red block on the page. |
| `--picked` | `oklch(74% 0.075 70)` | `oklch(66% 0.07 72)` | A chosen option: chips, time slots, the gold band on the home picture. |
| `--picked-text` | `oklch(99% 0.003 95)` | `oklch(17% 0.014 255)` | A chosen option: chips, time slots, the gold band on the home picture. |
<!-- generated:colors:end -->

These are not single color tokens, so they are described by hand:

| Token | Rice paper (light) | Ink night (dark) | Use |
|---|---|---|---|
| `--fan` | oklch(95.6% 0.007 90) | a soft paper-coloured radial gradient | The disc behind a round photograph (`.fan.photo`); at night it glows like a moon. |
| `--wash` | none | invert, hue-rotate, dim | Filter on ink washes and the map: grey ink by day becomes moonlit mist at night. |
| `--lotus`, `--pic` | none | dimmed | Filters that keep colour pictures quiet at night. |

Type: `--serif` EB Garamond, `--sans` Alegreya Sans. Sizes: `--fs-display` (the inscription), `--fs-h1` (26 to 34px), `--fs-h2` (24 to 30px), `--fs-h3` 1.375rem, `--fs-body` 1.0625rem, `--fs-small` 0.9375rem, `--fs-gloss` 0.875rem with `--track` 0.3em. Space: `--gutter`, `--gap`, `--sec` (section padding), `--hh` (header height). Motion: `--dur-fast` 300ms, `--dur-base` 900ms, `--dur-slow` 1800ms, `--ease`.

## Typography

- **Titles** are EB Garamond 400, sentence or title case, never bold, never uppercase, and modest in size: a split title is 24 to 34px with a little letter spacing, never a display headline. Section and page titles are split titles (below). Card and row titles use `.h3`.
- **The gloss** is the one line of small, widely tracked serif under every split title (`.gloss`): a translation, a subtitle or a place and year. One line, no full stop, muted.
- **Reading text** is Alegreya Sans 400 at 17px with line-height 1.85, muted for descriptions. Keep paragraphs short and centred only in statements and success panels.
- **Actions** are EB Garamond 500, uppercase, tracked 0.24 to 0.32em: gold outline buttons (`.btn`) and text links with a short trailing rule (`.link`).
- **Numbers** that matter (prices, years, facts, dates) are EB Garamond in gold.
- **Gold subheads** (`.subhead`, `.dish-name`, `.region`) open a block of text on inner pages: EB Garamond 500 in gold, 20 to 24px.
- **Labels** in forms and tags are Alegreya Sans 500, small, lightly tracked.

## Signature elements

1. **Split titles.** Two to four words, each in its own cell, separated by 1px vertical rules in `--rule`, centred, with the gloss line underneath (`.title > .split + .gloss`). This is the voice of the style; every section title uses it. A word that wraps to a new line loses its rule (the script adds `.line-start`). In Chinese or Japanese, one character per cell.
2. **The hero media slot.** The home page opens with a full-bleed slot (`.hero > .slide`) for the brand's film or photographs, and nothing on it but a small round pause button in the middle, a row of dots at the foot and a round scroll-down button at the lower right. The words, the buttons and the inscription wait in the next section. Without media, ink paintings stand in (`.slide.ink`: the landscape and crags, the lotus over a lake, a plum branch under the moon).
3. **Ink at the edges.** Dark, clearly outlined ink crags (`.ink-side.crag`), a plum branch in flower (`.ink-side.plum`), a line of birds and the lotus lean in from one side of a section, one per section, bleeding off the edge behind the content. They fade into mist at their foot; at night the `--wash` filter turns the ink into pale mist. One full-width wash band (`.band`) is allowed on home; never repeat the same band under every section. On phones the side pieces are hidden so they never sit behind a word.
4. **The inscription.** An optional vertical title in the welcome section under the hero (`.inscription > .vtitle`): two columns written top to bottom, read right to left, separated by a rule, with a thin vertical gloss column and the cinnabar seal at its foot. Use it once, on home.
5. **Dishes floating on the paper.** Drawn or cut-out dishes sit straight on the paper with a soft shadow (`.fan`), never in a box. Photographs of people go in a circle (`.fan.photo`); photographs of rooms and storefronts are plain rectangles without a frame (`.shot`).
6. **The hanging tag.** A red tag about 104 by 245px hangs from the top edge, flush with the left edge of the window, with the name set upright, one letter under the next (`.brand`). It shortens a little once the page scrolls. On phones it becomes a white bar with the red seal and wordmark. The small cinnabar seal (`#i-seal`) still marks the inscription and success panels.
7. **The film band and diamonds.** The story page carries one red band (`.film`) with an original cloud-scroll pattern, a diamond play button and the wordmark; the same diamond, in gold outline, marks each step of a process (`.flow .node`) and lights up in turn when the band's button is pressed.
8. **The ink-drop loader.** A drop of ink blooms and a brush circle closes around it, once per visit, then the page fades in (`.loader`).

## Layout

- Centred compositions: titles, statements and the signature-dish selector sit on the centre line; lists and forms use a 1240px page with `--gutter` margins.
- Generous vertical space (`--sec`, 80 to 148px) and ink at the edges instead of coloured section backgrounds. Inner pages open with a centred split title and its gloss (`.page-head`), then the content; long pages put the tab bar right under the title.
- Hairline cells (`.cells`) carry facts, steps and houses: content split by the same fine rules as the titles, with hairlines above and below.
- One shadow only: the soft drop shadow under floating dishes. No rounded corners except round photographs, pins and the back-to-top button. Square cards with hairline borders only where something is filled in (forms) or compared (house cards).

## Components

- **Header** (`.site-header`): no bar on desktop. The red tag hangs top left; top right holds a small solid gold tag (the main action, here "Reserve a table") and, under it, the theme toggle and the menu button. Every page link lives in the full-screen menu sheet. On phones it is a white bar: seal and wordmark left, toggle and menu right.
- **Buttons** (`.btn`): 1px gold outline, gold uppercase tracked serif, square, 52px tall (`.btn.sm` 44px). On hover the gold fills in slowly. One button per group; the second action is a `.link`.
- **Chips** (`.chip`): hairline rectangles in serif; the chosen one fills with soft gold (`--picked`). Counts sit beside them in tracked serif.
- **Hero controls** (`.hero-pause`, `.hero-dots`, `.hero-down`): small translucent ink circles with white icons, so they read on photographs and on the ink paintings alike. Pause also stops a film; reduced motion starts paused.
- **Dish reel** (`.reel`): cut-out dishes floating in a shallow arc at the top of the menu, the middle one largest and highest, a gold "02 / 13" count between two thin arrows, and the middle dish's name and sentence underneath; the priced menu follows.
- **Dish selector** (`.stage-tabs`, `.dish-tab`, `.stage-panel`): small floating dishes in a gentle arc, the chosen one lifted with a gold ring, a gold "01 / 05" count under them; the panel below holds the dish large, gloss, name, sentence, price and a link. The lotus leans in from the right edge.
- **Belief block** (`.belief`): words centred on the left half, a grey picture filling the right half with a soft gold band of words across its foot.
- **Dish stage** (`.dish-stage`, `.siblings`, `.back-box`): the dish page opens with the split title and the dish large on a pale gold patterned band, a framed "Back" box at its lower right, and a row of sibling dishes underneath; then a gold dish name on the left and the text, facts and actions on the right.
- **Article head** (`.post-head`): under the category's split title, a dark rule, one row with the date block on the left, the title and a short dek in the middle and the kind on the right, and a second dark rule.
- **Tab bar** (`.tabbar`): directly under a page title, a heavy top rule, labels split by hairlines, a fine line underneath with a dot per tab and a gold ring on the current one. Jumps to sections of a long page.
- **Menu rows** (`.dish`): name, dotted leader, gold price, one muted sentence, small tags.
- **Date blocks** (`.date`): year small and tracked over a rule, month and day in gold serif.
- **House rows** (`.region`, `.house`): a gold region heading over a dark rule, then one row per house: a rectangular photo on the left; number in cinnabar, name, gloss, address, open-now status, hours in a hairline table, a button and a link on the right.
- **Forms** (`.form-card`): a white card with a hairline border; fields have only a hairline underneath (the message box keeps a full hairline); time slots are hairline boxes that fill with soft gold; errors float under the field in a reserved space.
- **Footer**: low and white: two outlined boxes with a gold label and a gold line icon (the most used quick actions), one dark rule, a round back-to-top button and one small line with the copyright and legal links. No link columns or sign-up form; every page lives in the menu sheet.

## Do's and Don'ts

### Do

- Keep every page below the hero mostly paper. One piece of ink per section, at a side, is enough.
- Keep gold for actions, prices, dates, subheads and chosen options; keep cinnabar seal-sized and the red tag the only red block.
- Write titles as two to four short words and give each one a gloss.
- Let dishes float on the paper with space around them.
- Keep both themes equally quiet: ink night is deep blue-black with paper-coloured words, never pure black and never neon gold.

### Don't

- No bold titles, no uppercase titles, no gradients on text, no drop shadows, no glossy buttons.
- No red buttons or red text, and no red band apart from the story's one film band; gold fills only for chosen options, the top-right tag, a lit step and the hover state.
- No words, buttons or titles over the hero media.
- No photographs of dishes on busy tables cropped into rectangles; no borders or shadows around rectangular photos.
- No dragons, lanterns, fans or knots used as clip-art decoration, no fake calligraphy fonts, and no random characters used as ornament. Use real words, written by the user, in a real CJK font.
- No steamer baskets, logos or artwork copied from a real restaurant.

## Voice

Quiet, exact and warm. Short sentences that say what happens: who folds, how many pleats, how long it steams, when the room opens. Numbers beat adjectives ("eighteen pleats", "five minutes"). No exclamation marks, no superlatives, no "authentic", "world-famous" or "best". Glosses are a few words in title or sentence case without a full stop: "Folded at the window", "By the river, since 1979".
