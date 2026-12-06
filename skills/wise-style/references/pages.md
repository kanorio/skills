# Pages and sections

Every view in `assets/template.html` is a `<div data-view="name">`, reached by `#/name` links. In a framework project each view becomes a real route. Each view also sets `data-top` (`lime`, `soft`, `forest` or nothing), which colors the header to match the top of that view.

## Recipes by kind of site

Pick the closest recipe. Keep the order; drop rows the brief cannot fill.

| Site | Views | Home sections, in order |
|---|---|---|
| Small professional practice: bookkeeping, tax, payroll (the template) | home, services, service, pricing, guides, guide, about, help, contact, start, privacy, terms, 404 | lime hero, card trio with the calculator, lime block with pill bars, proof row, three steps on a grey band, forest trust band, quotes, guides, lime closing block |
| Insurance broker or financial adviser | home, services (as cover types or advice areas), service, about, guides, help, contact, privacy, terms, 404 | lime hero, card trio (the calculator becomes a cover or fee estimate), proof row, three steps, quotes, guides, call to action |
| Subscription app or fintech product | home, pricing, help, start, privacy, terms, 404 | lime hero, card trio with product widgets, lime block with pill bars comparing plans or usage, proof row, steps, call to action |
| Local service with prices (cleaning, tutoring, clinic, studio) | home, services, pricing, about, contact, privacy, 404 | lime hero, card trio (one card is the quote calculator), proof row, steps, quotes, call to action |
| Nonprofit or membership | home, about, guides (as news), help, start (as join or donate form), privacy, 404 | lime hero, card trio of programmes, lime block with pill bars showing where money goes, proof row, quotes, call to action |

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Header | `.site-header`, `.head`, `.brand`, `.nav`, `.head-end`, `#theme-toggle`, `.text-link`, `#menu-open` | Four links at most; under 1000px they move into `#menu` (`<dialog class="sheet">`), set in the display face, and under 480px the primary pill moves there too, so a long brand name or button label never wraps or pushes the page sideways. The header takes the top color of the view from `data-top`. |
| Hero | `.hero.band-lime.center`, `.display`, `.lead`, `.btn-row.center` | Three or four short lines of capitals (about five on phones, filling the width), a lead under 30 words, a primary and a tint pill. Bottom padding leaves room for the trio to overlap. |
| Card trio | `.trio` (inside `.wrap.wide`), `.card.t-aqua`, `.card.t-ink`, `.card.t-plum`, `.mock`, `.big`, `.paypill`, `.note-pill` | Columns 1 : 1.36 : 1, pulled up into the lime field. Center card holds the calculator; side cards hold one widget or one pill row each. Stacks on phones. |
| Calculator | `.calc.mock[data-calc]` (`#quote` on home, `.calc-card` in the service head), `[data-tier]`, `[data-step]`, `[data-pay]`, `[data-tax]`, `[data-total]` | Chips as a radio group, a stepper (0 to 50), a switch, the total in `.big`, a lime button to `#/start?plan=custom`. Prices come from `RATES` in the script; every copy shares one quote, so the home and service calculators always agree. |
| Fee split | `#fees`, `.block.t-lime`, `.bars-card`, `#bars-total`, `.bars`, `.bar.is-top`, `[data-share]` | Shares in `data-share` sum to 1; widths in `--w` shorten row by row; the figures follow the calculator. Rows reveal with a left-to-right wipe. |
| Proof row | `.h-plain`, `.proof`, `.ic.lg.t-aqua` | Three facts the business can stand behind, each with a 96px aqua badge. No invented numbers. |
| Steps | `.section.sec-soft`, `.head-row`, `.grid-3`, `.card.step` | On a full-bleed grey band: white cards with a huge numeral, an H3, one muted sentence. Three steps. |
| Forest trust band | `.section.band-forest`, `.trust`, `.h-feature`, `.art`, `.trust-items`, `.ic.ring` | Lime sentence-case heading, muted lead, a lime pill, one CSS object illustration; three outline-badge facts under a hairline. |
| Reviews | `.reviews-sec`, `[data-reviews]`, `.arrow`, `.q-track`, `.q-card.t-lime`, `.q-card.t-forest`, `.q-who` | A left-aligned display H2 with a grey back arrow and a lime next arrow under it; on the right, saturated lime and forest cards (initials avatar and business on top, the quote at 600, the name in a pill at the bottom) in a row that scrolls sideways to the page edge by arrows, touch or keyboard. Three to six real quotes with permission. |
| Guides teaser | `#home-guides` | Filled by the script from `GUIDES`. |
| Call to action | `.block.t-lime.center` (or `.t-band`) | A rounded lime block with forest capitals, a forest pill and a tint pill; use the forest version when the section above is light. |
| Feature rows | `.feature`, `.feature.flip`, `.media.t-*`, `.mock`, `.float`, `.copy`, `.h-feature` | Media panel and copy side by side, alternating; a lime pill plus an underlined link. Stack on phones with the media first. |
| Page head | `.top.band-lime` (about, pricing, 404), `.top.top-forest` (service), `.top.band-soft` (services, contact), `.band-forest.subbar` (guides, guide), plain (help, legal), `data-top="flow"` (sign-up) | Centered heavy H1, lead and pills; the about head continues into a wide `.media.hero-media` lifted with `.lift`. The forest head sets lime capitals, a pale lead, three ticks and two pills beside a white calculator card. |
| Services | `[data-filterable="service"]`, `[data-filter]`, `[data-count]`, `.svc-grid`, `.svc[data-cat]`, `.svc-price`, `[data-empty]`, `[data-reset]` | Four columns, two on tablets, one on phones. `?cat=` preselects a chip. |
| Service | `.top.top-forest`, `.hero-copy`, `.ticks`, `.calc-card`, `.feature`, `.sec-soft .belief`, `.band-forest#included .rows`, `.qa-list` | Product-page order: forest head with the calculator, three alternating feature rows (report, receipts, bookkeeper) with floating chips, three steps on grey, what is included on forest, three questions. |
| Pricing | `.seg-wrap [data-billing]`, `.plan-list`, `.plan-row`, `.plan-amt`, `.plan-go`, `[data-monthly]`, `[data-yearly]`, `.fees`, `.fee-group`, `.fee-head`, `.fee-rows` | Lime head with the billing switch; one white 32px list card overlapping the bottom of the field, a row per plan (name, who it is for, a bold price, a lime round arrow to `#/start?plan=`); then "Fees at a glance": groups under a line icon, the item on the left, the price right-aligned, hairlines between rows, included items in the link color. Never a grid of plan cards. |
| Guides | `[data-filterable="guide"]`, `.band-forest.subbar`, `.search #g-q`, `#guide-list`, `.g-group[data-group]`, `.g-head`, `.g-card.is-feature` | A slim forest bar with the title, chips and search; below, one group per category with a left-aligned display H2 and chevron; the first guide spans two columns. Empty groups hide while filtering. `?cat=` preselects. |
| Guide | `.band-forest.subbar .crumbs`, `.article`, `.article-cover`, `.h-title`, `.article-meta`, `.prose`, `.callout.t-lime`, `#related` | Forest breadcrumb bar, a 700px column: cover, tag, sentence-case H1 (`.h-title`, not the display face), author and date, lead, a lime "short version" callout, bold H2 sections, a table, related guides. |
| About | `.top.band-lime.center`, `.media.hero-media.t-ink .crew`, `.feature`, `.band-forest`, `.sec-soft .belief` | Centered heavy H1, the team as a wide ink panel of initials, a story feature row, a forest mission band with lime capitals, three numbered promises on grey. |
| Help | `.h-title`, `.search #h-q`, `[data-filterable="question"]`, `.tiles .tile[data-filter]`, `.qa[data-cat]`, `.btn-outline` | Plain white top with a sentence-case greeting and a pill search, topic tiles that filter, a `<details>` list, then "Still need help?" with an outline pill. |
| Contact | `.form-split`, `.form-card`, `[data-form="contact"]`, `.pick`, `.info`, `.hours` | Name, email, business type, topic pills (checkboxes), time pills (radios), message. Office hours in an aqua card. |
| Start (sign-up) | `[data-top="flow"]`, `.flow`, `.flow-plan`, `#start-plan`, `#start-price`, `[data-form="signup"]`, `.or`, `.flow-close` | A focused flow: the header keeps only the brand, the theme toggle and a close button, the footer hides, and one narrow centered column holds a sentence-case title, the chosen plan in a pale pill with a change link, single-column fields, a lime submit and an outline "talk first" pill. `?plan=solo|standard|growing|custom` fills the plan pill; `custom` shows the calculator's total. |
| Legal | `.legal` | Privacy and terms: short H2 sections with the user's own text. |
| 404 | `data-view="404"`, `.band-lime`, `.num` | A giant heavy "404", a capital H1, a lead, two pills. |
| Footer | `.site-footer`, `.foot-grid`, `.foot-brand`, `.social`, `.foot-bottom` | Four link columns first; under a hairline, the brand on the left and round icon links on the right (generic icons until the brand gives its real profiles); then the legal lines in small muted text. No newsletter field. |

## Routing and state

- Links that start with `#/` change the view; `?key=value` after the view name is passed to it (`#/services?cat=payroll`, `#/start?plan=growing`).
- Plain `#id` links (`#quote`) open the view that holds the section, then scroll to it.
- The `titles` map in the script sets the document title per view; update it when you add or rename views.
- Any section with `data-filterable="noun"` gets chips, search, a live count ("Showing 3 guides") and an empty state from one shared function; items only need `data-cat`.
- In a framework project, replace the router with real routes, keep the same URLs where possible, and move `GUIDES`, `RATES` and `PLANS` into typed data.
