# Style guide: Starbucks style

The look in one sentence: a white header with uppercase, widely tracked navigation and black sign-in pills, a one-line green strip, half-photograph and half-colour blocks with the copy centred in the colour, green titles tracked open, products in house-green circles, a pickup bar fixed to the bottom of the menu, and one humanist sans for everything.

## Tokens

Every color is a custom property on `:root` in `assets/template.html`, redefined for the evening theme under `[data-theme="dark"]` and under `prefers-color-scheme: dark` when no theme is pinned. The same values are in `tokens.json`.

| Token | Day (default) | Evening | Use |
|---|---|---|---|
| `--bg` | white | evergreen black | the page, the header, form and auth cards |
| `--surface` / `--surface-2` | neutral cream / near-white grey | two steps up from the page | cream panels in split blocks, the rewards hero, tab boxes, cream cards / the sub-navigation and breadcrumb strips |
| `--text` / `--text-muted` | near-black / grey | warm white / sage grey | headlines and body / secondary lines, calories, footer links |
| `--border` | soft grey | dark green-grey | hairlines under category headings, list rows, the footer |
| `--green` | brand green | a darker brand green | the strip, bands, green panels, the first tier, the current-page tab, the sign-in page |
| `--deep` | house green | house green | product circles, the drink band, the nutrition band, the pickup bar, dark panels |
| `--accent` / `--accent-text` | action green / white | mint / evergreen | solid action pills: join, add to order, sign in |
| `--link` | action green | mint | text links, outline pills, steppers, the selected chip and size ring |
| `--title` | brand green | mint | display titles, copy in cream panels, rewards headings |
| `--ink` / `--ink-text` | black / white | white / evergreen | the "Sign in" and "Join now" pills in the header and the menu sheet |
| `--mint` / `--mint-soft` | pale mint / mint white | dark mint | the rule under section heads, selected sizes and amounts / the gift hero |
| `--gold` / `--gold-ink` / `--gold-line` | honey gold / bronze / drawing gold | lighter versions | the middle tier, the reward-cost badge / eyebrows and line icons on cream / the drawn step illustrations |
| `--sand` / `--sand-soft` / `--olive` | warm sand / warm white / dark olive | warm dark steps / light olive | the rewards page only: the hero and the tab box / the rest of the page / its headings |
| `--berry` | seasonal berry red | a darker berry | one seasonal panel per page, featured cards, the "New" tag, the selected pin |
| `--error` / `--focus` | red / green | lighter versions | form errors / focus rings |

Green carries the brand in three steps: brand green fills strips, bands and panels; house green holds products and the ordering chrome; action green marks what you press. Black appears only in the header pills. Cream is the second surface; the rewards page alone turns warmer, on sand with olive headings, so membership feels like its own room. Gold stays rare (one tier, the cost badge, eyebrows) and berry is the season: one panel on home, half the featured cards.

## Typography

- **Nunito Sans** (variable, 200 to 1000) for everything. It is a humanist sans; there is no second family.
- **Display titles** (`.display`, about 50px): 700, letter-spacing +0.04em, line-height 1.2, centred and green (`--title`) at the top of landing pages and the featured menu, olive in the rewards hero. A landing page may set its title in capitals with wider tracking. The gift hero keeps its title in text colour.
- **Page titles**: `.h1` 28px at 700 on the menu and category pages; `.title` 36px at 800 for the drink name, sign in, join, help and legal.
- **Section heads**: `.h2` 24px at 700 (split panels, menu categories, featured cards); `.h3` 19px at 700. Sentence or title case, never italic, letter-spacing -0.01em.
- **Section heads with a rule** (`.rule-h`, `.auth-sub`): 24px or 19px at 700 over a 2px mint line, on the drink page ("Size options", "What's included") and in the join form.
- **Uppercase** is for the navigation (14px, 800, 0.1em), eyebrows (`.eyebrow`, 16 to 19px, 700, 0.1em, bronze) and row labels (`.label-caps`, 14px, 700, 0.1em, text colour), nothing else.
- Body 16px at 400, line-height 1.6. Leads inside split panels are 19px at line-height 1.75 and take the panel's colour: green on cream, white on green, house green and berry.
- Pills are 16px at 600 (14px in the header); the large action pills are 19px at 600.
- Copy is short and warm: "Order ahead, skip the line", "Baked before the doors open". One idea per block.

