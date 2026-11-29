# Pages and sections

Every view in `assets/template.html` is a `<div data-view="name">`, reached by `#/name` links. Every view opens correctly when its address is loaded directly. In a framework project each view becomes a real route.

## Recipes by kind of site

Pick the closest recipe. Keep the order; drop rows the brief cannot fill. Header, footer, home and 404 always ship.

| Site | Views | Home sections, in order |
|---|---|---|
| Immersive venue with several locations (the template) | home, worlds, world, events, tickets, groups, shop, journal, post, about, faq, contact, legal, 404 | hero, world cards and a promo strip, portal band with a splash photo, way cards, journal on paper, event rows, photo mosaic |
| Single immersive venue, exhibition or attraction | home, world (as "Visit"), events, tickets, groups, shop, journal, post, about, faq, contact, legal, 404 | hero, portal band, experience tiles, way cards, journal on paper, event rows, mosaic |
| Escape rooms, arcade bar or play space | home, worlds (as rooms or games), world (as one room), tickets, groups, shop (as gift cards and merch), faq, contact, legal, 404 | hero, cards (one per room, each with its own tone), portal band, way cards (parties, team events, gift cards), mosaic |
| Light festival, night market or touring show | home, worlds (as cities or stops), world (as one stop), events (as programme), tickets, journal, faq, contact, legal, 404 | hero, cards per city, event rows, portal band, way cards, mosaic |
| Music venue, club or concert series | home, events (as shows), world (as the venue), tickets, groups (as private hire), journal, faq, contact, legal, 404 | hero, event rows first, portal band, way cards, journal on paper, mosaic |
| Kids' museum, science centre or play café | home, world (as visit), events (as workshops and camps), tickets, groups (as parties and school trips), faq, about, contact, legal, 404 | hero, portal band, experience tiles, event rows, way cards, mosaic |

## Page heads by page type

