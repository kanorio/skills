# Pages and sections

Every view in `assets/template.html` is a `<div data-view="name">`, reached by `#/name` links. In a framework project each view becomes a real route.

## Recipes by kind of site

Pick the closest recipe. Keep the order; drop rows the brief cannot fill. Note strip, header, footer, home, search and 404 always ship.

| Site | Views | Home sections, in order |
|---|---|---|
| Arts gathering or participatory festival (the template) | home, gathering, events, art, work, get-involved, stories, story, faq, about, contact, legal, search, 404 | photo hero, peach band with the H1, three way-in cards, night block (dates, story slider, countdown) |
| Music festival or concert series | home, gathering (as line-up, passes and schedule), art (as artists), work (as one artist), stories, faq, contact, legal, search, 404 | photo hero, peach band, way-in cards (passes, camping, volunteer), dates as shows, story slider, countdown |
| Nonprofit, foundation or cause | home, about, get-involved (volunteer and donate first), events (as local chapters), stories, story, faq, contact, legal, search, 404 | photo hero, peach band with the mission, way-in cards (give, volunteer, partner), dates as events, story slider, countdown to a campaign date or none |
| Community group, meetup or club | home, events (as meetups), stories, get-involved (as join), faq, about, contact, legal, search, 404 | photo hero, peach band, way-in cards, dates as meetups, story slider |
| Arts venue, gallery or residency | home, art (as the program), work, gathering (as visit), get-involved (as membership and support), stories, about, contact, legal, search, 404 | photo hero, peach band, way-in cards (visit, see, support), dates as openings, story slider |