## Spacing, layout and radius

- The header, the strip and every band run edge to edge; content inside sits in a 1280px page with 16 to 40px gutters. The menu and category column stops at 820px.
- **Split blocks** (`.split`) are two equal columns, 340 to 440px tall, separated by 32px of page colour. Alternate the photo side (`.split.rev`). On phones the photo stacks on top at 4:3 and the panel follows.
- **Featured cards** (`.feat`) run edge to edge in two columns with a 32px gap: the photo on top, a colour block below.
- Sections that are not split blocks (steps, tiers, tab boxes, forms, gift rows) sit in the page width with 48 to 80px above and below, centred headings first.
- Radius: pills, chips and the order-type switch are fully round; tier cards, tab boxes, cream cards, form cards and the auth card 32px; gift cards 12px; inputs 6px; product thumbnails are circles; the rewards hero photo is an arch (`.arch`: a round top over near-straight sides); photographs in split blocks and featured cards have square corners because they meet the page edge.
- Spacing steps: 4, 8, 12, 16, 24, 32, 48, 64, 96px.

## Surfaces and depth

- Mostly flat. Colour, not shadow, separates things: a green panel next to a photo, a cream band between white sections.
- Floating things get `--shadow-float`: the add-to-order pill, the gift row arrows. Form cards get `--shadow-card`; the menu sheet, the order tray and the toast get `--shadow-overlay`.
- The header has a hairline underneath and a soft shadow once the page scrolls.

## Signature elements

Keep at least five of these on the home page and the menu.

1. **The header.** White, the wordmark on the left, uppercase tracked links with a 6px green bar under the current section, then a pin with "Find a café", a black outline "Sign in" and a black solid "Join now".
2. **The one-line strip.** Brand green, one bold line and a white outline pill side by side, centred. Home opens with it; landing pages put one under their title.
3. **The split block.** A photograph fills one half; a flat colour fills the other (cream with green copy, brand green, house green or the seasonal berry) with an H2, a centred lead and one pill. Blocks alternate sides down the page.
4. **Green display titles.** Centred, green, tracked open, at the top of landing pages, the featured menu and the rewards hero.
5. **Product circles.** Every drink, pastry and bag on the menu and category pages sits in a house-green circle, cut out with a soft contact shadow, with the name beside or under it.
6. **The pickup bar.** House green, fixed to the bottom of the menu, category, featured and drink pages: "For item availability" over an underlined café select, and an order bag with a count on the right.
7. **Membership and store entry points.** Rewards, sign-in and the café finder are always one click away: in the header, in a cream rewards band on home, and in the closing band.

## Components

