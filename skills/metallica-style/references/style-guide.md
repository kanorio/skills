# Style guide: Metallica style

The look in one sentence: white paper and solid black bands split by huge shard-shaped diagonals, every page opening on a full-bleed picture with a short title in bold capitals, faint giant words spaced out behind the section heads, grainy charcoal date cards, thin-line rails, and a red fan club band before a black footer.

## Tokens

All values live as CSS custom properties on `:root` (light) and `:root[data-theme="dark"]` (plus the `prefers-color-scheme` block) in `assets/template.html`, and as data in `tokens.json`. Change them there, never inline.

| Token | Light | Dark | Use |
|---|---|---|---|
| `--bg` | neutral white paper | charcoal | paper sections, the page |
| `--surface` / `--surface-2` | white / light gray | one and two steps above charcoal | form fields / quiet fills |
| `--well` | light gray | the same | product and gallery image wells (studio backdrop) |
| `--text` / `--text-muted` | near black / mid gray | white / light gray | headings and body / dates, captions, counts |
| `--border` / `--border-strong` | light rule / ink | dark rule / white | hairlines / the rule under list heads |
| `--accent` / `--accent-text` | ink / white | white / ink | solid buttons (add to cart, send, hide menu) |
| `--signal` | crimson | brighter crimson | sale prices, the sale category, errors |
| `--club` / `--club-text` | deep club red / white | the same | the fan club band, the fan club page strip, club tags, the cart count |
| `--stage` / `--stage-text` / `--stage-muted` / `--stage-border` / `--stage-signal` | black and its text roles | a deeper black and the same roles | picture heads, black bands, the store front, the footer; `--stage-signal` is the red progress line, slide dot and sale dot |
| `--coal` | charcoal | a gray above the charcoal paper | grainy date cards |
| `--wm-paper` / `--wm-stage` | ink at 4.5% / white at 7.5% | white at 5% | watermark words |

Three surfaces: every section is paper (the page background), `.stage` (black) or red (the club band). The `.stage` class swaps a set of surface variables (`--on`, `--on-muted`, `--hair`, `--rule`, `--fill`, `--fill-text`, `--sig`, `--ground`, `--field`, `--wm-ink`, `--bar`), and every component reads those instead of the theme tokens directly, so the same button, tab, rail or card works on black and on paper. `.grain` adds light specks to a dark fill (date cards, the store front). In dark mode the paper turns charcoal and the stage turns a deeper black, so the cuts still read; the date cards sit a step lighter than the paper.

Red has two jobs: the club (one large red band before the footer on every page, the strip on the fan club page, club-exclusive tags) and signals (sale prices, the red dot on sale tags, the progress line on black, errors). Headings and body text are never red.

## Typography

- **Jost** for headlines, navigation, labels and watermark words: a geometric sans with a variable weight axis. **Figtree** for reading and controls: body text, buttons, tabs, card names, prices and form labels.
- Headlines: Jost 700, uppercase through CSS (write the source in normal case), letter-spacing +0.01em, line-height 1 to 1.15. Sizes stay modest: picture-head titles 60px, article and product titles and menu headings 40 to 48px, section heads 34px, date card cities 28 to 30px, card titles 21 to 24px. Big pictures carry the volume, not giant type.
- Sub-lines on pictures: Jost 400 in uppercase at 16 to 21px with 0.05em tracking ("Forty-one nights on five continents").
- Labels and navigation: Jost 700 at 12px, uppercase, 0.08 to 0.1em tracking.
- Buttons: Figtree 700 at 15px, uppercase, 0.15em tracking, 40px tall. Filter words and card links: 13 to 14px with 0.14 to 0.16em tracking.
- Small caps text (product and card names, dates, breadcrumbs, the small section links): Figtree 700 at 10 to 12px, uppercase, 0.1 to 0.16em tracking.
- Body copy: Figtree 400 at 13 to 15px; articles at 16px with a 1.65 line height.

## Spacing, layout and radius

