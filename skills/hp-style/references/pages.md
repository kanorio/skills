# Pages and sections

Every view in `assets/template.html` is a `<div data-view="name">`, reached by `#/name` links. Query parameters after `?` carry state: `#/shop?cat=laptops&q=dock&deal=1&sort=price-asc`, `#/product?id=forge16`, `#/guide?id=ink-schedule`, `#/support?section=book`, `#/business?section=quote`. A `section` parameter scrolls to that ID inside the view. In a framework project each view becomes a real route and the parameters become real query strings.

## Recipes by kind of site

Pick the closest recipe, keep the order, drop rows the brief cannot fill.

| Site | Views | Home sections, in order |
|---|---|---|
| Computer and printer store (the template) | home, shop, product, cart, business, support, guides, guide, legal, 404 | hero slides, category strip, must-have tiles, business banner, repair and refill features, guide cards, help band |
| Electronics or accessories shop | home, shop, product, cart, support, guides, guide, legal, 404 | hero slides, category strip, must-have tiles, a banner for the main offer, guide cards, help band |
| Repair or IT service | home, support (booking first), shop as a price list without the cart, guides, guide, legal, 404 | a hero with booking, a strip of service types, tiles for the popular repairs, a banner for business support, guide cards, help band |
| Device leasing or office equipment | home, business (plans and quote), shop, product (monthly price first), support, legal, 404 | hero with the plan offer, strip of device types, tiles for bundles, steps, a banner for the quote, help band |
| Single-product maker | home, product, cart, support, guides, legal, 404 | one hero slide, the overview banner with stats, tiles for accessories, guide cards, help band |

