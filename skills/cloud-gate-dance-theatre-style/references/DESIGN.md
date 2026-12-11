---
# Values below are generated from references/tokens (W3C DTCG 2025.10): edit the tokens, then run the generator. name and description are written by hand.
version: alpha
name: "Weftline"
description: "A warm paper page with black stage photographs, brush-stroked posters, widely tracked capital eyebrows over light centred titles, square hairline buttons and one colour per house."
colors:
  primary: "{colors.light.company}"
  on-primary: "{colors.light.company-ink}"
  surface: "{colors.light.surface}"
  on-surface: "{colors.light.text}"
  palette:
    paper-966: "#f6f3f0"
    neutral-1000: "#ffffff"
    neutral-252: "#222222"
    neutral-0: "#000000"
    stone-527: "#6f6a64"
    stone-903: "#e3ded8"
    neutral-882: "#d8d8d8"
    sand-927: "#ece6de"
    coral-711: "#fe6d63"
    green-684: "#22b570"
    green-578: "#17905a"
    green-500: "#127647"
    night-178: "#121110"
    night-214: "#1a1918"
    night-929: "#ebe7e1"
    night-699: "#a39d96"
    night-315: "#34312e"
    night-838: "#cfc9c1"
    night-279: "#2b2825"
    night-397: "#4a4642"
    green-778: "#4fd394"
    night-151: "#0c0b0b"
    red-501: "#b3261e"
    red-768: "#ff8f85"
  light:
    bg: "{colors.palette.paper-966}"
    surface: "{colors.palette.neutral-1000}"
    text: "{colors.palette.neutral-252}"
    muted: "{colors.palette.stone-527}"
    line: "{colors.palette.stone-903}"
    rule: "{colors.palette.neutral-252}"
    tag: "{colors.palette.sand-927}"
    buy-line: "{colors.palette.neutral-882}"
    stage: "{colors.palette.neutral-0}"
    on-stage: "{colors.palette.neutral-1000}"
    company: "{colors.palette.coral-711}"
    company-ink: "{colors.palette.neutral-252}"
    theatre: "{colors.palette.green-684}"
    theatre-deep: "{colors.palette.green-578}"
    theatre-text: "{colors.palette.green-500}"
    footer: "{colors.palette.paper-966}"
    error: "{colors.palette.red-501}"
  dark:
    bg: "{colors.palette.night-178}"
    surface: "{colors.palette.night-214}"
    text: "{colors.palette.night-929}"
    muted: "{colors.palette.night-699}"
    line: "{colors.palette.night-315}"
    rule: "{colors.palette.night-838}"
    tag: "{colors.palette.night-279}"
    buy-line: "{colors.palette.night-397}"
    stage: "{colors.palette.neutral-0}"
    on-stage: "{colors.palette.neutral-1000}"
    company: "{colors.palette.coral-711}"
    company-ink: "{colors.palette.neutral-252}"
    theatre: "{colors.palette.green-684}"
    theatre-deep: "{colors.palette.green-578}"
    theatre-text: "{colors.palette.green-778}"
    footer: "{colors.palette.night-151}"
    error: "{colors.palette.red-768}"
typography:
  display:
    fontFamily: "Montserrat"
    fontSize: 32px
  h1:
    fontFamily: "Montserrat"
    fontSize: 48px
  h2:
    fontFamily: "Montserrat"
    fontSize: 32px
  h3:
    fontFamily: "Montserrat"
    fontSize: 20px
  body:
    fontFamily: "Open Sans"
    fontSize: 18px
  small:
    fontFamily: "Open Sans"
    fontSize: 13px
rounded:
  card: 0px
  control: 0px
  media: 0px
spacing:
  "1": 8px
  "2": 16px
  "3": 24px
  "4": 40px
  "5": 64px
  "6": 100px
---

## Overview

Weftline is a dance company, the mill theatre it restored and the foundation that keeps both going, and its site reads like the programme you are handed at the door. The ground is warm paper (`#f6f3f0`) with white panels on it and a great deal of space; the colour comes from black stage photographs that run edge to edge: an entrance that is nothing but a fading stage and two vertical words, posters with a dry brush stroke painted across them, a photograph band for the members' scheme. Every section starts the same way, a small eyebrow of capitals tracked 4px wide over a light, centred title. Buttons are thin square frames; no picture, card or field has a rounded corner. The three houses share all of this and differ by one colour and one menu: coral for the company's drawer, green for the theatre's wordmark, tabs, buttons and quote band, a quiet grey wordmark with a right-hand link row and the same deep green buttons for the foundation. Where other calm cultural styles lean on one condensed grotesque, rounded friendly type or the warmth of a hand-drawn notebook, this one is built from silence and darkness: black stage pictures, light type spread wide, a single brush stroke and a colour that changes with the house.

## Colors

