# Style guide

The look in one sentence: a thin yellow note strip over a black header with a wide grey search and an outlined donate button, a night home page whose photograph is torn across by a warm peach band, white inner pages under short photo strips with white slab titles, and plain slab headlines with violet links.

It reads like the home of a community, not a venue: plain headlines in title case, dates and ways to take part right up front, a donate button that never leaves the header, and grey question boxes that answer the practical things.

## Tokens

All values live as CSS custom properties on `:root` in `assets/template.html`, and as data in `tokens.json`. Change them there, never inline.

| Token | Light (default, follows the system) | Dark and `.night` | Use |
|---|---|---|---|
| `--bg` / `--raised` | white | near-black / charcoal | page background / pass cards and form cards |
| `--surface` / `--surface-2` | light grey / a step darker | two lifted charcoals | question boxes, event cards, info boxes, trays / soft buttons, image wells |
| `--text` / `--muted` | near-black / mid grey | white / soft grey | body copy / leads, metadata, answers |
| `--border` / `--border-strong` | hairline grey / mid grey | charcoal / mid grey | card hairlines / date rows, chips |
| `--link` / `--link-deep` | violet / deep indigo | soft lavender / paler lavender | text links, question titles, focus rings / the action link on event cards |
| `--btn-bg`, `--btn-fg`, `--line-c` | black, white, near-black | peach, black, peach | primary buttons and outline buttons: ink on white pages, peach on night |
| `--peach` / `--on-peach` / `--peach-soft` | warm peach / black / pale peach | the same / tinted charcoal | torn bands, countdown digits, the donate outline / text on peach / success panels |
| `--sun` / `--sun-soft` | warm yellow / pale yellow | the same / tinted charcoal | the note strip and the yellow band |
| `--tag` / `--on-tag` | lavender / dark violet | the same | small labels on event cards and search results |
| `--ink` | black | black | buttons on bands and on the note strip |
| `--fiber` | pale cream | the same | the thin paper fibre along a torn edge |
| `--night`, `--night-2`, `--night-text`, `--night-muted`, `--night-line` | black, charcoal, whites | the same | header, dropdowns, menu, footer, countdown panel, FAQ intro card, black band |
| `--field`, `--field-line` | input fill and border | the same roles | every input, select and textarea |
| `--crack` | white at 7 percent | the same | the dry-lakebed crack pattern behind the night dates |
| `--c-light`, `--c-fire`, `--c-sound`, `--c-hands` | four deep colors | lighter versions | the dot before a kind of work (installation, fire, performance, workshop) |
| `--err`, `--ok` | red and green | lighter versions | form errors, success |

Five colors do the talking, each with one job: black for the frame and the primary button, peach for torn bands and the countdown, yellow for the note strip and the occasional yellow band, violet for links and questions, lavender for small labels. Everything else is white and grey (or black and charcoal at night).

## Typography

- Two families. **Bitter** (slab serif) sets every headline, the brand name, numerals in date blocks, the countdown, tab labels and pass prices. **Work Sans** sets everything else: body, navigation, buttons, labels and forms.
- Headline weights are 700 for H1 to H3 and 500 for card titles, event titles and question titles. Letter-spacing is tight, -0.03em, on every slab line.
- Sizes are modest: H1 48px (the white title on a photo strip), H2 36px, H3 28px, card titles 24px, questions 22px. The home H1 in the band is 44px. Nothing is bigger; the photographs do the shouting.
- Headlines are short and in title case without a period: "Find Your Place in It", "Upcoming Dates", "Passes for 2027". Everything else is sentence case.
- Body: 16px, line-height 1.5. Leads are 18px and grey. Articles run at 17px with more leading.
- No kickers or tracked uppercase eyebrows. The only uppercase is the brand's small line, the countdown units and the "More info" tab on pass cards.

## Spacing, layout and radius

- Page width 1200px with a fluid gutter (16 to 40px). Event lists and the FAQ sit in a 900px column; articles in 680px.
- Sections are compact: 40 to 72px of vertical padding. Separate them with surface (white, grey tray, peach, yellow or black band), not boxed dividers.
- Headings sit left. The countdown, the buttons under the home cards and the 404 are centered.
- Radius: 6px for buttons, inputs, chips, checkboxes, the frequency switch, photos, question boxes and event cards; 8px for pass cards. Nothing is a pill; only avatars are round.
- Ruled lists (a 1px text-colored rule on top, hairlines between rows) carry facts: getting there, volunteer teams, contact details, search results.

## Surfaces and depth

- Inner pages are white in the light theme and black in the dark theme. Home is night in both (the `.night` class), like the header, the footer and the countdown panel.
- Photographs are the main imagery: full width in the home hero and the photo strips, 6px-rounded in cards, grey on pass cards, a rounded blob inside a band.
- The torn edge belongs to bands only: peach, yellow, or a black statement band. Photo strips and the footer have straight edges.
- Shadows are light and rare: pass cards, form cards and dropdowns (0 2px 4px at 10 percent).

## Signature elements

These make the style recognizable. Home uses most of them; every inner view keeps at least three.

