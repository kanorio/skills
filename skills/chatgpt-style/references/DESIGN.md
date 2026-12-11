---
# Values below are generated from references/tokens (W3C DTCG 2025.10): edit the tokens, then run the generator. name and description are written by hand.
version: alpha
name: "Nookwright"
description: "Near-black product pages with white type, an ask bar at the centre, inverse pill buttons and soft gradient squares holding white interface chips."
colors:
  primary: "{colors.dark.accent}"
  on-primary: "{colors.dark.accent-text}"
  surface: "{colors.dark.surface}"
  on-surface: "{colors.dark.text}"
  palette:
    gray-1000: "oklch(100% 0 0)"
    gray-1000-a6: "oklch(100% 0 0 / 0.06)"
    gray-1000-a10: "oklch(100% 0 0 / 0.1)"
    gray-1000-a18: "oklch(100% 0 0 / 0.18)"
    gray-0-a5: "oklch(0% 0 0 / 0.05)"
    gray-0-a10: "oklch(0% 0 0 / 0.1)"
    gray-0-a16: "oklch(0% 0 0 / 0.16)"
    gray-0-a50: "oklch(0% 0 0 / 0.5)"
    gray-0: "oklch(0% 0 0)"
    gray-250: "oklch(25% 0 0)"
    gray-300: "oklch(30% 0 0)"
    gray-340: "oklch(34% 0 0)"
    gray-160: "oklch(16% 0 0)"
    gray-210: "oklch(21% 0 0)"
    gray-310: "oklch(31% 0 0)"
    gray-380: "oklch(38% 0 0)"
    gray-470: "oklch(47% 0 0)"
    gray-740: "oklch(74% 0 0)"
    gray-860: "oklch(86% 0 0)"
    gray-900: "oklch(90% 0 0)"
    gray-930: "oklch(93% 0 0)"
    gray-960: "oklch(96% 0 0)"
    gray-975: "oklch(97.5% 0 0)"
    blue-640: "oklch(64% 0.18 256)"
    blue-540: "oklch(54% 0.2 262)"
    green-760: "oklch(76% 0.19 150)"
    blue-680: "oklch(68% 0.17 248)"
    amber-820: "oklch(82% 0.16 78)"
    red-680: "oklch(68% 0.2 28)"
    green-600: "oklch(60% 0.16 150)"
    blue-560: "oklch(56% 0.19 255)"
    amber-700: "oklch(70% 0.16 60)"
    red-590: "oklch(59% 0.21 28)"
    blue-780: "oklch(78% 0.1 236)"
    cyan-860: "oklch(86% 0.09 215)"
    blue-720: "oklch(72% 0.14 255)"
    violet-640: "oklch(64% 0.17 285)"
    pink-780: "oklch(78% 0.12 350)"
    orange-840: "oklch(84% 0.11 60)"
    green-860: "oklch(86% 0.07 165)"
    purple-820: "oklch(82% 0.08 315)"
    cyan-940: "oklch(94% 0.035 200)"
    cyan-880: "oklch(88% 0.055 200)"
  light:
    bg: "{colors.palette.gray-1000}"
    bg-deep: "{colors.palette.gray-1000}"
    surface-deep: "{colors.palette.gray-960}"
    surface: "{colors.palette.gray-960}"
    surface-2: "{colors.palette.gray-930}"
    surface-3: "{colors.palette.gray-900}"
    sidebar: "{colors.palette.gray-975}"
    text: "{colors.palette.gray-160}"
    text-soft: "{colors.palette.gray-380}"
    text-muted: "{colors.palette.gray-470}"
    border: "{colors.palette.gray-0-a10}"
    border-strong: "{colors.palette.gray-0-a16}"
    hover: "{colors.palette.gray-0-a5}"
    accent: "{colors.palette.gray-160}"
    accent-text: "{colors.palette.gray-1000}"
    signal: "{colors.palette.blue-540}"
    error: "{colors.palette.red-590}"
    word-1: "{colors.palette.green-600}"
    word-2: "{colors.palette.blue-560}"
    word-3: "{colors.palette.amber-700}"
    word-4: "{colors.palette.red-590}"
    scrim: "{colors.palette.gray-0-a50}"
    tint-mint: "{colors.palette.cyan-940}"
    tint-mint-strong: "{colors.palette.cyan-880}"
    tint-mint-ink: "{colors.palette.gray-160}"
    field: "{colors.palette.gray-1000}"
    bubble: "{colors.palette.gray-960}"
  dark:
    bg: "{colors.palette.gray-250}"
    bg-deep: "{colors.palette.gray-0}"
    surface-deep: "{colors.palette.gray-210}"
    surface: "{colors.palette.gray-300}"
    surface-2: "{colors.palette.gray-340}"
    surface-3: "{colors.palette.gray-380}"
    sidebar: "{colors.palette.gray-210}"
    text: "{colors.palette.gray-1000}"
    text-soft: "{colors.palette.gray-860}"
    text-muted: "{colors.palette.gray-740}"
    border: "{colors.palette.gray-1000-a10}"
    border-strong: "{colors.palette.gray-1000-a18}"
    hover: "{colors.palette.gray-1000-a6}"
    accent: "{colors.palette.gray-1000}"
    accent-text: "{colors.palette.gray-160}"
    signal: "{colors.palette.blue-640}"
    error: "{colors.palette.red-680}"
    word-1: "{colors.palette.green-760}"
    word-2: "{colors.palette.blue-680}"
    word-3: "{colors.palette.amber-820}"
    word-4: "{colors.palette.red-680}"
    scrim: "{colors.palette.gray-0-a50}"
    tint-mint: "{colors.palette.cyan-940}"
    tint-mint-strong: "{colors.palette.cyan-880}"
    tint-mint-ink: "{colors.palette.gray-160}"
    field: "{colors.palette.gray-310}"
    bubble: "{colors.palette.gray-310}"
