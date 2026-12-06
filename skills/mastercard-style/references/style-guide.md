# Style guide: Mastercard style

The look in one sentence: a warm cream canvas under a frosted pill header that floats over a candid photograph, a near-white panel with extreme radii rising over the bottom of that photo, oversized plain headlines in one friendly geometric sans, stadium-outlined rows, rounded photo cards with white titles laid over them, and people cropped into circles with a thin orange orbit line and a round arrow button riding on their edge.

## Tokens

All values live as CSS custom properties on `:root` (light, the default) and are repeated for dark under `@media (prefers-color-scheme: dark)` and `:root[data-theme="dark"]` in `assets/template.html`. `tokens.json` holds the same values as data.

| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--bg` / `--bg-alt` | warm cream / one step deeper | warm charcoal / one step deeper | the page canvas / image placeholders, the split bar track |
| `--surface` / `--surface-2` | near-white with a warm cast / a step down | lifted charcoal / a step higher | panels, the header pill, cards, stat tiles / cards inside a panel |
| `--text` / `--text-muted` | near-black ink / warm gray | warm white / light warm gray | headlines, body and leads / card text, captions, meta |
| `--border` / `--border-strong` | hairline / stronger warm gray | charcoal steps | dividers, FAQ hairlines / inputs, chips |
| `--accent` / `--accent-text` | persimmon orange / ink | lighter persimmon / ink | the one warm mark: eyebrow dots, orbit lines and rings, lane outlines, date rings, tab underlines, the featured tier, focus rings |
| `--primary` / `--primary-text` | ink / cream | warm white / ink | primary buttons and selected chips (never orange) |
| `--ink`, `--on-photo` | near-black / warm white | the same | photo heads, overlay cards and promo cards, and the text and white pills on them |
| `--shade` | ink over the left half only, clear from about 58 percent, with a light lift at the bottom | the same | the gradient over every head photo: white text reads on the left while the people on the right stay bright |
| `--shade-narrow` | clear at the top, solid ink from 420px down | the same | phones: the photo shows as a 420px band under the header and the text sits on ink below it |
| `--grad-ember`, `--grad-charcoal`, `--grad-promo` | dark brown to orange / charcoal / orange to brown | the same | gradient bands on pages without a photo, promo cards |
| `--footer`, `--footer-text`, `--footer-muted` | near-black and cream | deeper black and cream | the footer, the ink band and the bottom section pill, dark in both themes |
| `--error` / `--success` | brick / green | lighter steps | form messages |

Orange is a line and a dot on the cream and white surfaces: it never carries body text, and on cream it is only used for shapes (dots, rings, outlines, underlines) or behind dark text. Large orange areas exist only inside gradients: the ember band, the promo cards and the gradient stadium behind a product. Primary buttons are ink pills on light surfaces and white pills on photos and dark bands.

## Typography

- **Kumbh Sans** (variable, SIL Open Font License) is the only family: 500 for display, headings and buttons, 450 for body text, 700 for eyebrows, and a light 350 only for the big numbers in stat tiles. No serif, no italic, no second family.
- Display: 120px at 1440 wide (`--fs-display`), line-height 1.0, letter-spacing -0.02em, sentence case, no trailing period. It is reserved for statement sections (the home statement over the service field, the big line in the stories panel), one or two per page, never inside a photo.
- H1 72px (`--fs-h1`, page titles on photo heads and gradient bands), H2 64px (section titles), H3 36px (card and lane titles, the badge line), H4 24px (small card titles), all at 500 with -0.02em tracking and line-height 1.0 to 1.2. Body 16px at 450 with line-height 1.45; leads 20px in the text color (not gray), line-height 1.3.
- Stat numbers: 72px at weight 350, tabular figures, centered over a 20px label at 500.
- Eyebrow (`.eyebrow`): 14px, weight 700, uppercase, 0.04em tracking, always preceded by an 8px orange dot. It sits above nearly every section headline and on every photo head. On overlay and promo cards the label (`.kicker`) has no dot.
- Numbers use tabular figures in prices and dates. No mono font, no all-caps headlines, no exclamation marks.

## Spacing, layout and radius

- Frame 1240px with a 16 to 64px gutter; sections are 72 to 136px tall. Generous empty cream is part of the look: do not fill it.
- Every page opens with a head that runs under the header: the home stage (a photo panel inset 16px with a 64px radius), a full-bleed photo head, or a gradient band. The next section is a panel (`.stage.lift`) inset 16px from the viewport edge (8px on phones) with a 32 to 64px radius that rises 56 to 104px over the bottom of the head.
- Radii: 999px for every control (buttons, inputs, chips, the header, the bottom pill), 32px for cards and rounded photos (`--r-card`, `--r-media`), 24px for icon cards, 40px for the ink band (`--r-band`), 64px for panels, 50 percent for portholes and rings, 999px for stadium images and lanes.
- Grids: two columns for intros (headline left, lead right), lanes, the quote, FAQ (title left, questions right) and forms; a staggered two-column field for service tiles (even tiles drop by up to 160px); auto-fill cards at 300 to 340px minimum. Everything drops to one column below 760 to 920px.

## Surfaces and depth

- Four levels: the cream canvas, near-white panels and cards, the dark heads and overlay cards, and the frosted header pill with a soft warm shadow. Overlays (the menu, the bottom pill) use `--shadow-overlay`; stat tiles carry `--shadow-card`.
- Cards on the canvas are `--surface`; cards inside a panel use `--surface-2` (`.on-surface`).
- Glass in one place only: the header pill (light blur over the photo). The home stage's disc is a light tint around the people with no blur, so faces stay sharp.
- Gradients in four places only: the shade over head photos and overlay cards, the ember and charcoal bands, the promo cards, and the gradient stadium behind a product. Never on cards, panels or buttons.
- Borders only as the orange outline of lanes and the featured tier, the hairlines of the FAQ, and 1.5px ink outlines on secondary pills.

## Signature elements

Keep at least six on the home page and the photo head plus rising panel on every inner page.

1. **The frosted pill header over a dark head.** A pill 72px tall with the mark and wordmark, five centered links with an orange underline for the current page, a round search button and a round theme button. It floats over the first photo or band, and stays sticky on scroll.
2. **Photo heads and the rising panel.** Inner pages open with a full-bleed candid photo under `--shade`, an eyebrow, a 72px white H1, a white lead and a white pill with a north-east arrow, crossed by one thin white orbit line; a near-white panel with a 64px radius rises over its bottom edge. Pages without a photo use the ember or charcoal gradient band with two thin rings.
3. **The home stage.** A rounded photo panel inset from the viewport edge, a light disc around the people, an orange orbit line that draws itself, and the headline in white at the lower left.
4. **Portholes with orbit rings.** Photos cropped into circles (`.port`), stadiums (`.port.wide`), arches or tall rounded cards. A thin orange ring sits slightly off-center behind each circle, as if the photo were in orbit.
5. **Round arrow buttons.** 56 to 80px circles (`.go`), white with an ink arrow and a soft shadow, riding the bottom edge of a porthole; they fill orange only on hover and focus.
6. **Orange-dot eyebrows.** Small bold capitals after an orange dot, above almost every headline.
7. **Oversized plain headlines.** Display-size sentences at 500 in statement sections; 64 to 72px titles everywhere else.
8. **Stadium lanes.** Full-width rows outlined in a 1px orange stadium, a stadium photo on one side and a title, a line and an outline pill on the other, alternating sides.
9. **Overlay cards.** Rounded photos (32px) under a dark shade, an uppercase label and a white title at the top left, a small white pill at the bottom left; whole card clickable.
10. **Stat tiles.** White tiles with a 72px light number and a short label, centered.
11. **The ink band and footer.** A black 40px-radius band with the mark, one line and a small cream pill closes each page; the footer is black in both themes and opens with a breadcrumb.
12. **The bottom section pill.** On long service pages a dark pill floats at the bottom center: the page name in orange and a white "Book" pill.

## Components

- **Header** (`.site-header`, `.bar`): sticky 16px from the top with a negative bottom margin so the first head runs under it. Below 1080px the links move to `#menu`, a rounded panel that drops under the pill; the booking button lives in the menu.
- **Buttons:** 44px pills, 16px at 500, with a 16px north-east arrow (`#i-out`) for links that go somewhere. `.btn-primary` ink; `.btn-white` white on photos and gradient cards; `.btn-ghost` 1.5px ink outline (white on dark heads) that fills on hover; `.btn-light` cream on the ink band. `.more` is the text link under cards ("Learn more" and the arrow).
- **Round icon button** (`.icon-btn`): 44px outline circle for search, the theme toggle, the menu and carousel arrows.
- **Home stage** (`.hero-photo`): photo, `--shade`, `.disc`, orange `.orbit-line`, eyebrow, H1, lead, a white pill and a white outline pill.
- **Photo head** (`.photo-head`) and **gradient band** (`.grad-head`, `.grad-head.charcoal`): eyebrow, H1, optional lead and white pill; followed by `.stage.flat.lift`.
- **Intro** (`.intro-grid`): H2 on the left, a lead (and a muted paragraph) on the right.
- **Carousel:** a scroll-snap rail of stadium slides with a label pill and a white title pill; prev and next round buttons in the section head; dots under the rail. On phones the slides become circles.
- **Service tile:** porthole with a `.go` on its edge, eyebrow, H3 link, one muted line.
- **Lane:** described above; on phones it becomes a rounded card with the photo on top. `.lane.product` puts the offer on a gradient stadium (`.blob`).
- **Overlay card** (`.ocard`), **photo card** (`.pcard`: a 16:10 rounded photo, H4, a line, `.more`), **icon card** (`.icard`: a 34px thin orange icon, a 20px title, a line, `.more`), **promo card** (`.promo`: `--grad-promo`, label, white title, white pill), **stat tile** (`.stat`).
- **Badge row** (`.badge-row`): the mark in an orange ring beside an H3 sentence.
- **Event card:** a date ring, eyebrow topic, title, time and place with icons, an outline "Save a seat" pill.
- **Tabs** (`.tabs`, `.tab`): text buttons on a hairline, the current one dark with a 2px orange underline.
- **Quote, person, tier, split bar, steps:** as in the template (offset rings, a 64px price, a featured orange outline, numbers in 112px orange rings).
- **Forms:** labels above pill-shaped fields; textareas 26px radius; radios and checkboxes as chips; a reserved error line under each field; success replaces the form with a ringed check. On the booking page the contact facts sit left and the form right, inside the rising panel.
- **Details** (`.qa`): questions at 36px on hairlines with a thin plus that turns into a cross; the answer in muted text. On the FAQ the title and search sit in a left column.
- **Article:** no photo head; an eyebrow rail on the left, the date and place, a 64px H1, a standfirst on a hairline, the byline, then the text in the same column, a pull quote with an orange rule, callout cards.
- **Footer:** ink, a breadcrumb row, one line, four columns with tracked capital headings, and a legal row that ends with an outline language pill (`.locale`: a native select, 44px, with a chevron in a small outline circle).
- **Bottom section pill** (`.subnav`): fixed, centered, 20px above the bottom; only on services and the service detail.

## Do and don't

- Do open every page with a dark photo head or a gradient band under the header, and let a near-white panel rise over it.
- Do crop people into circles and stadiums with an orbit ring, and use 32px rounded rectangles for photo and overlay cards. Don't use hard-cornered photos anywhere except the full-bleed heads.
- Do keep orange as dots, thin lines and outlines on light surfaces. Don't fill panels, cards, headlines or primary buttons with flat orange.
- Do leave big areas of cream around few elements. Don't stack dense grids of small cards on the home page.
- Do use one sans at 500 for headlines. Don't use bold display type, a serif or a script.
- Don't use two overlapping circles, interlocking rings or any similar symbol as a logo or decoration; orbit lines are single thin curves and rings.
- Don't use emoji, icon fonts, stock photos of handshakes or cards and coins, or text baked into images.

## Voice

Warm, plain and reassuring, like a good neighbor who happens to know about money. Lead with what the visitor gets ("Leave with one page"), not with the organization. Short sentences, second person, sentence case. No hype words, no exclamation marks, no em dashes, no jargon without a plain explanation. Numbers, quotes and promises must be real or clearly marked as drafts.
