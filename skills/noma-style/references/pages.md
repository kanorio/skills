# Pages and sections

Every view in `assets/template.html` is an element with `data-view="name"`, reached by `#/name` links. Views that open with a picture carry `data-over`, which lets the header sit on that picture. In a framework project each view becomes a real route.

## Recipes by kind of site

Pick the closest recipe. Keep the order; drop rows the brief cannot fill.

| Site | Views | Home sections, in order |
|---|---|---|
| Restaurant with a garden or a seasonal menu (the template) | home, menu, reservations, gatherings, pantry, product, journal, note, about, careers, visit, faq, privacy, terms, 404 | hero with booking link, strip, two tiles, letter, slider, the year, wide picture |
| Chef's table, supper club or tasting counter | home, menu, reservations (seats and dates), gatherings (as dinners), journal, about, visit, faq, 404 | hero, strip, two tiles (the counter, the next dinner), letter, wide picture |
| Bakery, café or wine bar with a shop | home, menu, pantry, product, visit, about, journal, faq, 404 | hero (opening hours as the title), strip, two tiles (the counter, the shop), letter, the year (as what is baked when) |
| Farm, market garden or vineyard | home, gatherings (as farm days and tastings), pantry (as the farm shop), product, journal, about, visit, faq, 404 | hero, strip, two tiles, letter, the year, wide picture |
| Cookery school or food workshop | home, gatherings (as classes), reservations (as booking a place), journal, about, visit, faq, 404 | hero, strip, two tiles (two classes), letter, wide picture |
| Producer of ferments, preserves, coffee or tea | home, pantry, product, journal, about, visit, faq, 404 | hero (the place things come from), strip, two tiles (two products), letter, the year (the harvest calendar) |
| Hotel or inn with a restaurant at its heart | home, menu, reservations (rooms and tables), about, visit, journal, faq, 404 | hero, strip, two tiles (the room, the table), letter, wide picture |

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Header | `.site-header#top`, `.header-inner` (grid, links on the 60% line), `.brand`, `.nav`, `.header-end`, `#theme-toggle`, `#menu-open` | Wordmark, one or two serif links (the booking page first), the toggle and the menu button. Absolute, not sticky: white on views with `data-over`, ink (`.solid`) on the others, no rule under it. `fitNav()` adds `.compact` when the links do not fit; below 900px they are hidden. Every page is also in the sheet. |
| Menu sheet | `dialog#sheet.sheet`, `.sheet-inner`, `.brand`, `.sheet-photo`, `.sheet-links` (two `ul` groups), `#menu-close`, `.sheet-foot` | Paper, every page in one 30px serif column on the header's link line, a tall photograph between the wordmark and the links, the place and days at the lower left. Phones: no photograph, 24px links. Links close it. |
| Hero | `.hero.on-photo`, `img` with `--pos`, `.hero-copy`, `.display`, `.btn-line.big` | One picture 80% of the screen high, a one-line 36px H1 (place and season), the 30px outlined booking box. |
| Photo head | `.photo-head.on-photo`, `.head-copy`, `.h1`, optional `.btn-line.big` | Menu, reservations, gatherings, pantry, about, careers. The same height as the hero, one 36px title at the lower left, an outlined box when the page has one main action. Explaining sentences go under the picture as a `.statement`. |
| Page head | `.page-head`, `.h1`, `.lead` | Journal, visit, FAQ, legal. A 36px title under the header; top padding includes the header height. |
| Statement | `.statement` | One centred 30–36px sentence under a photo head. |
| Labelled row | `.labelled`, `.lab`, `.lab-meta`, `.txt`, `.media`, `.no-media`, `.wide-col` | The inner-page building block: a small label left, narrow text, a picture to the right edge; or a label and a list. Stack several for a long page. |
| Strip | `#signup.strip`, `.strip-inner`, `.strip-toggle`, `.strip-open`, `#n-form[data-form="newsletter"]`, `[data-success="newsletter"]` | One line until opened (`.open`); then email (required), name, consent tick (required) and a filled Submit in the same band. Phones show a filled Subscribe beside the line. Without JavaScript the form shows. `#/?at=signup` opens it. |
| Slider | `.slides-sec`, `[data-slides]`, `.slide`, `.slide-title`, `.slide-nav`, `[data-slide]` | Two to five features. The next picture shows at the right; only the current caption is visible; arrows move one picture and disable at the ends. Never automatic. |
| Duo | `.duo`, `a.tile.card`, `.tile-copy`, `.h3`, `.slink` | Exactly two tiles. With one, use a wide picture instead; with three or more, use cards. |
| Letter | `.letter`, `.ph.r45`, `.letter-copy`, `.sign` | A short H2, "Friends,", three or four short paragraphs, a team signature. Reused on about. |
| The year | `.year`, `[data-months]`, `.month[data-month]`, `[data-month-panel]`, `[data-m]`, `.trio` | `MONTHS` in the script holds name, sentence and three lists per month; the HTML shows one month for readers without JavaScript. Months are serif words in a row, the chosen one underlined, no background band. Rename the three lists to fit the business (the bakery: "In the oven", "From the mill", "On the shelf"). |
| Wide picture | `figure.wide`, `.ph`, `figcaption.meta` | 21:9 inside the gutter, 4:3 on phones, a small caption under it. |
| Split and facts | `.split`, `.split.flip`, `.facts` | Lead or form in seven columns, facts or notes in five. |
| Menu | `.tabs[role=tablist]`, `.tab[data-tab]`, `.panel[role=tabpanel]`, `.panel-head`, `.courses`, `.src`, `#plant-switch`, `[data-plant]` | `?season=` opens a panel; arrow keys move between tabs. Courses with a plant version carry `data-plant`. Without JavaScript all panels show and the tabs are hidden. |
| Reservations | `.statement`, `[data-form="booking"]`, `.picks`, `.pick`, `#b-date`, `#b-table`, `.rows` (release dates), a labelled row for the booking terms | Guests 1 to 8, date (tomorrow at the earliest, open days only), table (`?table=` preselects), sitting (lunch disabled on days without lunch), name, email, phone, occasion, diets, terms tick. Change the open days in `checkField()` and the lunch rule in the `#b-date` listener. |
| Gatherings | `.filters`, `.chips[data-filter="kind"]`, `.events`, `li[data-kind]`, `.date`, `.count[data-count]`, `.empty[data-empty]`, `[data-reset]` | `?kind=` preselects. "Request seats" links pass `?table=`. |
| Pantry | `.photo-head` with a `.btn-line` to `#/pantry?at=shelves`, `.chips[data-filter="cat"]`, `ul[data-products]`, `li[data-cat][data-id][data-price]`, `[data-name]`, `[data-size]` | The cards are the product list. `?cat=` preselects. |
| Product | `.labelled.product`, `[data-p]`, `.stepper`, `[data-step]`, `[data-qty]`, `[data-form="order"]`, `.explore`, `[data-more]` | `#/product?id=<data-id>` fills the page from the card and `DETAILS`; three other products follow in the centred row. Ordering is for collection; change it if the brief has delivery. |
| Journal and note | `.chips[data-filter="topic"]`, `.entries`, `li.entry[data-topic]`, `.lab-meta`, `.article`, `.prose`, `.pull`, `.more-notes` | Entries link to the article view; in a real site, one route per article. The article has no photo head: author, topic and date sit in the label column. |
| About | `.photo-head`, `.letter`, `.names`, `#work` | Story, the people as a labelled list of names and roles, and a link to the open roles. |
| Careers | `.photo-head`, `.labelled` (working here, with a picture), `.roles` | Each role links to the contact form with `?topic=work`. The footer's "Work with us" points here. |
| Visit | `.map`, `.facts`, `[data-form="contact"]`, `#c-topic` | An inline SVG map with a title, hours and getting here, a contact form with a topic (`?topic=` preselects). |
| FAQ | `.faq-group`, `details`, `summary` | Groups of three or so; the plus loses its vertical stroke when open. |
| Footer | `.site-footer`, `.foot-grid`, `.up`, `.foot-base`, `.foot-mark` | Up arrow, five columns, then the wordmark at header size and the credit line under the second column. No rule above. |
| 404 | `data-view="404"`, `.notfound` | One H1, one sentence, one outlined button home. |

## Routing and state

- Links that start with `#/` change the view; `?key=value` after the view name is passed to it (`#/menu?season=autumn`, `#/reservations?table=chefs-table`, `#/pantry?cat=ceramics`, `#/product?id=buckthorn`).
- `at=<id>` scrolls to that section after the view opens; plain `#id` links scroll inside the current view.
- The `titles` map sets the document title per view, and the `section` map keeps the right header link underlined on child views (`product` under `pantry`, `note` under `journal`). Update both when you add or rename views.
- In a framework project, replace the router with real routes (one per product and per article), keep the same URLs where possible, keep the header's over-picture state per route, and turn `at` into ordinary fragment links.
