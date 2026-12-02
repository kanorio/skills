# Pages and sections

Every view in `assets/template.html` is a `<div data-view="name">`, reached by `#/name` links. Query parameters after `?` carry state: `#/browse?tag=Cozy&specials=1&max=10&sort=low&q=puzzle`, `#/specials`, `#/charts`, `#/game?id=ember`, `#/post?id=winter-storms`, `#/support?section=refunds`, `#/legal?section=privacy`. In a framework project each view becomes a real route and the parameters become real query strings.

## Recipes by kind of site

Pick the closest recipe, keep the order, drop what the brief cannot fill.

| Site | Views | Home sections, in order |
|---|---|---|
| Games label or indie studio store (the template) | home, browse (category hubs), specials, charts, game, cart, news, post, library, signin, support, about, legal, 404 | featured carousel, discounts mosaic, newsletter band, two featured tags, tabbed list with preview, category tiles, the label's own games |
| Single game or small studio site | home (as the game page), news, post, support, about, legal, 404 | the game page content directly: media stage, buy panel, about, reviews; then news; drop browse and tiles |
| Digital goods shop (fonts, presets, sound packs, ebooks, printables) | home, browse, charts (best sellers), product (`game` view), cart, library (downloads), signin, support, about, legal, 404 | featured carousel, discounts mosaic, category tiles by format, tabbed list (new, best sellers, on sale, under a price), newsletter |
| Board game or tabletop shop | home, browse, product, cart, news (designer notes, events), post, signin, support, about, legal, 404 | featured carousel, discounts mosaic, tiles by player count or type, tabbed list, upcoming releases rail |
| Software or plugin marketplace | home, browse, charts, product, cart, library (licences), signin, support, legal, 404 | carousel of featured tools, tiles by category, tabbed list (new, popular, free), featured tags |
| Course or video library sold per item | home, browse, product, cart, library (owned courses), signin, support, about, legal, 404 | carousel, tiles by subject, tabbed list, "Free to start" rail |

Header, footer, home, legal and 404 always ship. Product page and cart ship whenever anything can be bought.

## Data: the catalog rows

`#catalog` in the browse view is the single source for every card, list and page. One `<li data-game>` per item:

| Attribute | Meaning |
|---|---|
| `data-game` | id used in links (`#/game?id=…`) and in the art symbol `cv-<id>` |
| `.r-t` link text | the title |
| `data-dev` | maker; the item belongs to the store's own rail when it equals `STORE_NAME` |
| `data-tags` | tags separated by `|`; the first is the breadcrumb, tags used twice or more become filters |
| `data-price` / `data-was` | price, and the old price when discounted; `""` means coming soon, `"0"` means free |
| `data-date` | release date `YYYY-MM-DD` (a future date for coming soon) |
| `data-score` / `data-reviews` | share of positive reviews and their count; leave both out when there are none |
| `data-os` | platform or format badges: `win`, `mac`, `linux`, `mp3`, `flac` (add more in `OS`) |
| `data-feat` | feature list keys: `solo`, `coop`, `online`, `pad`, `cloud` (add more in `FEATS`) |
| `data-blurb` / `data-about` | the short description, and the longer one with paragraphs separated by `|` |
| `data-art` / `data-for` | reuse another item's art; mark an add-on of another item (it shows under "Content for this game") |

To add a field (for example "What's included"), add a `data-*` attribute to the rows, read it in the `GAMES` parser, give its slot on the product page a `data-g` name and fill it in `renderGame()` through `G("<name>")`. Never look a row attribute up with a global selector: `$("[data-inc]")` finds the first catalog row, not the product page. Form fields use `data-req` for their error message, so that name is taken too.

