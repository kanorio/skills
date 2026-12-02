# Style guide

The look in one sentence: a white page split by hairlines, one big regular-weight headline with a phrase in a warm sunset gradient, tall story cards fanned out with stickers, photographs in a tight three-column 3:4 grid, faces with a story in gradient rings, small bold 24px titles, 14px interface text, and a blue button for the next step.

## Tokens

All values live as CSS custom properties on `:root` in `assets/template.html`, and as data in `tokens.json`. Change them there, never inline.

| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--bg` | white | near-black with a cool tint | the page; the photographs carry the colour |
| `--surface` / `--surface-hover` | pale cool grey / a step darker | dark grey / a step lighter | grey buttons, chips, initials avatars |
| `--surface-2` | almost white | a step above the page | quiet bands |
| `--raised` | white | a step above the page | fields, the post panel, account cards, the join prompt |
| `--text` / `--text-muted` | ink / mid grey | soft white / light grey | names, titles and body / meta, counts' labels, dates |
| `--border`, `--field` | pale grey, a step darker | dark grey, mid grey | hairlines and 1px boxes (the hero divider, the post panel, account cards, the footer); field outlines and the grey highlight ring |
| `--accent` / `--accent-text` / `--accent-hover` | action blue with a violet lean / white / deeper | the same blue / white / lighter | the filled button of each group, the outlined pill's line |
| `--link` | blue | light blue | text links ("See all work", "Write", the profile link) |
| `--g1` to `--g4`, `--grad` | sunflower, tangerine, coral, magenta | the same | rings around faces with a story to watch, the mark, the step numbers, the success tick |
| `--grad-text` | orange, pink, magenta | lighter stops | one phrase in a big regular-weight headline, clipped to the text |
| `--heart` | red | lighter red | liked hearts, the heart sticker, the bag count |
| `--star`, `--clock` | green, violet | the same | the place and time stickers in the hero fan |
| `--scrim` | black at 40% | black at 50% | over a grid tile while you point at it |
| `--paper` | warm white | a little greyer | the mat around prints |
| `--error`, `--focus`, `--photo` | red, blue, pale grey | soft red, light blue, dark grey | field errors; the focus ring; behind photographs while they load |

Colour comes from three places only: the photographs, the gradient (rings and the headline phrase), and the blue buttons. Everything else is white, grey and ink. Never fill a background, a card or a button with the gradient; it is a line, a ring or a phrase.

## Typography

- One family: **Albert Sans**, an open geometric sans, variable from 100 to 900. No second family.
- The big headline (`.display`: the home hero and the About opener) is **regular 400**, 30 to 40px, normal letter-spacing, line-height 1.3, centred in the hero. One phrase in it is wrapped in `<span class="grad">`, the part that carries the feeling ("the people you love."), two to five words at the end. Only `.display` headlines carry the gradient phrase.
- Page and section titles are short and **bold**: H1 (`.h1`) 24px at 700, H2 (`.h2`) 18 to 24px at 700, H3 16px at 600. Sentence case, normal letter-spacing, no gradient. The handle on the profile is 20px at 400.
- Interface text is **14px** at 400; names, handles, card titles and button labels are 14px at 600. Meta (dates, counts, places, fine print) is 12px at 400 in the muted grey (`.meta`). Leads, articles and legal text read at 16px (`--fs-read`).
- Titles stand alone: no kicker above them. When a title needs context (the series of a print), it follows the title as a grey line. There are no tracked capitals anywhere: tabs are icons, dates are plain ("9 January").
- The wordmark is live text: the lowercase brand name at 600 and -0.045em, beside the round mark.

## Spacing, layout and radius

- Reading pages sit in a 935px column (`.wrap`): the profile, the grid, posts, prints; the header's content lines up with it. The hero runs wider. Sign-up style forms (Contact) sit in a 560px column (`.flow`).
- The home hero is a split screen: the headline and the story fan on the left, a vertical hairline, and a form panel on the right (45% of the width, at most 440px of content). Below 900px it stacks, with a horizontal hairline instead.
- The photo grid has 2px gaps; nothing else is that tight. Cards and sections breathe at 16 to 40px, sections 48 to 96px apart (`--sec`).
- Radius has a clear rule: grid tiles and tall series tiles are square (`--r-media: 0`); app buttons 8px (`--r-control`); story cards, shelf cards and big calls to action 12px (`--r-card`); fields, account cards and bands 16px (`--r-block`); the join prompt 32px (`--r-panel`); sign-up form buttons, chips and avatars are fully round.

## Surfaces and depth

- The page is flat white. Hairlines (`--border`) separate the hero halves, the header, the footer and the related grid under a post; 1px boxes hold the post panel and the account cards. Boxes never get shadows.
- Only floating things have shadows: the story cards and stickers in the hero fan (`--shadow-card`), the toast and the join prompt (`--shadow-overlay`). Cards in lists (walks, prints, the journal) lie flat and do not lift on hover; the paper mat keeps a hairline edge.
- Photographs in the grid never get borders or rounded corners. Rounded photographs belong to story cards, shelf cards, the article picture and prints.

## Signature elements

These make the style recognizable. Home uses most of them; every other view keeps at least three.

1. **The split hero.** A centred regular-weight headline with a gradient phrase and a fan of three story cards on one side, a hairline, a form panel on the other: a small bold title, tall fields with the label inside, a full-width blue pill, a bold text link, then a grey pill with an icon and an outlined blue pill as the other ways in.
2. **Story cards.** 9:16, 12px corners, thin progress bars across the top, a ringed avatar and a time, a dark fade at the bottom with the title and one button. Three of them fan out at -9, -1.5 and 8 degrees.
3. **Stickers.** A red heart bubble with a tail, a green place pill with a pin, a violet time pill, a large ringed avatar overlapping the fan. In the hero fan, and at most one in a prompt or an empty state.
4. **Rings that mean a story.** A face with something to watch (the profile avatar, story heads, the hero sticker) sits in a 2 to 4px ring of `--grad` with a gap the colour of the page, and turns grey once watched. Highlights always have a thin grey ring. Other faces (post heads in lists, bylines, account cards) are plain circles.
5. **Highlights.** A left-aligned row of grey-ringed circles with 12px bold labels; each one opens its series in the story viewer.
6. **The three-column grid.** 3:4 photographs, 2px apart, square corners, a scrim with the title on hover, a small frame icon on photographs that are sold as prints.
7. **The profile header.** A big ringed avatar (tap it to watch the newest series), the handle at 20px regular beside a blue "Follow" and grey 8px buttons, counts in a row (bold number, grey word, from the data), the name in bold, two lines of bio and a blue link with a chain icon; icon-only tabs underneath, the chosen one underlined.
8. **The post.** The photograph beside a 1px panel, all at 14px: avatar and handle on top, a 16px semibold title, the caption running straight after the bold handle, the facts, a row of outline icons (heart, comment, send, bookmark), the date in 12px grey. Double-click the photograph to like it. Below, a hairline and "More from …" in grey above three more tiles.
9. **The explore shelf.** A centred bold title, a row of grey pill chips with a grey count, a bold section title and a row of 9:16 cards with 12px corners, a bold two-line title and grey meta under each (the Journal).
10. **Topic cards.** A row of four big pictures under a dim layer with large thin words (200 weight) on them, each opening a series (home, "Find your kind of light").
11. **Account cards.** A 1px box with 16px corners, a big round face, a bold name, a grey line and a full-width blue 8px button (the people on About).
12. **The join prompt.** A white sheet with 32px corners over a dark scrim: the mark in a hairline circle, a bold 24px title, one line, an email field, a 12px-corner blue button, fine print and "Not now". It opens from "Follow" and the footer, never by itself.
13. **The phone tab bar.** Below 860px, a fixed white bar with a hairline on top and five outline icons (home, work, walks, bag, about).

## Components

- **Header:** a translucent white bar with a hairline: mark and wordmark, up to five text links (the current one bold and ink), then the theme toggle, Saved, the bag with a red count, and a small blue 8px "Book a session". It never wraps: below 860px, or whenever it does not fit (`fitNav()` adds `.compact`), the links and Saved move into `#menu`, a popover that also works without JavaScript; on phones the header keeps a small blue "Book" and the bag moves to the tab bar.
- **Buttons:** `.btn` is the 8px app button (36px, or 32px with `.sm`; its touch area still reaches 44px). `.btn.primary` is blue, plain `.btn` is grey, `.btn.outline` is outlined blue. `.btn.pill` is the 44px sign-up form button; `.btn.lg` is the 44px, 12px-corner call to action in prompts, empty states, 404 and the print page. One filled blue per group: a form, a card, the header, a profile.
- **Hero:** `.hero` > `.hero-main` (`.display`, `.fan` with three `.story` and four `.sticker`) and `.hero-side` > `.panel` (the booking form and its success).
- **Story card:** `.story` > `img`, `.bars` (`i`, `i.on`, `i.run`), `.story-head` (`.ring.xs`, name, `time`), `.story-foot` (`h3`, `p`, one button or `.reply`).
- **Highlights:** `.highlights` > `.hl[data-story]` > `.ring` > `.av` > `img`, then the label.
- **Grid tile:** `.tile` > `img` (alt is the title), `.tile-over` (title and series, hidden from assistive technology), optional `.tile-flag`.
- **Series tile:** `.reels` > `.reel[data-story]` > `img`, an icon, `.reel-text` (bold title, grey count); four columns of 2:3, three on phones.
- **Profile:** `.profile` > `.ring.xl[data-story]`, `.pf-top` (handle as H1 and three buttons), `.pf-stats` (counts written by the script), `.pf-bio` with `.pf-link`; then `.highlights`, `.tabs` with icon-only `[role=tab]` (a hidden label and a `title`), panels.
- **Chips:** `.chips[data-filter]` > `.chip[data-value]` with the count in `small`; fully round, the chosen one turns ink.
- **Post:** `.post` > `.post-media` (image, round previous and next buttons) and `.post-side` (`.post-head`, `.post-body` with H1, caption and `.facts`, `.post-actions`, `.post-date.meta`, `.ask`). On phones the panel unfolds around the photograph: head above, actions and caption below.
- **Shelf card:** `.posts` > `.post-card` > `img` (9:16, 12px corners), `h3`, `p` (person and date). A grid on wide screens, a sideways scroll on phones.
- **Topic card:** `.topics` > `a.topic` > `img`, `span` (the words); four across, two on phones.
- **Account card:** `.people` > `.person` > `.av`, `h3`, `p`, `.btn.primary.sm.block`.
- **Print card:** `.print` > `.mat` (the photograph on paper) and the title with "Series · from $38". The print page has size options (`.size`), a quantity stepper (`.qty`), Add to bag and Save, and `details.qa` rows.
- **Bag:** `.bag-list` rows with the mat thumbnail, size, stepper and Remove; `.summary` with totals and the invoice form.
- **Forms:** `.fl` wraps each field: the input (60px, 16px corners), then its label (inside the field, it shrinks to the top when the field has a value or focus), then `.err`, which floats under the field and never moves the button. Choice pills (`.opt`) for radios, a plain checkbox row (`.check`), `.fine` print, one blue pill submit and a grey pill as the second way, a success panel with the gradient tick that repeats what was entered (a form without a `[data-success]` panel confirms with a toast instead). Sign-up style pages (`.flow`) add a back button, the small brand line, a 24px semibold title and a grey intro; no card around the form.
- **Band:** `.band`, a 16px-rounded off-white panel with a hairline, a bold headline and a blue and a grey button.
- **Join prompt:** `#join.join` (a `popover`) > `.join-x`, `.join-mark`, the newsletter form and its success, `.not-now`.
- **Tab bar:** `.tabbar` > five icon links with labels; the bag one carries `[data-bag-count]`.
- **Footer:** a hairline, one row of 12px grey links (one of them opens the join prompt), and the legal line.

## Do and don't

- Do keep the photo grid at three columns of 3:4 with square corners and 2px gaps, on every width. Don't round grid tiles or add captions under them.
- Do put the gradient only on story rings, the mark, step numbers, the tick and the phrase in a `.display` headline. Don't fill buttons, backgrounds or cards with it.
- Do set the big headline at 400 and titles at 700. Don't use a heavy display size: 40px is the top of the scale.
- Do give each group one filled blue button; a second action is grey or outlined. A row of cards may each have its own.
- Do keep tabs as icons and dates in plain grey 12px. Don't use tracked capitals.
- Do keep stickers to the hero fan and, at most one, a prompt or empty state.
- Don't open the join prompt by itself; it answers a tap on "Follow" or the footer link.
- Don't invent follower counts, like counts or comments. Counts on the site come from the data (photographs, series, prints).
- Don't use emoji; the stickers and icons are inline SVG.

## Voice

Warm, plain and first person plural, like a note from the people behind the counter: "We turn the chair until the light falls across the cheek and stop there." Captions say what happened when the picture was made, in one or two sentences. Titles are short and concrete ("Quay lamps at nine"). No hype ("stunning", "iconic", "content"), no hashtags, no exclamation marks, no social-media slang.
