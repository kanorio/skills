# Pages

Every view in the template is a `div[data-view="<name>"]` reached by a hash route (`#/rooms`, `#/room?id=corner-king`). `?at=<id>` scrolls to a section inside the view (`#/eat-drink?at=menus`). Header, footer, home and 404 always ship.

Inner pages share one rhythm: a photo hero (`section.hero`, the title bottom-left in white, the header floating over it), then white. Lists are photo tiles. Detail pages put the words on the left and the facts in a red panel on the right. Functional pages (booking, FAQ, legal, 404) open on a white head instead of a photograph.

## Recipes

| Kind of site | Views, in nav order |
|---|---|
| Design or boutique hotel (the template) | Home, Rooms, Room, Eat & Drink, Happenings, Happening, Culture, Story, Host, Book, About and getting here, FAQ, Legal, 404 |
| Hostel | Home, Rooms (dorms and privates; filter by sleeps), Room, Happenings, Happening, Book, About, FAQ, Legal, 404 |
| Bar or club with rooms | Home (bar first in the place list), Eat & Drink, Happenings, Happening, Rooms, Room, Book, Host, About, Legal, 404 |
| Small hotel group | Home (place list of cities), Hotels (split panel of hotels), Hotel (the room view, one per hotel), Offers (tiles grouped by hotel), Happenings (grouped by hotel), Culture, Book, FAQ, Legal, 404 |
| Guesthouse or B&B | Home (three pages), Rooms, Room, Around here (happenings recipe), Book, About, FAQ, Legal, 404 |
| Nightlife or events venue | Home, Happenings, Happening, Eat & Drink, Host, About, Legal, 404 |

## Shared parts

- **Header** (`.site-header`): sticky. On views whose first child is a `.hero` or `.page`, the script sets `data-hero` on `<html>`: the header pulls up over the photograph (negative bottom margin), transparent with white type, and gets `.solid` (white, red type, red rule) once the hero has scrolled under it. Home never turns solid.
- **Chapter index** (`nav.chapters`): on long pages (Eat & Drink, Host, About), links to the page's section IDs; the script marks it solid once the hero has gone and marks the section in view.
- **Hero** (`section.hero`, `.hero.tall` for list and detail pages): `img.bg`, optional `.kicker`, `h1.h1`, optional `.lede`, optional `.jump` tags or a `nav.pager.index`. 72svh tall, or 100svh with `.tall`.
- **Tiles** (`ul.tiles > li.tile`): `img.bg`, a heading in `.h3`, `p.meta`, `.acts` with one or two framed buttons. Built in the script by `roomTile()`, `eventTile()` and `postTile()`; `.tile.lead` spans the row. Each list keeps a plain `li` fallback for no JavaScript.
- **Detail** (`.detail`): `.detail-main` (lede in red, body in ink, lists, a picture) and `aside.side.on-red` (a `dl` of two to four facts in big white type, then one action or a short form).
- **Red split** (`.split[data-split]`): `.split-panel.on-red` with a display title and `ul.split-list` of `a.split-row[data-key]`, and `figure.split-media.on-photo` with `[data-split-title]`, `[data-split-meta]`, `[data-split-see]` (optional) and `[data-split-book]`. Keys index `SPLITS` in the script (rooms, offers, spaces). `.split.band` is the shorter version inside an inner page.

## Home (`#/`): full-screen pages

Each page is `section.page[data-page="<pager label>"]` with an `id`. The script appends a `nav.pager` to every page; do not write it by hand. Keep three to six pages.

1. `#hello` (`.page.on-photo`): `img.bg`, `.page-body` with `h1.kicker` (name and address), `ul.venues` (one `li.venue[data-pic]` per place: `button.venue-name` plus `.venue-acts` with one or two `.btn` links, round red stamps on wide screens with a mouse; the first has `is-open`), `aside.promo.offer` (dismissible offer with `[data-dismiss]`) and `a.stamp` (round "Book now").
2. `#stay` (`.page.split[data-split="rooms"]`): the red split of room types.
3. `#tonight` (`.page.on-photo[data-slider]`): one happening, fields marked `[data-slide="img|date|title|text|when|where|link"]`, and `.slider-ui` with arrows and dots. The script fills it from the first four `EVENTS`.
4. `#eat` (`.page.halves`): two `.half` blocks, each `img.bg`, kicker, `h2.display`, hours label and one button.
5. `#culture-page` (`.page.on-photo`): kicker link, date and kind, display title, lede, "Read more".

## Rooms (`#/rooms`) and room (`#/room?id=<id>`)