Header, footer, home, legal and 404 always ship. Results, product and cart ship whenever anything can be bought.

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Header | `.hd`, `.hd-in`, `.brand`, `.nav`, `.nav .biz`, `.tools`, `.ib`, `[data-search-open]`, `#theme-toggle`, `[data-cart]`, `[data-cart-n]`, `.menu-btn` | Never wraps: the links fold into the drawer below 1240px. The outlined "For business" button is the last link. |
| Search panel | `#searchbar`, `[data-form="search"]`, `#q` | Opens under the header; Enter sends the words to the results. |
| Drawer | `#drawer.drawer`, `[data-menu-close]` | `<dialog>` with every link, including the ones the header hides. |
| Hero | `.hero`, `.slide` (`.s1`…`.s3` set `--glow`), `.slide-copy`, `.kicker`, `.display`, `.lead`, `.btn-pale`, `.slide-art`, `.pill-ctl`, `[data-hero-step]`, `[data-hero-go]` | One to four slides; the first headline is the page's `<h1>`, the rest are `<h2>`. One product per slide, one pale button. |
| Band | `.band` with `.sec` sections inside | Several sections can share one band; use `.pt0` on the second and later sections. |
| Category strip | `.cats.ruled.c6` (`.c4`, `.c5` for other counts) | Product cut-out over a label, vertical rules between; three per row on tablets, a ruled list on phones. |
| Tiles | `.tiles`, `.tile`, `.tile-media`, `.btn.btn-sm` | Four per row; one title, one line, one small button. |
| Promo banner | `.promo.on-dark`, `.copy`, `.kicker`, `.btn-pale` | One per band at most. The business view and other pages open with one holding their `<h1>`. |
| Features | `.split`, `.feature`, `.feature-media`, `.links`, `.link-arrow` | Two columns, each with one or two arrow links. |
| Guide cards | `.cards[data-guides="3"]`, `.card`, `.card-media` (`.g1`…`.g4` set the glow), `.date` | Filled from `POSTS`; `data-guides` is how many to show. `.lead-card` makes the first card run full width. |
| Help band | `.helpband.on-dark`, `.help-row` | Big centered question and four to six icon links. |
| Disclaimers | `.disclaim-band[data-disclaim]`, `.disclaim`, `[data-disclaim-close]` | One white rounded box of numbered notes before the footer, shown on the views listed in `DISCLAIM` (product, range, guide); the cross hides it for the rest of the visit. |
| Footer | `.ft`, `.ft-rel`, `.ft-region`, `.ft-cols`, `.ft-col`, `.ft-acc`, `.ft-news`, `.social`, `[data-form="newsletter"]`, `.ft-legal` | "Related links" opens a row of links, then the region line, three link columns and "Stay connected" with social icons and the newsletter, legal links split by pipes and the company line. Below 640px each link column folds into an accordion. |
| Breadcrumb | `.crumbs` | White, 13px, sentence case, slashes between the steps. |
| Section bar | `.subnav[data-subnav]`, `.subnav-pick`, `[data-subnav-label]`, `.subnav-links`, `.btn.btn-sm` | Sticky under the head of the range and product views: links to section IDs, the current one blue as you scroll, and the page's main action as one small blue button on the right. Below 820px the links fold into a drop-down behind the current section's name. |
| Light promo | `.promo-lite`, `.copy`, `.pl-art` | A white rounded card on a gray band: a question, a near-black and an outlined button, and the product on a slanted blue panel. |
| Range | `.r-head`, `.r-art` (slanted panel with a blue stripe), `.subnav` (the section bar), `.benefits.on-dark`, `.ben-list`, `.band` with `.compare-cards` (`.cc`, `.cc-range`, `.cc-sum`, `.label`, `.cc-specs`) and `.promo-lite`, `.cats.ruled`, `.sup2`, `.faqband` | Introduces one family before its list: a white head with kicker, title, paragraph and two buttons; the section bar; a dark benefits banner; three white compare cards on a gray band that link to products, then a light promo card; accessories; two support cards; a near-black FAQ band and the disclaimers. Header "Laptops" links here. |
| Results | `.page-head`, `.shop[data-shop]`, `.filters`, `.fg` (`<details>`), `.pm`, `[data-cat-links]`, `[data-f="use|price|mem"]`, `input[name=deal]`, `.side-promo`, `.toolbar`, `[data-filters]`, `[data-count]`, `[data-compare-open]`, `.sort #sort`, `[data-cmp-msg]`, `[data-rows]`, `[data-empty]`, `[data-clear]` | Reads `cat`, `q`, `deal` and `sort` from the route. Filter groups are generated with counts and hide when empty. |
| Result row | `row(p)` renders `.row`, `.row-media`, `.cmp`, `.label` (the offer line), `.row-title`, `.rating`, `.stars`, `.row-sum`, `.specline`, `.sku`, `.row-buy`, `.stock`, `.was`, `.now`, `.r-btns`, `[data-add]` | Edit the row once in `row()`. The first five specs make the spec line. The buttons are small and sized to their words: "Add to cart" in blue, "See product" outlined. |
| Compare | `#compare.sheet`, `[data-compare-table]`, `[data-compare]`, `[data-compare-close]` | Up to three products; rows are the union of their spec labels. |
| Product page | `.pdp`, `[data-stage]` (`.stage`, on two slanted blue stripes), `[data-thumbs]`, `[data-angle-step]`, `[data-p-…]`, `.offer-bar`, `.p-title`, `.p-sum`, `.p-price`, `.swatches[data-p-opts]`, `.buy-row`, `[data-buy]` (the buy column and the section bar), `[data-p-monthly]`, `.label.p-specs`, `.spec-rows`, `.perks`, `.subnav`, `#p-overview`, `.ov-head`, `.ov-media`, `.stats`, `#p-specs`, `.spec-table`, `#p-reviews`, `.reviews`, `.rev`, `[data-helpful]`, `#p-more`, `.minis[data-minis="also"]` | Every `[data-p-*]` field is filled from the catalog row by `renderProduct()`. The static markup is the first product, for pages without JavaScript. |
| Added panel | `[data-added]`, `[data-added-art]`, `[data-added-name]` | Shows after any add outside the cart; closes after 6 s. |
| Cart | `.cart-grid[data-cart-full]`, `[data-lines]`, `.line`, `.qty`, `[data-step]`, `.summary`, `[data-free-note]`, `.meter [data-meter]`, `[data-sub]`, `[data-ship]`, `[data-total]`, `[data-checkout]`, `[data-checkout-note]`, `[data-cart-empty]`, `.minis[data-minis="essentials"]` | The minus turns into a bin at one. The empty state is static content. |
| Business | `.promo` with the `<h1>`, `#plans`, `.terms` (radios `name="term"`), `.plans`, `.plan.pick`, `[data-plan]`, `[data-term-label]`, `[data-pick]`, `.steps.ruled.c4`, `#quote`, `[data-form="quote"]` | `data-plan` holds the 24-month price; the term switch multiplies it. "Get a quote" preselects the plan in the form. |
| Support | `.display` `<h1>`, `[data-faq-search]`, `.htiles.ruled.c5`, `#book`, `[data-form="repair"]`, `#faq` (`.faqband`, white rounded rows on near-black), `[data-faq]`, `[data-faq-empty]`, `#contact`, `.hours`, `[data-form="contact"]` | The help search filters the FAQ as you type and opens the matches. |
| Guides, guide | `.cards.lead-card[data-guides]`, `[data-g-title]`, `[data-g-meta]`, `[data-g-cover]`, `[data-g-body]`, `[data-g-related]` | The article is filled from `POSTS` by `renderPost()`. |
| Legal, 404 | `.legal`, `#terms`, `#privacy`, `#returns`, `.lost` | Legal text is sample text to replace. |

## Data and state

- `CATS` lists the categories (the filter column is generated from it, so add a category there and in the strip and header). `USES` and `PRICES` are the usage and price filter values.
- `products` holds one row per product: `id`, `cat`, `name` (short), `title` (the long descriptive title), `use`, `price`, optional `list` (the previous price; it shows struck through with "Save"), optional `mem` (the memory filter), `rating`, `reviews`, `art` (a drawing in the sprite), optional `c` (chassis colour) and `w` (screen wallpaper from `WALLS`), optional `flag` (the blue offer line), `sum` (the bold summary), `specs` (label and value pairs), optional `feats` (three big stats for the overview banner; the first three specs stand in when missing) and optional `opts` (colour name and chassis colour). A real store loads these rows from its backend.
- `DISCLAIM` lists the views that show the disclaimers box; edit its notes in the markup before `</main>`.
- `POSTS` holds the guides: `id`, `cat`, `date`, `mins`, `art`, `g` (the cover glow), `title`, `ex` (excerpt) and `body` (paragraphs).
- The cart is `[{ id, opt, qty }]` under `<KEY>-cart`, the theme under `<KEY>-theme`, both through the `store` wrapper so it still works where storage is blocked.
- `FREE_OVER` (50) and `DELIVERY` (9.99) are the sample delivery rules; `monthly()` is a sample plan price (price plus 8 percent over 24 months). Replace all of them with the real rules.
- Forms validate and show a success state but send nothing. See `references/kanorio.md` before wiring a real endpoint.
