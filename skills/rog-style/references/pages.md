# Pages and sections

Every page shares the header, the promo strip, the help bubble and the footer. Views are `[data-view]` blocks switched by a small hash router; each one works when opened directly by its deep link.

## Recipes by kind of site

- **Gaming laptop or PC brand:** home (hero carousel, gear rail, highlights, membership banner), laptop list, product, comparison, esports, news, article, campaign, support, downloads, membership, about, legal, 404. This is the template as it stands.
- **Peripheral maker (keyboards, mice, headsets):** home, the laptop list as a category list per product type (switch type, sensor or driver size in the filters), product, comparison of variants, news, support, downloads for firmware, about. Esports and membership are optional.
- **Custom PC builder:** home with build tiers in the hero, the series cards as tiers, product pages as builds with a "configure" call to action, comparison of builds, support with a build status form (the repair status form), about with the workshop timeline.
- **Esports team or organisation:** home with match highlights, the esports view as the roster and schedule, the campaign view for a tournament, news, article, membership as a fan club, merchandise in the product list, about.
- **Gaming gear store:** home, the laptop list as the catalogue with filters and sort, product, comparison, news as buying guides, support, membership as loyalty points, about.

## Section anatomy

| Section | ID or hook | Contents |
|---|---|---|
| Header | `.hd` | `.logo` wordmark, `.nav` links, `[data-search-btn]` with `#search` and `[data-search-results]`, `#theme-toggle`, account and bag (`[data-bag]`) icons, `[data-menu]` with `.drawer` on narrow screens; `.promo` strip under it |
| Home hero | `.hero`, `.slides`, `.pager` | `.slide` items (first one written in the page), `.hero-copy` with display name, one line and two buttons; skewed dash buttons and `.pause` |
| Gear | `#h-gear` | Centred heading and lead, the gradient finder button, `.rail-wrap` with `.rail` of `.tile` links and two `.arrow` buttons |
| Highlights | `#h-high` | `.deep` band with `.side-l` and `.side-r`, `.hgrid` of article cards (one large pair, one row of three), "view all" link, `.glyphs` row |
| Join banner | `#h-join` | `.banner` picture with outline capitals left and a short pitch with a red button right |
| Laptop list | `#h-laptops`, `#h-narrow`, `#h-feat`, `#h-relc` | Series hero, `.series` cards (two lines plus build to order), `.filters` with `.range` budget slider and four selects, `[data-count]`, `#f-sort`, `[data-pgrid]` of `.pcard`, `[data-empty]`, related content and a small-print `.notice` |
| Product | `.pbar`, `#p-tag`, `#h-uses`, `#h-perf`, `#h-pbuy` | Sticky bar with `.pname`, price and Select, `.ptabs`; `.p-hero` render; centred `.p-name` then a full-bleed `.p-band` picture (`[data-p-band]`, never the same picture as the hero); `.feat` grid of six icon facts; `.uses` tabs with three pictures; stat row; `.split` panels with `.k` and `.k2` kickers; red band to comparison |
| Comparison | `.cmp-top`, `.spec-wrap` | Model select, "highlight differences" `.switch` (`[data-diff]`), `.cfg` columns (stock, render, name, SKU, price, button, compare checkbox), `.spec` table from `ROWS` |
| Esports | `#h-team`, `#h-squads`, `#h-creators`, `#h-matches`, `#h-apply` | Crowd hero, `.squads` with hexagon icons, `.crew-grid` of `.pl` creator panels with a `.por` portrait slot (an outlined initial until real back or side views arrive), `.matches` rows with red times and a watch link, red band with the creator form |
| News | `.n-head`, `[data-agrid]` | Heading with a slash and a lead, category select `#n-cat`, `.acard` grid, `[data-more]` |
| Article | `.post`, `.side`, `#h-latest` | Date with slashes, title, picture, `.prose`, `.crumbs`; `.side.cut` panel with author, share (copy link, email), category, topics and popular posts; latest three cards |
| Campaign | `.ev`, `#h-ev`, `#h-how`, `#h-prizes`, `#h-enter` | Crowd hero with a campaign tag, display title, dates and a cyan button; `.steps` with outline numbers; `.prizes` in `.frame` brackets; the entry form |
| Support | `#h-sup`, `#h-sel`, `#h-faq`, `#h-news2` | Search hero, `.cats` product buttons, `.stabs` tabs (drivers and manuals, repair with the status form, warranty), `.faq` details with a filter, notices list, `.c-links` contact list |
| Downloads | `.dl-hero`, `#h-pick` | Type and model selects, `.dl-list` table with download buttons and status, `.tools3` cards, help links |
| Membership | `#h-crew`, `#h-how2`, `#h-earn`, `#h-spend`, `#h-ranks`, `#h-joinf` | Hero, `.howto` three steps, `.earn` and `.rewards` picture cards with `.pts`, `.tiers` rank table on `.deep` inside a `.chamf` chamfer frame (it scrolls sideways on phones), red band with the sign-up form |
| About | `#h-about`, `#h-numbers`, `#h-man`, `#h-time` | `.a-hero` with `.outline` capitals, red stats band with the large mark, `.manifesto` beside a render, `.timeline` |
| Legal, 404 | `.prose`, 404 view | Prose column; outline "404", one line and a way home |
| Footer | `.ft` | Newsletter form, `.ft-links`, `.social` icons, `.hud` line, region and legal links, the large red mark on the home page only |

## Data shapes

- `PRODUCTS`: `{ s, name, short, series, size, panel, mem, price, img, pop, badge, btn }` plus the spec lines shown on cards. `PRODUCT` indexes it by slug.
- `CONFIGS`: per product slug, a list of `[SKU, price, in stock, [one value per ROWS entry]]`. `ROWS` names the specification rows.
- `CATS`: category key to label. `ARTICLES`: `{ s, t, c, d (ISO date), img, x (one line), by, topics }`. `BODIES`: per article slug, the paragraphs; `null` keeps the article written in the page.
- `CREATORS`: `[handle, "role · city"]`.
- `DL`: per product type, `{ models, files: [[name, version, ISO date, size]] }`.
- `USES`: one paragraph per use tab on the product page.
- `IMAGES`: picture key to a full quoted path. A key that already appears on an `<img data-key>` in the page is read from there, so each file is referenced once.

## Routing and state

- Routes: `#/`, `#/laptops` (`?finder=1` scrolls to the finder), `#/product/<slug>`, `#/compare?m=<slug>`, `#/esports`, `#/news?cat=<key>`, `#/news/<slug>`, `#/event`, `#/support`, `#/downloads`, `#/crew`, `#/about`, `#/legal`; anything else, including an unknown product or article slug, shows the 404 view.
- In-page links (`#p-gallery`, `#p-buy`, `#main`) scroll without changing the view.
- The news category writes `?cat=` into the hash, so a filtered list can be shared.
- Theme, the bag count and the dismissed help bubble are kept in `localStorage` under the `hv-` keys, with a memory fallback inside sandboxes.