- Rooms: `.hero.tall` with `nav.pager.index[data-index="side"]` (links `#/rooms?side=<tag>&at=room-list`; values match words in each room's `tags`); `#room-list` with `.list-tools` (`#f-sleeps`, `#f-sort`, `[data-count="rooms"]`), `ul#room-grid.tiles` and `[data-empty="rooms"]` with a link back to all rooms; then `#offers`, the red split keyed to `OFFERS`, each row linking to `#/book?offer=<key>`.
- Room: `.hero.tall` (`[data-room="img|name"]`); `.detail` with the red title again (`[data-room="title"]`) and `[data-room="facts|text|extras|pic|thumbs"]` on the left and the red panel with `[data-room="rate|sleeps"]` and the dates form (`data-form="dates"`, which validates and routes to `#/book?room=&arrive=&leave=`); "Other rooms" as three tiles in `[data-room="more"]`. Filled by `fillRoom()`.

## Eat & Drink (`#/eat-drink`)

- Hero with `.jump` tag links to `#skyhook`, `#undertow`, `#menus`.
- `section.feature` per venue (`.flip` alternates): picture to the edge, kicker, `h2.h1` name, `ul.hours`, one paragraph, two buttons.
- `#menus`: `.tabs[role=tablist]` with one `role=tab` per menu and matching `role=tabpanel`, each a `ul.menu-list` of `li` with `b` (name), `em` (price) and `span` (description).

## Happenings (`#/happenings`) and happening (`#/happening?id=<id>`)

- Happenings: `.hero.tall` with `nav.pager.index[data-index="kind"]` (links `#/happenings?kind=<kind>&at=event-section`); `#event-section` with `.list-tools` (`#f-month`, values match `month`, and the count); `#event-list` holds one `h2.group` per month followed by its `ul.tiles`. Each tile has "See details" and an RSVP button (`[data-rsvp]`).
- Happening: `.hero.tall` (`[data-event="img|kind|title"]`); `.detail` with the red title again (`[data-event="heading"]`), the lede and house rules on the left and the red panel of When, Where and Price (`[data-event="when|where|price"]`) with the RSVP button; "More happenings" tiles in `[data-event="more"]`. Filled by `fillEvent()`.
- `dialog#rsvp.frame`: `data-form="rsvp"` with name, email and party size, and its own success state. Any `[data-rsvp]` button anywhere opens it.

## Culture (`#/culture`) and story (`#/story`)

- Culture: hero with `nav.pager.index` on the right edge, one link per kind (`#/culture?kind=<kind>&at=post-section`, `data-kind`), which is the filter; the count line; `ul#post-grid.tiles` from `POSTS`, the first as `.tile.lead`.
- Story: `.hero.tall` (kicker with kind and date, H1), `.article` with `p.rule-lede` (red, between red rules), `.prose` paragraphs with one `blockquote.pull`, `.jump` tags, then "Related stories" as three tiles edge to edge with no gaps (`ul.tiles.flush[data-related]`).

## Book (`#/book`)

White head. `.form-grid`: `form[data-form="booking"]` with three fieldsets (dates, room and guests stepper, you), a notes field, a list checkbox and the submit button; `aside.frame.summary` with `[data-sum="room|dates|nights|guests|offer|total"]`; the `.promo` success with `[data-echo]` fields and `[data-again]`. Query parameters `room`, `arrive`, `leave` and `offer` prefill it.

## Host (`#/host`)

Hero; the red split `[data-split="spaces"]` keyed to `SPACES` (capacities in the caption); `#enquire` with a short intro and `form[data-form="contact"]` (name, email, date, guests, space, message) and a promo success.

## About (`#/about`), FAQ, legal, 404

- About: `.hero.tall`, `nav.chapters`, `section.overview#overview` (local time in `[data-clock]`, underlined contact lines, a red `h2.display` "Overview", red text, a picture two thirds wide), the reversed split `#about-happenings[data-split="happen"]` keyed to `EVENTS` (See Details and an RSVP button with `data-split-rsvp`), then `#getting-here` with an inline SVG `.map` (streets, canal, station, a red pin and a framed "We are here" tag; labels in Oswald) and an `.hours` list of ways to arrive.
- FAQ: white head, then `section.faq.on-red`, a full-width red band of `.faq-group` blocks of `details` rows divided by white hairlines, each `summary` starting with a chevron that turns when open.
- Legal: `#privacy` and `#terms` sections in ink.
- 404: a giant outlined `.display` "404", an H1 line and two buttons.

## Footer

`footer.site-footer`: `.foot-contact` (a capital label, then underlined phone, address and email, centred on white) and `nav.foot-bar`, a thin red bar of capital links. The newsletter is `section.signup#list` at the end of home: a red promo card with `form.inline-form[data-form="newsletter"]` and its success; other pages link to it with `#/?at=list`.
