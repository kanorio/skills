# Pages and sections

Every view in `assets/template.html` is a `<div data-view="name">`, reached by `#/name` links with optional parameters (`#/technology?app=power`, `#/platform?id=tp-130`, `#/services?tab=design`, `#/fabs?region=arvenne`, `#/news?type=events`, `#/article?id=fab7`, `#/careers?role=bonding&at=apply`, `#/contact?topic=media&platform=tg-650&at=message`, any view with `?at=<section id>`). Every view opens correctly from a direct link. In a framework project each view becomes a real route, and each platform, article and role gets its own page.

## Which page head

| Head | Views in the template | Use it for |
|---|---|---|
| Render banner, crumbs laid over it (`header.banner > img + nav.crumbs + .wrap`) | technology, services, sustainability, investors, careers, about | section landing pages |
| Grey crumb strip over a plain title band (`nav.crumbs` + `header.titlebar`) | platform, fabs, news, article (the band names the section; the red H1 sits below), contact, legal | lists, detail pages, articles, directories, forms, legal |

Home has neither (the render carousel), and 404 is a full render.

## Recipes by kind of site

Pick the closest recipe. Keep the order; drop rows the brief cannot fill.

| Site | Views | Home sections, in order |
|---|---|---|
| Specialty manufacturer or foundry (the template) | home, technology, platform, services, fabs, sustainability, investors, news, article, careers, about, contact, legal, 404 | render carousel, news band, intro with stats, careers render band, highlights carousel, zigzag of product families |
| Industrial or engineering company (machines, materials, energy equipment) | home, technology (as products), platform (as a product page), services, fabs (as plants or service centres), sustainability, news, article, careers, about, contact, legal, 404 | render carousel, news band, intro with stats, careers band, highlights, product families zigzag |
| Corporate site of a listed group | home, about, sustainability, investors, news, article, careers, contact, legal, 404 | render carousel, news band, intro with stats, highlights, businesses zigzag |
| B2B technology or deep-tech company | home, technology (as products or platforms), platform, services, news, article, careers, about, contact, legal, 404 | render carousel, news band, intro, highlights, platforms zigzag |
| Research institute or lab | home, technology (as research areas), platform (as a programme), news, article, careers, about, contact, legal, 404 | render carousel, news band (news, seminars, publications), intro with stats, highlights, research areas zigzag |

