---
# Values below are generated from references/tokens (W3C DTCG 2025.10): edit the tokens, then run the generator. name and description are written by hand.
version: alpha
name: "Tidelark"
description: "The look rests on three moves: a page that changes colour as you move through it, a tall narrow serif that does all the talking in headlines, and a heavy grotesk wordmark that is the only loud piece of sans."
colors:
  primary: "{colors.palette.lime-880}"
  on-primary: "{colors.palette.lime-160}"
  surface: "{colors.palette.neutral-935}"
  on-surface: "{colors.light.gi}"
  palette:
    amber-220: "oklch(22% 0.05 60)"
    amber-790: "oklch(79% 0.145 70)"
    amber-820: "oklch(82% 0.14 70)"
    amber-860: "oklch(86% 0.07 45)"
    blue-870: "oklch(87% 0.05 230)"
    cyan-310: "oklch(31% 0.055 205)"
    cyan-940: "oklch(94% 0.025 190)"
    green-370: "oklch(37% 0.07 150)"
    green-880: "oklch(88% 0.07 150)"
    indigo-200: "oklch(20% 0.03 250)"
    indigo-300-a25: "oklch(30% 0.05 250 / 0.25)"
    indigo-580: "oklch(58% 0.17 255)"
    indigo-860: "oklch(86% 0.045 245)"
    indigo-910: "oklch(91% 0.02 250)"
    indigo-920: "oklch(92% 0.02 250)"
    lime-160: "oklch(16% 0.02 117)"
    lime-210: "oklch(21% 0.035 100)"
    lime-230: "oklch(23% 0.045 117)"
    lime-880: "oklch(88% 0.16 117)"
    lime-890: "oklch(89% 0.16 117)"
    lime-950: "oklch(95% 0.09 106)"
    lime-970: "oklch(97% 0.095 106)"
    neutral-100: "oklch(10% 0 0)"
    neutral-115: "oklch(11.5% 0.004 286)"
    neutral-120: "oklch(12% 0 0)"
    neutral-130: "oklch(13% 0.004 286)"
    neutral-140: "oklch(14% 0.01 30)"
    neutral-145: "oklch(14.5% 0.004 286)"
    neutral-150: "oklch(15% 0 0)"
    neutral-160: "oklch(16% 0 0)"
    neutral-210: "oklch(21% 0 0)"
    neutral-210-2: "oklch(21% 0.005 250)"
    neutral-920: "oklch(92% 0 0)"
    neutral-930: "oklch(93% 0.003 286)"
    neutral-935: "oklch(93.5% 0 0)"
    neutral-940: "oklch(94% 0.003 286)"
    neutral-960: "oklch(96% 0.015 275)"
    neutral-980-a92: "oklch(98% 0 0 / 0.92)"
    neutral-990: "oklch(99% 0 0)"
    neutral-1000: "oklch(100% 0 0)"
    orange-550: "oklch(55% 0.21 28)"
    orange-630: "oklch(63% 0.2 32)"
    purple-230: "oklch(23% 0.1 315)"
    purple-860: "oklch(86% 0.06 300)"
    purple-890: "oklch(89% 0.035 305)"
    violet-150: "oklch(15% 0.045 285)"
    yellow-930: "oklch(93% 0.04 95)"
  light:
    gb: "{colors.palette.neutral-1000}"
    gi: "{colors.palette.neutral-130}"
    bad: "{colors.palette.orange-550}"
  dark:
    gb: "{colors.palette.neutral-145}"
    gi: "{colors.palette.neutral-940}"
    bad: "{colors.palette.orange-550}"
typography:
  display:
    fontFamily: "Libre Caslon Condensed"
    fontSize: 184px
  h1:
    fontFamily: "Libre Caslon Condensed"
    fontSize: 128px
  h2:
    fontFamily: "Libre Caslon Condensed"
    fontSize: 64px
  h3:
    fontFamily: "Libre Caslon Condensed"
    fontSize: 28px
  body:
    fontFamily: "Schibsted Grotesk"
    fontSize: 18px
  small:
    fontFamily: "Schibsted Grotesk"
    fontSize: 12px
