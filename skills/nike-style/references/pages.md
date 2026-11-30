# Pages and sections

Every view in `assets/template.html` is a `<div data-view="name">`, reached by `#/name` links (query parameters after `?` set filters and sections, for example `#/shop?category=shoes&sport=running`, `#/shop?sale=1` or `#/help?section=returns`). In a framework project each view becomes a real route and the parameters become real query strings.

## Recipes by kind of site

Pick the closest recipe, keep the order, drop rows the brief cannot fill.

| Site | Views | Home sections, in order |
|---|---|---|
| Sportswear or footwear store (the template) | home, running (a department or sport page), shop, product, bag, stories, story, about, join (membership), help, stores, privacy, terms, 404 | campaign band, photo cards with labels below, campaign band, trending rail, lockup and campaign band, photo tiles, centered statement with product shots, stories rail |
| Fashion or streetwear label | home, one department page per collection, shop, product, bag, stories (as lookbook), story, about, help, stores, privacy, terms, 404 | campaign band for the season, photo cards per collection, new arrivals rail, lockup and band for the campaign film, centered statement with product shots, stories rail |
| Fitness studio, gym or run club | home, running (as the class or discipline page), stories (as sessions), story, about, join (as membership), help, stores (as locations), privacy, 404 | band with the next session, photo cards per discipline, schedule as a rail, membership band, stories rail; a small shop rail only if they sell gear |
| Sports team or league | home, shop (merch), product, bag, stories (news), story, about (club and squad), join (season tickets), help, stores (as venues and club shops), 404 | band with the next fixture, photo cards (tickets, kit, academy), news rail, band for the season, shop rail |
| Outdoor or lifestyle brand | home, one department page per activity, shop, product, bag, stories (field reports), story, about (materials and repair), help, stores, 404 | landscape band with a two-word headline, photo cards per activity, product rail, band, centered statement about how things are made, stories rail |
| Single-product launch | home, product, bag, story, join (waitlist), help, privacy, 404 | band with the product, product page sections inline (gallery, sizes, details), stories rail, membership band as the waitlist |

