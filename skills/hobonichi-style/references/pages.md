# Pages and sections

Every view in `assets/template.html` is a `<div data-view="name">`, reached by `#/name` links. In a framework project each view becomes a real route.

## Recipes by kind of site

Pick the closest recipe. Keep the order; drop rows the brief cannot fill. This style suits brands that publish something every day or week and sell a few things they make: reading first, shop second, both on the same shelves.

| Site | Views | Home sections, in order |
|---|---|---|
| Lifestyle, stationery or kitchenware brand with a daily read (the template) | home, reads, read, shop, product, bag, visit, letters, about, faq, legal, 404 | story band, ribbon, daily column with sidebar, reads row, shop row with one read inside, cream pick, rose favourites, mint places |
| Web magazine or newsletter with a small shop | home, reads, read, shop, product, bag, letters, about, legal, 404 | story band, daily column, two or three reads rows by kind, rose favourites, shop row, mint places if there are events |
| Zakka shop, ceramics or craft store that tells stories | home, shop, product, bag, reads, read, visit, about, faq, legal, 404 | story band about makers, ribbon, shop row with reads inside, cream pick, reads row, mint places |
| Maker, workshop or craft school | home, visit (as classes), reads (as journal), read, shop, product, bag, letters, about, legal, 404 | story band, column as the teacher's note, mint places with class rows, reads row, small shop row |
| Cafe, bakery or tea house with a journal | home, reads, read, visit, letters, about, legal, 404 | story band, daily column as "today's bake", mint places with hours, reads row, rose favourites (most loved recipes) |

## Page skeletons

Each kind of page has its own head; do not give every page the home page's band.

