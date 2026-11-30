# Pages and sections

Every view in `assets/template.html` is an element with `data-view="name"` inside `<main>`, reached by `#/name` links (`#/project?id=sky-orchard`, `#/showcase?genre=puzzle`, `#/item?id=club-hoodie`). Once JavaScript runs, only the active view shows; without it every view shows one after another. In a framework project each view becomes a real route. The header and footer sit outside the views and stay on every page; on home the script adds `on-wall` to `<html>` and the header sits on the art; on log in it adds `dark-page` and the header and footer turn solid dark.

## Recipes by kind of site

Pick the closest recipe. Keep the order; drop rows the brief cannot fill.

| Site | Views | Home sections, in order |
|---|---|---|
| Youth club or after-school activity (the template) | home, showcase, project, events, membership, shop, item, parents, news, post, about, contact, login, legal, 404 | wall with the booking card and badges, two shelves, coming up, at a glance, parent band |
| Independent game studio | home, showcase (as "Games"), project (as the game page with Play, events, badges, updates and credits), shop and item (as merch and soundtracks), membership (as supporter tiers or a season pass), news (as devlog), post, events (as conventions and launches), about (as studio and team), contact (press kit desks), legal, 404 | wall of the studio's own game art with a newsletter or wishlist card, a "Our games" shelf, a "Coming soon" shelf, events, at a glance (platforms, players, languages), press band |
| Online community or club for adults | home, showcase (as members' work or groups), project (as a group or work page), events, membership (as plans), parents (as "How it works" or code of conduct), news, about, contact, login, legal, 404 | wall with a join card (name, email, interests as segments), shelves of groups or work, events, at a glance, a band about the rules |
| Creator collective or school showcase | home, showcase, project, events (as exhibitions and crits), shop and item (as prints and zines), news, about (as tutors), contact, legal, 404 | wall with an enquiry card, shelves by year or course, events, at a glance (intake, length, places), band for applicants |
| Camp, workshop series or kids' activities | home, events (as sessions with a date chip and Save a spot), membership (as passes and session packs), parents (as safety and FAQ), showcase (as last season's work), about, contact, legal, 404 | wall with the booking card, coming up, at a glance (ages, group size, times, price), parent band, one shelf |