- Page width 1200px with a fluid 16 to 48px gutter; articles and legal text sit in a 760px column.
- Sections have 56 to 104px of vertical padding, plus part of the cut height when a section ends in one.
- Section heads are a row: a 34px heading on the left, one small spaced-caps link on the right ("View all tour dates", "Shop now"), no arrow. List pages put a 1px ink rule under the heading ("Latest updates...", "Explore releases...") with a sort or year menu on the right.
- Grids are tight: date cards, category tiles and record cards sit 6px apart; products and news 16px apart with more room between rows.
- Radius is zero everywhere: buttons, fields, cards, images, tiles, size boxes. Two exceptions: the album page's small "Listen" pill and the round play mark on videos.

## Surfaces and depth

- No drop shadows on cards or buttons. Depth comes from the black and paper bands and the diagonals between them. The one shadow is under the tilted member pass on the club band.
- Paper carries a very fine grain over the whole page (`illustrations/grain.svg`), multiplied on light and screened on dark. Dark fills that need texture (date cards, the store front) use `.grain` for light specks.

## Signature elements

These make the style recognizable. Keep at least five on the home page and the cut, the picture head and the club band on every page.

1. **The shard cut.** Sections end in a tall diagonal (`.cut`) filled with the next section's color, with one long thin shard of it piercing back. Use `.cut.to-paper`, `.cut.to-stage` or `.cut.to-club`, and `.cut.fall` to flip the direction. Alternate directions down the page.
2. **Picture heads.** Every inner page opens on a full-bleed picture with a dark veil, a centered 60px title in bold capitals (and at most a label, a sub-line or one outline button), then a cut. The article head is the picture alone; the title follows on paper. The home page uses the same frame as slides with the copy at the bottom right.
3. **Watermark words.** One word per section (`.wm`), huge, faint, solid and spaced about half an em apart, behind the section head and clipped by the section: NEWS, DATES, TOUR, STORE, MERCH, RECORDS, HELP. Use the section's subject, one word. Never on top of content.
4. **Date cards.** Grainy charcoal cards: the date in light 21px capitals, the city in bold 28 to 30px capitals, the venue, all at the top; stacked small-caps links at the bottom, sold-out lines struck through.
5. **Rails.** Horizontal rows of cards with a hairline under them, a thicker segment that shows the scroll position (ink on paper, red on black) and two arrows at the right.
6. **The club band.** A red band cut diagonally from the paper above, a short call in white capitals at the right with an outline button, a tilted member pass, and the black footer rising into it with its own shard.
7. **Square outline buttons.** 1px outline, 40px tall with a 44px hit area, 15px spaced capitals; they invert on hover. Solid only for commerce and sending. The small version is kept for the store's "Hide menu".
8. **Solid feature icons.** Perks and help topics use original solid glyphs, 48px for perks and about 100px with scratched grain for store help; the footer's sibling links use 38px solid glyphs. Interface icons (menu, search, account, cart, arrows) stay as 2px line icons.

## Components

