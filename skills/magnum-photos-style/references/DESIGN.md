---
# Values below are generated from references/tokens (W3C DTCG 2025.10): edit the tokens, then run the generator. name and description are written by hand.
version: alpha
name: "Tidemark"
description: "A white page, a black square wordmark, thin light text links, one wide photograph at the top of the page with a short caption centred under it, rows of pictures that keep their own shapes, small petrol-teal capitals and teal hairline buttons, and a black letter bar fixed to the bottom of the window."
colors:
  primary: "{colors.light.accent}"
  on-primary: "{colors.light.bg}"
  surface: "{colors.light.surface}"
  on-surface: "{colors.light.text}"
  palette:
    cyan-500: "oklch(50% 0.07 197)"
    cyan-500-a50: "oklch(50% 0.07 197 / 0.5)"
    cyan-750: "oklch(75% 0.07 197)"
    cyan-750-a50: "oklch(75% 0.07 197 / 0.5)"
    neutral-0: "oklch(0% 0 0)"
    neutral-0-a0: "oklch(0% 0 0 / 0)"
    neutral-0-a45: "oklch(0% 0 0 / 0.45)"
    neutral-0-a50: "oklch(0% 0 0 / 0.5)"
    neutral-0-a55: "oklch(0% 0 0 / 0.55)"
    neutral-60: "oklch(6% 0 0)"
    neutral-80: "oklch(8% 0 0)"
    neutral-90: "oklch(9% 0 0)"
    neutral-120: "oklch(12% 0 0)"
    neutral-140: "oklch(14% 0 0)"
    neutral-150: "oklch(15% 0 0)"
    neutral-160: "oklch(16% 0 0)"
    neutral-200: "oklch(20% 0 0)"
    neutral-210: "oklch(21% 0.004 250)"
    neutral-230: "oklch(23% 0.006 250)"
    neutral-230-2: "oklch(23% 0.014 285)"
    neutral-230-3: "oklch(23% 0.016 165)"
    neutral-240: "oklch(24% 0.012 40)"
    neutral-240-2: "oklch(24% 0.012 85)"
    neutral-260: "oklch(26% 0 0)"
    neutral-280: "oklch(28% 0 0)"
    neutral-300: "oklch(30% 0 0)"
    neutral-450: "oklch(45% 0 0)"
    neutral-470: "oklch(47% 0.003 20)"
    neutral-560: "oklch(56% 0 0)"
    neutral-680: "oklch(68% 0 0)"
    neutral-700: "oklch(70% 0 0)"
    neutral-720: "oklch(72% 0 0)"
    neutral-730: "oklch(73% 0 0)"
    neutral-900: "oklch(90% 0 0)"
    neutral-940: "oklch(94% 0 0)"
    neutral-945: "oklch(94.5% 0.004 250)"
    neutral-945-2: "oklch(94.5% 0.014 285)"
    neutral-950: "oklch(95% 0.014 40)"
    neutral-960: "oklch(96% 0 0)"
    neutral-960-2: "oklch(96% 0.003 250)"
    neutral-965: "oklch(96.5% 0 0)"
    neutral-965-2: "oklch(96.5% 0.014 85)"
    neutral-980: "oklch(98% 0 0)"
    neutral-990: "oklch(99% 0 0)"
    neutral-1000: "oklch(100% 0 0)"
    orange-500: "oklch(50% 0.2 27)"
    orange-720: "oklch(72% 0.16 28)"
    orange-800: "oklch(80% 0.12 30)"
    teal-940: "oklch(94% 0.02 165)"
    yellow-760: "oklch(76% 0.06 75)"
  light:
    bg: "{colors.palette.neutral-1000}"
    surface: "{colors.palette.neutral-965}"
    text: "{colors.palette.neutral-150}"
    text-muted: "{colors.palette.neutral-450}"
    head: "{colors.palette.neutral-470}"
    faint: "{colors.palette.neutral-700}"
    border: "{colors.palette.neutral-900}"
    accent: "{colors.palette.cyan-500}"
    accent-line: "{colors.palette.cyan-500-a50}"
    solid: "{colors.palette.neutral-150}"
    solid-text: "{colors.palette.neutral-1000}"
    mark: "{colors.palette.neutral-0}"
    mark-text: "{colors.palette.neutral-1000}"
    bar: "{colors.palette.neutral-0}"
    bar-text: "{colors.palette.neutral-980}"
    bar-muted: "{colors.palette.neutral-700}"
    bar-line: "{colors.palette.neutral-300}"
    wall: "{colors.palette.neutral-960-2}"
    tint-1: "{colors.palette.neutral-945}"
    tint-2: "{colors.palette.neutral-965-2}"
    tint-3: "{colors.palette.teal-940}"
    tint-4: "{colors.palette.neutral-950}"
    tint-5: "{colors.palette.neutral-945-2}"
    error: "{colors.palette.orange-500}"
    focus: "{colors.palette.neutral-150}"
  dark:
    bg: "{colors.palette.neutral-140}"
    surface: "{colors.palette.neutral-200}"
    text: "{colors.palette.neutral-940}"
    text-muted: "{colors.palette.neutral-730}"
    head: "{colors.palette.neutral-720}"
    faint: "{colors.palette.neutral-560}"
    border: "{colors.palette.neutral-280}"
    accent: "{colors.palette.cyan-750}"
    accent-line: "{colors.palette.cyan-750-a50}"
    solid: "{colors.palette.neutral-940}"
    solid-text: "{colors.palette.neutral-120}"
    mark: "{colors.palette.neutral-960}"
    mark-text: "{colors.palette.neutral-80}"
    bar: "{colors.palette.neutral-60}"
    bar-text: "{colors.palette.neutral-960}"
    bar-muted: "{colors.palette.neutral-680}"
    bar-line: "{colors.palette.neutral-260}"
    wall: "{colors.palette.neutral-210}"
    tint-1: "{colors.palette.neutral-230}"
    tint-2: "{colors.palette.neutral-240-2}"
    tint-3: "{colors.palette.neutral-230-3}"
    tint-4: "{colors.palette.neutral-240}"
    tint-5: "{colors.palette.neutral-230-2}"
    error: "{colors.palette.orange-720}"
    focus: "{colors.palette.neutral-940}"
