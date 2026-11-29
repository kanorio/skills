# Pages and sections

Every view in `assets/template.html` is a `<div data-view="name">`, reached by `#/name` links. In a framework project each view becomes a real route.

## Recipes by kind of site

Pick the closest recipe. Keep the order; drop rows the brief cannot fill.

| Site | Views | Home sections, in order |
|---|---|---|
| Small hotel, resort or retreat (the template) | home, stay, room (one per room type), experiences, dining, wellness, gallery, journal, story, enquire, visit, about, faq, privacy, terms, 404 | hero, name and introduction, photo strip, wide picture with the rooms, paper band (two cards, then three), rail-split of experiences, stone band with the map, journal rail |
| Guesthouse, inn or B&B | home, stay, room, dining (as breakfast), gallery, visit, about, faq, enquire, privacy, 404 | hero, introduction, photo strip, wide picture with the rooms, paper band (breakfast, the neighbourhood), stone band with the map |
| Spa, bathhouse or wellness retreat | home, wellness (as the main page), stay (as retreats or programmes), experiences (as classes), gallery, journal, about, enquire, visit, faq, 404 | hero, introduction, photo strip, wide picture with the baths, paper band (treatments), rail-split of programmes, stone band with the map |
| Villa or holiday house for rent | home, room (as the house), gallery, experiences (as the area), dining (as chef and provisions), visit, enquire, faq, 404 | hero, introduction, photo strip, wide picture with the house, paper band (inside, outside, the area), stone band with the map |
| Restaurant with rooms, winery or farm stay | home, dining (first in the property row), stay, room, experiences, gallery, journal, enquire, visit, about, 404 | hero, introduction, photo strip, wide picture with the table, paper band (the menu, the land, the rooms), rail-split, stone band |
| Travel designer, slow-travel or expedition company | home, stay (as journeys), room (as one journey), experiences (as places), gallery, journal, story, about, enquire, faq, 404 | hero, introduction, photo strip, wide picture with a journey, paper band (journeys), rail-split of places, journal rail |
| Architect, interior or ceramics studio with a quiet voice | home, stay (as projects), room (as a project), gallery, journal, story, about, enquire (as contact), 404 | hero, introduction, photo strip, wide picture, paper band (projects), journal rail |

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Header | `.site-header`, `.bar`, `.head-start`, `#menu-open`, `.brand`, `.head-end`, `#theme-toggle`, `.btn`, `.subnav`, `.subnav-inner`, `.prop` | Menu, wordmark, the theme control and "Reserve"; the property row with up to ten links. `fitNav()` adds `.compact` (row hidden) when the links do not fit; the row is also hidden below 1100px. `.scrolled` shrinks the bar and the wordmark. When the site has search, put a magnifier icon button right after Menu in `.head-start` (and on the right of the bar on phones); without search, leave it out rather than add a control that does nothing. |
| Menu | `#menu.drawer`, `.drawer-main`, `.drawer-links`, `[aria-controls^='sub-']`, `.drawer-sub`, `.drawer-side`, `.feature`, `.drawer-btns`, `#menu-close` | Two groups of links; up to three items with a second column. One feature card and two outlined buttons in the side panel. |
| Reserve bar | `.reserve-bar` | Phones only (below 860px), fixed to the bottom; body gets 64px of bottom padding. |
| Hero (home) | `.hero` | One picture, `min(84vh, 54vw)` tall, nothing on it; 16:9 and edge to edge on phones. |
| Introduction | `.intro`, `.home-intro` | Centred, 700px wide: an optional eyebrow, H1 or H2, two or three sentences, an optional text link. |
| Photo strip | `.strip[data-rail]`, `.land`, `.port`, `.sq`, `.progress` | Five to eight pictures of different shapes; the script scrolls it to the middle. |
| Page title | `.page-title`, `.subtabs`, `.subtab`, `.back` | Centred H1; sub-tabs or a "Back to …" link under it. |
| Wide picture | `.wide`, `.cinema` | 2:1 (21:8 with `.cinema`), 4:3 on phones. |
| Two pictures and text | `.mod`, `.mod.rev`, `.mod-text`, `.mod-foot` | Two pictures and a text column in three equal columns; `.rev` puts the text first. `.mod-foot` is the hairline and the action at the bottom. On phones the two pictures sit side by side above the text. |
| Picture over two thirds | `.split`, `.split.rev`, `.folds`, `.fold` | One picture over two columns and a text column; fold rows sit above the foot. |
| Stack | `.stack`, `.exps` | Spaces modules; inside `.exps` every second visible module mirrors itself. |
| Hairline list | `.incl` | A centred H2 and four to ten short rows in two columns. |
| Rail | `[data-rail-wrap]`, `.rail[data-rail]`, `.card`, `.sheet`, `.progress`, `.rail-split`, `.away` | Three to eight cards; `.sheet` gives a card a white body with centred text. Cards not wholly in view (the half-shown one at the edge included) get `.away` and fade to 0.4 until they scroll in. |
| Duo and trio of cards | `.duo`, `.trio-cards` | One third and two thirds side by side; three equal cards. |
| Pavilion cards | `.cards3`, `.card[data-outlook]`, `[data-slides]`, `.card-actions` | Three a row; each card's slider holds two or three pictures. |
| Slider | `[data-slides]`, `.slides-track`, `li[data-cap]`, `[data-slide-cap]`, `[data-slide-count]`, `[data-slide]`, `.gallery-main` | Arrows scroll by one picture; the count and caption follow a swipe. Without JavaScript the track scrolls sideways. |
| Filters | `.subtabs[data-filter]`, `.subtab[data-value]`, `.empty[data-empty]`, `[data-reset]` | `?outlook=`, `?season=` and `?kind=` preselect. Items carry `data-outlook`, `data-season` (space-separated) or `data-kind`. |
| Dining tabs | `.subtabs.tabs[role=tablist]`, `.subtab[data-tab]`, `.panel[role=tabpanel]`, `.course` | `?tab=` opens a panel; arrow keys move between tabs. Without JavaScript both panels show. |
| Gallery | `[data-layout]`, `.layout-switch`, `.masonry[data-masonry]`, `.masonry.single` | Ten to twenty pictures with `--r` set per picture; captions show in "Single". |
| Journal | `.posts2`, `.card[data-kind]` | Two large square pictures a row, eyebrow "Kind &#124; Month Year", H2 at H3 size, one line. |
| Article | `.art-head`, `.display`, `.art-meta`, `.art-lead`, `.art-body`, `.art-pair`, `.art-quote` | The one display-size title, over seven columns; the dek and credits on the left, the opening paragraph on the right; body text in the right half; two pictures side by side; a quote set in from the left. |
| Booking | `.steps`, `li[data-dot]`, `.enq`, `[data-step]`, `.box`, `.box-head`, `.choices`, `.choice`, `.stay-sum`, `[data-sum]`, `.boxed`, `[data-back]`, `[data-form="enquiry"]`, `[data-success="enquiry"]`, `[data-echo]`, `[data-again]` | Step 1 dates (arrival not before today, departure after arrival), step 2 a pavilion (`?room=` preselects), step 3 details (`?topic=` preselects), then the success panel as step 4. Enter moves to the next step. |
| Getting here | `.map`, `#map` (an SVG `<symbol>`), `.with-icons`, `.info-row`, `.bullets` | The map is full bleed; the address, train and car rows have small line icons. |
| About | `.collage`, `--c`, `--dy`, `.note` | Pictures of different sizes and short centred notes on a twelve-column grid. |
| FAQ | `.subtabs` (anchor links), `.fold` groups with `id` | `?at=<group id>` scrolls to a group. |
| Footer | `.site-footer`, `.foot-row`, `.foot-name`, `.foot-contact`, `.letters[data-form="newsletter"]`, `.foot-more`, `.foot-links`, `.foot-bottom`, `.follow` | Address row, letters row, links row, then the last line: wordmark, "Follow us on" with thin line icons (optional: only accounts the brand has, with their real addresses), copyright and legal links, each row above a hairline. |
| 404 | `data-view="404"`, `.notfound` | Eyebrow, one H1, one sentence, two links. |

## Routing and state

- Links that start with `#/` change the view; `?key=value` after the view name is passed to it (`#/enquire?room=cove-house`, `#/stay?outlook=sea`, `#/dining?tab=tea`, `#/faq?at=f-dining`).
- `at=<id>` scrolls to that section after the view opens; plain `#id` links scroll inside the current view.
- The `titles` map sets the document title per view, and the `section` map keeps the right property link underlined on child views (`room` under `stay`, `story` under `journal`). Update both when you add or rename views.
- In a framework project, replace the router with real routes (one per room and per article), keep the same URLs where possible, and turn `at` into ordinary fragment links.
