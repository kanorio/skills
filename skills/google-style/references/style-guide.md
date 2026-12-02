# Style guide: Google style

The look in one sentence: a white page that holds almost nothing, a centered wordmark above one pill-shaped search box, two quiet grey buttons and a line of small links, with utility links in the corner and a grey footer bar; inner pages keep the calm with light weight-400 headlines, pill buttons (filled, tonal and outlined), grey boxed cards, pastel tinted feature cards in four soft hues, a pale blue band over articles, outlined fields with floating labels and a footer of link columns.

## Tokens

All values live as CSS custom properties on `:root` (light), on `:root[data-theme="dark"]` and in the `prefers-color-scheme` block of `assets/template.html`, and as data in `tokens.json`. Change them there, never inline.

| Token | Light | Dark | Use |
|---|---|---|---|
| `--bg` | white | soft charcoal | the page, form fields, icon wells, the sign-up card |
| `--surface` / `--surface-2` | pale blue-grey / one step deeper | dark grey / one step up | topic panels, fact panels, the answer panel, the sign-up page, hover on boxed cards / image wells |
| `--box` | near-white grey | dark grey | boxed article and listing cards, the inner-page footer |
| `--quiet` | near-white grey | dark grey | the quiet grey buttons |
| `--field` | white | lifted grey | the pill search box and its suggestion list |
| `--foot` | light neutral grey | near black | the footer bar on the home page |
| `--text` / `--text-muted` | near black / slate grey | near white / light grey | headlines and body / leads, meta lines, footer links, chip labels |
| `--border` / `--border-strong` | hairline / grey | dark hairline / mid grey | the search box at rest, dividers, the help card / chips, fields, outlined buttons |
| `--accent` / `--accent-text` | the blue / white | light blue / deep navy | filled pills, the blue call-to-action panel, focus ring, the brand mark, the tab indicator |
| `--link` | the same blue as text | light blue | text links, the current tab, outlined button labels, crumbs on the post band |
| `--tonal` / `--tonal-text` | pale blue / deep navy | deep blue / pale blue | selected chips, tonal pills, step numbers, avatars, the "guide" badge, pressed toggles |
| `--tint-blue`, `--tint-green`, `--tint-yellow`, `--tint-red` | four pastel tints | four deep tints | feature cards, the lead note, principle cards, the post band (blue) |
| `--ink-blue`, `--ink-green`, `--ink-yellow`, `--ink-red` | deep hue for text on its tint | light hue for text on its tint | text and outlined pills inside a tinted card |
| `--inverse` / `--inverse-text` | dark grey / near white | near white / dark grey | the toast |
| `--danger` | red | light red | form errors only |
| `--c-eat`, `--c-outdoors`, `--c-shops`, `--c-services`, `--c-culture` | five mid-tone hues | lighter versions | 8px category dots, small accents in the 404 drawing |

Color has three layers. The page and the interface are white and grey, and blue marks what you can press. Four soft tints (blue, green, yellow, red) fill feature cards, the lead note and the principle cards, each with its own deep ink for the text; one saturated blue panel may carry the main call to action of a long page. Category dots keep categories apart in chips, cards and suggestions. No gradients, no colored headlines on white, no tinted full-width sections except the pale blue band over an article.

## Typography

- **Gantari** for everything: one variable file, weights 100 to 900. Headlines and card titles use 400 (light-feeling, never bold); panel titles, labels in lists and buttons use 500; body uses 400.
- **The wordmark** is lowercase at 52 to 92px, weight 500, tracking -0.05em, line height 1, set in `--text`. A small tonal pill sits at its top right with one word ("guide"); inner pages repeat the word in grey after the header wordmark. It is typeset text, not an image; replace it with the user's name in the same way, or with their own logo if they supply one.
- Display headlines (one per view) are 36 to 60px at 400 with -0.01em tracking and 1.18 line height; centered on index pages, left on the post band. Section headings are 28 to 44px at 400. Help and article titles are smaller, 30 to 36px.
- Card titles are 20px at 400; tinted card titles 28px at 400. Panel titles are 18 to 20px at 500.
- Body 16px with 1.6 line height; article prose 17px with 1.7. Leads under a headline are 18px in `--text-muted`.
- Small text is 13 to 14px: header links, meta lines, chip labels, the footer. Kickers over tinted cards are 13px at 500, or 12px uppercase with 0.08em tracking on principle cards (the only uppercase).
- Sentence case everywhere else, including buttons. Numbers and times as people write them: `9:00–13:00`, `Tue–Sun`, `4 km`.

## Spacing, layout and radius