rounded:
  card: 24px
  control: 999px
  media: 24px
  panel: 12px
  pill: 999px
spacing:
  "1": 4px
  "2": 8px
  "3": 12px
  "4": 16px
  "5": 24px
  "6": 32px
  "7": 42px
  "8": 64px
  "9": 96px
  "10": 150px
---

## Overview

The look rests on three moves: a page that changes colour as you move through it, a tall narrow serif that does all the talking in headlines, and a heavy grotesk wordmark that is the only loud piece of sans. Everything else is small, quiet and rounded.

## Colors

<!-- generated:colors:start -->
<!-- generated:colors:end -->

- **Grounds.** A ground is a pair of colours, `--gb` (background) and `--gi` (ink), set by `data-ground` on a view, a section or the footer. Nine are defined: `paper` white on near-black ink, `ink` near-black (11.5 percent lightness) with off-white text, `mist` 93.5 percent grey, `lime` a chartreuse (88 percent, chroma 0.16, hue 117) with dark olive text, `plum` a deep violet (23 percent) with lavender text, `tangerine` a warm orange (79 percent), `butter` a pale yellow (97 percent), `night` a blue-black navy (15 percent) and `sea` a dark teal (31 percent). In the dark theme the light grounds become deep tinted versions of themselves (`lime` turns olive-black with chartreuse text, `tangerine` turns brown-black with orange text), while `ink`, `plum`, `night` and `sea` stay as they are.
- **Text tones.** Second lines use the current ink at 58 percent (`.mut`); hairlines use it at 14 to 16 percent; pills, form fields and job rows are tinted with it at 7 to 13 percent. Nothing else carries colour, so one ground recolours every component on it.
- **Error.** `--bad`, a red at 55 percent lightness, mixed with the ink so it stays legible on every ground.
- **Radius.** 24px for every picture and card (`--r`), 16px for staff-quote cards, 12px for job rows and the success panel, 8px for form fields, 999px for pills and buttons.
- **Shadows.** None in the interface. Only the drawn phone screens inside picture tiles cast a soft shadow.
- **Spacing.** Page margin `--gut` runs from 20px on phones to 42px at 1440; content stops at 1356px. Sections (`.chapter`) breathe 72 to 150px top and bottom; headline blocks (`.state`) 64 to 128px.

## Typography

- **Libre Caslon Condensed**, weight 400 only, for every headline: `.d1` 184px at 1440 (case and contact titles, line-height 1, -0.02em), `.d2` 128px (studio, careers, article and legal titles), `.d3` 64px (home, services, work and journal statements, line-height 1.1), `.d4` 46px. The giant stat list on the studio page and the marquee band use the same face. Headlines are centred and balanced (`text-wrap: balance`), and they scale down with the viewport to 64, 50 and 34px on phones.
- **Schibsted Grotesk** for the rest: 18px body at line-height 1.55, sans display sizes `.h44` 44px, `.h36` 36px and `.h28` 28px (all -0.025 to -0.01em, line-height 1.1 to 1.16) for statements that should feel spoken rather than titled, `.h23` 23px for small headings, 14 to 16px for card descriptions and rows.
- **Labels** (`.lbl`): 12px capitals with 0.11em tracking, in the grotesk, never a monospace. Used for section names, pills, tags, dates and breadcrumbs.
- **The wordmark** is the company name in Schibsted Grotesk 900 inside an SVG `<symbol>`, stretched with `textLength` to exactly the content width (1356px), so it is the widest and heaviest thing on the page. The same symbol shrinks to 132px in the header centre.

## Layout

