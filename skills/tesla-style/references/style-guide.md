# Style guide

The look in one sentence: big pictures of one product at a time with a medium-weight name and two flat 4px buttons stacked at the top, white pages broken by ash-gray rounded cards and pure black bands, numbers set large with thin dividers, and a fixed bar at the bottom for a question or a demo drive.

## Tokens

All values live as CSS custom properties on `:root` in `assets/template.html`, and as data in `tokens.json`. Change them there, never inline. Both themes are complete; light is the default and follows the system setting. A section with `.band-black` sets `color-scheme: dark`, so every token inside it resolves to its dark value in either theme.

| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--bg` (`background`) | white | black | the page, the solid header, the dock |
| `--surface` | ash `#F4F4F4`-ish | near-black | ash cards, fields, gray buttons, tags, segmented tracks |
| `--surface-2` (`surface2`) | light gray | dark gray | hover on gray buttons, the dock's send button |
| `--text` | carbon | off-white | headings, prices, chosen values |
| `--text-2` (`text2`) | graphite | light gray | body copy |
| `--text-muted` (`textMuted`) | pewter, 6.5:1 on white | mid gray | intro paragraphs, labels, footer, inactive tabs |
| `--border` / `--border-strong` | hairline / mid gray | the same roles | card outlines, dividers / choice outlines, stat dividers |
| `--accent` / `--accent-text` | electric blue / white | the same | the order or submit action only; white on blue passes 4.8:1 |
| `--ink` / `--ink-text` | carbon / white | off-white / black | the dark button, the chosen choice line, the active progress bar, outlined buttons |
| `--white`, `--carbon` | | | the white button over pictures keeps these in both themes |
| `--gold-1` / `--gold-2` (`promoFrom`, `promoTo`) | sand gold | the same | the promo strip, the only gradient in the interface |
| `--on-dark` / `--on-light` | white / carbon | the same | text over a picture, chosen by the picture's `data-tone` |
| `--pin-store` / `--pin-service` / `--pin-charger` | carbon / gray / signal red | the same | map pins only |
| `--error` / `--ok` | brick / green | lighter tints | form messages and the success tick only |

Pictures carry the colour. The interface is white, ash, carbon and black, with one blue and the sand-gold promo strip.

## Typography

- One family: **Rethink Sans**, variable weight, a normal-width grotesk with a tall x-height. Do not swap in a wide geometric face: the proportions are part of the look. Weights: 400 for text, 500 for every heading, name, button, label and link. Nothing bolder except the 600 wordmark.
- Hero product name: 40 to 56px, centered at the top of the picture. Section headlines ("Meet Strata", "Find Your Charge"): 34 to 48px. Page titles on tool pages (inventory, demo drive): 32 to 40px. Ash-card and photo-card titles: 28 to 36px. Step headings in flows, article H2s: 24 to 28px. Small card titles: 20px. List items, choices and filter groups: 17px.
- Intro paragraphs under a headline: 17 to 20px in the muted gray. Body, forms, specs and articles: 14px with 20px line height. Footer and fine print: 12px.
- Headings 28px and up get `letter-spacing: -0.01em`; everything else is normal.
- Numbers lead: 28 to 36px figures with a 17 to 20px unit and a 14px label ("610 km" over "Range (WLTP est.)"), separated by thin vertical lines; on black bands they grow to 40 to 64px.
- **Title Case** for headings, buttons, navigation, tabs, labels and short sub-lines ("Order Now", "Find Your Charge", "Range (WLTP est.)"). Sentences in body copy stay in sentence case. No uppercase except the spaced wordmark (letter-spacing 0.5em).

## Layout, spacing and radius

- Header 56px. Text sections sit in a 1116px column; wide media and card rows in 1344px; side gutters 16 to 48px.
- Vehicle heroes are a carousel about 72 percent of the viewport tall: name, one underlined sub-link and two buttons stacked at the top, the product in the lower half, square arrows at the sides, dots at the bottom. Energy and About heroes fill the viewport.
- Sections are 40 to 120px apart. Ash cards pad 28 to 48px.
- Flow pages are numbered steps: a 24 to 28px heading, a column of choices or fields on the left, a rounded picture on the right.
- Radius: 4px on buttons, fields, chips, choices, segmented controls, tags and arrows; 8px on ash cards, outlined listing cards and every picture inside the page width; 0 on full-bleed heroes and bands; round only for swatches, dots, pins and the + button.

## Surfaces and depth

