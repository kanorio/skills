# Pages and sections

Every view in `assets/template.html` is a `<div class="view" data-view="name" data-tone="tone">`, reached by `#/name` links. Query parameters after `?` carry state: `#/story?id=salt-works`, `#/event?id=seoul`, `#/opportunities?section=op-energy`, `#/event?id=montreal&section=faq`. `section` scrolls to an element with that ID inside the view. Views that open on the page colour instead of a tone field carry `data-top="page"`.

## Recipes by kind of site

Pick the closest recipe, keep the order, drop rows the brief cannot fill.

| Site | Views | Home sections, in order |
|---|---|---|
| Regional promotion board (the template) | home, visit, business, why, opportunities, contact, work, study, culture, story, timeline, events, event, legal, 404 | column hero, festival feature card, story rail sandwich, timeline card |
| Tourism board or destination | home, visit, culture, story, events, event, contact, legal, 404 | column hero with visit, stay, do and plan; a seasonal feature card; story rail; map teaser |
| City marketing | home, visit, business, work, culture, story, events, legal, 404 | column hero with visit, live, work and invest; story rail; a stat row; events card |
| Trade and investment agency | home (business tone), why, opportunities, contact, story, legal, 404 | column hero with sectors; sector card; stat row; journey band; story rail |
| Touring festival or event series | home (night tone), events, event, story, contact, legal, 404 | photo hero; event cards; story rail of line-up news; newsletter card |
| Study portal | home (lime tone), study, work, story, contact, legal, 404 | column hero with programmes, costs, visas and life; directory teaser; testimonials; story rail |

