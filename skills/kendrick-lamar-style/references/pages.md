# Pages and sections

Every view in `assets/template.html` is a `<div data-view="name">`, reached by `#/name` links. `#/records/<slug>` opens the record view, `#/store/<slug>` the item view and `#/notes/<slug>` the note view. Views with `class="folder"` sit on the white desk surface; views with `class="file"` are black. In a framework project each view becomes a real route.

## Recipes by kind of site

Pick the closest recipe. The desk holds three to five things: a folder for each section that holds many things, at most one document and at most one picture. The three header words carry the main sections, the menu word the parts of one section, and the footer line the single pages.

| Site | Header words (left, centre menu, right) | Folders (white) | Files (black) | On the desk |
|---|---|---|---|---|
| Musician or band (the template) | records, store with its kinds, shows | records, store, notes | record, item, note (text, one picture or one paper sheet), shows, about, contact, the letter, legal, 404 | records (ink, no label), shows (grey, no label), notes (yellow, labelled), the newest cover, the letter |
| Design studio or illustrator | work, studio with about and contact, journal | work (as `records`: project squares, kinds as filter words), journal (as `notes`) | project (as `record`: one picture, a short text, credits in place of tracks), post, about, contact, legal, 404 | work, journal (yellow), the newest project's picture, about |
| Photographer or film maker | series, prints with sizes, screenings | series or films (squares of stills) | one series (picture-only notes, one per still), screenings (as `shows`), about, contact, legal, 404 | series, screenings, one still, contact |
| Writer, poet or small press | books, shop with its kinds, readings | books (squares of covers), notes | book (cover, blurb, contents in place of tracks), a typed page (paper note), readings (as `shows`), the letter, contact | books, notes (yellow), the newest cover, the letter |
| Small label or shop of a few things | releases, store with its kinds, about | releases or products | release or item, about, contact, legal | releases, store (yellow), one cover |
| Creator with a newsletter and talks | notes, talks, the letter | notes | note, talks (as `shows`), about, the letter, contact | notes (yellow), talks, the letter |