Header, footer, home and 404 always ship. The bag ships whenever anything can be bought. The store finder ships whenever there is a physical place to visit.

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Utility bar | `.utility` | One short promise left, up to three links right separated by `|`. Desktop only. |
| Header | `.site-header`, `.header-inner`, `.brand`, `.nav`, `.nav-item`, `.mega`, `.mega-cols`, `.header-tools`, `.search[data-search]`, `#theme-toggle`, `[data-bag]`, `[data-bag-count]`, `#menu-open` | Logo left, three to five centered links, search, theme, bag right. Each `.nav-item` may hold a `.mega` panel of four or five link columns, shown on hover and focus and closed after a click (`.mega-off`) or Escape. Hides on scroll down (`.is-hidden`). Below 1024px the links move into `#menu` (`<dialog class="sheet">`, about 82% wide), and `[data-open-search]` opens it with the search focused. |
| Promo strip | `.promo`, `.promo-slides`, `[data-promo]` | Two or three one-line offers, each with an underlined link. Rotates every 6 s. |
| Campaign band | `.band` (`.center`, `.short`), `.band-copy`, `.eyebrow`, `.display`, `.lede`, `.btn-row`, `.btn-light`; the first one adds `.hero` and `.hero-title` with `.line` spans | One photograph (`.band > img`), optional label, a `.display` headline, one sentence, one or two white pills. 560 to 700px tall; `.short` for closing bands. Home bands sit bottom left, `.center` for department and membership pages. |
| Campaign slides | `.slides[data-slides]`, `.band.is-current`, `.slide-controls`, `[data-slide]`, `[data-slide-pause]` | Two or three `.band.center` slides with pause, previous and next. Without JS they stack. |
| Lockup | `.lockup` | The mark and one slanted condensed word, centered, right before the band it introduces. One per page. |
| Department header | `.sub-head`, `.sub-nav` | 24px page title left, three to six category links beside it. Used on department, stories and membership pages. |
| Section head | `.section-head`, `.h2` (or `.h1` with `.intro`), `.arrows`, `.arrow-btn[data-rail-prev|next="<rail id>"]` | Title left; "Shop all" or "View all" and the two round arrows right. Arrows only for rails. |
| Photo cards | `.rail` of `.photo-card` (`img` or `.card-media` + `.h3`) | Three square photographs or product tiles with a 20px label below. |
| Photo tiles | `.tiles` (two) or `.tiles.three`, `.tile`, `.tile-copy` | Photographs with label, 24px (`.h2`) or 32px (`.h1`) title and a white pill on the photo. One column below 768px. |
| Rail | `.rail` (three across) or `.rail.four`, with an `id` the arrows point at | Product cards, sport cards or story cards. Four to eight items. |
| Product card | `.card`, `.card-media`, `.card-swatches`, `.card-label` (`.plain` for black), `.card-name`, `.muted`, `.price`, `s`, `.off` | Gray square tile, optional swatch row, label, name, category, color count, price. On the shop grid the card carries `data-cat`, `data-sport`, `data-price`, `data-new` and optional `data-sale` and `data-near`. |
| Sport cards | `.sport-card` | 4:5 photograph and an underlined "Shop …" label below. |
| Centered statement | `.statement-c`, `.display`, `.icon-grid` | A display heading centered, an optional muted sentence, six to ten small product shots with 12px labels. |
| Shop by category | `.bento`, `.on-tile` | One tall photograph and two product tiles, each with a white pill label on the bottom left. |
| Department links | `.link-cols` | Three or four columns of a 16px title and gray links, right above the footer on the home and department pages. |
| Stories | `.sub-head` with `.filter-row`, `.chip[data-topic-filter]`, `.band.feature`, `.stories-grid`, `.story-card`, `[data-topic]` | Feature story as a band, then cards: 4:3 image, topic line, 20px title, one-line summary. |
| Shop | `.shop-bar`, `[data-count]`, `[data-toggle-filters]`, `#sort`, `.shop-mobile`, `.cat-tabs`, `.chip-row`, `[data-filter-chip]`, `[data-quick]`, `.shop-layout[data-shop]`, `.filters`, `.switch`, `.cat-list`, `fieldset`, `.check`, `.grid[data-grid]`, `.promo-tile[data-promo-tile]`, `[data-empty]`, `[data-clear]` | Title with live count; on phones category tabs and quick filter pills (the pills toggle the matching inputs in the filter column); filter column (in-stock switch, categories, checkbox groups); grid with one promo tile after the fourth card, hidden while filtering; empty state. Reads `category`, `sport`, `sale`, `q` and `sort` from the route. |
| Product page | `.pdp`, `.pdp-head`, `.gallery`, `.gallery-track[data-gallery]`, `.slide-img`, `.badge`, `.gallery-dots`, `[data-dot]`, `[data-stage]`, `#product-image`, `.buy`, `.swatches`, `[data-color]`, `.sizes`, `.size`, `#size-error`, `[data-form="add-to-bag"]`, `[data-fav]`, `.facts`, `.accordion`, `.buy-bar[data-buy-bar]` | Name and price first, then a scroll-snap gallery flush with the left edge (sticky on desktop, the next image peeking in, dots and arrows), buying column right. A color swatch swaps the first image. Sold-out sizes are `disabled`. The phone bar mirrors "Add to bag" while the main button is out of view. |
| Added popover | `[data-added]`, `.added` | Product, color and size, "View bag" and "Checkout". Closes after 6 s. |
| Bag | `.bag-layout`, `[data-lines]`, `.line-item`, `.qty`, `[data-step]`, `[data-free]`, `.meter`, `.summary`, `[data-subtotal]`, `[data-delivery]`, `[data-total]`, `.promo-code`, `[data-checkout]`, `[data-bag-empty]` | Lines are rendered from the `catalog` object and the stored bag; the empty state is one plain line. A recommendations rail follows. |
| Article | `.article`, `.article-head`, `.dek`, `.article-figure`, `.prose`, `.quote`, `.article-faq` | Column up to 896px with text at 42rem: topic line, `.h1` title, dek, date, figure, 20px prose with an inline black pill, a product rail, a quote, FAQ, then a related stories rail. |
| About | `.statement`, `.wide-photo`, `.pillars`, `.band.center.short` | A display statement, a wide photo, three numbered pillars, a closing band. |
| Membership | `.sub-head`, `.band.center`, `.tiles.three`, `.perk-cols`, `.marquee`, `.marquee-track`, `.split#join-form`, `[data-form="signup"]`, `.choice-group`, `.choice`, `#member-faq` | Department header, centered band, benefit tiles, perk columns, the orange marquee, the form beside its perks, FAQ. |
| Help | `.help-head`, `.field-search`, `[data-faq-search]`, `.help-sec`, `.qa-cols`, `.contact-cols`, `.accordion[data-faq]`, `.faq-group` with an `id` per topic, `.table-scroll`, `.size-table`, `[data-form="contact"]` | Centered display title over the search, quick assists, contact columns, then the searchable FAQ beside the message form. |
| Store finder | `.stores`, `.store-list`, `[data-store-search]`, `[data-store-open]`, `[data-store-count]`, `.store[data-store][data-open]`, `.store-map`, `.pin[data-pin]` | List and map side by side (map on top on phones). Search and "Open now" filter the list and dim the pins; picking a store enlarges its pin. Draw the user's own area or embed their map provider in a deployed site. |
| Footer | `.site-footer`, `.footer-cols`, `.footer-loc`, `.footer-bottom` | White. Four link columns and the country, then copyright and legal links. |

## Data and state

- Product data for the bag lives in the `catalog` object in the script (name, category line, price, colors with label and image). Add every product that can be put in the bag. A real store loads this from its backend.
- The bag is stored as `[{ id, color, size, qty }]` under the `kordo-bag` key through the `store` wrapper, so it survives reloads and still works where storage is blocked. It starts empty.
- Delivery is free from `FREE_OVER` (100) and costs 8 below it in the sample; replace both with the user's real rules.
- Stores, hours and pins are static markup; a real site renders them from its store data and real opening hours.
- Forms show validation and a success state but send nothing. See `references/kanorio.md` before wiring a real endpoint.
