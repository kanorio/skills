# Style guide

The look in one sentence: a plain white page under a deep blue-black bar with one big search field, where a row of rounded hero cards and full-width colour strips announce the offers, rounded bordered boxes hold the quick links, and rows of small product cards do the selling with stars, red discount tags, struck-through prices and a delivery date.

## Tokens

All values live as CSS custom properties on `:root` (light) and `:root[data-theme="dark"]` (plus the `prefers-color-scheme` block) in `assets/template.html`, and as data in `tokens.json`. Change them there, never inline.

| Token | Light | Dark | Use |
|---|---|---|---|
| `--page` | white | near black blue | the page under everything |
| `--shelf` | cool light gray | darker than the page | the cart and orders pages only: white boxes on a gray shelf |
| `--surface` | white | one step up | cards, quads, panels, the buy box, forms |
| `--tile` | almost white gray | lighter slate | behind every product drawing or photo, the help library band |
| `--text` / `--text-muted` | ink / slate gray | near white / light gray | names, prices / counts, notes, list prices |
| `--border` / `--border-strong` | light hairline / mid gray | dark hairline / mid slate | card and panel edges / fields, outline pills, chips, arrows |
| `--link` | clear mid blue | light blue | every text link and rating count |
| `--warm` | burnt orange | light orange | link hover, the search query in the result bar, "Verified purchase" |
| `--sel` / `--sel-bg` | deep teal / pale teal | light teal / dark teal | the selected thumbnail, option box, chip and plan |
| `--bar` / `--bar-2` | deep blue-black / one step lighter | darker still | the top bar / the department bar, drawer head, plan band |
| `--search` | light orange | the same | the search button and the search focus ring |
| `--accent` | warm yellow | the same | "Add to cart", "Sign in", "Continue", "Proceed to checkout", the quick-add circle |
| `--accent-2` | orange | the same | "Buy now" |
| `--deal` / `--deal-ink` | retail red | red / lighter red | the discount tag (white text) / "Limited time deal", "-20%", "Ends in", errors |
| `--badge` | orange | the same | "Best seller" and the "#1" rank tags |
| `--star` / `--star-off` | orange / pale gray | orange / slate | rating stars and the review histogram |
| `--ok` | green | bright green | "In stock", "Arriving tomorrow", the free-delivery meter, success |
| `--band-1`…`--band-4`, `--band-deep` | mint, peach, lilac, sand, deep teal | deep versions | hero cards, colour strips, banners, perk circles; dark ink on the light ones, white on the deep one and in dark mode |
| `--member` / `--member-text` | bright blue / blue on white | deep blue / light blue | the membership page: its hero band, strip and headings |
| `--help-band` | deep teal | darker teal | the customer service band, its icon badges and the chosen help topic |
| `--foot-top` / `--foot` / `--foot-2` | three steps of the bar colour | darker steps | "Back to top", the link columns, the service strip |

Colour has jobs. Yellow is for adding, signing in and continuing; orange for "Buy now" and the search; red only for discounts, deal timers and errors; green only for stock, delivery and success; blue for links, plus the membership page's own band; teal for selection and the help band. Everything else is ink on white.

## Typography

- **Libre Franklin** (variable weight) for everything, a sturdy grotesque that stays legible at small sizes in dense grids and turns into a heavy promotional face at 800.
- `.display` (28 to 40px, weight 850, letter-spacing -0.03em, line height 1.05) only in colour banners, the membership hero and the plan band. Hero card headlines use the same heavy, tightly tracked setting at 24px (28px on phones).
- `.h1` page titles are 28px at weight 400, plain, like a shop sign: "Today's deals", "Customer service", "Sign in or create an account". Best sellers is the one bold page title. The product title is 24px at weight 400.
- `.h2` rail and strip titles are 24px at weight 850 with -0.025em tracking, quad titles 21px at 850, both often a link with a chevron after them. Product page sections ("Product information", "Customer reviews") are 20px at 700.
- Body is 14px with a 20px line height, small print 12px, card titles 14px clamped to two lines (one line on the small strip cards). Labels on the bar are 12px muted over 14px bold (`Hello, sign in` over `Account & lists`).
- Prices use the split form: a small raised currency sign, large whole number, small raised cents (`.price`, `.cur`, `.cents`). The list price is 12px muted and struck through after "List:".

## Spacing, layout and radius

