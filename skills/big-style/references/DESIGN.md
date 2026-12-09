---
# Values below are generated from references/tokens (W3C DTCG 2025.10): edit the tokens, then run the generator. name and description are written by hand.
version: alpha
name: "Quornel"
description: "A white page where the work hangs in one column down the middle, each project labelled by a small black square with a few fine white lines drawing its one idea."
colors:
  primary: "{colors.light.text}"
  on-primary: "{colors.light.bg}"
  surface: "{colors.light.surface}"
  on-surface: "{colors.light.text}"
  palette:
    blue-970: "oklch(97% 0.02 240)"
    indigo-300: "oklch(30% 0.08 252)"
    indigo-360: "oklch(36% 0.09 252)"
    neutral-0: "oklch(0% 0 0)"
    neutral-0-2: "#000000"
    neutral-150: "oklch(15% 0 0)"
    neutral-200: "oklch(20% 0 0)"
    neutral-300: "oklch(30% 0 0)"
    neutral-520: "oklch(52% 0 0)"
    neutral-580: "oklch(58% 0 0)"
    neutral-660: "oklch(66% 0 0)"
    neutral-720: "oklch(72% 0 0)"
    neutral-890: "oklch(89% 0 0)"
    neutral-960: "oklch(96% 0 0)"
    neutral-965: "oklch(96.5% 0 0)"
    neutral-1000: "oklch(100% 0 0)"
    orange-520: "oklch(52% 0.19 28)"
    orange-720: "oklch(72% 0.16 28)"
  light:
    bg: "{colors.palette.neutral-1000}"
    surface: "{colors.palette.neutral-965}"
    text: "{colors.palette.neutral-0}"
    muted: "{colors.palette.neutral-520}"
    faint: "{colors.palette.neutral-660}"
    line: "{colors.palette.neutral-890}"
    box: "{colors.palette.neutral-0}"
    box-ink: "{colors.palette.neutral-1000}"
    diagram: "{colors.palette.indigo-360}"
    error: "{colors.palette.orange-520}"
  dark:
    bg: "{colors.palette.neutral-150}"
    surface: "{colors.palette.neutral-200}"
    text: "{colors.palette.neutral-960}"
    muted: "{colors.palette.neutral-720}"
    faint: "{colors.palette.neutral-580}"
    line: "{colors.palette.neutral-300}"
    box: "{colors.palette.neutral-960}"
    box-ink: "{colors.palette.neutral-150}"
    diagram: "{colors.palette.indigo-300}"
    error: "{colors.palette.orange-720}"
typography:
  display:
    fontFamily: "Schibsted Grotesk"
    fontSize: 100px
  h1:
    fontFamily: "Schibsted Grotesk"
    fontSize: 60px
  h2:
    fontFamily: "Schibsted Grotesk"
    fontSize: 36px
  h3:
    fontFamily: "Schibsted Grotesk"
    fontSize: 18px
  body:
    fontFamily: "Schibsted Grotesk"
    fontSize: 16px
  small:
    fontFamily: "Schibsted Grotesk"
    fontSize: 14px
rounded:
  card: 0px
  control: 0px
  media: 0px
  swatch: 0px
spacing:
  "1": 8px
  "2": 16px
  "3": 32px
  "4": 64px
  "5": 110px
  "6": 200px
---

## Overview

A white page where the work hangs in one column down the middle, each project labelled by a small black square with a few fine white lines drawing its one idea. Everything else steps back: one typeface at regular weight, navigation so small and grey it almost disappears, and no colour except what the pictures bring. You can read the whole practice as a column of tiny diagrams before you look at a single picture, and when you open a project it unrolls sideways like a pin-up wall. Inner pages answer with one huge uppercase word and then get out of the way.

## Colors

All colours are OKLCH custom properties on `:root` (light) and `[data-theme="dark"]`. Components only use the tokens. There is no accent colour: the pictures bring the colour.

