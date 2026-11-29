# Style guide: Hobonichi style

The look in one sentence: a white page under a sticky, dated masthead, a pastel band whose color follows the story on show, a daily column set in short hand-broken lines beside a small doodle, and rows of framed thumbnails, two deep, where things to read and things to buy sit side by side.

## Tokens

All values live as CSS custom properties on `:root` in `assets/template.html`, and as data in `tokens.json`. Change them there, never inline. Both themes are complete; light is the default and follows the system setting.

| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--bg` (`background`) | near white | warm near-black | the page and the white sheets |
| `--surface` | paper | a step lighter than the page | inline product cards, summaries, picture backgrounds |
| `--sunk` | pale grey | a step darker than the page | the footer, filter panels, grey pills |
| `--stamp` | very pale grey | a deep grey | the small stamp on a thumbnail |
| `--text` / `--text-muted` | soft charcoal / mid grey | off-white / light grey | all type; never pure black or pure white |
| `--border` / `--rule` | hairline grey / a slightly darker grey | the same roles | thumbnail frames, section rules / field outlines, quiet pill outlines |
| `--accent` / `--accent-text` | tomato red / white | coral / deep brown | the block buttons that buy, book or send, the "This week" pill, part badges, the bag count, warnings under the buy button |
| `--link` | ink blue | pale blue | text links and the focus ring |
| `--pill` / `--pill-text` | pale sky / deep blue | deep blue / pale blue | "See all" pills and date stamps |
| `--soon` / `--soon-text` | solid blue / white | pale blue / deep blue | the "Coming up" event tag |
| `--go` / `--go-text` | solid leaf green / pale mint | the same roles | the pill on a venue card |
| `--sun` | butter yellow | a softer butter | the "On now" tag, the underline under the current tab once the header is white, the sign-up pill, the ring around "Keep shopping" |
| `--ink` / `--ink-text` | dark brown / warm white | the same roles | the dark studio card in the column's sidebar |
| `--deep` | a muted brown-grey | a pale version | the pill on the reads band |
| `--tone-oat`, `--tone-sky`, `--tone-peach`, `--tone-sage`, `--tone-lilac`, `--tone-sun` | soft pastels near 90% lightness | deep muted versions near 30% | the story band and the header above it (`--band`), series covers and their patterned tables, the reads band, the about hero, directory tiles |
| `--cream`, `--rose`, `--mint` | very pale shelves | deep muted shelves | full-width shelves (the weekly pick, favourites, places) and the table under white paper pages |
| `--spec` | a very pale blue-grey | a deep blue-grey | the product's specification band |
| `--tag-*` and `--tag-*-text` | a pale fill and a deep text color per kind | inverted pairs | small category tags |
| `--leaf`, `--bird` | leaf green, soft orange | the same, slightly darker | doodle fills, including the round daily picture in the masthead |
| `--ribbon` | bright butter | a softer butter | the one promotion strip |

Rules that keep it calm: one strong color per screen (the accent), pastels as large quiet fields, and text that is always charcoal on pale or off-white on deep. A pill that sits on a pastel shelf takes a deeper shade of that shelf's own color (green on mint, rose on rose, brown-grey on lilac); everywhere else pills are pale sky or grey.

## Typography

- Two families, both open source and both with Japanese glyphs: **Zen Kaku Gothic New** (a plain gothic, 400, 500, 700) for everything readable, including the date, and **Klee One** (a pencil handwriting face, 600, 400 kept for longer notes) for the hand-written voice.
- Klee One is for small doses only: the column's signature, the studio card heading, venue names, the pull quote, the title drawn inside the reads band's speech bubble, the ribbon name, success messages. Never for body text, buttons, navigation, the wordmark or the date.
- The wordmark is live text in the gothic at 700 with a round-joined outline in the same color (`-webkit-text-stroke: 0.1em` with `paint-order: stroke fill`), which makes it short, fat and soft; it reads as drawn, not typed.
- The masthead date is bold gothic numerals at 30px ("11/29") with the weekday small beside it and a round daily picture before it.
- Headlines are modest: the story title 20 to 24px, the column title 24px, section titles 20px, page titles 24px, card titles 15px, all 700 with line-height 1.4 to 1.6 and 0.01 to 0.02em tracking. Series covers are the one place for big type (28 to 42px) set on solid blocks of the series color.
- Product pages are lighter and wider: the product name 28px at 500 with 0.08em tracking, the price 26px at 500, the copy and warnings at 0.05em.
- Body text is 16px with line-height 1.8; reading text (columns, articles) is 15 to 16px with line-height 1.9 to 1.95 and 0.04 to 0.05em tracking. Small text is 12 to 13px grey.
- Titles are plain sentences, usually ending with a full stop, often broken by hand into two lines: "We visited a potter / who answers every letter by hand." Section titles are names without a full stop: "Reads and watches".
- No uppercase labels, no italics, no negative letter-spacing anywhere.

## Layout and spacing

- Two widths: `--wrap` (1140px) for section heads, the header and page heads; `--inner` (980px) for content rows. Rows sit indented inside their ruled heading, which is what makes the page feel like a printed contents list.
- The page is a column of shelves separated by space (56 to 64px), not by boxes. Pastel shelves run full width; white shelves just stop.
- Home rows are two rows deep and scroll sideways: 283px cards at 16px gaps, so three cards and the edge of a fourth show inside the 980px row, with round arrows outside it. On phones reading rows become ruled lists (title left, thumbnail right) and goods become two columns, each cut to five or six items with a grey outlined "Show more" pill under it.
- Index pages are grids: the reads index runs its two newest reads two columns wide and the rest four across; the shop runs four across beside a 280px filter panel.
- Paper pages (about, a single column) put a white sheet of the content width on a pale cream table, with a pastel hero at the top of the sheet. Series parts put a 720px white sheet on a patterned table of the series' tone, under a full-width cover.
- Radius: 999px for pills and tags that are links (`--r-pill`), 3px for block buttons (`--r-control`), 4px for thumbnail frames, category tiles and event tags, 8px for the story picture and fields, 14px for venue cards and white cards on pastel. Product photographs are square and unframed.
- The header is sticky. Under 860px it becomes two rows: wordmark and tools, then the tabs, centred. Under 760px the story band stacks (picture, text, arrows), rows become lists, and grids become two columns.

## Surfaces and depth

- Most surfaces are flat. Thumbnails have a 1px hairline frame instead of a shadow; the story picture and the cover picture of a series carry a soft card shadow.
- The header gains a soft shadow once the page has moved, and turns from the story's tone to white.
- Pastel fields carry color; white cards sit on top of them (venue cards, featured goods).
- Dark cards only in the column's sidebar.
- Pictures in dark mode are dimmed slightly (`brightness(0.9)`), never inverted.

## Signature elements

These make the style recognizable. Every page keeps the first two; the home page shows all six.

1. **The dated masthead.** A fat, round-outlined wordmark with a small sun doodle on the left, three or four bold tabs in the middle with a rounded underline on the current one, and today's date on the right in bold numerals ("11/29") after a small round picture of something seasonal, then the bag, search and theme icons. It sticks to the top; on the home page it wears the story's tone until the page moves, then turns white and its underline turns butter. The date is real: the script writes today's date over the fallback.
2. **Ruled section heads.** A 22px line icon, a bold title, a hairline across the full wrap width, and a pale blue pill on the right ("See all" with a chevron). Every list on every page starts this way.
3. **The story band.** A pastel field at the top of the home page that takes the tone of the story on show, with the header above it in the same color. Inside: a doodle, a tag and part number, the title, a short dek, long-arrow pill buttons with a "1 / 4" counter, a square picture, and a rail of small thumbnails. Changing the story cross-fades the band color.
4. **The daily column.** A doodle beside the date line, a title and a byline, then short lines broken by hand (six or so per stanza, a dot before the first), a thank-you line, a handwritten signature, two right-aligned links, and two small pills under it (a dark one to reply, a grey one to get it by email).
5. **Framed thumbnails with stamps, in rows two deep.** A 283:150 picture in a hairline frame with a tiny stamp tucked into the bottom-left corner: "On sale" on pale grey, dates on pale blue, films on red with a play triangle, reads on butter with a book icon.
6. **Reads and goods on the same shelves.** A shop row holds a read; an article holds the product that was on the table; the shop's "Everything" tab interleaves reads with goods and keeps them in place when the goods are sorted.

## Components

- **Header:** wordmark, tabs, date with the daily picture, bag with a tomato count, search, theme button. In the bag the tabs and date step aside and only the wordmark and tools stay.
- **Story band (`[data-band]`):** slides with `data-tone`, arrows (`data-step`), rail (`data-goto`), counter. Arrow keys move between stories.
- **Ribbon:** a butter block with the product name in handwriting next to four cover pictures, linking to the product.
- **Sidebar cards:** the dark studio card (handwritten heading in butter, a framed picture, a speech bubble and an initials avatar) and the tone card for something happening now.
- **Cards:** `a.card` with a framed `.thumb` (reads and home rows), or with a square unframed `.sq` picture, a grey maker line, the name and a bold price (the shop).
- **Pastel shelves:** cream for the weekly pick (large tomato pill label, title, text, outlined tomato pill button, picture), rose for favourites (a single row of thumbnails with "Updated" dates), mint for places (white venue cards: handwritten name, green pill, one line, then event rows with solid "On now" and "Coming up" tags), rose again in the shop for featured goods on white cards with portrait pictures and a "1 / 4" count.
- **Reads band:** a lilac band at the top of the reads index with a title drawn in a speech bubble, a short column and a deep pill to earlier ones.
- **Series part:** a cover (series line, the title on solid blocks of the series color, the picture tilted in a white border), then a white sheet with round icon links (contents, next part), a part badge, the date, conversation lines (speaker names small in the left column), one pull quote, one inline product, "(To be continued.)", a next-part card, round part numbers, a sharing row and a strip that heads "More from" cards.
- **Shop hero:** a full-width band in a tone, the picture on the right, a small stack bottom left (stamp, maker, title, a white "See more" pill) and a row of thumbnails bottom right that change the slide.
- **Shop:** a row of about ten small square category tiles (line icon and label in a hairline box; it scrolls sideways on phones), three underline tabs (Everything, Reads, Goods), a count and a sort, a grey filter panel with checkboxes and counts, square goods with reads interleaved.
- **Product:** a column of square thumbnails beside a square picture with arrows and a counter; a grey maker line, a light, tracked name, the price, cover and size options, a quantity stepper and a tomato block button; warnings in tomato short lines; an anchor row with a dark "Buy" block; centred short-line copy; a pale blue specification band; "Good to know"; a bar fixed to the bottom with the same button once the main one has scrolled away.
- **Forms:** labels above 46px fields with an 8px radius; errors in bold red text that float in reserved space under each field; the submit is a tomato block; success replaces the form with a dashed box, a doodle and a handwritten line.
- **Directory and footer:** above the footer on every page, a three-column directory (a small tone tile with a doodle, a name, one line); then the grey footer with a row of links, a row of small generic line icons and "Write to us", the newsletter row with a butter pill, and legal links separated by bars with the wordmark and copyright on the right.

## Do and don't

- Do leave air: generous line-height, short lines, space between shelves. Don't fill every gap with a card.
- Do break column, article and product copy into short lines by hand at natural pauses. Don't justify text or let long paragraphs run in the column.
- Do keep one doodle per block. Don't scatter doodles as decoration or use them as interface icons.
- Do use the pastel tones as quiet fields, and a deeper shade of a shelf's color for the pill on it. Don't put tones on body text or borders.
- Do use pills for links and tags and 3px blocks for the action that buys, books or sends.
- Do keep reading thumbnails in hairline frames with corners of 4px or less, and product photographs square. Don't add shadows or gradients to either.
- Don't use emoji, icon fonts, stock photos of people, or more than two families.

## Voice

Warm, plain and a little wry, like a note left on the kitchen table. First person plural for the shop, first person singular in the column. Specific small things beat claims ("the mug in most of our photographs", "closed on Mondays, we are packing parcels"). Titles are full sentences that tell you what happened. No hype words, no exclamation marks in body copy, no "curated", "elevate" or "journey", no em dashes, no lorem ipsum.
