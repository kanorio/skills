# Pages and sections

Every view in `assets/template.html` is a `<div data-view="name">`, reached by `#/name` links. In a framework project each view becomes a real route.

## Recipes by kind of site

Pick the closest recipe. Keep the order; drop rows the brief cannot fill. This style suits places people visit and things people book: anything with opening hours, a programme and tickets or members.

| Site | Views | Home sections, in order |
|---|---|---|
| Museum, art center or large gallery (the template) | home, exhibitions, exhibition, calendar (as Events), visit, tickets, membership, support, collection, store, about, legal, 404 | notice bar, hero photograph, welcome and today's hours, exhibition rail, blue free-admission band, collection split, events split, your-day split, inverted second-location block, lime membership band |
| Commercial gallery or artist-run space | home, exhibitions, exhibition, collection (as artists), visit, about, legal, 404 | hero, welcome, exhibition rail, artists split (works grid), one band for the newsletter or an opening |
| Photography or design festival, biennial | home, exhibitions (as venues or programme), exhibition (as venue), calendar, visit, tickets, support, legal, 404 | hero, welcome with festival dates, rail of venues, calendar highlights split, band for passes |
| Botanic garden, science center, heritage site | home, calendar, visit, tickets, membership, support, store, about, legal, 404 | hero, welcome, rail of seasonal highlights, events split, your-day split, membership band |
| Library, archive or cultural foundation | home, exhibitions, collection, calendar, visit, about, support, legal, 404 | hero, welcome, collection split, events split, support band |

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Header | `.site-header`, `.head`, `.wordmark`, `#util` (`.util`, `.util-link`, `#theme-toggle`, `#actions`), `.nav`, `#bar-end`, `.head-steps` | Two rows on desktop. Row one: the wordmark, and top right Membership with a chevron, the theme toggle, Donate (gray) and Tickets (blue). Row two: four or five large links and search. When the navigation row sticks, the script moves `#actions` (Donate, Tickets) into `#bar-end`. Under 1000px one row: wordmark, theme toggle, Tickets, menu button. On booking views (`body.page-flow`) the header shows only the wordmark, the step line and the toggle. Keep it on one line at 1440, 1024 and 768. |
| Menu | `#menu` (`<dialog class="menu">`), `.menu-head`, `.menu-links`, `.menu-foot` | Full screen, the wordmark and a close button, a 4px rule, big bold links, a black and a gray button. Any link closes it. |
| Hero | `.hero` | One full-bleed photograph, about 2.5:1 on desktop and 4:3 on phones, nothing on top. |
| Notice bar | `.notice.tinted`, `#notice`, `#notice-close` | One short practical sentence above the masthead (today's hours, a closed entrance, a sold-out day). Orange by default; the close button hides it and remembers. Delete it when there is nothing to say. |
| Welcome | `.welcome`, `.display`, `.lede`, `.today`, `[data-today]`, `.rule` | Display H1 and one bold line on the left; today's hours (filled in from the hours table) and a black button on the right; then the 4px rule. |
| Exhibition rail | `.sec-head`, `.rail-nav`, `[data-rail]`, `.rail`, `.xcard` (`style="--ar: <width / height>"`) | H2 and two arrow buttons, then the rail, then one arrow link. Three to eight cards. Set `--ar` to each picture's ratio so it keeps its shape at the shared height. |
| Band | `.band.tinted`, `.band.coral`, `.band.solo` | Lime by default, coral as the second; any tile color works through `--tile`. H2 on the left, paragraph and arrow link on the right; `.solo` stacks them for narrow columns. |
| Color tile | `.tinted` with `style="--tile: var(--mint)"` | Any block of poster color: black text, focus ring and buttons that work on color in both themes. Colors: lime, coral, mint, yellow, pink, orange. |
| Inverted block | `.invert`, `.small-mark` | A full-width black block for a second location or a sister venue: its name set like the wordmark, address, one paragraph, an arrow link and a picture. When it ends a view, the footer moves up to meet it. |
| Split | `.split`, `.split-head`, `.more` | H2, a short paragraph and an arrow link on the left; any content on the right. |
| Works grid | `.works`, `.work` | Three columns of pictures at natural ratios, bold artist, italic title. Six on home. |
| Events split | `.card`, `.card.tall`, `.tiles` | One featured event card, then four category tiles that link to the calendar with `?type=`. |
| Pair | `.pair`, `.card` | Two 3:2 cards (store, café, shop, garden). |
| Page head | `.page-head`, `.subnav`, `.head-row`, `.lead`, `.side-link` | The top of every inner view: optional sub-navigation, display H1, a bold lead on the left and a small gray link on the right. |
| Filters | `.tabs`, `.tab[data-medium]`, `.tab[data-cat]`, `.filterbar`, `#ev-type`, `.dateswitch`, `[data-day-step]`, `#ev-from`, `#q`, `#onview`, `.count`, `.empty` | Underlined tabs with `aria-pressed` for short choices; the gray filter bar with a bold outlined select, a day switch, a search field or square checkboxes for longer lists. Each control routes to its view with the value in the URL, so `?type=films` preselects one. An empty message when nothing matches. |
| Exhibition list | `#now`, `#x-list`, `.xpair`, `.xblock`, `#x-mosaic`, `.mosaic`, `.xtile`, `.xcap`, `#upcoming`, `#x-next`, `#past`, `#x-past`, `.ugrid`, `.xtile.plain` | Rendered from `EXHIBITIONS`. Current: the first two as full-width rows (color block a third, picture two thirds, alternating), the rest in the gapless three-column mosaic (picture over color caption). Upcoming and recently closed: a plain grid of picture, title and dates. `?at=upcoming` and `?at=past` scroll to those sections. |
| Exhibition detail | `#x-head` (`.xhead.tinted`), `#x-title`, `#x-sub`, `#x-when`, `.bleed`, `#x-img`, `.x-info`, `.label`, `#x-place`, `#x-credit`, `.promo`, `.prose`, `#x-events-sec`, `.evlist`, `#x-more` | A full-width color header in the exhibition's color, the full-bleed picture, then a split: the "Exhibition" label, place, gray credit, arrow links and a member card on the left, two paragraphs on the right; an Events split from the exhibition's `events`; three more current shows as a mosaic. `?id=` picks the exhibition. |
| Events (calendar) | `.filterbar`, `#ev-type`, `.dateswitch`, `#ev-from`, `#ev-count`, `#days`, `.day`, `.ev[data-kind]` | The gray filter bar with a type select, a "From" day switch and a count; each day is a split with the short date ("Sat, Dec 5") at section-title size on the left and its events stacked on the right (bold title, bold time, place, kind). Days with no matching events, or before the chosen day, hide. |
| Visit | `.loc-nav`, `.panel`, `.stack`, `.address`, `.admit`, `.rows`, `#hours-rows [data-day]`, `.list`, `.faq`, `#yard.invert` | Location links; a gray panel with address and picture, admission prices and a ticket button, hours with today marked; then getting here, amenities, accessibility, questions, and the second location as an inverted block. `?at=admission`, `hours`, `getting-here`, `amenities`, `access`, `faq` and `yard` scroll to each block. |
| Tickets (booking) | `body.page-flow`, `.head-steps`, `.page-steps`, `.book[data-form="tickets"]`, `.step`, `[data-group]`, `.month`, `.opt`, `.off`, `.opts`, `[data-qty]`, `.qrow[data-price]`, `.qty`, `.summary`, `[data-sum]` | A slim header (wordmark, step line) and a slim footer (wordmark and legal links). Four numbered steps: a month grid where bookable days are outlined options and other days plain numbers, arrival times, ticket steppers, details; a summary panel with the running total and the submit button. On success the step lines move to Confirmation and the message repeats the booking. |
| Membership | `.page-head.center`, `.switch`, `[data-bill]`, `[data-year]`, `[data-month]`, `.plans`, `.plan.tinted`, `.holders`, `.price`, `.bullets`, `.plan-actions`, `.pass`, `#join`, `[data-form="membership"]`, `#m-tier` | A centered head; four membership cards in color (name, cardholders, price line with an italic note, bulleted benefits, Join and "Gift it"); a centered admission-only pass. Join links to `#/membership?tier=…&at=join`, which preselects the level; "Gift it" adds `&gift=1`, which ticks the gift box. |
| Support (donate) | `[data-form="support"]`, `.opts`, `#s-other-field`, `[data-give]` | A coral band on the left; amount options, an "Other" field that appears on demand, a monthly checkbox and contact fields on the right. The button repeats the amount. |
| Collection | `.filterbar`, `#q`, `#onview`, `.works.five`, `#w-grid`, `#w-count`, `#w-empty`, `.onview`, `.explore` | The gray filter bar with search and "On view now", medium tabs, works rendered from `WORKS` five to a row (the last field is where the work hangs, or empty), then four explore tiles. `?focus=search` puts the cursor in the field. |
| Store | `#bag`, `.products`, `.product[data-kind]`, `[data-add]` | Category tabs, square product pictures, name, price, an outline "Add to bag" button that updates the bag line. |
| About | `.prose`, `.timeline`, `#contact`, `.rows` | Story, a dated timeline, contact rows. |
| Legal | `.legal`, `#privacy`, `#terms` | Privacy and terms in one view; footer links use `?at=privacy` and `?at=terms`. |
| 404 | `data-view="404"`, `.big404` | A giant "404" set like the wordmark, one H1, one sentence, two buttons. |
| Footer | `.site-footer`, `.f-nav`, `.f-side`, `.f-places`, `.f-news`, `[data-form="newsletter"]`, `.field-row`, `.f-end`, `.f-mark`, `.f-legal`, `.f-copy` | Charcoal block: bold links at navigation size with Contact on the right; two bold address blocks (today's hours fill in from the hours table); the newsletter field with a white Subscribe; the wordmark small, bold legal links and the gray copyright. Booking views keep only the last row. |

## Routing and state

- Links that start with `#/` change the view; `?key=value` after the view name is passed to it (`#/exhibition?id=salt-prints`, `#/calendar?type=talks`, `#/visit?at=faq`).
- Plain `#id` links scroll inside the page.
- The `titles` map in the script sets the document title per view; the exhibition view sets its own from the data. Update both when you add or rename views.
- `EXHIBITIONS` (with each exhibition's `color`) and `WORKS` hold the repeated content; the home rail and the home works grid are written out in the markup so the first screen works without JavaScript. When you change an exhibition, change it in both places.
- Every picture path in the script is written out in full in the `IMAGES` map, so `scripts/inline.mjs` can find and embed it. Never build a path from pieces.
- In a framework project, replace the router with real routes and keep the same URLs where possible; each exhibition gets its own page.
