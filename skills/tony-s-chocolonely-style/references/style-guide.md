# Style guide: Tony's Chocolonely style

The look in one sentence: page after page of bright tomato red, broken by bands of green, blue and orange, each opened by a headline of uneven slab capitals that fills the width, with hand-cut paper cards, tilted white-framed photos and flat lemon buttons laid on top.

## Tokens

All values live as CSS custom properties on `:root` in `assets/template.html`, and as data in `tokens.json`. Change them there, never inline.

| Token | Light | Dark | Use |
|---|---|---|---|
| `--paper` / `--paper-2` | white / cool light gray | warm near-black / one step lighter | the plain bands / gray bands, chips, steppers |
| `--card` | white | dark paper | paper cards (`.paper`), white panels and question bars |
| `--frame` | white | off-white | the border of framed photos and the big footer email field; stays light in dark mode, like a print |
| `--ink` / `--ink-soft` | near-black / warm gray | off-white / light gray | text / metadata |
| `--line` | ink at 16% | off-white at 16% | dividers in lists and the basket |
| `--red` | tomato red | the same hue, deeper | **the house color**: hero, promise, FAQ, footer |
| `--red-deep` | deep red | pale pink | small group titles on red bands (the FAQ) |
| `--green` `--blue` `--orange` | grass green, cobalt blue, orange | deeper | the bands that break up the red; orange also carries a product page |
| `--yellow` | lemon | slightly softer lemon | primary buttons, tags, the split bar; the same in both themes |
| `--pink` `--purple` | product-tile colors | deeper | only behind product art |
| `--shout` | red | light red | headline color on white bands |
| `--grey-shout` | blue | light blue | headline color on gray bands (the journal), years on timeline cards |
| `--on-color` | off-white | off-white | headlines on red, green and blue; text on blue |
| `--red-ink` | black | off-white | body text on red (black passes contrast on this red; white does not in light mode) |
| `--green-ink` | ink | off-white | body text on green |
| `--btn` / `--btn-ink` | yellow / ink | the same | primary buttons |
| `--btn-2` / `--btn-2-ink` | blue / white | deeper blue / white | secondary buttons |
| `--tick` | green | light green | checkmarks in product lists |
| `--focus` / `--danger` | blue / red | yellow / light red | focus rings / form errors |

Bands are set with one class: `.on-red`, `.on-green`, `.on-blue`, `.on-orange`, `.on-grey`, or none for white. Each class sets `--band`, `--band-ink` and `--band-shout`, so everything inside picks the right text and headline colors. A `.paper` card resets to ink on card, whatever band it sits on.

## Typography

- Two families. **Bitter ExtraBold** (display, weight 800) for shout headlines, page titles, prices, years, step numbers and pull quotes: a sturdy bracketed slab, set at -0.015em on shouts and titles and -0.01em elsewhere, with a rough printed edge from the `#rough` (shouts) and `#rough-sm` (titles, numbers, card headings) filters in the sprite. **Zilla Slab** (400 and 700) for everything else: body, nav, buttons, labels, card titles.
- **Shout headlines** (`.shout`) are uppercase (set with CSS, written in normal case), line-height 0.92. The script splits them into letters with small, fixed rotations, offsets and scales, so the capitals look stamped by hand, then sizes each line to fill the width of its container (28 to 260px). A headline written as one `<span>` per line keeps those breaks on wide screens; on narrow screens any headline is re-broken into balanced lines that each fill the width, so a short last word comes out bigger. Without JavaScript they fall back to a fluid size and wrap normally.
- One shout opens every band that has a title. Keep them short: two to five words. A long sentence never goes in a shout.
- Page titles that must stay readable as a sentence (product name, article title) use `.title`: the display face at 38 to 68px, not fitted.
- Body: Zilla Slab 18px, line-height 1.5. Leads (`.lead`) are bold, 18 to 22px, at most 40 characters wide, centered under shouts.
- Nav links, buttons, chips and tags are bold and lowercase ("fill a box", "our promise"). Card headings in a card row use the display face in uppercase and the band's shout color (red on white cards); headings in panels, bubbles and lists stay bold sentence case in the text face.
- Prices and amounts in the display face: "$29", "$6.10".

## Spacing and layout

- Everything is a full-width band. Content inside sits in `.wrap`: at most 1400px, with 16 to 40px side padding. Bands have 40 to 88px vertical padding (`.tight` for page heads: 24 to 40px).
- Red carries most of the site. A content page (promise, FAQ, a story) can stay red from the head to the footer; a band that follows one of its own color drops its top padding so the page reads as one sheet. Break the red with a white band for products, a green, blue or orange band for one idea, and a gray band for the journal.
- The header has no color of its own: it takes the color of the view's first band.
- Inside bands: two-column splits (photo and copy, numbers and a card), rows of three or four paper cards, four-column product and journal grids (two on phones), speech-bubble pairs, arrow-number rows, and horizontal rails with square arrow buttons.
- Radius is 0 everywhere except the round add button on product tiles.

## Surfaces and depth

- Flat color, no gradients behind content, no glass, no blur.
- **Paper cuts:** cards and photo frames are clipped to slightly irregular quadrilaterals (`--cut-a`, `--cut-b`, `--cut-c`), drawn by a `::before` layer so focus rings are not clipped. Cards in a row cycle through the three cuts with `:nth-child`. Speech bubbles use `--cut-bubble`, which adds a tail on the left.
- Buttons, chips, product squares, journal thumbnails, panels and question bars are true rectangles. The contrast between straight blocks and cut paper is part of the look.
- The only shadow is a soft drop shadow under tilted photo frames.

