# Style guide

A developer-tool site that reads like a well-kept manual. Near-white pages, every title in a monospace face at regular weight, a bracketed index instead of a top menu, and the product shown as text screens inside near-black squares. One hosted sub-site flips to a near-black grid. Colour lives only inside the screens and the charts.

## Tokens

All values are in `tokens.json` and at the top of the template's `<style>`.

| Token | Light | Dark | Use |
|---|---|---|---|
| `--bg` | `oklch(98.8% 0 0)` | `oklch(16.5% 0 0)` | Page. Neutral, not warm. |
| `--fg` | `oklch(20.4% 0 0)` | `oklch(95% 0 0)` | Titles, primary buttons, the index. |
| `--mute` | `oklch(52.4% 0 0)` | `oklch(69% 0 0)` | Reading text on product pages, captions, index numbers. |
| `--body` | `oklch(47% 0 0)` | `oklch(76% 0 0)` | Reading text in docs (one step darker than `--mute`). |
| `--line` | `oklch(91.1% 0 0)` | `oklch(29% 0 0)` | Hairlines, table rules, the footer wordmark. |
| `--soft` | `oklch(94.9% 0 0)` | `oklch(24.5% 0 0)` | Secondary buttons, Copy buttons, inline code, pressed chips. |
| `--tile` | `oklch(20.4% 0 0)` | `oklch(21% 0 0)` + 1px `--line` | The product squares and every drawn screen. |
| `--blue --amber --green --red` | | | Only inside screens: modes, prompts, diffs, warnings. |
| `--c1` to `--c5` | | | Only in charts. |

`[data-tone="console"]` (the Livery views and the promo band) swaps the same names for a fixed near-black set: background `oklch(14.5% 0 0)`, cards `oklch(21.7% 0 0)`, lines `oklch(30.5% 0 0)`, text `oklch(98.5% 0 0)` and `oklch(75% 0 0)`. It stays dark in both themes.

## Type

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

## Layout and spacing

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

## Do

- Keep every title in Spline Sans Mono at 400; let size, not weight, set the level.
- Show the product as drawn screens with real-looking commands and file names.
- Keep the page neutral grey; use the blue, amber, green and red only inside screens.
- Use the index for site navigation and keep the header to the mark and two or three icons.
- Put the hosted or paid part of the product in the dark sub-site, and keep it dark in both themes.
- End every index page with the second index, a status line, the copyright and the blueprint wordmark.

## Don't

- Don't add a horizontal menu to index pages or pills and large radii to their buttons.
- Don't use photographs, 3D renders or gradient blobs as product imagery.
- Don't make titles bold or set reading text in monospace.
- Don't warm the background: it is a neutral near-white.
- Don't put the product colours on buttons or links; they belong to screens and charts.

## Voice

Short, literal and technical. Name the command, the flag, the file. Say what happens and what the reader controls ("waits for a yes", "press e to edit the plan"). No superlatives, no exclamation marks, numbers written as figures, sentence case everywhere except the caps labels of the dark sub-site.
