# Pages and sections

Every view in `assets/template.html` is an element with `data-view="name"`, reached by `#/name` links (options after `?`, for example `#/item?id=eggs`, `#/prices?cat=food&sort=w`; `at=` scrolls to an ID inside the view). In a framework project each view becomes a real route, and items, series and articles become typed data.

## Recipes by kind of site

Pick the closest recipe. Keep the order; drop blocks the brief cannot fill. This style suits anyone whose content is numbers that change over time and who wants readers to compare them.

| Site | Views | Front page, in order |
|---|---|---|
| Price or cost-of-living tracker (the template) | home, prices, item, charts, chart, report, support, about, contact, privacy, 404 | ink hero with the index card; this week (big chart and indexes); three cards (shares, a category, a breakdown); movers; chart cards; stories; email band |
| Research or data newsroom | home, charts (as articles), chart, prices (as datasets or indicators), item (as one indicator), support (as membership), about, contact, privacy, 404 | hero with the latest headline figure; this week; chart cards first, then stories; the email band |
| Sports or esports stats | home, prices (as a leaderboard of players or teams), item (as a player or team page), charts (as analysis), chart, about, contact, privacy, 404 | hero with the current leader; big chart of a season metric; indexes as league tables; movers as risers and fallers; stories |
| Product price comparison | home, prices (as products with the lowest price), item (as one product with prices by shop), charts (as buying guides), chart, report (as "tell us a price"), about, contact, privacy, 404 | hero with a search pill; movers as price drops; the by-place table becomes "by shop" |
| Local housing, transport or air-quality observatory | home, prices (as indicators), item, charts, chart, report (as a reading or a complaint), support, about, contact, privacy, 404 | hero with one headline index; this week; three cards by district; stories |
| Personal-finance or data-literacy course site | home, charts (as lessons), chart, prices (as a glossary of example series), support (as course plans), about, contact, privacy, 404 | hero with a sample chart; chart cards as lessons; FAQ on about. Example series are fictional and labelled so |

