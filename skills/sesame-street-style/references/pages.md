# Pages and sections

Every view in `assets/template.html` is a `<div data-view="name">`, reached by `#/name` links. In a framework project each view becomes a real route. Kids' views sit on a saturated `.canvas`; grown-ups views carry the `grey` class and hold white panels.

## Recipes by kind of site

Pick the closest recipe. Keep the order; drop rows the brief cannot fill. Give every kids' section its own colour (sky, orange, magenta, purple, red) and keep the home page yellow.

| Site | Header pills | Views | Home sections, in order |
|---|---|---|---|
| Play studio or children's club with an online playroom (the template) | Games, Stories, Make, Friends, Favourites | home, games, play, stories, story, make, friends, favourites, search, grownups, timetable, book, about, contact, privacy, 404 | mosaic on the canvas, promo split, shelves, made-at strip |
| Picture-book or children's publisher | Books, Read along, Activities, Characters, Favourites | home, stories (as books), story (as a sample read), make (as printables), friends (as the characters' street), favourites, search, grownups (as "for parents and teachers"), about, contact, privacy, 404 | mosaic of new books, a split for school visits, shelves of new books, events and resources |
| Children's museum or science centre | Explore, Watch, Make, Visit | home, games (as exhibits or online activities), play, stories (as videos or tours), make, grownups (as "plan a visit"), timetable (as opening hours and events), book (as tickets or group visits), about, contact, privacy, 404 | mosaic of what's on, a visit split, shelves of events |
| Art, music or dance classes for kids | Classes, Watch, Make, Teachers | home, make (as projects), stories (as short videos), friends (as teachers drawn as characters), grownups, timetable, book, about, contact, privacy, 404 | mosaic of projects, grown-ups split, shelves of terms and workshops |
| Family events or a kids' festival | Activities, Stage, Make, Meet | home, games (as activities), story (as the programme for one day), make, grownups (as tickets and info), timetable (as the schedule), book (as tickets), contact, privacy, 404 | mosaic of highlights, a tickets split, shelves of days |
| Educational app or learning games | Games, Stories, Make, Friends, Favourites | home, games, play, stories, story, make, friends, favourites, search, grownups (as "for parents" with plans and safety), contact, privacy, 404 | mosaic, a parents split, shelves of what children practise |