typography:
  display:
    fontFamily: "Spectral"
    fontSize: 3.5rem
  h1:
    fontFamily: "Spectral"
    fontSize: 2.5rem
  h2:
    fontFamily: "Spectral"
    fontSize: 1.5rem
  h3:
    fontFamily: "Spectral"
    fontSize: 0.9375rem
  body:
    fontFamily: "Public Sans"
    fontSize: 1rem
  small:
    fontFamily: "Public Sans"
    fontSize: 0.8125rem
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
  "10": 120px
---

## Overview

The look in one sentence: a white page, a black square wordmark, thin light text links, one wide photograph at the top of the page with a short caption centred under it, rows of pictures that keep their own shapes, small petrol-teal capitals and teal hairline buttons, and a black letter bar fixed to the bottom of the window.

The page behaves like a picture agency's light table. The interface is black, white and grey with one quiet petrol teal; every other colour belongs to a photograph.

## Colors

All values live as CSS custom properties on `:root` in `assets/template.html`, and as W3C design tokens in `references/tokens/`. Change them there, never inline. Light is the default and follows the system setting; dark is complete behind the toggle.

<!-- generated:colors:start -->
| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--bg` | `oklch(100% 0 0)` | `oklch(14% 0 0)` | the page |
| `--surface` | `oklch(96.5% 0 0)` | `oklch(20% 0 0)` | behind pictures while they load |
| `--text` | `oklch(15% 0 0)` | `oklch(94% 0 0)` | titles, links, body |
| `--text-muted` | `oklch(45% 0 0)` | `oklch(73% 0 0)` | intros, labels, deks |
| `--head` | `oklch(47% 0.003 20)` | `oklch(72% 0 0)` | section titles between hairlines |
| `--faint` | `oklch(70% 0 0)` | `oklch(56% 0 0)` | the photographer's name under a card, credits, counts |
| `--border` | `oklch(90% 0 0)` | `oklch(28% 0 0)` | hairlines, filter rules, option outlines |
| `--accent` | `oklch(50% 0.07 197)` | `oklch(75% 0.07 197)` | kickers, outline buttons, links in facts, the active tab's underline |
| `--accent-line` | `oklch(50% 0.07 197 / 0.5)` | `oklch(75% 0.07 197 / 0.5)` | the 1px border of outline buttons |
| `--solid` | `oklch(15% 0 0)` | `oklch(94% 0 0)` | the solid button: Add to cart, Apply, Checkout and the Learn pages only |
| `--solid-text` | `oklch(100% 0 0)` | `oklch(12% 0 0)` | the solid button: Add to cart, Apply, Checkout and the Learn pages only |
| `--mark` | `oklch(0% 0 0)` | `oklch(96% 0 0)` | the square wordmark: it inverts with the theme |
| `--mark-text` | `oklch(100% 0 0)` | `oklch(8% 0 0)` | the square wordmark: it inverts with the theme |
| `--bar` | `oklch(0% 0 0)` | `oklch(6% 0 0)` | the letter bar and the footer |
| `--bar-text` | `oklch(98% 0 0)` | `oklch(96% 0 0)` | the letter bar and the footer |
| `--bar-muted` | `oklch(70% 0 0)` | `oklch(68% 0 0)` | the letter bar and the footer |
| `--bar-line` | `oklch(30% 0 0)` | `oklch(26% 0 0)` | the letter bar and the footer |
| `--wall` | `oklch(96% 0.003 250)` | `oklch(21% 0.004 250)` | the ground behind prints |
| `--tint-1` | `oklch(94.5% 0.004 250)` | `oklch(23% 0.006 250)` | workshop cards on the Learn pages only |
| `--tint-2` | `oklch(96.5% 0.014 85)` | `oklch(24% 0.012 85)` | workshop cards on the Learn pages only |
| `--tint-3` | `oklch(94% 0.02 165)` | `oklch(23% 0.016 165)` | workshop cards on the Learn pages only |
| `--tint-4` | `oklch(95% 0.014 40)` | `oklch(24% 0.012 40)` | workshop cards on the Learn pages only |
| `--tint-5` | `oklch(94.5% 0.014 285)` | `oklch(23% 0.014 285)` | workshop cards on the Learn pages only |
| `--error` | `oklch(50% 0.2 27)` | `oklch(72% 0.16 28)` | field errors only |
<!-- generated:colors:end -->

The teal is the only colour in the magazine interface: 11px capitals, outline buttons and their hairlines, links inside facts. There is no red anywhere except field errors. The pale tints belong only to the Learn pages' cards; the page itself stays white.

## Typography

Measure against the scale below; most mistakes in this style are type that is too big, too heavy or too tightly spaced.

- **Public Sans** (variable, 100 to 900) runs the interface at **300**: navigation (16px), body, intros, card titles, buttons. 400 for small labels and the solid button, 500 for the tiny capitals on Learn cards, 700 for the name in the phone header, 800 for the name inside the square.
- **Spectral** (300, 400 and 400 italic) is the book voice, almost always at 300: page titles in capitals (`.caps`, 34px, 0.05em), section titles (`.sec-title`, 24px capitals in `--head` between hairlines), a photographer's name (`.ph-name`, 50px, upper and lower case), big centred quotes (`.quote`, 34px, 0.05em), the giant initials of the index (68px), biographies and long reading (18px, line-height 1.75, a 720px column).
- Caption title under a large picture (`.title`): Public Sans 300, 30px, 0.025em. Story and page titles in the sans (`.h1`): 40px. Learn titles (`.big`, `.big2`): 56px and 48px, left-aligned.
- Kicker (`.kicker`): 11px, weight 400, 0.2em, capitals, in `--accent`. One per caption, naming the section ("ARTS & CULTURE", "NEWS", "SIGNED PRINT").
- Card title (`.card-title`): 15px, 300, 0.025em. The name under it (`.by`) is 13px in `--faint`, set well below the title.
- Labels (`.label`): 11px capitals in `--text-muted`. Credits (`.credit`): 12px in `--faint`: "Place, year. © Photographer / Agency".
- Buttons: 11px capitals with 2px letter-spacing at 300.

## Layout

- **The page is white and open.** Content sits in a 1260px column (`.wrap`) with a 16 to 32px gutter. The opening photograph sits in that column too, about 30px below the header; only the reel on a photographer's page, the Learn cover and the black bars run edge to edge. On phones the opening photograph goes edge to edge at 3:2.
- **Centred captions.** Under every large photograph: kicker, title (underlined with a hairline on the opening picture), name, centred, 22px below the image.
- **Rows of cards.** Four across in sideways strips with thin chevrons outside the row, two and a bit on tablets, one and a quarter on phones; a section title above and an outline "All …" button centred below.
- **One height, many shapes.** In strips and small grids the card pictures share a fixed height (200px, 220px, 170px on phones) and keep their own width.
- **The archive.** The full story list (`.list`) is three columns of left-aligned cards about 330px wide with 70px between them, pictures at the column width and their own height, so rows end raggedly; nine at a time with "Load more". On phones each card becomes a row: picture left, words right.
- **The essay.** A story is a sequence in a 720px column: paragraphs, a big centred quote, a sans subheading under a short rule, then one picture at a time at its own proportions with its credit. On phones pictures run edge to edge. It ends with a "Next story" link under a vertical rule and five text-only cards under "Explore more".
- **Section titles** (`.sec-title`) are always centred between two hairlines.
- Sections are 64 to 120px apart. Radius is 0 everywhere except round portraits.

## Elevation & Depth

- Pictures sit on white with nothing around them: no border, no rounded corner, no hover darkening (a 10 to 14% fade at most).
- Prints sit on a cool pale grey: a white border, a soft drop shadow, no frame. Choosing a black or oak frame on the print page draws the frame.
- Black appears in the square wordmark, the letter bar and the footer. Dark mode flips the square to paper white and keeps the bar and footer black, with a hairline above the footer.

## Signature elements

Keep all six; they are what makes the style recognisable.

1. **The black square wordmark.** A 64px square in `--mark`, the name in white 13px 800-weight capitals, flush left at the bottom on two lines (`<span>Tide</span><span>mark</span>`). It inverts in dark mode. On phones the header is a menu button and the name in bold instead.
2. **One wide photograph at the top, words underneath.** The home page opens with a single picture in the page column, as tall as the window allows, with nothing written on it; the caption waits underneath: teal kicker, light title with a hairline underline, faint name.
3. **Pictures keep their shape.** In strips thumbnails share a height, never a crop ratio; in the archive they take the column width at their own height; in an essay each picture stands alone. Never force square or 3:2 crops on cards.
4. **The photographers index.** Round black-and-white portraits in a loose grid, interleaved with the initials set huge in the light serif, an A to Z bar above (letters without anyone stay faint). On phones a two-column list of small portraits and names.
5. **The photographer page.** A small round portrait beside a 50px serif name, with thin arrows to the previous and next photographer at the far edges; two teal outline buttons; grey share icons; three light tabs; a full-width reel of pictures at one height; a big centred quote with a faint "– Name"; facts behind a vertical rule beside a narrow serif biography; "Selected works" with a card beside a large picture.
6. **The black letter bar.** A 48px black bar fixed to the bottom of the window: "Stay in touch" on the left, "Enter your email address:" and an underlined field with an arrow on the right, a close button at the far right that hides it for good. On phones it shrinks to "Stay in touch" and the close button; tapping the title opens the field.

## Components

- **Header:** the square, thin 16px text links with a 1px underline for the current page, a 40px hairline divider before a secondary link (Licensing), and "Cart (n)" and the theme toggle on the right. Links fold into a full-screen menu (`<dialog>`) when they do not fit or under 900px.
- **Buttons (`.btn`):** a 1px teal hairline at 50%, teal text, no fill, 11px capitals with 2px letter-spacing at 300, square corners: "All stories", "Open story", "Available for work", "Load more", "Back to the front page". **`.btn.solid`** (black) is only for buying and applying: Add to cart, Checkout, Send application, and the Learn pages' calls to action. **`.btn.on-photo`** is the small white button on the Learn cover.
- **Filters:** borderless selects between thin vertical rules (`.filters`), under a centred section title. Text tabs (`.tab`) for kinds of prints and workshops, the pressed one underlined in teal.
- **Share icons (`.share`):** small grey line icons (copy link, email) under a title. No social network logos.
- **Story head:** teal kicker, 40px light title, a grey dek, the faint byline and the share icons, all centred; then the opening picture in the column with its credit.
- **Profile facts (`.pfacts`):** "b. 1979, Cork", "Based in …", status and a teal "Available for commissions" link in 13px, held by a 1px vertical rule on the left.
- **Learn:** a full-width cover photograph with a 56px white title, a line of text and a white button on it, lower left; image-and-text splits that alternate sides with 48px light titles and black buttons; "Workshops" as a 48px left-aligned title with tabs on the right, then tall pale cards four across (`.wcard`): tiny capitals "PLACE • DATES", the title, the photographer in grey, availability at the bottom.
- **Workshop page:** a breadcrumb strip under a hairline, the picture beside an info panel whose title and photographer share one 30px size in black and grey, then dates, place, leader, places and fee between hairlines, and a black "Apply" button.
- **Framed print (`.wall` > `.framed`):** the photographer's name in tiny capitals at the top left of the ground; the print's width follows its ratio (`--r`).
- **Options (`.opt`):** stacked radio rows with hairline borders; the checked row gets a black outline.
- **Fields:** a label in small capitals, a borderless input with a 1px bottom rule (textareas get a full hairline box). Errors float in the 28px reserved under each field. Success replaces the form with a teal-outlined panel that repeats what was sent.
- **Viewer (`#viewer`):** a full-screen black `<dialog>` with one picture, a counter, a credit and arrow buttons; arrow keys move.
- **Footer:** four columns of light links under tiny grey capitals, then a hairline, the copyright and legal links in tiny capitals on the left and grey line icons (email, back to top) on the right.

## Do's and Don'ts

- Do give one photograph the width of the column at the top, with the words under it. Don't put text, gradients or buttons on photographs, except the Learn cover's title.
- Do keep thumbnails in their own proportions. Don't crop everything to one ratio.
- Do use teal for kickers and outline buttons only. Don't introduce red, and don't use solid black buttons outside buying, applying and Learn.
- Do keep type light: 300 almost everywhere, generous letter-spacing on capitals. Don't set titles bold or tight.
- Do credit every photograph ("Place, year. © Name / Agency").
- Don't use emoji, icon fonts, social network logos, rounded corners or glass effects.

## Voice

Factual, calm and specific, like a picture desk writing captions: who, where, when, what happened. Titles say what the story is about ("The Salt Rakers of the Lagoon"), not how it should make you feel. Deks are one or two sentences with a fact in them. Quote people in their own words. No "stunning", "iconic", "powerful", "breathtaking", exclamation marks or em dashes. Credits always name the photographer.