Home is night in both themes (`class="night"` on the view). Every other view is white in the light theme and starts with a photo strip.

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Note strip | `.topbar`, `.btn-ink` | One short sentence and one small black button, centered on yellow. Wraps to two lines on phones. |
| Header | `.site-header`, `.hbar`, `.brand`, `.hsearch[data-search]`, `.hactions`, `.btn-donate`, `#theme-toggle`, `#menu-open`, `.nav`, `.sub` | Brand, the wide grey search, Donate and the theme toggle; five links with a chevron in the second row, each with a black dropdown of two to four links. Below 900px the search and links move into `#menu`. Never let it wrap at 1440, 1024 or 768. |
| Menu | `dialog.sheet#menu`, `.sheet-top`, `.sheet nav` | Drops from the top: brand and close, the search, one row per section with a chevron, a centered outlined Donate. |
| Hero (home) | `.hero`, `.sparks` | One photograph and the sparks, no words. Its bottom edge disappears under the first band's tear. |
| Torn band | `.band` (+ `.sun` yellow, `.ink` black), `.tear.tear-top`, `.tear.tear-bot` (+ `.flip`), `.band-inner`, `.band-photo` (+ `.blob`), `.band-copy`, `.when`; `.band.solo` for two columns of copy | Peach: one H1 or H2, one paragraph, one black button (home also has the date line). Yellow: practical advice with a tick list. Black: one `.statement` sentence, centered. The photo variant hides its photo below 760px. Mirror tears with `.flip` so neighbours differ. |
| Way-in cards | `.cards`, `.card`, `.ph`, `.btn-main` | Three cards: photo, slab title, one line, a centered button. |
| Night block (home) | `.crackle#dates` with `svg.bg` (the `#crack` pattern), `.dates-grid`, `.feature`, `.date-list`, `.date-row`, `.date-block`, `.date-meta`, then the slider and the countdown in their own `.wrap` | Feature card left, three to six date rows right, one button below; then News & Stories; then the countdown. |
| Countdown | `.countdown[data-countdown="YYYY-MM-DDTHH:MM:SS"]`, `[data-countdown-fallback]`, `.units`, `[data-unit]` | A charcoal panel in both themes. The fallback sentence states the date for no-JS and screen readers. Remove it if there is no single date. On an inner view, put it in `.overlap` under a `.banner.lift`. |
| Story slider | `.slider[data-slider]`, `.slides`, `.slide`, `.cap`, `.slide-btn`, `.dots` | Three to five slides with a photo and an italic caption bar. Arrows and dots appear with JavaScript. |
| Photo strip | `.banner.on-photo` (+ `.lift`), `.h1`, `.lead`, `.row` | Every inner view's head: photo, white H1, optional one-line lead and buttons. Straight bottom edge. Views without a photo (legal, search, 404) use `.page-head`. |
| Essentials | `.info` | Three or four grey boxes with a line icon: when, where, passes or price, what to bring. |
| Passes | `#passes`, `.rule-h`, `.passes`, `.pass`, `.when`, `.price`, `.pass-more` | Two to six pass or ticket cards in the official order of sale, each with a status line, grey photo, price, one paragraph and a "More info" tab. Follow with a question group. |
| Questions | `.faq`, `.faq-group[id]`, `.faq-tools [data-expand]`, `details`, `summary .icon` | Grey boxes with violet slab questions and a chevron; Expand all and Collapse all per group (shown by the script). Use on the FAQ, under passes and under volunteering. |
| Schedule | `#schedule`, `.tabs[role=tablist]`, `[data-day]`, `[data-day-panel]`, `[data-kind].chip`, `.slots`, `.slot[data-kind]`, `.save`, `[data-plan-count]`, `[data-only-saved]`, `[data-slots-empty]` | Day tabs with arrow-key support, kind chips, bookmark buttons stored under `emberwell-plan`. Without JavaScript all days show. |
| Ruled list | `.ruled` (+ `.stack`) | Title on the left, text on the right. For getting there, teams, contact details. |
| Event finder | `[data-view="events"]`, `.evbar`, `#ev-find`, `#ev-kind`, `#ev-region`, `[data-ev-count]`, `[data-ev-list]`, `.ev`, `.label`, `[data-ev-empty]` | Cards are drawn from `EVENTS` in the script; the first two are also in the HTML for no-JS. Keyword, kind and town filter together. |
| Art grid | `.toolbar`, `.find`, `[data-type].chip`, `[data-art-count]`, `[data-art-grid]`, `[data-art-empty]`, `[data-art-reset]` | Cards drawn from `WORKS`; the first three are also in the HTML. `?type=` preselects a kind. |
| Work page | `.work-hero`, `.crumbs`, `[data-work-title]`, `[data-work-lead]`, `[data-work-body]`, `.quote`, `.side-card`, `.facts`, `[data-work-more]` | Filled from `WORKS` by `?id=`. |
| Steps | `.steps` | Three to five dated steps with a peach top rule and slab dates. |
| Giving | `#donate`, `.seg [data-freq]`, `.amounts [data-amount]`, `[data-impact]`, `#d-other`, `[data-give-label]`, `[data-form="donate"]` | Inside a peach band, after the number tiles and a black statement band. Impact lines come from `IMPACT`; write real ones or remove the line. |
| Stories grid and the Dispatch | `[data-topic].chip`, `[data-story-grid]`, `[data-story-empty]`, `#dispatch`, `[data-form="newsletter"]` | Cards drawn from `STORIES`; `?topic=` preselects. The newsletter lives in a peach band with a blob photo at the end of the view; the footer links to it. |
| Article | `.article-head`, `.byline`, `.avatar`, `.article-photo`, `.prose`, `.quote` | Breadcrumb, H1, lead, byline with initials, a wide photo, then prose in the 680px column with violet links. |
| FAQ | `.intro`, `#faq-find`, `.faq`, `[data-faq-empty]`, `.tray` | A black intro card with a photo, title and filter; groups of questions; a grey tray with the contact button. `?at=<group id>` scrolls to a group. |
| About | `.split`, `.side-card .facts`, `#principles`, `.principles`, `.orn`, `.people` | Mission with an "At a Glance" card, principles beside radial line ornaments, the board as initials. |
| Section menu | `.side-layout`, `nav.subnav`, `.up`, `[aria-current]` | Long inner pages (the template's get-involved): content on the left, a 220px column of violet links on the right. |
| Black cards | `.dcards`, `.dcard` | Three black cards on a white page with a photo, a white slab title and one line (the template's art view). |
| Number tiles | `.stats` | Two to four colored tiles with a big slab number and one line. Use figures the user gave; otherwise remove the row. |
| Contact | `[data-form="contact"]`, `#c-topic`, `.ruled.stack` | Form card and contact details. `?topic=` preselects the topic. |
| Search | `[data-view="search"]`, `[data-search-summary]`, `[data-search-results]` | Results from works, stories, the schedule, dates, Ember Nights and answers, each with a lavender label. |
| Footer | `.site-footer`, `.fgrid`, `.fsocial`, `.flinks`, `.fnews` | Brand, one line and four line icons (point them at the user's real channels or remove them), two short link columns, the newsletter link with a line drawing and the copyright. Straight top edge. |
| 404 | `data-view="404"`, `.notfound` | One H1, one sentence, two buttons. |

## Routing and state

- Links that start with `#/` change the view; `?key=value` after the view name is passed to it (`#/work?id=ember-spiral`, `#/get-involved?at=donate`).
- `at=<id>` scrolls to that section after the view opens; plain `#id` links scroll inside the current view.
- The `titles` map in the script sets the document title per view; the work view sets its own from the work's title.
- The header marks its section for child views (FAQ under The Gathering, Get Involved and Contact under About Us).
- Storage goes through the `store` wrapper (theme and saved schedule), which falls back to memory inside a sandboxed frame.
- The script runs inside `try`; if anything fails before the first view shows, it removes the `js` class so every view stays readable.
- In a framework project, replace the router with real routes, keep the same URLs where possible, and turn `at` into ordinary fragment links.