- One centered column up to 1500px with a 12 to 20px gutter. Cards are 16 to 20px apart on desktop, 10 to 12px on phones, with 16 to 20px inner padding.
- Radius has three steps: 16px for home cards (hero cards, quads, white rails), 8px for panels and controls (the buy box, sign-in card, help tiles, option boxes, chips, carousel arrows, fields, product tiles), and full pills for buttons (yellow, orange, outline "See options" and "Write a customer review"). Plan boxes on the membership page are almost square.
- The home page opens with a row of five hero cards about 320px tall that scrolls sideways, then a full-bleed colour strip with a rail of small white cards, then four quad boxes in a row.
- Grids: four quads, results and deals in auto-filled columns from 200px beside a 220px filter column, best sellers beside a 220px department tree, the product page in three columns (gallery, details, a 260px buy box). Below 900px the filters fold behind a "Filters" button; on phones grids are two columns, quads one column, hero cards about 84 percent wide and rails show about two and a half cards.

## Surfaces and depth

- Flat white cards with a hairline border carry the structure; the page itself stays white. Only the cart and orders keep white boxes on a gray shelf.
- A small soft shadow (0 2px 5px) on hero cards, carousel arrows, the sort and quantity boxes; a large shadow only on what floats: the drawer, the location dialog and the added-to-cart panel.
- The result bar under the header carries a 2px soft shadow so the filters read as a toolbar.

## Signature elements

Keep the first four on every page that sells, and at least six on the home page.

1. **The dark bar with the big search.** Logo, "Deliver to" with a pin, a search field that takes all remaining width with a department select on its left and a light orange square button on its right, the two-line account and orders links, the theme toggle and a cart icon with the count above it. Hovering any item on the bar draws a thin white outline around it.
2. **The department bar.** A lighter strip under it: "All" opens the drawer, then deals, best sellers, the membership, departments and a bold promotion on the far right. It scrolls sideways on small screens instead of wrapping.
3. **Small product cards.** A square gray tile with the product contained, an optional "Best seller" or "Top rated" flag in the corner, a two-line title, the rating number with stars and the count in blue, "2K+ bought in past month", the red discount tag with "Limited time deal", the split price with the struck list price, the delivery date in bold, colour dots, and a yellow "Add to cart" pill, or an outline "See options" pill when the product comes in options.
4. **The buy box.** An 8px bordered box on the right of the product page: price, delivery date with the cutoff ("Order within 5 hrs 12 mins"), "Deliver to", green "In stock", a quantity box, a yellow "Add to cart" pill over an orange "Buy now" pill, "Secure transaction", ships from and sold by, and "Add to list".
5. **Hero cards and the colour strip.** Five rounded cards in a row, each a band colour with a heavy two-line headline, one short line and product art standing at the bottom, moved by white 8px arrows at the edges; under them a full-width colour strip with a heavy title and chevron and a rail of small white cards (tile, one-line title, price, list price).
6. **Quad boxes.** Four 16px bordered cards: a heavy title with a chevron, a 2 by 2 grid of 8px tiles with 12px captions, or a single deal with a countdown, or a sign-in prompt with a yellow pill.
7. **Ranked rails.** White shelves or best-seller sections with a heavy title, a "See more" link, "Page 1 of 1", 8px side arrows and an orange "#1" tag on each tile, the titles in link blue.
8. **The filter column.** Department links or radios, star rows ("4 stars & up"), price ranges as plain text buttons and checkboxes or radios for deals, discount and delivery, next to a result bar that says "1–12 of 12 results for "kettle"".
9. **The stepped footer.** "Back to top" on a lighter strip, link columns on the bar colour, the logo with language and currency boxes, a darker strip with a dense grid of the store's other services and the legal links.

## Components

