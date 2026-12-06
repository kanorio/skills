# Pages and sections

Every view in `assets/template.html` is a `<div data-view="name">`, reached by `#/name` links. In a framework project each view becomes a real route.

## Recipes by kind of site

Pick the closest recipe. Keep the order; drop rows the brief cannot fill.

| Site | Views | Home sections, in order |
|---|---|---|
| Nonprofit or community service (the template) | home, services, service, workshops, stories, story, about, give, book, volunteer, faq, privacy, terms, 404 | home stage, two-column intro, highlights carousel, display statement with the staggered service field, panel with stadium lanes, quote, three event cards, ink band |
| Consultancy or advisory practice | home, services (as practice areas), service (one practice area), stories (as insights), story (as a case study), about, book (as contact), faq, privacy, terms, 404 | home stage, intro, carousel of recent work, statement with four practice areas as tiles, lanes as engagement models, client quote, ink band |
| Small financial service (credit union branch, accountant, insurance broker) | home, services (as products, each lane a product), service (as a product page with stat tiles and icon cards), stories (as guides), story, about, book, faq, privacy, terms, 404 | home stage, intro, carousel of guides, statement with tiles for each product line, lanes for ways to get help, quote, upcoming information sessions, ink band |
| Clinic, studio or local practice | home, services, service, workshops (as classes), about, give (as plans or packages), book, faq, privacy, terms, 404 | home stage, intro, carousel, statement with tiles, lanes, quote, classes, ink band |
| Event or program series | home, workshops (as the schedule), stories, story, about, book (as registration), faq, privacy, 404 | home stage with the next date in the lead, intro, carousel of past sessions, statement, lanes as formats, events, ink band |

## Every page starts the same way

The header floats over the first section, so every view opens with one of three heads, then a panel that rises over it:

| Head | Classes | Use |
|---|---|---|
| Home stage | `.hero-photo.on-dark`, `img`, `.disc`, `.orbit-line`, `.hero-copy` | Home only. Inset photo panel, light disc around the people, orange orbit line, eyebrow, H1, lead, a white pill and a white outline pill. |
| Photo head | `.photo-head.on-dark`, `img`, optional `.orbit-line` (white), `.hero-copy` | Services, service, workshops, about, book, volunteer. A full-bleed photo with room on the left, eyebrow, H1, optional lead and one white pill. |
| Gradient band | `.grad-head.on-dark`, `.grad-head.charcoal`, two `.ring` | Stories and give (ember), FAQ (charcoal): pages without a natural photo. Eyebrow, H1, optional lead. |
| Rising panel | `.stage.flat.lift` (add `.on-surface` when it holds cards) | The first section after any head. |

