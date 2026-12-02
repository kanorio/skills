# Pages and sections

Every view in `assets/template.html` is an element with `data-view="name"`, reached by `#/name` links (options after `?`, for example `#/section?c=local`). In a framework project each view becomes a real route, and stories, people, matches and forecasts become typed data.

## Recipes by kind of site

Pick the closest recipe. Keep the order; drop blocks the brief cannot fill. This style suits anyone who publishes often, dates everything and sometimes has to report as things happen.

| Site | Views | Front page, in order |
|---|---|---|
| Local or regional news (the template) | home, section, topic, article, live, watch, sport, scores, weather, search, author, newsletters, about, contact, privacy, 404 | three-column front, live strip, two features, cards, dark promo, watch strip, most read, desk columns, newsletter promo |
| Trade or industry publication | home, section (as beats), topic, article, live (conferences, results days), search, author, newsletters, about, contact, privacy, 404 | three-column front, two features, cards by beat, most read, desk columns as beats, newsletter promo; the watch strip only with video |
| School, university or community paper | home, section (as desks), topic, article, sport and scores (school fixtures), author, newsletters, about, contact, privacy, 404 | three-column front, cards, most read, desk columns, newsletter promo; live for election nights and match days |
| Sports club or league site | sport as the home view, scores (fixtures and table), article, topic (teams), watch, newsletters, about, contact, privacy, 404 | the sport desk front; scores and the table one click away |
| Brand or company newsroom | home, section (press releases, stories, media), article, live (launches), watch (media library), search, about (press contacts), contact, privacy, 404 | three-column front with the latest announcement as the lead, cards, dark promo, watch strip, newsletter promo |
| Newsletter or single-topic publication | home, article, section (archive), topic, author, newsletters, about, privacy, 404 | lead + text stack (no left column), most read, newsletter promo moved up under the front |
| Event or results coverage | live as the home view, scores, article, watch, about, 404 | live desk band, header, summary, feed; link the rest from the useful-links rail |

