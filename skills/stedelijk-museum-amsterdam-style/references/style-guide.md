# Style guide

The look in one sentence: one regular-weight grotesque, all in capitals and very large, stacked into full-width rows that are split by heavy black rules, with small pictures and arrows set inside the lines of type, one fluorescent green ticket button, a tilted yellow sticker on the wordmark, and black bands that close every page.

## Tokens

All values live as CSS custom properties on `:root` in `assets/template.html` (written with `light-dark()`, so each token holds both themes), and as data in `tokens.json`. Change them there, never inline. Light is the default and follows the system setting; the dark theme is complete and sits behind the toggle.

| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--bg` (`background`) | white | near black | the page |
| `--text` (`text`, `border`) | near black | near white | every word, every rule, every outline |
| `--muted` (`textMuted`) | mid gray | light gray | prices under ticket names, inactive steps, the borders of ticket cards |
| `--surface` (`surface`) | very light gray | dark gray | the unfilled part of the step line in the ticket flow, nothing else |
| `--band` / `--band-text` | black / white | near white / black | bands: the exhibition title bar, the "Tip" band, the split band with a picture |
| `--foot` | black | black, with a light rule on top | the footer and the menu panel |
| `--go` (`accent`) / `--ink` | fluorescent green / black | the same | the Book ticket button in the bar and the menu, nothing else |
| `--sticker` (`sticker`) | warm yellow | the same | the tilted sticker on the wordmark |
| `--red` (`red`) | signal red | lighter red | the word "New" in a row, form errors; the round badge uses the light value in both themes |
| `--sun` (`sun`) | lemon yellow | the same | the event band and the gift box, always with black text |
| `--sea` (`sea`) | deep blue | the same | one box per page at most (newsletter, learning), always with white text |

Three color rules hold the style together:

1. **The page is black type on white.** Color comes from the pictures, the green button, the yellow sticker and at most one colored box or band per page. Text is never colored except the red "New".
2. **Green means tickets.** The fluorescent green button sits in the bar and in the menu; it is never used for anything else, not even other calls to action.
3. **Bands are the inverse of the page.** In light they are black with white text; in dark they turn near white with black text, so they still read as a band.

## Type

One family: **Inter Tight** (`assets/fonts/inter-tight-latin-wght-normal.woff2`, variable 100–900, SIL Open Font License). Everything is weight 400. The only exception is the sticker, set at 900.

| Role | Size (desktop → phone) | Line height | Case | Where |
|---|---|---|---|---|
| Wordmark `.wordmark` | 16.6vw, about 240px → 64px | 0.82 | capitals | home only, filling the width |
| Home row `.rows .row` | 104px → 40px | 1 | capitals | the stack on the home page |
| Page title `.h1` | 103px → 42px | 0.93 | capitals | one per view |
| List row `.rows.l` / subtitle `.sub` | 66px → 28px | 1 | capitals | every list on an inner page (exhibitions, events, works, stories, related links), the line under an H1 |
| Tagline | 41px → 16px | 1.08 | capitals | under the wordmark |
| Section title `.h3` | 30px → 20px | 1.05 | capitals | "Opening hours", "Practical information" |
| Lead `.lead` | 30px → 21px | 1.37 | sentence | the intro under a page title |
| Body, meta, breadcrumbs, labels | 22px → 16px | 1.37 | sentence | descriptions, the date line, breadcrumbs, list labels, the bar |
| Tables and accordions | 20px → 16px | 1.37 | sentence | key–value lists, questions |
| Fields | 18px | 1.37 | sentence | inputs and select boxes |
| Row caption `.cap`, tag `.tag` | 0.3 of the row | 1.02 | capitals | the two-line note after an arrow, "New", "2027" |
| Small print | 13–14px | 1.3 | capitals or sentence | eyebrows, picture credits, legal links |

Letter-spacing is 0.015em on the capital display sizes, never more. Never bold a word, never italicise a heading; emphasis comes from size and from the row.

## Layout and spacing

- Side margin `--pad`: 36px at 1440, 16px on phones. Rows, bands and the hero pictures on exhibition and visit pages run edge to edge; text keeps the margin.
- Text columns stay near 600px (27em at 22px) and sit on the left. Headings are left aligned; nothing is centred except the small wordmark in the bar.
- Rules: `--rw` is 6px on desktop and 3px on phones for rows; 1px under the bar; 1px in tables, accordions, tabs, boxes and fields; 3px between the drifting card columns and under the ticket total.
- Vertical rhythm: 72px between sections on desktop (`.sec`), 40px on phones; 28–56px between a page head and its first row.

## Signature elements

1. **The row stack.** Full-width links in giant capitals, each closed by a heavy rule: `<a class="row" href="…">Title <img …> Subtitle <i class="arr"></i><span class="cap">Line one<br>line two</span></a>`. A row can open with a tag (`<span class="tag new">New</span>`, a year), a round badge, coloured shapes or a cluster of thumbnails, and can use `<span class="hollow">` for outlined capitals. Rows that are wider than the screen run as a slow ticker and pause under the pointer; with reduced motion they wrap instead. Home rows are 104px, list rows 66px, short rows 44px. This is the one element that must survive any brief.
2. **The wordmark and its sticker.** The name in capitals across the full width at the top of the home page, a tagline in capitals below it, and a tilted yellow sticker with a short campaign phrase over its right end. Once it scrolls away, a small version appears in the middle of the bar, sticker included.
3. **The green ticket button.** A square fluorescent block with black text in the bar and the menu, beside an underlined "Become a member" link.
4. **Black bands.** A split band (text left, picture right), a title bar with dates and a white button, a "Tip" band with a small button, and the black footer.
5. **Outlined headline over ruled columns.** "Everything about …" in hollow capitals above four columns of cards separated by 3px vertical rules; the columns drift slowly up and down and stop under the pointer.

## Components

- **Bar.** 90px tall on desktop (58px on phones) over a 1px rule. Left: Visit, What's on, a search icon, the theme toggle. Middle: the small wordmark (hidden at the top of home and on phones). Right: the underlined member link, the green button, "Menu" with three lines. In the ticket flow it shrinks to the wordmark and the toggle, and the page opens with a small "Tickets" title over a short dash list instead of a big H1.
- **Menu.** A black panel from the right, about two thirds of the screen, over a dimmed page: small links on top, a column of capital items split by white 1px rules with arrowed sub-links, and a second column with hours, prices, the green button and the address.
- **Buttons.** Outline `.btn`: 3px black border, white fill, 30px text, 56px tall, square; inverts on hover. Small `.btn.s`: 1px border, 18px text, 44px tall. Solid `.btn.solid` for "Next step". Inside bands the button is white (or black on a light band). Text links are underlined with a 1px line.
- **Breadcrumbs.** 22px, separated by small chevrons, above every inner H1.
- **Tabs.** A strip between two 1px rules; the current tab has a 3px underline. Used for "Now and next / Archive", contact panels and the in-page index on Visit.
- **Filters.** 44px square-cornered boxes with a 1px border: previous and next arrows around the date, select boxes with a chevron, a checkbox box. Chips for categories fill black when pressed.
- **Key–value table** `.kv`: a label column and a value column, each cell underlined with 1px. Facts list `.facts`: small capital labels with the value below.
- **Accordion** `.acc`: questions in 20px between 1px rules, a chevron on the right that turns over.
- **Boxes.** `.ruled` has a 1px rule on the left and right only. `.sun` (yellow band with a picture), `.sunbox` (yellow box), `.sea` (blue box) carry one short message and one small button.
- **Ticket flow.** A three-part step line, two picture options with a 3px outline when chosen, ticket cards with a gray 1px border and a stepper, date and time chips, a total above a 3px rule.
- **Footer.** Black, three columns: the name stepped over three lines, arrowed links, and a newsletter note with a small white "Sign up" button (the form itself sits in the blue box on Read and watch). A bottom row holds "Follow us" with outline icons, the legal links in 13px and the partner marks.

## Do

- Write titles short so rows stay readable even when they run as a ticker: a name, a title, a two-line caption.
- Give every row a real destination and put the action word in the caption, not in a button.
- Keep one colored box per page, and use pictures for color.
- Use a picture inside a row only when it adds something: a work, an installation view.

## Don't

- Don't add a second weight, a serif or a second family; don't bold.
- Don't round corners, add shadows, gradients or cards with backgrounds; the only round shapes are the badge and the circle among the learning shapes.
- Don't use the green for anything but tickets, and don't put colored text on white.
- Don't center headings or squeeze rows into a grid of cards; the page is a stack.
- Don't copy a real museum's logo, sticker text or identity marks; the sample wordmark is plain set type.

## Voice

Short, plain and practical, like signage: "Book ticket", "Tip: late Thursdays", "Under 18 free entry". Titles are names and nouns, set in capitals by CSS (type them in sentence case). Descriptions are two or three sentences that say what you will see and how to visit. Dates are "Oct 3, 2026 till Feb 21, 2027" in lists and written out in full in the title bar.
