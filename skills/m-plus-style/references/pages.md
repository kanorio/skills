# Pages and sections

Every view in `assets/template.html` is a `<div data-view="name">`, reached by `#/name` links. The router writes the view name to `<html data-page="…">`, which picks the view's stripe trio. In a framework project each view becomes a real route and sets the same attribute (or class) on the root.

## Recipes by kind of site

Pick the closest recipe. Keep the order; drop rows the brief cannot fill. This style suits places and programmes: anything with dates, a schedule and a reason to visit.

| Site | Views | Home sections, in order |
|---|---|---|
| Museum, gallery or arts center (the template) | home, exhibitions, whats-on, exhibition, magazine, article, visit, tickets, membership, join, about, faq, contact, privacy, terms, 404 | hero, exhibitions (three cards), events (three rows), magazine carousel, collection scatter, membership perks |
| Festival or design week | home, whats-on (as programme by day), exhibitions (as venues), exhibition (as venue or event), tickets, visit, faq, contact, privacy, 404 | hero with the dates as plates, events rows, exhibitions as venues, magazine as news |
| Cinema or performance venue | home, whats-on (as listings by day), exhibition (as film or show), tickets, membership, visit, faq, contact, 404 | hero, events rows for this week, exhibitions as seasons, membership perks |
| Studio, school or publisher with a public programme | home, exhibitions (as projects), whats-on (as courses or launches), exhibition (as project), magazine, article, about, contact, 404 | hero, exhibitions as projects, events rows, magazine carousel |
| Single exhibition or campaign site | home, exhibition, tickets, visit, faq, contact, 404 | hero with one oval to tickets, events rows, perks, the reading surface as the story |

## Palettes per view