Header, footer, home, legal and 404 always ship. A site with one audience uses one tone throughout; give each extra audience its own tone and keep it on every view that belongs to it (`SECTION_OF` maps child views to their hub for the current link in the header).

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Header | `.site-head`, `.wm`, `.mk`, `.nav`, `#theme-toggle`, `.menu-btn`, `#menu` | Two-line wordmark, the mark, four to seven links, the toggle. No background; the router copies the view's tone onto it and adds `.on-page` for page-colour views. Below 760px the links move into the `<dialog>` menu on the tone field. |
| Home hero | `.hh`, `.hh-photo`, `.hh-vert`, `.hh-col` | Six columns: a photo strip, the vertical line, the headline and three to five column links with a big word and a note that rises on hover and focus. On phones the photo goes on top and the column links stack. |
| Hub hero | `.hero-over`, `.mega`, `.hero-img` | Crumbs, an intro line in the label column, the mega headline in the pop colour, then the full-width photo pulled up under it. Two or three short lines; the photo's subject sits below the overlap. |
| Page hero | `.hero-plain` | Crumbs and an `--t-xl` title on the page colour, for reasons, opportunities, contact, story and legal. |
| Photo hero | `.hero-photo` | A full photo with the title in the pop colour at the bottom, for events. |
| Label split | `.split`, `.lab`, `.body`, `.prose` | A right-aligned label column (heading, note, one button) and wide content. The base of most sections. |
| Big links | `.biglinks`, `.rows` | Three to six `--t-m` links with hairlines; rows add an arrow. |
| Feature cards | `.fcards`, `.fcard.dark`, `.fcard.red`, `.fcard.photo`, `.fc-arrow` | One or two per row; title top left, short line bottom left, one long arrow. A tag above the title only for a single word ("Since 1838", "On the road"). |
| Story rail | `.rail-sec`, `.rail-head`, `.rail[data-rail]`, `.rail-foot` | A huge heading with prev and next buttons, four to eight story cards, then the second heading pulled up under the cards. `data-rail` lists the topics shown first (`all` keeps the markup, `more` excludes the open story). |
| Stats | `.stats` | Two to four items: a thick icon from the sprite, the number with a `<sup>` unit, a caption. |
| Seasons | `#seasons`, `.seg`, `.trio` | Two to four season buttons; three pictures and captions swap with the season. |
| Map | `#route`, `.map`, `.pin`, `.map-card` | A drawn outline with three to eight pins; the pressed pin fills the card with a name, a line and a link. |
| Red bar | `.bar` | One sentence and an icon, full width, linking out to the operator's planner or a guide. |
| Sector card | `.sector`, `.sec-tabs`, `[data-sec-panel]` | Three to six sectors as tabs with an icon each; the panel shows a line and an arrow link. Arrow keys move between tabs. |
| Journey band | `.band` | A tone strip with a pop heading and four to six links that start a task. |
| Reasons | `#reasons`, `.reasons`, `.facts` | Numbered statements with a paragraph; then a short definition list of facts. |
| Long sector page | `.opp`, `.opp-nav`, `.opp-sec`, `.mix` | A sticky index on the left marks the current section; each section has a heading, a paragraph, active areas, two pictures; `.mix` shows shares as a block chart with labels. |
| People | `.people` | Three to six portrait cards with name, role, email and phone. |
| Testimonials | `.quotes`, `.dots` | Two to five slides of a quote and a name; dots move them. |
| Directory | `#unis`, `.seg`, `.dir[data-dir]`, `[data-dir-empty]` | Rows with a short code, a name and a line; `data-field` lists the filters each row matches. |
| Journal line | `.ticker` | One repeated name moving slowly; it stops for reduced motion. |
| Reading band | `.reads` | A lilac band with three story cards in landscape and dates. |
| Story grid | `#all`, `.seg`, `.sgrid[data-grid]`, `[data-grid-empty]` | Every story, filtered by topic, with an empty state that links back to all stories. |
| Story | `[data-s-title]`, `[data-s-body]`, `.pq` | Date, title, photo, the topic in the label column, sections with headings, a figure with a caption, the author line, then a rail of more stories. |
| Timeline | `.tl-intro`, `.tl-ctrl`, `.tl[data-tl]` | Six to twelve entries of a year, a title and a paragraph; a few `.panel` entries carry a picture. Arrows step one screen. |
| Event cards | `.ecards`, `.ecard`, `.dates` | One card per city with stacked first and last date, city, country and number of events, and a "Next up" tag on the nearest. |
| Newsletter | `.ncard`, `[data-form="newsletter"]` | Email, consent and a button, with a success box. |
| Event page | `[data-e-title]`, `.meta`, `.sched`, `.sched-nav`, `.day`, `.slot`, `#d1`..`#d3`, `#faq`, `.partners` | When and where, an intro, a sticky programme index, a day heading with a big date number, slots with a thumbnail, title, When and Where, a registration form, questions and partner names. |
| Forms | `.form`, `.fld`, `.input`, `.err`, `[data-done]`, `[data-again]` | Labels above fields, errors in reserved space, a sending state on the button, then a success box that takes focus and offers a reset. |
| Footer | `.site-foot`, `.fw`, `.foot-links`, `[data-fact]`, `.run` | The giant two-line wordmark, two link columns, the tone's fact and the operator line. |

## Data and state

- `IMG` maps image keys to file paths. It is read from the markup at start-up: each key's path is written once, on the `<img data-pic="key" src="images/...">` that has to show without JavaScript. Every other `<img>` and every script-built card uses the key only. A key with no such `<img>` stays blank, so add one when you add a picture.
- `STORIES`: `{ id, cat, img, mins, date, title, fig: [img, caption], parts: [[heading, text], ...] }`. Rails, the grid, the story view and the reading band read from it. Topics in `cat` must match the filter buttons' `data-cat`.
- `SEASONS`, `PINS` and `SECTORS` drive the seasons, the map and the sector card. `EVENTS` holds one entry per city with dates, venue, intro and image; `renderEvent` fills the event view.
- `FACTS` holds one footer fact per tone; `TITLES` holds the document title per view; `SECTION_OF` maps child views to the hub link marked as current.
- The theme is stored with the `store` wrapper under `KEY`; nothing else is stored.
- Routing: links with `href="#/..."` go through `go()`, which updates the view and tries `history.pushState`; in a sandboxed frame that refuses it, the view still changes. The back button and hash changes call the same `show()`.
