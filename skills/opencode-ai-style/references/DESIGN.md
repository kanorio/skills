---
# Values below are generated from references/tokens (W3C DTCG 2025.10): edit the tokens, then run the generator. name and description are written by hand.
version: alpha
name: "Ostler"
description: "A developer-tool site that reads like a well-kept manual."
colors:
  primary: "{colors.light.fg}"
  on-primary: "{colors.light.bg}"
  surface: "{colors.light.soft}"
  on-surface: "{colors.light.fg}"
  palette:
    amber-770: "oklch(77% 0.15 70)"
    cyan-740: "oklch(74% 0.11 195)"
    green-550: "oklch(55% 0.13 150)"
    green-660: "oklch(66% 0.17 150)"
    green-750: "oklch(75% 0.14 150)"
    indigo-720: "oklch(72% 0.12 250)"
    lime-820: "oklch(82% 0.17 125)"
    neutral-0: "#000000"
    neutral-0-a12: "oklch(0% 0 0 / 0.12)"
    neutral-0-a16: "oklch(0% 0 0 / 0.16)"
    neutral-0-a18: "oklch(0% 0 0 / 0.18)"
    neutral-140: "oklch(14% 0 0)"
    neutral-145: "oklch(14.5% 0 0)"
    neutral-165: "oklch(16.5% 0 0)"
    neutral-170: "oklch(17% 0 0)"
    neutral-180: "oklch(18% 0 0)"
    neutral-185: "oklch(18.5% 0 0)"
    neutral-190: "oklch(19% 0 0)"
    neutral-204: "oklch(20.4% 0 0)"
    neutral-205: "oklch(20.5% 0 0)"
    neutral-210: "oklch(21% 0 0)"
    neutral-217: "oklch(21.7% 0 0)"
    neutral-240: "oklch(24% 0 0)"
    neutral-245: "oklch(24.5% 0 0)"
    neutral-250: "oklch(25% 0 0)"
    neutral-260: "oklch(26% 0 0)"
    neutral-290: "oklch(29% 0 0)"
    neutral-300: "oklch(30% 0 0)"
    neutral-305: "oklch(30.5% 0 0)"
    neutral-310: "oklch(31% 0 0)"
    neutral-320: "oklch(32% 0 0)"
    neutral-330: "oklch(33% 0 0)"
    neutral-340: "oklch(34% 0 0)"
    neutral-360: "oklch(36% 0 0)"
    neutral-400: "oklch(40% 0 0)"
    neutral-470: "oklch(47% 0 0)"
    neutral-524: "oklch(52.4% 0 0)"
    neutral-600: "oklch(60% 0 0)"
    neutral-690: "oklch(69% 0 0)"
    neutral-750: "oklch(75% 0 0)"
    neutral-760: "oklch(76% 0 0)"
    neutral-880: "oklch(88% 0 0)"
    neutral-900: "oklch(90% 0 0)"
    neutral-911: "oklch(91.1% 0 0)"
    neutral-949: "oklch(94.9% 0 0)"
    neutral-950: "oklch(95% 0 0)"
    neutral-955: "oklch(95.5% 0 0)"
    neutral-965: "oklch(96.5% 0 0)"
    neutral-970: "oklch(97% 0 0)"
    neutral-985: "oklch(98.5% 0 0)"
    neutral-988: "oklch(98.8% 0 0)"
    orange-540: "oklch(54% 0.19 27)"
    orange-670: "oklch(67% 0.17 25)"
    orange-700: "oklch(70% 0.17 20)"
    orange-720: "oklch(72% 0.16 27)"
    violet-580: "oklch(58% 0.17 275)"
    yellow-800: "oklch(80% 0.13 75)"
  light:
    bg: "{colors.palette.neutral-988}"
    fg: "{colors.palette.neutral-204}"
    mute: "{colors.palette.neutral-524}"
    body: "{colors.palette.neutral-470}"
    line: "{colors.palette.neutral-911}"
    soft: "{colors.palette.neutral-949}"
    field: "{colors.palette.neutral-970}"
    card: "{colors.palette.neutral-965}"
    tile: "{colors.palette.neutral-204}"
    on: "{colors.palette.neutral-988}"
    err: "{colors.palette.orange-540}"
    scr: "{colors.palette.neutral-900}"
    dim: "{colors.palette.neutral-600}"
    blue: "{colors.palette.indigo-720}"
    amber: "{colors.palette.yellow-800}"
    green: "{colors.palette.green-750}"
    red: "{colors.palette.orange-670}"
    ok: "{colors.palette.green-660}"
    c1: "{colors.palette.amber-770}"
    c2: "{colors.palette.violet-580}"
    c3: "{colors.palette.orange-700}"
    c4: "{colors.palette.cyan-740}"
    c5: "{colors.palette.lime-820}"
  dark:
    bg: "{colors.palette.neutral-165}"
    fg: "{colors.palette.neutral-950}"
    mute: "{colors.palette.neutral-690}"
    body: "{colors.palette.neutral-760}"
    line: "{colors.palette.neutral-290}"
    soft: "{colors.palette.neutral-245}"
    field: "{colors.palette.neutral-205}"
    card: "{colors.palette.neutral-205}"
    tile: "{colors.palette.neutral-210}"
    on: "{colors.palette.neutral-165}"
    err: "{colors.palette.orange-720}"
    scr: "{colors.palette.neutral-900}"
    dim: "{colors.palette.neutral-600}"
    blue: "{colors.palette.indigo-720}"
    amber: "{colors.palette.yellow-800}"
    green: "{colors.palette.green-750}"
    red: "{colors.palette.orange-670}"
    ok: "{colors.palette.green-660}"
    c1: "{colors.palette.amber-770}"
    c2: "{colors.palette.violet-580}"
    c3: "{colors.palette.orange-700}"
    c4: "{colors.palette.cyan-740}"
    c5: "{colors.palette.lime-820}"