- **Header.** A 50px sticky bar in three columns: three pills on the left, the small wordmark or a news ticker in the centre, three pills and the theme button on the right. It is transparent over the page, takes the current ground once scrolled, slides away on the way down and returns on the way up. Below 900px it becomes the small wordmark on the left and a two-line menu button on the right.
- **Big wordmark.** On the home, work and journal views (`data-mark="big"`) the full-width wordmark sits directly under the header and the ticker shows in the centre; elsewhere the small wordmark replaces it.
- **Centred heads.** Most pages open with a centred serif headline and one pill button under it, then a rule and a breadcrumb row. Case studies, articles and jobs add a grey sub-line under the title.
- **Grids.** Recent work, journal cards and related items use four equal columns with 24px gutters and 40px rows. The work wall is a 12-column collage: big card across 8 columns, small card across 4, small card across 4 dropped lower, big card across 7 offset by one column, repeating. Grid mode makes every card a 3-column square.
- **Two columns.** Case text, service rows and the studio page use a left heading and right text (`.split`), or text beside a pair of pictures stepped down from each other (`.stack2`, `.pair`).
- **Full bleed.** Case heroes run to 1440px wide; everything else stays inside the margin.

## Signature elements

1. **Pages that repaint.** Every view and section names a ground. With motion allowed, sections drop their own background and the body changes colour as each one reaches the middle of the screen, over 700ms. With reduced motion each section simply paints its own ground.
2. **The giant fitted wordmark** under tiny pills, only on the three index pages.
3. **Condensed serif headlines, centred**, at three steps (184, 128, 64px), never bold.
4. **Rounded loops.** 24px rounded pictures that drift slowly, with a 32px pause button in the corner, and an 84px white play button over the case hero.
5. **The collage wall with spotlight hover.** Hovering one card fades the others to a third of their strength and to grey; a Collage/Grid switch sits opposite the filters.
6. **The reversed footer.** The footer takes the last section's ground and swaps it, so a page that ends dark has a light footer and the other way round.

## Components

- **Pills** (`.pill`): 24px tall, 10px side padding, tracked 12px capitals on a 13 percent tint, filled with the ink when current (`aria-current` or `aria-pressed`). An invisible hit area makes each one 44px tall.
- **Buttons** (`.btn`): 44px pill in the ink colour with the ground as text and an arrow that moves 6px further on hover. Contact routes use larger capital pills (`.cpill`).
- **Work card**: a rounded picture, the client name as the link (the whole card is clickable through a stretched link), a one-line description in grey and a `# Category` tag.
- **Journal card**: a type tag and reading time over a square picture, then the title with its deck in grey on one line.
- **Spec tile**: in a case study, a rounded card in the reversed ground with the client name in the serif, three colour dots and a large "Aa", standing in for an identity sheet.
- **Stat list**: four rows of 184px serif in faded ink that turns full ink on hover, each with a short note at the right; rows can link to sections.
- **Accordions**: rows with a thin plus in a circle that turns 45 degrees when open.
- **Job rows**: 56px rounded rows on a tint with title, type, discipline and location in four columns.
- **Staff quotes**: four pastel cards (peach, sky, lilac, mint) with dark text, the quote at the top and a tracked label at the bottom.
- **Studio clocks**: city name with the local time in a tracked label beside it, the address and phone in small text.
- **Forms**: labels above grey-tinted 44px fields with 8px corners; errors float under the field in a reddish ink; success replaces the form with a tinted panel and a "Send another" button.

## Do's and Don'ts

### Do

- Give every page and every section a ground, and alternate light and dark often enough that the repaint is felt.
- Keep headlines in the serif at 400 and centre them; let sans statements carry longer sentences.
- Show work big and rounded, with one strong subject per picture.
- Keep labels short, tracked and in capitals.
- Let the footer be the page's colours reversed.

### Don't

- Don't set headlines in bold, italic or the grotesk.
- Don't add borders, shadows or boxes around cards; the picture is the card.
- Don't put the big wordmark on every page; it marks the index pages only.
- Don't use more than one bright ground in a row; follow a bright section with a quiet one.
- Don't use square corners on pictures, or monospace for labels.

## Voice

Warm, plain and specific. Short sentences with real details (a stopwatch on a car deck, a kettle in the prototype kit), a little dry humour, no buzzwords. Headlines read like a line someone would say out loud. Calls to action are two or three words: "Brief us", "Jump to hiring", "Open the journal".
