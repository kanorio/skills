# Pages and sections

Every view in `assets/template.html` is a `<div class="view" data-view="name">`, reached by `#/name` links. The home carousel and the icon bar sit above the views, carousel first at every width (CSS `order`); the carousel shows only on home, so other pages start with the icon bar. In a framework project each view becomes a real route.

## Recipes by kind of site

Pick the closest recipe. Keep the order; drop rows the brief cannot fill.

| Site | Views | Home sections, in order |
|---|---|---|
| Music festival or outdoor event (the template) | home, lineup, timetable, area, tickets, access, news, article, faq, info, legal, 404 | hero scenes and card, icon bar, featured rail, news block, line-up teaser, supporters band |
| Ski resort, park or mountain destination | home, area (trails and lifts), tickets (lift passes, rentals), access, news, article, faq, info, legal, 404 | hero scenes, icon bar, featured rail (conditions, lessons, events), news block, supporters as partners |
| Campsite, retreat or outdoor center | home, area (pitches and facilities), tickets (as rates with steppers per night), access (with places to stay), faq, info, legal, 404 | hero, icon bar, featured rail, news block, a "what to bring" teaser in the line-up panels |
| Fair, market, food or craft weekend | home, lineup (makers or stalls by hall and day), timetable (talks and demos), area, tickets, faq, info, legal, 404 | hero, icon bar, featured rail, news block, maker teaser, supporters |
| Town, tourism board or cultural district | home, area (sights), news, article, access, faq, info, legal, 404 | hero, icon bar, featured rail (seasonal picks), news block, partners band |

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Header | `.bar`, `.bar-in`, `.logo`, `.logo-w` (`.fx` hides on very narrow phones), `.bar-when`, `.bar-act`, `#theme-toggle.btn-o`, `.menu-tab` (`.mt-mark`, `.mt-x`) | Wordmark, two tracked lines of dates and place (one line under the wordmark on phones), the outline pill, the hanging menu tab. Nothing else goes in the bar; page links live in the icon bar and the menu. |
| Menu | `#menu`, `.menu-home`, `.smap`, `.smh`, `.pbar`, `body.menu-open` | A greige panel with 32px corners floating over the page (fixed, under the bar), filled by the script with the footer site map and link bar. The tab turns into a black CLOSE; Escape, a click outside or a link closes it. |
| Carousel | `.hero`, `h1.sr`, `.slides`, `.slide.s-day` / `.s-dusk` / `.s-night`, `.dots`, `[data-pause]` | One to five full-width slides (the same scene in different palettes, or the user's photos) with nothing on top. Dots at the bottom center, the current one vermilion, a small pause button beside them. The H1 is for screen readers. |
| Ticket tab | `.vtab[data-capture-hide]` | Fixed to the right edge on every page and screen size; links to tickets. |
| Icon bar | `.inav`, `.inav-box`, `.inav-track[data-track]`, `.inav-arr.prev` / `.next[data-dir]` | Six to nine destinations, each an icon from the sprite and a label of one or two words. It sticks under the header. Arrow caps appear only when it overflows. |
| Section title | `.sec`, `.st`, `.st.v`, `.deco` | One centered title per home section; alternate cobalt and `.v` vermilion. `.deco` is an optional motif at the edge of the section. |
| Featured rail | `.rail`, `.rail-track[data-track]`, `.rail-arr`, `.fcard`, `.tile.p1`–`.p6`, `.fcap` | Four to eight square tiles, each one ink, one motif and a short title in the tile; a caption below. |
| News block | `.newsbox`, `.nlist.two`, `.nitem`, `.ncard`, `.date`, `.ntitle`, `.more` | Four items on home, all items on the news view. Thumbnails are tiles; never use the greige tile palette `.p4` inside the greige block. |
| Line-up teaser | `.lu3`, `.luday`, `.dpill` | One panel per day: day pill, headliner, the rest in one line. It is also the no-JavaScript fallback for the line-up. |
| Inner page title | `.side-t` (the H1), `.side-plus`, `.side.is-open` | The cobalt title of the side card is the page title; there is no big headline in the content column. On phones the card is a pill with a circled plus that opens its links. |
| Day badges | `.dayband`, `.daydots`, `.daydot` (links on the line-up, `[data-ttday]` buttons on the timetable) | Round badges with the date number and weekday. On the line-up: white circles with orange, cobalt and vermilion numbers on an illustrated band, one over each table column. On the timetable: filled orange, cobalt and vermilion; the pressed one turns white with a ring. |
| Supporters | `.sup`, `.sup-list`, `.wm1`–`.wm5` | Type-only wordmarks on white tiles. Use real partner logos only when the user supplies them. |
| Inner page | `.band`, `.sheet`, `.side`, `.side-t`, `.side-art`, `.ptitle`, `.lede`, `.h2`, `.rows` | Every view except home starts with the band and the sheet. The side card lists two to five links (sections of this view or related views). |
| Line-up | `[data-stages]`, `.stage.sc-<stage>#st-<stage>`, `.stage-h`, `table.stage-t`, `td.hl`, `td.miss`, `.stage-tt .d1` / `.d2` / `.d3`, `#lu-q`, `[data-lu-count]`, `[data-lu-empty]` | Built from `STAGES`, `DATES` and `SETS`: a stage-colored bar, a table with a column per day (solid rows, dashed column lines, headliners only bold), then three square day blocks joined in a row. The side card links to each stage. Search fades non-matching names and hides empty stages. |
| Timetable | `.daydot[data-ttday]`, `[data-only]`, `.tt`, `[data-tt]`, `.tt-h.sc-<stage>`, `.tt-t`, `.set` (`small`, `span`, `b`), `.star`, `[data-plan]` | Built from `STAGES` and `SETS`; column heads are filled with the stage colors, sets are tinted with a small stage label, the time and the name. Rows are quarter hours from 11:00; sets after midnight are written 00:30. `?day=` picks the day. The plan is saved through `store`. |
| Area guide | `.map`, `.pin`, `.cols3`, `.cols-h`, `.places`, `li[data-xy]`, `.place[data-place]` | The map is an inline SVG drawn for the place. Below it, two to four ruled lists with uppercase headings (stages, things to do, services). Each list item carries its pin position in percent (`data-xy="25 36.5"`); the script draws the pins. |
| Notes and links | `.callout`, `.callout-t`, `.btn.btn-c.wide`, `.h2 > .ic2`, `.status` | A greige "Please note" box with dot bullets after a table or list; a full-width cobalt button (14px corners) to the next useful page; section headings led by a line icon; small vermilion status pills ("Few left") in tables. |
| Tickets | `#prices`, `.ptable`, `#buy`, `[data-form="order"]`, `.tix li[data-item][data-price]`, `.step`, `[data-sum]`, `[data-total]`, `[data-items-err]` | A ruled price table, then pass rows; the script adds the steppers and keeps the total. Taking payment needs a real checkout (see `references/kanorio.md`). |
| Access | `#routes`, `[role="tablist"]`, `[role="tabpanel"]`, `.route`, `#stay`, `.stays`, `.stay[data-shuttle-stop]`, `[data-shuttle]` | Two to four ways to arrive as numbered steps; places to stay as cards with a filter. |
| News | `[data-news]`, `[data-ncat]` | Items come from `NEWS`; `?cat=` filters. |
| Article | `[data-article]`, `[data-a-tile]`, `[data-a-title]`, `[data-a-date]`, `[data-a-cat]`, `[data-a-body]`, `[data-a-cta]`, `[data-latest]` | Picture first across the column, then the title (24px, regular weight), date and topic, then the text. Filled from `NEWS` by `?id=`; the side card lists the five latest other stories with a cobalt "All news" button. The static markup holds the first story for readers without JavaScript. |
| FAQ | `#faq-q`, `[data-faq]`, `.h2[id]`, `.faq`, `details`, `[data-faq-empty]` | Two to six groups of ruled rows: a cobalt "Q." before each question and a vermilion circled plus that turns to a minus. `?at=<group id>` scrolls to a group. |
| Info and contact | `#facts`, `.rows`, `#contact`, `[data-form="contact"]`, `.radio-pills` | Facts as ruled rows, then the form. `?topic=` preselects a topic. |
| Footer | `.foot`, `.smap`, `.chipi`, `#letter`, `[data-form="newsletter"]`, `.pbar`, `.fmark`, `.fscene`, `.copy` | Icon site map, newsletter, small links, the mark, the scene, the legal line. |
| 404 | `data-view="404"`, `.lost` | A motif, one H1, one sentence, two buttons. |

## Routing and state

- Links that start with `#/` change the view (a deep link opens that view directly); `?key=value` after the view name is passed to it (`#/timetable?day=sat`, `#/info?topic=press&at=contact`).
- `at=<id>` scrolls to that section after the view opens; plain `#id` links scroll inside the current view.
- The `titles` map in the script names each view; the document title becomes "<view> · <site>". Update it when you add or rename views.
- In a framework project, replace the router with real routes, keep the same URLs where possible, and turn `at` into ordinary fragment links.