The article (story), the legal pages and the 404 have no head: they start on the cream canvas below the header.

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Header | `.site-header`, `.bar`, `.brand`, `.mark`, `.nav`, `.head-actions`, `#theme-toggle`, `#menu-btn`, `#menu` | Five links at most, a round search link and the theme button. Under 1080px the links move into `#menu` with the booking button, positioned under the pill inside the header. The current link (or its parent section on detail views) gets `aria-current="page"` and an orange underline. |
| Intro | `.intro-grid` | H2 on the left, a lead on the right. |
| Carousel | `[data-carousel]`, `.rail`, `.slide`, `.slide-labels`, `.pill`, `.pill-title`, `[data-prev]`, `[data-next]`, `.dots` | Three to seven slides. Each slide is one image and one link. Prev and next live in the section head; dots are built by the script. |
| Statement and field | `.sec-head`, `.display`, `.field`, `.ring.r1`, `.ring.r2`, `.tile`, `.port`, `.port.tall`, `.port.left`, `.go` | Display H2 and a lead, then two to six tiles in a staggered two-column field. Mix circle and tall crops; the arrows are white and fill orange on hover. |
| Lanes | `.stage.flat`, `.lanes`, `.lane`, `.lane.rev`, `.lane-body` | A display H2 and one ink pill, then two to four lanes alternating sides. Each lane: stadium photo, H3, one or two lines, an outline pill. |
| Quote | `.quote`, `.port.left`, `blockquote`, `.q`, `.who` | One real quote with the person's name and relation. |
| Events on home | `.grid`, `.card.event`, `.date`, `.event-body` | Three upcoming dates; link to the full schedule. |
| Overlay cards | `.ocards`, `.ocard`, `img`, `.kicker`, `h3 a`, `.btn-white` (decorative `span`) | Two to twelve. The title link covers the whole card; the pill is a `span` with `aria-hidden`. |
| Ink band | `.band`, `.brand-row` | The mark, one H3-size line, a small cream pill. Ends every main view. |
| Bottom section pill | `.subnav.js-only` | Inside the view (services, service): the page name in orange and one "Book" pill. One per view at most. |
| Services | photo head, `.lanes`, `#coaching`, `#business`, `#taxes`, `#housing`, `.checks`, `.steps`, `.ocards` | One lane per service with an eyebrow for duration or season, three checks and pills to `#/service` or `#/book?topic=…`; three ringed steps; three overlay cards to read before visiting. |
| Service (detail) | photo head, `.lane.product`, `.blob`, `.badge-row`, `.pcards`, `.icards`, `.stats`, `.promos`, `.notes` | The offer on a gradient stadium, a ringed badge line, three photo cards, six icon cards, three stat tiles, two promo cards, numbered footnotes, the ink band and the bottom pill. |
| Workshops | photo head, `.tabs`, `button.tab[data-topic]`, `#online-only`, `#ws-count`, `#ws-list`, `#ws-empty` | Topic tabs with an orange underline, an "Online only" chip, a live count and the event grid drawn from `WORKSHOPS`. |
| Stories | gradient band, `.display`, featured `.lane`, `button[data-kind]`, `#post-q`, `#post-list`, `#post-empty` | A display line in the panel, a featured story lane, kind chips, a search field and overlay cards drawn from `POSTS`. |
| Story (article) | `.article-top`, `.article-grid`, `.article-main`, `.stand`, `.prose`, `.pull`, `.figure`, `.callout`, `.share`, `#copy-link` | Eyebrow rail, date and place, H1, standfirst, byline; the text with H2s, a pull quote with an orange rule, an ordered list with orange markers, a figure with a small porthole, callout cards, copy link and a booking pill. |
| About | photo head, `.intro-grid`, `.stats`, `.steps` (as promises), `#team`, `#team-list`, `.ocards` | Origin story as an intro in the panel, three stat tiles, three ringed promises, team drawn from `TEAM` as initials avatars, two news cards, an ink band. |
| Give (pricing) | gradient band, `[data-freq]`, `.tiers`, `.tier[data-monthly][data-once]`, `[data-price]`, `[data-per]`, `[data-choose]`, `.split`, `.legend`, `#pledge`, `[data-form="give"]` | Frequency switch and three tiers (one featured) in the rising panel, where the money goes, a pledge form whose amount follows the chosen tier. |
| Book (contact) | photo head, `.form-wrap.info-first`, `.info`, `.hours`, `.form-box`, `[data-form="book"]`, `#b-topic`, chip radios and checkboxes, `[data-counter]`, `#b-consent` | Contact facts on the left and the form on the right inside the rising panel. `?topic=` preselects the topic. Success echoes the email and the chosen format. |
| Volunteer (careers) | photo head, `.faq-grid`, `.qa details`, `[data-role]`, `#apply`, `[data-form="volunteer"]` | Roles as big questions on hairlines; "Apply for this role" fills the role field and scrolls to the form. |
| FAQ | charcoal band, `.faq-grid`, `#faq-q`, `#faq-list`, `#faq-empty` | Title and search on the left; search filters the details as you type. |
| Legal | `data-view="privacy"`, `data-view="terms"`, `.legal` | Plain H2 sections on a panel. |
| 404 | `data-view="404"`, `.notfound`, `.ring` | Two orbit rings, eyebrow, display "404", lead, home pill. |
| Footer | `.site-footer`, `.crumbs`, `#crumbs`, `.foot-top`, `.foot-cols`, `.foot-bottom`, `.foot-end`, `.locale`, `#locale-note` | Ink in both themes. The breadcrumb is filled by the router. The legal row ends with the language pill; list only languages the site really offers, or drop it for a one-language site. |

## Routing and state

- Links that start with `#/` change the view; `?key=value` after the view name is passed to it (`#/book?topic=housing`).
- Plain `#id` links (the footer's `#team`, the volunteer head's `#apply`) open the view that contains the section, then scroll to it.
- The `titles` map in the script sets the document title per view and the breadcrumb label; `parents` says which section a detail view belongs to (`service` under `services`, `story` under `stories`). Update both when you add or rename views.
- `WORKSHOPS`, `POSTS` and `TEAM` at the top of the script hold the repeated cards; `IMAGES` is read from the markup: each `<img data-img="key">` registers its path and size once, and the post list reuses pictures by key, so a single-file build embeds each picture fewer times. Write every `src` out in full so `scripts/inline.mjs` can embed it.
- In a framework project, replace the router with real routes and keep the same URLs where possible.
