# Style guide: Fuji Rock Festival style

The look in one sentence: a vermilion header bar, a full-width carousel of flat geometric mountain scenes printed with a riso grain, a sticky row of line icons under it, and white and warm greige blocks with soft round corners for everything else.

## Tokens

All values live as CSS custom properties on `:root` in `assets/template.html`, and as data in `tokens.json`. Change them there, never inline.

| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--paper` | warm off-white | deep navy | page background |
| `--sheet` | white | lifted navy | the sheet on inner pages, the menu tab, cards that sit on greige |
| `--greige` / `--greige-2` | warm greige / pale greige | two lifted navies | news block, footer, menu panel, illustration ground / side card, icon bar, "more" pills, inner cards, panels |
| `--line` | greige hairline | navy hairline | separators, input borders, table rules |
| `--ink` / `--ink-2` | navy / slate | cream / pale slate | body text / leads, dates, metadata |
| `--verm` / `--on-verm` | vermilion / white | deeper vermilion / white | header bar, primary buttons, arrow caps, route numbers, the third day |
| `--verm-ink` | darker vermilion | light coral | vermilion text on paper: icon labels, alternate section titles, the footer wordmark |
| `--cobalt` / `--on-cobalt` | cobalt / white | light cobalt / navy | section titles, icons, page titles in the side card, card captions, wide buttons, pressed chips, the ticket tab, the second day |
| `--day1` | orange | orange | the first day: its badge and its timetable block |
| `--st-green`, `--st-gray`, `--st-red`, `--st-cyan`, `--st-olive`, `--st-purple`, `--st-teal` | stage colors | the same | one per stage (or hall, slope, area); white text on all but cyan, which takes navy |
| `--il-v`, `--il-p`, `--il-n`, `--il-b`, `--il-s`, `--il-g`, `--il-w` | the seven inks | the same inks, navy deeper, slate and greige darker | every illustration, tile and map |
| `--a` to `--f` | set per tile or slide | the same | which ink each part of a motif or scene takes |

Two brand colors: vermilion for the bar and for doing things, cobalt for naming things. Stage colors are a separate functional set used only for stages and their sets, so a timetable reads as a colorful grid without touching the brand pair. Navy is the text color, never a fill for big panels. Greige is the warm ground that blocks of content sit on.

## Typography

- Two families. **League Spartan** (700 and 800) sets the wordmark, the home section titles, the big numbers in the day badges and the 404 title. **Gabarito** (400 to 800) sets everything else, including page titles, headings inside pages and the tracked caps of stage bars.
- Home section titles: League Spartan 800, uppercase, 0.04em tracking, centered, 30 to 46px, cobalt or vermilion. Alternate the two colors down the home page.
- Inner pages are small and calm: the page title is the cobalt title of the side card (Gabarito 700, 18 to 20px); headings inside a page are Gabarito 700, 20px, navy, with 0.04em tracking, often led by a vermilion and cobalt line icon. There is no big headline over the content.
- Article titles: Gabarito 500, 24px, under the picture.
- Labels: Gabarito 700, 9 to 13px, uppercase, 0.02 to 0.14em tracking. Icon-bar labels in vermilion.
- Body: Gabarito 16px; inner pages and articles use a loose line-height of 2. Dates set the year a size smaller (`<small>2026.</small>11.25`).

## Spacing, layout and radius

- Content width 1240px; the inner-page sheet is 1380px. Phones keep a 16px gutter (8px for the sheet).
- Home sections sit 64 to 112px apart, each opened by a centered section title. Inner pages are a grid: a 264px side card and the content column.
- Radius by role, not one rule for everything:
  - **Pills** (999px): the "more" links, filter chips, the header outline button, small status tags.
  - **14px rounded rectangles** (`--r-control`): every solid button, from "Buy" to full-width cobalt buttons; also inner cards and featured tiles.
  - **Square, joined blocks**: the three timetable buttons under each stage on the line-up.
  - **32px**: news block, side card, menu panel, sheet corners; **6px**: thumbnails; **96px** on one corner of a full-width band (the supporters band); circles for day badges and icon chips.
- Rules are hairlines in `--line`; the line-up table uses solid rows and dashed column lines.

## Surfaces and depth

- Three surfaces stack: paper, greige blocks, white sheets and cards.
- Shadows are almost flat: the icon bar has a 3px solid greige shadow under it like a printed edge; only floating things (the menu panel, carousel arrows, the ticket tab) get the soft overlay shadow.
- Texture lives only in the illustrations. Fading shapes use the gradient fills `.gv`, `.gp`, `.gb`, `.gs`, and the `#grain` filter turns each fade into scattered dots, like a riso print. Never put grain or gradients on UI surfaces.

## Signature elements

The home page uses the first four; every inner page keeps 1, 3, 4 and 6; the line-up and timetable add 7.

