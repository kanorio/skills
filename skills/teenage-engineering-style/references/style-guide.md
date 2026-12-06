# Style guide

A hardware maker's site where every page has its own ground: black for the front page and product stories, white for the store and cart, mid grey for manuals, near-black ink for a single guide, pale grey for the journal and contact, with an orange header on the store locator. The header takes the page's ground, except on the store, product and cart pages, where it is a black band over the white page. Type is one light sans, all lowercase, and headings written as sentences end with a full stop. The pictures are studio renders of the products on clean grounds with soft contact shadows, so the screen reads like a catalogue of objects rather than a magazine.

## Tokens

`references/tokens.json` holds the shared values; the template declares them as CSS custom properties on `:root`, on each `[data-ground]` and on `[data-theme="dark"]`.

| Token | Value | Use |
|---|---|---|
| `--black`, `--ink`, `--mid`, `--pale`, `--white` | 0%, 16.5%, 42.5%, 92.2% and 100% lightness | the five page grounds |
| `--g`, `--fg`, `--mut`, `--line` | set by the ground | page background, text, muted text, rules |
| `--tile` | `#f5f5f5`, the exact ground of the product renders | product tiles and the gallery in both themes |
| `--tilebg` | a step above the ground | summary boxes, journal pictures, the product page band on dark grounds |
| `--clay` | sage clay (`#c1d1c3`, the cabinet render's edge colour) | the parts cabinet on home |
| `--orange` | 66% orange | the store locator header |
| `--link` | quiet blue | small text links |
| `--warn` | red | notices and form errors, the only red |
| `--b` on each `.c-*` class | one product colour | guide rows and line drawings |

**Grounds.** A view sets `data-ground="black|ink|mid|pale|white"`; the router copies it to `<html>`, so the header, the page and the footer change together. Dark theme only changes the white and pale grounds (they become near-black and dark grey); black, ink and mid stay as they are, because they are already dark. `data-page="stores"` paints only the header orange, and `data-page="store|buy|cart"` paints it black.

## Type

One family, Albert Sans, variable weight, in light weights. Everything is lowercase in the copy itself (not by CSS). Headings written as sentences end with a full stop ("a radio you can walk around."); names and page labels do not ("round radio", "all products").

| Role | Size | Line height | Weight |
|---|---|---|---|
| Story headline, store title | `clamp(34px, 3.68vw, 53px)` | 1.05 | 200–300 |
| Page titles (h1) | `clamp(29px, 2.76vw, 40px)` | 1.1 | 300 |
| Section titles, buttons, prices | `clamp(21px, 1.85vw, 26px)` | 1.15 | 300 |
| Product names, lead paragraphs, guide rows, download notes | 19 px | 1.17 | 200–300 |
| Body, filters, release notes | 16 px | 1.5 | 300 |
| Header sub-links, small labels, captions, dates, badges, notices | 13 px | 1.2 | 300 |

The header uses the same steps: the name and group titles at 26 px, sub-links at 13 px. The guide uses the large end of the scale: `index` and the other section titles at 53 px, index entries and the download row at 26 px. Nothing is set below 13 px.

Small labels (`.cap`, spec terms, the countdown bar) are the only uppercase text, set by CSS, with no extra tracking. Nothing is bold: weight 400 is the heaviest and appears only on a few labels. Counters and figures are ordinary digits in the same face: tabular figures at 13 to 16 px for countdowns, weight 100 at 53 px for the story figures.

## Signature elements

1. **The ground switch.** Each page has its own ground, and the header follows it. Moving from the black front page to the white store to the grey manuals is the main rhythm of the site.
2. **The pictogram header.** The two-line name at 26 px, then four groups, each an 80 px tall pictogram (knob, tote, page, ring-bound manual) beside a 26 px light title and three 13 px sub-links, so the pictogram is as tall as the title and links together. Then a short paragraph in a 124 px column, the theme toggle and the mark, one solid wave about 150 × 80. Pictograms and the mark are solid with cut lines on light grounds and thin outlines on dark ones (`--pf`, `--cut`, `--cwo`). It is not sticky on desktop; once it scrolls away, a cart tab waits on the right edge.
3. **Studio renders.** Every product appears as a rendered object on a clean ground with a soft contact shadow: small on pale tiles in the store (about a third of the tile), on black in stories, and in staged scenes (smooth stones, a cutting mat from above) for the journal.
4. **The parts cabinet.** On home, a rounded clay panel: the title, a short paragraph and the open drawer's note on the left, and a cabinet front on the right with twelve drawers of different widths, each with a numbered label and a pull. Pressing a drawer pulls it towards the viewer and shows its note; the bottom row is locked until a date, and a plain countdown under the panel shows when the next drawer unlocks.
5. **Thin figures.** Countdowns and spec numbers are plain digits in the body face: 13 px under the cabinet, 16 px white in the store's black bar, and weight 100 at 53 px in the story. No red, no display effects.
6. **Colour-striped manual rows.** On the guides page every row is a full-width band in its product's colour, with name, document, language and version in columns.
7. **The one-row footer.** On desktop the footer is a single 13 px row on the page ground: region select, five links, copyright. Phones get a longer footer with a grey newsletter button and link rows.

## Components

- **Header** (`.top`): the pictogram groups above; below 1420 px the paragraph hides; below 1190 px the sub-links hide and the pictograms shrink; below 900 px it becomes a fixed 60 px bar with a cart box and count on the left, the mark in the middle and the theme and three-dot menu buttons on the right.
- **Menu** (`#menu`, phones): a full-screen ink `<dialog>` with a search field, product links grouped under small labels, a grey rounded newsletter button and link rows with chevrons.
- **Product tile** (`.item`): a square-ish `--tile` box with the render centred and small, an optional black pill badge in the corner, then name and price in 19 px (16 px on phones) with a plus button on the right. `.item.w` spans half a row with a wider box. On phones the tiles get 10 px corners.
- **Buttons**: the primary button is a square black (or white on dark) block at least 60 px tall with 26 px light text. Phones use a grey rounded button (8 px corners) for secondary actions. Links are plain text or small blue text.
- **Filters**: a row of plain words; the pressed one turns full colour, the others stay muted. A live count sits at the right.
- **Bars**: a black bar with the countdown (`.bar-black`) and a pale grey bar with a delivery note (`.bar-grey`), full width above the grid.
- **Gallery** (`#slides`): slides on the tile ground (the studio render, a staged scene, and the line drawing when the product has one), arrows at the sides and dots below.
- **Story blocks** (`.st-block`): centred 26 px headings with a short paragraph in 19 px, separated by full-bleed renders; a front, side and top line drawing about 1000 px wide with callouts; a row of thin 53 px figures; a two-column spec list with thin rules.
- **Journal post** (`.post`): centred title and date, a rounded (18 px) picture, a narrow text column with small headings.
- **Forms**: labels in 13 px above boxed fields on `--field`, errors under the field in `--warn`, a black block button, and a success panel that replaces the form.

## Do

- Give every page one ground and let the header take it.
- Keep every picture a clean render or photograph of a physical object; no flat illustrations.
- Write all copy in lowercase and end sentence headings with a full stop.
- Use red only for notices and form errors.
- Keep corners square everywhere except media (18 px), the cabinet panel (12 px), phone tiles (10 px), pills and the phone's grey buttons.

## Don't

- Don't use bold type, a second family, or letter-spaced labels.
- Don't put text, logos or readable screens on product renders.
- Don't add shadows to boxes or buttons; the only shadows live inside the renders and under the pulled-out drawer.
- Don't make the header sticky on desktop or give it a ground other than the page's (or the black band on store pages).
- Don't draw counters as a digital display or in a second face; use the body face's thin digits.
- Don't shrink the header: the pictograms stay as tall as the title and its three links.

## Voice

Short, dry and exact. Numbers carry the copy: millimetres, grams, hours on a charge, flips of a lever. Sentences explain why a part is the way it is ("because gloves") and admit small failures. No exclamation marks, no superlatives, no emoji. Everything lowercase, including product names.
