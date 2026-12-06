# Pages

The template is one HTML file with sixteen views behind a small hash router (`#/`, `#/whats-on`, `#/exhibition?id=…`). Every view is a `<section data-view="…">` with one H1. Header, menu, footer, home and 404 always ship; delete the other views you do not need, together with their links in the bar, menu, footer and rows.

## Recipes by kind of site

| Site | Views, in order of importance |
|---|---|
| Museum or art centre | home, whats-on, exhibition, event, visit, tickets, collection, work, join, faq, about, contact, legal |
| Gallery or project space | home, whats-on (exhibitions only), exhibition, visit, stories, about, contact, legal |
| Festival, biennial or architecture week | home, whats-on (the programme), event, visit (venues and passes), tickets, stories, faq, legal |
| Library, archive or design collection | home, collection, work, stories, story, visit, about, contact, legal |
| Publisher, school or cultural magazine | home, stories, story, whats-on (talks), join, about, contact, legal |

Change the vocabulary, not the components: exhibitions become shows, venues, issues or courses; the collection becomes the archive or the catalogue; members become friends, subscribers or patrons.

## Views and their anatomy

- **home** `#/`: `.mast` (H1 `.wordmark`, `.sticker`, `.tagline`) → `.rows` (104px). Typical order: what's on, two to four current exhibitions, a news item, one or two "Tip:" rows, a badge row for a tour, an upcoming item with its year as a tag, the collection with thumbnails and hollow type, learning with shapes, families, newsletter. Eight to fourteen rows.
- **whats-on** `#/whats-on`: breadcrumbs → H1 → `.tabs` (`?tab=archive`) → panel `now`: label + `.rows.l` of current exhibitions (title, picture, subtitle, arrow, two-line dates) → `#events` heading → `.filters` (date switch, type, audience, member events; URL keys `day`, `type`, `for`, `members`) → `#ev-list` rows with a two-line date caption first, each with `data-type`, `data-for`, `data-date` (ISO) or `data-days` (weekday numbers, 0 is Sunday), optional `data-members="1"` → `#ev-empty` → upcoming rows. Panel `archive`: past rows.
- **exhibition** `#/exhibition?id=`: breadcrumbs → `.hero` picture (edge to edge) → head (H1 name, `.sub` title, `.meta`, `.lead`, `.acts` with the outline Book ticket and member link) → `.band.split` → `[data-x="about"]` section (featured only) → `.slides` → title bar `.band` → practical `.acc` → `[data-x="featured"]` "Everything about" block with `.cols` → `.tip` band → events rows → credits. Filled from `EXHIBITIONS`; `featured: true` shows the about section and the card columns.
- **event** `#/event?id=`: head (H1, `.meta`, `.lead`) → `.kv` (price, location, time, booking) → `.sun` band with the exhibition's picture and text → "Now on view" row. Filled from `EVENTS`.
- **visit** `#/visit`: H1 + `.sub` → `.tabs` used as an in-page index (`?at=hours`) → building picture (edge to edge) → lead → `#hours` and `#prices` `.kv` → `.slides` → `#route` / `#access` two columns → `#cafe` → "Related" `.rows.l` → credits.
- **tickets** `#/tickets` (`?entry=combo` preselects the timed ticket): a small H1 "Tickets" + dash list → `form#tix` with `.steps` and three fieldsets: entry options and ticket steppers with a running total, date and time chips (time only for the timed ticket), name and email → success box. The bar hides its links on this view.
- **collection** `#/collection` (`?q=`, `?cat=`, `?on=1`, `?focus=search`): H1 + lead → `.filters` (search, highlights, on view, kind) → count → `#works` `.rows.l` (tag "On view", thumbnail, title, arrow, "Surname, First name", caption kind and year; `data-cat`, `data-on`, `data-hl`) → `#works-empty`.
- **work** `#/work?id=`: H1 title + `.sub` maker → `.work` (`.facts` left, framed picture right) → `.ruled` question box → "More work by this maker" rows. Filled from `WORKS`.
- **stories** `#/stories`: H1 + lead → chips (`data-kind`) → `#st-list` `.rows.l` with a kind tag → `.sea` box `#newsletter` with the newsletter form.
- **story** `#/story?id=`: H1 + `.sub` + `.meta` + `.lead` → `.two` (prose and credits left, picture right). Filled from `STORIES`.
- **join** `#/join` (`?tier=`, `?gift=1`, `?at=join-form`): H1 + `.sub` + lead → `.rows.l` of tiers with price captions → `.kv` benefits → `.sunbox` gift → `#join-form` → success.
- **about** `#/about`: H1 + lead → `.rows.l` to sections → `#history` / `#building` → `#jobs` `.kv` → `#colophon`.
- **contact** `#/contact` (`?tab=message`, `?tab=press`): H1 → `.tabs` → panels `info` (`.facts` in two columns), `message` (form), `press`.
- **faq** `#/faq`: H1 → `.faq-group` (`.h3` + `.acc.wide`) ×3 → related rows.
- **legal** `#/legal` and **404**: H1, two prose columns or a few rows home.

## IDs and hooks

`#theme-toggle`, `#menu`, `#menu-close`, `#main`, `#newsletter` (the blue box on Read and watch; the footer and the home row link to `#/stories?at=newsletter`), `#events`, `#ev-list`, `#f-prev`, `#f-day`, `#f-next`, `#f-type`, `#f-for`, `#f-members`, `#q`, `#c-hl`, `#c-on`, `#c-cat`, `#works`, `#st-chips`, `#st-list`, `#tix`, `#t-total`, `#t-times`, `#join-form`, `#m-tier`, `#m-gift`. Detail views fill elements marked `data-x="…"`; panels and tabs pair `data-panel` with `data-tab`. Forms carry `data-form` and a sibling `[data-success]`.

## Routing

`parse()` reads `#/<view>?<query>`; `show()` activates the view, runs its renderer, applies `?tab=`, filters, `?at=` (scroll to an ID) and `?focus=search`, sets the title and `aria-current`. A detail route with an unknown `id` shows the 404 view. Links that start with `#/` go through the router; other `#id` links scroll. Inside a sandboxed frame the router keeps state without touching the URL.
