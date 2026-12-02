# Pages and sections

Every view in `assets/template.html` is an element with `data-view="name"`, reached by `#/name` links (options after `?`, for example `#/scores?d=2026-11-25`, `#/team?id=owls`, `#/player?id=owls-11`, `#/game?tab=box` or `#/search?q=gulls`; `at=` scrolls to an ID inside the view). In a framework project each view becomes a real route, and teams, games, players and stories become typed data.

## Recipes by kind of site

Pick the closest recipe. Keep the order; drop blocks the brief cannot fill. This style suits anyone whose news is results: a league, a club, a tournament, a sports newsroom, a school's athletics, a racing or esports series.

| Site | Views | Front page, in order |
|---|---|---|
| Regional league (the template) | home, scores, game, standings, team, player, news, story, watch, search, tickets, join, about, contact, privacy, 404 | promo card and link lists left; lead card with banner, picture, second story, video row and bullets; feature card; more stories; headlines, mini standings and email sign-up right |
| A single club with several teams (senior, youth, women's, veterans) | home, scores (as fixtures and results), game, team (one per squad), player, news, story, watch, tickets (or membership), join (as registration and trials), about, contact, privacy, 404 | lead card about the last match; the strip shows only the club's games; the mini table shows the division the first team plays in |
| Tournament or event weekend | home, scores (one day per tab), standings (as groups or pools), team (as entrants), news, story, tickets, about (as schedule and venue), contact, privacy, 404 | lead card for the current round; bullets to the bracket, the venue and tickets |
| Sports newsroom or blog | home, news, story, watch, search, scores and game (if they cover results), about, contact, privacy, 404 | lead card, feature card and the feed; the right rail keeps headlines; drop tickets and join |
| School or university athletics | home, scores, team (one per sport), news, story, join (as tryouts), about, contact, privacy, 404 | lead card, the strip across sports (the code becomes the sport), sign-up for parents' email |
| Running, cycling or racing series | home, scores (as events with finish times), standings (as series points), team (as clubs or riders), news, story, join (as entries), about, contact, privacy, 404 | lead card for the latest race; line scores become splits |

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Score strip | `.strip`, `.strip-head` (`#strip-comp`, `#strip-round` in `.sel`), `#strip` (`.games`), `.g` (`data-comp`, `data-day`), `.g-st`, `.g-t`, `.win`, `#strip-next`, `.strip-all` | Built from `GAMES` by `stripCell()`. Six to twelve cells: finals of the last round, anything live, the next fixtures. Each cell links to `#/scores?d=<date>`. The competition picker hides other games; the round picker scrolls to the first game of that round. Hidden under 600px. |
| Bar | `header.bar`, `.brand`, `.block`, `.nav`, `aria-current="page"`, `.bar-end`, `.bar-link`, `.wicon`, `.bar-scores`, `#search-open`, `#theme-toggle`, `#menu-open` | The name block holds one word of four to ten capitals; a longer name drops to its short form. Six section links at most, then Watch and Tickets on the right; the current one gets a small caret. It never wraps at 1440, 1024 or 768; below 960 the links move into the menu and the menu button sits inside the red block before the name; below 600 the Scores link replaces the strip. |
| Shortcuts | `.quick`, `[data-list="quick"]` (`.circs`, `.circ`) | Phone front page only: the league, the cup, Watch, then every team's crest from `TEAMS`, each with a label; scrolls sideways. |
| Context bar | `.subnav`, `.subnav-in`, `.sub-brand` | Shown on scores, standings, news and story (`html[data-page]`). The league shield and name, then up to eight section links; the current one has the red underline. |
| Menu | `#menu` (`<dialog class="menu">`), `#q`, `#results`, `#q-status`, `#q-all`, `.menu-nav` | Search matches teams by town, name, code, venue and roster, and stories by headline, summary and category; the latest four stories show when the field is empty. |
| Front columns | `.page.cols`, `.col-main`, `.rail-l`, `.rail-r` | `col-main` first in the HTML, then the right rail, then the left, so phones read in that order. The visually hidden `h1` names the site. |
| Lead card | `.card.lead`, `.banner`, `.lead-in`, `.media`, `.play`, `.dur`, `.lead-h`, `.pair`, `.vrow`, `.vcard`, `#vrow-next`, `.bullets` | One banner line, one picture (video gets the play button and duration), one headline, a second story, three to six video cards, two to four bullets. |
| Feature card | `.sec-h` with a crest, `.pair.feature` | A capital heading beside the team's crest, a big picture and a long headline. |
| More stories | `[data-list="feed"]`, `#feed-more` | Rows from `STORIES` (picture right), four at a time. |
| Right rail | `.heads`, `.mini-t` (`[data-list="mini"]`), `#newsletter` with `[data-form="newsletter"]` | Seven to nine headlines, the table sorted by percentage, one email field. |
| Left rail | `.promo`, `.links`, `[data-list="team-links"]` | One promo in condensed italic capitals with one pill; page links with icons; every team with its crest. |
| Scores and schedule | `.dates`, `.date-list`, `[data-date]`, `[data-step]`, `#day-h`, `[data-list="games"]`, `.game`, `.lines`, `.venue`, `.perf`, `.acts`, `[data-empty]` | `?d=` picks the day. Finals show periods, total and an arrow at the winner, then Gamecast, Box score and Recap pills; live games a red clock and Gamecast; upcoming games the tip-off time, both records and a Tickets pill. Days without games say so. |
| Game | `.match` (`.match-in`, `.m-side`, `.m-away`, `.m-home`, `.w`, `.m-score`, `.m-mid`, `.m-lines`), `[data-gtab]`, `[data-gpanel="cast"]`, `[data-gpanel="box"]`, `.gl`, `.tstats`, `.bars`, `#plays` (`.q`, `.minor`), `[data-plays]`, `.wp`, `.bx-grid` | `?tab=box` opens the box score. The band: crests at the ends with the team-colour glow, names and records, condensed scores with a caret at the winner, status over a small line score. Gamecast: game leaders face to face and team stat bars on the left, the picture, headline and plays in the middle (scoring plays by default, all plays with the segmented control), win probability and the table on the right. Box score: one table per team, starters then bench. The template shows one sample game; on a real site generate one per game from `GAMES` and a per-game stats feed. |
| Standings | `#stand` (`.stand`, `data-sorted`), `button[data-sort]`, `button[data-groupby]`, `.rk`, `.tm`, `.div-row`, `.up`, `.down`, `.key` | Rows are static HTML, one per team with `data-id`; the script re-sorts them from `TEAMS`, renumbers the rank, recomputes games behind and inserts division rows. Explain every abbreviation in `.key`. |
| Stat leaders | `.leaders`, `.mini-h`, `.big` | Two or three leaders per category, initials in the team colour, the number in the condensed face. |
| Team | `.phead`, `#team-head` (`.phead-in`), `#tm-crest`, `#tm-name`, `#follow`, `#tm-rec`, `#tm-place`, `#tm-venue`, `.ptabs` (`[data-tm]`), `#roster` (`[data-list="roster"]`), `#team-news`, `#sched` (`[data-list="sched"]`), `[data-list="div-mini"]`, `[data-list="picker"]` | `?id=` picks the team (the first one without it). The page head: crest, town at 400 and name at 700 in capitals, a small Follow pill, record, place and venue, then tabs. Schedule on the left, roster with links to players and team news in the middle, the division table and every team on the right. Follow is remembered with the `store` wrapper. |
| Player | `.phead`, `#pl-head`, `.pav-bg`, `#pl-av` (`.pav`), `#pl-name`, `#pl-team`, `#pl-num`, `#pl-pos`, `.bio`, `.pstats`, `[data-stat]`, `.ptabs` (`[data-pl]`), `#pl-last`, `#pl-log`, `[data-list="pl-mates"]` | `?id=<team>-<number>` picks the player (the first player of the first team without it). Initials in the team colour with a soft ring, first name light and last name bold, team, number and position, a bio list and the averages card (team-colour title strip, the league rank under each number from `[data-rank]`); then the last game, the season row, recent games and the teammates to switch to. |
| News | `.tabs` with `button[data-cat]`, `[data-list="news"]`, `#news-more`, `[data-empty]` | Category tabs with a red underline; six rows at a time. |
| Story | `.art`, `.lines`, `.kicker`, `.byline`, `.art-hero`, `#story-play`, `#story-clock`, `#story-bar`, `.prose`, `.quote`, `#box`, `.box`, `.bullets`, `[data-list="rel"]` (`.rel`) | One template for every story: the line score on top for a game recap, a 36px headline, lede, byline with initials, hero with the sample player, serif text, a pull quote, a box score and what comes next; related stories on the left with a red bar at the current one, headlines on the right. |
| Watch | `.watch`, `.wnav`, `.whero`, `.whero-in`, `.wrow-h`, `.tiles` (`[data-list="w-live"]`, `[data-list="w-clips"]`, `[data-list="w-replays"]`), `.tile`, `.chip`, `.chip.live` | Dark in both themes (`:root[data-page="watch"]` and `.watch` set the dark tokens). One hero: the live or featured game with a Live chip and a Watch pill. Rows: live and upcoming from `GAMES`, highlights from `STORIES` with a video length, full-game replays of finals, then "Browse by team" (`[data-list="w-teams"]`). The first row rises over the hero (`--lift`); rows run from the container edge to the window edge with half a tile showing and scroll sideways. |
| Search | `#sq`, `[data-scope]` (`.chips`), `[data-sec]`, `[data-list="s-teams"]`, `[data-list="s-players"]`, `[data-list="s-stories"]`, `[data-list="s-videos"]`, `[data-empty]` | `?q=` fills the field. Teams match town, name, code and venue; players match name and team; stories match headline, summary, category and team. Chips show one group; empty groups hide; nothing found says so. |
| Tickets | `button[data-plan]`, `.tiers`, `.tier` (`.tier-ic`, `.tier-h`, `.tier-acts`), `.tier.pick`, `.tag`, `.price` (`data-single`, `data-season`, `data-unit`), `#buy`, `[data-form="tickets"]`, `#t-game`, `#t-tier`, `#t-qty` | `?tier=` preselects the seats and `tier=season` switches to the season pass; `at=buy` scrolls to the form. |
| Join | `[data-form="signup"]`, `fieldset[data-group]`, `.opts`, `.opt`, `.check` | One choice is required; consent is required. |
| About | `.facts`, `.steps`, `.people`, `#faq` (`.faq details`) | One paragraph, four facts, how a season works, the office, three to six questions. |
| Contact | `[data-form="contact"]`, `#c-topic`, `.ways` | `?topic=` preselects the select (`tickets`, `teams`, `media`, `other`). |
| Privacy, 404 | `.legal`, `.nf`, `.actions` | Plain prose; the 404 offers the front page and the scores. |
| Footer | `.site-footer`, `.foot` (a `.card`), `.foot-copy` | A white card with four link columns, then the name block, Privacy, Contact and one line of fine print on the grey page. |

## Data and the script

The repeated parts are written once as data near the top of the script and turned into markup by small template functions (`stripCell`, `gameRow`, `storyRow`, `headLink`, `crest`, `pic`, `meta`):

- `TEAMS`: id, town, name, three-letter code, division, home court, wins, losses, home and away records, points for and against per game, streak, last five. Add a matching `.t-<id> { --c: … }` colour class for each team.
- `ROSTERS`: five players per team as "number name position height points rebounds assists" (season averages); `players(id)` turns them into objects for the roster, the player page and search.
- `GAMES`: date, status (`final`, `live`, `pre`), away and home ids, points by period (a fifth entry is overtime), the clock or tip-off time, and up to two "name|team|line" performers; the competition comes from the clock text ("Cup"). The strip, the scores page, the team and player schedules and the watch rows all read it.
- `STORIES`: category, team, picture key, video length (empty for text), time, author, headline, summary. Newest first.
- `IMAGES`: every picture the script uses, as a full quoted path, so `scripts/inline.mjs` can embed it. Never build a path from a variable.

The first screen of every view is written in the HTML so it reads without JavaScript (the first game of the default day, the whole game page, the standings rows, the first team and player, the first two news rows, the whole story, the watch hero and first row, the default search); blocks marked `.js-only` are hidden when the script does not run.

## Real content

- Results and standings must come from the user. When the brief has none, keep the structure with clearly fictional teams and say so in the footer and in your reply; never invent results for real teams or real people.
- Times are relative in lists ("2h") and absolute in articles. Generate relative times from each story's date when you build the site; never hard-code them on a site that will stay online.
- A live clock is only for a game in progress. When a site has no live data feed, show finals and fixtures only and remove the live cell.
