# Pages and sections

Every view in `assets/template.html` is a `<div data-view="name">`, reached by `#/name` links. In a framework project each view becomes a real route.

## Recipes by kind of site

Pick the closest recipe. Keep the order; drop rows the brief cannot fill.

| Site | Views | Home sections, in order |
|---|---|---|
| Fintech or B2B platform (the template) | home, product, pricing, customers, story, blog, post, about, docs, changelog, contact, signup, privacy, terms, 404 | announcement bar, hero under the ribbon, logo row, product bento, numbers band, featured story and story rows with lead-in columns, developer band, news, closing call to action |
| Developer API or infrastructure | home, product, docs, changelog, pricing, blog, post, signup, privacy, terms, 404 | hero, logo row, developer band, bento of capabilities, numbers band, news, call to action |
| Consumer finance (card, wallet, savings) | home, product, pricing (as fees and limits), docs (as help center), about, contact, privacy, terms, 404 | hero, bento with a card, a balance and a transfer, numbers band, story rows (reviews the user supplies), call to action |
| B2B service or consultancy | home, product (as one service), customers, story, about, contact, privacy, terms, 404 | hero, logo row, bento of services, story rows, call to action |
| Solution or industry page | product with its sub-navigation, the browser frame showing the industry's screen, product rows, stats, FAQ | (a page, not a home) |
| Careers | about with a full-bleed photo the user supplies, two-column sections (heading left, text right), gradient stats, FAQ | (a page, not a home) |

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Header | `.site-header`, `.header-inner`, `.brand`, `.nav`, `#mega-btn`, `#mega`, `#theme-toggle`, `#menu-open` | Scrolls with the page, hairline below. The Products button opens `#mega` (three product columns and a soft "More" column); under 1000px the links move into `#menu`. On contact and sign-up the header keeps only the brand, the toggle and "Sign in" (`html[data-page]`). |
| Full-screen menu | `dialog#menu.sheet`, `.sheet-links`, `.sheet-card`, `.sheet-actions` | Rows with chevrons and dashed dividers, a "See all" card, two buttons at the bottom. |
| Sub-navigation | `.subnav`, `.subnav-in`, `.sn-title` or `.crumbs`, `nav` | First row of every inner view. Current link in ink with `aria-current="page"`, the rest indigo. |
| Ribbon | `.top`, `.under`, `svg.ribbon` (`.sm`, `.flip`), `.above` | A section with the ribbon has `.top`; `.under` slides it under the transparent header (home hero, contact, sign-up). Content goes inside `.above`. |
| Hero | `.hero`, `.hero-in`, `.ticker`, `.display.tt`, `.btn-row`, `.logos` | Ticker, two-tone display headline (the second tone hides under 600px), two buttons, then the logo row inside the same section so the ribbon runs behind it. |
| Product bento | `#products`, `.bento`, `.tile` (`.w4`, `.w6`), `.sq`, `.tile-art` (`.art-wave`, `.art-glow`, `.art-grid`, `.art-hatch`) | Title, expand square, art with interface cards (`.co`, `.device`, `.plan-card`, `.meter`, `.payouts`, `.pcard`, `.cash`, `.receipt`, `.accts`). |
| Numbers band | `.band-xl.on-dark`, `.h-xl`, `.stats4`, `.burst[data-burst]` | Centered light headline, four figures between rules, the line burst drawn by the script. |
| Announcement bar | `.announce`, `.ann-in`, `.ann-x` | Home only (`html[data-page]`); one sentence, an arrow link, a dismiss button. |
| Story rows | `#stories`, `.split-head.rule-top`, `.fstory`, `.fs-head`, `.fs-panel`, `.fs-facts`, `.srows`, `.srow`, `.lg.g1`, `.leadins` | Heading with a button left and a lead right; a featured story (row, gradient panel with an interface card, three facts); three rows; three lead-in columns with `.ibox` icons. |
| Developer band | `#developers.band.on-dark`, `.dev-grid`, `.dev-steps`, `.code[data-tabs]`, `.stats3` | Two-tone H2, buttons, numbered steps, tabbed code, three gradient numerals. |
| News | `#news`, `.tt-stack`, `.news-card`, `.nc-art`, `.news-foot` | Stacked two-tone heading, a large gradient card, a two-tone sentence and a secondary button. |
| Closing call to action | `#start.cta-end`, `.cta-sub`, `.cta-grid`, `.mini`, `.ibox` | Shared: written once after the views; CSS shows `.cta-end` after home, product, pricing, customers and story and `.cta-sub` (subscribe) after blog and post. H2, a lead, two buttons; two small items with a square icon box, a title, a line and an arrow link. |
| Product | `.ph-center`, `.browser`, `.pay-body`, `.opp`, `.label`, `.cols2`, `.prow`, `.acc details`, `.statrow`, `.capgrid`, `.faq-grid` | Centered two-tone H1 and buttons, the browser-framed screen over the flipped ribbon, logos; "The opportunity" with its ring label mark (`.lmark`); three product rows (text and button left, art panel right); an accordion; four stats; a 2×2 grid of check lists; the FAQ. |
| Pricing | `.pricing-head`, `svg.sash`, `.price-cards`, `.pc`, `.pc.custom`, `.pc-rate`, `.pc-opts`, `.ptabs`, `.featgrid`, `.rates`, `.rates-nav`, `.rate-card`, `.rc-head`, `.rc-row`, `.rc-more` | Replace every rate with the real fee schedule. The product list highlights the card in view. |
| Customers | `.cust-head`, `.cust-grid`, `.collage`, `.vcard`, `.logo-band`, `.logogrid`, `.results4`, `.filters [data-filter]`, `#story-count`, `#story-list [data-industry]`, `.stile.g1` to `.g6`, `#story-empty`, `.quote` | One chip per industry that has a story; `?industry=` preselects one. |
| Case study | `.story-hero`, `.factcard`, `.story-body`, `.stat-col`, `.story-fig`, `.prose`, `.qcard` | Breadcrumb in the sub-navigation; fact card beside the H1; figures with `.bar` in a sticky column. |
| Blog | `.feature-post`, `.fp-art`, `.filters [data-cat]`, `#post-count`, `#post-list [data-cat-of]`, `.post-row`, `.thumb`, `#post-empty` | The H1 is visually hidden (the sub-navigation names the page); `?cat=` preselects a category. |
| Article | `.post-grid`, `.post-head`, `.author`, `.prose`, `.post-fig`, `.read-next` | Author column left, title, date with the accent bar, prose with interface figures and a quote. |
| About | `.about`, `.about-art` (`#ledger-art`), `.linkrows`, `.statrow.grads` | A slanted line drawing, a statement H1, narrow prose with underlined links, link rows, gradient stats. |
| Docs | `.search #doc-q`, `.quick [data-guide]`, `.docs-grid`, `#guide-list [data-guide]`, `#guide-empty`, `#api-ref`, `.ref`, `#sdks` | The search filters quick starts and guides by their keywords and text. |
| Changelog | `.log`, `time.bar`, `.pill-s`, `.code` | One article per change with an ID, a monospace date, a status pill, a title, a note and an optional code sample. |
| Contact sales | `.flow`, `.fcard`, `.steps`, `[data-form="contact"][data-steps]`, `fieldset[data-step]`, `.hrow`, `[data-next]`, `[data-back]` | Step 1 email and country, step 2 name, company and volume, step 3 interest and message. Without JavaScript all steps show at once. `?topic=` preselects the interest. |
| Sign up | `.fcard`, `[data-form="signup"]` | Work email, name, country, pricing, password. `?plan=` preselects the pricing. |
| Footer | `.site-footer`, `.footer-cols`, `.footer-news [data-form="newsletter"]`, `.footer-bottom`, `.locale` | Four columns, the newsletter row, then the locale, the legal line with the user's own disclosure and the brand mark. |
| 404 | `data-view="404"`, `.notfound`, `.code404` | Small ribbon, monospace "404", a two-tone H1, two buttons. |

## Routing and state

- Links that start with `#/` change the view; `?key=value` after the view name is passed to it (`#/signup?plan=custom`).
- Plain `#id` links (for example `#products` in the footer) open the view that contains the section, then scroll to it.
- The `titles` map in the script sets the document title per view; update it when you add or rename views.
- In a framework project, replace the router with real routes and keep the same URLs where possible.
