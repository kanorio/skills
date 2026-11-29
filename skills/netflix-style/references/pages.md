# Pages and sections

Every view in `assets/template.html` is a `<div data-view="name">` inside `<main>`, reached by `#/name` links. Each view says how the header looks with `data-head` (`landing`, `inner`, `flow`, `paper`, `auth`, `masthead`, `compact`) and, when the footer changes, `data-foot` (`paper`, `dim`); the router copies both onto `<html>`. Views with `class="paper"` use the white palette in both themes. In a framework project each view becomes a real route and the header takes a variant prop.

## Recipes by kind of site

Pick the closest recipe. Keep the order; drop rows the brief cannot fill.

| Site | Views | Home sections, in order |
|---|---|---|
| Documentary or video membership (the template) | home, browse, library, title, watch, plans, join, signin, help, journal, article, about, privacy, 404 | poster wall hero with email start, arc, numbered posters, reason cards, FAQ, email start again |
| Online course platform | home, browse (as the course catalog), library (all courses with filters), title (as the course page: Extras become previews, Episodes become Lessons), watch (as the lesson player), plans, join, signin, help, journal (as the blog), about, privacy, 404 | hero with email start, numbered posters as a learning path ("Start with these, in order"), reason cards (projects, certificates, mentors), FAQ |
| Independent film or documentary studio | home, browse (films), title (as the film page with trailers and credits), watch (trailers), journal (press and stories), article, about, help (press and contact), privacy, 404 | hero wall of the studio's own films, a plain poster row (numbers only with real data), reason cards about screenings and rights, FAQ |
| Event or conference recordings | home, browse (by year and track), title (as an event with its talks), watch, plans (as passes), join, journal (recaps), help, privacy, 404 | hero with the next edition, rows by year or track, reason cards, FAQ |
| Single series or show | home, title (as the show page), watch, plans, join, journal (episode guides), help, privacy, 404 | hero with the show's art, numbered episodes as the poster row, reason cards, FAQ |

