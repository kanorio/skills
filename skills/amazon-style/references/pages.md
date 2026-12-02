# Pages and sections

Every view in `assets/template.html` is a `<div data-view="name">`, reached by `#/name` links. Query parameters after `?` carry state: `#/shop?cat=kitchen&q=kettle&deal=1&sort=price-asc`, `#/product?id=towels`, `#/best?cat=pantry`, `#/store?id=Ironvale`, `#/help?section=returns`, `#/legal?section=privacy`. The router writes the view name to `body[data-route]`, which the cart and orders use for the gray shelf and sign-in and create account use to hide the site header and footer. In a framework project each view becomes a real route and the parameters become real query strings.

## Recipes by kind of site

Pick the closest recipe, keep the order, drop rows the brief cannot fill.

| Site | Views | Home sections, in order |
|---|---|---|
| General or multi-department store (the template) | home, deals, shop, best, product, store, cart, plus, signin, register, orders, help, about, legal, 404 | hero cards, deals strip, four quad boxes, best sellers rail, colour banner, a second strip, sign-in block |
| Grocery or pantry shop | home, deals (weekly offers), shop (aisles), best, product, cart, plus (delivery pass), signin, register, orders, help, legal, 404 | hero cards for this week's offers, a strip of staples, quads per aisle and a "deal of the day", a banner for delivery slots, a strip per aisle |
| Electronics, hardware or parts store | home, deals, shop, best, product, store (per maker), cart, signin, orders, help, legal, 404 | hero cards for launches and sales, quads by category and by maker, best sellers rail, a banner for a bundle, a strip of accessories; the product information table carries the real specs |
| Book, game or media shop | home, deals, shop (genres), best, product, store (per author or studio), cart, signin, help, about, legal, 404 | hero cards for featured releases, quads by genre, ranked best sellers, a banner for a series, a new releases strip |
| Single-brand store with many products | home, shop, product, cart, signin, help, about, legal, 404 | hero cards, quads by collection, a strip, a banner, best sellers |
| Marketplace or second-hand shop | home, shop, best, product, store (per seller), cart, signin, register, orders, help, about, legal, 404 | hero cards, quads by category, a "Just listed" strip, best sellers rail; "Sold by" in the buy box links to each seller's store |