typography:
  display:
    fontFamily: "Manrope"
    fontSize: 6.5rem
  h1:
    fontFamily: "Manrope"
    fontSize: 4rem
  h2:
    fontFamily: "Manrope"
    fontSize: 3rem
  h3:
    fontFamily: "Manrope"
    fontSize: 1.875rem
  body:
    fontFamily: "Manrope"
    fontSize: 1rem
  small:
    fontFamily: "Manrope"
    fontSize: 0.875rem
rounded:
  card: 16px
  control: 10px
  media: 24px
  panel: 28px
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
---

## Overview

Nookwright looks like a product that is already switched on. The home page is the product shell itself: a slim sidebar of line icons and labels, a near-black canvas, one plain question in the middle and a rounded ask bar under it. Around it sit marketing pages that speak in very large, tightly tracked sans headlines on the same dark canvas, with every picture drawn as a square of soft, blurred light carrying a small white piece of the interface. Buttons are pills; the primary pill is simply the inverse of the page. The site follows the visitor's system: dark by default, a complete white theme when the system is light, and one page (the ideas list) that stays on a pale mint canvas in both.

## Colors

<!-- generated:colors:start -->
| Token | Dark (default) | Light | Use |
|---|---|---|---|
| `--bg` | `oklch(25% 0 0)` | `oklch(100% 0 0)` | Charcoal canvas: product shell, overview, pricing, Buildings, sign-in. |
| `--bg-deep` | `oklch(0% 0 0)` | `oklch(100% 0 0)` | Pure black canvas of feature, safety and download pages. |
| `--surface-deep` | `oklch(21% 0 0)` | `oklch(96% 0 0)` | Cards and banners on the black canvas. |
| `--surface` | `oklch(30% 0 0)` | `oklch(96% 0 0)` | Cards, plan columns, closing banners. |
| `--surface-2` | `oklch(34% 0 0)` | `oklch(93% 0 0)` | Secondary pills, ask bar, segmented track. |
| `--surface-3` | `oklch(38% 0 0)` | `oklch(90% 0 0)` | Hover and pressed fills on grey controls. |
| `--sidebar` | `oklch(21% 0 0)` | `oklch(97.5% 0 0)` | Product sidebar. |
| `--text` | `oklch(100% 0 0)` | `oklch(16% 0 0)` | Headlines and body copy. |
| `--text-soft` | `oklch(86% 0 0)` | `oklch(38% 0 0)` | Header navigation links. |
| `--text-muted` | `oklch(74% 0 0)` | `oklch(47% 0 0)` | Supporting copy, captions, table notes. |
| `--border` | `oklch(100% 0 0 / 0.1)` | `oklch(0% 0 0 / 0.1)` | Hairlines, card outlines, accordion rules. |
| `--border-strong` | `oklch(100% 0 0 / 0.18)` | `oklch(0% 0 0 / 0.16)` | Inputs and outlined pills. |
| `--hover` | `oklch(100% 0 0 / 0.06)` | `oklch(0% 0 0 / 0.05)` | Translucent hover wash on rows and icons. |
| `--accent` | `oklch(100% 0 0)` | `oklch(16% 0 0)` | Primary pill fill: the inverse of the canvas. |
| `--accent-text` | `oklch(16% 0 0)` | `oklch(100% 0 0)` | Text on the primary pill. |
| `--signal` | `oklch(64% 0.18 256)` | `oklch(54% 0.2 262)` | Send button, links, live states. |
| `--error` | `oklch(68% 0.2 28)` | `oklch(59% 0.21 28)` | Form errors. |
| `--word-1` | `oklch(76% 0.19 150)` | `oklch(60% 0.16 150)` | First colour of the multicolour headline word. |
| `--word-2` | `oklch(68% 0.17 248)` | `oklch(56% 0.19 255)` | Second colour of the multicolour headline word. |
| `--word-3` | `oklch(82% 0.16 78)` | `oklch(70% 0.16 60)` | Third colour of the multicolour headline word. |
| `--word-4` | `oklch(68% 0.2 28)` | `oklch(59% 0.21 28)` | Fourth colour of the multicolour headline word. |
| `--scrim` | `oklch(0% 0 0 / 0.5)` | `oklch(0% 0 0 / 0.5)` | Behind drawers and the mobile menu. |
| `--tint-mint` | `oklch(94% 0.035 200)` | `oklch(94% 0.035 200)` | Canvas of the ideas page in both themes. |
| `--tint-mint-strong` | `oklch(88% 0.055 200)` | `oklch(88% 0.055 200)` | Active filter chip on the mint canvas. |
| `--tint-mint-ink` | `oklch(16% 0 0)` | `oklch(16% 0 0)` | Text on the mint canvas. |
| `--field` | `oklch(31% 0 0)` | `oklch(100% 0 0)` | Ask bar and text inputs. |
| `--bubble` | `oklch(31% 0 0)` | `oklch(96% 0 0)` | The visitor's own message in a thread. |
<!-- generated:colors:end -->

