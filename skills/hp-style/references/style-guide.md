# Style guide

The look in one sentence: a white page broken by light gray bands, where rounded near-black banners each light up one product and carry a pale button, slanted blue stripes stand behind the product heads, and every button and label is written in plain sentence case.

## Tokens

All values live as CSS custom properties on `:root` (light) and `:root[data-theme="dark"]` (plus the `prefers-color-scheme` block) in `assets/template.html`, and as data in `tokens.json`. Change them there, never inline.

| Token | Light | Dark | Use |
|---|---|---|---|
| `--page` / `--band` | white / light gray | near black / one step up | the page and the breadcrumb / the full-width bands that hold strips, tiles, compare cards and the disclaimers |
| `--surface` | white | dark gray | compare cards, the light promo card, the disclaimers box, form cards, plan cards, dialogs, the added panel |
| `--tile-a` → `--tile-b` | white to pale gray | lifted gray to dark gray | the vertical gradient behind every product picture |
| `--text` / `--muted` | ink / mid gray | near white / light gray | copy and prices / notes, counts, SKUs, the range line on compare cards |
| `--border` / `--rule` | light hairline / mid gray | dark hairline / mid gray | row, spec and section dividers / the vertical rules between strip items, field borders |
| `--accent` / `--accent-ink` | deep blue / white | light blue / near black | every button, selected states, the stars, the free delivery meter |
| `--link` | deep blue | light blue | links, arrow links and the small blue labels ("Best for", "Key specifications", spec names, offer lines, "Most chosen") |
| `--stripe` | deep blue | the same | the slanted stripes behind the range head, the product stage and the light promo card |
| `--promo`, `--promo-2` | near black to blue-black | darker still | banners, slides, guide covers, the overview banner; with a `--glow` behind the product |
| `--pale` / `--pale-ink` | light gray / ink | the same | the only button on dark banners |
| `--ok` / `--err` | green / red | lighter | the stock ring and success boxes / errors |
| `--foot` | charcoal | darker | the footer and the FAQ band, dark in both themes |
| `--art-glow` | none | faint white rim and glow | keeps graphite products visible on dark tiles |

Colour has jobs. Blue is the only action colour and the only accent: buttons, links, stars, the small labels and the slanted stripes. Green only marks stock and success. Prices are ink, an offer is a line of blue text, and there is no sale colour or badge colour. Everything else is ink on white or gray, or white on near-black inside a banner.

## Typography

- **Funnel Sans** (variable weight) for everything: a geometric grotesque that stays calm at 500 in headlines and 400 in spec lists. Headlines are never bold.
- `.display` and page titles (40 to 72px, weight 500, normal letter-spacing, line height 1.05) for banner headlines, range titles, the support title and the overview product name. One or two lines; large but light. The line under the home hero headline is 24px at 500.
- Section titles (`.st`) are 28 to 56px at 500, sentence case, left aligned ("Our products", "Compare laptops for home").
- Product titles in rows and on the product page are regular weight (400) at 22 to 32px, long and descriptive like a spec sheet ("Glide 14 Laptop, 8-core, 16 GB, 512 GB SSD").
- Small blue labels (13px at 500) name what follows: "Best for", "Key specifications", a spec name over its value, an offer line, "Most chosen".
- Case, one rule: sentence case everywhere, for headlines, buttons, labels, breadcrumbs, filters, spec names and stock. Nothing is set in uppercase; the only capitals are a product's own model codes and SKUs.
- Buttons are 16px at 400. Body is 16px with a 1.5 line height, small print 13 to 14px.

## Spacing, layout and radius

- One column up to 1376px with a 16 to 40px gutter. Bands are 40 to 76px tall at the top and bottom; a band can hold several sections, each with its own title.
- Radius: 8px on buttons and fields, 12px on tiles, compare cards, the light promo card and the disclaimers box, 16px on feature media and guide covers, 20px on banners and slides. Only the hero pill control and the cart count are fully round.
- The hero spans the full page width with rounded corners. Other banners sit inside the column.
- Grids: six strip items, four tiles, three cards, three compare cards, three plans. Results are a 272px filter column beside rows of three columns (picture with compare, details, price and buttons). The product page is a wide gallery beside a narrower buy column.
- Below 1240px the header links fold into the drawer; below 900px the filters fold behind "Sort & filter"; below 820px the section bar folds into a drop-down; below 640px strips become ruled lists, rows stack and center, tiles go to one or two columns and the footer columns become accordions.

## Surfaces and depth

- Flat. No card shadows: gray bands, white cards without borders on the bands, white tiles with a soft vertical gradient and hairlines carry the structure.
- Blue is a shape as well as a colour: slanted blue stripes stand behind the product on the range head, the product stage and the light promo card, and the range picture is cut on a slant along its left edge.
- The dark banners are the only drama: a near-black gradient with one soft coloured glow behind the product and a drop shadow under the product art.
- Shadows only on things that float: the drawer, the compare sheet, the added panel and the section bar's drop-down.

## Signature elements

Keep the first four on every page that sells, and at least six on the home page.