Header, footer, home, legal and 404 always ship. Cart and product ship whenever anything can be bought. The membership view ships only when there is a real paid plan.

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Top bar | `.bar`, `.bar-inner`, `.brand`, `.brand-mark`, `.brand-name`, `.where` (`data-where-open`, `[data-where]`), `.search[data-search]`, `#q-cat`, `#q`, `.acct`, `.orders`, `#theme-toggle`, `.cart[data-cart]`, `[data-cart-count]`, `.menu-btn` | Never wraps between 640 and 1440px: "Deliver to" and orders hide below 900px (a `.where-strip` appears under the department bar), and below 640px the search drops to its own row and the department select hides. |
| Department bar | `.cats`, `.cats-inner`, `.cats-all[data-menu-open]`, `.cats-promo` | "All", today's deals, best sellers, the membership, five to eight departments, help, one bold promotion on the right (hidden below 1280px). Scrolls sideways, never wraps. |
| Drawer | `#drawer.drawer`, `[data-cat-links]`, `[data-menu-close]` | `<dialog>`. Department links are generated from `CATS`. |
| Location dialog | `#where.modal`, `[data-form="location"]`, `#zip` | One postal code field; on success every `[data-where]` shows the code and it is stored. |
| Hero cards | `.hero`, `#hero-row.hero-row`, `.hc` (`style="--b:var(--band-2)"`, `.hc.deep`), `.hc-title`, `.hc-sub`, `.hc-art`, `.hero-arrow[data-hero]` | Four to six cards, each one link: a heavy offer headline with a number, one short line, one or two product cut-outs. The row scrolls and snaps; the arrows move it. |
| Colour strip | `.strip` (`style="--b:…"`, `.strip.deep`), `.strip-title`, `.title-link`, `.rail.mini[data-card="mini"]` | Full bleed. A heavy title that links, with a chevron; small white cards. One or two per page. |
| Quad boxes | `.quads`, `.quad`, `.quad-title`, `.title-link`, `.quad-grid`, `.tile`, `.quad-more`, `.quad-note`, `[data-countdown]` | Four on desktop, two on tablets, one on phones, where the sign-in quad gives way to `.m-signin` right under the hero cards. Mix: a 2 by 2 of products, a single deal with tag and countdown, a 2 by 2 of departments, a sign-in or delivery box. |
| Shelf and rail | `.shelf` (`.shelf.flat` on the product page), `.shelf-head`, `.h2`, `.rail` with `data-rail="<list>"`, `data-card="deal|rank|mini"` and an `id` for arrows | The list names a function in `RAILS`, or `cat:<id>` for one department ranked by orders. Rails with an `id` get 8px side arrows from the script. Five to ten cards. |
| Product card | `card(p, kind)` renders `.pc`, `.pc-media`, `.badge` or `.rank`, `.quick`, `.pc-title`, `.rate`, `.stars`, `.deal-row`, `.tag`, `.deal-label`, `.price-row`, `.price`, `.list`, `.ship`, `.dots`, `[data-add]` | `full` for results and the store, `deal` for the deals grid, `rank` for best sellers, `mini` for strips. Products with `opts` show colour dots and "See options" instead of "Add to cart". Edit the card once in `card()`. |
| Colour banner | `.band` (`--b` picks the band colour; `.band.full` on about), `.band-copy`, `.band-link`, `.band-art` | One per page at most, between rails; 8px corners, a heavy headline and an underlined "Shop now". |
| Sign-in block | `.signin-block` | Last block of the home page. |
| Deals | `[data-deal-type]` chips, `.deals-layout`, `.filters` with `input[name=deal-cat|deal-rate|deal-min]`, `[data-deal-cats]`, `[data-deal-grid]`, `[data-deal-empty]`, `.countdown` | Chips pick the kind of deal (`DEAL_TYPES`); the column picks department, rating and discount. Department radios are generated for departments that have deals. |
| Results | `.result-bar`, `[data-result-count]`, `[data-toggle-filters]`, `#sort`, `.shop[data-shop]`, `.filters`, `[data-cat-filter]`, `[data-rating]`, `[data-price]`, `input[name=deal|tomorrow|free]`, `[data-grid]`, `[data-empty]`, `[data-clear]` | Reads `cat`, `q`, `deal` and `sort` from the route. Filters list only values that exist. |
| Best sellers | `[data-best-h]`, `.best-layout`, `.tree`, `[data-best-tree]`, `[data-best-secs]`, `.best-sec[data-best]`, `.page-n` | One section per department in `CATS`, built once; `?cat=` shows one. |
| Product page | `.crumbs`, `.pdp`, `.gallery`, `[data-thumbs]`, `[data-stage]`, `.stage-acts` with `[data-heart]` and `[data-share]`, `.pdp-info`, `[data-p-…]`, `[data-opts]`, `.buybox[data-form="add-to-cart"]`, `[data-buy-now]`, `[data-list]`, `.pdp-sec`, `.specs`, `#reviews`, `[data-hist]`, `.review`, `[data-helpful]` | Every `[data-p-*]` field is filled from the catalog row by `renderProduct()`; `[data-p-store]` links to the maker's store. Below 768px `.pdp-info` becomes `display: contents` and `order` puts the store link, title and rating above the picture, the thumbnails turn into dots, and the buy box loses its frame and its second price. The static markup is the first product, for pages without JavaScript. |
| Brand store | `[data-store-banner]`, `.store-name`, `[data-store-line]`, `[data-store-art]`, `.store-nav`, `.store-h`, `[data-follow]`, `[data-store-tabs]`, `[data-store-search]`, `#store-q`, `[data-store-grid]` | `renderStore(id)` reads the maker's rows; `STORES` holds each maker's line and band colour. Tabs are the maker's product types. |
| Membership | `.member-hero`, `.member-mark`, `.member-h`, `.perks`, `.perk-art`, `#plans.plans-band`, `.plans`, `.plan`, `input[name=plan]` with `data-note`, `[data-plan-note]`, `.member-strip`, `.pill-link` | Four plans at most; the trial button goes to create account. |
| Added panel | `[data-added]`, `[data-added-art]`, `[data-added-name]`, `[data-added-sub]` | Shows after any add; closes after 6 s. |
| Cart | `.cart-layout`, `[data-lines]`, `.line`, `.qty`, `[data-step]`, `[data-del]`, `[data-save]`, `[data-saved]`, `[data-move]`, `[data-free]`, `.meter`, `[data-subtotal]`, `[data-checkout]`, `[data-cart-empty]`, `data-rail="also"` | On the gray shelf. The empty state is static content; the summary hides while the cart is empty. |
| Sign in, create account | `.auth`, `.auth-card`, `[data-form="login"]` with `[data-step="1"]`, `[data-step="2"]`, `[data-who]`, `[data-change]`; `[data-form="signup"]`, `.auth-alt`, `.auth-foot` | No site header or footer. Sign-in asks for the email or number first, then the password. |
| Orders | `.order`, `.order-head`, `.order-body`, `.status.go`, `.order-item`, `[data-track]`, `[data-track-panel]` | One card per order on the gray shelf; "Buy it again" uses `data-add`. |
| Help | `.help-band`, `.help-tiles`, `.help-tile`, `.hi`, `.help-lib`, `[data-faq-search]`, `.topics [data-topic]`, `.faq-box`, `[data-faq]`, `.faq-group` with an `id` per topic, `#contact`, `[data-form="contact"]` | Six to nine tiles; `?section=` picks a topic or scrolls to the contact form; a search looks through every topic. |
| About, legal, 404 | `.band.full`, `.facts`, `.prose`, `#conditions`, `#privacy`, `.lost` | Short. Legal text is sample text to replace. |
| Footer | `.foot`, `.to-top`, `.foot-cols`, `.foot-mid`, `.foot-pill`, `.foot-bottom`, `.foot-svc` | Four link columns, the logo with language and currency boxes, the service grid and the legal links. |

