# Style guide

The look in one sentence: a cool grey page under a strip of score cells and a dark grey bar with a slanted red name block, a white band on every inner page (a context bar of section links, or a page head with the team, player or matchup and a row of tabs), then columns of white rounded cards (link lists with small crests on the left, a feed of photo and video stories in the middle, a headline list and a small table on the right), bold sans headlines, small dense tables, and a dark page for video.

## Tokens

All values live as CSS custom properties on `:root` in `assets/template.html`, and as data in `tokens.json`. Change them there, never inline. Light is the default and follows the system setting; dark has the same structure. The watch page sets the dark values on the whole page in both themes.

| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--bg` (`background`) | cool light grey | near-black | the page between cards |
| `--surface` | white | dark grey | every card, the score strip, the context bar, page heads, inputs, the sticky team column |
| `--surface-2` (`surfaceAlt`) | off-white | lighter dark grey | hover rows, picture wells, fact tiles, division rows, the success box, the "Full scoreboard" cell |
| `--text` | ink | off-white | headlines, scores of winners, table text, the selected segment |
| `--soft` | dark grey | light grey | summaries under headlines, story text, tabs that are not selected |
| `--text-muted` | mid grey | light grey | times, bylines, labels, losing scores, table headings |
| `--border` | light grey | dark grey | hairlines between list items, card heads, table rows, page head edges |
| `--field` | grey at 3:1 | grey at 3:1 | input, picker, segmented-control and pill outlines |
| `--block` | news red | news red | the name block, the current tab underline, the live dot fill, the quote bar, the player progress, the Watch icon |
| `--accent` | news red | light red | red as text: live clocks, the 404 number |
| `--link`, `--link-fill` | blue | light blue, mid blue | text links and outlined pills; filled pills with white text |
| `--link-soft` (`sortHighlight`) | pale blue | deep blue | the sorted table column, chosen options, the "Best view" tag |
| `--bar`, `--bar-text`, `--bar-muted` | dark grey and whites | near-black | the top bar, the promo card, the menu top: dark in both themes |
| `--up`, `--down` | green, red | light green, light red | positive and negative differences, W and L results |
| `--danger`, `--ok` | red, green | light red, light green | form errors, the success bar |

Team colours are classes (`.t-gulls { --c: … }`): one mid-tone colour per team with white letters. They colour crests, avatars, the soft glow behind each side of the matchup band, the stat bars on the game page, the win probability line and the player averages box. Nothing else in the interface takes a team colour.

## Typography

Three families:

- **Libre Franklin** (body), variable weight. Everything that is interface, headline or table: page titles (h1) 28px at 800; the lead headline 22px at 700 with 1.27 line-height; story headlines 36px at 700; card headlines 16px at 700, 13px inside video cards and tiles; summaries 14px at 400 in the soft grey; card heads 13px at 800; headline lists 13px at 500; the bar 12px at 500; meta lines 12px; kickers and mini heads 11 to 12px capitals at 700 with 0.04 to 0.06em tracking. Team and player names in page heads are 28px capitals: the town or first name at 400, the name at 700. Tables (standings, box scores, rosters, mini tables) and the score strip use 12 to 13px with tabular figures, so columns line up without a display face.
- **Source Serif 4** (serif, story text only). The reading column of a story at 17px with 1.65 line-height in the soft grey; subheads, tables and captions inside it stay in the sans.
- **Barlow Condensed** (display), 600, 700 and 700 italic. Only for names, big numbers and section heads: the slanted name block (700 italic, capitals), the totals in line scores and the big scores in the matchup band, section heads in capitals (`.sec-h`, `.card-h.cond`: GAME LEADERS, TEAM STATS, WIN PROBABILITY, 17px at 700), stat-leader and averages numbers, prices, fact numbers, the promo card and pull quotes (700 italic), the 404.

Headlines are sentence case, plain and specific: who did what, with the score when there is one.

## Layout, spacing and radius

- **Container:** 1240px with a 12 to 24px gutter. The front page and the story are three columns at 220px, flexible and 300px with 16px gaps; team, player and game pages widen the left rail to 260px; scores, standings and news are two (flexible and 300px). Under 1180px the left rail moves under the right one; under 900px everything is one column in the order main, right rail, left rail.
- **The strip, the bar, the context bar and page heads span the full width**; the name block sits flush against the left edge of the window, not the container. The bar is 44px and sticky; the context bar sticks under it.
- **Rhythm:** 12px between cards in a column, 16px inside a card, 20px above the first card, 56px before the footer. Lists divide items with 1px hairlines, not gaps.
- **Radius:** 10px cards and video tiles, 6px pictures inside cards and inputs, full pills for buttons, pickers, chips and segmented controls. Crests are shields cut with `clip-path`, avatars are circles.
- **Pictures:** 16:9 everywhere, `object-fit: cover`; the lead picture runs edge to edge across the top of its card.

## Surfaces and depth

- Cards are white on the grey page with a soft 1-to-4px shadow (`--shadow-card`); in dark they lose the shadow and keep a faint outline.
- Dark surfaces: the bar, the promo card and the menu top in both themes; the whole watch page in both themes.
- The footer is light: a white card of link columns, then the name block, two links and the fine print on the grey page.
- The menu dialog is the only thing with a deep shadow (`--shadow-overlay`).
- Gradients only in three places: the thin event banner on the lead card, the team-colour glow at each end of the matchup band, and the fade from the watch hero picture into the dark page. One pattern: the diagonal team-colour stripes behind a player's initials.

## Signature elements

Keep the first four on every page; the front page shows the first six.

1. **The score strip.** A full-width white strip above the bar: on the left a competition picker and a round picker as outlined pills; then cells with the status in small bold type ("Final", "Final/OT", a red live clock with a pulsing dot, or "Wed 7:30 PM") and two rows of crest, three-letter code and a small bold score, the winner in ink with a small caret, the loser grey; upcoming games show records. A "Full scoreboard" cell and an arrow on the right. Every cell links to that day's scores. Phones drop the strip and show a Scores link in the bar; the watch page has no strip.
2. **The dark bar with the slanted name block.** A 44px dark grey bar, sticky, with the name in condensed italic capitals on a red block whose right edge is cut at an angle, flush left. Short section links in white at 12px; the current one has a small white caret pointing up into the white band below. On the right, Watch (a small red play square), Tickets, search and the theme toggle. No filled button in the bar. Below 960px the menu button sits at the far left inside the red block, before the name; on phones the right side keeps Scores, search and the theme toggle, and the front page adds a row of round shortcuts (the league, the cup, Watch and every team's crest, each with a label) that scrolls sideways.
3. **A white band on inner pages.** League pages (scores, standings, news, stories) get a sticky context bar: a small red shield with the league name in bold, then section links with a 3px red underline on the current one. Team, player and game pages get a page head instead: crest or initials, the name in capitals (light then bold), a small blue Follow pill and a line of facts, then tabs with the red underline.
4. **Columns of white cards.** Link lists with small icons or crests on the left, the story feed in the middle, a headline list (with a list icon) and a compact table on the right. Each card opens with a bold head and a hairline.
5. **The lead card.** A thin event banner (team-colour to red gradient, spaced capitals) on top, a 16:9 picture edge to edge with a round white play button and a dark duration chip, a 22px bold headline, one-line summary and "2h • Author"; then a smaller story beside a thumbnail, a row of video cards that scrolls sideways with an arrow, and bullet links in two columns.
6. **The dark promo card.** Condensed italic capitals in white with one phrase in red, and one white pill.
7. **The matchup band.** Crests at both ends with a soft glow in each team's colour, names and records, big condensed scores with a caret at the winner, and in the middle the status over a small line score; Gamecast and Box score tabs below. Under it: game leaders face to face, team stat bars in the two colours, the plays in bordered rows with a black segmented control for scoring or all plays, and a win probability line.
8. **Line scores and dense standings.** Status, periods and a condensed total with a small arrow at the winner; standings with rank, crest and team name in a sticky first column, narrow right-aligned numeric columns with underlined sortable headings, the sorted column tinted pale blue, positive differences green and negative red, a black segmented control for league and division.
9. **The watch page.** Dark in both themes: a dark context bar with a red play square and WATCH, a full-width hero picture fading into the page with a 28px heavy headline, a white Live chip and a blue Watch pill, then rows of 16:9 tiles with 10px corners under spaced capital row heads. The first row rises over the bottom of the hero; every row starts on the container edge and runs to the right edge of the window with half a tile showing; a row of round team crests closes the page.
10. **Player and ticket cards.** A player head puts the initials on a panel of diagonal team-colour stripes and the season averages in a white card whose title strip is the team colour, with the league rank under each number. Tickets are dark plan cards: a round icon, the tier in condensed italic capitals, a big price, a short list and two stacked full-width pills (white, then outlined).

## Components

- **Strip (`.strip`, `.strip-head`, `.sel`, `.games`, `.g`, `.g-st`, `.g-t`, `.win`, `#strip-next`, `.strip-all`):** built from `GAMES`; scrolls sideways; the arrow moves it by most of its width; the round picker scrolls to that round and the competition picker hides other games.
- **Bar (`header.bar`, `.brand`, `.menu-btn`, `.block`, `.nav`, `.bar-end`, `.bar-link`, `.wicon`, `.bar-scores`):** sticky. Six section links at most; below 960px they move into the menu and the menu button appears inside the red block; below 600px Watch and Tickets hide and Scores appears.
- **Round shortcuts (`.quick`, `.circs`, `.circ`):** circled crests and icons with a label under each; the phone front page under the bar, and "Browse by team" on the watch page.
- **Context bar (`.subnav`, `.subnav-in`, `.sub-brand`):** shown on scores, standings, news and story; `aria-current="page"` marks the section.
- **Page head (`.phead`, `.phead-in`, `.pname`, `.pmeta`, `.ptabs`, `.pav-bg`, `.pav`, `.bio`, `.pstats`, `.rank`):** the team and player heads; `.match`, `.match-in`, `.m-side`, `.m-score`, `.m-mid`, `.m-lines` for the game.
- **Menu (`<dialog class="menu">`):** slides in from the left with the name block on dark, a pill search field that finds teams and stories, a "See all results" link to the search page, and every page as a bold row with a chevron.
- **Card (`.card`, `.card-h`, `.card-h.cond`, `.sec-h`):** the only container. `.links`, `.heads`, `.bullets`, `.rows`, `.rel`, `.sched` are its lists.
- **Story pieces:** `.media` (16:9 with `.play` and `.dur`), `.hed`, `.lead-h`, `.dek`, `.meta`, `.kicker`, `.pair`, `.vrow` and `.vcard`, `.rows`, `.tile` and `.chip` on the watch page, `.scards` and `.tcards` on the search page.
- **Buttons:** `.pill` filled blue with white text (32px, 13px at 600; `.sm` 28px), `.pill-o` outlined blue, a white pill and a white outline on dark cards (promo, ticket tiers), `.seg` outlined with the chosen segment filled black, `.tabs` with a red underline, `.chips` grey with the chosen one white and bold, `.arrow` icon buttons. On phones every button grows to 44px.
- **Tables:** `.lines` (line score), `.m-lines` (matchup band), `.stand` (standings), `.mini-t` (rail table, the current team in bold), `.roster`, `.box` (box score). Numbers right-aligned in the sans with tabular figures.
- **Game pieces:** `.gl` (leaders face to face), `.tstats` with `.bars`, `.plays` (bordered rows, `.q` period heads, `.minor` rows shown with "All plays"), `.wp` (win probability SVG).
- **Crest and avatar (`.crest`, `.av`):** a team-coloured shield with one condensed letter; initials in a team-coloured circle. Both are decorative (`aria-hidden`) next to the written name.
- **Ticket tiers (`.tier`, `.tier-ic`, `.tier-h`, `.price`, `.ticks`, `.tier-acts`, `.tag`):** dark cards in both themes; the chosen tier has a red line on top and a "Best view" tag. Fixtures on the scores page add a blue "Tickets as low as" link (`.tix`).
- **Forms:** labels above 44px inputs with 6px corners and a 3:1 grey outline that turns blue on focus. Errors float in reserved space under the field (a red line and a red inset bar on the field), so nothing moves. Option cards (`.opt`) for a radio choice. Success replaces the form with a grey box under a green bar.
- **Footer:** a white card with four link columns, then the name block, Privacy and Contact, and one line of fine print on the grey page.

