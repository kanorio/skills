# Pages and sections

Every view in `assets/template.html` is a `<div data-view="name">`, reached by `#/name` links (`#/book?id=<id>`, `#/events?kind=<kind>`, `#/contact?topic=<topic>`). In a framework project each view becomes a real route. The home view sits on the blue canvas; every other view opens with a colour band on the white page. `#/book` is the exception: it opens as a sheet over the books view, which stays underneath (in a framework, an intercepted or modal route over the list).

## Recipes by kind of site

Pick the closest recipe. Keep the order; drop rows the brief cannot fill. Give each section one band colour (yellow, orange, green, blue, brown; grey only for legal pages) and list the sections in the drawer.

| Site | Nav (lowercase) | Views | The wall holds |
|---|---|---|---|
| Picture-book author, illustrator or small press (the template) | books, play, events, news, about the studio, for grown-ups, contact | home, books, book, bag, play, events, about, news, grown-ups, contact, privacy, 404 | one tile per book, a film, the game, events, the studio, the news |
| Children's bookshop | books, events, visit, about, help | home, books (with more chips: age, theme, new), book, bag, events (story times), about, grown-ups (as help), contact, privacy, 404 | new books, staff picks, story time, the shop, gift cards (as a placeholder until real) |
| Kindergarten, preschool or playgroup | our days, groups, visit, about, parents | home, books (as groups or rooms, with an age chip each), book (as one group: a day in pictures, times, ratio, fees), events (as open days and visits), about, grown-ups (as parents' FAQ), contact (with a "book a visit" topic), privacy, 404; drop bag and play | one tile per group or room, the garden, lunch, open day, the team (drawn), how to apply |
| Family café or play space | play, eat, parties, visit, about | home, books (as the menu or the play areas), events (as sessions and parties), bag (as a party booking request), about, grown-ups, contact, privacy, 404 | play areas, food, a party scene, opening hours, the newsletter |
| Children's goods or toy shop | shop, new, gifts, about, help | home, books (as products, chips for age and kind), book (as a product with views instead of pages), bag, about, grown-ups (as delivery and returns), contact, privacy, 404 | one tile per category or product, a film of how a toy works, gift wrapping |
| Kids' classes (art, music, swimming) | classes, timetable, teachers, about, parents | home, books (as classes), book (as one class: what you will make, ages, dates), events (as the timetable), about, grown-ups, contact, privacy, 404; drop bag or turn it into a booking request | one tile per class, a film, the next term, the teachers (drawn) |

Five to eight drawer links. Header, drawer, footer line, home, contact, privacy and 404 always ship. Long pages (a history, how it works, a founder's story) reuse the about view; dated posts reuse the news view.

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Header | `.site-head` (sticky, `.is-scrolled`), `.head-in`, `.brand`, `.logo`, `.word`, `.hbtn`, `[data-bag-count]`, `#theme-toggle`, `.menu-btn` | Badge logo and lowercase wordmark, then only small 6px buttons at every width: bag, theme, `menu`. White on inner pages; on the home view (`body[data-page="home"]`) transparent on the canvas with the badge hidden until you scroll, then a translucent blue bar. The wordmark hides below 360px; the logo link keeps its accessible name. |
| Drawer | `.scrim`, `nav.drawer#menu` (`.is-open`), `[data-menu-close]`, `.drawer-links`, `.drawer-round`, `.drawer-small` | A taupe panel from the right (420px, full width below 520px): `close`, five to eight lowercase links (the current section underlined), three round icon links, a small print line. The page behind is inert. Without JavaScript it shows as a taupe block of links above the footer. |
| Hero | `[data-view="home"].canvas`, `.hero`, `.hero-art`, `.display` | One drawing built from three to five symbols on a ground line and the lowercase brand name under it as the H1 (about 42px). Nothing else: no sentence, no buttons. |
| Wall | `.wall` (1440 wide), `.tile.c-<colour>`, `.tile.wide`, `.cap`, `.play`, `[data-film]` | Five columns, three on phones; 15 cells (two wide tiles and eleven square ones) fill both. Every tile is a link to a view or a film (`data-film`); one links to `#/books`. Neighbours never share a colour at either width. `--i` staggers the entrance. |
| Band | `.band.b-<colour>`, `.band-in`, `.lead`, `.band-note`, `.band-date`, `.band-art` | Lowercase H1, one short lead, then a translucent note (a line of text or a link to a section) or one control. Articles add the date under the H1. The drawing is any `#a-*` symbol; privacy has none. |
| Back button | `.backbar`, `.btn.soft.small.back` | Right under the band on long pages and articles: "back to the overview" with an orange chevron, linking to the parent view. |
| Search | `.search`, `[data-search]` | A white pill field in the books band; it filters by title and the book's `theme` words. |
| Filter head | `.list-head`, `[data-shelf-title]`, `.chips`, `.chip[data-age]`, `[data-events-title]`, `.chip[data-kind]` | A lowercase H2 with a live count ("all books (9)", "coming up (6)") and chips with `aria-pressed`. `?age=`, `?q=` and `?kind=` preselect. |
| Picks | `.picks`, `.pick-row` | A full-width grey section under the books band with a lowercase H2 and four bare covers (a season, a theme, new books). |
| Shelf | `.shelf` (`data-shelf`), `.book`, `.cover.c-<colour>`, `.cover-title`, `[data-empty]` | Rendered from `BOOKS` into five columns (three on tablets, one big cover per row on phones), each cover in a thin white frame with no text under it; the link's `aria-label` carries title, ages and price. The first five are written in the HTML for readers without JavaScript. The empty state has a drawing, one line and "show all books". |
| Book sheet | `data-view="book"`, `.sheet`, `.sheet-close`, `.reader`, `[data-pages]`, `.pg`, `.pg-art`, `[data-turn]`, `[data-page-label]`, `.sheet-info`, `#book-title`, `[data-b="title|blurb|price|ages|pages|format"]`, `.spec`, `[data-add]`, `[data-added]` | `?id=` picks a book. With JavaScript it is fixed over the books view on a yellow veil; the x, Escape and a click on the veil go back to `#/books` and keep the shelf's scroll and filters. The reader shows the cover, then three to eight sample pages; arrows and the arrow keys turn them. Without JavaScript it is an ordinary section. |
| Bag | `data-view="bag"`, `[data-lines]`, `.line`, `.qty`, `[data-qty]`, `[data-remove]`, `[data-bag-empty]`, `[data-checkout]`, `.sum`, `[data-subtotal]`, `[data-total]`, `data-form="order"`, `[data-address]` | Lines from the store wrapper (`tumbletree-bag`). The form is an order request: name, email, post or collect (collect hides the address), success panel. Connect a real checkout before taking money. |
| Memory game | `data-view="play"`, `.game-head`, `[data-status]`, `[data-new-game]`, `.memory` (`data-memory`), `.mcard`, `.face.front`, `.face.rear`, `[data-win]`, `[data-win-text]` | Six pairs from `PAIRS` in the script, shuffled each game, two cards at a time, a live status line and a win panel. Without JavaScript the six pictures show face up. |
| Films | `.films`, `.tile.wide[data-film]`, `.film` (`data-film-dialog`), `[data-stage]`, `[data-mover]`, `[data-ground]`, `[data-caption]` | `FILMS` holds a title, a drawing, a stage colour and caption lines. Replace the drawn scene with `<video controls>` and a captions track when the brand has real films. |
| Events | `.events` (`data-events`), `.event.card[data-kind]`, `.date.c-<colour>`, `.act`, `.seats`, `[data-book-event]`, `[data-events-empty]` | Written in the HTML (no data array). "book a seat" scrolls to `#booking`, preselects the event and focuses the name field. |
| Booking | `#booking`, `.form-grid`, `data-form="booking"`, `.side` | Event, grown-up's name, email, children coming, an optional note; a side card with where, cost and rules. |
| Long page | `data-view="about"`, `.col`, `.toc`, `.sub`, `.quote`, `.frames`, `.frame` | A 925px column: a grey table of contents with numbered orange links to the parts (`#part-*`), lowercase H2 parts (`.sub`, 24px), plain paragraphs, one centred quote between grey rules, a row of three framed drawings; then three card links. |
| News article | `data-view="news"`, `.band-date`, `.backbar`, `.col`, `.big-cover`, `#letter`, `.letter` | An orange band with the date and a note linking to the letter, the back button, the text with orange links, one big cover, and the newsletter card at the end. |
| Card links | `.links`, `.card-link`, `i-go` icon | Three pale grey cards linking to other views, each with an orange circled arrow. |
| FAQ | `.faq`, `details`, `summary` | Four to eight questions grown-ups ask; the arrow turns when open. The first may start open. |
| Contact | `data-form="contact"`, `.opts`, `.opt`, `.side` | Topic pills (`?topic=` preselects), name, email, message (10 characters at least), success panel; a side card with address, hours, email, phone. |
| Privacy | `data-view="privacy"`, `.prose` | A grey band without a drawing, then plain headed paragraphs. Sample text until the owner supplies their own. |
| 404 | `data-view="404"`, `.lost` | An orange band with a lost drawing, a "back to the wall" button, three card links. |
| Newsletter | `#letter`, `.letter-form` (`data-form="newsletter"`) | A grey card at the end of the news view: lowercase H2, one line, an email field and "sign up", then a success line. |
| Footer | `.site-foot`, `.foot-in` | One muted line at the bottom right: privacy, contact, the copyright. White on the home canvas. No logo, columns or forms. |

## Forms

Every form carries `data-form="<kind>"` and `novalidate`; fields that need checking have `required`, the right `type` and an `aria-describedby` pointing at a `.err` paragraph that reserves one line. The script validates on blur (only once something was typed) and on the submit button's click, focuses the first problem, then hides the form and shows `[data-success="<kind>"]`, echoing the first name into `[data-echo="name"]`. Nothing is sent: connect a real endpoint before launch.