- **Home:** the header wears the story's tone over the band, then white shelves and pastel shelves alternate.
- **List pages (reads, shop):** a white page head with a ruled section head. The reads index opens with a tone band holding a short column; the shop opens with category tiles.
- **Series part (read):** no page head; a full-width cover in the series' tone, then a white sheet on a patterned table of the same tone.
- **Product:** a pale cream page with the gallery and buy column at the top, then white and pale blue bands below.
- **Paper pages (about, a single column):** a white sheet on a pale cream table with a pastel hero inside the sheet.
- **Info pages (visit, letters, faq, legal):** a white page head with a ruled section head; visit is one narrow column.
- **Bag:** the header keeps only the wordmark and tools.

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Header | `.site-header`, `.head`, `.brand`, `.tabs`, `.tools`, `.today[data-today]`, `.md`, `.dow`, `[data-count]`, `.search`, `#theme-toggle` | Sticky. Bold wordmark with the sun doodle, three or four tabs, the daily picture and today's date, bag, search, theme. On the home view (`[data-at="home"]`) the header takes `--band` until the page moves (`.scrolled` on the root), then turns white with a shadow and a butter underline. Two rows under 860px. |
| Story band | `.band[data-band][data-carousel]`, `.band-grid`, `.slides`, `.slide[data-tone]`, `.slide-text`, `.kicker`, `.dek`, `.slide-media`, `.band-ctrl`, `.long[data-step]`, `[data-counter]`, `.rail`, `[data-goto]` | Three to seven stories. Each slide: doodle, tag and part, H2 title, dek, square picture. The first story is butter (`sun`), the strongest first impression; then the tones change with each story. Without JavaScript only the first story shows. |
| Ribbon | `.ribbon`, `.ribbon-text`, `.ribbon-note`, `.ribbon-pics` | One promotion at a time: the name in handwriting, a year or short label in bold, one line, four pictures. |
| Daily column | `#margin`, `.today-grid`, `.margin`, `.margin-head`, `.margin-label`, `.byline`, `.margin-body`, `.margin-thanks`, `.signature`, `.margin-links`, `.pills`, `.pill.dark` | The date line, title and byline, two or three stanzas of four to seven short lines written with `<br>`, a thank-you line, a handwritten signature, two links, two small pills. |
| Sidebar | `.side`, `.studio`, `.studio-frame`, `.bubble`, `.avatar`, `.out-card`, `.out-inner`, `.when`, `.tag.now` | Dark studio cards (picture and a question of the day) and one tone card for something happening now. |
| Section head | `.shead`, `.icon`, `h2` or `h1`, `.note`, `.see-all` | Starts every list. One icon from the sprite, one pill at most. |
| Phone "Show more" | `.more-m`, `.btn.quiet` | Under each home list, shown only under 760px. |
| Row | `.row[data-row]`, `.round[data-prev]`, `.round[data-next]`, `.track`, `.track.one`, `.track.as-list`, `.track.as-grid-m`, `a.card` | Two rows deep by default (`.one` for a single row), 283px cards, three and a peek visible. Eight cards fill two rows of four columns. Phones: `as-list` turns reads into ruled rows, `as-grid-m` turns goods into two columns. |
| Card | `a.card`, `.thumb`, `.stamp`, `.stamp.is-date`, `.stamp.is-video`, `.stamp.is-read`, `.card-title`, `.card-dek`, `.upd` | Framed 283:150 picture with a stamp in the bottom-left corner, title, dek or an "Updated" date. |
| Pick shelf | `.pastel.cream`, `.pickup`, `.pill-label`, `.btn.warm` | One pick per week: a large pill label, title, two or three sentences, one outlined pill, one picture. |
| Favourites | `.pastel.rose`, `.track.one` | A single row of framed thumbnails with titles and "Updated" dates. No rank numerals. |
| Places | `.pastel.mint`, `.venues`, `.venue`, `.venue-head`, `.erow`, `.tag.now`, `.tag.soon` | One white card per venue: handwritten name, green pill to the visit view, one line, then event rows. "On now" is solid butter, "Coming up" solid blue. |
| Page head | `.page`, `.shead` with `h1`, `.lead` | Top of list and info views. |
| Reads band | `.short-band[data-tone]`, `.short-grid`, `.short-title`, `.short-lines`, `.pill.dark` | A title drawn in a speech bubble (sticky on desktop), a kicker with the writer's initials, a short column, a deep pill to earlier ones. Holds the view's H1 (visually hidden). |
| Reads index | `.chips[data-filter-for]`, `.chip[data-filter]`, `.grid4.lead2.as-list-m`, `[data-cat]`, `[data-empty]`, `[data-more]`, `[data-more-button]` | Grey pills filter by kind; `?cat=` presets one. The first two cards run two columns wide, then four across. Items with `data-cat="aside"` are interleaved goods shown under "All" only. Extra cards hide behind "Show more" and stay visible without JavaScript. |
| Shop hero | `.store-hero[data-carousel]`, `.slides`, `.hslide[data-tone]`, `.hero-text`, `.pill.white`, `.hero-rail`, `[data-goto]` | Three to six slides; the band takes the current slide's tone. Without JavaScript only the first slide shows. |
| Shop | `.cats`, `.cat`, `.utabs[data-kinds]`, `[data-kind]`, `.shop-grid`, `.filters[data-filters]`, `[data-clear]`, `[data-shown]`, `#sort`, `#shop-list`, `.sq`, `.maker`, `.price-s`, `[data-slot]` | Eight to twelve square tiles; category tiles link to `#/shop?cat=…`, which ticks that box, others may point at a product, a read or a workshop. Tabs show everything, reads or goods; boxes narrow by category; both combine. Sorting moves goods and keeps reads at `data-slot`. |
| Featured goods | `.pastel.rose.feature`, `.track.one`, `.sq`, `.count-s` | White cards with portrait pictures, maker, name, price and "1 / 4". |
| Series part | `.series[data-tone]`, `.cover`, `.cover-grid`, `.series-name`, `.sheet`, `.part-nav`, `.circle`, `.part-badge`, `.meta`, `.article-body`, `.talk`, `.who`, `.who.b`, `.pull`, `.inline-product`, `.to-be`, `.next-part`, `.parts`, `.share`, `.strip`, `.grid2` | The cover's title spans sit on solid blocks of `--mark` (the accent by default; set it per series). One pull quote and one inline product per part. |
| Product | `.pdp-page`, `.pdp`, `.gallery[data-gallery]`, `.thumbs`, `[data-thumb]`, `.stage`, `[data-main-img]`, `[data-gal]`, `[data-gal-count]`, `form[data-buy]#buy`, `.opt`, `.swatches`, `.swatch`, `.seg`, `.stepper`, `[data-qty]`, `[data-buy-main]`, `.warn`, `.anchors`, `.pdp-copy`, `.spec`, `.good`, `.buybar[data-buybar]` | Thumbnails and arrows change the picture; a cover choice shows its thumbnail; size and quantity change the price. The bottom bar appears once `[data-buy-main]` has scrolled above the screen. |
| Bag and checkout | `[data-bag-full]`, `[data-lines]`, `.line`, `.summary`, `.sums`, `[data-free-note]`, `[data-form="checkout"]`, `[data-bag-empty]`, `.btn.ring`, `.notes` | Lines are rendered from the `catalogue` in the script; pictures are copied from images on the page with the same `data-art`. A butter ring "Keep shopping" and notes marked with a reference mark. |
| Visit | `.flag-h`, `.elist`, `.erow`, `.access`, `.map`, `.info`, `#workshop`, `[data-form="booking"]` | One narrow column: picture, short lines, "On now" and "Coming up" lists on cream, getting here (a drawn map beside a table), a booking form. `#/visit?at=workshop` scrolls to the form. |
| Letters (contact) | `[data-form="letter"]`, `#l-topic`, `.check`, `.note-card` | Topic select, name, email, letter, a consent tick. `?topic=` presets the topic. |
| About | `.paper`, `.paper-sheet`, `.paper-hero`, `.paper-body`, `.mark-h`, `.short-lines`, `.people` | A white sheet on cream: a butter hero with the wordmark large and one bold sentence (the H1), then a narrow column of dotted subheads and short lines. |
| Help | `.acc.faq-group` | Groups of two or three questions. |
| Directory | `.directory`, `.tile` | Six links to everything the studio runs, each with a tone tile and a doodle. On every page. |
| Footer | `.site-footer`, `.foot-links`, `.post#newsletter`, `[data-form="newsletter"]`, `.btn.sun`, `.legal`, `.end` | Links, the newsletter row with a butter pill, a row of generic line icons and "Write to us", legal links separated by bars, the wordmark and copyright on the right. |
| 404 | `data-view="404"`, `.notfound` | The bird doodle, one H1 sentence, two buttons. |

## Routing and state

- Links that start with `#/` change the view; `?key=value` after the view name is passed to it (`#/reads?cat=kitchen`, `#/shop?cat=writing`, `#/letters?topic=story`, `#/visit?at=workshop`).
- Plain `#id` links scroll inside the page; if the target lives on another view (for example `#margin`), that view opens first. Every `[id]` keeps a scroll margin for the sticky header.
- The `titles` map in the script sets the document title per view, and `tabFor` keeps a tab underlined on views that belong to it (a series part under "Reads", the bag under "Shop").
- The read and product views stand for every read and every product in the sample. In a real build, make one page per item from data and point each card at its own page.
- In a framework project, replace the router with real routes and keep the same URLs where possible.