- No drop shadows on cards or buttons. The only shadow is a faint one under floating map controls (the finder panel and the zoom buttons).
- Gradients: the sand-gold promo strip, the fade of a picture into a black band below it, and the soft white-to-ash stage behind the "Explore" car. Nothing else.
- White page, ash cards (`--surface`) and pure black bands (`.band-black`) alternate. Specs, energy statistics and the end of a product page sit on black, and the footer turns black after them.
- Listing cards and choice rows have a 1px outline; the chosen row turns ash with a 1px ink line. Photo cards and ash cards have no outline.

## Signature elements

Keep the first four on every site; the home page shows all of them.

1. **The hero with everything at the top.** A picture edge to edge, the product name large and centered at the top, one underlined sub-link under it, then a blue button and a white button side by side (200 x 40px, 4px). The header is clear over it on product pages and solid above it on the home page.
2. **The bottom dock.** A fixed white bar: an "Ask a Question" field that searches the support answers, and a "Book a Demo Drive" button with a blue steering-wheel icon. On phones the main button follows the page: the drive button on the home page, a dark "Order Now" with a back-to-top square on product pages. Energy pages keep only the question field, tool pages shrink it to a chat square in the corner, and support, articles and about drop it.
3. **Numbers with dividers.** Three figures with small units and labels, separated by hairline verticals; bigger still on black.
4. **Ash and black.** Rounded ash cards for features and offers, pure black bands for specs and statistics.
5. **The big photo-card carousel.** 8px-cornered cards about 1024 x 580, a category at the top left, the name in 34 to 48px at the bottom left, blue and white buttons, the next card peeking, dark dots below.
6. **Product-page furniture.** A sand-gold promo strip at the very top, a translucent sub-navigation with the name and a dark "Order Now" that appears once the hero scrolls away, portrait feature cards with a round + button, and progress tabs under pictures.

## Components

- **Buttons:** 40px tall, 200px wide in heroes (128px minimum elsewhere), 4px corners, 14px at 500, Title Case. Blue (`.btn`) for order and submit; dark (`.btn-dark`) for every other primary action; white (`.btn-white`) beside blue over pictures and on ash cards; gray (`.btn-2`) beside dark on the page; outlined (`.btn-outline`, 3px inset line) on information pages and black bands; small black (`.btn-black .btn-xs`) in the promo strip. Hover only changes the fill.
- **Sub-links:** text in the surrounding colour, 500, with a 1px underline ("5.9% APR Available", "Enter Postcode", "Back to Top").
- **Segmented control:** an ash track with 3px-cornered segments; the chosen one turns white. Trims, conditions, payment, topics and location types. It scrolls sideways on narrow screens.
- **Progress tabs (`.ptabs`):** three or four columns under a picture, each with a top bar: 4px ink for the current step, 2px gray for the rest, whose text is muted. Choosing one swaps the picture above when the step names one.
- **Stats:** `.stats` of `.stat`, number with a `<small>` unit over a label; `.stats.big` on black bands.
- **Fields:** ash-filled, borderless, 40px, 4px, labels above in 14px 500 muted. Errors sit in reserved space below.
- **Choices (`.pick`, `.choice`, `.chip`):** 1px outline, 4px; chosen = ash fill and 1px ink line.
- **Inventory card:** white, 1px outline, 8px; a gray tag, the drawing, a 17px name, "Est $548/mo Financing · $33,400", two muted lines, then features with colour dots. The whole card is the link.
- **Filter column:** a segmented condition switch and collapsible groups of radios with a chevron, separated by hairlines.
- **Map finder:** the map fills the page under the header; a white floating panel at the top left holds the search, the type switch and the results; round pins coloured by type; zoom buttons at the bottom right.
- **Help article:** a sticky "In This Article" list on the left, a 774px column on the right with hairline tables and "Back to Top" links.
- **Footer:** one centered row of 12px links, footnotes above it, white or black to match the page end.

## Do and don't

- Do put the name, sub-link and buttons at the top of a product hero. Don't push the buttons to the bottom of a full-screen picture.
- Do keep blue for ordering and submitting; use the dark button for the other primary actions. Don't colour links, icons or headings blue.
- Do alternate white, ash cards and black bands. Don't tint the dark theme blue: dark is pure black.
- Do give every in-page picture 8px corners and every control 4px. Don't use pills, drop shadows on cards, or bold weights.
- Do state facts as numbers with units. Don't stack adjectives or put text inside pictures.

## Voice

Calm, exact and short, like a specification read aloud. Headlines are two to four words in Title Case ("Everything You Need", "Find Your Charge"); the line under them is one fact or one benefit. Prefer numbers to adjectives and say what happens next ("A specialist confirms every booking by email"). No exclamation marks, no em dashes, no "revolutionary", "game-changing" or "the future of", and no lorem ipsum.