1. **The vermilion bar with the menu tab.** A full-width vermilion bar: the wordmark in white, the dates and place on two tracked uppercase lines (under the wordmark on phones), an outline pill on the right, and a white tab on the right edge with a rounded bottom-left corner that hangs below the bar. Pressed, the tab turns black with a thin cross and CLOSE, and a greige panel with 32px corners floats over the page holding the site map: round icon chips, bold section names and small arrow links, then a pill bar of small links.
2. **The scene carousel.** Home opens on a full-width carousel of illustrated scenes (or the user's photos) with nothing on top of it: no headline, no card, no buttons. A row of small white dots sits at the bottom center, the current one vermilion, with a small pause button beside them.
3. **The icon bar.** A sticky greige bar with rounded ends: line icons in cobalt and vermilion, an uppercase vermilion label under each, hairline separators, the current page on white with an underline, and vermilion arrow caps at the ends when it scrolls. It sits right under the carousel at every width (right under the header on pages without one); on phones about seven icons are in view.
4. **The ticket tab.** A cobalt tab fixed to the right edge of the window on every page and every screen size: a bold ticket icon, a thin white line, and "Buy tickets" in italic, set vertically.
5. **Riso-grain geometry.** Flat shapes from a small vocabulary (two-tone peaks with snowcaps, striped half suns, scallop domes, a starburst, leaf stems, seed rows, an eye, overlapping circles, rounded bars) in seven inks, with fades that dissolve into dots. They fill the carousel, the band on top of every inner page, the tiles and the footer.
6. **The sheet.** Inner pages open on a short illustrated band; a white sheet with rounded top corners overlaps it, holding a greige side card (the cobalt page title, vermilion chevron links, a small illustration) and the content. On phones the side card folds into a pill with a vermilion circled plus.
7. **Stage colors and round day badges.** Each stage owns one functional color: a full-width bar with its name in tracked caps opens its block on the line-up, a table of names follows with a column per day, and three square blocks (orange, cobalt, vermilion) joined in a row link to that day's timetable. The timetable's column heads are filled with the same colors and every set is tinted to match. Days are round badges, a big number over the weekday: white with colored numbers on an illustrated band on the line-up, filled orange, cobalt and vermilion on the timetable.

Also part of the language: the rounded greige news block (2:1 thumbnail beside a paler rounded card with date and title), wide greige "more" pills with a vermilion circled arrow, the supporters band with one big rounded corner, greige "Please note" boxes, full-width cobalt buttons to the next step, and FAQ rows with a cobalt "Q." and a circled plus.

## Components

- **Header:** see signature 1. Below 900px the dates move under the wordmark on one small line; below 560px the mark hides and the theme pill becomes an icon.
- **Carousel:** see signature 2. One scene drawn once, repainted per slide with palettes (`.s-day`, `.s-dusk`, `.s-night`). The page name is an H1 for screen readers only.
- **Featured rail:** square tiles with 14px corners, one ink each, a motif and a title set in the tile, cobalt 18px captions below, scroll-snap and round arrow buttons.
- **News block:** see "Also part of the language"; four items on home.
- **Line-up teaser:** three bordered white panels, one per day: a vermilion day pill, the headliner in cobalt caps, the rest as one slash-separated line.
- **Stage block, timetable:** see signature 7. Names in the line-up table are regular weight; headliners are only bold, not recolored.
- **Area map:** an illustrated map with numbered navy pins that turn vermilion; below it, ruled lists in columns under uppercase headings, whose rows highlight in step with the pins.
- **Tickets:** a ruled price table with small status pills, a "Please note" box and a full-width cobalt button, then pass rows with steppers and a greige summary panel with the live total and the buyer form.
- **Forms:** labels above 52px fields with 12px corners (a pill for search), errors in a reserved line under the field, solid 14px-rounded submit buttons, a greige success panel with a cobalt check that replaces the form.
- **Article:** the picture across the content column first, then the title (24px, regular weight), the date and the topic, then the text; the side card lists the latest stories with a cobalt "All news" button.
- **FAQ:** grouped under small headings, ruled rows, a cobalt "Q." before each question, a vermilion circled plus that becomes a minus.
- **Footer:** greige; an icon site map with round greige icon chips, the newsletter panel, a pill bar of small links, the mark and wordmark in vermilion, a wide illustrated scene, then a navy legal line.

## Do and don't

- Do keep the bar vermilion and the home section titles cobalt or vermilion; stage colors stay on stages. Don't add a third brand color.
- Do give each control its own shape: pills for "more" links, chips and the header button; 14px rounded rectangles for solid and wide buttons; square joined blocks for day links under a stage. Don't turn every button into a pill.
- Do keep the home carousel clean. Don't put a headline, card or buttons on top of it; the icon bar and the ticket tab do that job.
- Do keep inner-page titles small, in the side card. Don't add a big headline over the content column.
- Do draw with flat shapes and let only fades carry the grain. Don't add outlines, drop shadows or smooth gradients to the art.
- Do keep icons as line drawings in cobalt and vermilion. Don't use filled icon sets or emoji.
- Don't use photos as page backgrounds behind text, glassmorphism, neon, or dark full-bleed sections other than a night scene in the carousel.

## Voice

Friendly, practical and specific, like a well-run guide handed out at the gate: what is where, when it opens, how long the walk is, what to bring. Short sentences, real numbers ("every 15 minutes", "eight minutes by gondola"), no hype words, no exclamation marks, no em dashes.
