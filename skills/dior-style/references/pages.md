# Pages and sections

Every view in `assets/template.html` is a `<div data-view="name">`, reached by `#/name` links. In a framework project each view becomes a real route.

## Recipes by kind of site

Pick the closest recipe. Keep the order; drop rows the brief cannot fill. Header, footer, home and 404 always ship.

| Site | Views | Home sections, in order |
|---|---|---|
| Fashion house with ready-to-wear and fragrance (the template) | home, collection, piece, selection, films, film, shows, maison, appointment, boutiques, services, legal, 404 | threshold, intro, film pair, picture cards, full-bleed film and note, inset film with "New in", campaign band, next show |
| Bridal or eveningwear atelier | home, collection (gowns, filtered by silhouette), piece ("Book a fitting" first), films (real weddings or fittings), maison, appointment (bridal first), boutiques, services, legal, 404 | threshold (bridal and evening), intro, film pair, picture cards, full-bleed film, campaign band |
| Fragrance or skincare studio | home, collection (the range, filtered by family), piece (fragrance branch: serif name, sizes in millilitres, quantity), films (notes and rituals), shows (workshops), maison (the studio), appointment (consultations), boutiques (counters), services, legal, 404 | threshold (fragrance and skincare), intro, inset film with "New in", picture cards, campaign band |
| Independent designer label | home, collection, piece, selection, films (lookbooks and show films), shows (stockists and trunk shows), maison (the designer), appointment, boutiques (stockists), services, legal, 404 | threshold or one full-bleed film, intro, film pair, inset film with "New in", next show |
| Jeweller or watchmaker | home, collection (by line or metal), piece (sizes as ring sizes or none), films, maison (the workshop), appointment, boutiques, services, legal, 404 | threshold (jewellery and watches), intro, film pair, picture cards, campaign band |
| Concept store or curated boutique | home, collection (by designer or category), piece, selection, films (the journal), shows (in-store events), maison (the shop), appointment (personal shopping), boutiques, services, legal, 404 | full-bleed film, intro, picture cards, inset film with "New in", next event |

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Notice | `#notice`, `.n-fashion`, `.n-fragrance`, `#notice-close` | One line above the header; the text and colour follow the line of the house; closing is remembered under `veranne-notice`. |
| Header | `.site-header`, `.hd-back`, `.hd`, `#menu-open`, `.brand`, `.hd-end`, `#theme-toggle`, `.bag`, `.badge`, `[data-bag-count]` | Menu button, wordmark, three icons. No text links. Views with `data-over="film"` start under a clear white header, `data-over="page"` under a clear ink header; `.scrolled` turns it white, `.tucked` hides it while scrolling down. |
| Menu panel | `dialog#menu.drawer`, `.dw-main`, `.dw-list[data-tab]`, `[data-sub]`, `.dw-sub`, `[data-back]`, `.dw-cards`, `.dw-more`, `.seg2 [data-tab-btn]` | Rows with chevrons; one row opens a second level (`.wide`, two picture cards); the switch at the bottom changes the list. |
| Threshold | `.split`, `.film.half[data-film]`, `.film-cap`, `a.stretch`, `.split-mark` (the H1) | Two halves, one per line of the house; the whole half is the link; pointing at one dims the other. One column on phones. |
| Intro | `.sec.narrow.center`, `.sprig`, `.intro`, `.links` | The mark, one serif line, one underlined link. |
| Film pair | `.pair`, `.film.r45` | Two tall films, 8px seam, eyebrow and title at the foot, each a stretched link. `.pair.boxed` is the inset version. |
| Picture cards | `.labs` (`.three`), `a.lab` | Four (or three) 4:5 pictures with a label at the foot. Two across on tablets and phones. |
| Full-bleed film | `.film.bleed`, then a `.sec.narrow.center` note | 16:9 (4:5 on phones); eyebrow, title, link at the foot; the note continues below. |
| Inset film and products | `.film.boxed.r219`, `.head-c`, `.grid[data-clone="id id id id"]` | A wide inset film, then four tiles copied from the collection by id. |
| Campaign band | `.band.center`, `figure.boxed.r169` | Beige: eyebrow, serif title, an inset picture, one sentence, a link. |
| Page head | `.page-head`, `.h1` (or `.display` once), `.lede` | Centred. Every view without a film at the top opens with it. |
| Collection | `.cats[data-filter="cat"]`, `.cat[data-value]`, `[data-count="collection"]`, `#products`, `a.tile[data-id]`, `.ed`, `[data-empty="collection"]`, `.floatbar`, `#filter-open`, `.fb-group`, `dialog#filters.sheet`, `input[name="sort"]`, `[data-show-count]` | `?cat=` preselects. The category row, the floating bar and the panel are three views of one filter. Each tile carries the product record: `data-id`, `data-cat`, `data-kind`, `data-price`, `data-sizes` (spaces, or `|` when a size has a space), `data-colour`, `data-look` (four ids), `data-desc`. The editorial row `.ed` stays after the eighth tile when sorting. With `?cat=fragrance` the line turns to fragrance: `.fr-hero` (an inset film), `.series` blocks with `.grid.three`, `.fr-card` (a `[data-clone]` tile and `.tile-add[data-add]`), `.fr-photo` and an outlined range button replace the grid. |
| Product page | `[data-view="piece"]`, `.pdp-media`, `.on-stage`, `.pdp-info`, `.pdp-in`, `[data-p="…"]`, `[data-size-list]`, `#err-size`, `#add`, `#fitting`, `#added`, `#see-more`, `.rows-links`, `.beauty-only`, `.pdp-thumbs`, `.thumb`, `[data-pq]`, `#addbar`, `[data-look-grid]` | `#/piece?id=<id>` fills name, price, colour and kind, "New", description, swatch, first picture, sizes and "You may also like" from the tile. The second action follows the category. Fragrance adds `.beauty`: three columns with thumbnails, the serif name, the personal-touch row, quantity and the floating add bar on desktop; on phones the add bar shows for every piece. |
| Selection | `#rows`, `template#row-tpl`, `[data-r="…"]`, `[data-step]`, `[data-remove]`, `#sel-empty`, `.summary`, `[data-sum]` | Kept in the store under `veranne-selection`; the header count follows it. "Send to a client adviser" opens the appointment form with the list in the notes. |
| Films | `.feature`, `[data-filter="kind"]`, `.cards`, `a.card[data-kind]`, `[data-more]`, `[data-more-btn="films"]`, `[data-count="films"]`, `[data-empty="films"]` | A featured film, pill chips, cards with the title at the foot, "Show more" for the rest. `?kind=` preselects. |
| Film page | `.page-head`, `.film.boxed.r169[data-film][data-length]`, `img.frame[data-cap]`, `.player`, `[data-time]`, `.progress`, `[data-chapter]`, `[data-readmore]`, `[data-more-text]`, `[data-looks]`, `.looks`, `[data-prev]`, `[data-next]`, `[data-looks-count]`, `.track`, `.quote`, `.pair.boxed`, `.trio`, `.credits`, `.grid[data-clone]` | Title first, then the inset film with its player bar, a short text with "Read more", the looks, a quote, a picture pair, the set, behind the scenes, credits, the pieces. |
| Shows | `[data-filter="city"]`, `.events`, `.event[data-city]`, `.day`, `.state`, `[data-count="shows"]` | Each date links to the appointment form with `?service=` and `?salon=`. An inset film of the last show follows. |
| Maison | `.film.bleed` (with the H1), intro, `.pair.boxed`, `.prose`, `.timeline`, `.labs.three`, `.band` | A landing page: picture first, then the story. |
| Appointment | `.page-head` with `.display` and a small button, `.feature`, `#book`, `form[data-form="appointment"]`, `fieldset[data-group="service"]`, `.pick`, `#a-salon`, `#a-date`, `fieldset[data-group="time"]`, `.opt`, `#a-notes`, `.check`, `[data-success="appointment"]`, `[data-echo]`, `[data-again]`, `.salon` | `?service=`, `?salon=`, `?piece=` and `from=selection` preselect. The date starts tomorrow. The success panel repeats service, salon, date, time and email. |
| Boutiques | `.locator`, `#loc-q`, `[data-filter="type"]`, `[data-count="boutiques"]`, `.store[data-store][data-type]`, `.store.pic`, `[data-pick]`, `.map`, `.pin[data-store]`, `[data-empty="boutiques"]` | Search and chips filter the list and dim the pins; picking an address lights its pin. The map is a drawn SVG: replace its shapes and pin positions, or swap in a real map on a deployed site. |
| Client services | `.faq`, `.faq-label`, `#faq-q`, `[data-faq-cat]`, `.faq-group`, `.qa`, `[data-count="faq"]`, `[data-empty="faq"]` | Every answer is open. Categories narrow to one group; search filters questions. Group IDs (`orders`, `returns`, `care`, `appointments`) are link targets with `?at=`. |
| Footer | `.site-footer`, `.perks`, `.perk`, `.letters`, `form.letters-form[data-form="letters"]`, `[data-success="letters"]`, `.f-cols`, `.f-base`, `.region` | The services strip, the letters, four columns, the base line with the wordmark in the centre. |
| Legal | `.legal`, `#privacy`, `#terms` | Privacy notice and terms on one view; `?at=terms` scrolls. |
| 404 | `data-view="404"`, `.notfound` | An eyebrow, one H1, one sentence, two links. |

## Routing and state

- Links that start with `#/` change the view; `?key=value` after the view name is passed to it (`#/piece?id=coat`, `#/collection?cat=fragrance`, `#/appointment?service=fitting&salon=tokyo`).
- `at=<id>` scrolls to that section after the view opens; plain `#id` links scroll inside the current view.
- The `titles` map sets the document title per view (the product page uses the product's name). The menu marks the row of the page you are on. Update both when you add or rename views.
- A view's `data-over` decides whether the header starts clear over its first picture. `data-line="fragrance"` on `<html>` (set by the router for the fragrance collection and fragrance pieces) switches the notice, the footer and the fragrance layouts.
- The collection tiles are the catalogue: the product page, "New in", "You may also like", "In the film" and the selection all read them. Add a product by adding one tile.
- In a framework project, replace the router with real routes (one per product, per film and per boutique), the tiles with typed product data, and `at` with ordinary fragment links.
