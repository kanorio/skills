# Pages and sections

Every view in `assets/template.html` is a `<div data-view="name">`, reached by `#/name` links. In a framework project each view becomes a real route.

## Recipes by kind of site

Pick the closest recipe. Keep the order; drop rows the brief cannot fill. This style suits anything sold one model at a time, where a large picture and a few numbers make the case: vehicles, mobility, energy, gear and other considered purchases.

| Site | Views | Home sections, in order |
|---|---|---|
| Car, motorbike or EV maker (the template) | home, vehicle, design, inventory, drive, energy, locations, support, article, about, privacy, terms, 404 | hero carousel, ash feature card with stats, lineup photo-card carousel, two ash cards, a text section with dark and gray buttons, a second photo-card carousel, footnotes |
| E-bikes, scooters or boards | home, vehicle (the bike page), design (frame, colour, battery), inventory (ready to ship), drive (a test ride), locations (dealers), support, article, privacy, terms, 404 | hero carousel, lineup carousel, ash cards, text section |
| Home batteries, solar or heat pumps | home, energy (the product page), design (sizing the system), drive (a consultation or site survey), locations (installers), support, article, about, privacy, 404 | hero carousel of products, ash feature card, product carousel, text section |
| Outdoor, expedition or adventure gear | home, vehicle (the product page), design (finish and options), inventory, drive (a showroom visit), locations, support, about, 404 | hero carousel, lineup carousel by use (mountain, coast, city), ash cards |
| One high-ticket product (a watch, a speaker, a bike, furniture) | home, vehicle (the product page), design, drive (a private appointment), locations, support, privacy, 404 | one hero, feature card, a carousel of details, the specs on black |

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Promo strip | `[data-promo]`, `[data-promo-text]`, `[data-promo-link]`, `.has-promo` on `<html>` | Shown per view from the `PROMOS` map in the script (vehicle, inventory and energy in the sample). Sticky at the top; on those views the header scrolls away instead of sticking. On phones it takes two lines, the second an underlined link. |
| Header | `.site-header`, `.wordmark`, `.nav`, `#vehicles-btn`, `.header-end`, `#theme-toggle`, `#menu-open` | Spaced wordmark, up to seven text links (one may open the mega panel), two outline icon links (support, locations) and the theme button; phones show the wordmark, the theme button and a "Menu" text button. `.is-clear` with `.on-dark` / `.on-light` is set from the `data-tone` of the picture under it inside a `[data-head]` section. |
| Mega panel, mobile menu | `#mega`, `.mega-car`, `.mega-links`, `#scrim`; `#menu` (`<dialog>`) | Product drawings with "Learn" and "Order" sub-links, plus a column of links. Closes on Escape, the scrim or a route change. |
| Bottom dock | `.dock`, `[data-ask]`, `#ask-q`, `.dock-drive`, `.dock-chat`, `[data-to-top]`, `data-dock` on `<html>` | Per view from the `DOCK` map: `full` (question field and demo-drive button; on phones a chat square and the drive button), `order` on product pages (on phones a chat square, a dark order button and back to top), `ask` (the question field alone, energy), `mini` (a chat square, tool pages) and `none` (support, articles, about and the map). The question is passed to the support view as `?q=`. |
| Hero carousel | `.hero[data-hero][data-head]`, `[data-slides]`, `.slide[data-tone]`, `.media`, `.car`, `.slide-copy`, `.slide-sub`, `.hero-arrow[data-step]`, `[data-dots]` | A scroll-snap track, so it swipes without the script; arrows loop; it advances every 7 seconds unless hovered, focused or reduced motion. Only the first slide has the view's `h1`. `.bleed` slides it under the header; `.bleed-m` only on phones (the home page). `.slide.full` fills the viewport, `.slide.small` uses the 40px title. |
| Product sub-navigation | `.subnav[data-subnav]`, `.subnav.solid` | Fixed under the promo strip; `.is-shown` once the `[data-head]` section has scrolled away, `.on-black` over a `[data-band]` section. Name on the left, a dark button (and optional text links) on the right. |
| Ash feature card | `.ash-card.feature`, `.stats`, `.feature-media` | Headline, one muted line, two figures, dark and white buttons; two rounded pictures with a caption on the right. |
| Photo-card carousel | `.carousel[data-carousel]`, `.track-wrap`, `[data-track]`, `.pcard[data-tone]`, `.pcard-kicker`, `.pcard-copy`, `.track-prev`, `.track-next`, `[data-dots]` | Cards with a category top left and the name, a sub-line and two buttons bottom left. Arrows disable at the ends. |
| Two ash cards | `.duo`, `.ash-card`, `.has-media` | Title, a muted line and a white button; optionally a drawing at the bottom right or a picture filling the right third. |
| Feature cards | `.fcards`, `.fcard`, `.round-btn[data-more]`, `.more`, `#detail` | Portrait pictures with a title bottom left; the + opens `#detail` with the card's `.more` text. |
| Explore | `.explore`, `[data-trim-tabs]`, `[data-trim]`, `.explore-car`, `.explore-foot`, `[data-s="range|accel|top"]` | A segmented trim switch over the drawing on a soft ash stage, then the name and three figures with dividers. |
| Text block, tri, pair | `.text-block`, `.tri .ash-card .ic`, `.pair` | A 48px headline with a muted paragraph; three ash cards with an outline icon; two rounded pictures with a title and a line. |
| Specs band | `.band-black[data-band]#specs`, `.spec-head`, `.spec-group`, `.spec-list`, `[data-s=…]`, `.drawing`, `.dim.len`, `.dim.hgt` | Groups of three-column label and value pairs separated by hairlines; the drawing carries the length and height. |
| Closing panel | `.cta-panel` | A picture that fades into black, a headline and one blue button at the top. |
| Configurator | `.design`, `.stage`, `#cfg-car`, `.opts`, `[data-cfg-models]`, `.choice`, `.swatches`, `.swatch`, `.toggle`, `[data-mode]`, `[data-finance]`, `.summary`, `[data-continue]`, `.order`, `[data-form=order]` | One `cfg` object holds the model, trim, paint, wheels, interior and payment mode; `renderConfig()` repaints the drawing and every `[data-out]` label and price. The order form opens on "Continue to Order" (it is open without the script). |
| Inventory | `[data-pay]`, `.inv-layout`, `.filters`, `[data-inv-cond]`, `.fgroup`, `[name=inv-model]`, `[name=inv-range]`, `[name=inv-pay]`, `#inv-sort`, `[data-inv-count]`, `[data-inv]`, `.inv`, `.feats`, `.dot`, `[data-inv-empty]` | Cards carry `data-model`, `data-cond`, `data-price`, `data-range`. Payment switches every price line between finance and cash. Filter groups start closed on phones. |
| Demo drive | `.drive-head`, `.perks`, `.ic-box`, `.step`, `.pick-list`, `.pick`, `.drive-photo`, `[data-d-scene]`, `[data-d-car]`, `[data-days]`, `.chip`, `[data-form=drive]` | Three numbered steps; the picture follows the chosen model; the day chips show the next six days; `?m=` and `?loc=` preselect. |
| Energy | `.slide.full`, `.subnav.solid`, `.stats.big`, `.ptabs[data-ptabs]`, `.scene-text`, `[data-ptab-img]`, `.estimator`, `#e-bill`, `.quote`, `[data-form=quote]`, `.cta-black`, `#battery` | Statistics and steps on black, a picture with text over its sky, a picture with progress tabs, the estimate beside the quote form, and a black closing row with an outlined and a gray button. |
| Finder | `.finder`, `.map-wrap`, `[data-map]`, `.pin`, `.finder-panel`, `#loc-q`, `[data-loc-type]`, `[data-locs]`, `.loc`, `.loc-more`, `.zoom[data-zoom]`, `.legend` | Pins are built from the list (`data-x`, `data-y` in percent of the 4:3 map) with an icon per type. Choosing a row or a pin highlights both. `?type=` preselects. |
| Support | `.help-hero`, `#help-q`, `[data-topics]`, `[data-faq] details[data-topic]`, `[data-help-empty]`, `.faq-links`, `#contact`, `[data-form=contact]`, `#c-topic` | A centered 48px title over a wide search; `?topic=`, `?q=` and `?at=contact` work. |
| Help article | `.article`, `.toc`, `.doc`, `.back-top` | Section IDs in the article match the list on the left. |
| About | `.slide.full.small`, `.hero-stats`, `.rows`, `.row`, `.ptabs`, `[data-form=updates]` | A full hero with figures along the bottom, a centered paragraph with an outlined button, then black rows of title and text. |
| Legal, 404, footer | `.legal`, `.notfound`, `.notes`, `.site-footer`, `.foot-dark` | Short and plain; `.foot-dark` (from `DARK_FOOT`) turns the footer black after a black band. |

## Routing and state

- Links that start with `#/` change the view; `?key=value` after the view name is passed to it (`#/vehicle?m=fjell`, `#/design?m=strata&trim=1&paint=ember&wheels=sport`, `#/design?m=tern&at=order`, `#/drive?m=tern&loc=northgate`, `#/inventory?model=talus`, `#/locations?type=charger`, `#/support?topic=charging`, `#/support?q=warranty`, `#/energy?at=quote`).
- `?at=<id>` scrolls to that section after the view opens. Plain `#id` links scroll inside the page; `#top` scrolls to the top.
- `MODELS` is the single source for products. Pictures the script swaps in are read from `img[data-scene]` elements already on the page (`data-scene-ref` on a progress tab names one), so they survive `scripts/inline.mjs`.
- `PROMOS`, `DOCK` and `DARK_FOOT` decide the promo strip, the dock and the footer per view.
- The theme lives in the `store` wrapper (local storage when allowed, memory inside a sandbox).
- The `titles` map sets the document title per view; the model and configurator views add the product name.
- The vehicle view stands for every product in the sample. In a real build, make one page per product from data and point the links at them.
