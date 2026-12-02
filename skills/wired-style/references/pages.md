# Pages and sections

Every view in `assets/template.html` is an element with `data-view="name"`, reached by `#/name` links. In a framework project each view becomes a real route.

## Recipes by kind of site

Pick the closest recipe. Keep the order; drop blocks the brief cannot fill. This style suits anything that publishes often and has more stories than one screen can hold.

| Site | Views | Front page, in order |
|---|---|---|
| Magazine or news site (the template) | home, section, story, feature, review, guide, video, author, search, subscribe, newsletters, about, contact, privacy, terms, 404 | today's picks + lead story + most read, a notes row, the long read, three section desks, a video reel, newsletter band |
| Review or shopping site | home, section (as reviews), review, guide, author, search, newsletters, about, contact, privacy, 404 | lead review, notes row of guides, desks per product area, newsletter band |
| Newsletter or independent writer | home, story, author (as about), newsletters (as the sign-up page), subscribe (if paid), privacy, 404 | lead story, latest as `.cards`, newsletter band; drop most read and the desks |
| Company blog or content brand | home, section (as blog index), story, author, search, newsletters, about, contact, privacy, 404 | lead story with two secondary stories, `.cards` of the latest posts, one desk per product area, newsletter band |
| Podcast or video show | home, section (as episodes), video (as the episode page with notes and transcript), about, contact, privacy, 404 | lead episode, numbered most played, a reel of episodes, newsletter band |
| Report, guide or yearbook | home, section (as chapters), story or feature (as a chapter), about, contact, privacy, 404 | lead chapter, chapters as `.notes`, a feature, newsletter band |

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Edition strip | `.strip` | One line in monospace capitals with one link. An issue date, an event or an offer. Delete it if there is nothing timely. |
| Header | `.site-header`, `.hdr`, `.brand`, `.brand-mark`, `.nav`, `.hdr-end`, `#search-open`, `#theme-toggle`, `.sub-link`, `.progress` | Sticky. Six section links at most; the progress bar shows on the story, feature, review and guide views. |
| Menu | `#menu` (`<dialog class="menu">`), `#q`, `.results`, `[data-latest]`, `#q-status`, `#q-empty`, `.menu-sections`, `.menu-links` | Search filters `.results` by text; Enter opens the search page. Items marked `data-latest` show when the field is empty. Section rows are sans with a small arrow. |
| Tab head | `.tab-head`, `.tab`, optional `.label` link or `.reel-nav` | Opens every content section: heavy rule, black tab on the left, "More" or reel arrows on the right. |
| Rule head | `.rule-head` | The quiet head for utility groups: a 1px ink rule and a bold monospace label. |
| Front page top | `.top-grid`, `.ph`, `.lead`, `.duo`, `.picks`, `.pick`, `.th`, `.trend`, `.most`, `.promo` | Four picks with square thumbnails, one lead story with two secondary stories, five most-read headlines and a promo box, all condensed. The visually hidden `h1` names the site. |
| Notes row | `.notes`, `.note` | Exactly four short items, kicker plus 16px sans headline plus square thumbnail. Also used under the feature and at the end of the long read. |
| Feature | `.feature`, `.feature-text` | One 4:3 picture and a centered headline, dek and byline. |
| Section desks | `.trio`, `.desk` | Three sections, each with its tab sitting on one picture and three sans headline links. |
| Reel | `.reel`, `[data-reel]`, `.play-badge` | A row that scrolls sideways; the arrows in the tab head move it by one screen. Never auto-advances. |
| Newsletter band | `.band`, `.inline-form`, `[data-form="newsletter"]`, `[data-success="newsletter"]` | One newsletter, a sans headline, one field, one button, the fine print. Ends the front page and sits before "Read more" on the story, review and guide; each copy needs its own field IDs. |
| Subscribe strip | `.sub-strip`, `.sub-btn` | The last block of the front page, section, author, search and review views: brand mark, one sentence, "Subscribe ›". The only block in the accent color. |
| Page head | `.page-head`, `.display`, `.dek` | A centered title the size of an article title and one sentence. Top of every list and info view. |
| Section page | `#sec-title`, `#sec-dek`, `.sec-top`, `.big`, `.side`, `.cards` | `?c=` sets the title, the dek and the topic filter from the `sections` map in the script. A 16:9 lead with two side stories, then a row of four cards under a tab. |
| River and topic filter | `.river`, `.chips`, `.chip[data-filter]`, `[data-filterable]`, `[data-kind]`, `[data-more]`, `#more`, `[data-empty]` | Picture-left rows with hairlines. Chips with `aria-pressed`; rows marked `data-more` wait for "More stories"; an empty message when nothing matches. `.river.sq` uses square pictures. |
| Card grid | `.cards`, `.card` | Four across, three under 1100px, two under 820px, one under 520px. |
| Story | `.story-head`, `.tags`, `.name-tag`, `.dek-sans`, `.story-meta`, `[data-save]`, `.story-art`, `.caption`, `.prose`, `.lead-in`, `.pull`, `.figure`, `.author-box`, `.initials`, `.topics`, `.topic` | One story template for every article: a split head, then the text column. The save toggle is remembered with the `store` wrapper. `.story-body` and `.tools` add the sticky letter and Save column on screens 1200px and wider; every `[data-save]` button stays in step. |
| Long read | `data-view="feature"`, `.feature-head`, `.bleed` | A dark full-width head with white name tags and a centered headline, a full-width picture, the same text column, a notes row. |
| Review | `data-view="review"`, `.subnav`, `.rv`, `.rv-head`, `.rv-main`, `.rv-rail`, `.note-aff`, `.verdict`, `.score`, `.wt`, `.buy`, `.btn-pill` | Left-aligned head, picture, affiliate note, score and the two verdict lists, then the text; the buy box sticks in the rail. On narrow screens the box moves above the picture. |
| Buying guide | `data-view="guide"`, `.rv.guide`, `.pick-item`, `.product`, `.pop` | Intro, top picks with links to each `#pick-n`, one product box with pill buttons per pick, "Most popular" in the rail. |
| Video | `data-view="video"`, `.vid`, `.player`, `.play`, `.dur`, `.transcript`, `.up-next`, `.reel` | Player with a play toggle, "Up next" beside it, title, dek, release date and a scrolling transcript, then a reel. |
| Author | `.author-band`, `.author-head`, `.role`, `.bio`, `.river.sq` | Always-dark band with an initials tile, a sans name, the role as a blue monospace link, a bio and a tip link; then square-picture river rows and "More stories". |
| Search | `data-view="search"`, `#sq`, `#sq-go`, `#sq-count`, `#sq-results`, `#sq-empty` | A field with a black button, a count, and the matching river rows. `?q=` fills and runs the search. |
| Plans | `.billing`, `[data-billing]`, `.plans`, `.plan`, `[data-monthly]`, `[data-yearly]` | Three plans, each under its own tab. The switch swaps every price and period line and the billing select. Plan buttons link to `#/subscribe?plan=…&at=join`. |
| Sign-up | `#join`, `.join`, `[data-form="signup"]`, `#s-plan`, `#s-billing` | Picture and a note beside the form. `?plan=` preselects the plan. |
| FAQ | `.faq`, `details`, `summary` | Three to six questions. |
| Newsletter picker | `[data-form="newsletters"]`, `[data-group]`, `.rule-head`, `.nl-grid`, `.nl`, `.nl-top`, `.tick`, `.pill`, `.nl-foot`, `#nl-submit`, `#nl-err` | Framed tiles in groups under rule heads; each tile is a label with a hidden checkbox and a round add button; the submit button counts the picks; at least one is required. |
| About | `.about-lead`, `.cols3`, `#standards`, `.standards`, `.mast` | Mission, three short columns, numbered standards, the masthead. |
| Contact | `.contact`, `.ways`, `[data-form="contact"]`, `#c-topic` | Ways to reach each desk beside the form. `?topic=` preselects the topic. |
| Legal | `.legal`, `.prose` | Privacy and terms. Sample text only: the owner must supply real policies. |
| 404 | `data-view="404"`, `.notfound`, `.big` | Giant number, one headline, one sentence, two buttons. |
| Footer | `.site-footer`, `.foot-brand`, `.foot-cols`, `.foot-legal`, `.foot-base`, `.social` | Always dark. Four link columns, the legal line, small print and channel icons. |

## Routing and state

- Links that start with `#/` change the view; `?key=value` after the view name is passed to it (`#/section?c=oceans`, `#/contact?topic=tip`, `#/subscribe?plan=print&at=join`, `#/search?q=salt`).
- `at=` scrolls to an element ID inside the view after it opens (`#/guide?at=pick-2`).
- The `titles` map and the `BRAND` constant in the script set the document title per view; section titles come from the `sections` map.
- The story, feature, review, guide, video and author views stand for every item of their kind. In a real build, generate one page per article, review, guide, episode and writer from data, and point each card, row, list item and byline at its own page.
- In a framework project, replace the router with real routes and keep the same URLs where possible (`/climate`, `/story/<slug>`, `/review/<slug>`, `/video/<slug>`, `/author/<slug>`, `/search?q=`).
