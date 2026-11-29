# Style guide

The look in one sentence: a photograph of a garden fills the first screen, a thin lowercase wordmark and one or two serif links sit on it in white, a small serif title and an outlined box that says "Book a table" sit at its lower left, and under it a pale cream strip asks for your email in one line, so the site feels like a gate opening onto a place rather than a page about one.

## Tokens

All values live as CSS custom properties on `:root` in `assets/template.html`, and as data in `tokens.json`. Change them there, never inline.

| Token | Garden paper (default) | Night garden | Use |
|---|---|---|---|
| `--bg` | off-white with a little green | deep green-black (never `#000`) | the page |
| `--surface` | a step lighter than the page | a step lighter than the page | the message box (textareas) |
| `--strip` | pale cream-sage | dark moss | the sign-up strip, chosen chips, the map |
| `--text` / `--text-muted` | forest ink / softer forest | cream / soft sage | headings and body / descriptions, notes, meta |
| `--border` | pale sage | dark moss | every hairline: rows, chips, the trio |
| `--line` | forest ink | cream | field underlines, outlines of chosen chips, the switch |
| `--accent` / `--accent-text` | forest ink / paper | cream / green-black | the filled state of an outlined box on hover, the chosen pick |
| `--moss` / `--moss-text` | moss green / paper | pale moss / green-black | the one filled button: form submits |
| `--sheet` | plain paper | the night page | the full-screen menu |
| `--on-photo` | near-white | near-white | type, outlines and icons set on a photograph |
| `--error` | muted brick | soft brick | field errors only |
| `--photo`, `--photo-filter` | sage, none | moss, slightly dimmed | behind pictures while they load; night lowers picture brightness so they do not glare |

There is no brand colour. The palette is paper, cream-sage, moss and forest ink; every other colour comes from the photographs. A brand colour may tint the wordmark, never the strip, the buttons or the links.

## Typography

The scale is small and flat on purpose: four sizes do nearly all the work (18, 24, 30 and 36px), and even the title on a full-screen photograph is 36px.

- Two families. **Fraunces** (a soft contemporary serif, variable 100 to 900) sets everything you read: headings, body, header and menu links, buttons, dates, prices. **Jost** (a thin geometric sans) sets the wordmark and small print: field labels, meta values, chips, footer lists, the small underlined links under pictures.
- Headings: page titles and the title on a photograph (`.display`, `.h1`) are 36px at weight 430; section headings (`.h2`) and the centred statement 30 to 36px at 400; card and course names (`.h3`) 24px at 400. Sentence case, line-height 1.06 to 1.2, slight negative tracking. Nothing is larger than 36px.
- Row labels (`.lab`) are the serif at 18px, a little heavier than the body (460).
- Body is the serif at 18px, weight 360, line-height 1.58. The letter and the article run at 17 to 19px in a narrow column (about 36 to 64 characters).
- Header and menu links are the serif at 30px, weight 360. The booking box on the home picture is also 30px.
- The wordmark is live text: Jost at weight 300, lowercase, 40 to 52px. The footer repeats it at exactly the same size.
- Small print (`.meta`, `.slink`, `.chip`, footer lists) is Jost at 15 to 16px, sentence case. Field labels (`.label`), the sign-up placeholders and meta values (topic, date, author) are Jost at 13px in uppercase with a little tracking. Small links are underlined.

## Spacing, layout and radius