- **Header:** transparent over the first picture, not sticky. The menu button at the left on every width; eight links in two groups of four around the mark (hidden below 1100px); the theme toggle, account and cart at the right. The menu button combines a small magnifier and lines. The current link gets a 2px underline. On the product page the header turns solid white with a hairline.
- **Menu:** a white full-screen sheet: "Close" with a cross at the top left, the mark in the middle, a search field with an underline, then two columns of 48px headings (32px on phones), each followed by slash-separated small-caps sub links. On phones it is one list of headings with a chevron that opens each group, and the social icons below.
- **Home slides:** two or three slides on one picture frame, each with a 48px title, a sub-line and one small outline button at the bottom right, arrows at the sides and short line dots (red for the current one). Nothing advances on its own.
- **Date card:** see signature element 4. On the tour page three per row; on home and in rails 3.6 per view.
- **Home promos and photo wall:** after the slides, two framed promo cards (a 6px red or gray frame, picture, label, title, one line), offset in height; before the club band, a black "On the road" section with a dense mosaic of photos, two of them double size.
- **Show page:** picture head with the date, the city as the title, the venue, a row of small outline buttons (tickets, packages, a struck-through sold-out one, a solid "More info") and "Prev show" and "Next show" at the sides; then plain info sections with 34px heads under a hairline, and a merch rail.
- **News:** small cards (16:9 picture, a tiny date, a bold small title); on the news page, feature rows with a large picture and text alternating sides, each with a small "Read more" outline button; then a three-column grid with a year menu and square page numbers.
- **Product card:** a square light-gray well, a "Quick view" outline bar on hover, tags under the picture (black, black with a red dot for "Sale", red for "Club exclusive"), the name in small caps, the price with the old price struck through and the new one in crimson.
- **Store front:** the whole page on grainy black: big word tabs (a select on phones) over a product rail, category tiles with labels on a dark fade, record cards with an outline "Explore", "Shop by price" outline squares, then a cut to a paper help row with four large solid glyphs with scratched grain.
- **Store listing:** breadcrumbs with ">", a solid "Hide menu" button, the item count, a sort menu, a 240px side menu (categories with the sale one in red, price checkboxes) and three product columns, square page numbers at the bottom right.
- **Product page:** thumbnails stacked at the left of a square gallery, then breadcrumbs, a tag, a 40px title, a short line, the price, size boxes three per row (1px outline, a 2px outline when chosen, struck through when sold out), a size chart link, a quantity stepper, a solid "Add to cart", and Description, Shipping, Size chart toggles.
- **Releases:** filter words with an underline on the current one (All, Albums, Live, Singles and EPs, Videos), a sort menu, four square covers per row with "Released" dates and small caps titles.
- **Album page:** picture head with the release date and a "Stream the album" button; a "Listen" pill, the line-up as role and name pairs, the cover at the right; then the track list (numbers, bold titles, a listen or watch icon) beside the liner notes; a black video band and a merch rail.
- **Tabs:** two words ("Video", "Photo") at 26px; the current one bright, the other dimmed. Real `role="tab"` buttons with arrow-key support.
- **Fan club page:** a picture head with a red strip rising across its bottom carrying the title and two small buttons at the right; a centered heading with one paragraph; six perks in a 3 by 2 grid (48px solid glyph, small caps title, one line); the signup form.
- **Help:** a "Create a support ticket" button at the top right; one block per subject (Store, Tour, Fan club) with a 34px heading and three columns of question lists in small text, each column with "+ Show more"; the support ticket form with the desks beside it.
- **Forms:** labels in small spaced capitals above 44px square fields with a 1px outline; errors in crimson under the field in a reserved line; the success state is an outlined box that replaces the form.
- **Footer:** black: the mark and the wordmark at the left, a row of five sibling links with solid glyphs and small labels split by hairlines at the right (a two-column grid on phones), a hairline, social icons in the middle, and one line of tiny links split by bars with the legal line.

## Do and don't

- Do let the cut separate sections. Don't add boxes or tinted bands between them; hairlines under list heads and between help blocks are fine.
- Do keep the palette black, white, club red and crimson signals. Don't add a second accent color, gradients on controls, or colored headings.
- Do write headlines in normal case in the source and let CSS uppercase them. Don't type headlines in capitals.
- Don't set headings at poster sizes: the picture is the shout, the title is 60px at most.
- Don't round corners other than the Listen pill and the play mark, add soft shadows, glassmorphism, emoji or icon fonts. Don't draw feature icons as thin lines.
- Don't put more than one watermark word in a section, or let one sit in front of content.
- Don't make the header sticky or give it a bar on picture pages; only the product page gets a solid header.

## Voice

Short and declarative, like a tour poster. Titles are one to four words ("Upcoming tour dates", "The store", "Wrong turn"). List heads may trail off with an ellipsis ("Latest updates...", "More..."). Sub-lines are one plain sentence with a concrete number or place ("Forty-one nights on five continents"). No exclamation marks, no em dashes, no hype words ("epic", "legendary", "insane"), no lorem ipsum.
