# Pages and sections

Every view in `assets/template.html` is a `<div data-view="name">`, reached by `#/name` links. In a framework project each view becomes a real route.

## Recipes by kind of product

Pick the closest recipe. Keep the order; drop rows the brief cannot fill.

| Product | Views | Home sections, in order |
|---|---|---|
| SaaS for teams (the template) | home, product, pricing, customers, story, changelog, journal, article, about, contact, signup, privacy, terms, 404 | hero with the product window, logo row, statement with three figures, three feature sections, changelog timeline with quote cards, closing call to action |
| Developer API or CLI | home, product, pricing, changelog, journal, article, signup, privacy, terms, 404 | hero with a window showing requests and logs, statement and figures, feature sections (one with a code panel), changelog timeline, call to action |
| AI product | home, product, pricing, customers, story, changelog, contact, signup, privacy, terms, 404 | hero with a window showing input, output and the agent panel, statement, feature sections, quote cards, call to action |
| Waitlist before launch | home, journal, article, signup, privacy, 404 | hero with the email field under the headline and a window labeled as a preview, statement and figures, one feature section |
| Changelog or docs hub for an existing product | changelog, journal, article, contact, 404 | changelog as the first view, journal for longer posts |

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Header | `.site-header`, `.header-inner`, `.brand`, `.nav`, `.header-sep`, `#theme-toggle`, `.quiet-link`, `#menu-open` | Brand left, up to six links right, a short rule, theme toggle, "Log in", one small primary pill. Under 1000px the links move into `#menu`. |
| Menu | `<dialog class="menu" id="menu">`, `.menu-top`, `.menu-label` | Full screen on `--bg`: brand, sign-up pill and close button, then grouped 22px links under small muted labels. |
| Hero | `.hero`, `.display`, `.hero-sub`, `.news` | Left-aligned two-line display headline; under it a muted sentence on the left and a "New" announcement link on the right. |
| Product window | `.wide`, `.stage`, `.window`, `.app`, `.app-side`, `.app-main`, `.issue`, `.activity`, `.comment`, `.agent-pop` | The product's real screen in HTML on the lit floor. The window has `role="img"` and a description; the inner markup is `aria-hidden`. On phones the window keeps its desktop width and the stage crops it. |
| Logo row | `.logos-band`, `.logos`, `.label` | Five to seven customer names set as type in varied treatments, then a small monospace caption. Only names the user confirms. |
| Statement and figures | `.statement`, `.figs`, `.fig`, `.fig-art` | A two-tone H2, then three columns split by hairlines, each with `FIG 0.x`, a line drawing from the sprite and a two-line caption. Horizontal scroller on phones. |
| Feature section | `.section.rule-top`, `.feature-head`, `.lead`, `.more`, `.vg`, `.feature-foot` | Title left in two lines, lead and "Learn more" right; an interface vignette; a footer row of feature links with plus icons. |
| Vignettes | `.vg-triage` (`.board`, `.tcard`, `.thread`), `.vg-agents` (`.mini`), `.vg-report` (`.gantt`, `.chart-panel`) | Built from the product's objects. Boards and rows fade at the edges with masks. |
| Changelog timeline | `.timeline`, `.tl-dot.now` | Four latest releases on a hairline: dot, title, two-line summary, monospace date. Vertical on phones. |
| Quote cards | `.quotes`, `.quote.tint-lilac`, `.tint-lime`, `.tint-paper`, `.water`, `.quotes-foot` | Two cards, wide and narrow; dark 24px quote, initials ring, name and role split by a rule. A line with one real number and a link below. |
| Closing call to action | `.cta`, `.h-cta` | Centered 72px two-line headline and two pills. |
| Feature page hero | `.p-hero`, `.p-hero-bg`, `.eyebrow`, `.hero-title` | A dim, tilted timeline or board drawn in SVG behind; plain eyebrow and a 72px title at the bottom left; a hairline below. |
| Lit panel and cells | `.panel-lit`, `.qtable`, `.cells`, `.cell`, `.tag-list`, `.more-grid` | A framed window lit from the top, then a 2×2 grid of cells, a row of monospace tags with sentences, and four links to other features. |
| Pricing | `.plans`, `.plan`, `.plan-name`, `.price`, `.switch[data-billing-switch]`, `[data-monthly]`, `[data-yearly]`, `.checks`, `[data-cta]`, `.trusted`, `.compare` | Columns split by hairlines. `?plan=` sets which plan gets the primary pill. A switch in any paid plan changes every price. The table has group rows and vertical hairlines. |
| Customers | `.tabs[data-filter-tabs]`, `.grid3[data-filter-list]`, `.thumb.photo`, `.card-link`, `.thumb`, `.wordmark`, `.stats`, `.cust-list`, `.cust-row` | Text tabs filter by `data-tags`; tiles with the customer name as type; stats split by hairlines; a list of all customers. |
| Story and article | `.art-head`, `.crumbs`, `.art-h1`, `.story-hero` or `.art.art-hero`, `.byline`, `.prose`, `.prose-lead`, `.facts`, `.pull`, `.snippet`, `.prevnext` | Centered breadcrumb and title, a 976px image or art plate, then the 624px column. |
| Changelog | `.head-tools`, `.search[data-search]`, `.log`, `.entry`, `.entry-date`, `.entry-title`, `.disclose` | Tabs and search pill; entries with a sticky date and dot beside a vertical hairline; search filters by `data-text`. |
| Journal | `.grid3` (two groups), `.journal-log` with the `.timeline`, `.thumb.art`, `.meta`, `.archive`, `.extra`, `[data-load-more]` | Filter tabs and search, cards with art plates, an archive list that reveals more rows. |
| About | `.about-head`, `.art-about`, `.principles`, `.team`, `.person`, `.roles`, `.role` | Display headline, a wide art plate, two-column statement, numbered principles, team with initials, open roles by group. |
| Contact | `.contact-grid`, `.checks.lg`, `.form-title`, `[data-form="contact"]`, `.form-actions` | Two columns split by a hairline; reasons with check circles; the form without a card. `?topic=` preselects the topic. |
| Sign up | `.auth`, `.auth-back`, `.auth-box`, `[data-open-form]`, `.auth-form`, `[data-form="signup"]`, `.btn-brand`, `body.is-bare` | No site header or footer, only a back link. Centered column: mark, title, fields, an indigo pill, an SSO pill, the terms line. `?plan=` preselects the plan. |
| Footer | `.site-footer`, `.theme-seg` with `[data-set-theme]`, `.footer-grid`, `.foot-mark`, `.foot-h`, `.footer-legal` | Mark only, five link columns, legal links and the copyright on the last row. |
| 404 | `data-view="404"`, `.notfound` | Orange monospace "404", short H1, two pills. |

## Routing and state

- Links that start with `#/` change the view; `?key=value` after the view name is passed to it (`#/signup?plan=team`).
- Plain `#id` links scroll inside the current view, or go to the home view first when the ID lives there.
- The `titles` map in the script sets the document title per view; update it when you add or rename views.
- In a framework project, replace the router with real routes and keep the same URLs where possible.