A desk band (`.desk`, with a `.desk-menu` button that opens the menu) is for a part of the site with its own identity: sport, weather, the live news desk, a results service. Give each desk one color and keep it on that desk.

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Header | `.site-header`, `.hdr`, `#menu-open`, `.brand`, `.plate`, `.dot`, `.hdr-end`, `#theme-toggle`, `.hdr-link` | Sticky. The plate holds one word of four to eight letters; longer names drop to the plate plus a smaller word, never a second line. |
| Section row | `.nav`, `.nav .sep`, `aria-current="page"` | Five to ten short links, a divider, then "Watch" and "Live" as plain words. The router marks the current one (the sport desk's pages mark "Sport"). It never wraps; at 600px and under it is hidden and the menu carries the sections. |
| Menu | `#menu` (`<dialog class="menu">`), `#q`, `#q-go`, `#results`, `#q-status`, `#q-empty`, `.menu-sections`, `.menu-links` | Typing filters `STORIES` (latest six); Enter or the black button opens `#/search?q=`. |
| Section head | `.sec-head` with an `h2`, a chevron link, a `.count` or `.arrows[data-for]` | Opens every block: 2px rule, capital label. Arrows page the `.scroller` named in `data-for`. |
| Front grid | `.top-grid`, `.lead`, `.bullets`, `.col-left`, `.h-sm`, `.col-right.stack` | Lead first in the HTML. Two picture cards left; three or four text stories right, live ones first. The visually hidden `h1` names the site. |
| Live strip | `.ticker` | The newest three live updates. Remove it when nothing is live. |
| Rows | `.duo` (`data-list="features"`), `.cards4` (`"valley"`, `"sec-cards"`, `"sport-more"`), `.scroller` (`"watch-home"`, `"media"`), `.most` (`"most"`), `.desks` (`"desks"`), `.strip` (`"also"`) | Built from the data by the script. Most read takes ten stories; desk columns take a section and four stories each (`DESKS`). |
| Promo | `.pfeat`, `.pfeat-box.band` | One picture, one headline, one sentence, one outlined "See more". |
| Newsletter promo | `.promo`, `.inline-form`, `[data-form="newsletter"]`, `[data-success="newsletter"]` | One newsletter, one field, one button. |
| Section page | `#sec-title` (`.hub` for the all-news hub), `#sec-dek`, `.subnav`, `[data-town]`, `.sec-lead`, `[data-list="sec-cards"]`, `#sec-count`, `[data-empty]`, `#sec-more`, `.tlist[data-list="sec-list"]`, `.pager[data-pager="sec"]` | `?c=` picks the section from `SECTIONS` (`all` is the hub); the sub-row filters by town; lead, side, four cards, then the dated list five to a page. |
| Topic page | `#tp-title`, `.tlist[data-list="tp-list"]`, `#tp-empty`, `.pager[data-pager="topic"]` | `?t=` is a town or a sport from `TOPICS`; stories match by town, section or `TAGS`. Topic tags in articles link here. |
| Search page | `#s-q`, `#s-go`, `#s-clear`, `#s-status`, `.hits[data-list="hits"]`, `.pager[data-pager="search"]` | `?q=` runs the search; results carry a section label over the headline. |
| Article | `.art`, `.art-col`, `.art-head`, `.art-title`, `.art-bar`, `#share`, `#share-panel`, `[data-save]`, `.byline`, `.avatar`, `.art-hero`, `.credit`, `.art-text.prose`, `.quote`, `.related`, `.topics`, `.topic`, `.strip`, `.tlist[data-list="art-more"]` | One template for every story. Save is remembered with the `store` wrapper. |
| Live page | `.desk.news`, `.live-hero`, `.live-title`, `.summary`, `.feed-head`, `#key-only`, `#new-posts`, `#feed`, `.post` (`[data-key]`), `.post-time`, `.post-body`, `.who`, `#earlier`, `.live-aside`, `.ask`, `.links` | Posts newest first. `LIVE_QUEUE` updates wait behind "New updates" and never push the text the reader is on; `LIVE_EARLIER` loads with "Show earlier updates". |
| Watch page | `[data-view="watch"].band`, `.watch-top`, `.player`, `#play`, `#clock`, `#clock-total`, `#bar`, `.player-info`, `.tags`, `.explore[data-list="explore"]`, `.formats button[data-format]`, `.scroller[data-list="media"]`, `.pods`, `.pod`, `.cover`, `.listen`, `.eq` | `?v=` loads a `MEDIA` item into the player. The sample player only counts time; put a real `<video>` or `<audio>` in `.player` for a site. |
| Sport desk | `[data-view="sport"].sport`, `.desk.sport-desk`, `.desk-nav`, `.crumbs`, `.sport-top`, `.sport-col`, `[data-list="sport-side"]`, `.mini-scores`, `.nl-band.band` | The `.sport` class switches headlines to the sans, labels to green and the live tag to teal. |
| Scores and table | `[data-view="scores"]`, `.crumbs [data-tab]`, `#sc-title`, `#sc-q`, `.dates`, `[data-list="dates"]`, `#scorers`, `[data-list="fixtures"]`, `.comp`, `.match` (`.is-ft`, `.is-live`, `.is-next`), `.crest`, `.scorers`, `[data-panel="table"]`, `.league`, `.form` | `?tab=table` shows the table. `TEAMS`, `MATCHES`, `TABLE` and `DAYS` hold the data; points and goal difference are worked out. |
| Weather | `.desk.weather-desk`, `#wx-q`, `#wx-go`, `#wx-err`, `.wx-hero`, `#wx-name`, `#wx-save`, `.wx-today`, `[data-list="wx-tabs"]`, `[data-list="wx-hours"]`, `.wx-extra`, `.dia`, `[data-list="wx-map"]`, `.pin` | `?town=` picks a town from `WX_TOWNS`; `WX_DAYS` holds the days. The hours are drawn from each day's high and low; replace them with real hourly data. |
| Author | `.au-band.band`, `#au-initials` (`.au-plate`), `#au-name`, `#au-role`, `#au-bio`, `#au-follow`, `#au-mail`, `#au-latest-h`, `.rows[data-list="author-rows"]` | `?id=` picks a person from `AUTHORS`; their stories come from `STORIES` by `by`. Follow is remembered. |
| Newsletters | `[data-form="newsletters"]`, `.nl-list[data-group]`, `.nl`, `.toggle`, `.nl-when`, `.nl-bar`, `#nl-count`, `#nl-email`, `#nl-err`, `.faq` | At least one switch must be on. The bar sticks to the foot of the screen while the list is in view. |
| About, contact, privacy, 404 | `.page-head`, `.lede-xl`, `.facts`, `.two`, `.steps`, `#corrections`, `.people`, `.contact`, `.ways`, `#c-topic`, `.legal`, `.notfound`, `.actions` | `?topic=` preselects the contact select (`tip`, `correction`, `ads`, `other`). |
| Footer | `.site-footer`, `.foot-nav`, `.foot-follow`, `.foot-legal`, `.foot-copy` | White under a hairline. |

## Data and the script

The repeated parts are written once as data near the top of the script and turned into markup by small template functions (`card`, `trow`, `hit`, `row`, `post`, `match`, `hed`, `meta`, `badge`):

- `SECTIONS`, `TOWNS`, `TOPICS`, `AUTHORS`, `TAGS` (story to sport), `DESKS`.
- `STORIES`: id, section, town, author, picture key, format (`""`, `video`, `audio`, `live` or `match`), duration, time, headline, summary. Newest first.
- `MEDIA`, `MOST`, `LIVE_EARLIER`, `LIVE_QUEUE`, `TEAMS`, `MATCHES`, `TABLE`, `DAYS`, `WX_DAYS`, `WX_TOWNS`.
- Pictures used by generated cards live once in `<template id="pics">`, keyed by `data-pic`. Generated markup writes `<img data-pic="key">` and `fill()` copies the `src` across; this keeps `scripts/inline.mjs` able to embed every picture.

The first screen of every view is written in the HTML so it reads without JavaScript; blocks marked `.js-only` are hidden when the script does not run. The whole start-up is wrapped so that an error removes the `js` class and every view shows, stacked, instead of a blank page.

## Real content

- Every headline links to its own story; in a real site each story gets its own route or file, and the article view is the template for all of them.
- Times are relative in lists ("2 hrs ago") and absolute in articles, live posts and fixtures. Generate relative times from each story's date when you build the site; never hard-code them on a site that will stay online.
- A live page is only for something happening now. When coverage ends, keep the page, remove the live tag, and say "Live coverage has ended" in the header. A match is live only while it is being played.
- Scores, tables and forecasts must come from the user or a real feed; the sample numbers are placeholders.
