# Pages and sections

Every view in `assets/template.html` is a `<div data-view="name">`, reached by `#/name` links. In a framework project each view becomes a real route.

## Recipes by kind of site

Pick the closest recipe. Keep the order; drop rows the brief cannot fill. This style suits anything people browse by photo and then book or reserve: places to stay, experiences, classes, tours, rentals, venues and local services.

| Site | Views | Home sections, in order |
|---|---|---|
| Guesthouses, cabins or a small rental collection (the template) | home, stays, stay, experiences, experience, service, book, saved, host, journal, post, help, about, privacy, terms, 404 | header band with the search bar, stays rail, experiences rail, host band, ideas tabs |
| A single guesthouse, B&B or small hotel | home, stays (as rooms), stay (as room), book, help, about, privacy, terms, 404 | header band with the search bar (dates and guests only), rooms rail, the listing's highlights and big rating, host band as "Our story", ideas as things to do nearby |
| Tours, classes or experiences | home, experiences (the guide), experience (one per tour or class), book, help, about, privacy, 404 | header band with the search bar (where, date, group size), experiences rail, host band as "Run a class with us" |
| One person's service: a cook, a photographer, a guide, a massage therapist | service (as home), book, help, about, privacy, 404 | the service page itself: offers, qualifications, specialties, the area served |
| Rentals: bikes, boats, gear or spaces | home, stays (as the catalogue), stay (as the item), book, saved, help, privacy, terms, 404 | header band with the search bar (pickup place, dates, quantity), rails per kind |
| Venue or event space hire | home, stays (as spaces), stay (as the space), book (as an enquiry), help, about, 404 | header band with the search bar (date, guests), spaces rail, the big rating, ideas as past events |

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Header | `.site-header`, `.header-bar`, `.logo`, `.tabs`, `.mini-search`, `.m-search`, `#theme-toggle`, `.saved-link`, `.menu-btn`, `.host-cta`, `#menu` | Logo, at most three tabs with raised icons, the compact search pill (`.is-compact`, always on inner pages), round soft buttons. `body[data-page="host"]` and `"book"` strip it to the logo and one action. The menu is a `<dialog>`: a dropdown on desktop, a sheet on phones. |
| Phone bars | `.tabbar`, `.m-topbar`, `.float-book`, `.float-book.is-bar` | Bottom tab bar on browsing pages; detail pages swap the header for the top bar and float a booking card (experience, service) or pin a booking bar (stay). Full-page screenshots hide them; the first screen shows them. |
| Header band and search bar | `.band`, `.hero`, `.search`, `.seg`, `.seg-where`, `#s-where`, `[data-panel]`, `.panel`, `#p-where`, `#p-when`, `#p-who`, `.dest`, `.orb`, `[data-search-go]` | Home has no visible headline: the search bar is the headline and the H1 is visually hidden (`.sr`). The orb goes to the list with `?where=` and `?guests=`. On phones the bar opens from "Start your search". |
| Calendar | `[data-calendar]`, `[data-booked]`, `.cal`, `.day`, `.cell.start`, `.cell.mid`, `.cell.end` | Rendered by the script from the shared trip state. Add `data-booked` to strike out taken nights. |
| Guest steppers | `[data-guests-ui]`, `.stepper[data-guest]`, `[data-max-guests]` | Rendered by the script. `data-guests-ui="2"` drops the pets row; `data-max-guests` on an ancestor caps adults plus children. |
| Rails | `.row`, `.row-head`, `.rail-nav`, `[data-rail]`, `.rail`, `.rail.four`, `[data-from]`, `[data-ids]` | A rail lists ids from a grid (`data-from="#stays-grid" data-ids="…"`) and clones those cards, so each listing is written once. Seven cards to a row from 1440px; dots show on hover. |
| Listing card | `.card`, `.card.tall`, `.card-media`, `.slides`, `.badge`, `.save[data-save]`, `.card-link`, `.card-title`, `.rating`, `.price` | `data-id`, `data-name`, `data-region`, `data-tags`, `data-guests`, `data-beds`, `data-place`, `data-amen`, `data-price`, `data-cleaning` on stays; `data-kind`, `data-region`, `data-price`, `data-unit="guest"` on experiences. A deal is `<s>$212</s> <strong>$186</strong>`. |
| Host band | `.host-band`, `.copy` | A gray rounded panel: title, one line and an ink pill; photo on the right. |
| Ideas tabs | `.inspire`, `.itabs[role=tablist]`, `.itab`, `.ipanel` | Two to four tabs, six links each (bold title, muted line). |
| List toolbar and results | `.band.toolbar`, `.toolbar-row`, `[data-open="filters"]`, `[data-filter-count]`, `#stays-cats [data-filter]`, `.results-head`, `[data-stays-count]`, `[data-where-clear]`, `.fee-note`, `#stays-grid`, `[data-stays-empty]` | Sticky filter pills in the header band. The count and the empty message update live. |
| Filters dialog | `#filters`, `[data-place]`, `#f-min`, `#f-max`, `[data-beds]`, `button[data-amen]`, `[data-clear-all]`, `[data-show-count]` | Filters apply live; the footer button only closes. |
| Map | `#stays-layout`, `.map-pane`, `.pin[data-for]`, `.show-map`, `[data-map-toggle]` | Beside the list from 1128px; below that the toggle swaps list and map. The map image is 3:4 and the pane keeps that ratio, so pins placed in percent stay on their spots. |
| Stay detail | `.stay-top`, `.stay-head`, `.head-actions`, `[data-share]`, `.mosaic`, `[data-gallery]`, `.all-photos`, `.stay-body`, `.stay-main`, `.loved`, `.host-row`, `.highlights`, `.clamp`, `[data-more]`, `.sleep`, `#amen-list`, `[data-g]`, `[data-more]`, `[data-amen-groups]`, `#dates` | Title row, mosaic (`data-anchor-watch`), then two columns: details on the left, the booking card on the right. Amenities are one list: each item carries its group in `data-g`, items with `data-more` show only in the dialog, and the script builds the grouped dialog from the same list. |
| Booking card | `.book-card[data-price-card]`, `.box`, `.box-cell`, `#guest-pop`, `[data-reserve]`, `[data-has-dates]`, `[data-no-dates]`, `[data-l]` | `data-price` and `data-cleaning` drive the breakdown; the service fee is 12 percent in the sample. |
| Anchor bar | `.anchor-bar`, `.anchor-links`, `.anchor-title`, `.anchor-book`, `[data-anchor-watch]` | Fixed at the top once the watched photos scroll out of view, desktop only. Stay: section links; experience: thumbnail, title and rating; both with the price and the booking button. |
| Reviews | `.rate-hero`, `.rate-big`, `.sprig`, `.scores`, `.reviews`, `.review`, `[data-reveal]` | Big score, six category scores, reviews in two columns, a soft button that reveals the hidden ones. |
| Location, host, things to know | `.map-box`, `.home-pin`, `.area`, `.host-grid`, `.host-card`, `.verified`, `.host-stats`, `.know-i` | Map with a coral marker (or a dashed service area); host card with stats; rules as icon-topped columns. |
| Experience detail | `.exp`, `.exp-photos`, `.exp-side`, `.exp-intro`, `.facts-list`, `.tile`, `.exp-main`, `.timeline`, `.slot-card#exp-slots`, `.slot-head`, `[data-slots]`, `.slot`, `[data-all-slots]`, `[data-slot-cta]`, `[data-slots-fallback]` | Photos and sections on the left; the centered intro and the sticky slot card on the right. `data-slots="<days from today> <24h time> <places left>, …"` builds the slot cards (0 places is sold out); choosing one turns every `[data-slot-cta]` into "Book". Write the schedule in `[data-slots-fallback]` for visitors without JavaScript. Tours and classes use this page. |
| Service detail | `.svc`, `.svc-side[data-book-id]`, `.svc-cover`, `.svc-book`, `.offers`, `.offer`, `.qual`, `.qual-card`, `.spec` | A sticky profile column (cover, overlapping initial circle, centered title, price card) beside offer cards, qualifications, specialties, the area served and things to know. `data-when="stay"` books it for the first night of the trip. |
| Experiences guide | `.guide-hero`, `.guide-card`, `#g-where`, `#g-kind`, `[data-guide-go]`, `.stats-band`, `.stat`, `.dcats`, `.dcat[data-exp]`, `#exp-grid`, `[data-exp-empty]` | Search card overlapping a wide photo, three stat cards with raised icons, a category row with raised icons and an underline, centered title, six-column cards. `?type=` preselects a kind. |
| Booking request | `.book-title`, `[data-back]`, `.step-box`, `.step-box.is-open`, `.step-title`, `[data-form="booking"]`, `#book-summary`, `.sum-top`, `.sum-row`, `[data-trip-dates]`, `.good-note`, `[data-success="booking"]` | `?for=<id>` fills the summary from a card or a `[data-book-id]` element. Nightly items show the nights; per-guest items show one slot × guests. Back and "Change" return to the right detail page. |
| Saved | `#saved-grid`, `[data-saved-empty]` | Clones the saved stay and experience cards; the empty state links to the list. |
| Host landing | `.host-hero`, `.host-copy`, `[data-earn]`, `#h-nights`, `.pill-field`, `#h-kind`, `.map-card`, `.center-sec`, `.tiles3`, `.tile-lg`, `.checklist`, `#host-form`, `[data-form="host"]` | Earnings estimate with a centered headline beside a map card, centered "simple" section with line icons in soft tiles, a raised shield over a checklist, then the form. |
| Journal and article | `.post-card`, `.crumbs`, `.article-grid`, `.article`, `.intro`, `.byline`, `.toc`, `.prose`, `.helpful`, `[data-helpful]`, `.related`, `.side-card`, `.letter`, `[data-form="newsletter"]`, `[data-to-top]` | Three cards; the article has a breadcrumb, contents with bookmarks, sections with IDs, "Was this useful?", related articles, a side card and a newsletter box. |
| Help | `.help-search`, `#help-q`, `[data-topic-filter]`, `.faq details[data-topic]`, `[data-help-empty]`, `#contact`, `[data-form="contact"]`, `#c-topic` | Search and topic chips filter the answers. `?topic=` preselects; `?at=contact` scrolls to the form. |
| About | `.big-head`, `.mega`, `.wide-img`, `.feature3`, `.panel-gray`, `.team` | A centered landing head with a big pill, a wide photo, three raised-icon features, a gray panel with an ink pill, the team. |
| Legal, 404 | `.legal`, `.notfound` | Short and plain. |
| Footer | `.site-footer`, `.foot-cols`, `.foot-bar` | Gray band, three link columns, legal line with dots, a globe with language and currency. |

## Routing and state

- Links that start with `#/` change the view; `?key=value` after the view name is passed to it (`#/stays?type=cabin`, `#/stays?where=wren&guests=3`, `#/book?for=pottery`, `#/help?topic=hosting`, `#/stay?at=dates`, `#/experience?at=exp-slots`).
- Plain `#id` links scroll inside the page.
- One `trip` object holds the place, dates, guests and the chosen time slot. The search bar, both calendars, the steppers, the slot cards, the booking card and the request summary all read and write it, and `renderTrip()` refreshes every `[data-out]` element.
- Saved places live in the `store` wrapper (local storage when allowed, memory inside a sandbox).
- The `titles` map in the script sets the document title per view; update it when you add or rename views.
- The stay, experience and service views each stand for every listing of their kind in the sample. In a real build, make one detail page per listing from data and point each card at its own page.
