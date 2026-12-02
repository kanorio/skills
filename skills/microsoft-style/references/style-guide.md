# Style guide: Microsoft style

The look in one sentence: a white header with a thin text menu over a softly tinted hero, one centered greeting, a pill switch, a large ask box with a gradient edge and suggestion chips, a row of big rounded product cards, then product pages that open with a small uppercase eyebrow, a medium-weight headline on gradient art and one dark band, all in a calm humanist sans with rectangular blue buttons.

## Tokens

Every color is one custom property on `:root` written as `light-dark(<light>, <dark>)` in `assets/template.html`. The page follows the system setting; the toggle pins a theme by setting `data-theme="light"` or `"dark"` on `<html>`, which only changes `color-scheme`. The same values are in `tokens.json`.

| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--bg` / `--surface` / `--surface-2` | white / white / light gray | deep navy / one step lighter / two steps | the page / cards, fields, plans / gallery panels, filter bars, info boxes, the docs bar |
| `--band` / `--grey` | pale blue / light gray | navy bands | alternate section bands / the footer only |
| `--wash`, `--w1`, `--w2`, `--w3` | warm white with lilac, peach and sky | navy with violet, rose and blue glows | the home hero and page heads (`.wash`), the product hero (`.hero-art`) |
| `--deep` | deep navy | near black | the dark offer card (`.promo`) and the one dark band (`.deep`); text on it is always white |
| `--sun` | pale yellow | dark olive | the careers hero only |
| `--paper` | near white | navy gray | packshot panels in shop cards |
| `--text` / `--text-body` / `--text-muted` | navy ink / softer ink / slate | near white / light gray / gray | headlines / paragraphs / captions, counts, footer links |
| `--border` / `--border-strong` | hairline / gray | dark hairline / mid gray | rows, tables, people / fields, topic buttons, option cards |
| `--accent` / `--accent-hover` / `--accent-text` | clear blue / deeper blue / white | light blue / lighter / navy | every primary button, the blue bar, selected options, the accordion accent, focus on fields |
| `--link` | blue | light blue | `.more` links, product names in the shop, docs links, breadcrumbs |
| `--navy` / `--navy-text` / `--chip` | dark navy / white / pale blue | light blue / navy / dark blue | the selected segment and pill tab, chip outlines, outline buttons, round arrows, FAQ squares, icon squares |
| `--badge` / `--notice` | violet | lighter violet / deep violet | new and limited-time badges / the offer bar under the header |
| `--sale` / `--sale-text` | warm yellow / near black | same | savings badges (`.badge-sale`) |
| `--g1` to `--g3` | blue, violet, teal | same | the 4px edge under the ask box, the glows in the product hero |
| `--success` / `--danger` | green / red | lighter | success panels / field errors |

Tints for drawn products are classes, not tokens: `.t-sage`, `.t-sky`, `.t-sand`, `.t-lilac`, `.t-mint`, `.t-rose` set `--tint`, a soft two-stop gradient in both themes. Device colors are `data-c="sage|graphite|sand|silver"` and set `--dev`, `--dev-2` and `--kb` for the drawings.

Color is quiet. Blue is for pressing, navy for choosing, violet for new and limited-time, yellow for savings, and the pastel wash and product tints carry the warmth. Never set body text in blue or fill large areas with the accent; the blue bar on the plans page is the one exception.

## Typography

- **Open Sans** (variable, 300 to 800) for everything. One family keeps the friendly, even texture; hierarchy comes from size and weight, never from a second face.
- Big headlines are medium weight with tight tracking: display 40 to 62px, weight 500, letter-spacing -0.025em, line-height 1.14 (the home greeting, centered, and the product hero, left-aligned). H1 on inner pages 34 to 50px and H2 section heads 28 to 48px, both weight 500 and -0.022em. Product card titles 24 to 32px at 500.
- Smaller titles are semibold: H3 20px at 600, plan names 24px at 600, the docs H1 32px at 600, buy-box product names 24 to 30px at 600.
- Body 16px at 400, line-height 1.5. Leads 17 to 20px in `--text-body`. Small text 13px for the footer, captions and article topics; footnotes 12px.
- Eyebrows: 12px, weight 600, letter-spacing 0.08em, uppercase, above a left-aligned section head on product, solution and docs pages. Docs card labels use the same idea at 13px. No other uppercase.
- Italic is used in two places only: the hint line above the ask box and the ask box placeholder.
- Monospace appears only in docs, for commands (`.code`), in the system monospace stack.
- Numbers in prices, stats and tables use tabular figures.

## Spacing, layout and radius

- Page width 1296px with 16 to 48px gutters. Sections are 56 to 96px tall and alternate white, pale blue (`.band`), the tinted wash and, once per page at most, the dark band; the footer is the only light gray band.
- Section heads: centered on home, plans, support and about's call to action; left-aligned with an eyebrow on product, solution, docs and careers pages (`.head-left`).
- Radius steps: 4px for fields, the ask box, plan cards, gallery panels and topic buttons (`--r-field`); 8px for buttons (`--r-control`); 12px for option cards, tab cards and shop images; 16px for tiles, product tiles, the dark offer card and inner art panels; 24px for product cards, feature cards, stats, story cards and form cards. Pills (`999px`) are only for the segmented switch, pill tabs, chips and round arrows.
- Spacing steps: 4, 8, 12, 16, 20, 24, 32, 48, 64, 96px.

## Surfaces and depth

- Raised cards are white with no border and one short, crisp shadow (`--shadow-card`): feature cards, tiles, stats, story cards, plans, docs cards, forms. Rows, tables, people and product tiles use a hairline instead. On hover, product and story cards lift 4px to `--shadow-overlay`.
- Dark surfaces: the product rail cards (a navy scrim over the tint), the dark offer card at the top of plans and one dark band per product page with translucent cards on it.
- Gradients: the home wash, the product hero's soft glows, the ask box edge and the dark band's two glows. No gradient text.
- Store pictures sit on plain panels: near white in shop cards, light gray in the build page gallery and thumbnails; marketing pictures sit on tints.

## Signature elements

Keep at least five on the home page and at least four on every product page.

1. **Tinted hero with a centered greeting.** `.wash` with three soft radial glows over warm white, and a short, friendly display headline in the middle.
2. **Pill segmented switch.** `.seg`: a white pill track with a soft shadow; the selected option fills navy. It switches home and business content.
3. **Ask box with a gradient edge and chips.** `.ask`: a 60px white field with square corners and a 4px blue to violet to teal line along the bottom, an italic hint above and an italic placeholder, a send icon, and pale blue outlined chips (`.chip`) below.
4. **Big rounded product cards in a row.** `.rail` of `.pcard`: 24px corners, a drawn product on a pastel tint, a navy scrim with a badge, a title, one line and a white button; alternate cards sit 32px lower on desktop; round outline arrows underneath; the next card peeks in.
5. **Quick links with icons on top.** `.quick`: a centered row of line icons over underlined navy links; a two-column grid on phones.
6. **Rectangular blue buttons and chevron links.** Primary buttons are solid blue with 8px corners; secondary actions are navy outline buttons or blue `.more` links that end in a drawn chevron.
7. **Offer bar.** One violet bar under the header with a short offer, an underlined link and a close button that remembers the choice.
8. **Sub-site header.** Every view but home swaps the main links for its section: the mark and name, a thin vertical rule, the section name in semibold, the section's own links, up to two 31px buttons (one filled ink, one ink outline) and the All menu. On phones the section becomes a second header row that folds open.
9. **Product page kit.** An eyebrow over a left-aligned headline on gradient art, an anchor bar (product name, anchor links, one blue button) on the hero's lower edge that sticks once scrolled past, audience tab cards under it, an accordion with a blue accent bar beside a picture, pill tabs over stat cards and one dark band.
10. **FAQ rows.** Hairline-separated questions with a navy square that turns plus into minus, and Expand all and Collapse all links above the list.
11. **Floating ask button.** A white "Ask a question" button with a chat icon fixed at the bottom right of every view; icon only on phones.

## Components

- **Header:** white, not sticky, a hairline below. On home: brand mark and name, six product-style text links that underline on hover and for the current page. On every other view: the mark and name, a thin rule, the section name, four section links and up to two small buttons. Then the All menu (a panel of every site link), Search, Cart (with a count badge), the theme toggle and Sign in with a round avatar outline. Search and Cart labels hide in section views and under 1280px, where the small buttons also hide; all labels hide under 1180px. Under 1080px the links move into the menu: menu and search on the left, the brand centered, cart and avatar on the right, and the section name as a folding second row. Never let it wrap.
- **Phone menu:** `.sheet`, a full-width panel from the top with its own close row, gray hairline rows (`.sheet-link`) and folding groups (`.sheet-group`) with a chevron, then a blue Sign in button.
- **Feature card:** `.feature-card`, text on the left (badge, H2, paragraph, button and a `.more` link) and a tinted art panel inset 10px on the right with its own 16px corners.
- **Story cards:** `.card` with a 16:9 tinted art panel, title, text and a blue button pinned to the bottom.
- **Product hero:** `.hero-art`, eyebrow, display headline, lead and two buttons on the left, the product on a tinted panel on the right.
- **Anchor bar:** `.local`, right on the hero's lower edge and sticky once scrolled past: product name, anchor links, one small blue button. `.tabcards` follow it, the current one underlined in blue.
- **Accordion with art:** `.feat`, `<details>` rows with H3 titles, one open at a time, a 4px blue bar beside the open row, and an art panel that follows the open row.
- **Pill tabs and stats:** `.pills` with `role="tablist"` over `.stats`, three white 24px cards with a big number and a line.
- **Dark band:** `.deep` with a left-aligned head and translucent `.fam` cards: tinted art, color dots, name, price, a spec list and a white button.
- **Shop:** a 260px filter sidebar (`.refine`) of folding gray filter groups with radio and check options, "Showing 1 – N of N items", a sort select, a grid of white cards with a faint shadow holding a packshot on near white, a badge, a blue product link, the price and one line (no buttons: the name opens the product), and a pager. Accessory rows on product pages use the same card with a small blue button.
- **Build page:** a two-step stepper, a centered H1, vertical thumbnails beside a gray gallery panel, then a buy column with a savings badge, the product name, an underlined specs link, round color swatches, option cards, a total, a full-width button, gray info boxes with line icons, and folder tabs (Overview, Tech specs, Plans).
- **Plans:** the blue bar, the dark offer card, underline tabs for home or business, a boxed yearly or monthly toggle, three near-square plan cards per audience (badge inside the top, name, struck-through and current price, app icon row, an "includes" heading, a bullet list, a blue button and `.more` links), the app benefits grid, a long comparison table with ticks for each audience and the FAQ.
- **Help center:** the ask box as a live search, chips, product tiles with icons that pick a topic (the chosen one outlined in blue), article rows with a small topic line above the question, a count, an empty state and a feedback row.
- **Docs:** a gray area bar, a table of contents with a "Filter by title" field and folding groups, chevron breadcrumbs, a 32px H1, a meta line, cards with uppercase labels and link lists, numbered steps, a note with a blue left rule, a command block, an "In this article" rail and a feedback row.
- **Careers:** the pale sun hero with a keyword field, a location select and a Find jobs button, a role list with blue titles and a meta line, and four life cards.
- **About:** a wide tinted art panel with a white text box laid over its left side, values as three plain columns, leadership with initials, a call to action and a row of links.
- **Cart:** line items with a tinted thumbnail, a quantity stepper and Remove, and a summary card that also holds the checkout form.
- **Forms:** inside a 24px white card; labels above 44px fields with 4px corners; errors in a reserved line under each field; a success panel replaces the form.
- **Footer:** light gray, six columns of small links with a heading each, then a region select with a globe icon, a privacy choices link with a small toggle icon, legal links and the copyright line.

## Do and don't

- Do keep the home hero light and centered, with the switch, ask box and chips stacked under the greeting. Product pages lead with gradient art and a left-aligned headline instead.
- Do draw products as clean flat illustrations on pastel tints, or use the user's own product photos on the same tints (on light gray in the store). Don't use stock photos, 3D renders, isometric scenes or device mockups of real brands.
- Do use violet for new and limited-time badges and the offer bar, and yellow for savings. Don't use violet or yellow for buttons or links.
- Do keep buttons rectangular with small corners and keep pills for switches, tabs and chips.
- Don't use emoji, gradient text, glassmorphism, neon glows or bouncy motion. Use uppercase only for eyebrows and docs labels, italics only in the ask box, monospace only for docs commands.

## Voice

Warm, plain and helpful, like a good shop assistant. Lead with what the person gets ("Your first month is on us"), then the detail. Short sentences, everyday words, numbers with units. Questions in the help center and FAQ are phrased the way people ask them ("Which plan is right for me?"). Docs are direct and procedural ("Open the admin page and choose People"). No exclamation marks, no em dashes, no hype words, no lorem ipsum.