The palette is almost entirely grey. In dark there are two canvases: charcoal (`bg`) for the product shell, overview, pricing, Buildings and sign-in, and pure black (`bg-deep`) for feature, safety and download pages, where cards drop to `surface-deep`; the header stays charcoal on both. On charcoal, cards and plan columns step up one grey, the ask bar and quiet pills another; in light the same steps run from white through two cool greys. Colour appears in four controlled places only: the `signal` blue of the send button, links and live states; the four `word-*` colours that light one word of the overview display line letter by letter; the gradient pigments (`cyan-860`, `blue-780`, `blue-720`, `violet-640`, `pink-780`, `orange-840`, `green-860`, `purple-820`), which are the same in both themes because they are pictures, not interface; and the mint canvas of the ideas page. Interface chips that float on gradients are always white with near-black text, in both themes.

| Gradient field | Layers | Use |
|---|---|---|
| `--g-sky` | sky blue base, cyan glow top left, one peach-to-rose diagonal band | default on feature, safety and download pages |
| `--g-tide` | cyan glow top left, violet glow bottom right, blue to lilac base | overview default, rail cards, Buildings |
| `--g-apricot` | peach glow bottom left, rose glow top right, lilac to blue base | second field in a row, Buildings departments |
| `--g-meadow` | sage glow top left, cyan glow bottom right, sage to blue base | overview tiles, safety collage |
| `--g-dusk` | rose glow top right, peach glow bottom left, violet to rose base | Buildings: testimonial band, finance panel |

Each field also carries a blurred diagonal streak layer in `soft-light` (`.glow::after`) so the light reads as brushed, not flat. The violet mixes (tide, apricot, dusk) belong to the overview and the Buildings audience; homeowner feature pages stay on sky.

## Typography

One geometric sans, Manrope (variable, SIL OFL 1.1), sets every marketing headline, body line and button; the product shell uses the system interface font (`font-ui`) so it feels native.

| Role | Size | Weight | Tracking | Line height |
|---|---|---|---|---|
| Display (overview only) | `clamp(3rem, 1rem + 6vw, 6.5rem)` | 700 | -0.047em | 1.0 |
| H1 (every other page) | `clamp(2.5rem, 1.5rem + 3vw, 4rem)` | 500 | -0.03em | 1.02 |
| H2 | `clamp(2rem, 1.3rem + 2vw, 3rem)` | 500 | -0.03em | 1.15 |
| H3, plan names | `clamp(1.375rem, 1rem + 1.1vw, 1.875rem)` | 500 | -0.01em | 1.3 |
| H4, card titles | 1.125rem | 500 | -0.01em | 1.32 |
| App question | 1.75rem, system font | 400 | 0 | 1.25 |
| Body | 1rem | 400 | 0 | 1.6 |
| Small, nav, buttons | 0.875rem | 400 (nav), 600 (buttons) | 0 | 1.64 |

