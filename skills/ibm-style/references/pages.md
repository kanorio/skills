# Pages and sections

Every view in `assets/template.html` is a `<div data-view="name">`, reached by `#/name` links with optional parameters (`#/services?tab=predict`, `#/work?ind=metals`, `#/insights?topic=data`, `#/contact?topic=pilot`). In a framework project each view becomes a real route and each case study, note and role gets its own page.

## Recipes by kind of site

Pick the closest recipe. Keep the order; drop rows the brief cannot fill.

| Site | Views | Home sections, in order |
|---|---|---|
| Consultancy or engineering services (the template) | home, services, pricing, industries, work, case, insights, article, about, careers, events, contact, legal, 404 | three-column hero, four short cards, feature result with a link list, service cards, upcoming band, client cards with figures, steps, field note cards |
| B2B software or platform | home, services (one product page with features and resources), pricing, work (customer stories), case, insights (blog), article, about, careers, contact, legal, 404 | hero with a product picture, short cards, feature story, product cards, webinars band, customer cards, notes |
| Manufacturer or industrial supplier | home, services (product families in the feature accordion), industries, work (applications), case, about, careers, contact, legal, 404 | hero with Latest news (trade fairs), short cards, feature application, product family cards, client cards, downloads as field notes |
| Research institute or nonprofit | home, services (programmes), work (projects), case, insights (publications), article, events, about, contact, legal, 404 | hero, short cards, feature project, programme cards, events band, publications |
| Professional practice (law, accounting, architecture) | home, services (practice areas), about (people first), insights, article, contact, legal, 404 | hero, practice cards, people row, notes |
| Event or conference by an organisation | home, events, about, contact, legal, 404 | hero with the date in the lead, short cards for sessions, speakers as people, registration, Stay connected |

## Page skeletons