- **Header** (`.site-header`): sticky, 96px (68px on phones). When the bar would not fit on one line, `fitNav()` first hides the "Find a café" label (`.tight`) and then swaps the links for the menu button (`.compact`). Never let links wrap. On join and sign in it keeps only the wordmark and the theme toggle.
- **Menu sheet** (`#menu`): a dialog sliding in from the right with plain 20px links, one hairline, the two black pills and the find link.
- **Strip** (`.strip`, `.strip-line`) and **page title** (`.page-title` > `.display`).
- **Band** (`.band`, `.band.cream`): centred, padding 40 to 64px. Put at most one pill or one search field in it.
- **Split** (`.split` > `.split-media` + `.panel.p-cream|p-green|p-deep|p-berry`): add `on-green` to the split when the panel is coloured so pills and eyebrows turn white. `.panel.left` left-aligns an informational panel (our story); campaign panels stay centred. `.split-media.art-gift` draws tilted gift cards instead of a photo.
- **Menu** (`.subnav`, `.menu-layout`, `.cat-nav`, `.cats`): the grey sub-navigation, a sticky category list on the left, then groups as H2 with a hairline over two columns of circles with the category name beside each.
- **Category page** (`.crumbs`, `.grid-items`): breadcrumbs, an H1, sub-groups as H2 with a hairline over three columns of larger circles with the name centred underneath.
- **Drink page**: the grey breadcrumb strip, the house-green band with the cut-out (no circle) and the name and calories at 36px, "Size options" as cup icons in a row where the chosen one gets a green ring on mint, "What's included" as outlined fields with the label on the border and a green circled chevron, steppers with round minus and plus, a house-green "Customize" pill that opens more options, the floating green "Add to order" pill with the price, and the nutrition band with a gold reward-cost badge, three figures and an outline pill that opens the ingredients.
- **Pickup bar** (`.pickup-bar`, `#pickup`, `#bag`, `#tray`): adding without a café shows the error above the select; the bag opens a small tray with the lines and the total.
- **Featured** (`.feat-grid`, `.feat`, `.feat-body.f-green|f-berry|f-deep`).
- **Steps** (`.steps`): three centred columns with a 48px gold drawing, an H3 and one muted sentence. On the rewards page the drawings are small multi-stroke scenes (`#il-collect`, `#il-treat`, `#il-grow`): a cup gathering leaves, a pastry beside a cup, a sprout climbing out of a pot.
- **Tier cards** (`.tier.t-sprout|t-grove|t-canopy`): green, gold and near-black, 32px corners, the name and requirement centred, benefits as a checked list.
- **Tab box** (`.tab-box`): cream panel with tabs labelled by a number and a leaf; the selected tab gets a 4px green underline; arrow keys move between tabs.
- **Store finder** (`.finder`): on desktop it fills the screen under the header, the list scrolls inside its panel and the footer is hidden; on phones the map sits above the list and the page scrolls. A list panel with a pickup or delivery switch (`.seg`), an underlined search field and a "Filter" pill that opens the amenity chips, then the cafés (number badge, name, address and distance, today's closing time, a "Hours and details" disclosure); a drawn map with numbered pins fills the rest. A card and its pin select each other.
- **Gift cards**: a mint hero with tilted cards on both sides, four ways to give (icon, H3, one line, outline pill), rows by occasion (`.row`: a caps label, a "See all" text pill that opens the row into a grid, a scrolling track and a round next arrow), the live preview and eGift form, then two cream cards.
- **Sign in and join** (`.auth`, `.auth-card`, `.ofield.float`): join puts a white card with 32px corners on brand green; sign in (`.auth.plain`) puts the same card, lifted by a soft shadow, on white. Both have a centred 36px title, sections under mint-ruled heads, outlined fields whose label rises onto the border, a centred solid pill and a one-line link to the other form.
- **Forms elsewhere** (`.form-card`): labels above 48px inputs with 6px corners, errors floating under the field (space is reserved, so nothing moves), a solid pill to submit and a success state with a mint badge.
- **Footer**: white, five columns of 16px grey links under 19px regular headings, a hairline, round black social buttons, the 16px legal links in a column and the copyright. On phones the columns fold into disclosures.

## Do and don't

- Do let colour panels and photos share each block 50/50. Don't put text over photographs.
- Do centre copy in campaign panels, bands, strips and titles. Left-align only informational panels.
- Do use one sans in heavy weights (700 to 800 for headings). Don't add a serif or a script to the interface.
- Do keep the header white (evergreen black in the evening) with black pills. Don't make it green; the green belongs to the strip and the bands.
- Do show products in circles on the menu and category pages. Don't use square product tiles or bordered cards there.
- Do use a pill for every action; plain text links are for sentences and "See all".
- Don't use emoji, festive clip art, or anything that copies a real chain's cups, mascots, logos or social icons.

## Voice

Friendly, short and practical, like a barista who remembers your order. Lead with what the guest gets ("Order ahead, skip the line"), then one sentence of detail. Use "we" for the company and "you" for the guest. Numbers are specific (6 cafés, 25 leaves, 5 am). No exclamation marks in headings, no superlatives about the coffee.