## Signature elements

Keep at least four on every page.

1. **A red site.** Tomato red is the house color; long pages stay red from head to footer, and green, blue, orange, white and gray bands break it up.
2. **Fitted stamped capitals.** Every band title is a shout headline stretched to the band's width, with jostled letters, in white on color and red on white.
3. **Tilted framed photos.** A thick white frame with a caption strip, rotated about 2 degrees, on a colored band (`.snap`).
4. **Hand-cut paper cards.** White (or dark paper) cards with uneven edges laid on colored bands: centered text, a red stamped heading, a yellow button at the bottom (`.paper`). Speech bubbles are the same paper with a tail (`.paper.bubble`).
5. **Flat lemon buttons.** Lowercase bold labels on straight lemon blocks; secondary buttons are straight blue blocks with white labels (`.btn.alt`); arrow buttons are 48px yellow squares; the add button on a product is a yellow circle.
6. **Product squares on solid color.** The product centered on a flat colored square, name, size and price under it, and the round add button.
7. **Plain honest numbers.** The split (amounts over bars, where the money goes) and the blue arrow row (`.arrows`) of big figures. Use them only for real numbers.
8. **Hand notes and drawn routes.** A lowercase aside with a drawn curl arrow beside a photo or product, and a process drawn as flat red and blue pictures joined by a dotted line.

## Components

- **Header:** a 60px bar with no color of its own: the script gives it the color class of the view's first band. Brand mark and name in bold lowercase, small lowercase nav, then theme, search, account and basket icons on the right. Search opens a strip under the bar (`#search`) and sends the words to the shop as `?q=`; under 480px the account icon moves into the menu sheet. Under 1100px the nav becomes a menu button on the left that opens a full-screen red sheet with giant links.
- **Hero:** a red band with a framed photo (and one hand note under it) on one side and a stacked shout, a lead and two buttons (yellow and blue) on the other. Scattered paper stars and seeds (`.bit`) at the edges, three or four at most.
- **Band title:** `.shout.band-title` with `data-fit`, then an optional centered lead, then the content. `.start` aligns it left (the journal).
- **Rail:** `.rail-head` with two square arrow buttons and a "shop all" button, then `.rail` of product tiles that scrolls sideways with snap points.
- **Product tile:** `.tile` with `.tile-media` (color from `--tile`), `.tile-name`, `.tile-meta`, `.tile-price` and `.add`. A `.promo` card can take two cells of the grid.
- **Product page:** a band in the product's color (`.on-orange` in the sample) with the product art large and unframed on the left; on the right a white `.panel` with breadcrumbs, a red stamped title, the price, options, quantity and a wide yellow button, then a `.ticks` list; under it separate white question bars (`.facts.rows`).
- **Card row:** `.cards` (three) or `.cards.four` of `.paper` cards: an image clipped with `.cut-img`, or a big number (`.num`) or year (`.year`), a stamped heading, one or two sentences, a button.
- **Speech bubbles:** `.bubbles` of `.paper.bubble`, two columns set out of step, each a question in quotes and a plain answer.
- **Arrow numbers:** `ol.arrows`, four blue chevrons in a row with a big figure and a short label.
- **Hand note:** `.doodle`, one short lowercase aside tilted 3 degrees with a drawn curl arrow (`#d-curl`) pointing at a photo or a product. One per screen at most, on a band, never inside a paper card.
- **Route:** `ol.route`, three to five stops, each a flat drawing in red, blue and yellow with a red display-face time and one plain line, joined by a dotted red line (arcs on desktop, a dotted column on phones).
- **Timeline:** `ol.timeline` of paper cards in three columns set out of step, the year in blue.
- **Journal card:** `.post-card` with a square, unframed thumbnail, a yellow tag and date, and a bold title, four across on a gray band.
- **Rows:** on white, `<details>` rows divided by `--line`; on a color band, add `.rows` to the container and every question becomes its own white bar with a small chevron on the right that flips when it opens. The FAQ (`.faq-list`) runs the bars about 1100px wide under small lowercase group titles in `--red-deep`.
- **Contact letter:** a `.paper.letter` that opens with a one-line greeting to the team, topics as yellow chips, a message, and the sign-off fields; a paper clip drawn in line art on the corner.
- **Forms:** bold labels above 50px fields with a 2px ink border and square corners; errors appear in reserved space under the field; a short bold success message replaces the form.
- **Footer:** a red band with a shout, a lead in ink, a big white email field with a yellow button, four link columns and a small white paper card (a tip, a fact) on the right, then one line of small print.

## Do and don't

- Do let shouts fill the width. Don't center a small headline in a big band.
- Do keep body text in Zilla Slab and lowercase labels on buttons. Don't set paragraphs in the display face.
- Do put hero and story photos in white frames and tilt them. Thumbnails in lists and product squares are plain squares, not framed. Never round photo corners.
- Do keep the palette to the band colors plus product colors. Don't add gradients or pastels; buttons are yellow, or blue for the second choice.
- Do pick contrast per band: black on red, ink on green, orange and yellow, white on blue. Headlines are white on every saturated band.
- Don't rotate cards or text blocks; only photo frames and hand notes tilt, and letters jostle.

## Voice

Warm, cheeky and plain-spoken about something serious. Lead with the mission in one short line, then the practical bit. First person plural, talking to one reader. Lowercase button labels that sound like a person ("fill a box", "lend a hand", "sign me up"). Admit what you can't do. No em dashes, no hype words ("revolutionary", "premium", "artisanal"), no exclamation marks in headlines, no lorem ipsum.