For one person, write in the first person and sign notes with initials. For a studio, write "we" and sign with the studio's short name.

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Header | `.bar`, `.w`, `.dd`, `#store-open`, `#store-menu` (`.drop`), `.bar-end`, `#theme-toggle` | Three muted words: one at the left edge, the menu word in the centre, one at the right edge followed by the theme toggle. Same on phones. The menu word is a link to the whole section (so it works without JavaScript) that the script turns into a button with `aria-expanded`; its panel lists three to five links. Away from the desk the script adds `sub` to the root and only the toggle stays, at the top right. |
| Desk | `.desk`, `.it` with `--x`, `--y`, `--mx`, `--my`, `.fd` with `.fd-ink`, `.fd-grey`, `.fd-yellow`, `.fd-paper`, `.doc`, `.lab`, `data-lightbox`, `#lightbox` | Three to five `<a class="it" draggable="false">`: an icon (`<svg class="px fd fd-yellow"><use href="#i-folder"/></svg>` or `<svg class="px doc"><use href="#i-doc"/></svg>`) or one 84px picture, then an optional `<span class="lab">label</span>`. Unlabelled items need `aria-label`. Positions are percentages; check them at 1440, 1024, 768 and 390 so no two items touch. The picture carries `data-lightbox`; its `href` is where it goes without JavaScript. A dragged item gets `.picked` (a dotted box) until the empty desk is clicked. The H1 is `.sr-only`. |
| Folder head | `.fbar`, `.back`, `[data-count]`, `.fhead`, `.lede` | Back arrow to the desk and a live 10px count ("8 items"; the unit word is read from the markup and pluralised); the folder icon at 1x beside the H1; one lede sentence in muted. |
| Filter words | `.tools`, `.chips[data-filter="<view>"][data-param]`, `button[data-value]`, `.seg button[data-mode]`, `[data-empty]`, `[data-reset]` | One group per folder. Each item carries `data-k` with exactly one value; counts are added by the script. `?kind=` (or `?region=` on shows) preselects. The records folder also switches between icons and a list (`?view=list`, remembered). |
| Icon grid | `.grid[data-group]`, `li[data-k][data-slug]`, `.t`, `.m`, `.out`, `.as-list` | An 84px square picture, the name under it, one 10px muted line (kind and year, or the price). Sold-out items strike the price. |
| Rows | `.rows[data-group]`, `.row`, `.d`, `.t`, `.k`; shows add `.c`, `details`, `.more`, `.k.out` | Date, title (or city and venue), kind or status. Notes link to their file; shows open in place. |
| Shows file | `data-view="shows" class="file"`, `.col.wide`, `.notify`, `[data-form="notify"]`, `.inline`, `[data-success="notify"]` | A black page: back arrow and the date the list was last changed, the title with its count, filter words, the rows, then city and email and the button. |
| Record file | `[data-r="…"]`: date, cover, title, meta, note, tracks, credits, buy, next, next-t | Filled from the folder tile (title, cover, kind) and `RECORDS` (date, tracks, note, credits, store slugs). Minutes and track count are computed. `buy` links to store items by slug as bare words with arrows and hides when there are none. |
| Item file | `[data-i="…"]`: kind, img, name, price, desc, opt-label, opts, add, facts; `[data-form="bag"]`, `.opt`, `.qty`, `[data-step]`, `[data-added]` | Filled from the store tile (name, picture, price, kind, `data-out`) and `ITEMS` (option label, options with stock, description, facts). A single in-stock option is preselected; when nothing is in stock the button reads "sold out". "Add to bag" only counts: a real cart needs a backend. |
| Note file | `[data-n="…"]`: date, title, body, paper, paper-img, fig, img, cap, sig, next, next-t; `.prose`, `.pic`, `.pic.solo`, `.paper`, `.sig` | Filled from the notes row and `NOTES`. Three shapes: text with an optional 210px picture and the signature; `solo: true`, one picture 300px wide and nothing else; `paper: "images/…"`, one line and a typed sheet in a frame up to 900px. The first note's body and picture are written in the page so it reads without JavaScript. Picture paths in `NOTES` are full quoted strings. |
| About, contact, the letter | `.col`, `.facts`, `[data-form="contact"]`, `[data-form="letter"]`, `.radios`, `.check`, `[data-success]`, `[data-echo]`, `[data-again]` | Plain text in the column; contact has name, email, topic (`?topic=`), a message of 20 characters or more and an optional letter tick; the letter has email, an optional first name and how often. Success panels repeat what was sent. |
| Legal and 404 | `data-view="legal"` with `#privacy` and `#terms`, `data-view="404"` | Legal is one file with two h2 sections. The 404 says "file not found", one sentence and two bare words with arrows. |
| Footer | `.foot` | One line of slash-separated words to the single pages, only on the desk. |

## Routing and state

- `#/records?kind=album&view=list`, `#/store?kind=cloth`, `#/notes?kind=road`, `#/shows?region=asia` preselect the filter (and the layout). Unknown values fall back to everything. The menu panel's links use the same queries.
- `#/records/<slug>` must match a `li[data-slug]` in `#records-list` and a key in `RECORDS`; the same goes for the store (`ITEMS`) and notes (`NOTES`, except the first note). Anything else, including `#/record` without a slug, shows the 404 view.
- `titles` sets the document title per view; record, item and note titles are set when they render. `PARENT` keeps the right header word current on child views. Update both when you add or rename views.
- Views change at once, with no transition. Drag positions on the desk are not stored.
- If the script throws, it removes the `js` class and every view shows in order, as without JavaScript. Keep that guard when you change the script, and keep the helper names `one()` and `all()`.
- In a framework project, give each record, item and note a real URL, render folders on the server, keep filters as query parameters, and keep the dragging as a small client-side component on the desk only.
