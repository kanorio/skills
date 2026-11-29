# Pages and sections

Every view in `assets/template.html` is a `<div data-view="name">`, reached by `#/name` links. A view can carry `data-tone` (`stone`, `sand`, `white`, `slate`) and `data-head` (`panel`, `photo`, `ink`: the first section slides under the header, and on `photo` and `ink` the header text turns light). In a framework project each view becomes a real route that sets the same two attributes on `<html>`.

## Recipes by kind of site

Pick the closest recipe. Keep the order; drop rows the brief cannot fill. Header, footer, home and 404 always ship.

| Site | Views | Home sections, in order |
|---|---|---|
| Small product brand: skincare, body care, candles, tea (the template) | home, shop, product, bag, club, how, journal, article, workshops, about, contact, faq, legal, 404 | panel hero, statement, story rail, figure, shelf, quote cards, band |
| Consumer device or app with a calm, lifestyle voice | home, shop (as models and accessories), product, club (as the membership or app plan), how (as a topic or feature page), journal, article, about, contact, faq, legal, 404 | panel hero with the product render, statement, story rail (what it helps with), figure, quote cards, band (press and articles) |
| Ceramics, homeware or a curated goods shop | home, shop (families by material or room), product, bag, how (as the making), journal, about, contact, faq, legal, 404 | panel hero with one object, statement, story rail (rooms or materials), shelf, figure, band |
| Bakery, patisserie or tea room | home, shop (as the menu, families as categories), product (as one cake or box), club (as a weekly box), workshops (as classes or tastings), about, contact (with opening hours), faq, 404 | panel hero with the signature item, statement, shelf, story rail (mornings, gifts, seasons), quote cards, band |
| Wellness studio, yoga or massage practice | home, club (as a class pass), how (as the method), workshops (as classes and sessions), about, journal, contact (as booking), faq, legal, 404 | panel hero with a calm still life, statement, story rail (practices), figure, quote cards, band |
| Boutique hotel, guesthouse or retreat | home, shop (families as room types), product (as one room with rates instead of sizes), workshops (as experiences), how (as the place), journal, about, contact, faq, legal, 404 | panel hero, statement, story rail (the place), figure, quote cards, band |

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Notice line | `.notice` | One short sentence about delivery, dates or opening hours. Drop it when there is nothing timely to say. |
| Header | `.site-header`, `.header-inner`, `.brand`, `.nav`, `[data-mega]`, `#mega`, `#mega-rituals`, `.mcard`, `.mlist`, `.tlist`, `#scrim`, `.header-end`, `#theme-toggle`, `.bag-btn`, `[data-bag-count]`, `#menu-open`, `#menu` | Up to five short links; the first one or two may open dropdown panels (`data-mega` names the panel). `fitNav()` adds `.compact` when they do not fit; they then live in the full-screen sheet (`.sheet-links`, `.sheet-more`). `.scrolled` shows the floating bar. Without a shop, drop the bag and the product panel. |
| Panel hero (home) | `.panel.hero.lift`, `.tag`, `.display`, `.lead`, `.pills`, `.hero-media` | Tag, one-line serif H1, a short lead, one blue pill, then a wide transparent render that crops from the bottom. On phones the tag and title sit on the page, the rounded card holds only the render, and the lead and pill follow below it. |
| Photo hero | `.panel.photo-head.lift` (`.light` for a pale photograph with dark text), `.kicker`, `.lt.l1` or `.display`, `.chip.light`, `.photo-foot` | Kicker and title at the top left, an optional light chip, and one line at the bottom left (a price, a promise). Set `data-head="photo"` on a dark photograph, `"panel"` with `.light`. |
| Split hero (topic page) | `.panel.split-hero.lift`, `.overlap` | Kicker, a mixed light grotesk title and a lead on the left; two overlapping pictures on the right. Pairs with `data-tone="slate"`. |
| Statement | `.statement.center`, `.h2`, `.lead`, `.pills` | One serif sentence, one lead, two charcoal pills. |
| Story rail | `.rail-wrap`, `#rail`, `.rail`, `.story`, `.story-top`, `.chip`, `[aria-expanded][aria-controls]`, `.story-more`, `.rail-foot`, `[data-rail][data-dir]` | Three to eight cards. Each: 4:5 photograph, chip with icon and word, cream plus that opens a note with one link, caption of four to seven words. Arrow buttons name their rail in `data-rail`. |
| Figure | `.figure.center`, `.h2.xl`, `sup.fn`, `.notes` | One true number or fact, with a footnote marker when it needs a qualifier. The note lives in `.notes` at the end of the view (inside the last band when there is one). |
| Shelf | `.items[data-tiles]` | Items built from `PRODUCTS` by id: `data-tiles="night-balm bath-soak …"`. Four across, two on phones. |
| Quote cards | `.grid-3`, `.quote`, `.tag`, `blockquote`, `.who`, `.initials` | Real customer words only, with the product or service as the tag. Without real quotes, drop the section. |
| Band | `.band` (`.slate`, `.navy`), `.kicker.lg`, `.ink-grid`, `.feature`, `.paper-list`, `.paper`, `.notes` | One picture card and two or three paper cards with a date and a round arrow. Make it the last section of a view so it takes the page's rounded corners. |
| Page head | `.page-head` (`.center`), `.lt.l1` or `.display` | Light grotesk title on plain pages; the shop uses a tag and a large serif. |
| Shop | `#families`, `.family#fam-<kind>`, `.fam-head`, `.fam-rail#rail-<kind>`, `.item`, `.item.photo`, `.fallback`, `.split`, `.assure`, `.assure-grid` | Families are built from `PRODUCTS` grouped by `kind` with titles from `FAMILY`; `?at=fam-<kind>` scrolls to one. `.fallback` is the list people see without JavaScript. Then the "not sure" split with a blue pill and the assurance panel. |
| Product | `.pdp`, `.gallery`, `#p-main`, `.dots`, `#p-dots`, `.crumbs`, `#p-tag`, `#p-name`, `#p-note`, `.swatches#p-shades`, `#p-shade`, `#p-size-label`, `#p-price`, `.legend-note`, `.opts#p-sizes`, `.buybox#p-buy`, `.stepper`, `#p-qty`, `#p-add`, `#p-added`, `.pcard`, `.faq`, `.spec`, `.spec-grid`, `#buybar`, `#bar-add` | `?id=` picks the product. The static markup is the first product, so the page reads without JavaScript. Shades (`shades` in the data: scent, glaze or colour) are round radio swatches and hide when a product has none; sizes are radio option rows; the price follows size and quantity. The fixed bar shows once the buy box is above the screen. |
| Bag | `#bag-lines`, `.line`, `#bag-empty`, `.summary`, `#bag-meter`, `#bag-sub`, `#bag-ship`, `#bag-total`, `#checkout`, `#checkout-note` | Lines come from the store; `FREE_FROM` sets the free-delivery threshold. The blue checkout pill is where a real checkout connects. |
| Club (membership) | photo hero, `.figure`, `.step-card`, `.ochips`, quote cards, `.edge.right`, `.faq`, `.cta`, `.band.slate` | One plan explained in sentences, with the price in the hero's bottom line and its terms in a footnote. No tier cards. |
| How it's made (topic page) | split hero, `.tabs`, `.tab-list [data-tab]`, `.tab-note`, `#tab-panel`, `[data-tab-step]`, `.edge-wrap`, `.edge.left`/`.right`, `.tchip`, `.stats`, `.band.navy` | Feature tabs from `TABS` in the script; three time-of-day rows with edge photographs; a centred serif paragraph with a blue pill; four stats. |
| Journal and article | `.jhead`, `.chips[data-filter="kind-j"]`, `.jgrid`, `.ocard` (`.big`, `.topic`), `.list-panel`, `.post-row[data-kind-j]`, `[data-more]`, `#load-more`, `.count[data-count="journal"]`, `.art`, `.art-kind`, `.art-pic`, `.prose`, `.pull`, `.inline-prod`, `.art-side`, `.promo` | `?kind=` preselects. Rows with `data-more` stay hidden until "Load more" (or a topic chip). |
| Workshops | light photo hero, `.chips[data-filter="month"]`, `.event[data-month]`, `.facts`, `.plink`, `#book`, `[data-form="booking"]` | Each event: date kicker and light title on the left, line, facts, places and pills on the right. Booking links go to `#/workshops?w=<value>&at=book`. |
| About | `.about-head`, `.offset`, `.scroll-row`, `.big-stats`, `.split`, `.tone-band`, `.values`, `.value`, `.ibox` | Mixed title, the scroll circle beside an edge photograph, large numbers on hairline rows, two offset picture blocks, and four value cards on a pale grey band. |
| Contact | `.ink-head.lift`, `.rows`, `.row-facts`, `[data-form="contact"]` | Charcoal title band; rows with a light title on the left. The form has name, email, topic (`?topic=` preselects), optional order number with a pattern, and a message with a minimum length. |
| FAQ | `.faq-group`, `.faq`, `details`, `summary` | Two to five groups of filled rows; groups can carry IDs for `?at=`. |
| Legal | `#privacy`, `#terms` | One view, two sections; `#/legal?at=terms` scrolls to terms. |
| Footer | `.site-footer`, `.foot-top`, `.foot-grid`, `.foot-h`, `.foot-form[data-form="newsletter"]`, `.foot-col`, `.foot-base` | The wordmark and address, the letters line and field, three link columns, legal links, copyright and "Back to top". |
| 404 | `data-view="404"`, `.lost` | One serif H1, one sentence, two pills. |

## Routing and state

- Links that start with `#/` change the view; `?key=value` after the view name is passed to it (`#/product?id=bath-soak`, `#/shop?at=fam-home`, `#/workshops?w=soak&at=book`, `#/contact?topic=advice`, `#/faq?at=faq-club`).
- `at=<id>` scrolls to that section after the view opens; plain `#id` links scroll inside the current view.
- The router copies the view's `data-tone` and `data-head` to `<html>`, closes the dropdown and hides the fixed bar on every change.
- The `titles` map sets the document title per view (the product page uses the product name), and the `section` map keeps the right header link underlined on child views (`product` and `bag` under `shop`, `article` under `journal`). Update both when you add or rename views.
- The bag lives in the template's `store` wrapper (localStorage, or memory inside a sandboxed frame). In a framework project, replace it with the project's cart state and real routes (one per product and per article).