Header, footer, home and 404 always ship. A detail page per project or item can be one view filled from data (the template) or one route per entry in a real project; keep the same anatomy.

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Header | `.bar`, `.bar-in`, `.brand` (the mark from `#i-mark` and the name), `.nav` (four links), `form.search[data-search]`, `.bar-end` with `.search-link`, `#theme-toggle`, Log in (`.btn-line.btn-sm`), Join (`.btn-blue.btn-sm`) | 48px, sticky on catalog pages. On home (`html.on-wall`) it is absolute, transparent and dark; on log in (`html.dark-page`) it is sticky and solid dark. Typing in the search and pressing Enter opens `#/showcase?q=…`. Under 1180px the field becomes `.search-link`; under 940px the name hides; on phones `.nav` drops to a second row. Four links, five at most. |
| Wall | `.hero`, `.wall` (`.wall-grid` with 12 `img`, filled to 63 by the script; and about twenty `i.sq` outlines the script places behind every third tile, with `--x`, `--y`, `--s`, `--r` and a color class `.red`, `.blue`, `.orange`, `.teal` or `.pink`), `.hero-in`, `.hero-title` (the H1), `.hero-sub` | Decorative copies of the project art (`alt=""`, `aria-hidden` on `.wall`). The log-in view gets a copy of the whole wall from the script. |
| Card | `.card#join`, `form[data-form="signup"]`, `.card-title`, `fieldset.field[data-group]` with `.trio` (three `select`) or `.seg` (radio labels), `.field` with `label`, `.input`, `.err`, `.fine`, `button.go`, `[data-success="signup"]` with `[data-echo]` and `[data-reset]` | Dark in both themes. `#/?at=join` scrolls here and focuses the first field. The button is see-through until every field is valid, then gets `.ready` and turns white. Four fields at most. |
| Badges | `.ways`, `.caps`, `ul.badges > li` with an icon, `small` and `b` | Two to four badges. Use them for ways to take part, platforms, places or times; never for store logos you do not own. |
| Shelf | `template#shelf-tpl` (`.shelf`, `.head`, `h2 > span`, `.info` with `.tip`, `.see-all`, `.track` with `.arrow.prev`, `.row`, `.arrow.next`) | Built by `makeShelf(title, tip, ids, href, source)` from tiles in the showcase grid (or, with `itemById` as the source, from shop items). `SHELVES` names each shelf; a tile joins a shelf through `data-shelves`. Five or more tiles per shelf, or use a grid. |
| Tile | `article.tile[data-id][data-genre][data-likes][data-plays][data-maker][data-shelves]`, `a` with `img` and `h3`, `p.stats` | The showcase grid (`#grid`) is the source: shelves, the wall, the project page and posts read titles and art from these tiles. Square in shelves, 16:9 in the grid. |
| Showcase | `.page-title`, `.filters#find` with `select.pill.ink#f-genre`, `select.pill#f-sort`, `label.find` with `#f-q`, `#shelves`, `#results` with `#count`, `#grid`, `#empty` | No filter: shelves. Any filter or `?shelf=`: the grid, sorted and counted. `#/showcase?genre=puzzle&sort=plays&q=fox&shelf=jam` preselects. |
| Project | `.proj-top`, `.media` with `#p-img` and `#stage`, `.side` with `#p-title`, `.by` (`#p-by`, the `#i-seal` icon, `#p-team`), `#p-age`, `button.play#play`, `.votes` (`#fav`, `[data-vote="up"]`, `.ratio #p-ratio`, `[data-vote="down"]`), `.tabs` (`role="tab"`), panels `#t-about` (`#p-events` and `.see-more`, `#p-desc`, `.age`, `dl.strip#p-strip`, `ul.badge-list#p-badges`), `#t-updates` (`#p-log`), `#t-credits` (`#p-credits`), `#more` | Filled from `PROJECTS`, `BADGES` and the tile. The static markup is the first project (the no-JavaScript fallback). The event cards are copies of the first three events. Favorites and votes are kept on this device. |
| Events | `.chips#ev-filter` (`.chip[data-kind]`), `.events#event-list`, `article.event[data-kind][data-id]` with `figure` (`img`, `.date`), `.event-body` (`h3`, `p`, a blue `.btn` link or an ink `button[data-remind]`), `#ev-empty` | The home page and the project page copy the first three. Reminders are kept on this device. |
| Membership | `.promo` with `.promo-title` (the H1), `.plans` of `article.plan` (`.plan-top` with `h3` and `.price`, `ul.perks`, a full-width button; a swiped row under 860px with `.dots`), `ul.packs` of rows (`.amt` with an icon, `b` and `s`, `.more-tag`, a `.btn-soft` price), `.faq`, `#gift` with `.gift`, `form.redeem[data-form="redeem"]`, `[data-success="redeem"]`, `.gcards` | Three plans: the first button blue, the others grey. Three to six pack rows. Buttons with `data-add` go to the basket on this device. `#/membership?at=gift` scrolls to the gift band and focuses the code field. |
| Shop | `.shop-head` (`.page-title`, a blue `.btn-sm`), `.tools#shop-find` (`label.find` with `#s-q`, `select#s-cat`), `.drops` (`select.drop#s-maker`, `#s-price`, `#s-sort`, `#s-count`), `.sugg` (chips that fill the search), `#items` of `article.item[data-id][data-cat][data-price]` (`a` with `.thumb` and `h3`, `p.by`, `p.cost`), `#items-empty` | `#/shop?q=hoodie&cat=clothing` preselects. The items are the source for the item page and its Recommended shelf. |
| Item | `.item-top`, `.stand` with `use#it-art` and `.flag#it-flag`, `.fav-row#it-fav`, `.item-side` with `#it-title`, `.by` (`#it-by`, `#it-seal`), `dl.kv` (Price: `#it-was`, `#it-price`), `.buy` (Buy `[data-add][data-now]`, Add to basket `[data-add]`), `dl.kv#it-kv`, `#it-more` | Filled from `ITEMS` and the item tile; the static markup is the first item. |
| At a glance | `dl.strip` | Four to six facts; label over value. |
| Band | `.band`, `h2`, `p`, `.actions`, `.stack` (three `img`) | One per page at most. |
| Parents | `.cards` of `.box` with `.tilt` icons, `.faq details` | Three boxes; six questions, each in its own box. Works without JavaScript. |
| News | `.posts`, `article.post-card` with `img`, `.meta` (`.tag`, `time`), `h2`, `p` | Three columns, two on tablets, one on phones. |
| Post | `.article`, `#post-title`, `#post-tag`, `#post-date`, `#post-img`, `.prose#post-body` | The first post is the static article; `POSTS` holds the others. In a real project, one page per post. |
| About | `.statement` with `em` for the blue words, `.steps` (numbered automatically), `.people` with `.avatar` (`--c` sets its color) | Initials, not photos, unless the user supplies photos they have the rights to. |
| Contact | `.split`, `.panel-box` with `form[data-form="contact"]` (`.two` puts two fields side by side), `[data-success="contact"]`, `dl.desks` | `#/contact?topic=parents` preselects the topic. |
| Log in | `[data-view="login"] .hero`, `.card`, `.login-title` (sentence case, the H1), `form[data-form="login"]`, `.pw` with `[data-reveal]`, `button[data-code]`, `[data-success="login"]` | Front-end only. The one-time code button checks the first field, then shows a toast. |
| Legal | `.article`, `.prose`, `#rules` | `#/legal?at=rules` scrolls to the rules. |
| 404 | `.lost`, `.warn`, `h1`, `.muted`, `.actions` | Unknown routes land here. Plain: no display face, no art. |
| Footer | `.foot`, `nav`, `.foot-base` | On the page background: centered small muted links, then a hairline and one centered line of legal text. |

## Data

- **Tiles** in `#grid` hold what every list needs. Add a project by adding one tile (art, title, genre, likes, plays, maker, shelves), one `PROJECTS` entry (team, age, favorites, made in, updated, alt text, description, log, credits) and one `BADGES` entry (name, description, rarity, won yesterday, won ever) with the same id.
- **`SHELVES`** maps a key to a title and the info tip. **`GENRES`** maps filter values to labels. Keep the `#f-genre` options in step.
- **Items** in `#items` hold the name, drawing, category and price; **`ITEMS`** adds the type, the struck-out price, favorites, the flag, search words, the facts and the description. Keep the `#s-cat` options in step with `data-cat`.
- **`POSTS`** holds every post but the first, with the art id to borrow.
- Images are read from the tiles (`artOf(id)`), never assembled from file names in code, so `scripts/inline.mjs` can embed each one once. Item drawings are `<symbol>`s in the sprite, referenced with `<use href="#p-…">`.

## Real interactions

- **Play.** The template's stage shows a loading bar, then a running clock. For a real game, replace the stage contents with the build: an `<iframe>` of a hosted web build, or a `<canvas>` the game draws into, inside `.media`. Keep the big blue button as the only way to start it.
- **Votes, favorites, reminders, the basket, log in.** Front-end only in the template (kept in this browser). Real accounts, shared vote counts, reminder emails and checkout need a backend.
- **Forms.** The template shows a success state and sends nothing. Wire each form to a real endpoint before launch, and keep the click handler on the submit button.
