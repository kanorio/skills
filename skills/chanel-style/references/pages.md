# Pages and sections

Every view in `assets/template.html` is a `<div data-view="name">`, reached by `#/name` links. In a framework project each view becomes a real route.

## Recipes by kind of site

Pick the closest recipe. Keep the order; drop rows the brief cannot fill.

| Site | Views | Home, in order |
|---|---|---|
| Designer label with an atelier (the template) | home, fragrance (a category landing), collection, product, bag, atelier, journal, story (the presentation), house, contact, boutiques, faq, legal, 404 | plates: lead collection, a scent, jewellery, the atelier, a bag, the presentation |
| Fragrance or candle house | home, a landing per family, collection (families or sizes), product, bag, atelier (as consultations or refills), journal, story, house, contact, boutiques, faq, legal, 404 | a plate per scent or family, a plate for the consultation, a plate for how it was made |
| Jewellery or watch studio | home, a landing per line, collection, product (ring sizes, lengths, metals as options), atelier (as commissions), journal, house, contact, boutiques, faq, legal, 404 | a plate per collection, a plate for commissions, a plate for the bench |
| Select shop or concept store | home, a landing per department, collection (departments or designers), product, bag, journal, story, contact, boutiques, faq, legal, 404 | a plate per department or designer, a plate for an edit or story |
| Couture, bridal or made-to-measure service without a shop | home, atelier (the main page), story (a lookbook of past commissions), journal, house, contact, boutiques (the salons), faq, legal, 404; drop collection, product and bag | a plate for the service, a plate per commission, a plate for the fitting room |
| Photographer, florist or artist with a gallery voice | home, collection (works or editions), product (one work), story (a series), journal, house, contact, legal, 404 | a plate per series |

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Notice | `#notice`, `#notice-close` | One sentence with a link and a close button, shown only when the root has `data-beauty` (the fragrance landing and fragrance products); stays closed through the `store` wrapper. |
| Header | `.site-header`, `.bar`, `.bar-l`, `.bar-r`, `.brand`, `#menu-open`, `.search-l`, `.search-r`, `#theme-toggle`, `#bag-count`, `.over-hero` | The wordmark centred; search, theme, saved and bag at the right; with `.compact` (or over an opening picture) the menu button and the search sit at the left. `data-over` makes the header transparent over the view's `.over-hero` until it scrolls past. `.hide-s` items drop under 560px. |
| Category row | `nav.nav`, `.nav-in`, `.nav-main`, `.nav-aside`, `#mega-open` | Up to eight links centred, "The house" set apart at the right, a 3px underline on the current one. Not sticky. `fitNav()` adds `.compact` to the root when it does not fit or under 900px. |
| Mega menu | `#mega`, `.mega-in`, `.mega-fig`, `.go`, `#mega-close` | A portrait picture with two bold links, then four columns (latest, pieces, inspirations, services) of light links with grey notes. |
| Menu (narrow) | `dialog#menu.menu`, `.menu-top`, `.menu-links`, `.menu-label`, `.menu-more`, `[data-theme-switch]` | A drawer: close at the top right, one row per link with a chevron, a grey label, and a grey service block with icons and the theme switch at the foot. Closes on a link, the close button, Escape or the backdrop. |
| Plate | `.plate`, `.plate.light`, `.plate-media`, `.plate-copy`, `.kicker`, `.display`, `.btn-plate`, `.btn-ghost`, `--pos` | One photograph (or a muted film with a pause button), the caption centred in its lower part: category line, name (2 to 5 words), one button. Plates touch. The first plate's title is the view's H1. |
| Category landing | `.split`, `.split-media`, `.split-copy`, `.rec`, `#rec-rail`, `.add-mini`, `.feature`, `.feature.flip`, `.families`, `.duo`, `.visit` | Half picture, half text with an outlined button (the H1); a recommended rail; two to four features alternating sides; a row of families; two cards; the visit block. |
| Visit block | `.visit`, `#i-house` | A title, one sentence, a black button and a text link beside the line drawing. Ends the landing and the collection. |
| Collection | `.list-hero`, `#band-img`, `.list-head`, `#band-kicker`, `#band-title`, `#band-desc`, `.subbar`, `#filter-toggle`, `#sub-title`, `#filters`, `.chips[data-filter="cat"]`, `#q`, `#sort`, `.count[data-count]`, `#grid`, `li.tile[data-id][data-cat][data-price][data-new]`, `#edit-tile`, `#see-more`, `.empty[data-empty]`, `[data-reset]`, `.catbar` | The tiles in `#grid` are the product list for the whole site. `?cat=` preselects a category (`saved` shows starred pieces), `?q=` fills the search, `?focus=search` opens the filters and focuses it. Sorting reorders with CSS `order`. Eight tiles show before "See more". The head picture and text follow `CATS`. |
| Product tile | `.tile-media`, `.tag`, `.tile-row`, `.tile-text`, `.tile-name`, `.tile-meta`, `.tile-price`, `.star` | The star toggles a saved piece (`elvane-saved`) on every copy of the tile. |
| Rail | `section` > `.head` with `.rail-btns` `[data-rail]`, `ul.rail` | Tiles cloned from the collection by the script (`tileClone`). Hidden without JavaScript (`.needs-js`). |
| Product | `.pdp`, `[data-gallery]`, `#p-img`, `#p-thumbs .thumb[data-alt][data-cover]`, `#p-cat`, `#p-name`, `#p-meta`, `#p-ref`, `#p-price`, `#p-opt-name`, `#p-opts`, `#add`, `#add-note`, `#p-book`, `#match`, `#p-info`, `#p-desc`, `#p-details`, `#p-care`, `#also-rail`, `#pbar`, `#pdp.centre`, `#p-more`, `#pbook` | `#/product?id=<data-id>`. Name, material, price and picture come from the tile; reference, description, options, details and care come from `DETAILS[id]`. The static HTML is the first product, so the page reads without JavaScript. Fashion categories (everything but fragrance) switch `#pdp` to `.centre`, fill `#p-more` with the second and third pictures and show `#pbook`; fragrance keeps the two columns, and `#pbar` shows once `#add` scrolls under the header. |
| Bag | `.bag-head`, `#bag-lines`, `.line`, `.qty`, `.summary`, `#checkout`, `#bag-empty`, `.alert`, `.catlinks` | Lines kept in the `store` wrapper under one key. Checkout shows a note until a real payment provider is connected. |
| Appointments | `.appts`, `.appt`, `.appt-note`, `ol.steps`, `#book`, `[data-form="appointment"]` | Each card links to `?service=…&at=book`; `?service=` preselects the type; `?at=book` scrolls to the form. |
| Appointment form | `.form`, `.field`, `.err`, `.slots`, `.slot`, `.check`, `[data-success="appointment"]`, `[data-echo]`, `[data-again]` | Type, boutique, date (from tomorrow; `data-closed` names a weekday that is refused), time slot, name, email, optional phone and notes, consent. The success panel repeats the details. |
| Journal | `.chips.centred[data-filter="kind"]`, `ul.cards`, `li.card[data-kind]`, `.card.feature-card` | The first card spans two columns. Keep the count at 2 + 3n (5, 8) so rows close evenly. `?kind=` preselects. |
| Presentation | `[data-view="story"].dark-zone`, `data-over` on the root, `header.show-hero` (with `.show-intro` inside), `.looks`, `.look`, `[data-look]`, `#look-dots`, `.prose`, `.pull`, `.figure-pair`, `.float-cta` | Black in both themes. One look at a time with arrows and dots; without JavaScript every look shows in order. |
| The house | `.hero-left`, `.intro`, `ol.timeline`, `.values` | A picture with the kicker, title and a sentence in its lower left; an intro; four to six dated rows; three principles and one outlined button. |
| Contact | `.title-block`, `.two`, `[data-form="contact"]`, `#c-order-field`, `aside.info` | Subject (choosing "An order" shows the order number field; `?topic=` preselects), name, email, message; the aside lists phone, email and the boutiques. |
| Locator | `.locator`, `.loc-panel`, `#loc-q`, `#loc-near`, `#loc-count`, `li.loc[data-loc][data-dept]`, `.loc-detail`, `.loc.closed`, `.map`, `.pill[data-dept]`, `.pin[data-loc]`, `#loc-empty` | List, pins, pills and search stay in step; `?q=` fills the search (the client care strip sends it). Pins are placed with `left` and `top` percentages. |
| FAQ | `.faq`, `[data-tab]`, `.tabpanel[id]`, `details`, `summary` | Topics with IDs (`delivery`, `sizes`, `care`) for `?at=`; without JavaScript every topic shows. |
| Legal | `.legal`, `.toc`, `h2.h3[id]` | Privacy, terms of sale and cookies in one view, with an in-page list of links. |
| Client care strip | `.care`, `#find-q`, `#find-go`, `.letters`, `[data-form="newsletter"]` | Three columns: contact text, the boutique finder, the letters signup with "OK". |
| Breadcrumb | `.crumbs`, `#crumbs` | The wordmark, then the section and the page, filled per view. |
| Footer | `.site-footer`, `.foot-word`, `.foot`, `.foot-base`, `#foot-theme` | The wordmark centred, four link columns, and the theme switch, location and copyright. |
| 404 | `data-view="404"` | Kicker, one H1, one sentence and one button to the collection. |

## Routing and state

- Links that start with `#/` change the view; `?key=value` after the view name is passed to it (`#/collection?cat=fragrance`, `#/product?id=cendre`, `#/atelier?service=jewellery&at=book`, `#/boutiques?q=marais`, `#/contact?topic=order`).
- `at=<id>` scrolls to that section after the view opens (and picks the FAQ topic); plain `#id` links scroll inside the current view.
- The `titles` map sets the document title per view (the product page uses the product name) and the last breadcrumb, and the `section` map keeps the right category link underlined on child views (`story` under `journal`). Category links are underlined when their `cat` matches. Update both maps when you add or rename views.
- The theme, the bag, the saved pieces and the notice are kept through the `store` wrapper (`localStorage` when allowed, memory inside a sandbox). Rename the keys for the user's brand.
- In a framework project, replace the router with real routes (one per product, per story and per boutique), keep the URLs readable (`/fragrance`, `/collection/jewellery`, `/products/cendre`, `/boutiques/paris-marais`), and turn `at` into ordinary fragment links.
