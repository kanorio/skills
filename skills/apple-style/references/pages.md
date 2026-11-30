# Pages and sections

Every view in `assets/template.html` is a `<div data-view="name">`, reached by `#/name` links. In a framework project each view becomes a real route.

## Recipes by kind of site

Pick the closest recipe. Keep the order; drop rows the brief cannot fill.

| Site | Views | Home sections, in order |
|---|---|---|
| Hardware or consumer electronics brand (the template) | home, headphones (a category page per product line), store, product, specs, compare, buy, bag, care, support, newsroom, post, legal, 404 | ribbon, one full tile per hero product (grey, white, black), a 2-up tile grid, footnotes |
| Single product launch (a gadget, an e-bike, a speaker) | home as the product page, specs, buy, support, newsroom, post, legal, 404 | product sub-nav, hero with price capsule, highlights gallery, closer look, two or three chapters, color picker, footnotes |
| Product line without a shop (stockists only) | home, product, specs, compare, support, newsroom, post, legal, 404 | tiles with "Learn more" and "Where to buy" (to the user's stockists), 2-up grid, footnotes |
| Consumer goods with variants (appliances, furniture, cookware, bikes) | home, a category page per range, store, product, specs, compare, buy, bag, support, legal, 404 | tiles per range, 2-up grid, footnotes; compare by size or model |
| App or software with a hardware feel | home, product (as the app), care (as the plans page), compare, support, newsroom, post, legal, 404 | tiles with device renders or screen captures, chapters with big numbers, plans with a questions band |

Global nav, footer, home and 404 always ship. One product page can be filled from data for every product, or one view per product; keep the same anatomy. A flagship product page may run fully dark: put `.ink` on every section of that view (hero, highlights, chapters, specs) and keep the grey bands for buying and footnotes.

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Global nav | `.gnav`, `.gnav-inner`, `.gnav-mark`, `.gnav-links`, `.gnav-item > a` + `.flyout` (`.fly-label`, `ul.big`, `ul.small`), `.gnav-scrim`, `.gnav-actions`, `#search-open`, `[data-bag-count]`, `#theme-toggle`, `#menu-open` | The mark, up to eight 12px links spread across 1024px, then icons. Not sticky. Store and each category link may carry a flyout: it opens on hover or keyboard focus above 900px, the page behind blurs (`.gnav-scrim`), and choosing a link closes it (`.is-shut` until the pointer leaves). Below 900px only the mark and icons remain. |
| Phone menu | `<dialog class="menu" id="menu">`, `.menu-links`, `#menu-close` | Full-screen, 28px semibold links. Closes on a link, the close button, Escape or the backdrop. |
| Search | `<dialog class="search" id="search">`, `#search-q`, `#search-links`, `#search-empty` | A big borderless field and quick links that filter as you type. Swap the quick links for a real search when the site has one. |
| Ribbon | `.ribbon` | One centered 14px line on a grey band under the nav with a `.more` link: home and category pages. |
| Tile | `.tile`, `.tile.white`, `.tile.ink`, `.tile-name`, `.tile-sub`, `.ctas`, `.tile-note`, `.tile-img` | Name (H2), one line, two buttons, optional small note with a footnote, then the picture. Wrap the text in `.reveal`. |
| Tile grid | `.tile-grid` | Two tiles side by side with small buttons (`.btn.sm`); one column below 735px. Even count only: two or four tiles, alternating grey and black like a checkerboard. |
| Category title and icon row | `.page-head` + `.display`, `.chapnav` (`a` with `img` or a `.duo` of two `img`, `.n` for "New") | The title is left aligned in `.wrap.wide`. One link per product or task, always a small picture over a 14px name (tasks like Compare or Shop show two products side by side); the row scrolls sideways on phones. |
| Hero cards | `.gallery` > `.g-track` > `.r-card` (`.r-card.ink`), `.g-dots`, `.g-play` | Two to four wide 28px cards: name and one line top left, outline Buy then filled Learn more top right, the picture at the bottom. Same dots and play button as the highlights. |
| Lineup | `.seg [data-line-filter]`, `[data-lineup] > article[data-type]`, `.lu-img`, `.sw-row`, `.new`, `.pos`, `.price` | Under a `.sec-top` header ("Explore the lineup." and a compare link). Three to six tiles; the tray shows all or one `data-type`. |
| Shelf | `.shelf[data-shelf]` > `.s-card` (`.tint` with `--tint`, `.ink`, `.feat`, `.item`, `.item.story`), `.s-eyebrow`, `.plus`, `.paddles` > `.paddle[data-dir]` | A `.shelf-title.two-tone` header in `.wrap.wide` above it. Product shelves: eyebrow, name, one line, picture. Item shelves (`.item`): picture on top, dots, name, price. Story shelves (`.item.story`, home): a 16:10 picture, a category and a title. Reason shelves (`.feat`): a blue line icon, a title and one muted line. The paddles must follow the shelf directly. |
| Image accordion | `.accord`, `details[name]`, `summary` with `#i-down`, `figure` | Three to five rows, one open at a time, one picture beside them. |
| Index | `.index`, `.index-cols`, `ul.big`, `ul.base` | Ends a category page: an H2 with the category, then up to three columns of 28px and 17px semibold links. |
| Footnotes | `.footnotes` with `<li id="fn-…">` | Last section of a view. Link claims to them with `<sup><a href="#fn-…">1</a></sup>`; IDs are unique across all views. |
| Product sub-nav | `.lnav`, `.lnav-title`, `.lnav-more` (phone chevron, `aria-expanded`), `.lnav-links`, `.btn.sm` | Sticky at the top of product and spec views. The current link is dimmed with `aria-current="page"`. Links hide below 735px; Buy stays. On phones the links open from the chevron as a panel; changing view closes it. |
| Product hero | `.p-hero`, `.p-hero-img`, `.p-hero-row`, `.eyebrow`, `.display`, `.p-hero-sub`, `.price-cap` | Picture first, then the product name as an eyebrow, the headline as the view's H1, one line with a footnote, and the price capsule at the right. |
| Highlights | `.gallery#gallery`, `.g-track`, `.g-card`, `.g-card.on-light`, `.g-dots`, `.g-play` | Three to five cards; one dot per card. `.on-light` darkens the caption on light pictures. Every `.gallery` in the page gets its own dots and play button; a gallery plays only while its view is open. Without JavaScript the track still scrolls. |
| Closer look | `.closer`, `.closer-list`, `.closer-pill[data-src][data-alt]`, `.closer-text`, `#closer-img` | Three to five pills; the pressed one opens its text and swaps the picture. Without JavaScript every text shows. |
| Chapter | `.chapter`, `.chapter.ink`, `.eyebrow`, `.mega`, `.copy`, `.stats`, `.chapter-img` | One idea each. Copy is one paragraph with two or three bold phrases. Stats come in threes. |
| Color picker | `.swatches`, `.sw-btn[data-color]`, `#color-img`, `#color-name` | One button per color; the image file is `images/<product>-<color>.svg`. |
| Which one | `.which` | Three products: picture, name, one line, price, Buy and a link. Ends the product page before the footnotes. |
| Store | `data-view="store" class="page-grey"`, `.store-head`, `.store-help`, `.chapnav`, shelves, `#all-products` with `.seg [data-cat-filter]`, `#p-sort`, `[data-product-count]`, `[data-product-list] > .p-card[data-cat][data-price]`, `[data-empty="products"]`, `.quick` with `.btn.sm.neutral` | Grey page with white cards: title and help links, category row, a product shelf, a reasons shelf, the filterable grid, quick links. `#/store?cat=earbuds&at=all-products` preselects a category and scrolls to the grid. Sorting reads `data-price`. |
| Tech specs | `.spec-row` with an H2 and a `ul` or `dl`, `.spec-colors` | One row per topic: color, size and weight, the core tech, battery, connectivity, controls, in the box. |
| Compare | `[data-compare]`, `.cmp-pick select[data-slot]`, `.cmp[style="--rows: N"]`, `.cmp-col[data-model]`, `.s1`–`.s3`, `.is-off`, `.cmp-head`, `.cmp-val`, `.cmp-big`, `.cmp-none` | Each `.cmp` block is one section; every column in it has exactly `--rows` children so rows line up (subgrid). Put every model in every block, in the same order; extra models start with `is-off`. |
| Buy | `.buy`, `.buy-head` (spans both columns), `#buy-img`, `#engrave-preview`, `#buy-title`, `#buy-price`, `[data-form="order"]`, `#buy-colors` (round `.sw-opt` swatches), `#buy-color-name`, `#engrave-field`, `#care-group`, `#buy-total`, `[data-success="order"]` | `#/buy?p=<id>` fills the page from the `PRODUCTS` record. Add to Bag keeps the form and shows the success card. |
| Bag | `#bag-title`, `#bag-list`, `.bag-item`, `[data-qty]`, `[data-remove]`, `#bag-sum`, `#checkout`, `#checkout-note`, `#bag-empty` | Rendered from the bag in the `store` wrapper. Checkout needs a real payment provider. |
| Service and plans | `data-view="care"`, `.lnav`, `.care-hero` + `.mega`, `.svc`, `.band#plans` > `.plans` > `.plan[style="--tint:…"]` (`.price`, `.save`, `ul`, `.btn.neutral`), `.ink.qa#care-qa` with `.faq` | Centered hero, what it covers in small cards, three plan cards with the price in each plan's hue, then "Questions? Answers." on black. |
| Support | `.sup-hero` + `.xl`, `.sup-topics`, `#faq-q`, `.faq-group[data-faq-group]`, `details`, `[data-empty="faq"]`, `.band#get-help`, `[data-form="contact"]`, `.ways` | Topics jump to groups (`#/support?at=faq-room`); the field filters questions. The form ends the view on a grey band. |
| Newsroom | `.news-lead`, `.cat`, `[data-news-filter]`, `[data-news-list] > .news-card[data-cat]`, `[data-more]`, `[data-empty="news"]`, `.letter`, `[data-form="newsletter"]` | Six cards, then "Show more" adds three. |
| Article | `.article`, `.cat`, `.lead`, `.article-figure`, `.prose` (`h2`, `ul`, `blockquote`, `cite`) | 692px column, picture in a grey 28px frame, two buttons at the end. |
| Legal | `.legal`, `.prose`, section IDs `privacy`, `terms`, `offer`, `warranty` | `#/legal?at=terms` scrolls to a section. |
| Footer | `.site-footer`, `.f-crumbs [data-crumb]`, `.f-cols` > `details.f-col[open]` > `summary` (`h2` and a chevron), `.f-more`, `.f-base`, `.region` | The breadcrumb follows the view title. Four link columns, two on phones. Each column is a `details`: open and not clickable above 734px, folded into a hairline accordion on phones. |
| 404 | `data-view="404"`, `.nf`, `.display` | One display line, one sentence, two buttons. |

## Routing and state

- Links that start with `#/` change the view; `?key=value` after the view name is passed to it (`#/store?cat=speakers`, `#/buy?p=room`), and `?at=<id>` scrolls to an element inside the view.
- Plain `#id` links (footnotes) scroll inside the current view.
- The `titles` map sets the document title per view, and the breadcrumb uses the part before ` · `. Update it when you add or rename views. Detail views light up their parent in the nav (`product`, `specs` and `compare` → the category, `buy` and `bag` → store, `post` → newsroom). Sub-nav links with `?at=` jump within the view and are never marked current.
- `PRODUCTS` in the script is the single list the buy page and the bag read: name, price, optional cover price, whether engraving is offered, colors as `[id, label, hex]`, and an `image` for single-image products. Product pictures follow `images/<id>-<color>.svg`.
- The theme and the bag live in the template's `store` wrapper under two keys; a real store replaces the bag with its cart.
- In a framework project, replace the router with real routes and keep the same URLs where possible.
