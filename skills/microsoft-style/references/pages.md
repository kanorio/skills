# Pages and sections

Every view in `assets/template.html` is a `<div data-view="name">`, reached by `#/name` links. In a framework project each view becomes a real route.

## Recipes by kind of site

Pick the closest recipe. Keep the order; drop rows the brief cannot fill.

| Site | Views | Home sections, in order |
|---|---|---|
| Software and hardware company (the template) | home, leaf (product overview), products, product (build page), plans, support, docs, careers, cart, about, contact, signin, legal, 404 | tinted hero with greeting, audience switch, ask box and chips; product rail; quick links; feature card offer; story cards; business split |
| SaaS or productivity app | home, a product overview per app, plans, support, docs, about, contact, signin, legal, 404 (drop products, product and cart) | hero with the ask box searching help; rail of plan or feature cards; quick links; feature card for the trial; story cards as customer guides; business split |
| Enterprise service or B2B platform | home, a product overview per solution, plans, docs, support, contact, careers, about, legal, 404 | hero with "For small teams / For enterprises" in the switch; rail of solution cards; feature card; story cards as case studies; business split leading to contact |
| Hardware or device brand | home, a product overview per device, products, product, support, cart, about, contact, legal, 404 | hero with "Shop / Get help" chips; rail of devices; quick links by category; feature card for an offer; story cards as setup guides |
| IT services, agency or reseller | home, products (as services), a product overview per service, contact, about, careers, support, legal, 404 | hero with the ask box searching services; rail of service cards; story cards for industries served; business split with a contact button |

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Header | `.site-header`, `.header-inner`, `.brand`, `#nav-main.nav`, `#sub-name.sub-name`, `#sub-nav.nav`, `#sub-cta.sub-cta`, `.btn-xs`, `.btn-ink`, `.btn-line`, `details.allm`, `#allm-panel`, `#sub-row`, `#sub-drop`, `#sub-m-name`, `#sub-m-links`, `.tools`, `.tool`, `.t-search`, `.t-signin`, `.m-only`, `.tool-label`, `.count[data-cart-count]`, `.avatar`, `#theme-toggle`, `#menu-open` | Home shows `#nav-main` (six links at most). Every other view shows its section from `SUBS`, picked through `SUB_OF`: name, home route, four links and up to two buttons; `setSub()` fills the bar, the `.is-sub` class and the phone row. The All menu copies the footer columns. Small buttons hide under 1280px, labels under 1180px; under 1080px the links move into `#menu`, the brand centers and the section folds into `#sub-row`. Never let the header wrap; with more links, collapse earlier. |
| Phone menu | `dialog#menu.sheet`, `.sheet-top`, `#menu-links`, `.sheet-link`, `details.sheet-group`, `#menu-close` | A full-width panel from the top: close row, the main links, then the footer columns as folding groups (built by the script), Sign in. |
| Offer bar | `.notice`, `#notice`, `#notice-close` | One sentence, one underlined link, a close button. Remove it when there is no real offer. |
| Floating ask | `.fab` | One link to the help center, fixed at the bottom right; icon only on phones. |
| Hero (home) | `.wash`, `.hero`, `.display`, `.seg[data-seg="aud"]`, `.hint`, `form.ask[data-ask]`, `.chips`, `.chip[data-q][data-aud]` | Centered greeting, the switch, an italic hint, the ask box and three chips per audience. Submitting the ask box or a chip opens the help center with the query. `.enter` with `--i` staggers the entrance. |
| Product rail | `.rail-zone`, `#rail`, `.pcard[data-aud]`, `.pcard-art`, `.pcard-body`, `.badge`, `.btn-light`, `#rail-prev`, `#rail-next` | Three to six cards per audience. Each card: drawn product (`<svg data-c>` with `<use href="#art-…">`), optional badge, title, one line, one white button. |
| Quick links | `.quick` | Four to six links, each a line icon over underlined text. |
| Feature card | `.feature-card`, `.fc-text`, `.fc-art` | One offer or announcement with a badge, H2, paragraph, button and `.more` link; the art panel is inset. |
| Story cards | `.cards3`, `.card`, `.card-art`, `.card-body` | Three guides, stories or announcements, each with a tinted art panel and a blue button. |
| Business split | `.split`, `.ticks`, `.panel-art` | H2, lead, three ticks, a blue and an outline button, art on the right. |
| Page head | `.page-head.wash`, `.crumbs`, `.h1`, `.lead` | Top of support and contact; centered on support. |
| Product overview | `.hero-art`, `.local`, `.local-inner`, `.local-links`, `.hero-art-grid`, `.hero-copy`, `.hero-pic`, `.tabcards`, `.is-on`, `.head-left`, `.eyebrow`, `.feat`, `[data-feat]`, `.feat-item[data-show]`, `.feat-art[data-show]`, `.pills[data-tabs]`, `.stats`, `.stat`, `.deep`, `.family`, `.fam`, `.colors`, `.fam-specs`, `#leaf-acc-grid`, `.notes` | Hero with eyebrow, display headline, lead and two buttons; the anchor bar on its lower edge (sticky once scrolled past); three audience tab cards; accordion with art (`data-show` on each row drives the picture); pill tabs over three stats; one dark band comparing up to three products; accessories drawn from `CATALOG` with buy buttons; FAQ; numbered footnotes for every claim with a superscript. |
| Shop | `.shop-page`, `.shop-layout`, `#refine`, `.filter`, `.filter-opts`, `input[name=shopcat]`, `input[name=price]`, `input[name=sale]`, `#shop-count`, `#sort`, `#shop-grid`, `.shop-card`, `.shop-art`, `.shop-name`, `.price`, `.was`, `#shop-empty`, `[data-shop-reset]`, `.pager` | Cards are drawn from `CATALOG` by `cardHTML()`: every entry with `cat` is a card, in order, without buttons; an entry with `was` gets the yellow badge and counts as on sale. `?cat=` selects a category. Price ranges live in `PRICES`. |
| Build page | `.stepper`, `.pd-title`, `#pd`, `.pd-media[data-c]`, `#gallery[data-show]`, `[data-thumb]`, `.buy`, `.badge-sale`, `.buy-name`, `.ulink`, `.swatch`, `.opt`, `input[name=config][data-price][data-label]`, `input[name=addon]`, `#pd-total`, `#pd-add`, `.perks`, `.folder-tabs[data-tabs]`, `[role=tabpanel]`, `.specs` | Colors recolor the drawings through `data-c`; options and accessories update the total; the folder tabs hold overview, specs and plans. |
| Plans | `.bluebar`, `.promo`, `.tabs-line[data-seg="aud"]`, `.toggle-box[data-seg="billing"]`, `#plans-grid`, `.plan-grid[data-aud]`, `.plan`, `.plan-name`, `.plan-price`, `.amount[data-yearly][data-monthly]`, `.was[data-yearly][data-monthly]`, `.apps-row[data-apps]`, `.incl`, `.dots`, `.plan-cta`, `[data-plan-buy][data-py][data-pm]`, `#benefits`, `#home-compare`, `#compare`, `.compare`, `.yes`, `.dash` | `?for=business` opens the business plans. Every price and struck price carries both periods; buy buttons carry both prices. The benefits grid is drawn from `APPS`. |
| FAQ | `.qa-tools`, `[data-expand="all"|"none"][aria-controls]`, `.qa-list`, `details.qa`, `.qa-body` | The script adds the plus square to every summary. Expand all and Collapse all act on the list named in `aria-controls`. |
| Help center | `form.ask[data-ask="live"]`, `#help-q`, `.prod-tiles`, `.prod-tile[data-topic-btn][aria-pressed]`, `#articles`, `.qa[data-topic][data-k]`, `#help-count`, `#help-empty`, `.feedback`, `[data-helpful]`, `.fb-q`, `.fb-thanks` | Search matches the question, the answer and the `data-k` keywords, ignoring small words. `?q=` and `?topic=` prefill it. |
| Docs | `.docs-bar`, `.docs-nav`, `.docs`, `.toc`, `.toc-box`, `#toc-q`, `#toc`, `#toc-empty`, `.crumbs-chev`, `.doc`, `.doc-h`, `.doc-meta`, `.doc-cards`, `.doc-card`, `.doc-label`, `.steps`, `.note`, `.code`, `.link-list`, `.doc-rail` | Every heading in the article has an ID that the contents, the cards and the rail link to. The filter hides titles that do not match. |
| Careers | `.careers-hero`, `.careers-grid`, `form.job-search[data-jobs]`, `#job-q`, `#job-loc`, `.careers-art`, `#jobs`, `li[data-loc][data-k]`, `.job-t`, `.job-m`, `#job-count`, `#jobs-empty`, `.cards4` | Keyword and location filter the roles live; Find jobs runs the filter and scrolls to the list. |
| Cart | `#cart-full`, `#lines`, `.line`, `.qty`, `[data-step]`, `[data-remove]`, `.summary`, `#sum-total`, `[data-form="checkout"]`, `[data-success="checkout"]`, `#cart-empty` | Lines live in the store (`START_CART` seeds the sample). Checkout validates, shows the order panel and empties the cart. |
| About | `.about-hero`, `.about-art`, `.overlay-box`, `.values`, `.value`, `.people`, `.person`, `.initials`, `#join`, `.link-row` | Art panel with the text box over it, three values, leadership with initials, a call to action, a row of links. |
| Contact and sign in | `.contact-grid`, `.channels`, `.channel`, `.form-card`, `[data-form="contact"]`, `.auth`, `[data-form="signin"]`, `[data-success]` | `?topic=` preselects the topic. |
| Footer | `.site-footer`, `.footer-grid`, `.footer-bottom`, `.region`, `.privacy-choices` | Six link columns (also used by the All menu and the phone menu), region select, privacy choices, legal links, copyright. |
| 404 | `data-view="404"`, `.notfound` | A short line, an H1, two buttons. |

## Routing and state

- Links that start with `#/` change the view; `?key=value` after the view name is passed to it (`#/products?cat=accessories`, `#/plans?for=business`, `#/support?q=reset+password`).
- Plain `#id` links (for example `#privacy` or `#d-add` in the footer) open the view that contains the section, then scroll to it. `#/plans?for=business#compare` opens a view and then scrolls.
- The `titles` map in the script sets the document title per view, and `SUB_OF` names the header section of each view; update both when you add or rename views. For a second product overview, copy the `leaf` view, rename `data-view`, the IDs, and add it to `titles`.
- The cart and the theme are kept with the `store` wrapper (local storage when allowed, memory inside a sandbox).
- In a framework project, replace the router with real routes, keep the same URLs where possible, and move `CATALOG`, `APPS`, plans, articles, docs and roles into typed data.