Only the overview's display line is bold; every other headline is medium weight. Eyebrows are small, regular weight and sentence case, never tracked capitals. Supporting copy is the muted grey, about 70 percent of the text's contrast.

## Layout

- Content sits in a 1200 px column with a fluid gutter (20 to 48 px); sections are separated by 72 to 136 px of space and never by rules or colour bands.
- The marketing header is 64 px, sticky and charcoal on every page, including the black ones: wordmark left, seven text links centred, controls right. Below 1060 px the links move into a full-screen menu.
- The product shell is a 260 px sidebar plus a free main area; below 860 px the sidebar becomes a drawer.
- Heroes are centred on overview, pricing, business, safety and ideas; feature and download pages split text left and a square picture right.
- Radii: 10 px for small controls and menu rows, 16 px for cards and plan columns, 24 px for gradient pictures and banners, 28 px for the ask bar, pill for every button and chip.

## Elevation & Depth

Depth comes from stepping greys, not from shadows. Cards, plan columns, rail cards and the closing banner are flat fills or hairline outlines. Shadows (`--shadow-pop`) are reserved for things that float: the ask bar, interface chips and menu cards on gradient fields, the floating sub-navigation, the ideas filter capsule and the product window mock.

## Shapes

Pills for every button, chip, filter and input; circles for the send button and icon buttons in rails; rounded squares for pictures; plus signs that rotate to a cross for every expandable row.

## Components

- **Corner controls**: theme toggle, an inverse "Log in" pill and a grey "Create account" pill, fixed top right over both layouts; the menu button joins them on narrow screens.
- **Ask bar**: 28 px radius, `field` fill, hairline, shadow; plus button left, textarea that grows to 200 px, microphone, round `signal` send button that stays faded until there is text. Starters are outlined pills under it.
- **Thread**: the visitor's message in a `bubble` pill on the right; replies as plain text with lists, a pulsing dot while thinking, a quote card (title, price, slot pills, primary pill) and small copy, rate and retry icons.
- **Sidebar**: wordmark and collapse button, icon-and-label rows 38 px tall with an external-link mark for pages that leave the product, a promo block with a full-width pill at the foot.
- **Pills**: primary (inverse fill), quiet (grey fill, hairline), ghost (text with hover wash); 44 px, or 36 px in headers and cards.
- **Product window**: a framed mock of the product with a title bar, a sidebar and a conversation, used on the overview, business and download pages.
- **Rail**: centred H2, two round arrow buttons, then a sideways row of grey cards with a gradient field at the foot holding a white card.
- **Plan column**: name, one-line purpose, price with a muted period, full-width primary pill, tick list that opens with "Everything in X, plus:", a muted note at the foot.
- **Segmented switch**: a grey capsule with two 44 px segments; the active one takes the page colour.
- **Comparison table**: sticky header row with plan names and small pills, grouped rows, ticks and dashes.
- **Accordion**: hairline rows 56 px tall with a plus; opening one closes the others and can change the picture beside it.
- **Floating sub-navigation**: a capsule with the section name and two pills that drops in once the hero has scrolled away.
- **Forms**: pill inputs 52 px tall, labels above, errors in a reserved line below, a success panel with a round badge.

## Signature elements

1. **The product as the home page.** Sidebar, one question, the ask bar. No hero image, no marketing copy above it.
2. **Gradient squares with a white interface chip.** Every illustration is a field of soft blurred light holding one small white piece of the interface: a pill label, a menu with a cursor, a short card.
3. **The multicolour word.** One short word of the overview display line, lit letter by letter in four colours.

## Do's and Don'ts

- Do keep every button a pill, and make the primary pill the inverse of the page.
- Do set inner-page headlines at medium weight with tight negative tracking; keep bold for the overview display line.
- Do draw pictures as gradient fields with interface chips, or put real product screens inside the window mock.
- Do keep plan cards, feature cards and banners flat; shadow only what floats.
- Don't add a second accent colour to the interface; colour belongs to the send button, links, the multicolour word and the pictures.
- Don't light more than one word in colour, and don't use the multicolour treatment outside the overview display line.
- Don't use tracked capitals for labels or eyebrows.
- Don't put marketing copy, a hero image or a carousel on the product home.

## Voice

Plain, warm and short. Headlines say what happens in the visitor's words ("Say what's broken. Get it fixed by a pro."), body copy gives one concrete detail per sentence (a time, a price, a step), and buttons are two or three words that start with a verb. No exclamation marks, no superlatives, no jargon.
