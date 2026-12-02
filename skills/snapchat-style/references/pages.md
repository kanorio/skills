# Pages and sections

Every view in `assets/template.html` is a `<div data-view="name">`, reached by `#/name` links; the router reads query parameters (`?type=`, `?c=`, `?q=`, `?s=`, `?u=`, `?p=`, `?level=`, `?topic=`) and `?at=<id>` scrolls to a section. It also sets `data-page` on `<html>`, which the footer and the fixed legal bar read. In a framework project each view becomes a real route.

Repeated content is written once, as markup that is also the data: each night is an `article.night`, each story an `a.lens`, each product an `a.prod`, all with `data-*` attributes. Filters hide and show these tiles; the story viewer and the product page read their content from them. Without JavaScript every tile and every view is visible in order.

## Recipes by kind of site

Pick the closest recipe. Keep the order; drop rows the brief cannot fill. Every recipe keeps the split home, the story cards and the directory.

| Site | Views | Story cards on home (four is ideal, six at most) |
|---|---|---|
| Venue, club or studio with sessions (the template) | home, nights, stories, story, crew, lessons, shop, item, pass, app, about, faq, contact, privacy, terms, 404 | this week, learn, rent or shop, find us |
| Event, festival or night series | home (join column = ticket alerts or RSVP), nights (as the line-up or schedule), stories (as last year's moments), story, about (with the team and getting there), faq, contact, legal, 404 | the headline night, the line-up, tickets, the place |
| Creator or artist | home (join column = mailing list or bookings), crew (as the creator's profile), stories (as work or episodes), story, pass (as a supporters' membership), shop (as merch or prints), item, about, contact (as collaborations), 404 | latest work, the series, merch, work with me |
| Small shop or drop brand for a young audience | home (join column = drop alerts with a phone or email), shop, item, stories (as lookbook), story, about, faq (as shipping and sizing), contact, legal, 404 | the new drop, a bestseller, the lookbook, the store or pickup |
| Class, camp or coaching programme | home (join column = trial class sign-up), lessons (one level per tab), nights (as the timetable), stories (as student moments), about (with the coaches), faq, contact, 404 | first class, the levels, the timetable, the place |
| Café, food truck or pop-up | home (join column = table or pre-order), nights (as events and specials), shop (as the menu), item (as a dish), stories, about with visit, contact, 404 | tonight's special, the menu, events, where we are |

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Header | `.site-header`, `.header-inner`, `.h-left`, `.brand`, `.search`, `#q`, `.nav`, `.new`, `.h-right`, `#theme-toggle`, `#menu-open`, `.hide-1180`, `.hide-600`, `.join-cta` | Five nav items at most, each an icon over a one-word label. One yellow pill at the far right (the main action, often a link to `#/?at=join`; hidden on a wide home) and at most two small ink pills. `fitNav()` adds `.compact` when the row does not fit; the nav then lives in the menu. |
| Menu | `#menu` (`<dialog class="sheet">`), `#menu-close`, `#q2`, `.tiles` | Every page as a round icon tile, twelve at most. Search appears here on phones. Links close it. |
| Join column (home) | `.split`, `.join#join`, `.join-inner`, `h1#join-title`, `.lead`, `form[data-form="signup"]`, `[data-swap]`, `[data-swap-toggle]`, `.done`, `.fine` | The page's H1 is here: four to six words. One lead sentence. Two or three fields; the email or phone swap is optional. The submit is the full-width blue pill. Ask for what the visitor wants (a spot, alerts, a booking), never a password. |
| Story cards (home) | `.feed`, `.feed-title`, `.stories`, `a.story`, `.btn.glass` | Four cards, 4:7, each a full sentence of eight words or fewer and a two- or three-word pill; each card links to a view. `.feed-title` shows only when the split stacks. |
| Display block | `.big`, `.display` | Inside `.feed`, under the cards. Three to five words with a full stop, one muted sentence, one ink pill. Also the 404 (with a yellow and an outline pill). |
| Directory | `.directory`, `.label`, `ul.cols`, `.more`, `.sep` | Inside `.feed`. Two to four groups of three to six links, each to a filtered view or section; a second H2 group under a hairline. |
| Banner | `a.banner`, `.box` | Inside the Stories wall after the first row (it spans the grid). One per site at most: a gift, a drop, an offer. |
| Breadcrumbs | `nav.crumbs`, `.tagpill[aria-current]` | Product and profile pages: home, the list, then the current page as a grey pill. |
| Page head | `.page-head`, `.badge`, H1, muted line | Every inner page. One badge icon per page. |
| Filter pills | `.pills[data-filter="<group>"]`, `.pill-o[data-value]`, `[data-count="<group>"]`, `[data-list="<group>"]`, `[data-empty="<group>"]`, `[data-reset="<group>"]` | "All" (or "For you") first, then four to six kinds matching the tiles' `data-cat`. `applyFilter(group, value, q)` also takes search words. |
| Nights | `article.night[data-cat]`, `.media`, `.date`, `.meta`, `[data-spot][aria-pressed]` with `.when-off` and `.when-on` | `data-spot` is the night's id; saved spots stay on this device. Date chips are short ("Fri 4 Dec"). |
| Stories wall | `a.lens` with `data-id`, `data-cat`, `data-u`, `data-date`, `data-likes`, `data-place`, `data-sound`, `data-caps` (snaps separated by `|`), `data-text`; `.media`, `.av[data-u]`, `strong`, name | The viewer reads everything from here. Two to four snaps per story. `data-likes` is optional: drop the count from the viewer if the brief has no real numbers. |
| Story viewer | `.viewer-page`, `.updown` with `#v-up`/`#v-down`, `#frame`, `#v-img`, `#v-bars`, `#v-pause`, `#v-cap`, `.frame-who#v-who3`, `.tap[data-step]`, `.actions` with `.rail-av#v-av3`, `#v-like`, `#v-likes`, `#v-com`, `#v-ncom`, `[data-share]`, `#v-more`; `.side`, `#v-person`, `#v-title`, `.rel` with `#v-rel1`/`#v-rel2`, `#v-text`, `#v-sound`, `#v-place`, tabs `#t-com`/`#t-next`/`#t-snaps`, `#v-notes`, `#v-say`, `#v-send`, `#v-next`, `#v-snaps` | `openStory(id)` fills it, including the author's profile link, the related pills and the comments (`NOTES` from the crew plus the visitor's own, kept on this device). On phones the frame is full-bleed with the rail over it. Each snap shows for `SNAP_MS` with a new crop (`POSITIONS`); the last snap goes to the next story. The static markup is the first story, for pages without JavaScript. |
| Profile | `#/crew?u=<id>`: `#pf-crumb`, `#pf-av`, `#pf-name`, `#pf-role`, `#pf-place`, `#pf-bio`, tabs `#t-pf-stories`/`#t-pf-nights`, `#pf-sort`, `#pf-grid` of `a.snapt`, `#pf-nights` | `renderCrew(id)` reads `PEOPLE` and copies the person's story tiles (`data-u`) and nights (`data-host`). Sort by newest (tile order) or most liked. The static markup is the first person. |
| Pass | `.pass.on-dark`, `.pass-mark`, `ul.perks`, `[data-spot="pass"][data-toast]`, `.fine` | A membership, a season ticket or supporters' club. Four or six perks, each a coloured round icon, a bold line of four words or fewer and one short sentence. The yellow pill holds the pass on this device; the price is fine print under it. |
| App | `.app`, `.block`, `.phone` with `.ticket`, `.stub`, `.stores`, `a.store` | Only when the brand has a real app. Block one: a three- to five-word title, one sentence, a black pill. Block two: a ticket stub, an H2, one sentence, two store buttons linking to the real stores. |
| Course | level pills `[data-level][role=tab]` controlling `ol.weeks`, `.panel`, `.price`, `.ticks`, `form[data-form="course"]` | Two to four levels, four to eight weeks each. The form's level select stays in step with the tabs. |
| Shop | `a.prod` with `data-id`, `data-cat`, `data-price`, `data-sizes` (separated by `|`, empty for one size), `data-text`; `.media`, `.tag` | `.tag` marks rentals or new items, one word. |
| Product | `#i-img`, `#i-title`, `#i-price`, `#i-text`, `#i-sizes-field`, `#i-sizes` (radio pills), `#i-hold`, `.acc` | `renderItem(id)` fills it from the tile. Holding needs a size; the choice stays on this device. |
| About | `.strip` (three photos), `.prose`, `.stats`, `#crew`, `.crew`, `.person`, `#visit`, `.visit`, `dl.hours` | Stats only with real numbers. One `.person` per real person. |
| FAQ | `.help`, `.ask` with `#faq-q`, `[data-faq-group]` H2s, `.list`, `details` > `summary` (a `.round` icon and the question), `[data-faq-count]`, `[data-faq-empty]`, `.still` | Like a help centre, without a page badge. Two or three groups of three to six questions. Native `details`; `?at=<id>` opens and scrolls to one; the search hides rows, lists and headings that do not match. |
| Contact | `form[data-form="contact"]`, `#c-topic` (`?topic=` preselects), `.panel` | Name, email, topic, an optional number, message. |
| Phone parts | `.m-intro`, `.peek`, `#search-open`, `.menu-ic`, `.mk`, `.app-link`, `nav.tabbar` | Shown below 600px only. The tab bar has four sections, one word each; the router marks the current one. |
| Footer | `.site-footer`, `.safety`, `nav.links` > `.links-in`, `.lang`, `.foot`, `nav.dock` | Home: the safety sentence with a yellow link. Inner pages: four link columns (two on phones) of two to six links. Every page: the black legal bar with four links, the copyright and back to top. `.dock` repeats it fixed to the bottom of wide screens on home and in the viewer. |

## Forms

| Form | `data-form` | Fields | Success says |
|---|---|---|---|
| Guest list (join column) | `signup` | first name; email or phone; skate size | the name and where the line-up will go |
| Course booking | `course` | name, email, level, start date, age confirmation | the start date and the email |
| Contact | `contact` | name, email, topic, group size, message | when we answer |

Every form: labels above fields, `required` and types for validation, `aria-describedby` pointing at an `.err` in reserved space, the click on the submit button handled (not only `submit`), "Sending…", then the `.done` card. Nothing is sent; to deliver, connect a real endpoint (see `references/kanorio.md`).