- Content width 1120px with a fluid 16 to 40px gutter (`.wrap`); reading width 700 to 760px (`.narrow`, `.prose`, `.qa`, `.intro`).
- The home view has no container: everything is centered in one column starting about 17 percent down the viewport, and the footer bar sits at the bottom of the screen.
- Index pages start with a centered intro (headline, lead), then a centered pill search box and centered chips, then the content. The notes page puts tinted cards first and a left section heading with chips on the right above the grid.
- Generous but not grand: 40px above a page title, 48 to 72px between sections, 88 to 96px before the footer.
- Radius: 999px for the search box, every button except the quiet grey ones, chips that are links, tags and the badge; 8px for quiet buttons, filter chips, the help card and step rows; 4px for form fields; 16px for card pictures in place views and date tiles; 24px for boxed cards, panels, tinted principle cards and the blue panel; 28px for the lead note, feature cards, the sign-up card, the newsletter card and the menu sheet.
- Shadows appear on the search box (hover and focus), its suggestion list, the menu sheet and the toast. Never on cards at rest.

## Signature elements

Keep the first four on the home page, and at least four of the rest on every inner page.

1. **The empty home.** A white page with only the wordmark, the pill search box, two quiet grey buttons and one line of small links, centered. Nothing else on the first screen: no hero picture, no cards, no marketing copy.
2. **Corner utility links.** On home, the header has no logo; a few 13px text links, the theme toggle and one filled blue pill sit in the top-right corner. On inner pages the header gains the mark, the wordmark and a grey section word on the left, and the links become a tab row where the current tab turns blue over a 3px blue indicator. Below 900px the header is the menu button at the far left, the wordmark and the filled pill on the right; the links move into a drawer that slides in from the left, where the current page is a pale tonal bar rounded on its right end.
3. **The pill search box that grows suggestions.** 50px tall, 25px radius, a hairline border at rest that turns into a soft shadow on hover and focus. While typing, the box flattens its lower corners and a list of suggestions hangs from it inside the same shadow: an icon or category dot, the label with the untyped part in bold, and a small hint on the right. Arrow keys move, Enter opens, Escape closes.
4. **Quiet grey buttons.** Light grey rectangles with 8px corners and 14px text; a hairline border and the faintest shadow appear on hover. They carry the home actions and small answers ("Search", "Yes / No").
5. **Three kinds of pill.** Filled blue for the main action of a section, tonal pale blue for a softer one, outlined (white, grey hairline, blue label) for the rest ("Show more", "Browse places", "Share"). Inside tinted cards the outlined pill takes the card's ink and an arrow ("Read the note →").
6. **Pastel tinted cards.** Feature cards, the lead note and principle cards sit on one of four soft tints with a deep ink of the same hue, a small kicker, a 28px weight-400 title and an outlined arrow pill at the bottom.
7. **Grey boxed cards.** Listing and note cards are 24px boxes in `--box` with the picture flush on top, a dot and category, a 20px weight-400 title, one muted line and a meta line or an arrow pill.
8. **Outlined fields with floating labels.** 56px fields with 4px corners; the label sits inside and moves up onto the border when the field is focused or filled, blue on focus and red on error.
9. **The footer of link columns.** Inner pages end in a near-white footer with four headed link columns, then a row with the wordmark, Privacy and Terms, a Help link and a colors select; on phones the columns fold into rows with chevrons. The home page keeps the plain grey bar.
10. **Pale bands over articles and help.** The guide opens on a pale blue-grey band with a greeting and a big white search box.
11. **The pale blue post band.** Articles open with a full-width pale blue band: blue crumbs, a left-aligned 60px headline, the date beside a one-paragraph summary, the author and a Share pill.
12. **The sign-up card.** One white card with 28px corners on a pale page: the mark, a 36px title and a short line on the left, the fields on the right, the filled action at the bottom right and small links under the card.
13. **Pale panels with a white icon well, and category dots.** Topic, fact and help panels are `--surface` with 24px corners and a 40 to 44px white circle holding a blue line icon; an 8px dot in one of five hues marks a category.

## Components