| View | Skeleton |
|---|---|
| Offering (services) | section bar, light hero with a product picture, OVERVIEW (H2 and a 2×2 pictogram grid), FEATURES (split head, feature accordion and a sticky picture), CASE STUDIES (client cards), PRICING (split head and a button), RESOURCES (four cards that page ‹ 1 / 2 ›), next-step band |
| Pricing | section bar, light hero, plans with the compare table and the note, FAQ, next-step band |
| Industry | section bar, light hero, OVERVIEW split head, BUSINESS PRIORITIES rows of blue H3 links with a picture (alternating sides), CASE STUDIES with contained tabs and mono figures, relevant service cards, next-step band |
| Catalog (work) | breadcrumb, H1 and lead with blue stripes on the right, filters, search, count and sort, card grid, pager, next-step band |
| Case study | dark photo hero, contents on the left and sections with big H2s, stats, a serif quote, "About the client" with a link list, next-step band |
| Field notes hub (insights) | section bar, promo strip, H1, three columns (Latest with square pictures, Featured, a blue promo card and topic tags) split by rules, then the catalog as a ruled list with pictures |
| Article | section bar, H1, contents box, text with byline, promo rail, resource cards, next-step band |
| About | dark photo hero, split head, Fast facts in blue, an accordion with a picture, origin story in contained tabs, leadership, office cards, Stay connected with a photo |
| Careers | section bar, pale blue hero with a highlighted phrase, pictogram row, role filters and rows |
| Events | dark photo hero with a white outline button, the catalog (event type and city filters, event cards with tags and Register or Watch), the registration form in a split head |
| Contact | dark photo hero, contents on the left: the form, grey support cards, pictogram contact details, office accordions, then a next-step band with three link columns |

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Masthead | `.hd`, `.hd-in`, `#menu-open`, `.brand`, `.hd-sep`, `.nav`, `#mm-btn`, `#theme-toggle`, `#menu` (`<dialog class="sheet">` with `#sheet-main`, `[data-sub]`, `#sub-*`, `[data-back]`) | Brand, a rule, up to six menu items (one may open the mega menu), three icon buttons. Collapses under 1056px into the menu panel, where rows with a chevron open a sub-panel with a Back row; never wraps. |
| Mega menu | `#mm.mm`, `.mm-side[role=tablist]`, `.mm-main[role=tabpanel]`, `.mm-cols`, `#scrim` | Two to four categories, three columns of links each; Escape, the scrim and any link close it. |
| Section bar | `nav.l1`, `.l1-links`, `.l1-t`, `.l1-cta` | Section name, up to five links, one flush action. The current link gets `aria-current`. |
| Promo strip | `a.promo`, `.promo-in` | One per view at most, under the section bar. |
| Home hero | `.hero`, `.hero-text`, `.display`, `.hero-art`, `.hero-side`, `.ll.stack`, `.enter` with `--i` | Blue H1, lead, two buttons; an illustration; three Latest news links. |
| Light hero | `.lh`, `.lh-in`, `.lh-text`, `.lh-art` | Breadcrumb and H1 at the top, lead and buttons at the bottom, a picture on the right. |
| Photo hero | `.ph` with an `<img>` and `.ph-in` | Breadcrumb and H1 at the top, lead and buttons at the bottom; white text in both themes. |
| Kicker | `.kicker` | Above the H2 of a section on offering, pricing and industry pages. |
| Split head | `.split` with an `.h2` and a `<div>` holding a `<p>` and a `.link` or button | Opens most sections. |
| Cards | `ul.g.g4.gt` (or `.g3`, `.g2`), `.card`, `.card.grey`, `.card-h` + `.thumb`, `.card-img` + `.media` + `.body`, `.card-w`, `.ct`, `.go`, `.client`, `.fig` | All cards in a row share one height. |
| Tags | `.tags`, `.tag`, `.tag-blue`, `.tag-purple` | Pills; purple only for new or report. |
| Feature | `.feature`, `.feature-main`, `.mosaic.dk`, `.feature-card.card.grey`, `.feature-side`, `.ll` | The grey card overlaps the panel's bottom-right corner; under 672px it drops below. |
| Grey band | `section.band-grey` with `.h5` and `.card-w` cards | Upcoming briefings, webinars. |
| Stats | `dl.stats` (light blue figures, company facts) or `dl.stats.ink` (bold black figures, case study results) | Three or four real figures, or remove. |
| Steps | `ol.g.g4.steps` with `.meta` | Numbered stages with a duration. |
| Feature accordion | `.facc`, `.acc.big`, `details[name]`, `.acc-b`, `.fig`, a sticky `figure` | IDs `f-<key>`; `#/services?tab=<key>` opens one. |
| Contained tabs | `.ctabs[role=tablist]`, `.ctab[role=tab]`, `.cpanel[role=tabpanel]`, `.mono-stats` | IDs paired by `aria-controls`. |
| Card pager | `[data-pages]`, `[data-page]`, `.pg`, `[data-pg]`, `[data-pg-now]`, `[data-pg-all]` | Two or more pages of four cards; never moves on its own. |
| Plans | `.plans`, `.plan`, `.plan.featured`, `.plan-flag`, `.plan-top`, `.price`, `.unit`, `.plan-body`, `.checks`, `details.compare` | Three or four; one featured. |
| FAQ | `#faq .acc` with `<details>` | Full width under its H2. |
| Catalog | `[data-catalog]`, `.filters`, `.fg` (`<details>`), `.cb input[data-group]`, `[data-q]`, `[data-count]`, `[data-sort]`, `[data-list][data-render]`, `[data-empty]`, `[data-reset]`, `.pager` | Any within a group, all across groups; search by title; sort by relevance or name. |
| Ruled list | `.lrows`, `.lrow` | Date and type, blue title with a line and a tag, a picture on the right. |
| Field notes hub | `.ed`, `.ed-col`, `.ed-list`, `.ed-feat`, `.promo-card` | Three columns split by rules. |
| Contents | `.doc`, `.toc`, `.doc-main > section` | The section in view gets `aria-current="true"`. |
| Article | `.art3`, `.toc.tree`, `.byline`, `.prose`, `.rail`, `.promo-card.soft` | Text up to 42rem. |
| Next step | `section.next` with `.h3`, `<p>`, `.btn-row` (or three link columns) | Before Stay connected on most inner views. |
| Careers hero | `.ch`, `.hl` | One highlighted phrase in the H1. |
| Forms | `form[data-form]`, `.form`, `.fld`, `.in`, `.pick`, `.err`, `.check`, `.radios`, `[data-success]`, `[data-again]` | Every validated field has `aria-describedby` pointing at its `.err`. |
| Stay connected | `#stay.stay`, `form[data-form=newsletter]`; `.stay.stay-photo` inside home and about | The field above the footer on every view; home and about show a heading, a photo and a subscription link instead (`:root[data-route]` hides the field there). |
| Footer | `.ft`, `.ft-top`, `.ft-cols`, `details.fgrp`, `.locale`, `.ft-bot` | Large brand, link groups (open headings on wide screens, an accordion under 1056px), region select, legal links. |
| Assistant | `.ask`, `#ask-btn`, `#ask-panel`, `.chip` | Three questions that link to views; nothing is sent. |
| 404 | `[data-view="404"]` | Mono code, H1, two buttons, a 2 by 2 geometric block. |
