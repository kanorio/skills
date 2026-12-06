# Pages

## Routes

The template is one page with a hash router. Every view is a `<section data-view="…">`; without JavaScript they all show in order.

| Route | View | Notes |
|---|---|---|
| `#/` | home | transparent header over the hero (`data-head="over"`) |
| `#/programme` | exhibitions list | venue chips filter the rows |
| `#/exhibition?id=stones` | exhibition | `id` is a key of `EXHIBITIONS`; `?at=ex-shop` jumps to a section |
| `#/calendar?type=Talk` | calendar | `type` preselects the type filter |
| `#/event?id=hold` | event | `id` is the first field of an `EVENTS` row |
| `#/collection?q=Marrack` | collection search | `q` fills the search box; `focus=q` focuses it |
| `#/artwork?id=ledger` | artwork | `id` is the first field of a `WORKS` row |
| `#/venues?at=v-tram` | venues and hours | `at` scrolls to a venue's address block |
| `#/membership?plan=anyday` | membership | `plan` preselects the plan in the join form |
| `#/journal?cat=Cinema` | journal | `cat` presses a topic chip |
| `#/article` | article | one sample article |
| `#/newsletter` | newsletter sign-up | |
| anything else | 404 | |

`?at=` works on every route and scrolls to that ID after the view shows. The `titles` map sets the document title per view; detail views take the title from their data.

## Page recipes

### Art centre or museum with several buildings (the template)

Home, programme, exhibition, calendar, event, collection, artwork, venues, membership, journal, article, newsletter, 404.

### Single-building museum or gallery

Home without the mosaic (a single visit block instead), programme, exhibition, calendar, event, a visit page built from one venue block plus the map, membership, journal, 404. Drop the venue chips and pills, or use them for floors and rooms.

### Festival or biennial

Home with the tall cards as headline commissions, the rail as today's events, the mosaic as venues; calendar grouped by day instead of type; event pages for every performance; venues; newsletter; 404. Drop the collection and artwork views.

### Library, archive or study centre