- Full width with a fluid gutter (20 to 40px); there is no centred container. Hero and photo heads go edge to edge; the wide picture and the phone tiles keep the gutter.
- Sections breathe: 72 to 144px vertical padding (`--sec`).
- The header is a grid: the wordmark at the left edge, the links starting 60% across, the toggle and the menu button at the right. The menu sheet puts its links on the same 60% line.
- Two-up tiles sit side by side with a thin seam (10 to 14px, `--gap`) and no outer margin on desktop. Under each picture, the sentence and link start at the gutter.
- The letter is a twelve-column grid: the picture over columns 1 to 6, the text in columns 8 to 11, aligned to the top. Leave column 7 and column 12 empty.
- Inner pages are built from **labelled rows** (`.labelled`): an 18px serif label in the left sixth ("Booking and cancellation", "Working at saltern", or the article's author, topic and date), a narrow column of text beside it, and a picture that runs to the right edge of the screen. Lists (people, roles, journal entries) use the same label column with the list spanning the rest.
- The footer is a grid of a wide first column and five narrow ones; the wordmark sits under the first, the credit line under the second.
- Radius is 0 everywhere: pictures, fields, chips, buttons, the switch.

## Surfaces and depth

- The page is flat paper. Depth comes from photographs, never shadows. The header and the footer have no rules.
- The cream strip (`.strip`) is the only tinted band. Do not tint other sections.
- Photographs carry a soft dark veil at the top and bottom only (`.hero::before`), so white type reads; the middle of the picture stays clean.
- The menu sheet is plain paper with ink, like the page.

## Signature elements

These make the style recognizable. Home uses all of them; every other view keeps at least four.

1. **The full-bleed photograph with the header on it.** The first screen of the home page and of most inner pages is one photograph from edge to edge, 80% of the screen high; the wordmark, the serif links and the icons sit on it in white, and one small serif title sits at the lower left. The header is not sticky: it scrolls away with the page.
2. **A thin lowercase wordmark** in a geometric sans, the same size in the header, the menu and the footer.
3. **The outlined booking box on the picture.** A 1px white box with 30px serif words and a thin arrow, under the title. Link-buttons everywhere are this outlined box; on hover it fills. Form submits are the one filled button, in moss.
4. **The cream strip.** Directly under the hero: one line ("Sign up for …") that opens in place into email, name, a consent tick and a filled Submit.
5. **Two-up tiles with a sentence.** Two pictures side by side with a thin seam, a 30px serif sentence under each and a small underlined sans link.
6. **The paper menu sheet.** Every page in one 30px serif column on the header's link line, a tall photograph left of centre, the place in small print at the lower left, a thin ×.
7. **Labelled rows** on inner pages: a small label left, narrow text, a picture to the right edge.

## Components

- **Header:** `.header-inner` grid; wordmark; up to two serif links in `.nav` (the booking page first); the theme toggle and the menu button (three thin lines). White on views that start with a picture (`data-over`), ink on the others (`.solid`). It is absolute, not sticky. `fitNav()` hides the links (`.compact`) when they do not fit, and every page is also in the sheet.
- **Menu sheet:** a full-screen `<dialog>` on paper: the wordmark, the photograph (`.sheet-photo`), two groups of links (`.sheet-links`), the close button, and the place and days in small print (`.sheet-foot`). On phones the photograph goes and the links are 24px.
- **Hero and photo head:** `.hero` and `.photo-head` are the same height (80% of the screen, at least 480px), the picture with `object-position` set per picture, one 36px title at the lower left and, when it helps, the 30px outlined box. Any sentence that explains the page goes below the picture, as a `.statement` or the first paragraph.
- **Page head:** for views without a picture (journal, visit, FAQ, legal) and the article: a 36px title at the top left under the header.
- **Statement:** one centred serif sentence at 30 to 36px under a photo head (`.statement`).
- **Strip:** `.strip-toggle` (the one line), `.strip-open` (a filled Subscribe on phones), and `#n-form` with underlined uppercase-placeholder fields, a square tick and a filled `.btn-solid`. It opens in place and stays open.
- **Duo and tiles:** `.duo`, `.tile`, `.tile-copy` with a 30px sentence and a `.slink`.
- **Letter:** `.letter`, `.letter-copy`, `.sign`.
- **Slider:** `.slides` with `.slide`s 160px narrower than the page so the next one shows at the right, a caption under the current one (a 30px serif title and a small link) and two long thin arrows at the right (`.slide-nav`). It never moves by itself.
- **The year:** twelve serif month words in a row (`.month`, the chosen one underlined), then `.month-panel`: the month name at 36px, one sentence, and three short lists in `.trio` with uppercase labels.
- **Labelled row:** `.labelled` with `.lab` (or `.lab-meta` for stacked details), `.txt` (about 38 characters wide) and `.media`; `.no-media` with `.wide-col` for lists. On phones the parts stack.
- **Split and facts:** `.split` (seven and five columns) with a lead on one side and a `.facts` list on the other.
- **Courses:** `.courses` rows: number, 24px serif name, muted line, and the source on the right. Seasons are `.tabs`. The `.switch` swaps names to the plant menu.
- **Events:** `.events` rows: a 36px date with the month in small print, the kind and name, a line, and "Request seats".
- **Cards and journal entries:** cards are a picture (4:5), small meta, a 24px name, one line. Journal entries (`.entry`) put author, topic and date in the label column (the label in serif, the value in uppercase sans), then a title, a 3:2 picture, one line and "Read more".
- **Product page:** the label column, then name, price, description, facts and the collection form, the product picture to the right edge; below, `.explore`: a centred heading and three products with underlined names and one outlined box.
- **People and roles:** `.names` (names with a small role under each, in two columns) and `.roles` (hairline rows with "Apply").
- **Filters:** square outlined chips with `aria-pressed`, a live count, an empty state with a reset button.
- **Forms:** uppercase sans labels above fields that are only an ink underline (`.input`; the message box is a full 1px box), `.picks` of square radio boxes, errors floating under the field, a filled moss submit (`.btn-solid`), and a success panel that repeats what was asked for.
- **Footer:** a thin up arrow, five columns (an 18px serif heading and small underlined sans links in each), then the wordmark at header size and the credit line under the second column.

## Do and don't

- Do let the first picture fill most of the screen and put the header on it. Don't start with a text hero, a split hero or a picture inside a frame.
- Do keep type small and flat: 36px is the largest size anywhere, including on a picture. Don't add a display size.
- Do use the outlined box for links that act as buttons and the filled moss button for submitting a form. Don't add pill buttons or gradients.
- Do keep the cream strip right under the hero as one line that opens. Don't move the sign-up into a pop-up.
- Do keep the wordmark the same size in the header, the menu and the footer.
- Do keep pictures square-cornered, with only the top and bottom veil. Don't add rounded corners, shadows or borders.
- Don't use emoji, icon fonts, carousels that move on their own, parallax or video backgrounds.

## Voice

Plain, warm and specific, like a letter from the kitchen. First person plural ("we pick", "we close for six weeks"), short sentences, the names of ingredients and places, exact days and times. No superlatives and no hype ("world-class", "unforgettable", "elevated", "curated", "culinary journey"), no exclamation marks. Menu lines are a few words with commas ("Celeriac baked in salt"), the description one quiet sentence.