Not for live trading, brokerage or investment products: there is no order entry, and real market prices need a licensed data feed.

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Header | `header.top`, `.on-ink`, `.brand`, `.mark`, `.find` (`data-search`), `.nav`, `aria-current="page"`, `.top-end`, `#theme-toggle`, `#menu-open` | Five links at most and one ink button. It never wraps at 1440, 1024 or 768; under 1100 the links move into the menu. `.on-ink` is set by the script only while the home hero is under the header. |
| Search | `#search` (`<dialog class="dlg">`), `#q`, `#q-status`, `#results` | Matches items by name, code, category and unit, and articles by title and summary. Opens from any `[data-search]`, `/` or Cmd or Ctrl K. |
| Menu | `#menu-open`, `#menu` (`<dialog class="menu">`), `.menu-nav` | The button sits at the far left of the header under 1100px; the panel opens from the left with every page as a large row with a chevron, then the button. |
| Hero | `.hero.ink`, `.hero-in`, `.hero-h`, `.hero-p`, `.btn`, `.hero-fine`, `.hero-art`, `.hero-card` | Centred. One h1 of 4 to 8 words, one sentence, one button, one line of fine print. The picture fills the lower half and glows out of the black; the small card on it shows one headline number with a 1-year sparkline. |
| This week | `.sheet`, `.sec`, `.sec-head`, `.sec-h`, `.g-sum > .panel`, `.picks [data-pick]`, `.plot[data-chart="i:basket"]`, `.lastv`, `.seg [data-range]`, `[data-range-note]` | Two hairline cards on the white sheet that overlaps the hero: the big chart with a pick row of three to five series above it, and a list of five to seven quote rows beside it. |
| Three cards | `.g-3 > .panel`, `.legend`, `.share`, `.bars`, `.bar`, `.key`, a small `.plot` | Three equal-height cards with their links lined up at the bottom: shares of a whole, a category with a mini chart (no axis labels), a breakdown with two-colour bars. |
| Movers | `#movers` (`.tiles`), `.tile`, `.tile-v`, `.nudge[data-nudge]` | Built from `ITEMS`: the ten biggest weekly changes. Four tiles per view on desktop. |
| Chart cards | `#ideas-home`, `#ideas-all`, `.idea`, `.idea-img`, `.corner`, `.by`, `.acts`, `.cmt`, `.useful[data-useful]`, `[data-sort-ideas]`, `[data-order]`, `[data-topic]` | Three on the front page; the charts view lists all with order tabs and topic chips. Reactions are remembered with the `store` wrapper. |
| Stories | `.stories` | Six to nine headlines with a small badge, a relative time and a desk name. |
| Email band | `.band.ink#newsletter`, `[data-form="newsletter"]` | One line, one sentence, one field. |
| Prices table | `.chips [data-cat]`, `#pq`, `#p-count`, `#ptable`, `#prows`, `[data-sort]`, `[data-watch]`, `#watch-n`, `#p-empty`, `.note` | Rows from `ITEMS`. `?cat=` picks the category, `?sort=w` sorts by the weekly change. "Watching" lists starred rows. Explain every flag and colour in `.note`. |
| Item | `.crumbs`, `.it-head`, `.utabs`, `#it-periods` (`.periods`), `#it-badge`, `#it-name`, `#it-code`, `#it-places`, `#it-watch`, `#it-report`, `.it-price`, `#it-price`, `#it-unit`, `#it-chg`, `#it-plot`, `#it-stats`, `#it-areas`, `#related` | `?id=` picks the item (the first one without it). Key numbers come from the series; the breakdown table shows each place against the middle value, with "Lowest" on the cheapest. |
| Article | `.post`, `.post-tags`, `.ptag`, `.post-h`, `.post-fig`, `.post-grid`, `.post-acts`, `[data-useful]`, `.prose`, `.embed`, `.figs`, `blockquote`, `.post-side`, `.author`, `[data-follow]`, `.ptags`, `.disc` | Wide: a tag row (item, direction, editors' pick, date), a 36px title, one chart picture across the 1120px column, an action row (reaction, save the chart, comments, reads), then short paragraphs with a live quote row (`.embed`), three figure tiles and one quote, beside the writer's column (avatar, Follow, bio, topic pills, a note on the numbers). |
| Report form | `[data-form="report"]`, `#r-item`, `#r-price`, `#r-shop`, `#r-area`, `#r-date`, `.steps` | `?item=` preselects the item. The date cannot be in the future. |
| Support | `.plans.ink`, `[data-bill]`, `.tiers` (one outline, columns), `.tier.best`, `.btn.grad`, `.ticks li.no`, `.price[data-m][data-y]`, `[data-per]`, `.ticks`, `#join`, `[data-form="signup"]`, `#s-tier` | `?tier=` preselects the level and `at=join` scrolls to the form. |
| About | `.facts`, `#method`, `.legend`, `.share`, `.people`, `#faq` (`.faq details`) | Four facts, how the numbers are made, the people, three to six questions. |
| Contact | `[data-form="contact"]`, `#c-topic`, `.ways` | `?topic=` preselects the topic (`correction`, `data`, `press`, `other`). |
| Privacy, 404 | `.legal`, `.prose`, `.nf` | Plain prose; the 404 offers search and the full list. |
| Footer | `.foot`, `.foot-in`, `.fine`, `.motto`, `.foot-art` | The name, one sentence, three link columns, one line of fine print saying where the numbers come from, then the motto: four or five short words in tracked capitals across the width, split by a slash (recount the divisor in `.motto` when the words change), over a soft glow with a rising line. |

## Data and the script

The repeated parts are data near the top of the script, turned into markup by small functions (`badge`, `nameCell`, `tile`, `priceRow`, `ideaCard`, `chg`):

- `ITEMS`: id → name, code, category, unit, current value, 1-week %, 1-year %, % over the four years before, how much the line wiggles, how many places were checked, badge hue, badge letters, whether the value moves in steps (fares, tariffs), whether readers reported it.
- `INDEXES`: composite series for the hero and the big chart (`i:<id>` keys).
- `AREAS`: the places in the breakdown table and their level against the middle value.
- `IDEAS`: the chart articles: id, title, summary, author, topic, picture key, days ago, comments, reactions, editors' pick order, related item.
- `IMAGES`: every picture the script uses, as a full quoted path with its alt text, so `scripts/inline.mjs` can embed it. Never build a path from a variable.
- `daily(key)`: five years of daily values per series. In the template they are generated from seeded noise that passes exactly through the numbers in the data (today, a week ago, a year ago, five years ago), so every view agrees. **Replace it with the user's real series** (an array per key, or a fetch in a deployed site); `slice()`, `drawChart()` and `drawSparks()` only need an array of values and dates.

The first screen of every view is written in the HTML so it reads without JavaScript (the hero, the indexes, the three cards, the first chart cards and stories, the first table rows, the eggs item page, the article). Blocks marked `.js-only` are hidden when the script does not run.

## Real content

- Every number must come from the user or be clearly fictional. Keep a line in the footer or the table note that says where the numbers come from and when they were last checked.
- Never invent prices, statistics or results for real companies, products, teams or people, and never show real market prices without a licensed feed.
- Write no advice about buying, selling or investing; report what changed and why.
- Relative times ("3 hours ago") should be generated from each item's date in a built site, not hard-coded.
