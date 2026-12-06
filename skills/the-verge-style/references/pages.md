# Pages and sections

Every view in `assets/template.html` is an element with `data-view="name"`, reached by `#/name` links. The view's `data-head` value colors the shared header. In a framework project each view becomes a real route.

## Recipes by kind of site

Pick the closest recipe. Keep the order; drop blocks the brief cannot fill. This style suits anything that publishes several times a day and has a voice: news, reviews, a newsletter with a stream of short notes, a podcast with a community.

| Site | Views | Front page, in order |
|---|---|---|
| Tech or culture news site (the template) | home, section, story, review, feature, author, podcast, search, subscribe, newsletters, about, contact, privacy, 404 | lead card over picture + four small stories beside the stream, the newsletter promo in the stream, most popular beside "More from the desks", one themed group (a lead with a large picture and three rows), the latest headlines from four desks |
| Review site or buying guide | home, section (as reviews), review, author, search, newsletters, about (with "How we review"), contact, privacy, 404 | lead review, small reviews, a stream of short "deal" or "first look" notes, most popular, rows per product type |
| Newsletter or independent writer | home, story, author (as about), newsletters, subscribe, privacy, 404 | lead story, a stream of quick posts as the main column, the newsletter promo, most popular; drop the section rows |
| Podcast or video show | home, podcast (as the episode list), story (as show notes), author (as host pages), subscribe, about, contact, privacy, 404 | lead episode, smaller episodes, a stream of clips and notes, most played |
| Company newsroom or product blog | home, section (as topics), story, author, search, newsletters, about, contact, privacy, 404 | lead announcement, four smaller posts, a stream of short updates, one row per product area |

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Header | `.masthead`, `.head`, `.mast-top`, `.tag-sub`, `.signin`, `.mast-nav`, `.wordmark`, `.nav`, `.tools`, `#theme-toggle`, `#menu-open`, `.watermark` | Painted with the active view's head color. Six section links at most; the active one is underlined. The watermark is the brand name, cropped. On the front page below 600px the wordmark moves to its own row under the tools at about 80 percent of the screen width; keep it one word so it fits. |
| Home watermark | `.home-wm` | The vertical wordmark in the left margin of the front page, bleeding off the left edge, shown only from 1400px. Decorative (`aria-hidden`). |
| Menu drawer | `#menu` (`.drawer`), `#scrim`, `#mq`, `#mq-go`, `.modes`, `details.menu-sec`, `.drawer-wm` | Opens from the right, 360px wide, full screen below 600px. Search (Enter opens the search view), light, dark and system switch, sections as `<details>` with their topics, secondary links. Closes with Escape, the close button, the scrim and any link. |
| Minibar | `#minibar`, `#mini-title`, `#mini-count` | Slides in on the story, review and feature views after 560px of scrolling. |
| Front-page switch | `.home-tabs`, `.seg [data-tab]` | Phones only: "Top stories", "Latest" and "Following" swap between the stories column and the stream. |
| Lead | `.lead`, `.lead-card` | A 3:2 picture with a white card overlapping its bottom: kicker, condensed title, serif dek, byline. |
| Small stories | `.smalls`, `.card-s` | Two by two: square thumbnail, sans headline, meta. |
| Stream | `.stream`, `.stream-bar`, `#stream-latest`, `#stream-following`, `.quick`, `.row`, `.bubble` | Quick posts and rows in time order. "Following" lists only stories from followed sections and writers, with an empty message and a link to a section when nothing is followed. |
| Newsletter promo | `.promo`, `.inline-form[data-form="newsletter"]`, `#lo-email`, `#lo-err` | One newsletter, one sentence, one field and a button; success replaces the form. |
| Most popular | `.home-pop`, `#home-popular` (`.numbered`, numbers in lilac squares); on inner pages `.rail .popular` with `.vlabel` | Five items. The vertical label is decorative; the heading stays in the markup for screen readers. |
| More from the desks | `#more-desks` | Beside the front page's most popular: four rows with thumbnails from stories not shown above. |
| Themed group | `.group-wrap`, `#keep` (`.group`, `.group-lead`, `.group-list`) | A title with a one-line subtitle, then a lead (3:2 picture, headline, serif dek) beside three rows with thumbnails, for an issue, a series or a package. One column below 900px. |
| Latest from the desks | `.desk-latest`, `#desk-cols` (`.desk-col`) | Four columns, one per desk: a "Latest from" label and the desk name over its three newest headlines with dates. Text only, so no picture repeats on the front page. Two columns below 900px, one below 600px. |
| Hub head | `.head.hub-head`, `.mega`, `.hub-intro`, `.follow` | Section, author and podcast titles. The follow button stores its state. |
| Hub leads and river | `#sec-leads`, `.hub-body`, `#river`, `.chips [data-filter]`, `#more`, `.empty` | Two lead cards, then rows with a thumbnail. Leads skip pictures listed in `THUMB_ONLY`; a single lead becomes one wide card with the picture beside its text, and a section with none starts at the river; chips filter the river by kind (all, news, reviews, features, quick posts); "More stories" reveals the rest. |
| News article | `.news-head`, `.topics`, `.art-dek`, `.byline`, `.actions`, `.hero-pic`, `.art-body`, `.prose`, `.drop`, `.pull`, `.followbox`, `#talk` | White head, full-width picture, serif column with a rail of most popular. |
| Review | `.art-head`, `.art-grid`, `.lined`, `.scorecard`, `.score`, `.goodbad`, `.buy`, `.btn-buy`, `.disclose` | Title on ruled lines beside a square picture on a lime head; the scorecard sits in the text after the first paragraphs. |
| Long read | `.feat-head`, `.feat-body`, `.fig`, `.cap` | Ink head with the picture across the 1100px container (edge to edge on phones), the condensed title and a wide one-line serif dek, then the column with a drop cap and figures. The one place for a collage. |
| Closing band | `.band[data-band]`, `.band-grid`, `.grid3`, `.tops` | Mint band before the footer on articles: three cards from the same section and a short list. Filled by script from `data-band`, skipping pictures already shown in the same view and pictures listed in `THUMB_ONLY`. |
| Author | `.person`, `.portrait`, `#au-role`, `#au-bio`, `#au-stack`, `#au-follow` | Portrait circle, role, bio, links, then the writer's stories. `?w=` picks the writer. |
| Podcast | `#episodes`, `.episode`, `.player`, `.play`, `.ep-links` | Each episode has a picture, a play button that toggles, a progress bar and listening links. |
| Search | `.search-head`, `.searchbox`, `#q`, `#q-go`, `#search-count`, `#search-list` | Matches title, dek, writer and section; shows a count and an empty message. `?q=` fills it. |
| Membership | `.sub-head`, `.straddle`, `.sub-intro`, `.plans`, `.plan[data-plan]`, `.ribbon`, `.student`, `.perks`, `#join`, `.faq` | Two plans; "Start" buttons preselect the plan in the form and scroll to `#join`. The FAQ uses `<details>`. |
| Newsletters | `.page-head`, `.nl-grid`, `.nl`, `.tile`, `.check`, `#n-email`, `#nl-submit`, `#nl-err` | Free and members-only groups of tiles; ticking tiles updates the count on the button; the form needs one tile and an email. |
| About | `.measure`, `#review`, `.desks`, `#ethics` | Mission, how reviews work, the masthead of editors by desk, ethics. |
| Contact | `.form[data-form="contact"]`, `#c-topic`, `#c-name`, `#c-email`, `#c-msg` | Topic select (`?topic=` preselects it), name, email, message, a consent box. |
| Privacy and 404 | `[data-view="privacy"]`, `[data-view="404"]`, `.err404` | Sample policy text; the 404 view catches unknown routes with a link back to the front page. |
| Footer | `.foot`, `.foot-top`, `.foot-links`, `.foot-small`, `.socials`, `.foot-legal` | Ink, large wordmark, links, small links, round social icons, legal line. |