## Do and don't

- Do put a score, a record or a time on everything that has one. Don't hide results behind a click.
- Do keep cards white and the page grey; let pictures and team colours bring colour. Don't colour card backgrounds, headlines or buttons with team colours.
- Do keep red for the name block, live clocks, the Watch icon and the current underline; blue for links and buttons. Don't use red buttons.
- Do keep table and strip numbers small, bold where they matter and in tabular figures; save the condensed face for big scores, stat numbers, names in the name block and section heads. Don't set headlines or body text condensed.
- Do keep the bar on every page and the strip above it on wide screens. Don't replace them with a hero banner (the watch page hero sits under the bar).
- Do open inner pages with the white context bar or a page head with tabs. Don't put a team colour stripe on top of a card.
- Don't add drop shadows beyond the soft card shadow, glass effects, rounded corners above 10px on cards, or animated pictures.

## Voice

Direct, factual and quick. Lead with the result and the name ("Calder scores 24 as the Gulls beat the Comets"), then one sentence of context. Labels are short and literal: "Final", "Gamecast", "Box score", "Game leaders", "Full table", "Show more stories", "Full scoreboard". Times are relative in lists ("2h", "1d") and absolute in articles. Use the vocabulary of the sport the user runs (periods, innings, sets, legs) and keep the components.
