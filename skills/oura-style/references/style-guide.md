# Style guide

The look in one sentence: warm oat paper with two headline voices (a condensed editorial serif for statements, a light grotesk for names and titles), charcoal pills with one clear blue for buying, inset rounded panels that the header slides over, and a page that ends in large rounded corners over a dark footer.

## Tokens

All values live as CSS custom properties on `:root` in `assets/template.html`, and as data in `tokens.json`. Change them there, never inline.

| Token | Oat (default) | Walnut | Use |
|---|---|---|---|
| `--bg` | warm oat paper | warm near-black (never `#000`) | the page |
| `--surface` | a step darker oat | a step lighter walnut | quote cards, FAQ rows, the buy box, the spec panel, form cards |
| `--field` | near-white oat | a step lighter than the page | inputs, option rows, the floating header bar |
| `--panel-1` / `--panel-2` | pale oat to warm sand | lifted walnut to the page | the inset hero panel's top-to-bottom gradient |
| `--text` / `--text-muted` | warm charcoal / warm grey | oat / soft oat | headings, leads and body / meta, notes, labels |
| `--border` | pale sand | dark walnut | hairlines, option rows, outlined chips |
| `--accent` / `--accent-text` | warm charcoal / oat | oat / walnut | ordinary pills, filled round buttons, chosen chips |
| `--buy` / `--buy-text` | clear mid blue / white | lighter blue / near-black | buying only: add to bag, check out, shop, join |
| `--ink`, `--slate`, `--navy` | near-black, blue-grey slate, deep navy | deeper versions | the bands that end a page; slate is also a page tone |
| `--foot` | charcoal | deeper walnut | the footer under the page |
| `--on-ink` | oat | oat | text on bands, photographs and the footer |
| `--chip` | translucent charcoal | translucent walnut | chips laid over photographs (with a backdrop blur) |
| `--clay` | earth red | lighter clay | the bag count and journal topic names, nothing else |
| `--error`, `--ok` | muted red, sage | lighter red, lighter sage | field errors; "added" notes |

**Page tones.** A view can set `data-tone` and the router copies it to `<html>`: `stone` (a cool pale grey, for the shop), `sand` (a deeper oat, for the about page), `white` (near-white, for contact) and `slate` (a whole page in blue-grey with cream text, for a topic or making page). Stone, sand and white apply to the light theme only; slate has its own dark version. Use at most one tone per view.

**Colour rules.** Oat, sand, charcoal and walnut carry the page. Blue appears only on buying actions, one per screen. Bands that close a page may be near-black, slate or navy; a page may hold two bands at most. Colour otherwise comes from the photographs and the products.

## Typography

- Two families. **Instrument Serif** (condensed, high contrast, with an italic) sets statements, figures, page heroes on photographs, values, quotes and the footer's letters line. **Hanken Grotesk** (a neutral grotesk, variable 100 to 900) sets everything else and, at weight 300, the second headline voice.
- **The serif voice:** display `clamp(48px … 96px)` at line-height 1.04 and letter-spacing -0.03em; statements and figures `.h2.xl` up to 80px; `.h2` up to 72px at -0.025em. Statements and figures are centred; hero lines on photographs and split titles sit left.
- **The light grotesk voice (`.lt`):** weight 300 at `.l1` up to 80px (page titles, the club hero), `.l2` up to 60px (family names in the shop, section titles on product and FAQ pages), `.l3` up to 40px (split titles, list titles, feature names), `.l4` 24px (card titles). Letter-spacing -0.025em. Product names on the product page are the grotesk at 400, 40px, -0.04em.
- **Mixed headlines:** a light grotesk line can end in a few words of the serif italic (`<h1 class="lt l1">Poured slowly, <em>dated by hand</em></h1>`). Use it for page titles of the journal, the about page and topic pages, once per view.
- Captions on photographs are the grotesk at 300, 28 to 40px.
- Body is 16px at line-height 1.5; leads are 18 to 24px at -0.02em in the text colour (not grey); article text is 18px.
- Labels: the kicker (`.kicker`) is 12px (16px with `.lg` on bands), weight 700, uppercase, 0.05em tracking. Tags (`.tag`) are 12px, 700, uppercase, oat on ink in a 4px box. Footer column headings are sentence case. Nothing else is uppercase.
- The wordmark is live text in the grotesk: uppercase, weight 300, letter-spacing 0.22em, 22px in the header (18px on phones) and 40px at weight 200 in the footer. Never add a bar, accent or other mark above or across a letter.