The related band, the portal band and the footer follow every view.

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Header | `.hd`, `.hd-in`, `.brand` with `.mark`, `.nav`, `.util` (`#search-open`, `#theme-toggle`), `#menu-open`, `#menu` (`<dialog class="drawer">`, links copied from `.nav`), `#search` (`<dialog class="sbox">`) | Up to eight links; under 1240px they move into the drawer. Never wrap. |
| Share rail | `aside.rail` with `[data-copy]`, `[data-mail]`, `[data-print]` (hidden inside a frame), `[data-top]` | Fixed to the right edge near the bottom. Generic line icons only. |
| Render carousel | `.hero[data-carousel][data-auto]`, `.track`, `.slide` with `img` and `.hero-copy`, `.hl` with `.kick` or `.sub`, `.btn.btn-w`, `[data-dots]` | Three to six slides. The first headline is the page's H1. |
| News band | `.band`, `.nb` with three `section`s | Two items per column; dates in parentheses. |
| Intro with stats | `.intro`, `.h2`, `.lead`, `.more`, `dl.stats` | Three or four real figures, or drop the stats. |
| Render band | `section.rband` (`.right` puts the copy on the right) with `img`, `.wrap`, `h2`, `p`, `.btn-w`; `.duo-panels` with `.rpanel` and `.rpanel.dark` | Careers, sustainability, an earnings call with resource panels. |
| Highlights carousel | `.cards[data-carousel]`, `.track`, `article.card.slide`, `.edge[data-next]`, `[data-dots]` | On white. Three per view on desktop. |
| Zigzag | `.zz-row` with `img` and `.zz-text` | Two to four rows. |
| Render banner | `header.banner` with `img`, `nav.crumbs`, `.wrap > h1 + p` | The crumbs sit on a translucent dark strip over the render. |
| Title band | `nav.crumbs`, `header.titlebar > .wrap > h1` (or `p.tb` when the H1 follows below) | Mid-grey crumbs, `#f2f2f2` band, black regular H1. |
| Generations curve | `figure.roadmap[data-roadmap] > .rm-plot > ol > li[data-x][data-y]` with an optional `img`; `li.dot` for small dots, `li.plan` for a dashed ring | Five to ten points; the list stays for screen readers and shows as round thumbnails without JavaScript. |
| Node cards | `ul.nodes#platforms > li.node[data-id][data-v]` with `img.round` and `h3 > a[data-node]`, plus `li.node-panel#node-panel` | The single source for platform names, renders and applications. The panel moves under the clicked card's row. |
| Filter toolbar | `.chips[data-filter=<name>]` with `button[data-v]`, `[data-count]`, `[data-empty]`, `[data-reset]` | Platforms, fabs and reports. |
| Platform page | `[data-p=name|img|line|about|feats|apps|specs|ask|docs|others]`, `.pf-head`, `.split`, `aside.spec` | Filled from the card and `PLATFORMS`. |
| Tabs | `.tabs[role=tablist]`, `button[role=tab]#tab-<key>`, `.panel#pn-<key>` | `?tab=<key>` opens one. |
| Overlay tiles | `ul.overlays > li` (`li.wide` spans both columns) with `a > img + span > b, em, .more` | Two, three or four tiles. |
| Steps, FAQ | `ol.steps`, `.acc > details` | Four stages; four to eight questions. |
| Site directory | `#fabs > section.dir-group > h2 + ul.dir > li.site[data-v]` with `img.round`, `h3`, `p`, `.btn-sm` | Groups with no visible site hide while filtering. Point "View map" at the real map link. |
| Goals | `ul.goals > li` with `.picto`, `.meter > i[style="--v:.62"]` | Real figures only. |
| Investors | `.clamp#…` with `.clamp-btn[data-clamp]`, `nav.rings`, `.duo`, `#revenue` chart, `#results` table, `#reports` documents, `section.rband` with panels, `#calendar` | Shortcut rings jump to the sections. |
| News tiles | `[data-news-type]`, `#n-year`, `#n-q`, `ul.ntiles#news-list`, `[data-n-count]`, `[data-n-empty]`, `[data-n-more]` | Drawn from `POSTS`, nine at a time. |
| Article | `[data-a=kind|title|date|pdf|body]`, `.doc`, `.issued`, `ul.contacts` | Filled from `POSTS` and `BODY`. |
| Careers | `.jobbar` with `select[data-j]`, `#roles-list.rows`, `.why`, `#apply` | Drawn from `ROLES`. |
| About | `.intro`, `ol.timeline`, `#leadership .people`, `section.rband` | |
| Contact | `#offices` with `.hq` and `ul.boxes`, `#message` with `form[data-form=contact]` | `?topic=`, `?platform=` and `?at=message` preselect and scroll. |
| Forms | `form[data-form]`, `.form`, `.fld`, `.in`, `.err`, `.check`, `[data-done]`, `[data-again]` | Every validated field has `aria-describedby` pointing at its `.err`. |
| Related band | `section.related` after `</main>` with `ul.tiles` | Hidden on home and 404 through `:root[data-page]`. |
| Portal band | `section.portals`, `.pt` with three `a` | On every view; three centred icons on phones. |
| Footer | `.ft`, `.ft-cols` of `details.fcol[open]` with `summary` and `ul`, `.ft-bot`, `.legal-links` | Open columns on desktop, folded rows on phones. |
| 404 | `[data-view="404"]`, `.lost` | A render, a red code, an H1 and two outlined pills. |

## Data in the script

- `PLATFORMS`: sub-line, features and specifications per platform id. Names, renders and applications are on the node cards.
- `APPS`: labels for the application values in `data-v`.
- `POSTS` and `KIND`: `[id, type, date, title, summary]`, type `press`, `events` or `blog`. `BODY` holds full text for articles that have it.
- `ROLES`: `[id, title, area, location, type]`.
- `REVENUE`, `MONTHS`, `QUARTERS`, `REPORTS`: investor figures and documents.

Keep ids in step between cards, links, filters and the script. Delete a view together with its nav, footer and search entries (`PAGES`).
