# Pages and sections

Every view in `assets/template.html` is a `<div data-view="name">`, reached by `#/name` links. In a framework project each view becomes a real route.

## Recipes by kind of site

Pick the closest recipe. Keep the order; drop rows the brief cannot fill.

| Site | Views | Home sections, in order |
|---|---|---|
| Developer tool or CLI (the template) | home, features, pricing, docs, changelog, blog, post, customers, contact, signup, privacy, terms, 404 | hero with the shaded mark, logo row, two case rows (window left, then window right), recently shipped bento, centered closing with the command pill |
| API product | home, features (as the API overview), docs (as the API reference), pricing (per request), changelog, signup, privacy, terms, 404 | hero, case row with a request and its JSON response in the window, bento of recent endpoints, closing with the first API call in the command pill |
| Infrastructure or data product | home, features, pricing, docs, changelog, customers, contact, privacy, terms, 404 | hero, logo row, case rows with dashboards, bento, closing |
| Open-source library or framework | home, docs, changelog, blog, post, 404 | hero with the install command in the command pill under the buttons, case row with a code sample in the window, bento of recent releases |
| Engineering team or dev studio | home, customers (as projects), blog, post, contact, 404 | hero, case rows of shipped work, customers table as the project list, closing |
| Launch or waitlist | home, signup, privacy, 404 | hero with the email field in place of the buttons, one case row labeled as a preview |

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Header | `.site-header`, `.header-inner`, `.brand`, `.nav`, `.nav-item`, `.nav-trigger`, `.nav-menu`, `#theme-toggle`, `.hdr-demo`, `.hdr-login`, `.hdr-signup`, `.hide-sm`, `#menu-open` | Mark and name; two dropdowns (Products, Resources: a white panel of icon links with one line each, opened by click, closed by Escape, a click outside or a link) and two plain links. On the right the small theme toggle, then "Get a Demo" and "Log In" (secondary) and "Sign Up" (primary), all `.btn-sm`. Under 900px only the mark, the theme toggle and the menu button stay; the links and the Log In and Sign Up buttons move into `#menu` (`<dialog class="sheet">`, full screen). Never let the header wrap; with more links, collapse earlier. |
| Hero | `.hero`, `.display`, `.btn-row`, `.orb`, `.hero-list`, `.enter` | Headline and two `.btn-lg` pills left; the mark in `.orb` center (an SVG with a vertical gradient using `--mk-1`/`--mk-2`); three short lines right. Under 900px it centers: the mark, the headline, the first line in mono, then both pills full width, one above the other. |
| Logo row | `.logos` | Six customer names set as type. Only names the user confirms; otherwise remove the row. |
| Case row | `.case`, `.case.flip`, `.window.fade`, `.claim`, `.flist` | An H2 above; a product window and one customer result with a "Features" list beside it. The window keeps `role="img"` and a description, `aria-hidden` inside. |
| Product window | `.window`, `.window-bar`, `.app`, `.app-side`, `.app-main`, `.app-title`, `.kpis`, `.kpi`, `.table`, `.tr`, `.tr.th`, `.strip[data-strip]`, `.st`, `.dot` | The product's real screen. The sidebar hides under 1100px; under 760px the KPIs go 2 by 2 and the table keeps only the name and status. |
| Bento | `.bento`, `.tile`, `.tile.tall`, `.vig` | Three white cards linking to changelog entries; a slice of interface at the top (`.bars`, `.mini`, `.strip`), title and one line at the bottom. |
| Closing | `.closing.center`, `.cmd`, `[data-copy]` | H2, a primary pill and the command pill with a copy button. |
| End row | `.end-row`, `.h2.sm` | A short question left, two pills right. Ends product and article pages. |
| Product sub-navigation | `.subnav`, `aria-current="true"` | Sticky under the header: the product name and pill links to the page's sections and docs. |
| Product hero | `.prod-hero`, `.code[data-tabs]`, `.chips` | Display headline, lead and pills left; a tabbed code block with format chips right. |
| Figure row | `.figrow`, `.bigfig`, `.label`, `.claim` | One mono figure and the claim it proves. |
| Section head | `.row-head` | H2 left, one short paragraph right. |
| Tour | `[data-tabs]`, `.seg`, `.tour`, `.window` | Pill tabs; each panel pairs an H3 and a sentence with a window. Arrow keys move between tabs. |
| Feature list | `.feats`, `.feat` | Eight items in four columns: a 16px icon, a 14px title, one muted line. No boxes. |
| Stats | `.stats`, `.stat` | Three real figures, each with a bold caption and a muted line, or remove the section. |
| Quote | `.quote`, `.who-co` | The customer name set in spaced capitals, a centered 32px quote, name and role. Only with permission. |
| Page head | `.page-head`, `.h1` or `.display`, `.toolbar` | The headline alone; list pages add a `.toolbar` with filters and search. No eyebrow. |
| Pricing | `.plans`, `.plan[data-plan]`, `.plan-top`, `.badge`, `.amount`, `.per`, `.inc`, `.fine-center`, `.explain`, `.ex-card`, `.ill`, `.compare`, `#cmp-q`, `tbody[data-group]`, `.group`, `#cmp-empty`, `#faq` | Plans joined on white; every list line has an icon. Two explainer cards follow: a "Learn about" link, a small line drawing in the theme grays (`.ill`, the product's own numbers) and a 24px title with a gray line. The comparison table has no frame and no row lines; its sticky head holds the search pill (`#cmp-q` filters rows and hides empty groups) and the plan names large, and each group (`tbody[data-group]`) opens with an icon, a 20px title and a gray description. |
| Docs | `.docs`, `details.doc-side`, `#doc-q`, `.doc-nav [data-k]`, `#doc-empty`, `.prose`, `.crumbs`, `.doc-h1`, `.note`, `.ref`, `.doc-cards`, `.pager`, `#helpful`, `.toc` | The search matches link text and `data-k` keywords. Every heading has an ID used by the sidebar and "On this page". The sidebar is a `<details>` that the script opens on desktop and closes on phones. |
| Changelog | `.filters [data-filter][data-for="log"]`, `[data-count-for]`, `.logs[data-list="log"]`, `.log[data-kind]`, `.authors`, `[data-empty-for]` | A vertical timeline line on the left with each date hung beside it on a short tick; one article per change with an ID, the title, the note and the authors. No rules between entries and no kind badges; the filters are product areas. |
| Blog | `.filters [data-for="posts"]`, `#post-q`, `[data-list="posts"]`, `.post-card.big`, `.post-card[data-kind]` | Three large cards, then text cards. Filters and the search work together. No covers. |
| Post | `.post`, `.crumbs`, `.authors`, `.post-rail`, `[data-copy-link]`, `.prose`, `.figure`, `.pull`, `.code` | Breadcrumb, H1, authors, the rail, prose with H2s, an SVG figure, code and a pull quote. Customer stories use the same view. |
| Customers | `[data-reel]`, `.reel-track`, `.slide`, `[data-photo]`, `.tag`, `.reel-nav`, `.reel-bar`, `.stories`, `.co`, `.wm`, `.caps`, `.go-text`, `.wall` | A reel of large dark story cards: a grayscale photo slot (`[data-photo]`, a drawn placeholder until the user supplies a photo), the mono tag over it and one line at the bottom; arrows and a progress bar under it. Then the story list without row lines, "Read story" in mono capitals, a quote and a wall of names. Names the user confirms only. |
| Contact | `.split`, `.proof`, `[data-form="contact"]`, `[data-success]` | Headline, lead and results left; the form on the page right. `?topic=` preselects the topic. |
| Sign up | `.auth`, `.auth-card`, `#auth-options`, `.alt`, `.btn-outline[data-provider]`, `#auth-extra`, `.auth-more`, `.auth-email`, `[data-form="signup"]`, `.auth-terms`, `.auth-proof`, `.auth-switch` | The header drops to the wordmark, the theme toggle and "Log In"; no footer. A white card centered on the page: a 32px heading, a column of outline provider buttons, "Show other options", then "Continue with Email →" as a blue text link that opens the email form; the terms at the bottom of the card and one customer result under it. `?plan=` preselects the plan; `?mode=login` turns the view into the log-in page. Point each provider button at the real sign-in flow. |
| Footer | `.site-footer`, `.footer-grid`, `.footer-bottom`, `.status`, `.theme-seg [data-theme-set]` | Five link columns, then the mark, the status line (only if a status page exists) and the theme switch. Hidden on sign up and log in. |
| 404 | `data-view="404"`, `.notfound`, `.code404` | A mono line, a display headline, two pills. |

## Routing and state

- Links that start with `#/` change the view; `?key=value` after the view name is passed to it (`#/signup?plan=hobby`).
- Plain `#id` links (for example `#cli` in the footer) open the view that contains the section, then scroll to it.
- The `titles` map in the script sets the document title per view; update it when you add or rename views.
- In a framework project, replace the router with real routes, keep the same URLs where possible, and turn the docs into real pages with the same sidebar.