<!-- generated:colors:start -->
| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--bg` | `oklch(100% 0 0)` | `oklch(15% 0 0)` | the page, the header, the menu and the filter sheet |
| `--surface` | `oklch(96.5% 0 0)` | `oklch(20% 0 0)` | the grey behind a picture that has not loaded, form fields on focus |
| `--text` | `oklch(0% 0 0)` | `oklch(96% 0 0)` | names, titles, body text |
| `--muted` | `oklch(52% 0 0)` | `oklch(72% 0 0)` | places, roles, dates, menu links, category words |
| `--faint` | `oklch(66% 0 0)` | `oklch(58% 0 0)` | placeholders, the reel hint, separators |
| `--line` | `oklch(89% 0 0)` | `oklch(30% 0 0)` | table rules, form underlines, the roster |
| `--box` | `oklch(0% 0 0)` | `oklch(96% 0 0)` | the project square and its line drawing; the solid button |
| `--box-ink` | `oklch(100% 0 0)` | `oklch(15% 0 0)` | the project square and its line drawing; the solid button |
| `--diagram` | `oklch(36% 0.09 252)` | `oklch(30% 0.08 252)` | the one coloured surface: the site diagram in the reel |
| `--error` | `oklch(52% 0.19 28)` | `oklch(72% 0.16 28)` | form errors only |
<!-- generated:colors:end -->

Dark is a gallery at night, not a different style: the page goes near-black, the squares go near-white with dark drawings, and the pictures stay exactly as they are.

## Typography

- **One face**: Schibsted Grotesk (`--type`), weight 400 for everything, shipped as a 400-only Latin subset. The wordmark is an SVG outline drawn at about 560, so no second weight loads. Never bold body text, never italic.
- **Sizes**: inner-page titles `--fs-title` (46–100px, uppercase, line-height 1.12, letter-spacing -0.01em), single-post titles `--fs-article` (32–60px, uppercase), section titles `--fs-h2` (26–36px, uppercase), project names `--fs-name` 18px in sentence case, places `--fs-place` 15px uppercase in `--muted`, body `--fs-body` 16px with line-height 1.32, news text and bios `--fs-small` 14px, category words `--fs-nav` 13px and menu links 14px, uppercase with a little tracking; the side index 11.5px, labels `--fs-label` 12px uppercase.
- Uppercase is for titles, places, navigation, labels and buttons. Names and running text stay in sentence case.
- Numbers in dates are written `28.11.2026`, day first, with full stops.

## Layout

- **The centre line.** The stream picture (`--col`, 432px) sits just right of the viewport's centre; its caption hangs to the left in a fixed column, right-aligned, with the square on top. Projects are 30px apart. Nothing else shares the row.
- **Edges.** Header and menu sit `--edge` (30px) from the window edge. The header is `--head` (64px, 56px on phones) high and never wraps.
- **Inner pages** start with the title about 180px from the top, then `.with-side`: a narrow side index pinned at the left edge (sticky, 11.5px grey uppercase, a small black square before the current entry) and the content to its right.
- **Reading columns** are narrow: two columns with a 64px gap for method and jobs (`.cols`), newspaper columns of at least 380px in single posts (`.post-cols`), and 262px columns of 13.5px text in the reel.
- **Phones** (≤ 900px): one column at 20px edges; stream pictures first at full width with the square, name and place below them, left-aligned; the reel becomes a vertical page; titles shrink to 46px; the categories and search move into the filter sheet behind the funnel icon.

## Elevation & Depth

- Flat surfaces only: no shadows, no rounded corners, no borders around pictures. Pictures have no frame and no radius.
- The only filled shapes are the project squares, the solid send button, the success panel's square and the blue site diagram.
- Hairlines (`--line`) separate table rows, roster rows and form fields; nothing else is boxed.

## Signature elements

1. **The project square** (`.ic`): a 38px black square holding a small conceptual drawing of the project in fine white lines (1.25px, anti-aliased) with one or two solid white planes, drawn as an SVG `<symbol>`. It labels every project in the stream and the side column of the reel; the practice mark in the same square closes the success message and stands in for the zero of the 404.
2. **The single column**: one picture per row on the centre line, mixed ratios (landscape, square, portrait) at the same width, caption hanging to the left. The column is the whole home page.
3. **The wordmark that becomes the menu**: a lowercase wordmark top left that fades into three thick bars when the page scrolls or the pointer reaches it; pressing it pushes the whole page `--push` (180px) to the right and reveals six tiny uppercase links.
4. **Tiny grey navigation**: three to five sorting words centred across the top (the sample sorts by material), wide apart, 13px uppercase grey; the hovered one shows a second row starting with "View all" (the sample's second row is the stage); the current one gets a small black square. Search sits on the right with a rotating example word. A filtered stream shows no count line: the column itself is the answer.
5. **The sideways reel**: on wide screens a project page scrolls horizontally, with a fixed fact column on the left and full-height pictures alternating with narrow text, a large quote, a blue site diagram and credits.
6. **Huge uppercase titles** on every inner page, alone on the first screen with a lot of white around them.
7. **The footer of four plus signs**: Email, Office, Social and Legal centred in a row, each opening in place; the plus turns 45 degrees into a cross.

## Components

- **Header** `.top`: `.mark` (`svg.wordmark` plus `.bars`), `nav.cats` with `.cat` and `.subs`, `.top-end` with `form.search` (`#q`, `ul.suggest`), the theme button `.tiny` and the phone `.filter-btn`.
- **Menu** `nav.side-nav`: fixed at the top left, revealed when `html.menu-open` moves `#page` to the right.
- **Filter sheet** `dialog.sheet`: phones only; the script copies the search form and every sorting word with its second row into `#sheet-body`.
- **Stream** `ol.stream > li > a.work-link`: `.work-cap` (`svg.ic`, `.work-name`, `.work-place`) and the picture; `.stream-empty` the empty state.
- **Reel** `article.proj`: `aside.proj-side` (`svg.ic`, `h1`, `.proj-place`, `dl.facts`, `.share`), `div.reel` with `figure.r-hero`, `.r-text`, `blockquote.r-quote`, `figure.r-diagram`, `.r-credits`, `a.r-next` and `.reel-hint`.
- **Page head** `.page-head > h1.title`; **side index** `nav.side > .side-in > a[aria-current]`.
- **Journal row** `article.news-item`: `time`, `a.news-pic`, `h2`, `.news-text.clamp`, `button.more` with `.plus`.
- **Journal entry** `article.post`: `h1`, `time`, `.post-cols`, `figure.post-pic`, `a.back`.
- **Strip** `.strip > figure` with `figcaption.sq` (a small square, an uppercase caption and a plus).
- **Roster** `ul.roster > li > details > summary` (`.plus`, name, `.role`) and `p.bio`.
- **Roles** `table.jobs` with `select` filters and `#jobs-empty`; **form** `form.form > .field` (label, control, `.error`), `button.btn`, `div.done`.
- **Footer** `footer.foot > details.acc > summary` with `.plus` and `.acc-b`; `a.back-top`.

## Do's and Don'ts

### Do

- Let the pictures carry all the colour; keep every interface word black or grey.
- Give every project its own line mark, even an object or a landscape; draw the idea in a few strokes, not the elevation.
- Keep the stream to one picture per row, the same width, any ratio.
- Write titles short enough to sit on one or two lines at 100px.
- Keep navigation words to one or two words each.

### Don't

- Don't add cards, shadows, rounded corners, coloured buttons or hover zoom on pictures.
- Don't put text on pictures.
- Don't use a second typeface, bold or italic.
- Don't turn the stream into a grid, a carousel or a masonry wall.
- Don't copy any real practice's wordmark, icons, photographs or project names.

## Voice

Plain, short and concrete, like a site board. Say what the building is, where it is, who it is for and what it is made of; then one fact that makes it particular. Numbers are written out when small and exact when large (forty growers, 200 metres). No adjectives about the practice itself, no "iconic", "world-class" or "award-winning". Quotes come from named people and say something specific. Labels are one or two words: Stage, Material, Size, Commissioned by, Share, Open roles, Back to top.
