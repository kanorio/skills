# Style guide

The look in one sentence: a near-black hero with one centred geometric headline, one sentence and one white slanted button over a picture glowing out of the black, then a white sheet with a rounded top edge lying over the hero, every widget in a hairline card full of numbers: quote rows with round badges, grey code chips and green or red changes, area charts that fade to nothing with the last value tagged on the axis, sparklines in every tile and table row, proportion bars, chart cards with a small corner flag, and a footer that ends in one line of tracked capitals beside a soft pink-into-blue glow.

## Tokens

All values live as CSS custom properties on `:root` in `assets/template.html`, and as data in `tokens.json`. Change them there, never inline. Light is the default and follows the system setting; dark has the same structure.

| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--bg`, `--surface` (`background`, `surface`) | white | near-black, a step lighter | the page; every card, table and dialog |
| `--surface-2` (`surfaceAlt`) | cool off-white | dark grey | code chips, the search pill, table heads, pill tabs, figure tiles |
| `--surface-3` (`surfaceStrong`) | light grey | mid-dark grey | the chosen pill tab, chip hover |
| `--text` | ink | off-white | headlines, names, numbers |
| `--soft` | dark grey | light grey | summaries, article text |
| `--text-muted` | mid grey | light grey | units, meta lines, axis labels, table heads |
| `--border` | hairline grey | dark hairline | card outlines and row dividers: the only separation |
| `--field` | grey at 3:1 | grey at 3:1 | input and outline-button edges, the chart crosshair |
| `--accent` | blue | light blue | links, the "See all" chevrons, focus rings, the chosen state of a reaction |
| `--ink`, `--ink-text`, `--ink-muted` | near-black and whites | darker black | the hero, the support section, the email band, primary buttons, tooltips: dark in both themes |
| `--grad` | blue into magenta | same | the featured level's button and tag on the support view, nothing else |
| `--green`, `--red` | deep green, deep red | light green, light red | gain and loss, always through `--up` and `--down` |
| `--amber` | amber | amber | the small superscript flag on a number, a watched star |
| `--c1` to `--c5` | blue, amber, violet, cyan, grey | lighter blue, grey | parts of a whole in proportion bars and legends, never gain or loss |
| `--danger`, `--ok` | red, green | light red, light green | form errors, success ticks, the live dot |

**Gain and loss.** `--up` and `--down` map to green and red, as on a market board; the sample leaves it that way, so its front page reads green where things rose. Put `data-rise="bad"` on `<html>` only when a rise is plainly bad news and readers expect it in red (waiting times, emissions, outages). Every change also carries a sign (`+`, `−` with a true minus) so colour is never the only cue. Inside `.ink` surfaces the same mapping uses the lighter pair automatically.

## Typography

Two families:

- **Sora** (display), 600 almost everywhere. Wide and geometric. The hero headline (600, up to 80px, tracking −0.02em, line-height 1.05, centred), list page titles (600, up to 56px, −0.015em, centred under a small grey kicker), the item name (600, 36px), section heads (600, 22 to 28px, −0.01em, followed by a chevron), card heads (600, 18px), and every big number: the quote-card value, the item price (36px, not bigger), tile prices, the pricing figures, the 404. Headlines are never 700 and never tightly tracked.
- **Rethink Sans** (body), variable 400 to 700. Everything else: reading text at 16 to 18px, navigation at 16px and 500, names in quote rows (600), buttons (650), tables at 15px, labels, meta lines at 13 to 14px. Every number in a row, a table or a chip uses `font-variant-numeric: tabular-nums` so columns line up.

The unit after a number is the small tell: 11px, 600, capitals with 0.04em tracking, muted (`.u`: `112.4 PTS`, `4.86 USD / DOZEN`). Code chips are 11px, 700, on a grey rounded rectangle (`.code`). Headlines are sentence case, plain and specific.

## Layout, spacing and radius

- **Container:** 1320px with a 16 to 40px gutter (`--max`, `--gutter`). The hero and the header span the full width.
- **The front page grid:** a 2:1 row (the big chart card beside a list card), then three equal cards, then full-width rows: tiles, chart cards in three columns, stories in three columns, the email band. Under 1024px the 2:1 row stacks and the three cards become two plus one; under 640px everything is one column.
- **Inner pages:** list pages open with a centred title block (`.ph.center`: a small grey kicker, the h1, a lead); the item page and the forms open left-aligned (`.ph`), then either a full-width table or a main column beside a 360px side column (`.two`). The article is wider: a tag row (the item's badge and name, a direction tag, an editors' tag, the date), a left-aligned 36px title, the chart across a 1120px column, an action row under it, then the text beside a 320px writer's column.
- **Rhythm:** 72px between front-page sections, 20px between cards, 20px inside a card (16px on phones), 12px between quote rows (hairlines, not gaps).
- **Radius:** 16px cards and tiles, 8px pictures and buttons, 10px inputs and pill tabs, full pills only for chips, the pick row and the search field, 20px for the support outline, 28px for the email band, 32px for the top edge of the white sheet over the hero. Badges and avatars are circles. Primary buttons are 8px rectangles with the right edge cut on a slant (`clip-path`); outlined buttons and the buttons inside the support columns are plain rectangles.

## Surfaces and depth

- **Every market widget in a card.** The big chart, its list and the three small charts on the front page are cards (`.panel`: white, 16px corners, a 1px hairline, no shadow; a step lighter in dark), on phones too; cards in a row stretch to one height and their links line up at the bottom. Tiles, chart cards, forms and side boxes use the same card. Only the item page's main chart stays open on the page (`.panel.open`).
- **The sheet.** On the front page the white page (`.sheet`) lies over the bottom of the ink hero with a 32px rounded top edge; the header turns white as that edge reaches it. Tables have a hairline above and between rows, no outer box and no filled head. Hover darkens an outline to `--field` and lifts tiles 2px.
- Ink surfaces: the hero (a faint dot grid and a picture glowing up out of the black: in the sample a planet-like arc with a warm light behind its rim and a line of data across it), the support section (with a violet-blue glow rising behind the levels), the email band (with a teal glow), primary buttons on white and tooltips. They stay dark in both themes.
- The hero quote card is a small dark panel sitting on the picture, with a 14% white hairline.
- The only real shadows: the round carousel arrow and dialogs (`--shadow-overlay`).

## Signature elements

Keep the first five on every build; the front page shows all of them.

1. **The ink hero.** Full-bleed near-black, the header melting into it (`.top.on-ink`) and turning white once the hero scrolls away. Everything centred: one headline of 4 to 8 words in Sora 600, one sentence, one white slanted button (`.btn`), one line of small grey print under it (`.hero-fine`). The lower half is a picture glowing out of the black (`.hero-art`): the sample draws an arc with a warm light behind its rim and a line of data crossing it; a night photograph or the product's own screen works the same way. A small dark quote card (`.hero-card`: badge, name, code chip, value, change, sparkline) sits on the picture.
2. **Quote rows.** A round coloured badge (letters or a line icon), the name in 600 with a grey code chip under it on the left; on the right the tabular number with its small-caps unit and the change in green or red under it. Rows are divided by hairlines.
3. **Area charts.** A 2px line in the direction colour over an area that fades from 30% to nothing (teal-green on the sample's rising front-page chart), dashed horizontal guides, axis labels on the right, dates under it, a dot with a slow ping on the last value and the last value itself as a small tag in the direction colour on the right axis (`.lastv`), a crosshair and an ink tooltip on hover. On the front page a pick row of quote pills above the chart (`.picks`) switches the series and small range pills below it (1M, 6M, 1Y, 5Y) redraw it; on the item page period boxes under the chart (`.periods`: 1 month, 6 months, 1 year, 5 years, each with its own change, the chosen one grey) do the same. The line colour follows the change over the chosen range.
4. **Sparklines everywhere.** Every tile and table row has a 12-week sparkline in its direction colour with a faint fill.
5. **Section heads with a chevron.** "This week ›", "Biggest movers ›": the whole head is the link to the full list.
6. **Proportion bars and two-colour progress bars.** A legend of coloured dots with percentages above a segmented bar; progress rows where a blue part and an amber part fill a grey track, with a small key.
7. **Chart cards.** A 16:9 chart picture with a hairline and 8px corners (a near-black twin in the dark theme), a blue ribbon flag top-left and the item's badge bottom-left, a two-line title, two lines of summary, then "by Author / 2 days ago" and a comments count beside an outlined reaction button with a count.
8. **The tile rail.** Quote tiles in a row that scrolls sideways with snap points and a round white arrow half outside the edge.
9. **The ink support section.** Pricing is a full-width black band with a centred headline as large as the hero's, a violet-blue glow behind the levels, a monthly or yearly switch with a small grey SAVE badge, and the levels as columns inside one rounded outline, divided by vertical hairlines; each column has the name, the price, a full-width white button (the featured level's is a slanted blue-to-magenta gradient, with a matching tag), then ticked lines, with what a level does not include struck through in grey.
10. **The footer motto.** Under the link columns and the fine print, one line of short words in capitals, weight 600, tracked 0.2em with ordinary word spaces and split by a slash, centred and sized to the container so it spans the line (about 68px at 1440) and never clips on a phone (`.motto`). Low on the right behind it, an original glow from pale pink into pale blue with a rising price line (`.foot-art`).

## Components

- **Header (`.top`, `.brand`, `.mark`, `.find`, `.nav`, `.top-end`):** sticky, 64px. The search pill opens the search dialog (also `/` and Cmd or Ctrl K). Five links at most; under 1100px they move into the menu, whose button sits at the far left and opens the panel from the left; under 768px the pill becomes an icon and the slanted button stays on the right with a short label; under 480px only the mark shows.
- **Search (`<dialog class="dlg">`, `#q`, `#results`):** quote rows for matching items, then matching articles; the biggest movers when empty; a sentence when nothing matches.
- **Card pieces:** `.card`, `.card-h`, `.cc-head` (badge beside name and value), `.cc-name`, `.cc-val`, `.cc-sub`, `.cc-foot`, `.live`.
- **Quotes:** `.quotes > li > .q` with `.q-n` (badge, name, code) and `.q-v` (number, `.u`, `.chg`). `.badge` takes its hue from `--h`; `.badge.lg` is 56px.
- **Charts:** `.plot[data-chart][data-range]` drawn by `drawChart()`; `svg.spark[data-spark]` drawn by `drawSparks()`; `.seg` range pills inside the same card. Chart pictures drawn on white carry a near-black twin in `data-dark` (and a third entry in `IMAGES`), swapped in by `pics()` for the dark theme.
- **Article (`.post`):** `.post-tags` (`.post-sym`, a `.ptag` direction tag in the change colour, `.ptag.ed` editors' tag, the date), `.post-h` (36px Sora 600, left), `.post-fig` (the chart across the column), then `.post-grid`: `.post-main` opens with `.post-acts` (reaction, save the chart, comments, reads) above the text; `.post-side` holds `.author` (avatar, name, Follow), a short bio, `.ptags` grey pills and a `.disc` note on the numbers.
- **Buttons and controls:** `.btn` ink rectangle, 8px corners, right edge cut on a slant (white on ink surfaces), `.btn-o` outlined plain rectangle, `.more` blue link with a chevron, `.tabs` and `.seg` grey tabs, `.periods` period boxes, `.picks` quote pills, `.utabs` underlined page tabs on the item page, `.chips` filled filter pills (the chosen one inverts), `.star` watch toggle, `.useful` reaction button.
- **Tables:** `.tbl-wrap` scrolls sideways under a hairline, with no outer box; `.tbl` with a sticky first column, right-aligned numbers, a plain muted head, sortable headings (`.sort` with an arrow and `aria-sort`), a sparkline column and a star column.
- **Forms:** labels above 48px fields with 10px corners and a 3:1 outline that turns blue with a soft ring on focus. Errors float in reserved space under the field, so nothing moves. Success replaces the form with a grey box and a green tick.
- **Pricing:** `.plans.ink` holds the headline, the `.seg` switch and `.tiers`, one outline with three `.tier` columns; the chosen one is a shade lighter with a gradient tag and a slanted gradient button (`.btn.grad`); the yearly switch carries a grey SAVE badge; prices in Sora 600 with a muted period; `.ticks` drawn as masks, `li.no` struck through.
- **Footer (`.foot`):** white, a hairline above, the name with one sentence, three link columns under small grey capital headings, one line of fine print, then `.motto`, with `.foot-art` glowing low on the right.

## Do and don't

- Do put a number, a unit and a change on everything that has one. Don't round away the decimals the data really has.
- Do keep the page white and let the numbers, badges and chart colours bring colour; the only dark bands are the hero, the support section and the email band. Don't colour card backgrounds or headlines.
- Do keep green and red for change only. Don't use them for buttons, links, tags, saving badges or categories; parts of a whole use `--c1` to `--c5`.
- Do keep the hero ink in both themes, with its picture in the lower half glowing out of the black. Don't crowd the hero with search fields, cards and chips: one headline, one sentence and one button.
- Do set big numbers in Sora and table numbers in tabular figures. Don't set reading text in Sora.
- Do put every market widget (the big chart, its list, the small charts, tiles) in a 16px hairline card, on phones too. Don't leave a widget floating on the page or separate widgets with hairlines alone.
- Don't add drop shadows to cards, gradient text, or animated counters. Gradient fills belong only to the featured support button and its tag.

## Voice

Plain, factual and short. Lead with the number and what moved ("Eggs rise for a third week as two shops run short"), then one sentence of context. Labels are literal: "This week", "Biggest movers", "Key numbers", "See all 20 prices", "1 week", "Checked at". Times are relative in lists ("3 hours ago") and absolute in articles. Say where a number comes from and when it was last checked. Never write advice about what to buy, sell or invest in.
