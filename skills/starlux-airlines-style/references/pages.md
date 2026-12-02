# Pages and sections

Every view in `assets/template.html` is a `<div data-view="name">`, reached by `#/name` links. In a framework project each view becomes a real route.

## Recipes by kind of site

Pick the closest recipe. Keep the order; drop rows the brief cannot fill.

| Site | Views | Home sections, in order |
|---|---|---|
| Private travel or journey designer (the template) | home, journeys, journey (one per trip), departures, salons, circle, journal, article, about, enquire, faq, privacy, terms, 404 | slideshow with composer, espresso shortcuts, place rail, three cards, cream banner, notes |
| Boutique hotel or resort | home, journeys (as rooms and suites), journey (as one room, fares as rate plans), departures (as events and seasons), salons (as spaces: bar, spa, dining), circle (as a stay club), journal, about, enquire (composer as "Arrive" and "Depart" with the month as nights), faq, 404 | slideshow with composer, shortcuts (find my booking, call reception, what's on), rooms rail, three cards, cream banner, notes |
| Fine-dining restaurant or supper club | home, journeys (as menus), journey (as one menu, courses as the day rows, fares as menu lengths), departures (as dinners and events), salons (as rooms and the bar), circle (as membership), about, enquire (composer as "Date" and "Guests"), faq, 404 | slideshow, shortcuts (my reservation, private dining, calendar), menus rail, three cards, cream banner, notes |
| Members' club or lounge | home, salons first in the nav, circle (tiers and join), departures (as the programme), journal, about, enquire, faq, 404 | slideshow, shortcuts, spaces rail, three cards, cream banner on membership, notes |
| Yacht, rail or private-charter service | home, journeys (as routes or vessels), journey (as one route, fares as cabin classes), departures (fixed sailings), salons (as the fleet or the cabins), circle, about, enquire, faq, 404 | slideshow with composer, shortcuts, routes rail, three cards, cream banner, notes |
| Spa or wellness retreat | home, journeys (as programmes), journey (as one programme, days as rows), departures (as retreats), salons (as the rooms), circle (as passes), about, enquire, faq (what to bring as the travel notes), 404 | slideshow, shortcuts, treatments rail, three cards, cream banner, notes |

Rename the composer words to what the visitor chooses (From and To, Arrive and Depart, Date and Guests); keep two big words, the swap arrow only when the two choices can trade places, and one taupe button.

## Two kinds of inner page

- **Story pages** (journeys, salons, circle, journal, about) open with a photograph and a small centred title over a taupe pill, then the crumb bar. The journey page puts the plum search panel on its photograph instead.
- **Task pages** (departures, article, enquire, faq, legal) open with the crumb bar and a 36px title on the left, no photograph. The article adds a back link and a header with a small picture beside the date and title.

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Notice bar | `.notice`, `.dot`, `#notice-link`, `#notice-prev`, `#notice-next`, `#notice-count`, `.notice-all`; `NOTICES` in the script | One line, up to three notices stepped by hand. The first notice is also written in the HTML. |
| Header | `.site-header`, `.top`, `.brand`, `.util`, `.gold-link`, `#theme-toggle`, `#menu-open`, `.nav` | Up to seven short links, spread evenly. `fitNav()` adds `.compact` when they do not fit (and always below 720px): the utility links and nav hide and the menu button appears. Only the nav row sticks; the top row scrolls away. |
| Menu | `dialog#menu.sheet`, `.sheet-links`, `.sheet-foot` | The same links plus Before you go; one taupe pill and one cream pill. |
| Hero | `.hero.on-photo` with `aria-roledescription="carousel"`, `.sr` H1, `.slides#slides`, `.slide[data-place]` (`.is-on` on the first), `.slide-copy`, `.hero-ctl`, `#hero-place`, `.ctl`, `#hero-pause`, `#hero-prev`, `#hero-count`, `#hero-next` | Three to seven slides. Each slide: a photograph (`fetchpriority="high"` on the first only), an H2 `.display` line of at most 15 characters per line, one sentence and a `.link`. On phones the sentence and the place name hide. |
| Composer | `form.composer[data-form="composer"]`, `.cp-in`, `.cp`, `.cp-word`, `#cp-from`, `#cp-to`, `.cp-swap[data-swap]`, `.cp-small`, `#cp-month`, `.btn` | "To" is required; the error floats under it. Compose opens `#/enquire?from=&to=&month=&at=enquiry`. Option values must match the enquiry selects. |
| Shortcuts | `nav.quick`, `.quick-in`, `.ring` | Exactly three. Stacked rows on phones. |
| Rail | `.title-c`, `.rail#rail`, `.sq-card`, `.ph.sq`, `.rail-btn[data-rail]` | Four to eight places; arrows disable at the ends. |
| Cards | `.head` with `.eyebrow` and `.h1`, `.cards`, `.card`, `.ph`, `.meta`, `hr.rule`, `.price` | Three across, two below 1024px, one below 640px. |
| Cream banner | `.banner` | One sentence and one taupe `.btn`. |
| Notes | `.note-card`, `.note-title`, `[data-clone="#notes"][data-limit]` | Home copies the first cards of `#notes` in the journal view, so write each note once. |
| Page hero | `.page-hero.on-photo` (`.left` for a statement bottom left), `.h1`, `.pill` | One small title or statement, one sentence, one taupe pill. |
| Crumbs | `nav.crumbs > ol.wrap > li` with `[aria-current="page"]` | Under the page hero, or first on task pages. |
| Page head | `.page-head`, `.h1`, `.lead` | Task pages: departures, enquire, faq. |
| Section tabs | `.subtabs` with `[role="tablist"]` and `[role="tab"]` + `[role="tabpanel"]` (`.is-on`), or with `[data-filter]` and `aria-pressed` | Equal widths, each over its own 2px line; the chosen one in champagne with a small upward triangle. On phones they scroll sideways inside themselves. Without JavaScript every panel shows in order. |
| Chips | `.tabs[data-filter]` or `.tabs[role="tablist"]` | Plain text until pressed, then a champagne pill. |
| Journeys | `.toolbar`, `.tabs[data-filter="mode"]`, `#f-length[data-filter-select]`, `.count[data-count="journeys"]`, `#journey-list`, `.card[data-id][data-place][data-mode][data-length]`, `.empty[data-empty="journeys"]`, `[data-reset="journeys"]` | Mode chips and the length select combine. `?mode=` and `?length=` preselect. Each card is the source for its journey view: name (H2), meta (mode, nights, season), price (`.price b`) and picture; it ends with a full-width `.btn.block`. |
| Journey | `.dest-hero`, `#j-img`, `.dest-panel`, `[data-j="kicker|name|lead|price"]`, `#j-month`, `#j-guests`, `#j-enquire`, `#j-enquire-2`, `.fares`, `.fare` (`--strip`), `.fare-cols` (`--cols`), `.rows-alt#j-days`, `.split` | `#/journey?j=<id>` fills the view from the card and `JOURNEYS[id]` (`lead`, `days` as `[label, title, text, picture, alt]`). The first journey's lead and rows are read from the HTML. The pickers rewrite both Compose links. |
| Departures | `.tabs[data-filter="kind"]`, `ol.dep`, `li[data-kind]`, `.date`, `.status` (`.open`), `.pill.sm` | `?kind=` preselects. Each row links to the enquiry with `?to=&month=` or `?topic=`. |
| Salons | `#salon-tabs.tabs[role="tablist"]`, `[role="tabpanel"]`, `.panel-title`, `.rows-alt`, `.plan` | Arrow keys, Home and End move between tabs. The line plan is an image in `illustrations/`. |
| Circle | `.card-illo`, `.banner`, `.tier-list`, `.tier-row`, `.mcard` (`.pearl`, `.plum`, `.obsidian`), `.tier-name`, `.perks` | Three privilege cards with flat illustrations, the banner, then one row per tier; `?tier=` preselects the join form. |
| Join form | `#join`, `.panel`, `form[data-form="join"]`, `.divider`, `[data-success="join"]` | Tier, name, email, home city, journeys a year, consent. |
| Enquiry | `#enquiry`, `.panel`, `form[data-form="enquiry"]`, `.big-pair`, `#e-from`, `#e-to`, `#e-month`, `.stepper [data-step]`, `#e-guests`, `.choice`, `#e-topic`, `[data-success="enquiry"]`, `[data-echo]` | `?from=`, `?to=`, `?month=`, `?guests=` and `?topic=` preselect. The success panel repeats the guests, places, month and pace. |
| Lookup | `#lookup`, `.panel`, `form.cols-3[data-form="lookup"]`, `#l-ref` (pattern), `[data-success="lookup"]` | A reference, a last name and a first name in one row. |
| Article | `.crumbs`, `.back`, `.art-head`, `.prose-wrap`, `.prose`, `blockquote`, `figure`, `.aside` | Text in a 2:1 column with a facts aside. |
| About | `.page-hero.left`, `.subtabs[role="tablist"]`, `.statement-sec` (`.r`), `.figure-c`, `.rows-alt` with `.swatch`, `ol.years` | "Our idea" with statements and colour rows; "Our story" with the years. |
| Before you go | `.subtabs[role="tablist"]`, `.qa-group`, `.qa details`, `.info`, `.bullets`, `.illos`, `.note-panel` | Questions in cream boxes, then luggage and papers with flat illustrations. |
| Footer | `.site-footer`, `.foot-cols`, `details.fcol`, `.follow`, `.circles`, `.foot-base`, `.to-top` | Four short columns (open on desktop, folding on phones), three round icon links, the base strip. |
| 404 | `data-view="404"`, `.notfound`, `.big` | A thin "404" in champagne, one title, one sentence, one taupe pill. |

## Routing and state

- Links that start with `#/` change the view; `?key=value` after the view name is passed to it (`#/journey?j=coralune`, `#/journeys?mode=rail`, `#/departures?kind=evening`, `#/enquire?to=mirra&month=mar&guests=2`, `#/circle?tier=zenith&at=join`).
- `at=<id>` scrolls to that section after the view opens (`#/enquire?at=lookup`).
- The `titles` map sets the document title per view (the journey view uses the journey's name), and the `section` map keeps the right header link marked on child views (`journey` under `journeys`, `article` under `journal`). Update both when you add or rename views.
- In a framework project, replace the router with real routes (one per journey and per article), keep the same URLs where possible, and turn `at` into ordinary fragment links.