Two to five pills. Labels show from 1320px; below that the pills are round icons, and below 640px they take their own row.

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Header | `.site-header`, `.head-row`, `.brand`, `.pills`, `.pill.c-<colour>`, `.head-end`, `.head-link`, `.head-sep`, `[data-drawer-open]`, `#theme-toggle` | Wordmark with the shape mark, two to five pills (icon plus label), then the uppercase links: one shortcut (`.head-link.classes`, hidden below 900px), a divider, the GROWN-UPS ≡ button and the theme toggle. The current pill gets `aria-current="page"` and its tail. |
| Drawer | `.drawer-shade` (`data-drawer-shade`), `.drawer` (`data-drawer`, `role="dialog"`), `.drawer-top`, `.search-pill` (`data-search-form`), `.close-btn.red` (`data-drawer-close`), `.drawer-list`, `.btn-grey` | Search pill and red ✕ on top, every grown-ups page as a row with a chevron, one grey pill at the bottom. Hidden until opened; the footer repeats the links for pages without JavaScript. |
| Canvas | `.canvas`, `.cv-sky`, `.cv-orange`, `.cv-magenta`, `.cv-purple`, `.cv-red` (yellow without a modifier) | Full-bleed saturated colour with confetti from `::before`. One canvas per kids' view. |
| Band | `.band`, `.band-row` (`data-who-filter="game"` or `"story"`), `.who` (`data-who`), `.face.all` | Built by the script from the `friends` map for games and stories alike ("everyone" star plus one small portrait each, names visually hidden). `aria-pressed`; `?who=` preselects. Hidden when it has no buttons. |
| Tile grid | `.grid`, `.grid-lead` (`data-list="game"`, `"make"`, `"story"`, `"fav"`, `"search"`), `.tile`, `.is-lead`, `.tile-art`, `.art.t-<tint>`, `.tile-name`, `.badge.c-<colour>`, `.flag`, `[data-empty]`, `[data-count]` | The script renders every tile from the `activities` and `stories` arrays; the first few are in the HTML so the page reads without JavaScript. The first visible tile of a `.grid-lead` gets `.is-lead` (two columns, two rows). The count is visually hidden but announced. |
| Home mosaic | `.mosaic`, `.tile.big`, `.round-tile` | One big tile over two rows, two tiles and two round portraits with badges linking to friends. On phones the tiles stack and the portraits sit two to a row. |
| Promo split | `.promo-split`, `.h-green`, `.lead`, `.circle-art` | Light green H2, a grey lead, a green pill and an outline pill, a round picture. |
| Shelves | `.shelves-band`, `.shelves`, `.shelf` (`data-shelf`), `.shelf-head`, `.dots` (`data-dots`), `.shelf-track` (`data-track`), `.promo`, `.promo-word` | Three small carousels on the grey band; each slide is a promo picture with a two-word title. Dots are built by the script and scroll the track; swiping works without it. |
| Player strip | `.strip.c-<colour>` (`data-play-strip`), `.strip-row`, `.strip-title`, `.strip-btn` (`data-info-toggle`, `data-fav`), `.close-btn` (`data-play-back`, `data-close`) | Title in light white type, ⓘ (games only) and a heart, then the round ✕. The strip takes the section fill. While play or story is open, `:root.is-player` hides the site header so the player reads as a full-screen layer; the header stays in the page (with the theme toggle) and comes back on every other view. The ✕ links to the list, and with JavaScript returns to the page the player was opened from. |
| Info panel | `.info-panel` (`data-info`, `#play-info`), `[data-play-about]`, `[data-play-ages]`, `[data-play-mins]` | What the activity practises, ages and length, for grown-ups. Open without JavaScript; closed until ⓘ is tapped with it. |
| Stage row | `.stage-row`, `.side-arrow` (`data-step` on play, `data-turn` on story), `.stage`, `.stage-inner` | Big white chevrons straight on the colour either side of the framed stage, with a thin ink halo; on phones they go under it. On play they link to the previous and next activity of the same kind; on story they turn pages. |
| Play (one activity) | `data-view="play"`, `[data-play-canvas]`, `[data-play-title]`, `[data-stage="match"]`, `[data-shadow]`, `[data-prompt]`, `[data-stars]`, `[data-options]`, `[data-replay]`, `[data-stage="paint"]`, `[data-paint]`, `[data-part]`, `.palette`, `[data-clear]`, `[data-more]` | `?id=` picks an entry from `activities`. `kind: "game"` shows the shadow-matching game on the sky canvas; `kind: "make"` shows the colour-in on the magenta canvas. "More to play" lists four, same kind first. |
| Story reader | `data-view="story"`, `[data-story-title]`, `.pages` (`data-pages`), `.page`, `[data-book-nav]`, `[data-dots-pages]`, `[data-page-label]`, `[data-more-stories]` | `?id=` picks an entry from `stories`; each page is `[art, friends, text, tint]`. One page at a time with the side arrows, dots, a tap on the page and the arrow keys. Without JavaScript every page of the first story shows. |
| Friends street | `.scene-scroll`, `.scene` (`data-scene`), `.scene-art`, `.spot` (`data-spot`), `.spot-tag`, `.friend-cards`, `.friend.c-<colour>[id]`, `.is-picked` | One wide SVG scene with the cast standing in it; a transparent round button sits over each friend and shows a name tag. Tapping picks and scrolls to their card. On narrow screens the scene scrolls sideways inside itself. `?at=<id>` picks a friend. |
| Favourites | `data-view="favourites"`, `.fav-hero` (`data-fav-empty`), `.heart-ring`, `[data-fav-full]`, `[data-list="fav"]` | The red canvas. Saved ids live under the `puddlejump-favs` key through the `store` wrapper. |
| Search | `data-view="search"`, `.title-row`, `.search-pill` (`data-search-form`, `[data-search-input]`), `.kinds` (`data-kinds`, `[data-n]`), `[data-result-line]`, `[data-list="search"]`, `[data-search-empty]` | `?q=` and `?kind=` drive it; matches titles, the grown-ups note and friends' names. |
| Banner | `.banner` (green) or `.banner.c-<colour>`, `.banner-row`, `.banner-cast` | Light white title, one line, two friends cut off by the bottom edge. |
| Title band | `.title-band`, `.title-row`, `.filter-by` | A white band above the grey page: light title left, a select or search pill right. |
| Panel | `.panel`, `.panel-title`, `.lead`, `.eyebrow` | White block with 4px corners on the grey page. |
| Topic and cards | `.topic`, `.topic-head`, `.tick-circle`, `.cards`, `.card`, `.card-body`, `.card-meta`, `.price` | Green check circle and light green heading; cards with a framed picture and badge, name, line, meta, price and a small Book pill linking to `#/book?class=<id>`. |
| Ticks | `.split`, `.ticks` | A heading on the left, four ticked facts on the right: safety, group size, ads and data. Only facts the owner confirms. |
| FAQ | `.faq`, `details`, `summary` | Four to eight questions, separated by thin lines inside a panel. |
| Timetable | `.filter-by select` (`data-day-filter`), `.slots` (`data-slots`), `.slot.c-<colour>` (`data-day`), `.spaces`, `.spaces.full` | One row per session; the select filters it, `?day=` preselects, Sunday shows the empty state. Book pills link to `#/book?class=<id>&day=<day>`. |
| Booking form | `.form-split`, `.form`, `[data-form="booking"]`, `.field`, `.field.half`, `.age-pick`, `.check`, `[data-success="booking"]`, `[data-echo]`, `.side` | Grown-up's name and email, child's first name, optional phone, age buttons, class and day selects (preselected from the URL), notes, consent. The side column says what to expect, with an outline pill to contact. |
| Contact form | `[data-form="contact"]`, `#c-topic`, `[data-success="contact"]` | Name, email, topic, message; `?topic=` preselects. Contact details in the side column. |
| About | `.banner.c-purple`, `.points`, `.point`, `.team`, `.person`, `.initials` | Banner, three values with the friends' portraits, teachers as initials circles. |
| Privacy | `.panel`, `.eyebrow`, `.prose` | Plain headings and paragraphs: what is collected, what the games do, how long data is kept, how to ask. |
| 404 | `data-view="404"`, `.notfound`, `.oops` | Grey page, a white panel with big multicolour letters (one section colour each), one line, a green pill home and an outline pill to the games. |
| Footer | `.site-footer`, `.made`, `.made-by`, `.foot-main`, `.foot-grid`, `.foot-bottom` | White "made at" strip with the safety line, then the green footer: wordmark, a line and `.social` (white circles with solid glyphs; point them at the owner's real accounts or keep them on the contact view), three link columns with uppercase heads, `.foot-promos` (two white-framed `.foot-promo` cards), the legal line. |

## Routing and state

- Links that start with `#/` change the view; `?key=value` after the view name is passed to it (`#/play?id=shadow-match`, `#/games?who=pim`, `#/book?class=shape-lab&day=thu`, `#/search?q=pim&kind=story`).
- `at=<id>` scrolls to that section of the view after it opens.
- The `titles` map sets the document title per view; play, story and search titles come from their data. `sectionOf` decides which pill lights up; views not listed belong to the grown-ups area and light the matching drawer row and header link instead.
- In a framework project, replace the router with real routes, keep the same URLs where possible, and turn the `activities` and `stories` arrays into content (one route per activity and per story). Favourites can move to the user's account when there is one.
