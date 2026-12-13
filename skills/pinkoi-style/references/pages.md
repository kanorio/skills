# Pages

Every view is a `<div data-view="name">` in `assets/template.html`, reached by a hash route (`#/name?key=value`). Header, footer, the toast and the sprite are shared. Each view has exactly one `<h1>` (visually hidden on home and journal).

## Recipes

| Site | Views to keep | Notes |
|---|---|---|
| Marketplace of many makers | all | The template as shipped. |
| One brand's design shop | home, shop, search, product, edit, gifts, journal, article, help, about, cart, login, legal, 404 | Drop `studio` and `sell`; the studio card on the product page becomes "About the maker"; remove studio names under cards. |
| Craft collective or co-op | home, shop, product, studio, journal, about, sell, cart, help, legal, 404 | Studios are the members; `sell` becomes "Join the collective". |
| Gift shop | home, gifts, edit, shop, product, cart, help, legal, 404 | Move Gift ideas to second place in the category row; edits become seasonal gift lists. |
| Tea, coffee or pantry goods | home, shop, product, studio, journal, article, cart, help, legal, 404 | Options are weights; add brewing notes under Details. |

## Shared parts

- **Header** `.hd`: `.hd-row` (`.logo`, `form.search` with `.search-box` and `.trend`, `.hd-act` with `.hd-sell`, `.login-txt`, `.login-ico`, cart `.icon-btn.hd-cart` with `.badge[data-cart-count]`, `#theme-toggle`, and `.hd-page` and `.hd-apply` that show only on the seller page), then `nav.nav`. First item `.is-hot.dot`; campaign items `.dot`. Route rules on `html[data-route]` hide the search box on `journal` and `article`, and on `sell` hide the search, category row, sign-in and cart and make the header sticky.
- **Footer** `.ft`: `.ft-cols` (four link columns and a follow column with `.social` and the newsletter form `data-form="newsletter"`), `.ft-base` (small wordmark, tagline, copyright, locale).
- **Product card** `card(p)` in the script, `.pc` in CSS: `.pc-media` (`a.pc-img` with the square image and `.tags`, `.pc-save` heart), `h3.pc-t`, `.pc-s` studio, price line, `.pc-hot`, `.chips`, `.rating`. `card(p, true)` is the mini version without studio, heart and extras.
- **Section head** `.sh`: `h2`, optional `.sh-n` circled number and `.sh-sub`, then `.sh-side` (text, link or pager buttons).

## Home `#/`

1. `.posters[data-posters]`: portrait `.poster` links with `--pbg` set inline (a content colour), `.poster-k` label, `strong` headline, `.poster-m` line and the product image; `.is-pale` for dark text on a light colour. `.dots[data-poster-dots]` is built by the script.
2. `#h-edits` section: `EDITS` (title and six product ids each) drive the circled number, sub-title, `1/4` count and `[data-grid="edit"]`.
3. `#h-occ`: `.panel.occ`, five white cards linking to `#/gifts?occ=…`.
4. `#h-fresh`: `[data-grid="fresh"]` with six static cards (visible without JavaScript); See more shows the whole catalogue.
5. `#h-corners`: `.mosaic` with one `.big` scene and four product tiles, captions in `.cap`.
6. `.warm` band `#h-bench`: `.bench` with one wide `.first` story and two smaller ones.
7. `#h-stories`: `.pills` (each `data-craft` is a studio id) and `[data-story]` (feature photo, three product rows, studio card).
8. `#h-saves`: `[data-saves]`, six square photos with "Saved N minutes ago".

## Results `#/shop`, `#/shop?cat=paper`, `#/search?q=mug`

One view (`shop`) in two modes. `.shop` grid: `aside.rail#rail` (`[data-cat-list]`, `.sw` switches `data-f="free|made|sale"`, `price` radios, `data-from` checkboxes, `.rail-foot` with `[data-clear]` and the mobile `[data-rail-done]` "Show N pieces" button that folds the rail and jumps to the results), then the main column: `.rail-toggle` (mobile), browse-only `.ranks` (`[data-rank-top]`, `[data-rank-list]`), search-only `.narrow` (`.circles` with `data-q`, `[data-promo-studios]`), `.res-bar` (`h1[data-shop-title]`, `[data-count]`, `[data-sort]`), `[data-results]` (four static cards for visitors without JavaScript), `[data-empty]`, `[data-pages]`, search-only `.also`. Filtering, sorting and paging (12 per page) run in `applyShop()`; search matches title, studio, category, material, description and tags.

## Product `#/product?id=mug`

