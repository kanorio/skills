# Pages and sections

Every view in `assets/template.html` is a `<div data-view="name">`, reached by `#/name` links. In a framework project each view becomes a real route.

## Recipes by kind of site

Pick the closest recipe. Keep the order; drop rows the brief cannot fill.

| Site | Views | Home sections, in order |
|---|---|---|
| Coffee or tea chain with several locations (the template) | home, menu, category, item, featured, rewards, join, signin, stores, gift, story, help, legal, 404 | strip, seasonal split (cream), order-ahead split (green), gift split (berry), rewards band (cream), bakery split (house green), at-home split (cream), store search band |
| Single café or bakery | home, menu, category, item, story (as "Visit us" with hours and the map), help, legal, 404 | strip with today's hours, two or three splits (signature drink, bakery, the room), a band with the address and a "Get directions" pill |
| Bubble tea or juice brand | home, menu, category, item, featured, stores, rewards, join, legal, 404 | strip with the drink of the month, splits for the build-your-own steps and the toppings, rewards band, store search band |
| Quick-service restaurant | home, menu, category, item, stores, gift, help, legal, 404 | strip with the current deal, splits per meal (breakfast, lunch, late night), order-ahead split, store search band |
| Roaster or packaged food brand | home, menu (as the shop), category, item (as the product page with grind or size), story, stores (as stockists), help, legal, 404 | strip with the new release, splits per product line, subscription band in cream, stockist search band |
| Loyalty or membership program on its own | home, rewards, join, signin, help, legal, 404 | strip with the join pill, how-it-works steps, tiers, tab box of rewards, FAQ |