1. **Yellow note strip and black header.** A thin yellow strip with one centered sentence and a small black button. Below it the black header: brand on the left, a wide grey search with an attached darker "Search" button in the middle, an outlined peach "Donate" and the theme toggle on the right; a second row spreads five links with small chevrons across the width, each opening a black dropdown. Below 900px the search and links move into a black panel that drops down from the header.
2. **Home: a photograph without words, torn by a peach band.** The hero is only a photograph (with rising sparks). The first peach band tears across its bottom edge, its own photo rising into the hero with a torn right edge, and carries the date line, the H1, one paragraph and a black button.
3. **Photo strips on inner pages.** About 320px tall, a soft dark scrim on the left, a white 48px slab H1 aligned to the page grid, an optional short lead; straight bottom edge, white page below.
4. **Torn bands in three colors.** Peach (home, the Dispatch, giving), yellow (practical advice), black (one large centered statement). A pale fibre line runs along peach and yellow tears.
5. **Grey question boxes.** Each question is a light grey 6px box with a violet slab title and a chevron; each group has small outlined "Expand all" and "Collapse all" buttons. The FAQ opens with a black intro card (photo and white slab title).
6. **Night dates and countdown.** On home, upcoming dates are hairline-bordered rows (month over a big slab day, three icon lines, a small grey action) beside a poster-like feature card, on the crack pattern, followed by the story slider and a charcoal countdown panel with peach slab digits.

Also characteristic: pass cards (white, hairline, grey photo, a square "More info" tab), event cards (grey, lavender label, slab title, icon lines, an indigo action link), black cards on white pages, bright number tiles, a narrow column of violet section links on the right of long pages, principles beside radial line ornaments, and the footer's newsletter link with a small line drawing.

## Components

- **Note strip:** `.topbar`, yellow, 14px text, one `.btn-ink` 32px tall (its hit area extends to 44px).
- **Header:** see signature 1. Links are Work Sans 500 at 15px in white; hover and the current section turn peach. Dropdowns (`.sub`) are black with a 2px peach top rule.
- **Menu (phones):** `<dialog class="sheet">` drops from the top: brand and close, the grey search, rows of 16px semibold links with a chevron and a hairline, then a centered outlined Donate.
- **Home hero and band:** see signature 2. The band photo hides below 760px.
- **Photo strip:** see signature 3. `.banner.lift` leaves room for a countdown that overlaps its bottom edge.
- **Buttons:** primary `.btn-main` is black with white text on white pages and peach with black text on night; `.btn-ink` is always black with white text (bands, note strip), and `.btn-ink.ember` adds peach text and a peach edge for the home band; `.btn-line` is a 1px outline in the text color (peach on night, white on photos); `.btn-donate` is the peach outline; `.btn-soft` is a grey fill. All 6px radius, Work Sans 700, at least 44px tall.
- **Way-in card:** photo (4:3, 6px), slab title at 24px and 500, one grey line, a centered primary button pinned to the bottom.
- **Pass card:** title in grey slab, a bold status line ("Closed: …", "Opens: …"), a grey photo, a slab price, one paragraph, and a square uppercase "More info" tab with a violet plus in the bottom-left corner.
- **Event card:** grey box, lavender label, slab title at 22px and 500, one line, date and place with icons, an indigo action link. The finder above it is a keyword field and two selects on grey fills.
- **Date row and feature card:** see signature 6.
- **Countdown:** a charcoal panel with a peach slab title, four peach slab numbers with small uppercase units, and a centered peach button. A static sentence stands in without JavaScript.
- **Story slider:** full-width slides, an italic caption on a dark bar, small square arrows and ring dots.
- **Questions:** see signature 5.
- **Principles:** a single column of rows, each a 64px radial line ornament (rings and spokes, petals, a twelve-sided solid, turned squares), a slab H3 and a paragraph. Draw new ornaments in the same weight for the user's own principles.
- **Section menu:** `.subnav` in a `.side-layout` column on the right: a back link to the parent with a chevron, the current page in bold text, its sections indented under a grey rule, and its sibling pages, all in violet. It moves under the content below 960px.
- **Black cards:** `.dcards` on a white page: a photo on top, a white slab title at 24px and 500 and one grey line on black, 6px corners.
- **Number tiles:** `.stats`, square tiles in yellow, peach, pale peach and pale yellow with a big slab number and one line of black text. Use real figures only.
- **Schedule:** slab day tabs with a peach underline, kind chips, rows of slab time, title, place, kind and a bookmark.
- **Forms:** labels above 48px fields with a 1px border, errors floating under the field in reserved space, pill checkboxes, and a pale peach success panel that replaces the form.
- **Giving widget:** a once or monthly switch, four amount tiles in slab numerals, an "Other amount" field, an impact line, and a black button that says the amount and frequency.
- **Footer:** black with a straight top: brand, one line and a row of four line icons, two short link columns, and a newsletter link with a small line lantern, the copyright under it.

## Do and don't

- Do keep the white inner pages and the night home. Don't make every page dark, and don't make home light.
- Do give each color its one job (see Tokens). Don't use peach for text on white, and don't use violet for buttons.
- Do put torn edges on bands only. Don't tear photo strips, the footer, cards or text blocks.
- Do keep headlines at the measured sizes. Don't set a giant display headline on the home photograph; the band carries the words.
- Do use line ornaments for principles and small, meaningful places. Don't decorate sections with icons, and never copy another organization's symbols.
- Do keep dates, places and ways to help near the top of every page. Don't hide the donate button or the search.
- Don't use emoji, icon fonts, glassmorphism, neon text effects or stock-photo smiles.

## Voice

Warm, plain and participatory. Speak to people who might come and help, not to an audience: "Pick a team", "Bring a dish and a friend", "We carry every scrap back out". Give specifics (times, places, what to bring) and keep sentences short. A friendly exclamation in a headline is fine now and then; no hype words ("epic", "life-changing"), no em dashes, no lorem ipsum, no claims about attendance, history or impact that the user did not supply.