## Spacing, layout and radius

- Content width 1312px with a fluid gutter (16 to 64px). Sections run 72 to 136px of vertical padding (`--sec`).
- **Inset panels** (`.panel`) sit 8 to 16px off both edges of the viewport and round by 24px. The home hero is a graded panel; the club and workshops heroes are photo panels (`.photo-head`) with the text at the top left and one line at the bottom left; topic heroes are split panels (`.split-hero`). Add `.lift` and the panel slides up under the transparent header.
- **The page sheet:** `main` ends in large rounded corners (`--r-block`, 24 to 48px) over the dark footer. When the last section is a band, the band takes those corners.
- **Edge photographs:** in split rows a photograph can run to one edge of the viewport and round only its inner corners (`.edge.left`, `.edge.right`, the about page's scroll row, the product gallery).
- Grids: four items across in the shop and shelf (two on phones), three quote cards or picture cards, a 1.62 : 1 split in bands, four stats with vertical hairlines, four value cards.
- Radius: pills, chips and round buttons fully round; cards, story cards, quote cards, paper cards, FAQ rows, option rows and inputs 8px; split photographs, galleries and the shop's hover card 24px; the assurance and spec panels and the page end 48px; tags 4px. The dropdown panel rounds its lower corners by 32px.

## Surfaces and depth

- Flat paper. Depth comes from tone steps (page, oat card, field) and from bands, not from shadows. The only shadows are under the dropdown panel and the fixed buy bar.
- The hero panel carries a soft vertical gradient; the shop's assurance panel a warm clay-to-sand gradient; the journal's list panel a faint warm gradient. Photographs with text on them get a scrim.
- The header is transparent; once the page scrolls it becomes a floating bar, inset and rounded 12px, in translucent paper with a blur.

## Signature elements

These make the style recognizable. Home uses most of them; every other view keeps at least three.

1. **The inset panel under a transparent header.** The hero sits in a rounded panel held off the screen edges, the header lies over its top, and the headline is either a centred serif over a product on silk or a left-aligned light grotesk on a photograph.
2. **Two headline voices.** Condensed serif statements and figures, light grotesk names and titles, and the occasional mixed line that ends in the serif italic.
3. **Charcoal pills, one blue pill for buying, round buttons.** 48px pills and circles for every action; one filled circle marks the forward direction; blue only where money changes hands.
4. **Chips laid over photographs.** Story cards carry a dark translucent chip with an icon, a cream round plus that opens a short note, and a light caption at the bottom, in a rail closed by a hairline and two arrows.
5. **Bands that close the page.** A near-black, slate or navy band with one picture card and paper cards with round arrows, ending in the page's rounded corners over the dark footer.
6. **Products straight on the page.** In the shop, families of products stand on the page colour with their names centred below, each family headed by a light grotesk title and a "From" price, with outlined arrows to scroll the row.

## Components

- **Notice line:** one centred 13px bold sentence above the header.
- **Header:** the wordmark on the left, up to five links centred (the first one or two can open dropdown panels and carry a chevron), round theme and bag buttons on the right; the bag shows a clay count. Links never wrap: `fitNav()` adds `.compact` whenever they do not fit, and they move into `#menu`, a full-screen sheet with large light grotesk links and a short list of smaller links.
- **Dropdown panels (`.mega`, opened by `[data-mega]`):** drop from the top of the page behind the header row, in paper with lower corners rounded 32px and a soft shadow, while the rest of the page blurs behind a scrim. Two kinds: the product panel (two picture cards with a light caption and a cream round arrow, then a list with small product pictures and a blue round arrow on the "shop everything" line) and the topic panel (one picture card, then two columns of links, each with a 24px line icon).
- **Statement:** a centred serif line, a lead and two charcoal pills.
- **Figure:** a centred serif line with a footnote marker (`sup.fn`) that links to the notes at the end of the page, a lead, a small line and one pill.
- **Items:** a product picture on a transparent background straight on the page, the name in the grotesk at 20px and the price in grey, centred; a pale 24px card appears on hover.
- **Shop family:** `.family` with a light grotesk title, a "From" line with an optional tag, two outlined round arrows, and a sideways row of items ending in one photograph.
- **Assurance panel:** a warm gradient block with a centred serif title and four small icon facts.
- **Quote card:** an oat card, a small ink tag, the quote in the serif at 22 to 26px, initials and a first name.
- **Bands:** `.band` (near-black), `.band.slate`, `.band.navy`, holding a 16px kicker, `.feature` (picture card with a cream tag, a light caption and a cream pill) and `.paper` cards (one line, a date and a round arrow that turns 45 degrees on hover). The page's notes sit at the bottom of the last band.
- **Product page:** a big rounded gallery panel flush with the left edge, a pager of arrows and dots; breadcrumbs, a tag, the name, a note, a row of round swatches (scent, glaze or colour; the chosen one ringed with a gap), the choice, size and price line, a "Size" label with an italic serif aside, 8px option rows with a check circle, then a buy box (oat, 8px) with a quantity stepper and the blue "Add to bag" pill. Below: a light grotesk section title over three picture cards, filled FAQ rows, and a large rounded spec panel with icon columns. A bar fixed to the bottom with the name and a blue pill appears once the buy box has scrolled away.
- **FAQ rows:** filled oat rows, 8px round, the question in medium weight and a plus that turns into a cross.
- **Outlined chips:** `.ochip` (an icon and a word in a full pill outline, two columns) for topics, and `.tchip` (a small outlined pill with a clock and a time) above split titles.
- **Feature tabs:** a list of large light grotesk names (the chosen one in full colour with a short note under it) beside a navy panel with a big serif number, a line and a picture, plus a counter and arrows.
- **Stats:** four serif numbers with small grey labels, separated by vertical hairlines; on the about page, large serif numbers on the left of full-width hairline rows with a short line on the right.
- **Journal:** a mixed headline with topic chips; one large and three stacked overlay cards; three topic cards with a mixed caption and a cream round arrow; a rounded list panel of rows (picture left, author in clay and date, a light grotesk title, a line) with a count and a "Load more" pill.
- **Article:** a clay topic, a grotesk title at 36px, an 8px picture, an author and date line, an 18px column with grotesk subheads and a serif italic pull quote; a side column with recent notes and a sticky picture card with a chip and a cream pill.
- **Contact:** a charcoal title band under the header with a light grotesk title, then rows with a light grotesk title on the left and the form or the details on the right.
- **Forms:** an oat card, labels above 8px fields, errors floating under each field, one charcoal pill to send, and a success panel that repeats what was sent. The footer's letters field is a dark 8px field with a round arrow inside.
- **Footer:** charcoal with a soft radial lift, the wordmark and address, the letters line in the serif with its field, three link columns with sentence-case grey headings, a hairline, small legal links and the copyright, and an outlined "Back to top" pill.

## Do and don't

- Do set statements and figures in the serif and names and titles in the light grotesk. Don't set body copy in the serif, or statements in a heavy grotesk.
- Do use pills and circles for every action, and keep blue for buying. Don't put blue on ordinary links or on more than one action per screen, and don't use square buttons.
- Do use pills for filters, toggles and segmented switches, and 8px rectangles for sizes and product options, inputs and FAQ rows. Don't make a size or option picker out of a row of pills.
- Do keep the page oat or one of the four tones, and close long pages with a band. Don't use pure white or pure black, bright section colours, or more than two bands on a page.
- Do put chips and captions on photographs, with a scrim. Don't put body copy or forms over pictures.
- Do let one panel per view slide under the header. Don't nest panels.
- Don't use emoji, icon fonts, auto-advancing carousels, parallax or video backgrounds.

## Voice

Warm, plain and specific, like a maker talking across a counter. Say what a thing is made of, how much of it there is and what to do with it (two tablespoons, ten minutes, sixty jars). Short sentences, gentle verbs (slow, settle, wind down), no superlatives, no exclamation marks and no wellness claims or hype ("miracle", "clinically", "transform", "luxury", "game-changing"). Numbers are exact and true, with a footnote when they need a qualifier; prices sit beside the product, never hidden.