<!-- generated:colors:start -->
| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--bg` | `#f6f3f0` | `#121110` | Page ground and footer: warm off-white paper (near black in dark); also the band behind journal cards. |
| `--surface` | `#ffffff` | `#1a1918` | Content panels that sit on the paper: lists, articles, forms. |
| `--text` | `#222222` | `#ebe7e1` | Body text, headings, outline buttons and thin rules. |
| `--muted` | `#6f6a64` | `#a39d96` | Dates, photo credits, card venues, the grey Seats link. |
| `--line` | `#e3ded8` | `#34312e` | Hairlines between list rows and around inputs. |
| `--rule` | `#222222` | `#cfc9c1` | The strong 1px rules above and below accordions and tour-date rows. |
| `--tag` | `#ece6de` | `#2b2825` | Small square category tags and the alternating split-card panels. |
| `--buy-line` | `#d8d8d8` | `#4a4642` | The 2px light frame of the shop's Where to buy button. |
| `--stage` | `#000000` | `#000000` | The black stage behind the entrance slideshow and photograph heads, the same in both themes. |
| `--on-stage` | `#ffffff` | `#ffffff` | Type and outline buttons laid on photographs and the stage. |
| `--company` | `#fe6d63` | `#fe6d63` | Company and foundation house colour: the coral menu drawer. |
| `--company-ink` | `#222222` | `#222222` | Text inside the coral drawer. |
| `--theatre` | `#22b570` | `#22b570` | Theatre house colour for small marks: the hollow carousel dots and the selected tab underline. |
| `--theatre-deep` | `#17905a` | `#17905a` | The green drawer, solid green buttons on theatre and foundation pages and the green quote band, always with white type. |
| `--theatre-text` | `#127647` | `#4fd394` | Green text, numbers and outline buttons on paper or white. |
| `--footer` | `#f6f3f0` | `#0c0b0b` | Footer ground. |
| `--error` | `#b3261e` | `#ff8f85` | Form error text and the border of a field that needs fixing. |
<!-- generated:colors:end -->

The interface is paper, white and ink; colour belongs to the photographs and to the houses. Paper (`--bg`) is the page and the footer, white (`--surface`) sits on it for lists, forms and articles, and ink (`--text`) does text, outline buttons and the strong rules above accordions and date rows. `--stage` black is not a theme colour: it is the stage behind the entrance, posters and photograph heads, and it stays black in dark mode, as do the photographs, `--on-stage` white type on them and both house colours. Coral `#fe6d63` is a background only (the drawer) with ink text on it; it never carries white type and never sets text. Green comes in three strengths: `--theatre` for small marks (hollow dots, the selected tab underline), `--theatre-deep` for anything that carries white type (the drawer, solid buttons, the quote band) and `--theatre-text` for green words and outline buttons on paper, which turns mint in dark mode to keep contrast. Beige `--tag` makes square category tags and the panels of split cards and banner slides. The dark theme swaps paper for near-black `#121110` and white panels for `#1a1918`, keeps the hairlines quiet and leaves the stage, the photographs and the drawers untouched.

## Typography

Two open families, both variable from 300 to 700. **Montserrat** sets everything that names or labels: eyebrows at 13 to 18px, weight 600, capitals tracked 4px; page titles at 32 to 48px, weight 300, tracked 3px, centred; the wordmark at 600 with 0.34em tracking; poster labels at 12px, 0.4em; the vertical house words at 20px, 0.34em; the big guided-walk numbers at 72px, weight 300. **Open Sans** sets what you read: body text at 16 to 18px with line-height 1.85 and 0.02em of tracking, card titles at 18 to 20px weight 600 tracked 1px, work titles on posters at 32px weight 600 tracked 6px, the event title at 28 to 37px weight 700, buttons at 16px tracked 2px, the drawer at 24px weight 500 tracked 2px. Small text (dates, credits, venues) is 12 to 13px in `--muted`, tracked 1 to 2px. Titles balance their lines; nothing is set in bold capitals except the eyebrows and the poster labels. Vertical text (the house words, the choreographer and year on posters) uses `writing-mode: vertical-rl`. Chinese, Japanese and Korean titles take the Latin size at weight 300 to 400 and no letter-spacing; the wide tracking belongs to Latin capitals only.

## Layout

A 1170px content column and a 770px reading column, both centred with 24px side padding; sections are 100px apart, cards 30px apart in grids of four (dates), three (notices, shop, covers) or two (theatre programme). Page heads are centred: eyebrow, title, a muted subline, then 48px of air. Full-bleed blocks break the column: the entrance (full screen), posters (16:10 on desktop, 4:5 on phones), photograph heads cropped to 370px with a credit bottom left, the members' photograph band and the green quote band. Detail pages put a sticky white bar under the poster with the title on the left and the section links on the right. The theatre's venue section offsets text (5 columns) against a picture (7 columns) dropped 72px lower; split cards alternate picture left and right on beige panels. The header is 120px tall (68px on phones): transparent and white over photographs, ink on paper. Breakpoints at 960px (two-column grids, the theatre link row folds into the drawer) and 640px (one column, posters to 4:5, the poster title moves below the stroke). Radii are 0 everywhere; the only circles are icon links (footer, share), the banner arrows and the carousel dots.

## Elevation & Depth

Flat. No shadows on cards, buttons or the drawer. Depth comes from the photographs and from two layers only: the drawer slides over a black veil at 55 percent, and photographs under the header carry a gradient of the same veil at the top so the white wordmark stays legible on a pale picture. The sticky section bar and seat bar are white with a 1px hairline under them.

