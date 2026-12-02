# Pages and sections

Every view in `assets/template.html` is a `<div data-view="name">` inside `<main>`, reached by `#/name` links. The header and footer sit outside the views and stay on every page. In a framework project each view becomes a real route and each repeated card a component.

## Recipes by kind of site

Pick the closest recipe, keep the section order and drop what the brief cannot fill. The cast (`heroes`) is the heart of this style: whatever the site, find the people, characters or teams that can stand in the frames.

| Site | Views | Home sections, in order |
|---|---|---|
| Board game or tabletop game (the template) | home, heroes, hero, guide, news, post, rules, editions, events, join, support, about, legal, 404 | scene hero with logotype, latest news, choose your hero (ring), expansion band (diamond), ways to play, finale scene |
| Indie video game | home, heroes (characters), hero, guide (how to play), news, post, rules (patch notes), editions (as store editions or platforms), join (wishlist or beta sign-up), support, about, legal, 404 | scene hero with a trailer button, news, characters, the update or season band, game modes, finale with the wishlist |
| Tabletop or role-playing club, guild, larp group | home, heroes (as members or player characters), hero, news (session reports), post, events (sessions), join (as membership request), support (as FAQ and code of conduct), about, legal, 404 | scene hero, next session strip from events, the cast, the current campaign band, ways to take part, finale with the join form |
| Fantasy novel or comic series | home, heroes (as characters), hero, news (as the author's updates), post, editions (as books and formats), events (signings), join (newsletter), about (the author), legal, 404 | scene hero with the series name, latest updates, the cast, the new book band, reading order as "ways to play", finale with the newsletter |
| Esports or competitive team | home, heroes (as the roster with roles), hero (player profile), news, post, events (matches), editions (as merchandise or memberships), join (fan club), support, about, legal, 404 | scene hero, latest results, the roster by role, the season band, the schedule, finale |
| Themed event or festival | home, heroes (as guests or performers), hero, news, post, events (programme), editions (as tickets), join, support, about, legal, 404 | scene hero with dates, news, the line-up, the venue band, ticket types as ways to play, finale |

Header, footer, home and 404 always ship. A detail per hero and per post is one view filled from data in the template; in a project, one page per item with the same anatomy.

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Header | `.site-header`, `.bar`, `.brand` with `.wordmark`, `.nav` with `.dd` and `.dd-panel`, `.caret`, `.head-end`, `#theme-toggle`, `.btn.arcane.sm`, `#menu-btn` | Seven links at most, two of them with a dropdown panel (opens on hover and keyboard focus). The current section gets `aria-current`: the grey pill with a gold line. |
| Menu | `#menu`, `.menu-top`, `[data-menu-close]`, `.menu-search` with `#menu-q`, `.menu > a`, `.menu .btn` | Below 1280px: a full-screen dark sheet with the mark, a close button, a search that filters the roster on Enter, the links with carets and a full-width blue button. Escape, a link or the close button shut it. |
| Promo strip | `#promo`, `.promo-mark`, `.promo-tag`, `.promo-btn`, `#promo-x` | Fixed to the bottom of every page until closed (remembered under `gloamreach-promo`). One announcement, one button. Delete it when there is nothing to announce. |
| Home hero | `.scene.hero.sc-vale`, `.mist`, `.embers`, `h1` with `.kick`, `.logotype`, `.tagline`, `.btn.framed` | The H1 is the whole stack: kicker, name, tagline. One framed button. |
| Card row head | `.row-head` with `h2.big.m` and `a.link` | Every row of cards (latest news, more heroes, related articles) is titled in the small italic display with "View all" on the right. Eyebrows only label topics and categories. |
| News strip | `.strip.stone`, `.row-head`, `#home-news`, `#news-rule`, `[data-strip]` | Filled with copies of the first three news cards. Below 900px it scrolls sideways with a progress rule and arrows. Hidden without JavaScript (the news view still shows). |
| Choose your hero | `#choose.stone` with `svg.crest`, `.duo`, `.classes .cls[data-cls]`, `#cls-rule`, `[data-cls-step]`, `figure#pick` with `.ring-stage`, `svg.ring`, `#pick-img`, `#pick-name`, `#pick-title`, `#pick-link` | Each class button shows the first hero of that class from the roster. Five classes at most; with fewer, the rule's segment widens (`--w`). |
| Feature band | `.scene.flip.band` (picture on the left) or `.scene.band`, `.diamond-stage` with `.figure`, `.duo`, `.lead`, `.btns` | One hero or object in the double diamond; one or two buttons. |
| Ways to play | `#play.deep`, `.modes .mode[data-mode]`, `#mode-show`, `.disc`, `#mode-img`, `#mode-name`, `#mode-text` | Two to four modes. `MODES` in the script holds names, texts and alt text; pictures come from the buttons. |
| Finale | `.scene.finale` | A kicker pair, one sentence and one framed button. |
| Banner | `.banner` with `svg.crest`, `.duo` or `.big` | A short navy band that starts news, events, editions and support. Heroes starts with a light centred header (`.roster-head`); hero, guide, join, about and 404 start with a scene; post and rules start with the article header. |
| Roster | `.roster-head` (kicker pair, lead, one gold button), `.filters`, `[data-chips="roster"]`, `#roster-q`, `#roster-sort`, `#roster-count`, `ul#roster > li.hcard[data-id][data-cls][data-diff]` with `style="--hue:…"`, `[data-empty="roster"]`, `[data-clear]` | The roster is the source of truth: name, class, difficulty, art and hue come from these cards. `#/heroes?class=warden` preselects. Four columns, three below 1024px, two below 720px. |
| Hero detail | `#hd.scene.hd` with `#hd-img.hd-fig`, `.hd-name` (`[data-h="title"]` over `[data-h="name"]`), `[data-h="lore"]`, `.facts .fact` (`[data-h="glyph|cls|pips|level"]`); the navy ability band `.abilities .ab[data-ab]` with `.ab-tile` and `.ab-name`, `#ab-show` with `#ab-pic` and `#ab-items .ab-item`; the art gallery `#look-stage`, `.look[data-look]` (with `--tint`), `#look-rule`, `[data-look-step]`; `#pairs` | `#/hero?h=id`. `HEROES[id]` holds title, lore and four `[name, text]` abilities; the scenes follow the class (`SCENES`); `--hue` sits on the view. Every `[data-hero-img]` takes the hero's art. The static markup is the first hero, so it reads without JavaScript. |
| How to play | `data-view="guide"`: `.scene.page-hero` (`.kick-mc`, `.big`), the white `.basics` intro (`.big`, `.lead`, `.wide-art`), `.scene.intro-band`, `.step.split` with `.toggles[data-toggles] .tog[data-x][data-y][data-name][data-text]` and `figure.map` (`.map-art`, `.pin`, `figcaption`), `.finale` | Two to four steps. Each toggle carries its marker position (percent of the board) and its caption; the static caption is the first toggle's. `#/guide?at=classes` scrolls to the class step. |
| News | `[data-chips="news"]`, `#news-count`, `ul#news-list > li.ncard[data-id][data-topic]`, `.play` on video cards, `.more` with `#news-more` | `#/news?topic=media` preselects. Nine cards in the template; six show until "Show more". The media topic doubles as the gallery of trailers, wallpapers and music. |
| Article | `.post-head` with `.post-blur` (`#post-blur`), `.post-art` (`#post-img`), `.post-titles` (`[data-p="title|sub"]`, `.post-rule`, `.post-meta` with `[data-p="topic|by|date"]`), `.prose[data-p="body"]`, `.post-foot`, `.related #read-next` | `#/post?p=id`. Title, subtitle, topic, date and picture come from the news card; `POSTS[id]` holds the byline and the body (`"## "` starts a subheading). |
| Rules updates | `article.patch-page` (always navy) with the article header, `.patch-intro`, `[data-chips="rules"]`, `.psec` sections (`.phead`), the highlights `.pbox.hl`, `ul.changes > li.pbox.change[data-tag]` with `.who` (`.portrait` or `.portrait.deck`, `h3`, `.tag`), `q`, `.ab-line` with `.gbox`, `ul.vals` with `.to`; `.earlier` | One update per page, as patch notes. Tags are `new`, `changed`, `clarified`; write values as `old ⇒ new`. A `[data-psec]` section with nothing left after filtering hides. Earlier updates are a short list of links. |
| Editions | `.editions > article.ed`, `.ed.featured` with `.flag`, `.box.sc-*`, `.price`, `.stats` | One to three cards. Buttons go to `#/join?edition=id`, which preselects the radio. |
| Events | `[data-chips="events"]`, `#event-count`, `ul#events > li.ev[data-kind]`, `.ev-date`, `[data-seat]`, `#seat`, `[data-form="seat"]`, `#s-event`, `[data-step]`, `#s-seats` | The form's options are built from the event cards. "Save a seat" picks the date and scrolls to the form. |
| Join | `.scene.sc-gate.band.on-scene`, `.big.xl`, `[data-form="join"]` with underline fields, `.choices .choice`, `.check`, `[data-success="join"]`, `.join-art` | The pre-order or newsletter sign-up, set straight on the scene with no card. Consent is a required checkbox. |
| Support | `#faq-q`, `.faq-group` (`#rules-help`, `#orders`, `#pieces`), `details.qa`, `.aside-card`, `#contact`, `[data-form="contact"]`, `#c-msg-count` | `#/support?at=contact` scrolls to the form. |
| About | `.scene.sc-thorn.band`, `.cols`, `.timeline`, `.team`, `.values` | People are names and roles in text; no portraits unless supplied. |
| Legal | `.legal-text` with `#privacy`, `#cookies`, `#terms` | `#/legal?at=terms` scrolls. |
| 404 | `data-view="404"`, `.scene.lost` | Any unknown route lands here. |
| Footer | `.site-footer`, `.foot-bar`, `.foot-base`, `.socials`, `.fine`, `.foot-links`, `.spec` | The spec tile holds facts about the product (age, players, length); replace or delete it. |

## Routing and state

- Links that start with `#/` change the view; `?key=value` after the view name is passed to it, and `?at=<id>` scrolls to an element inside it. Plain `#id` links scroll inside the current view.
- The document title is the view's title followed by the site name; hero and article titles use the item's name. Hero detail lights up Heroes in the nav, articles light up News.
- The theme and the closed promo strip live in the template's `store` wrapper under `gloamreach-theme` and `gloamreach-promo`; rename the keys with the brand.
- Forms validate on the submit button's click (Enter clicks it), show errors under each field and then a success box. Nothing is sent: connect a real endpoint in a deployed site.
- In a framework project: `/heroes`, `/heroes/[id]`, `/how-to-play`, `/news`, `/news/[slug]`, `/rules`, `/editions`, `/events`, `/join`, `/support`, `/about`, `/legal`; keep the same query parameters for filters, and render the hero cards, news cards and event rows from typed data.