typography:
  display:
    fontFamily: "Spline Sans Mono"
    fontSize: 58px
  h1:
    fontFamily: "Spline Sans Mono"
    fontSize: 48px
  h2:
    fontFamily: "Spline Sans Mono"
    fontSize: 32px
  h3:
    fontFamily: "Spline Sans Mono"
    fontSize: 17px
  body:
    fontFamily: "Spline Sans"
    fontSize: 16px
  small:
    fontFamily: "Spline Sans"
    fontSize: 13px
  mono:
    fontFamily: "Spline Sans Mono"
rounded:
  card: 0px
  control: 0px
  media: 0px
  panel: 8px
  pill: 4px
spacing:
  "1": 4px
  "2": 8px
  "3": 14px
  "4": 22px
  "5": 30px
  "6": 44px
  "7": 56px
  "8": 88px
  "9": 120px
---

## Overview

A developer-tool site that reads like a well-kept manual. Near-white pages, every title in a monospace face at regular weight, a bracketed index instead of a top menu, and the product shown as text screens inside near-black squares. One hosted sub-site flips to a near-black grid. Colour lives only inside the screens and the charts.

## Colors

All values are in `references/tokens/` and at the top of the template's `<style>`.

<!-- generated:colors:start -->
| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--bg` | `oklch(98.8% 0 0)` | `oklch(16.5% 0 0)` | Page. Neutral, not warm. |
| `--fg` | `oklch(20.4% 0 0)` | `oklch(95% 0 0)` | Titles, primary buttons, the index. |
| `--mute` | `oklch(52.4% 0 0)` | `oklch(69% 0 0)` | Reading text on product pages, captions, index numbers. |
| `--body` | `oklch(47% 0 0)` | `oklch(76% 0 0)` | Reading text in docs (one step darker than `--mute`). |
| `--line` | `oklch(91.1% 0 0)` | `oklch(29% 0 0)` | Hairlines, table rules, the footer wordmark. |
| `--soft` | `oklch(94.9% 0 0)` | `oklch(24.5% 0 0)` | Secondary buttons, Copy buttons, inline code, pressed chips. |
| `--tile` | `oklch(20.4% 0 0)` | `oklch(21% 0 0)` | The product squares and every drawn screen. |
| `--blue` | `oklch(72% 0.12 250)` | `oklch(72% 0.12 250)` | Only inside screens: modes, prompts, diffs, warnings. |
| `--amber` | `oklch(80% 0.13 75)` | `oklch(80% 0.13 75)` | Only inside screens: modes, prompts, diffs, warnings. |
| `--green` | `oklch(75% 0.14 150)` | `oklch(75% 0.14 150)` | Only inside screens: modes, prompts, diffs, warnings. |
| `--red` | `oklch(67% 0.17 25)` | `oklch(67% 0.17 25)` | Only inside screens: modes, prompts, diffs, warnings. |
| `--c1` | `oklch(77% 0.15 70)` | `oklch(77% 0.15 70)` | Only in charts. |
| `--c2` | `oklch(58% 0.17 275)` | `oklch(58% 0.17 275)` | Only in charts. |
| `--c3` | `oklch(70% 0.17 20)` | `oklch(70% 0.17 20)` | Only in charts. |
| `--c4` | `oklch(74% 0.11 195)` | `oklch(74% 0.11 195)` | Only in charts. |
| `--c5` | `oklch(82% 0.17 125)` | `oklch(82% 0.17 125)` | Only in charts. |
<!-- generated:colors:end -->

`[data-tone="console"]` (the Livery views and the promo band) swaps the same names for a fixed near-black set: background `oklch(14.5% 0 0)`, cards `oklch(21.7% 0 0)`, lines `oklch(30.5% 0 0)`, text `oklch(98.5% 0 0)` and `oklch(75% 0 0)`. It stays dark in both themes.

## Typography

Two families from one design: Spline Sans Mono for every title, label, index, table figure and screen; Spline Sans for reading text and buttons.

| Role | Face | Size / line | Weight | Tracking |
|---|---|---|---|---|
| Home and overview title | Mono | clamp(32px, 4.02vw, 58px) / 1.05 | 400 | -0.03em |
| List page title (changelog, brand) | Mono | clamp(32px, 3.34vw, 48px) / 1.05 | 400 | -0.03em |
| Product and docs title | Mono | 32px / 1.13 | 400 | -0.02em |
| Section label, feature title | Mono | 17px / 1.3 | 400 | 0 |
| Lead | Sans | 18px / 1.4, `--mute` | 400 | 0 |
| Reading text (docs) | Sans | 15 to 16px / 1.65, `--body` | 400 | 0 |
| Small text, captions | Sans | 13 to 15px / 1.45, `--mute` | 400 | 0 |
| Index | Mono | 15px / 24px | 400 (500 current) | 0 |
| Release title | Sans | 26px / 1.2 | 500 | -0.02em |
| Dark sub-site title | Mono | clamp(32px, 3.34vw, 48px) / 1.1, centred | 400 | -0.05em |
| Dark sub-site eyebrow | Mono caps | 13px | 400 | 0.06em |
| Data page title | Mono | clamp(40px, 4.45vw, 64px) / 1 | 500 | -0.02em |
| Data section title | Mono | 28px / 1.5: a dark lead phrase, then grey | 400 | -0.01em |
| Buttons | Sans | 14px | 500 | 0 |

Titles never go bold: regular-weight monospace is the voice. Release titles and feature names inside reading text are the only sans headings.

## Layout

- **Shell.** A 283px left column holds the index; one content column of at most 1110px starts at 305px. Gutter 22px (18px on phones). No top menu on index pages: the mark sits top left above the index, two icon buttons sit top right.
- **Section rhythm.** 120px between home sections (88px on phones). A section is a 280px mono label on the left and a 560px column on the right.
- **Grids.** Product tiles are 303px squares at 4:5 in a row that runs off the right edge and scrolls sideways. Feature grids are four columns on product pages, two on the home page. Tables run full column width with 1px rules.
- **Sub-sites.** Livery views drop the index and use a 76px sticky bar with centred caps links; content is centred at up to 1184px. The data view uses the same bar on the light page. Docs use a 64px bar, a 190px left list, a 770px text column and a 200px contents column.
- **Spacing scale.** 4, 8, 14, 22, 30, 44, 56, 88, 120.

## Signature elements

1. **The bracketed index.** `[1] Docs` to `[7] Changelog` in mono, numbers grey, names dark, current item in 500. The footer repeats the idea with empty brackets `[ ]`; docs mark the current page `[-]` and the rest `[ ]`.
2. **Screens in near-black squares.** Product pictures are text interfaces drawn in HTML: prompts, plans, diffs, approval bars, a phone card, a code sample. Square corners, no shadow, no device chrome beyond a hairline.
3. **Monospace titles at regular weight** on a neutral near-white page, with grey sans reading text under them.
4. **The blueprint wordmark.** The footer ends with the product name drawn as outlined blocks with diagonal hatching and dots on every corner, in the hairline colour, filling the content column (two lines on phones).
5. **The dark sub-site.** Plans, models and enterprise pages switch to a near-black page with a faint grid behind a centred mono title, caps links, 4px controls and 8 to 10px cards.

## Components

- **Buttons.** 36px tall, square, 14px sans 500. Primary is `--fg` on `--bg`; secondary is `--soft`. A split button adds a 36px chevron cell after a hairline. Outline (`.btn.line`, 32px, 13px) for small menus such as Subscribe. Every button keeps a 44px hit area with `::after`.
- **Dark sub-site buttons** (`.btn-c`). Mono caps 13px, 4px radius, 36 to 40px; white solid for the main action, near-black with a hairline for the rest.
- **Product tile.** Square art, then a mono 17px name, two grey lines, then one button or a split button.
- **Feature item.** Mono 17px title, grey 15px text, no icon. On the home page the items become a `+` accordion on phones.
- **Numbered steps.** `01` in grey mono, a mono title, one grey line, an action on the right.
- **Command table.** Label in grey mono, command in mono, a grey Copy button that says Copied.
- **Release entry.** A hairline timeline with a 7px black square at each release, the date and version in 11px mono, a sans 26px title, short paragraphs with underlined mono pull request numbers, and folded Improvements and Fixes lists with a count.
- **Chips.** Mono 13px text buttons; the pressed one gets `--soft`.
- **Plan card.** `--card` panel with 8 to 10px radius, caps eyebrow, a 58px mono price with a small `per month`, square blue bullets (or amber `+` on the higher plan), a full-width button.
- **Segmented control.** Hairline box with 4px padding, caps mono options, the pressed one filled.
- **Code block.** Hairline box, a tab row in 12px mono with an underline for the selected tab, Copy at the right, 12.5px mono code.
- **Note.** A pale amber box with a 2px amber edge and a caps mono label.
- **Fields.** 40px, 4px radius, `--field` fill, hairline; the error floats under the field and never moves the button.

## Do's and Don'ts

### Do

- Keep every title in Spline Sans Mono at 400; let size, not weight, set the level.
- Show the product as drawn screens with real-looking commands and file names.
- Keep the page neutral grey; use the blue, amber, green and red only inside screens.
- Use the index for site navigation and keep the header to the mark and two or three icons.
- Put the hosted or paid part of the product in the dark sub-site, and keep it dark in both themes.
- End every index page with the second index, a status line, the copyright and the blueprint wordmark.

### Don't

- Don't add a horizontal menu to index pages or pills and large radii to their buttons.
- Don't use photographs, 3D renders or gradient blobs as product imagery.
- Don't make titles bold or set reading text in monospace.
- Don't warm the background: it is a neutral near-white.
- Don't put the product colours on buttons or links; they belong to screens and charts.

## Voice

Short, literal and technical. Name the command, the flag, the file. Say what happens and what the reader controls ("waits for a yes", "press e to edit the plan"). No superlatives, no exclamation marks, numbers written as figures, sentence case everywhere except the caps labels of the dark sub-site.