Home, collection search as the main tool, artwork page as the record page (rename Medium and Materials to the archive's fields), calendar for talks and workshops, venues for reading rooms with booking hours, newsletter, 404.

### Cinema or performing-arts house

Home with the film band moved up, calendar grouped by series, event pages with the side box holding times and prices, venues for screens or halls, membership, journal, 404.

## Section anatomy

### Header (`.hd`)

Logo (`#mark` symbol plus the name) left; `nav.nav` with `.row1` (two `<details class="dd">` dropdowns, Journal, search icon, language) and `.row2` (five links) right aligned; `#theme-toggle`. Below 860px: search icon, logo, theme toggle, `#menu-open`, which opens the full-screen `#menu` dialog (big links, then small links; Escape closes).

### Home

1. `.hero`: picture, veil, `h1` line, `.tick` venue ticker (one line per venue, the first visible without motion), one `.btn-w`.
2. `.tall3`: three `.tall` cards (picture, `.pill`, `.lbl` kind, `.tall-t` title) linking to exhibitions.
3. "Across the city this season": `.chips` (All plus one chip per `VENUES` key with events) over `#home-rail`, a `.rail` of `.ec` event cards built from `EVENTS`.
4. `.mosaic`: five venue pictures with `.cap` names; two blue buttons under it.
5. "Journal ■ Read": `.jgrid` with one large and two small `.jc` cards.
6. `.band.b-char`: "Films ■ Watch", three `.vid` stills with a play icon and a caption.
7. "Podcast ■ Listen": `.split` with text, two thumbnails and a link to the collection.
8. "Bookshop ■ Browse": one picture and a short line.

### Programme (exhibitions list)

Crumbs, `h1`, an outlined intro box with a newsletter button, a text sub-nav (Now on, Coming up, Full calendar), venue `.chips`, then `#x-list` of `.xrow` rows (`data-venue` on each): artist and title link, dates, venue link right, two short paragraphs, a blue button; picture with caption in the right column. A second group for Coming up.

### Exhibition (`renderExhibition`)

1. `.phead`: picture at 55%, kind, title, dates, venue.
2. `.subnav` (sticky): Overview, Works, Related events, Bookshop, Artists.
3. `#ex-about` in `.cols3` (200px, up to 540px, 280px): `.lfig` on the left, a narrow picture and caption filled from the exhibition's `side`; `.mtext` in the middle with the lead in bold, a `.still` film still filled from `still`, body paragraphs clamped with `#ex-toggle` (Show more) and tags; `.side` on the right with the `.fares` ticket lines, booking button, Where (venue link, address, `.map`) and When (dates, hours, late opening).
4. `#ex-works` on black: a rail of works from `WORKS` and a grey Show more button.
5. `#ex-events` on grey: a rail of related events.
6. `#ex-shop` on blue: the catalogue with price and a white Buy button.
7. `#ex-artists`: round avatars with names linking to the collection search.

Data: `EXHIBITIONS[id]` = `title`, `artist`, `when`, `venue` (a `VENUES` key), `img`, `lead`. Fields marked `data-f` are filled from it.

### Calendar

Crumbs, `h1` with a Venue map button, `.filters` (venue, type, audience selects and Reset), then `#cal`: one group per type in `EVENTS` order, each an `h2` with a count and a grid of `.ec` cards. An empty filter result shows `#cal-empty`, a short line pointing to Reset.

`EVENTS` row: `[id, type, kind, title, subtitle, dates, venue, audience, image, flag]`; `flag` is a key of `FLAGS` (`last`, `soon`, `free`) or empty.

### Event (`renderEvent`)

`.phead` (kind, title, date and time, venue), a blue booking strip with seats left and a Book button, `.subnav`, `#ev-about` in the same `.cols3` grid with an empty `.lfig` (lead, a `.still` from the event picture with a caption per event type, body, access line; side with Where and When), `#ev-related` rail on grey, a yellow "See also" band with three `.tile`s.

### Collection

`.shead`: picture with the search form (`#q`, Search button) and, along its bottom edge, the dark `.tstrip` holding the tabs with counts (All results, Works, Artists, Events, Journal). Under it: `.fbar` with an On view now checkbox, medium select and sort select, a result count and the grid or list switch, then `#wgrid` of `.wc` work cards and `#w-more`.

`WORKS` row: `[id, artist, title, year, medium, materials, size, image, onView, born, quote, text]`.

### Artwork (`renderArtwork`)

`.phead.plain` with artist, italic title and year; `.rec` with the text column (artist link, life dates, title, year, quote, paragraph, `.kv` record table) and `#frame` (the picture on the dark panel with a zoom button); Full record and Bibliography `<details class="acc">`; a black band with more works.

### Venues and hours

Crumbs, `h1`, lead, a sub-nav, "In the city" `.vgrid` of captioned pictures, "In the valley", then "Addresses and hours": one `.vinfo` block per venue (`#v-tram` and so on) with Address, Open and Getting there; a grey "Plan ahead" band with tiles.

### Membership

Crumbs, `h1`, lead, sub-nav, "Ways to join" `.plans` (three colour blocks, each with a plan line, price and a button that preselects the plan), three smaller offers, "What you get" `.perk` rows (picture plus list), "Join online" form (name, email, plan select, terms checkbox) with `data-success`, a contact line, a yellow See also band.

### Journal and article

Journal: crumbs, `h1`, topic links, one featured `.jc` card spanning two columns, then `.jgrid4` of cards from `POSTS` (`[topic, title, date, image]`). Article: `.ahead` picture, `.abox` overlapping it (kind, title, standfirst, tags), byline row, body with a ruled lead paragraph, questions in bold (`.q`) when the piece is an interview, a `.pq` pull quote, two figures with captions, related articles rail.

### Newsletter and 404

Newsletter: crumbs, `h1`, one line, first name, email, a group of interest checkboxes (at least one required), consent checkbox, Subscribe, success message. 404: `h1`, one sentence, a blue button home.

### Footer (`.ft`)

"Follow us" with five round icon links, two white buttons (newsletter, contact), four link columns, a legal row and a one-line note.