## Data and state

- `CATS` lists the departments; the search select, the drawer, the filter column, the deal department radios, the best sellers tree and its sections are generated from it, so add a department there and in the department bar.
- `products` holds one row per product: `id`, `name`, `maker`, `cat`, `type`, `price`, optional `list` (the struck price), `deal` (in today's deals), `rating`, `reviews`, `bought`, `days` (1 means tomorrow), optional `badge`, optional `opts` ("Label:#color" pairs that recolor the art) and `about` (bullets). Cards, rails, results, deals, best sellers, stores, the product page and the cart all read from it. A real store loads these rows from its backend.
- `STORES` maps a maker to its banner line and band colour; makers without an entry get a plain line.
- Product art is a `<symbol id="art-<id>">` in the sprite. For photos, put one `<img data-photo="<id>">` per product in `#photos`; `art()` uses it everywhere and `scripts/inline.mjs` embeds it.
- The cart is `[{ id, opt, qty }]` under `pennyrow-cart`, saved items under `pennyrow-saved`, the postal code under `pennyrow-zip`, all through the `store` wrapper so it still works where storage is blocked.
- `FREE_OVER` (35) and `DELIVERY` (5.99) are the sample delivery rules; delivery dates are computed from today plus `days`; the countdown ends at local midnight. Replace all of them with the store's real rules.
- Forms validate and show a success state but send nothing. See `references/kanorio.md` before wiring a real endpoint.