## Routing and state

- Links that start with `#/` change the view; `?key=value` after the view name is passed to it (`#/section?c=science`, `#/author?w=mika`, `#/search?q=tram`, `#/subscribe?plan=annual&at=join`, `#/contact?topic=tip`).
- `at=` scrolls to an element ID inside the view after it opens.
- The `titles` map and the `BRAND` constant in the script set the document title per view; section titles and intros come from `SECTIONS`, writers from `PEOPLE`, and every list, row and band from `STORIES`.
- Pictures are referenced by key. The `IMAGES` map in the script lists each file once (`tram: "images/tram.webp"`); static tags carry `data-img="tram"` and are filled on load, and each story's `img` is a key. `inline.mjs` then embeds each file a single time however often it is used. Never repeat a picture within one view. `THUMB_ONLY` lists keys whose pictures only hold up small; section leads, bands and the themed group lead skip them.
- The theme is stored under `overtone-theme` and follows the system when unset; followed sections, writers and shows are stored under `overtone-follows`. Storage is wrapped so the page still works in a sandbox that blocks it.
- The story, review, feature, author and podcast views stand for every item of their kind. In a real build, generate one page per article, review, writer and episode from data and point each headline, byline and card at its own page.
- In a framework project, replace the router with real routes and keep the same URLs where possible (`/tech`, `/story/<slug>`, `/review/<slug>`, `/author/<slug>`, `/search?q=`).