Header, footer, home and 404 always ship. A title page can be one view filled from data (the template) or one page per title in a real project; keep the same anatomy.

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Header | `.site-header`, `.brand` (`.word`, `.mono`), `.head-end`, `.search` (`#search-btn`, `#q`), `.box.landing-only` (a Browse link on the landing), `#menu-btn` and `#menu`, `#theme-toggle`, `.signin` | Absolute, scrolls away. Typing in `#q` opens the catalog filtered. `.not-landing` and `.landing-only` switch parts by `data-head`. |
| Poster wall hero | `.hero`, `.wall` (24 `img`, the script adds copies up to 44), `.hero-in`, `.display`, `.sub`, `.start[data-form="start"]`, `.start-row`, `.field` | One headline, one price line, a prompt and the email start. Wall images are decorative (`alt=""`). |
| Arc | `.arc` | Always directly after the hero. Decorative (`aria-hidden`). |
| Numbered posters | `.top10`, `.slider`, `ol.rail#top10 > li.rank-item`, `a.art[data-preview]`, `.rank` | Ten at most. Links marked `data-preview` open the dialog instead of navigating. |
| Reason cards | `.features`, `.feature`, `h3`, `p`, `.orb` with `--h` (hue) | Four cards, one line icon each in a glossy orb. |
| FAQ | `#faq .faq details`, `summary` with the plus icon, `.ans` | Six questions; works without JavaScript. |
| Curved screen | `.screen`, `.wall[data-wall="36"]` (filled from the landing wall) or `.screen-frame` (`img.screen-art` and `.screen-ctl` with pause, sound and a full-screen link to the player), `.screen-in`, `.start` with `.field.pill` and `.btn.pill` | The lower edge bows upward through a radial mask; keep 56px or more bottom padding so content clears the curve. On phones a catalog screen runs edge to edge and centers its content; a title screen turns its frame into a 16:9 rounded box above the centered content. |
| Rows | `#rows` (built from `ROWS`), `.sec`, `.sec-head` (a linked `h2` with a chevron), `.slider > .rail` | Each row copies cards from the catalog grid; rows with fewer than four titles are skipped. |
| Poster card | `article.card[data-id][data-kind][data-topics][data-year][data-by]`, `a.cover`, `.art` (`img`, `.orig`, `.corner`, `.flag`, `.tt`), `.cap`, `.card-meta` | The catalog grid is the single source: rows, the dialog and the title page read names, artwork, kind, topics, year and maker from these cards. |
| Plans section | `[data-plans]` slots filled from `template#plans-tpl` (`.pcards`, `.pc` with `--pa`/`--pb`, `.tag`) | Browse and title pages. |
| Ambient glow | `.ambient > img` (first child of `.page-pad`) | Browse and title views: the featured artwork blurred behind the whole page, fading before the footer. |
| Banner and dock | `.banner` (`.wall[data-wall]`), `.dock > .btn.pill` | The dock is sticky at the bottom of browse and title views and appears (`.dock.on`) only once the screen's own form has scrolled away; full-page screenshots hide it. |
| Catalog | `#h-lib`, `#lib-topic`, `[data-kind-filter]`, `#lib-q`, `#lib-sort`, `[data-lib-count]`, `[data-lib]`, `[data-empty]`, `[data-clear]` | `#/library?kind=workshop&topic=food&q=salt&sort=az` preselects. The H1 follows the kind. |
| Title page | `.ambient`, `.subnav` (`[data-eps-link]`), `#t-screen.screen.title-screen` (`[data-pause]`, `[data-mute]`), `.info-card` (`[data-d-name]`, `.dots` with `[data-d-year]`, `[data-d-count]`, `[data-d-rating]`, `[data-d-format]`, `[data-d-blurb]`, `.credits`), `#extras [data-d-extras]`, `#episodes[data-d-eps]` (`#d-season`, `[data-d-list] .ep`), `.dgrid .dcard`, `#more [data-d-more]`, `#t-plans` | `#/title?id=…`. Films hide Episodes. Episode and extra cards open the player. |
| Dialog | `dialog#preview`, `#m-img`, `#m-title`, `#m-tags`, `#m-blurb`, `#m-page` | Opened by `data-preview` links; Escape, the X or a click outside closes it. |
| Watch | `#stage`, `#w-art`, `#w-big`, `#w-range`, `#w-now`, `#w-total`, `#w-toggle`, `[data-w-seek]`, `#w-title`, `#w-sub`, `#w-next`, `#w-back` | `#/watch?id=…&s=1&e=2`. |
| Plans (step 1) | `.flow.wide`, `.ring`, `.step`, `.checks`, `.plans`, `label.plan` with `--pa`/`--pb` and `input[name="plan-pick"]`, `.plan-top`, `.tick`, `dl`, `#plan-next` | Three plans at most. On phones only the chosen plan shows its rows. `#/plans?plan=studio` preselects. |
| Join (step 2) | `.flow`, `[data-form="join"]`, `#j-email`, `#j-pass` with `[data-reveal]`, `fieldset.choices[data-group-required]`, `.check`, `.btn.xl`, `[data-success="join"]` | `#/join?plan=studio&email=…` preselects; every email start sends people here. |
| Sign in | `.auth`, `.auth-in`, `[data-form="signin"]`, `[data-next-step]` (password, revealed after the email), `.gethelp`, `[data-success="signin"]` | The button's `data-then` becomes its label on the second step. |
| Help | `.help-top`, `.hsearch #h-q`, `.popular`, `.topic` (`#billing`, `#watching`, `#account`) with `details`, `[data-h-empty]`, `.qlinks`, `.more-help`, `#contact` with `[data-form="contact"]`, `#c-topic`, `[data-success="contact"]` | `#/help?topic=pitch&at=contact` preselects the topic and scrolls to the form. The search filters the questions in place. |
| Journal | `.masthead` (`.mast-word`, `.mast-nav`, `.mast-pop`), `a.j-hero`, `.j-lead .headline`, `.jsec`, `.jsec-h`, `.jgrid`, `.jgrid.four`, `.jcard`, `.see`, `.jbanner`, `.band .latest .side`, `.jfeature` (picture, `.tt`, `.jacts` round labelled links) | Story links go to `#/article`; in a real site, one page per story. |
| Article | `data-head="compact"`, `.masthead.compact`, `img.a-hero`, `.a-head` (`.kicker`, `.headline`, `.dek`), `.a-body` (`.byline`, `.note`, `h2`, `figure`), `.upnext` with `[data-upnext-close]` | Body links are underlined in red. |
| About | `.about-hero .mega`, `.tiles`, `.statement`, `.through` with `.through-h` and `.orb` rows | |
| Privacy | `.legal`, `.back`, `.prose`, `#cookies`, `#terms` | `#/privacy?at=terms` scrolls to the terms. |
| 404 | `data-view="404"`, `.lost`, `.code` | Any unknown route lands here. |
| Footer | `.site-footer`, `.foot-q`, `.foot-links` (16 underlined links), `.lang`, `.foot-base` | Dense on purpose. Replace the language picker with the real list or delete it. |

## Routing and state

- Links that start with `#/` change the view; `?key=value` after the view name is passed to it, and `?at=<id>` scrolls to an element inside it. Plain `#id` links scroll inside the current view and open a `details` they point at.
- The document title is the view's H1 followed by the site name (title pages use the title's name).
- `TITLES` in the script holds what a title page needs per id: rating, format, blurb, and `seasons` (arrays of `[title, minutes, description?]`) or a `runtime` in minutes for films. Kind, name, artwork, topics, year and maker come from the catalog card with the same `data-id`, so the single-file build keeps its embedded images.
- The theme lives in the template's `store` wrapper under `ferrotype-theme`.
- The watch view runs a simulated clock. With real video, put a `<video>` element in `#stage` in place of the image, call `play()` and `pause()` from `setPlaying`, and drive `watch.pos` from its `timeupdate` event. The title page's preview controls pause a slow push on the artwork; with a real trailer, drive a muted `<video>` instead.
- In a framework project, make each view a route (`/browse`, `/titles/[id]`, `/watch/[id]`, `/journal/[slug]`), keep the poster card as one component used by rows, grids and More like this, and keep the same query parameters for filters.