## Shapes

Square corners on everything: pictures, cards, buttons, inputs, tags, panels, the drawer. Lines are 1px: hairlines (`--line`) between rows and around inputs, ink rules (`--rule`) above and below accordions and date tables, a 64px ink rule between a work's lines and its programme note, a 56px white rule in the quote band. The shop's buttons have a 2px pale frame. The organic shapes are the brush strokes: filled SVG paths with ragged dry ends, one per poster (a falling vertical stroke or a sweeping horizontal one) and a short one before the wordmark.

## Components

- **Header (`.hd`)**: brush mark and the tracked wordmark with the house on a second line, then the theme toggle and a three-line menu button. The theatre adds a centred link row under the wordmark; the foundation adds a right-hand link row. On the entrance only the theme toggle shows.
- **Drawer (`#menu`)**: 480px panel from the right in `--house`, the house menu at 24px (four or five items, named for what a visitor wants to do), then an eyebrow "Other houses" with the other houses and the box office.
- **Entrance (`.entry`)**: fading full-screen stage photographs, white dots, and the house words standing vertically on the right edge; the current one has a thin white line beside it.
- **Poster (`.poster`)**: full-bleed stage photograph, a brush stroke with dry streaks and a thin start and tail, a vertical credit line 40px clear of the stroke, the work's name in tracked capitals bottom left and its title and dates at the right. Posters stack into the repertoire and fade into the company and repertoire slideshows.
- **Date card (`.ec`)**: 3:2 picture, date range, title, city and venue, a grey link with an arrow. Rails scroll sideways with an arrow button.
- **Notice card (`.nc`)**: 10:7 picture, title, date, square beige tags.
- **Section bar (`.subnav`)**: sticky, white, title left, muted section links right.
- **Lines (`.lines`)**: two or three centred lines, the first bold, a short ink rule, then a quiet "Read the programme note" toggle.
- **Dates table (`.tour-row`)**: date, city and venue, work, link; hairlines between rows.
- **Accordion (`.acc`)**: ink rule above, summaries with a plus that turns into a cross, definition lists inside.
- **Programme covers (`.clips`)**: portrait 300 by 425 cards with a masthead, a light title, a picture and ruled lines, the year below.
- **Banner carousel (`.bn`)**: slides 86 percent wide that show the edge of the next one, picture beside a beige panel, round dark arrows, hollow green dots.
- **Quote band (`.qband`)**: deep green, three centred lines of white text, a short white rule and the speaker.
- **Split card (`.split`)**: picture and a beige panel with eyebrow, title, text and a link.
- **Event aside (`.ev-side`)**: solid button, facts separated by ink rules, round share links; a white seat bar takes over at the top once the button scrolls away.
- **Guided walk (`.tours article`)**: a big light green number, title and subline left, facts right.
- **Forms (`.form`)**: two columns, square fields, option tiles for radio groups, errors under each field, a framed success panel that takes focus.
- **Footer (`.ft`)**: paper, wordmark, four link columns grouped by task (see a show, take part, keep it going, who we are) and an address column, round grey icons.

## Signature elements

1. **The black entrance with vertical house words.** A full-screen stage with nothing on it but two words standing on the right edge, one per house, and the theme toggle. No headline, no button, no menu.
2. **Brush-stroked posters.** Every work is a full-bleed stage photograph with one dry brush stroke across it and its title set small and tracked wide beside the stroke, never on it.
3. **Eyebrow over a light title.** Capitals tracked 4px wide, then a 300-weight title tracked 3px, centred, at the top of every section and page.
4. **One colour per house.** The same pages in coral, green or grey: the drawer, the wordmark line, tabs, solid buttons and the quote band change; nothing else does.

## Do's and Don'ts

- Do keep the paper ground and let black photographs bring the drama; most of each page is space.
- Do start every section with the tracked eyebrow and a light centred title.
- Do keep buttons as 1px square frames, white on photographs, green on theatre pages; each page has one kind of solid action, which may repeat down a long page and in the sticky bar.
- Do put practical facts (dates, rooms, prices, length) before the description.
- Do give each house its colour in the drawer and a few marks, and check contrast for every pairing.
- Don't round any corner or add shadows.
- Don't put white text on coral or on the light green.
- Don't set the work title on top of the brush stroke, or use the stroke as a logo.
- Don't copy a real calligrapher's hand or a real company's titles; draw your own strokes or use an open brush face.
- Don't add a second display family or bold capitals beyond eyebrows and poster labels.
- Don't fill the entrance with text, buttons or a headline.

## Voice

Calm, precise, a little poetic, never promotional. Facts in short noun phrases ("Loom Hall, 18 to 20 December"), a work described in two lines that name what is on the stage ("Eleven dancers and one long line of heat."), notices that say what happened and when. Buttons say what you get ("Hold seats", "Every date this season", "Join from $90 a year"), never "Learn more". People speak in their own words in short quotes with a name and a year. No exclamation marks, no superlatives, no audience numbers or reviews that are not real.