Each view gets its own trio from the nine palette colors (`:root[data-page="…"]` in the CSS). Keep the trios different from page to page, and keep the home trio as the default, because it is what shows before the script runs.

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Stripe grid | `.tri`, `.span-2`, `.span-3`, `.col-2.span-2`, `.rule` | Three equal columns that match the stripes. Direct children get the gutter. Under 760px one column, and each cell takes its stripe's color (`--cell-bg`). |
| Header | `.site-header`, `.brand`, `.header-actions`, `.pill`, `.pill.fill`, `#theme-toggle`, `#menu-open` | Absolute over the page. Wordmark left; outlined pill, white "Tickets" pill, round theme button, three-line menu icon right. No text links. |
| Back link | `.oval.mini.crumb` | Inside a detail view, next to the wordmark: the parent section. Hidden under 560px. |
| Menu | `#menu` (`<dialog class="menu">`), `.menu-panel`, `.menu-mid`, `.menu-tools`, `[data-theme-switch]`, `.menu-right`, `.menu-links`, `[data-menu-search]` | Near-black panel over the right two stripes (full screen under 900px). Link rows on the right with a search field that narrows them (Enter opens the first match); language links (placeholders: point each to its translated page or delete them) and a colors button, a picture, an oval and ticks in the middle. Click outside, Escape, the close button or any link closes it. |
| Hero (home) | `.hero`, `.hero-img`, `.logotype.draw`, `.hero-body`, `.hero-side`, `.dps`, `.cta-cells` | Full-bleed dark photograph with a shade, the outlined wordmark across it, H1 and a sub in two stripes, status plates and an oval in the third, three color cells along the bottom. |
| Giant section head (home) | `.giant-head`, `.display`, `.sub` | One word or a short name, centered across the stripes, with a one-line sub. Home only. |
| Page head (every other view) | `.page-head`, `.page-title`, `.page-sub`, `.lede`, `.chips` | Title plates at the top left (128px on the third stripe's color, sub on the second's), then a 48px lede in the right two stripes, optionally with pills. |
| Exhibition cards | `.cards`, `.xcard`, `.media`, `.tag`, `.dps`, `.dp.p1/.p2/.p3`, `.xcard-body` | Home: three, one per stripe, centered 48px titles. Listings: `.group` (label left) plus `.grid2` (a `.wide` card across both stripes, then two per row, left-aligned 24px titles). The whole card is the link. |
| Event rows (home) | `.rows`, `.erow`, `.when`, `.media`, `.what` | When (48px, two lines), picture, what (48px title and a sub). Links to the detail view. |
| Featured events (what's on head) | `.feature-carousel`, `.track`, `.step-box[data-step]` | Two to four featured events, one per screen, in the right two stripes; a block of the third stripe's color with two arrows sits at the picture's lower right. |
| Agenda (what's on) | `.agenda`, `.filters`, `.frow`, `.pill[data-filter]`, `[data-free-only]`, `[data-filterable]`, `.day[data-day]`, `.day-label`, `.srows`, `.srow[data-kind][data-free]`, `[data-empty]` | Filters in the left stripe; days with a 48px label and compact rows (picture, 24px title, time, kind, arrow) on the right. `?type=` preselects a kind; empty days hide; an empty message when nothing matches. |
| Detail (exhibition or event) | `.dhero`, `.dtitle`, `.dsub`, `.detail`, `.detail-side`, `.ddates`, `.facts`, `.paper.read`, `.read-lede`, `.strip`, `.links-list`, `.minis` | Picture header below the header row with title plates; dates, facts and an oval in the left stripe; the reading surface on the right with a picture strip, a quote, further reading, related events and supporters. |
| Magazine | `.mag-top`, `.feature`, `.feature-text`, `.mag-list`, `.group` + `.grid2` | A feature across two stripes with the title over a dark fade, three short items in the third, then labelled groups of cards. |
| Article | `.ahead`, `.ahead-text`, `.paper.read.reading` | A deep band with meta, the title and the picture, then the reading column on white, then "More stories". |
| Three picture columns | `.cols3`, `.prices`, `.hours`, `.ways`, `.acc` | Visit, tickets and about: a picture across each stripe's top, a 48px title, a sub, a list with 2px rules, an oval and plus rows. |
| Booking (tickets) | `#book`, `.steps`, `[data-form="booking"]`, `#t-type` | Steps in the left stripe, the form in the right two. `?type=` preselects the ticket and `?at=book` scrolls to it. |
| Membership | `.perks`, `.perk`, `.perk-title`, `.bullets`, `.plans`, `.plan`, `.notes` | Photograph perks with color title plates; benefits as a dotted list in the left stripe; outlined plan boxes with arrows to `#/join?tier=`; three short notes. |
| Join (sign-up) | `.steps`, `[data-form="signup"]`, `#j-tier` | Steps left, form right. `?tier=` preselects the plan. |
| Questions | `.topics`, `.qa`, `.acc` | Topic links in the left stripe; groups of plus rows with a 48px group title on the right. |
| Contact | `.notes`, `[data-form="contact"]`, `#c-topic` | Three ways to reach the team, then the form. `?topic=` preselects the topic. |
| About | `.wide-pic`, `.story`, `.cols3`, `.people`, `.initials`, `.notes` | A wide picture, the story on two stripes, three picture columns, people as rows with initials, careers, press and hire. |
| Collection scatter (home) | `.scatter`, `.scatter-mid` | Small square pictures placed by `--x`, `--y`, `--w` around a centered display title, one line and an oval. Keep every `--x + --w` under 100%. |
| Carousel | `[data-carousel]`, `.track`, `.step[data-step]` | Three cards per screen on desktop (one on phones), each card on its stripe color; the arrows move one card; the track also scrolls by touch. |
| Footer | `.site-footer`, `.letter`, `#letter-open`, `#more-rows`, `.bigrow`, `.footer-end`, `.names`, `.legal-line` | The newsletter row, the big link rows for the current view (the `moreRows` map in the script; the home rows are in the markup for no-JS), supporters, the legal line. |
| Newsletter dialog | `#letter` (`<dialog class="letter-dialog">`), `[data-form="newsletter"]` | The one white panel: title and ticks left, form right, success state. |
| Legal | `.legal`, `.paper.read` | Page head, the updated date in the left stripe, the text on the reading surface. |
| 404 | `data-view="404"`, `.notfound` | The outlined wordmark, one H1, one sentence, two ovals. |

## Routing and state

- Links that start with `#/` change the view; `?key=value` after the view name is passed to it (`#/join?tier=patron`, `#/whats-on?type=talk`, `#/tickets?type=film&at=book`).
- Plain `#id` links scroll inside the page.
- The `titles` map in the script sets the document title per view, and `moreRows` sets the big link rows; update both when you add or rename views.
- The detail and article views stand for every exhibition, event and story in the sample. In a real build, make one page per item from data and point each card and row at its own page.
- In a framework project, replace the router with real routes and keep the same URLs where possible.