- **Home:** a full-bleed photo hero with a centered headline, a lead and two pills.
- **List pages (worlds, events, tickets, shop, journal) and about:** a photo page head (`.phead.photo`): photo, scrim, centered kicker, H1 and lead, about 40 percent of the screen tall.
- **Detail pages (world, groups):** the photo world head (`.whero`) with a dark glass panel on the left; the world page adds the teal anchor strip under it.
- **Reading and help pages (article, FAQ, contact, legal):** the purple-to-magenta portal page head with squiggle confetti.
- **World, about and journal:** the bright indigo sub-navigation (`.locnav`) sits directly under the header.

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Header | `.site-header.dz`, `.hbar`, `.brand`, `.nav`, `.dd` + `.dd-panel[data-world-links]`, `.hact`, `#theme-toggle`, `.tix`, `#menu-open` | Brand, five links at most (the first opens a dropdown of places with round badges), the toggle and the full-height `.tix` block. Below 1024px the links move into `#menu`. Never let it wrap at 1440, 1024 or 768. |
| Menu | `dialog#menu.sheet`, `.sheet-top`, `details` with `.down` chevrons, `hr` | Full screen and black, the header row repeated (mark, tickets block, magenta close), big capital items with magenta chevrons that open lists, a rule, one more link. |
| Sub-navigation | `.locnav.dz`, `.lbadge`, `[aria-current]` | Indigo bar: badge, the name in capitals, four to six links; the current one has a wavy underline. On the journal the links are the topic filter (`data-topic`). |
| Notice bar | `.notice.dz[data-notice]`, `.pill-sm`, `[data-notice-close]` | Teal, one sentence and one pill. Closing it is stored under `oddloom-notice`. Remove it when there is nothing to announce. |
| Hero | `.hero.dz`, `.display`, `.lead`, `.row` | One photograph, one headline (at most 3.75rem), one lead, a magenta and a white pill. |
| Band | `.section` + `.b-ink`, `.b-night`, `.b-paper.pz`, `.b-portal.dz`, `.b-cool.dz` or `.b-black.dz`; `.tight` for less top padding | Every band after the first starts with `<div class="edge" aria-hidden="true"><svg><use href="#wave"/></svg></div>`. Alternate `#wave` and `#wave2`, add `.flip` on every other one, and alternate dark bands with paper sections so neighbors never share a color. Paper sections add `<svg class="goo" viewBox="0 0 1200 800" preserveAspectRatio="none" aria-hidden="true"><use href="#cloud"/></svg>`. |
| World cards | `.wgrid`, `.wcard` (`style="--tone:…"`), `.wcity`, `.wsoon` | Two to nine cards. On home they are in the HTML; on the worlds view they are drawn from `WORLDS`. |
| Promo strip | `.promo` | One photo, an H3, one line and one pill. One per page at most. |
| Portal band | `.b-portal.dz`, `.split`, `.splash`, `.squig` | A splash photo and an H2, lead and a white pill. |
| Way cards | `.ways`, `.way`, `.ph` | Two to four square cards with a white hairline frame: a photo and a black caption bar with a chevron, each linking to a view. |
| Journal on paper | `.b-paper.pz`, `.feature`, `.fcard`, `.pgrid`, `.pcard`, `[data-home-posts]`, `[data-post-grid]`, `[data-related]` | A large photo with the featured story in a white card with a plum frame and offset gradient slab, then story cards drawn from `POSTS`. |
| Event rows | `.elist`, `.erow` (`data-k`, `data-w`) | Drawn from `EVENTS` on home, the events view and the world view. Kinds and their icons come from `KINDS`. |
| Photo mosaic | `.mosaic`, `.edge.down` (with `style="--edge:<bottom color of the band above>"`), `[data-mosaic]` | Eight photos in four columns (six in two on phones), drawn from `IMAGES` so a single file embeds each picture once. Decorative; shown only with JavaScript. Place it right before the footer. |
| Photo page head | `.phead.photo.dz` | Photo, centered kicker, H1, lead. |
| Portal page head | `.phead.b-portal.dz`, `.squig` | Kicker, H1, lead (or a byline). |
| World head | `.whero.dz`, `[data-w-img]`, `.glass`, `[data-w="…"]`, `[data-w-tix]`, `[data-w-href]`, `.subnav` | Filled from `WORLDS` by `?id=`. A world with `soon` swaps "Buy Tickets" for "Get Opening News" (it scrolls to the footer form). |
| Experience tiles | `.tiles[data-w-tiles]`, `.tile` | Drawn from `TILES`: photo, outlined label and a plus. |
| Values and steps | `.values`, `.lineart` (`#l-ticket`, `#l-door`, `#l-key`, `#l-hourglass`, `#l-hand`, `#l-palette`, `#l-people`) | Three or four centered items: a single-line drawing, an H3, two lines. Draw new ones in the same 64-unit grid and 1.6px stroke. |
| Ticket cards | `.b-cool.dz#passes`, `.seg[role=tablist]`, `[role=tab]`, `.tpanel[role=tabpanel]`, `.tcard`, `.tcard.hot`, `.tlabel` (`style="--lc:…"`), `.tbody`, `.tprice` | The segmented switch selects a panel (`?at=passes` opens the second). Each card: photo, label strip, title, one to three short lines, "Starting at" with the big price and a kids line, a small magenta pill. One `.hot` card per panel at most. |
| Booking | `#t-book`, `[data-form="tickets"]`, `.wopts`, `#t-date`, `#t-time`, `[data-group="qty"]`, `.qrow[data-price][data-label]`, `.step output`, `[data-sum-line]`, `[data-sum-total]` | Numbered fieldsets. The script adds the stepper buttons, keeps the total in step and blocks a booking with no tickets. `?world=` preselects a world. |
| Group request | `#g-form` (on paper), `[data-form="group"]`, `#g-trips` | Way cards for the three kinds, a tick list, then the pitch and the form. |
| Shop | `.b-paper.pz`, `[data-cat].chip`, `[data-product-grid]`, `.prods`, `.prod` | Products drawn from `PRODUCTS`: square photo, name, maker, price. `?cat=` preselects. A real shop needs a real cart and checkout. |
| Article | `.phead.b-portal`, `.byline`, `.b-paper.pz`, `.prose`, `.art-img`, `blockquote` | Prose on paper in the 760px column, then related stories on a night band. |
| FAQ | `.b-night`, `#faq-find`, `.faq-group[id]`, `.faq details`, `[data-faq-empty]` | White bars with a plus on the night band; the filter opens matches. `?at=f-access` scrolls to a group. The world page reuses the bars. |
| Contact | `.b-paper.pz`, `[data-form="contact"]`, `#c-topic`, `.facts` | Form card and addresses on paper. `?topic=` preselects the topic. |
| Footer | `.site-footer.b-black.dz`, `.fgrid`, `.fbrand`, `.ftag`, `.fcols`, `.flocs`, `.soon-tag`, `.ncard#newsletter`, `[data-form="newsletter"]`, `.nl-row`, `.social` | Black, starting with a wave. Brand and tagline, three link columns, the places list, the newsletter card, teal icons, the legal line. |
| 404 | `data-view="404"`, `.lost`, `.splash` | A small splash photo, one H1, one sentence, two pills. |

## Routing and state

- Links that start with `#/` change the view; `?key=value` after the view name is passed to it (`#/world?id=underhum`, `#/tickets?world=glasswater`, `#/journal?topic=art`, `#/shop?cat=prints`).
- `at=<id>` scrolls to that section after the view opens; plain `#id` links scroll inside the current view, or to the footer (`#newsletter`).
- The `titles` map in the script sets the document title per view; the world view sets its own from the world's name and city.
- Storage goes through the `store` wrapper (theme and the closed notice), which falls back to memory inside a sandboxed frame.
- In a framework project, replace the router with real routes (`/worlds/underhum`, `/tickets?world=…`), keep the data in typed files and turn `at` into ordinary fragment links.