Without JavaScript the rows show as a plain list. With real cover art, put `<img src="images/<file>" width height alt="">` inside the row; screenshots go into `#shots` as `<img data-shot="<id>" …>` in order.

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Top bar | `.top`, `.brand`, `.mark`, `.primary`, `.who[data-who]`, `#theme-toggle`, `.cart-btn[data-cart]`, `[data-cart-count]`, `.menu[data-pop]`, `.menu-panel` | Five capitals links at most. Below 1100px the links move into the menu. Below 760px the menu button moves to the far left and `.top-search` (`#q-top`) shows in the bar; below 520px the logo and "Sign in" hide. Never wraps. |
| Store bar | `.subnav`, `.cats[data-pop]`, `.cats-panel`, `.search[data-search]`, `#q` | Categories dropdown (a `<details>`, works without JavaScript), up to four quick links (the first two stay on phones), the search (moves to the top bar below 760px). Every `[data-search]` form searches browse. |
| Featured carousel | `.car[data-car]`, `[data-slides]`, `.slide`, `.slide-info`, `.shots`, `.why`, `.car-arrow[data-car-step]`, `[data-dots]` | Three to six slides from `FEATURED` (`[id, reason]`). The static first slide is the no-JavaScript fallback. |
| Rail | `.head`, `.steps`, `[data-step]` with `aria-controls`, `.rail` with `id`, `data-rail="<list>"`, `data-card="mini"` | The list names a function in `LISTS`; five to twelve items. |
| Discounts mosaic | `ul.de[data-rail="deals"][data-card="de"]`, `.de-tall`, `.de-wide`, `.de-card`, `.lbl` (`.r1` pink frame, `.r2` lime frame) | `CARDS.de` takes the first four items: two tall (`crop()` with `DE_CROP`), two wide. Labels come from `LABELS`; use real sale names. |
| Featured tags | `.ft2`, `.sec-h.up`, `.sec-sub`, `ul.ftg[data-rail][data-card="ft"]`, `.ftc`, `.more` | Two blocks; each list in `LISTS` returns four items for a tag. |
| Category tiles | `.rail.tiles`, `.tile` with `--a` and `--b` | Six tiles link to `#/browse?tag=…`; static markup. |
| Tabbed list | `[data-tabs]`, `.tab[data-tab]`, `.tl`, `[data-tab-list]`, `.pv[data-pv]` | Each tab names a list in `LISTS`; eight rows; arrow keys move between tabs. |
| Promotional band | `.band`, `[data-form="newsletter"]`, `[data-ok="newsletter"]` | One per page at most. |
| Hub banner | `.hub`, `.hub-art[data-hub-art]`, `.hub-t[data-browse-h]`, `.hub-sub[data-hub-sub]` | The browse view's banner: title and subtitle follow the filters (all, a tag, specials), the art is the first result's cover. Reuse it for any category or sale page. |
| Specials | `[data-view="specials"]`, `.hub`, `.spx[data-spx]`, `[data-spx-tab="high|genre|under"]`, `[data-shelves]`, `.shelf`, `.shelf-row` | Top Picks are the three deepest deals; `SHELVES` names the shelves of each tab (`GENRES` for By Genre). Every card is a real discount. |
| Category hub | `.is-hub` on the browse view, `.hubx[data-hubx]`, `.hpop[data-hpop]` (`.big`, `.hp`, `.hp-foot`), `[data-htabs]` (`a.tab` with `aria-current`), `.hc` (`.hc-main`, `.hc-blurb`, `.hc-shots`, `.hc-foot`) | Turns on when the route has one `tag` and no `q`: popular titles by review count, list tabs that change `sort` or `specials`, filters on the left, big cards instead of rows. |
| Charts | `.charts`, `.chart-main`, `.chart-hero` with `.chart-art[data-chart-art]` (the first row's art), `.cside` (links, `aria-current` on the current chart), `.chart-h`, `.chart-sub`, `table.chart`, `[data-chart] tr[data-id]`, `.c-cap`, `.ct`, `.c-pr`, `.mv.up|down|new`, `.c-wk` | Rows are static markup (rank, title link, move, weeks); the script adds the cover and price block from the catalog. Real sales data only. |
| Browse | `[data-browse-h]`, `.results-bar`, `[data-count]`, `#sort`, `[data-filter-toggle]`, `[data-results]`, `[data-results-empty]`, `.filters[data-filters]`, `#f-q`, `#f-max`, `input[name=specials|soon|tag]`, `[data-clear]` | Reads `q`, `tag`, `max`, `specials` and `sort` from the route. |
| Game page | `.gbd[data-g="bd"]` (dimmed art behind the top), `.gp`, `[data-g="stage|thumbs|cap|blurb|reviews|date|dev|tags|wish|buy-h|os|buy|dlc-wrap|dlc|dlc-all|about-wrap|about|readmore|req|req-os|score|feats|more"]`, `.hud`, `.wishbar`, `.purchase`, `.buy`, `.sh-row`, `.sh`, `.about`, `.req`, `.review`, `.verdict` | `renderGame()` fills every slot through `G()`, which only looks inside the game view. The static markup is the first item. Review cards are static examples: replace them with real reviews or remove them. |
| Cart | `[data-lines]`, `.line`, `[data-remove]`, `[data-cart-empty]`, `[data-total]`, `[data-form="checkout"]`, `[data-ok="checkout"]` | Checkout moves the items into the library and empties the cart (front end only). |
| News hub | `.nl`, `.nside`, `.nside-t`, `.nside-l`, `.nside-list[data-news-chips] button[data-kind]`, `.nside-a`, `.day-h`, `[data-news] li` with `data-kind`, `data-post`, `data-game` | Kinds: `patch`, `devlog`, `event`. Group posts under one `.day-h` per period. |
| Article | `[data-post="kind|title|date|art|body|buy"]`, `template[data-body="<post id>"]` | The first article is static; others take their body from their `<template>` and their title, date and kind from the list item. |
| Library | `[data-lib-tabs]`, `[data-lib]`, `.cap.tall`, `[data-key]`, `[data-lib-empty]` | Owned games and wishlist from storage. |
| Sign in | `[data-auth-tabs]`, `[data-form="login"]`, `[data-form="signup"]`, `[data-reveal]` | One card, two tabs. |
| About | `.ah`, `.ah-in`, `.ah-brand`, `.ah-t`, `.stats` (`[data-n-titles]`, `[data-n-studios]` count from the catalog), `.btn-cta`, `.ah-art`, `.cta` (`.rev` puts the art right), `.promise`, `.fg` | Numbers in the hero are counted, never typed in; six promises at most. |
| Support | `ul.boxes`, `.box`, `.faq details` with ids, `#contact`, `[data-form="contact"]` | `#/support?section=<id>` opens and scrolls to a question. |
| Toast | `[data-toast]`, `[data-toast-text]` | After add to cart, wishlist or library. |

## Interactions to keep working

Theme toggle, menu and categories dropdowns (close on outside click and on navigation), carousel arrows, dots and autoplay, rail arrows, tabs with hover and focus preview, header search (both search fields) into browse, every browse filter and sort with the hub title and subtitle following them, category hub tabs, specials tabs, thumbnails on the game page, "Read more", wishlist, add to cart or library, remove from cart, checkout, library tabs and keys, sign-in tabs, password reveal, news chips, and every form with floating errors, a busy state and a success box.
