# Pages

Every view is a `<section class="view …" data-view="…">` (the post is an `<article>`) inside `<main>`, shown by the hash router. Forum views carry the class `col` and sit in the white centre column between the two rails; the company views carry `wide`, hide both rails and run full width with the navy footer. The router sets `body[data-view]`, `body.is-wide`, the document title from `TITLES`, `aria-current` on the rail, the tab bar and the account menu, and shows the right-rail blocks whose `data-side` lists the view. Hashes that do not start with `#/` are left alone. Routes:

| Route | View | Built from |
|---|---|---|
| `#/` | `home` | `POSTS` from every board; Everything / My boards tabs, Busiest / Most replies / Newest menu, Load more |
| `#/board?b=street-food` | `board` | `BOARDS[b]` and its `POSTS`; tabs Posts / With photos / Guide; `?tab=rules` opens the guide |
| `#/post` | `post` | static post markup; `COMMENTS`; `?c=1` scrolls to the comments |
| `#/boards` | `boards` | `BOARDS` grouped by `CATS` in accordions |
| `#/rankings` | `rankings` | `BOARDS` by posts today; `?tab=creators` shows `CREATORS` |
| `#/search?q=ferry` | `search` | `BOARDS`, topics and `POSTS` matching the query; the query sits in the bar's search field (a field in the column on phones); tabs Best matches / Boards / Topics / Posts, a sort menu |
| `#/topic` | `topic` | `POSTS` carrying the topic tag |
| `#/join` | `join` | static Sign up / Log in tabs and forms |
| `#/app` | `app` (wide) | static download page; the phone screens are filled from `POSTS` and `BOARDS` |
| `#/about` | `about` (wide) | static company page |
| `#/careers` | `careers` (wide) | static title, `REASONS`, roles list filtered by team, job alert form |
| `#/help` | `help` (wide) | static topics and FAQ, filtered by the search field |
| anything else | `404` | static markup |

Without JavaScript every view shows in order with its static content (the first posts of the home feed, the post page with its comments, the join forms, the app, about, careers and help pages); lists built from data stay empty.

## Recipes

**City or neighbourhood forum (the template).** Home, board, post, directory, rankings, search, topic, join, app, about, careers, help, 404. Bylines are districts and schools.

**Campus community.** Boards become faculties, clubs and dorms; bylines are the school and the department; the rankings view shows the most active clubs; careers becomes internships or drops out.

**Hobby or fan club.** Boards become series, teams or crafts; the topic view becomes an event or a release; keep reactions and the creator ranking, drop careers.

**Support or Q&A community.** The post becomes a question with answers as comments, the In order / Most liked pills stay and answers can be marked as accepted, the rules tab and help centre stay prominent, sponsored slots go.

**The web version of a social app.** Lead with the app page, keep the forum views as the logged-out preview with the join bar asking people to sign up, and keep about and careers.

## View anatomy

### Bar and shell (every view)

`.bar`: menu button (phones), logo `#mark` and name, the search form `data-form="search"` (an icon link below 720px), Sign up / Log in, the account menu `#acct-menu`, `#theme-toggle`, Get the app. `.shell`: the rail `#rail` (City feed, Board directory, Busy tonight, a topic link, then the city's boards in `data-list="rail"` with More, then Meet in person), `<main id="main">`, and the right rail `.side` with the board card, one large sponsored card, the partner list and the footer links. Below 900px `.tabbar` (Home, Boards, Post, Search, Me) is fixed to the bottom and the rail opens as a drawer.

### Home

Hidden `h1`; tabs Everything / My boards; the tools row with the sort menu `#sort-menu` (Busiest, Most replies, Newest); `data-list="home"`; the empty state for Following with `data-list="suggest"`; Load more.

### Board

Banner (an SVG pattern in the board's tone), `.board-head` (avatar, `h1`, Follow), `.board-meta` (followers, posts today, description), tabs Posts / With photos / Guide, the moderators' notes `data-list="pinned"`, `data-list="board"`, the guide (a numbered rules list).

### Post

`.post-top` (back, board, share), the view count, `h1#post-h`, the byline, `.post-body` with one figure, tags, `.post-acts`, Keep reading on the board `data-list="more"`, two sponsored cards `.ads2`, `#comments` with the reply count, In order / Most liked pills, `data-list="comments"` (each reply: letter avatar, byline, text, floor number `#1`, time, Reply, Quote, Share and a heart), the comment form `data-form="comment"` (text, post as Anonymous or a district), `.replybar`.

### Directory, rankings, search, topic

Directory: one `<details>` per category in `data-list="cats"`; the summary reads `Category - Board | Board` with the category's sub line under it, and opens to board rows with Follow. Rankings: tabs, `data-list="rank-boards"` and `data-list="rank-people"`, medals `m-1` to `m-3` for the top three. Search: `#s-q` (shown on phones; wide screens use the bar's `#bar-q`, which the view keeps in sync), tabs, sort select, `data-list="s-boards"`, `data-list="s-topics"`, `data-list="s-posts"` with `<mark>` around the query. Topic: `.topic-head` (hash badge, `h1`, follower count, Follow) and `data-list="topic"`.

### Join

`h1`, tabs `#jt-signup` / `#jt-login`, panels `#jp-signup` (email, password, district select, post-as choice, terms) and `#jp-login` (email, password), each with a success panel.

### App, about, careers, help (wide)

App: `.dl-hero` on navy (title, line, store buttons, phone mockup `data-list="phone"`), three `.feat` blocks on pale slants with phone screens (alerts from `data-list="phone-alerts"`, a board guide, meet-ups), `.dl-end`. About: `.co-hero` photo with title and azure rule, products as `.prod` rows (card over a picture on a bright block), `.stats`, news cards `.ncard` over a pale arc. Careers: `.title-blk`, `.wide-pic`, `data-list="reasons"`, benefits on pale, the roles filter and `data-list="roles"` (`#roles`), the job alert form `data-form="newsletter"`. Help: navy search hero `#h-q`, six topic tiles, `data-list="faq"`, a contact line.

### Overlays and footer

`.scrim` and the compose dialog `data-form="post"` (board, title, text, post as), the reactions popover `[data-rx-pop]`, the toast, the join bar `.joinbar` (wide screens, dismissed into storage), and the navy `.site-foot`, shown only on the wide views.

## Data keys

- `BOARDS[id]`: `[name, glyph symbol, tone, pale tone, description, followers, posts today, category, tags]`. Each board also needs a `b-<id>` avatar symbol.
- `CATS`: category id to `[label, icon, sub line]`, in directory order.
- `RX`: reaction key to label, in popover order; each key needs an `r-<key>` badge symbol.
- `POSTS`: `{ id, b: board id, who: byline ("Anonymous", a district or a school), h: hours ago, t: title, x: preview, img: picture keys, rx: [total, top three reaction keys], c: comments, s: saves, sh: shares, tags }`.
- `COMMENTS`: `[byline, text, likes, avatar colour class]`; the avatar letter comes from the byline.
- `CREATORS`: `[name, handle, board]`. `REASONS`: `[picture, title, text]`, numbered 01 to 06 on the page.