Landing pages (our story, a delivery or app page) open with a centred green display title, an optional lead, then a strip and splits.

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Header | `.site-header`, `.hdr`, `.logo`, `.nav`, `.hdr-end`, `.find`, `#theme-toggle`, `.pill.ink.signin`, `.pill.solid.ink.join`, `#menu-open` | Wordmark, four uppercase links at most, the find link, the theme toggle, black "Sign in" outline and black "Join now" solid. `fitNav()` hides the find label (`.tight`) and then the links (`.compact`) when the bar would not fit. On join and sign in only the wordmark and the toggle stay. |
| Menu sheet | `#menu` (`<dialog class="sheet">`), `.sheet-links` | Every header link plus help, a hairline, the two black pills, the find link. |
| Strip | `.strip`, `.strip-line`, `.pill` | One bold line and one white outline pill on brand green, centred, wrapping to two lines on phones. On home the line is the H1. |
| Page title | `.page-title`, `.display`, `.lead` | Centred green display title, optional lead. |
| Band | `.band`, `.band.cream`, `.h2`, `.lead`, `.pills`, `.search[data-search]` | Full-bleed, centred. Green bands take white pills; cream bands take green ones. One action per band. |
| Split block | `.split`, `.split.rev`, `.split.on-green`, `.split-media`, `.split-media.art-gift`, `.panel`, `.panel.left`, `.p-cream`, `.p-green`, `.p-deep`, `.p-berry` | Photo half and colour half. The photo uses `object-fit: cover` and keeps its subject in the middle so both 6:5 and 4:3 crops work. Add `on-green` when the panel is coloured. Copy in a cream panel is green. |
| Rewards band | `.band.cream`, `.eyebrow`, `.steps`, `.reveal` | Eyebrow, H2 in green, three steps, then a solid and an outline pill. |
| Menu | `.subnav`, `.menu-layout`, `.cat-nav`, `.menu-cat`, `.cats` | Groups (H2 over a hairline) of category circles linking to `#/category?c=<id>`. The sidebar repeats the groups as text links. |
| Category | `[data-c="name"]`, `[data-c="groups"]`, `.crumbs`, `.grid-items` | Filled from `items` by `#/category?c=<id>`; items group by `group`, and `c=new` collects every item with `isNew`. The markup shows hot coffee without JavaScript. |
| Drink page | `.crumb-bar`, `.item-hero`, `.item-img`, `[data-i]`, `[data-drink]`, `[data-qty]`, `.rule-h`, `.sizes`, `input[name=size][data-add][data-name]`, `.ofield`, `.ochev`, `.ostep`, `.stepper`, `#more-opts`, `[data-customize]`, `.add-float`, `[data-add-order]`, `[data-toast]`, `.nutri`, `[data-cost]` | Filled from `items` by `#/item?d=<id>`; the markup shows one item without JavaScript. Drinks show sizes and options; food and goods show quantity and what is inside. `data-add` on each size is the price difference; the price sits on the add-to-order pill. |
| Pickup bar | `.pickup-bar`, `#pickup`, `#pickup-err`, `#bag`, `[data-bag-count]`, `#tray`, `[data-tray]` | Shown on menu, category, featured and item. Adding without a café puts the error above the select and focuses it. |
| Featured | `.feat-grid`, `.feat`, `.feat-body.f-green`, `.f-berry`, `.f-deep` | Pairs of cards: photo, H2, one line, an "Order now" pill to the item. |
| Rewards | `.tabpanel` (hero), `.eyebrow.lg`, `.display`, `.steps`, `.tiers`, `.tier.t-sprout`, `.t-grove`, `.t-canopy`, `.tab-box`, `[role=tablist]`, `[role=tabpanel]`, `.faq` | On sand (`--sand`, `--sand-soft`) with olive headings. Hero with eyebrow, display title, one line, two pills and a photo in an arch (`.arch`). Steps use the drawn `#il-*` symbols. Three tiers at most; the tab box lists rewards by cost. |
| Join and sign in | `.auth`, `.auth-card`, `.auth-sub`, `.ofield.float`, `[data-form="join"]`, `[data-form="signin"]`, `[data-reveal]`, `.check`, `.auth-foot`, `[data-success]` | Join: a centred card on brand green; sign in (`.auth.plain`): the same card with a shadow on white. Every input has `placeholder=" "` so the label can rise onto the border. The password rule lives in `pattern` and its message in `data-pattern-mismatch`. |
| Store finder | `.finder`, `.finder-list`, `.seg[data-mode]`, `.uline`, `#store-q`, `[data-filter-toggle]`, `#store-filters[data-filter="amen"]`, `[data-delivery-note]`, `[data-count="amen"]`, `.store[data-store][data-amen][data-q]`, `.store-head`, `details`, `.hours`, `.amen`, `.map`, `.pin[data-pin]` | On desktop the finder is one screen tall: the list scrolls inside, the map fills the rest, no footer. Each café has the same id on its card and its pin; `deliver` in `data-amen` marks the cafés the delivery switch keeps. `data-q` holds extra search words. Pins are placed with `left` and `top` percentages over the drawn map. |
| Gift cards | `.gift-hero`, `.tilt`, `.ways`, `.rows`, `.row`, `.row-head`, `.label-caps`, `[data-see-all]`, `.row-track`, `[data-next]`, `.gcard.d-*`, `m-*` symbols, `[data-preview]`, `[data-gift]`, `.amounts`, `[data-form="gift"]`, `[data-count-for]`, `.duo`, `.cream-card` | Each design is a `d-<name>` class (background and motif colour) plus an `m-<name>` symbol with the same name; a design may appear in several rows. The preview follows the chosen design, amount and recipient. |
| Our story | `.page-title`, `.strip`, `.split` (`#sourcing`), `.panel.left`, `.values`, `.timeline` | Landing pattern: title, strip, two informational splits, three values, four dates. |
| Help | `.faq`, `[data-form="contact"]`, `#c-topic` | Centred title, grouped questions on the left, the form on the right. `?topic=` preselects the topic. |
| Footer | `.site-footer`, `.foot-cols`, `.foot-col` (`<details open>`), `.social`, `.foot-legal`, `.foot-copy` | Five link columns, round social buttons with generic glyphs, the legal links in a column, the copyright. On phones the columns close into disclosures. |
| 404 | `data-view="404"`, `.notfound` | A product circle, a short H1, two pills. |

## Routing and state

- Links that start with `#/` change the view; `?key=value` after the view name is passed to it: `#/item?d=latte`, `#/category?c=bakery`, `#/menu?cafe=pier`, `#/stores?q=harbor`, `#/help?topic=account`, `#/legal?at=terms`.
- `?at=<id>` scrolls to that section inside the view; `?cafe=<id>` on any view sets the pickup café.
- The router writes the current view to `<html data-now>`; CSS uses it to show the pickup bar and the add-to-order pill, and to simplify the header on join and sign in.
- The pickup café is one choice shared by every view, remembered with the template's `store` wrapper (`fernway-pickup`).
- The `titles` map in the script sets the document title per view; the category and drink pages use their own names. Update both when you add or rename views.
- In a framework project, replace the router with real routes (`/menu/[category]`, `/menu/[category]/[item]`, `/stores/[id]`), keep the same URLs where possible, and move `items`, `cats` and the café list into typed data.