- **Hero card:** 16px radius, band colour, 24px/800 headline, a 14px line, art 180px tall at the bottom; the whole card is one link.
- **Strip card (mini):** white, 8px radius, 8px padding, gray tile, one-line title, a 20px split price and the list price.
- **Quad box:** 21px/800 title with chevron, a 2 by 2 grid of 1:1 tiles with 12px captions, a 13px blue link pinned to the bottom.
- **Deal tile:** a gray 8px tile with a round yellow "+" in its lower right corner, the red tag with "Limited time deal" or "Ends in 10:42:07", the price row, a two-line title and the rating. **Rank card:** tile with "#1" in the corner, blue title, stars and count, price. **Full card:** see signature 3.
- **Chips:** 8px rectangles 48px tall with 16px type and a gray border; the chosen one gets a teal ring and a pale teal fill.
- **Product page:** breadcrumb, a 56px thumbnail column beside a square stage (front, back, close-up), details column (title, store link, rating, badge line, bought line, rule, "Limited time deal", "-20%" in light red beside the big price, "List price", colour options as 8px bordered boxes with a swatch and a teal ring when chosen, "About this item" bullets), the buy box, then sections divided by hairlines. On phones the order changes: the store link, a 15px regular title, rating and badges, then the picture with dot pagination and round heart and share buttons in its lower right corner, then one price, the options and the buying lines and pills straight on the page with no box around them, then the bullets. After that come a related rail, a product information table and customer reviews with a five-bar histogram.
- **Added-to-cart panel:** drops in at the top right with a green check, the product, the subtotal, "Go to cart" and "Proceed to checkout"; closes after six seconds.
- **Cart:** on the gray shelf; lines with a 150px tile, title, green "In stock", delivery date, colour, a yellow-ringed pill stepper whose minus turns into a bin at one, "Delete" and "Save for later" as links, the line price on the right; a summary box with the free-delivery meter, subtotal, gift checkbox and a yellow checkout pill; an empty cart keeps a small box on the right with the subtotal and the yellow pill.
- **Best sellers:** a bold page title, a one-line note, the department tree on the left, one ranked rail per department: four large pictures on white per row, white 8px arrows with a gray border at both sides (dimmed at the ends), an orange "#1" tag cut on a slant at its right edge.
- **Membership page:** a bright blue band with the mark and the word "plus", a centered heavy headline, one line and a small yellow pill; "What comes with" headings in blue with three perk circles; three line-icon benefits; a navy plan band with four almost-square radio boxes (name, big price, small terms) and a yellow pill; a blue strip of white pill links; questions in `<details>`.
- **Brand store:** a band-colour banner with the maker's name set large in text and its product art, a white store bar with the store name, an outline "Follow" pill, uppercase tabs with a teal underline and a small store search, then the maker's grid.
- **Customer service:** a deep teal band with a plain 28px welcome, then white 8px tiles in three columns, each with a round teal icon badge; the help library on a light gray band: a search field, the topic list on the left (the chosen topic filled teal) and the answers in a white panel; the contact form below.
- **Sign-in:** no site header; the logo, a 350px card with an 8px radius, "Sign in or create an account", one field for email or mobile number, a yellow "Continue" pill, the terms with underlined links, "Need help?", a rule and "Shopping for an office?"; the password asks on the second step; a thin footer with three links.
- **Orders:** a bordered order card with a gray head (order placed, total, ship to, order number), a green status line, item rows with "Buy it again", and the action pills on the right; "Track package" opens four steps.
- **Forms:** bold 13px labels above 38px fields with an 8px radius and an inner shadow, a blue focus ring, errors in red with a round "!" in a reserved 18px line, the yellow pill to submit, fine print with underlined blue links, a success box with a green border.
- **Drawer:** a left sheet with a dark head ("Hello, sign in"), department links and help links.
- **Location dialog:** a small modal with a gray head, one postal code field and "Apply"; the "Deliver to" labels update everywhere.

## Do and don't

- Do let the cards, tags and dates carry the page. Don't add gradients, glass, big shadows or decorative illustrations between sections.
- Do keep red for discounts and deal timers, green for stock and delivery, yellow and orange for buying. Don't use them anywhere else.
- Do show the real delivery promise and the real price per item. Don't invent urgency: a countdown must end when the deal really ends.
- Do round home cards 16px and panels and controls 8px, and keep buying buttons as pills. Don't turn chips or carousel arrows into pills or circles, and don't round the full-width strips and bands.
- Do keep big display type in hero cards, colour banners and the membership page. Body text and page titles stay plain.
- Don't use emoji or icon fonts, or copy another store's logo, mark, membership name or wording, or typeface.

## Voice

Plain, quick and transactional. Labels are nouns and short verbs ("Add to cart", "See options", "Buy it again", "See more"). Numbers and dates come first ("FREE delivery Tomorrow, Nov 24", "2K+ bought in past month"). Headlines on cards and bands are offers with a number in them ("Kitchen week: up to 30% off"). Help copy answers one question per sentence. No exclamation marks, no "amazing", no fake scarcity.
