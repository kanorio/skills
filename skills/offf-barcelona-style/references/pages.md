# Pages

The template is one HTML file with hash routes. Each view is a `[data-view]` element; the router shows one at a time and the corner wordmark, header and footer stay.

| Route | View | Kind |
|---|---|---|
| `#/` | home | home |
| `#/lineup` | speakers list with filters | directory |
| `#/speaker?id=<id>` | one speaker, filled from the lineup row | listing |
| `#/schedule` (`?day=thu`, `?type=workshop`) | sessions by day | events |
| `#/tickets` | passes, total bar, checkout | tickets |
| `#/about` | story and contact form | about |
| `#/community` | membership and sign-up | signup |
| `#/news` (`?cat=…`) | news cards with filter | blog |
| `#/post?id=<id>` | one article, filled from its card | post |
| `#/partners` | partner rows and logo grids | customers |
| `#/archive` | past editions with filters | gallery |
| `#/faq` | questions in groups | faq |
| anything else | 404 | 404 |

## Recipes

- **Festival or conference** (the sample): home, lineup, speaker, schedule, tickets, about, community, news, post, partners, archive, faq, 404.
- **Design studio or agency**: home (hero, numbered client table, colour blocks for services, news), a projects table in place of the lineup, a project page in place of the speaker page, about with contact, news, 404. Drop tickets and schedule.
- **School or course programme**: home, courses as the numbered table, a course page with the facts list, the schedule as the timetable, tickets as enrolment passes, faq, about.
- **Exhibition or museum season**: home, the archive as the main gallery, the schedule as the events list, tickets, about, news.
- **Open call or award**: the community view becomes the entry form; the archive holds past winners; the about block explains the rules.

## Section anatomy

- **Stack** (`.stack`): a run of `.g.layer` blocks, one screen each, pinned with `position: sticky`; on a pinned layer the block is about half a screen tall and the rest of the layer is clear; add `.white` to a layer that should cover the one below completely, `.photo` for a full-screen picture, and `.short` to a block that should keep its own height at the top of its layer.
- **Hero** (`#hero`): `svg.hero-art` with two `<image>` layers; the second is clipped by `#cut` (the wordmark path scaled to the frame, plus one vertical bar). The H1 sits bottom-left on a page-coloured panel, two lines: dates, then place.
- **Featured table**: a grey strip in `.a`, a black "All …" strip in `.b`, then `ol.ntable.ab` with ten rows. Each row is `span.n` (number and name) and `span.co` (place).
- **Colour section**: `.g.sec` > grey label strip + `.blk.s-<colour>` on `.ab` or `.bc`, with `.tall` (text at the bottom) and `.big` text. Alternate sides.
- **Arrow list**: `ul.blk.arrows` inside a colour section; each `li > a` holds the label, optional `small` date and the arrow.
- **Full-bleed picture**: `img.band`, between sections.
- **News row**: label strip and black strip, then `ul.g` with three `.card` items on `.a`, `.b` and `.c`.
- **Logo grid**: label strip in `.a`, `ul.lgrid.bc` with four `li` (caption `i`, mark and name).
- **Page head** (`.phead`): H1 in `.a`, two hand-broken lines. Leave `.c` empty at the top; the ticket box sits there.
- **Filter bar** (`.fbar`): search in `.a`, strip buttons with `data-panel` and `aria-controls` pointing at a `.chips` panel, a red `.clear`, then `p.count` (live) and an `.empty` block.
- **Lineup row**: `li` with `data-id`, `data-country`, `data-fields`, `data-img` (a key of `IMAGES`), `data-when` (`Day · Time · Room · Format`) and `data-bio`. The speaker page reads only these.
- **Speaker head** (`.sp-head`): back strip, H1, red chips, two black link strips in `.a`; bio in `.b`; the facts list (`dl.facts`) in `.c`; then the work strip (`#sp-works`, four pictures the script fills from `data-img` and the `WORKS` list) and the "More speakers" table.
- **Schedule** (`#sched`): `li.dayhead` pink strips and `li[data-day][data-type]` rows of time, title with speaker, format chip, room and a "Book" link.
- **Tickets**: `.tv-head` (H1 and notes), `.tcards` (one `article.tcard` per pass, `select[data-price][data-name]`), `#checkout` (order lines and form), `.totalbar` (sticky).
- **Article**: `img.po-band`, then the title column in `.a` and `.prose` in `.c`, with `.pgrid` for three square pictures.
- **Partner row** (`.prow`): caption and `.lbox` in `.a`, chips and a paragraph in `.b`.
- **Archive**: `.arch-side` (intro, two chip groups, count) in `.a`, `ul.agrid` with `li[data-type][data-year]` in `.bc`.
- **FAQ group** (`.faqg`): a coloured strip in `.a` and `<details>` rows in `.bc`.
- **Footer** (`#foot`): `.fa` wordmark and newsletter, `.fb` grey paragraph and address, `.fc` black links, then `.fstrips`.

## IDs and data the script uses

`#hero`, `#foot`, `#mark`, `#more`, `#more-btn`, `#menu`, `#menu-btn`, `#menu-close`, `#here`, `#theme-toggle`, `#lineup-list`, `#lu-q`, `#lu-countries`, `#lu-fields`, `#lu-clear`, `#lu-count`, `#lu-empty`, `#sp-name`, `#sp-tags`, `#sp-bio`, `#sp-from`, `#sp-facts`, `#sp-works`, `#sp-more`, `#sched`, `#sc-count`, `#sc-empty`, `#tcards`, `#t-total`, `#t-continue`, `#t-err`, `#checkout`, `#co-lines`, `#news-list`, `#news-empty`, `#po-img`, `#po-title`, `#po-meta`, `#po-ex`, `#arch-list`, `#ar-count`, `#ar-empty`. Forms use `data-form` and are followed by their `.ok` block; `data-echo` copies a field into the success text and `data-reset` starts again.
