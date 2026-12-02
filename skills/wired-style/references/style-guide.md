# Style guide

The look in one sentence: paper white and black ink, tall condensed headlines over bold sans story lists, small monospaced labels in capitals, and black tabs sitting on heavy rules over a ruled, many-column magazine grid.

## Tokens

All values live as CSS custom properties on `:root` in `assets/template.html`, and as data in `tokens.json`. Change them there, never inline. Light is the paper edition and the default (it follows the system setting); dark is the same page printed in reverse, and both are complete.

| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--bg` (`background`) | pure white | near-black | the page |
| `--surface` | very light gray | dark gray | topic chips, the sub-navigation, the well behind pictures while they load; never cards |
| `--text` | ink, near-black | off-white | headlines, body copy, icons |
| `--text-muted` | dark gray | light gray | serif deks (standfirsts), captions, dates, numbers in lists |
| `--border` | light gray | dark gray | 1px hairlines between stories and columns, the frame of newsletter tiles and buy boxes |
| `--rule` | ink | off-white | 2px heavy rules, tab labels, name tags, filled buttons, pressed chips, the edition strip and the newsletter promo box |
| `--accent` / `--accent-text` | one strong blue / white | light blue / ink | the "Subscribe" link, the subscribe strip above the footer, the focus ring and the reading progress bar; nothing else |
| `--danger` | brick red | light red | form errors only |
| `--mark-line` (`tintMarkLine`) | acid lime | the same | the single bar inside the brand mark; nowhere else |
| `--footer`, `--footer-text`, `--footer-muted`, `--footer-border` | ink and grays | darker ink and grays | the always-dark surfaces: the footer, the long-read head and the author band |
| `--band-accent` (`bandAccent`) | light blue | the same | writers' role lines on the dark author band |

The palette is deliberately black, white and gray. Color comes from pictures. Blue is kept for subscribing and for writers' role lines; links inside articles are ink with an underline, and buttons invert rather than turn blue on hover. If a second color starts creeping into labels or headlines, take it out.

Elements painted with `--rule` (tabs, name tags, the strip, the promo box, filled buttons) flip to light-on-dark automatically in the dark theme. That inversion is intended: the tabs stay the loudest thing on the page in both themes. The `--footer` surfaces stay dark in both themes.

## Typography

Three font files, plus the platform's monospace, each with a fixed job:

- **Sofia Sans Extra Condensed** (display), variable weight. The headlines that lead: page, article and review titles, the front-page lead and its secondary stories, picks and most-read lists on the front page, section leads, features and pull quotes. Weight 650, line-height 0.94 to 1.02, `text-wrap: balance`. The wordmark uses 800 with 0.08em tracking.
- **Hanken Grotesk** (sans), variable weight. Every other headline: river, card, desk and search-result headlines (20px, weight 700, line-height 1.2), short notes (16px, 500), newsletter titles and the newsletter page title, author names, article subheads (24 to 34px, 700), the review score, the verdict lists, the buy box, menu rows and every button (12px, 700, capitals, 0.1em tracking). Article and review deks under a left-aligned head are this face at 17 to 18px.
- **Newsreader** (body), weights 400 to 700 with a real italic. Article text at 19px with line-height 1.5 on a 680px measure; serif deks under front-page and card headlines in `--text-muted`; captions; form fields.
- **Monospace labels** (`--mono`: `ui-monospace`, SF Mono, Cascadia Mono, Menlo, Consolas). Kickers, bylines, dates, nav links, tab labels, name tags, chips, credits. 12px, weight 500, capitals, 0.1em tracking; tab labels 13px at 700. It loads no file.

Scale (from `tokens.json`): display 40 to 54px for page, article, review and guide titles; h1 38 to 64px for the front-page lead and the long read; h2 32 to 48px for section leads and features; h3 24 to 26px for the condensed secondary stories; condensed lists 23px; sans list headlines 20px. Titles are not posters: a category page title is about the size of an article title, and the biggest type on any page is the front-page lead.

Headlines are written in title case, without a final period, and may be long: this style is built for two- and three-line headlines. Labels are short ("Field test", "By Maren Holt", "12 min read").

## Layout, spacing and radius

- **Container:** 1312px wide with a 16 to 48px gutter. Long text stops at 680px; rivers stop at 864px.
- **The front page grid:** three columns at 1 : 2.35 : 1 (picks, lead story, most read), separated by 1px vertical hairlines with 24px on each side. Rows of four (`.notes`, `.cards`) use the same hairline dividers. Under 1100px the lead story goes full width with picks and most read in two columns below; under 760px everything is one column.
- **Section pages:** a centered title, then a large lead (two thirds) beside two smaller stories, rows of four cards under tabs, then the river: picture left (300px, 3:2), kicker, sans headline and byline right, a hairline under each row.
- **Article heads:** split in two, words on the left (name tags, section and date; the title; a sans dek; read time and Save), the picture on the right. The long read is the exception: a full-width dark head with everything centered, then a full-width picture.
- **Rhythm:** 72px between front-page blocks, 24px under a tab head, 16 to 24px between stacked stories, each separated by a hairline. The page is dense on purpose; space comes from rules, not from padding.
- **Radius:** square by default. Buttons, fields, chips, tabs, name tags, pictures, tiles, the promo box and the initials tile are square. Three exceptions, each with one job: retailer buy buttons are outlined pills, small status tags on newsletter tiles are pills, and the add and play buttons are circles.
- **Pictures:** 3:2 on the front page, in the river and in feature rows, 16:9 for section leads, cards, videos and the long-read picture, 4:3 in the article head and the review, 1:1 thumbnails in lists and author rows. They are cropped with `object-fit: cover` and never framed.

## Surfaces and depth

- No shadows, no blur, no rounded cards, no gradients in the interface. Structure comes from rules: 1px `--border` hairlines between items and columns, 2px `--rule` heavy rules on top of every content section.
- Filled surfaces: tabs, name tags, the edition strip, the promo box, filled buttons, the gray chips, the blue subscribe strip and the always-dark footer, long-read head and author band, so dark and light bands alternate down a page.
- Framed surfaces, only two: newsletter tiles (1px `--border`) and buy boxes and product boxes (1px `--border` with a 2px `--rule` top).

## Signature elements

Every page keeps the first three; the front page shows most of the rest.

1. **Tabs on heavy rules.** Content sections open with a 2px ink rule across their full width and a small black tab on its left end: white monospace capitals in a box that touches the rule. An optional "More" link or the reel arrows sit at the right end. On front-page desks the tab sits directly on top of the picture instead. Utility groups (newsletter groups, "Up next", "Most popular") use a quieter head: a 1px ink rule with a bold monospace label under it.
2. **Condensed leads, sans lists.** The leading headline of each block is tall and condensed; the stories listed under and beside it are bold grotesque sans. Hover underlines either with a 2px line.
3. **Monospace kickers and bylines.** A short label above every headline (topic or series) and "By Name" below, both in 12px monospace capitals. Dates, read times and credits use the same voice.
4. **Name tags.** On article, review, guide and long-read heads the writers' names sit in small black boxes (white on the dark long-read head) before the section and date.
5. **Ruled columns and the river.** Vertical hairlines between columns and horizontal hairlines between stories, so a dense page still reads as an orderly newspaper grid; inner pages list stories as a river of picture-left rows.
6. **The verdict and the buy box.** Reviews carry a score line ("Rating: 8/10"), a pair of short opposing lists with one-word uppercase heads, and a sticky box of outlined pill buttons, one per retailer.
7. **The edition strip and the dark bands.** A thin black strip above the header with one monospace line, the black newsletter box in the most-read column, and full-width dark heads on the long read and the author page.

## Components

- **Header:** edition strip, then a sticky white bar with a hairline ink border: menu button, wordmark, six section links in monospace, then search, theme toggle, "Newsletters" and the blue "Subscribe". Below 1100px the section links move into the menu; below 560px search moves into the menu too.
- **Menu (`<dialog>`):** slides in from the left, a search field that filters stories as you type (Enter opens the search page), section links as sans rows between hairlines with a small arrow, and secondary monospace links.
- **Lead story (`.lead`):** kicker, h1-size headline, serif dek, byline, 3:2 picture, then two secondary condensed stories side by side under a hairline.
- **List story (`.pick`, `.most li`):** thumbnail and text, or a number and text, separated by hairlines, condensed headlines. **Notes (`.note`):** kicker, 16px sans headline, square thumbnail on the right.
- **Desk (`.desk`):** a tab on the picture, then three sans headlines between hairlines.
- **Card (`.card`):** 16:9 picture, kicker, sans headline, serif dek, byline.
- **River (`.river`):** picture left, kicker, sans headline and byline with date right; square pictures on author pages.
- **Article:** split head with name tags, a 54px title and a sans dek; on wide screens a slim framed column of tools (write a letter, Save) sticks beside the text; caption and credit under the picture; the 680px serif column with sans subheads, a bold capital lead-in on the first words, a pull quote between two heavy rules, inline figures, an author box with an initials tile, topics as plain monospace links; a centered newsletter sign-up; "Read more" cards.
- **Review and guide:** a gray sub-navigation of chips, the left-aligned head, the picture, an affiliate note under a 1px ink rule, the verdict, then the text; a 300px rail holds the sticky buy box (review) or "Most popular" (guide). Guide picks are sans section heads over a product box with pill buttons.
- **Video:** a 16:9 player with a round play button and a duration label, "Up next" beside it, the title, a serif dek, a scrolling transcript in a 1px frame, then a reel of episodes with arrows.
- **Buttons:** square, 48px tall, sans capitals at 700 with 0.1em tracking. Filled ink for the main action, outlined for the rest; on hover a filled button turns into an outline and an outlined one fills with ink. Retailer buttons are outlined pills that fill with ink on hover.
- **Newsletter sign-up (`.band`):** centered label, a bold sans headline, a serif line, one field joined to a black button, the fine print. It closes the front page and sits before "Read more" on articles, reviews and guides.
- **Subscribe strip (`.sub-strip`):** a slim blue bar, at most 880px wide, before the footer on list pages and reviews: the brand mark on the left, one sentence in the middle, an outlined "Subscribe ›" button on the right.
- **Chips and toggles:** square gray chips with monospace labels; pressed fills with ink. Newsletter tiles add with a round plus that fills and turns into a check.
- **Forms:** monospace labels above square fields with a 1px ink border and serif input text. Errors are small red monospace lines that float in reserved space under the field, so nothing moves. Success replaces the form with a block under a heavy rule.
- **FAQ:** rows between hairlines, condensed questions, a plus that turns into a cross.
- **Footer:** dark, centered wordmark and one sentence, four link columns under monospace headings, a legal line, then a line of small print with a row of line icons for the publication's channels.

## Do and don't

- Do let rules and tabs organize the page. Don't add shadows or rounded cards; frame only newsletter tiles and buy boxes.
- Do keep the page black, white and gray and let the pictures bring color. Don't color headlines or labels.
- Do lead each block with one condensed headline and list the rest in bold sans. Don't set long lists in the condensed face, and don't blow page titles up to poster size.
- Do write long, specific headlines in title case. Don't shrink them to fit; let them wrap.
- Do use monospace capitals for every label. Don't use it for paragraphs or for the main action buttons.
- Do keep every column separated by a hairline. Don't float stories in white space without a rule.
- Don't round anything except the retailer pills, the newsletter status tags and the add and play circles.
- Don't use emoji, icon fonts, filled icon sets, a fourth font file or a second accent color.

## Voice

The voice of a good magazine: specific, curious and calm. Headlines state what happened or what is surprising, with a real noun in them ("The Harbor Town That Voted to Move Back From the Sea"). Deks add the stakes in one or two sentences. Review verdicts are short, concrete and fair. Labels are plain and short. No exclamation marks, no clickbait questions, no "you won't believe", no lorem ipsum. Bylines name real (or clearly placeholder) people; never invent experts, quotes from real people, statistics presented as fact, or awards.