1. **Rounded dark banners.** Near-black, 20px corners, a kicker line, a medium-weight display headline, one sentence and a single pale button; one product lit from behind on the other half. The home hero rotates them with a frosted pill control (arrows and dots, the current dot a long dash).
2. **The category strip.** Product cut-outs above short labels, split by thin vertical rules, on a gray band. On phones it becomes a ruled list with the picture on the left.
3. **Tiles with small blue buttons.** A rounded tile with the product on a white-to-gray gradient, a 24px title, one line of copy and a small blue "Shop" button sized to its word.
4. **Slanted blue stripes.** One or two parallel blue stripes leaning about 20 degrees behind the product: on the range head, on the product stage, and on the right half of the light promo card (a question with a near-black and an outlined button).
5. **The section bar.** A white sticky bar under the head of range and product pages: sentence-case links on the left (Benefits, Compare, Accessories, or Overview, Specs, Reviews) and one small blue button on the right. On phones it shows the current section's name with a chevron that opens the list, beside the same blue button; it never scrolls sideways.
6. **Compare cards.** Three white cards without borders on a gray band: name, product, a muted range line and a one-line summary, a blue "Best for" label over one sentence, a blue "Key specifications" label over spec lines split by hairlines, and Shop and Learn buttons sized to their words.
7. **Key specifications.** A small blue label over each value, split by hairlines, in the product buy column and on compare cards; the full specifications are a two-column table of hairline rows.
8. **The FAQ band and the disclaimers box.** A near-black band with a large white title, each question a white rounded row the full width of the column with a plus on the right; then, on product, range and guide pages, a white rounded "Disclaimers" box of numbered notes on the gray band with a close cross at the top right.
9. **The help band and the dark footer.** A full-width dark band with a big centered "How can we help?" and a row of line icons with labels; then the footer: "Related links" with a chevron, the country or region line, link columns (accordions on phones) and "Stay connected" with social icons and the newsletter, legal links split by pipes and the company line.

## Components

- **Header:** mark and wordmark, seven text links, an outlined blue "For business" button, then search, theme and cart icons; 64px tall with a hairline under it.
- **Breadcrumb:** white, 13px, sentence case, slashes between the steps, the current page in the same weight.
- **Arrow link:** blue text with a long thin arrow that moves 4px on hover ("Book a repair →").
- **Filter column:** sentence-case accordion titles with a plus or minus on the right, checkboxes with counts, category links, and a small dark promo card at the bottom.
- **Toolbar:** "4 of 13 products", an outlined "Compare (n)" button, and a bordered sort box with "Sort by" in a cell of its own.
- **Catalog rows:** the picture with "Add to compare" under it; a blue offer line, a regular-weight descriptive title, blue stars, a bold summary, values split by small squares and a muted SKU; on the right the stock ring with "In stock", the struck previous price with "Save", the price in ink, and two small buttons, "Add to cart" in blue and "See product" outlined.
- **Product page:** breadcrumb, the stage on slanted blue stripes with a thumbnail strip and arrows, a blue offer line, stars, title, bold summary, price block, colour swatches, two buttons (an outlined monthly plan link and the blue add button), a student or teacher line, the stock ring, key specifications, "See all specs" and three service lines with icons; then the section bar with "Add to cart" on the right, the overview, the full specifications, reviews and related tiles.
- **Buttons:** 8px corners, sentence case, 16px at 400, 12 to 16px side padding, sized to their words with a 112px minimum: 48px tall for main actions, 36px for small ones (44px on touch screens). Blue filled for the main action, a 1px blue outline for the second, near-black filled (`.btn-ink`), and pale gray on dark banners (`.btn-pale`).
- **Reviews:** small pale blue cards with stars, a bold line, the quote and the name.
- **Support pair:** two thin-bordered cards with a line icon, a title, one sentence and a blue arrow link.
- **Plans:** white cards on the page, the chosen one with a 2px blue border and a blue "Most chosen" label, a big price at 500 with "per person / month", ticks in blue, the term switch above them as a bordered segmented control.
- **Steps:** large thin blue numbers ("01") over a title and a line, split by vertical rules like the strip.
- **Forms:** bold labels above 48px fields with an 8px radius, errors in a reserved line under each field, a blue submit in sentence case, a success box with a green left border.
- **Added panel:** drops in at the top right with a green check, the product and two small buttons; closes after six seconds.

## Do and don't

- Do keep the banners dark and the page light. The only full-width dark sections are the FAQ band, the help band and the footer.
- Do give each dark banner one product and one button. Don't stack two buttons or two headlines in a dark banner; the light promo card may carry two buttons.
- Do keep blue for actions, labels and the stripes. Don't add a sale colour, yellow badges or coloured prices.
- Do write long, factual product titles and short headlines. Don't write slogans in product titles.
- Don't set headlines in bold or with tight letter-spacing, set buttons, labels or breadcrumbs in uppercase, let the section bar scroll sideways on phones, round the buttons into pills, add card shadows or borders to cards on a gray band, use gradients on buttons, use emoji or icon fonts, or copy another company's logo, product names, wallpapers or typeface.

## Voice

Plain, confident and specific. Headlines name the product or the outcome and often carry a number ("Glide 14, now $649", "Most repairs back within a week"). Labels are short verbs ("Shop", "Add to cart", "Book a repair", "See all specs"). Specs are written as values, not adjectives ("Up to 14 hours", "1.39 kg"). Help copy answers one question per sentence. No exclamation marks, no "revolutionary", no fake urgency.
