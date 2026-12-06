# Pages

## Recipes

Pick the closest recipe, keep the order of sections inside each view, and drop views the brief cannot fill. Header, drawer, letters band, footer, home and 404 always ship.

| Site | Views |
|---|---|
| Seaside or country hotel (the sample) | home, rooms, room, dining, bathing-club, experiences, story, gallery, weddings, bottega, contact, book, legal, 404 |
| Small guesthouse or B&B | home, rooms, room, dining (breakfast), story, gallery, contact, book, legal, 404 |
| Beach club or lido without rooms | home, bathing-club (as the main page), dining, experiences, gallery, bottega, contact, book (as a sunbed request), legal, 404 |
| Wedding or event estate | home, weddings, rooms (as places to stay nearby), dining, gallery, story, contact, legal, 404 |
| Family-run restaurant with rooms | home, dining, rooms, room, story, bottega (gift cards), contact, book, legal, 404 |

Routes are hash routes (`#/rooms`, `#/room?id=sea-room`, `#/contact?at=write&topic=experience`). `at=<id>` scrolls to a section; unknown routes show the 404 view. Each view has an entry in `titles`; `parentOf` marks the room page as part of Rooms in the drawer.

## Shared parts

- **Header** `header.top`: `#menu-open` burger, `.dates-btn` (desktop) toggling `#dates`, `.brand` wordmark, `.langs`, `#theme-toggle`, `.dates-btn.m` (phones), `.btn-book`, and the `.tab` with the seal.
- **Drawer** `dialog#menu.drawer`: `.drawer-head` (seal and close), `.drawer-langs` (phones), `.drawer-nav` (current link gets `aria-current="page"`), `.drawer-also`.
- **Inner hero** `section.hero.titled`: `style="--pic: var(--img-<key>)"` (the no-JS background), one `<img data-img>`, then `.hero-title` with `ol.crumbs` and a script `h1` that fits one line; `data-cycle="key key"` adds round arrows that step through those pictures.
- **Title band** `section.title-band` (gallery, shop, contacts): blush, `ol.crumbs`, a large red script `h1`, a `.lead` paragraph and optional centred `.filters.center`; no photograph.
- **Letters band** `section.letters`: three columns (useful links, follow icons, the letters form `data-form="letters"`).
- **Footer** `footer.stripes`: `.wm-sm` wordmark, `.tag`, `nav.rule`, address, `.fine`.
- **Phone extras** `.book-bar` (the fixed Book bar) and `.tab-m` (the shop badge floating above it); both carry `data-capture-hide`, and the header `.tab` is hidden on phones.
- **News card** `aside#postcard`: a `.print` (4 : 5), `.note-k`, `.note-name` and one line with a link; shown on home until closed (`store` key `<brand>-postcard`).

## Home (`#/`)

1. `section.hero`: a full-screen photograph with no text (the `h1` is `.sr-only`). Choose the one picture that says "summer here".
2. `.intro.script`: two short handwritten paragraphs, centred, 40 to 70 words in all.
3. `.collage`: two `.pair`s, the second `.flip`. Each figure is a linked `.print` and a `.cap` (bold capital name, one line, one or two outlined buttons). One figure per pair has `.lift`.
4. `.seam` with `.stamp-lg`.
5. `section.band.white`: `.eyebrow`, a script `h2`, and `.trio` of three portrait pictures with captions linking to the club, experiences and the shop.

## Rooms (`#/rooms`) and room (`#/room?id=<id>`)

- Rooms: hero (cycling the room pictures), a `.narrow` note in script plus prose (which side of the house each room faces), `.filters` (`data-filter`: all, sea, garden, suite) with `[data-count="rooms"]` and `[data-empty="rooms"]`, then `ul.cards#room-list` filled from `ROOMS` (the static list inside is the no-JS fallback).
- Room: hero whose image, title and `data-cycle` come from `fillRoom()` (`data-room="img|name|title|lede|text|facts|pic1|pic2|book"`), a `.two.block` with the facts in `.hairs` beside the description, a `.collage` of two more prints, `.two` lists "In every room" and "On request", a white `.reserve` band with "Your stay" and Book, and "Other ways to stay" (`#room-more`, two cards).

## Dining (`#/dining`)

Hero, a centred `.narrow.prose`, `#menu-card` with a script heading, `.tabs` (lunch, dinner, cellar) and `.panel`s of `.hairs .row` filled from `MENUS`, then a white band with `.two` lists: hours and the bar.

## Bathing club (`#/bathing-club`)

Hero, a centred introduction, a `.collage` pair (the upper deck and the towel hut), then `#salt-room`: a white band with a script heading, `.filters` (`data-treat`: all, body, face, hands) and `.hairs#treat-list` from `TREATMENTS` (minutes and price).

## Experiences (`#/experiences`)

Hero, a centred introduction, `.filters` (`data-exp`: all, water, land, kids) with count and empty note, `ul.cards#exp-list` from `EXPERIENCES` (time line as `.meta`, an "Ask the desk" button that opens the contact form with `topic=experience`).

## Story (`#/story`)

Hero, `ul.years` (a dated list: the year in red script beside a short paragraph, hairlines between), a `.strip.bw` of four small square black-and-white prints with a photographer credit, the seam with the seal, and a white band explaining the name in three sentences.

## Gallery (`#/gallery`)

A `.title-band` (crumbs, "Gallery" in large red script, a lead line, centred `.filters` with `data-pic`: all, rooms, sea, table, house, and a count), then `div.masonry#pic-grid`: three staggered columns (two below 1024px, one below 600px) of large framed prints, each a button opening `dialog#lightbox` (`#lb-img`, `#lb-cap`, previous and next with `data-lb`, arrow keys). `PICS` gives each picture its ratio (`r`) and whether it is black and white (`bw`).

## Weddings (`#/weddings`)

Hero (cycling two pictures), a centred introduction, `.two.block` with places (`.hairs`, capacity on the right) and "Good to know", then `#enquire`: the wedding form (`data-form="wedding"`: names, email, date within the season, guests 10–140, place, note) and its success panel.

## Shop (`#/bottega`)

A `.title-band` with the shop's introduction, a `.filters` status line with `#bag-count`, `ul.cards#shop-list` from `PRODUCTS` (Add to bag toggles `aria-pressed`), then `#gift`: `.chips` of amounts (radio), recipient, email, note, success.

## Contact (`#/contact`)

A `.title-band` with one line on the journey, `.two.block` with `.map` (an inline SVG sketch of the coast, roads and the hotel with typewriter labels) beside the address, phone, email and "Getting here" (`.hairs`), then `#write`: the contact form (`data-form="contact"`: name, email, phone with `pattern`, topic, message) and success. `?topic=` preselects the topic.

## Book (`#/book`)

`.book-head` (seal and wordmark centred), then `form.book-grid`: left `.sheet` with `.cal-top` (earlier and later months), `#months` (two months; one on phones), `.cal-legend`; right `.sheet.choices` with arrival and departure outputs, date fields (`min`, `max`, `data-after`), room select (filled from `ROOMS`), adults and children, name, email, an optional code with `pattern`, the red request button and `#book-sum`. `?room=<id>` preselects the room. Success echoes nights, room, dates and email.

## Legal, 404

- Legal: one `.prose` column with privacy, bookings and `#languages`.
- 404: the seal, a centred script line, one sentence and a button back home.