`.crumbs`; `.pd` (gallery: `.pd-stage` with `[data-p-img]`, `.pd-arrow`, `[data-thumbs]` built from `shots(p)`: the photo, then two settings from `SCENES` (static defaults carry `src` for visitors without JavaScript); `.pd-buy`: `h1[data-p-title]`, rating, `.pd-price`, `[data-p-tags]`, `.pd-ship`, `.pd-opts` selects, `[data-add-cart]`, `[data-save-p]`, `.pd-notes`). `.pd-tabs` sticks to the top with `.utabs` anchors (`#p-details`, `#p-ship`, `#p-reviews`) and compact actions. `.pd-body`: sections with `.prose` and `dl.spec`, reviews from `REVIEWS`; `.pd-side` with `[data-p-studio]` and `[data-p-more]`. `[data-grid="similar"]` below; `.buybar` is fixed to the bottom under 768 px. Everything is filled by `renderProduct(id)`; the static HTML is the first product.

## Studio `#/studio?id=quietpot`

`.st-head` (`.st-id` with the square `.mono.st-logo`, name, `.st-meta`, rating, `dl.st-stats`; `.st-side` with Follow `[data-follow]`, Message, `dl.st-facts`), `.notice`, `.utabs` with `data-st-tab` (goods, story, policy) and matching `[data-st-panel]`. Goods: `.coupons` (`.coupon` cards, `[data-claim]`), then a `.shop` with a small rail and `[data-st-grid]` with in-studio search `[data-st-q]`. Filled by `renderStudio(id)`.

## Edit `#/edit`

`.ed-hero` (`--pbg` content colour, kicker, display title, paragraph, scene photo), `.ed-info` strip, sticky `.ed-tabs` with `.ttabs` anchors and scroll spy, `.ed-sec` sections (`h2` in `--edit-ink`, `.sub`, `.tiny`, `[data-grid="ed-…"]`, an outline button), `.ed-promo` (photo left, text right), `.reads` band with two `.read-card`s. One edit per campaign: copy the view, change `--pbg`, `--edit-ink` (override on the view) and the product id lists.

## Gift ideas `#/gifts?occ=home`

`.gf-hero` navy band with a line drawing, `.ttabs[data-occ-tabs]` (occasion), `.gf-rings` (`data-who` buttons), `[data-themes]` of `.theme-card` links carrying `data-occ` (space-separated) and `data-who`, `[data-themes-none]`, and a `.panel` with `[data-grid="gifts"]` that follows the visible themes.

## Journal `#/journal` and article `#/article`

Journal: `.jn-mast` (journal name, section links with chevrons), `.jn-lead` (one large and two stacked stories with captions), `.jn-cols` (`.post-row` list: image, `.kicker`, 16 px weight 400 title, `.byline`, blue Read the story; hidden rows `[data-more-post]` behind Older stories; aside with `.rule` headings, `.mini-posts`, `.spot` studio card), `.topic-cloud`.
Article: `.art` two columns; `h1` 30 px weight 400, `.byline`, `.toc`, `h2` 22 px weight 400, `.embed` studio card, `figure` with a centred grey caption, `.btn-dark` pill, `[data-grid="article"]`, `.share`, `.author`.

## Help `#/help?section=contact`

`.help-hero` navy band with a pill search `[data-faq-q]`, `.help-cats` (four plus two outlined topic buttons), `.help-cols`: `.faq` of `<details>` filtered by the search, `.activity` list, and the contact form `#contact` (`data-form="contact"`).

## About `#/about?section=figures`

`.utabs` row, `.intro2` (h1 and prose), `.figures` navy band (`dl` of eight label-over-number pairs), `#voices` with `.quotes` columns of `.quote` cards.

## Seller page `#/sell`

The header row becomes the seller bar (wordmark, `.hd-page` "for makers", `#theme-toggle`, `.hd-apply` Apply now; sticky), and `.sell-bar` under it holds the centred anchor links with scroll spy, `.sell-hero` photo with a scrim and a fluid display headline, `#s-why` `.why` (illustration over a label and a big navy figure), `#s-plans` `.big-tabs` (`data-seller`, values in `PLANS`) over `table.plans` (`.pick` column in `--plan-tint`), `.slogan` band with `.stripes`, `#s-apply` form `data-form="apply"`.

## Cart `#/cart`, log in `#/login`, legal, 404

Cart: `[data-cart-lines]` grouped by studio (`.group`, `.group-hd`, `.line` with `.stepper` and Remove), `[data-cart-empty]`, `.summary` (items, shipping per studio: free when every line ships free or the studio subtotal reaches 40, the discount code form, total, coral Check out). Log in: `.auth` box with `.utabs` (`data-auth`) switching two forms. Legal: `.legal` prose. 404: big faint numeral, h1, coral button, a product row.

## Data

- `CATS`: category id to label (header row, rail, crumbs).
- `STUDIOS`: id to name, city, country, since, rating, review count, product count, sold, followers, monogram letter, colour, reply rate, reply time, dispatch time and a one-line quote.
- `P`: products (`id`, `t` title, `s` studio id, `cat`, `price`, `was`, `ship`, `hot`, `chips`, `g` search tags (shown as chips on the product page), `r`, `n`, `m` material, `z` size, `d` description, `opts`). The product id is also its picture key.
- `EDITS`, `REVIEWS`, `PLANS`, `PAGE` (results per page).
- Cart and saves persist through `store` under `nookfair-cart` and `nookfair-saved`.