- **Buttons:** `.btn` is the filled blue pill (40px, 14px text, 500); `.btn.lg` is the 48px, 16px version for a section's call to action; `.btn.sm` is 32px. `.btn.tonal` is the pale-blue pill; `.btn.outline` is white with a grey hairline and a blue label; `.btn.ghost` is transparent with a hairline in the current text color (used inside tinted and boxed cards, with an arrow icon); `.btn.text` is a blue text button with a pale hover. `.qbtn` is the quiet grey button (36px, 8px corners); `.qbtn.pill` is the outlined 40px pill used for toggles (Save, Share, Remind me) and turns tonal when `aria-pressed="true"`. `.ibtn` is a 40px round icon button.
- **Search box:** `.sbox` > `.sfield` (icon, input, clear button) and `.slist` (role `listbox`) on home; `.sbox.compact` (46px) without suggestions on index pages, where it filters the list below as you type; a 56px white box without a border in the guide's pale band.
- **Header and drawer:** `.top-in` holds `#menu-open` (phones only, far left), `.brand`, `.nav` and `.acts` (`#theme-toggle` on wide screens, the filled pill). `<dialog class="menu">` is a 320px drawer from the left with the close button at the top left, 48px links and the current page in `--tonal` with its right end rounded; the colors select in the footer is the theme switch on phones.
- **Guide band:** `.guide-band` is a full-width `--surface` band with the mark, a one-line greeting (`.hello`), the headline at section size, the lead, the big search box and the common-question pills on white.
- **Featured carousel:** `.carousel` > `.leads` (a scroll-snapping row of tinted cards; the next card peeks in at the edge) and `.car-ctrl` (two 36px round arrow buttons that step one card, then a 140px progress line whose dark segment shows the visible share).
- **Common-question pills:** `.pop` > `.pchip`, outlined 36px pills with a blue icon under the guide's search box.
- **Chips:** `.chips` > `.chip[data-value][aria-pressed]`, each with an optional `.dot[data-c]` and a check icon `.ck`; 32px, 8px corners, outlined at rest, tonal with a check when selected.
- **Cards:** `.card` is a grey 24px box with the picture flush on top, then `.tag` (dot and category), a 20px 400 title, `.card-line` and `.card-meta` (or a `.btn.ghost.sm` arrow pill on notes). The whole card is the link; the box deepens and the title underlines on hover.
- **Tinted cards:** `.lead-card` (text and picture side by side) and `.feature` (text only) take a tint class, `.t-blue`, `.t-green`, `.t-yellow` or `.t-red`, which sets `--tint` and `--ink`. `.kicker` sits on top, `.btn.ghost` at the bottom. About's principle cards are `.col` with a tint, an icon well and a `.kicker.caps`.
- **Blue panel:** `.cta-panel` is a 24px panel in `--accent` with a centered section-size title, one line and an inverse pill (`--accent-text` fill) next to a plain link. At most one per page.
- **Facts:** four `.fact` panels in a row (hours, where, getting in, good for), each with an icon well, a 14px muted label and the value.
- **Topic panels:** `.topic` with an icon well, an 18px 500 title and three blue links.
- **Questions:** `details` rows with a hairline under each, an 18px question and a chevron that turns when open.
- **Article:** a sticky "On this page" list on the left (hidden below 1000px), crumbs, a 30 to 36px title, a meta line, a pale "answer first" panel with a small tool, prose with hairline tables and numbered steps in tonal circles, a "Was this page useful?" row and the `.help-card`: a hairline box with "Need more help?" and one `.help-row` (blue icon circle, a blue label and one grey line).
- **Post:** `.post-band` (pale blue, full width) holds crumbs, the headline, `.post-meta` (date and read time beside `.post-sum`) and `.byline` with an outlined Share pill; then a 21:9 picture with 24px corners, prose, `.posted` with `.ptag` grey pills and three related note cards.
- **Event rows:** a 64px date tile (month small, day large), a 19px 500 title, a dot, category and place line, and a "Remind me" pill.
- **Forms:** `.field.fl` puts the control first and its `<label>` after it; fields are 56px with 4px corners and a grey hairline, focus is a 2px blue border with a blue label on the border. Text inputs carry `placeholder=" "` so the label knows when the field is filled. Errors are 13px red text in a reserved line under the field, so nothing moves. Option groups are chips (`.pick`) under a 14px legend. Success is a pale panel with a tonal check circle.
- **Sign-up card:** `.signup` (pale page) > `.sign-card` with `.sign-intro` (mark, `.sign-title`, a line, the next steps) and `.sign-body` (form, action at the bottom right), then `.sign-foot`. Below 800px the card dissolves into the page.
- **Footer:** `.foot` > `.foot-cols` (four `details.fcol`, open on wide screens and folded on phones), `.foot-base` (wordmark, policies, Help, the colors select) for inner pages, and `.foot-loc` plus `.foot-row` for home.
- **404:** `.nf-in` puts a bold "404." and a grey phrase over a 20px title, one line and two pills, beside a small line drawing.
- **Toast:** a dark rounded bar at the bottom center for small confirmations (saved, copied, reminder set).

## Do and don't

- Do leave the home page almost empty. Don't add a hero picture, carousel, feature grid or testimonial to the first screen; put that content one click away.
- Do give each section at most one filled blue pill; pair it with a tonal or outlined pill or a text link. Don't put two filled pills side by side.
- Do use the four tints for feature cards and keep their text in the matching ink. Don't tint whole page sections (the post band is the one exception), color headlines on white, or use gradients.
- Do center index-page intros and the search box. Don't center long body text, forms or the post headline.
- Do write labels as plain nouns and verbs. Don't use clever names for navigation.
- Do box listing and note cards in near-white grey with the picture on top. Don't put shadows on cards at rest.
- Don't copy any real search engine's results page, logo colors, product names or icon set; this style is for the user's own site, not an imitation of another product.
- Don't add emoji, icon fonts, glassy blur or bold display type.

## Voice

Helpful, plain and brief, like a good librarian. Lead with the answer ("Tuesday. Green bin and glass box every week."), then the detail. Use "you" for the reader and "we" sparingly for the people who run the site. No exclamation marks, no superlatives, no marketing adjectives. Button labels say exactly what happens ("Send for a visit", "Show more places", "Read the note"). Dates and times are concrete; every page that states facts says when it was last checked.
