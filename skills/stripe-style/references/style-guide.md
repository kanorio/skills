# Style guide: Stripe style

The look in one sentence: a white canvas, one silky curved ribbon of warm color, light two-tone headlines, a quiet grid of hairline rails and dashed dividers, and the product's own screens in front.

## Tokens

All values live as CSS custom properties on `:root` (light, the default), repeated for dark under `@media (prefers-color-scheme: dark)` and `:root[data-theme="dark"]` in `assets/template.html`, and as data in `tokens.json`.

| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--bg` / `--bg-soft` | white / a breath of blue-gray | deep navy / one step lighter | page / alternating sections, the footer, fact cards |
| `--surface` / `--surface-2` | white / pale blue-gray | navy steps | cards, inputs / the rate column, product-row art panels |
| `--text` | navy ink | near-white | headlines and body |
| `--text-soft` | slate blue | light slate | the second tone of a headline, pull quotes |
| `--text-muted` | blue-gray | light gray-blue | leads, descriptions, captions |
| `--border` / `--border-strong` | pale blue hairline / stronger | white at 10% / 20% | card edges / inputs |
| `--rail` | pale blue hairline | white at 8% | frame rails and the rules between sections |
| `--dash` | a slightly darker hairline | white at 16% | dashed dividers inside sections, the FAQ, the footer columns |
| `--accent` / `--accent-hover` / `--accent-text` | indigo / deeper / white | lighter indigo | primary buttons, active filter pills, accent bars, focus |
| `--accent-soft` / `--accent-line` | pale lavender / lavender | translucent | square toggle buttons, check marks / the secondary button border |
| `--link` | indigo | pale indigo | links, categories, sub-navigation links |
| `--navy` / `--navy-2` | deep navy / indigo | darker | the dark bands, the custom pricing card / the bottom of the numbers band |
| `--success` / `--warning` / `--danger` | green / amber / red | lighter versions | status pills and form states |
| `--w1` to `--w6` | ice blue, lavender, orange, coral, magenta, violet | the same | the ribbon, story tiles, gradient numerals, card art |
| `--wash-opacity` | 1 | 0.78 | softens every gradient in dark |

Indigo is the main interactive color. On dark panels (the navy bands, the custom pricing card) the primary button turns white with an indigo or navy label, and secondary buttons become white outlines. The six ribbon colors never fill a button, a link or a paragraph.

## Typography

- **Onest** for everything readable; **Source Code Pro** for code, API paths and changelog dates. Money and counts use `font-variant-numeric: tabular-nums` (the `.num` class).
- Headlines are light, weight 350: display 48px (`.display`, once on the home page), page H1 44px, section H2 32px, tile titles 26px (`.h3`), card titles 22px (`.h4`). Letter-spacing about -0.02em, line-height 1.1 to 1.2.
- **Two-tone headlines** (`.tt`): the first sentence in `--text` makes the claim; a `<span>` continues in `--text-soft` with the explanation. Both are one heading. Split at a sentence boundary. `.tt-stack` puts the second tone on its own line ("What's happening / The latest from …"). Hero and section headlines are two-tone; article titles, pricing titles and list-page titles can be one tone.
- Body 16px at 400, leads 18px in `--text-muted`. Labels, buttons, card names, categories and dates use 450; stat figures in lists use 450 at 24px.
- Page text is never set in capitals. Small field labels inside interface cards may be (`SUMMARY`, `ITEMS`), as on a real dashboard.
- **Labels** above a statement start with a small indigo ring with a dot (`.lmark`).
- **Bold lead-in paragraphs**: in feature columns the first sentence is ink at 450 and the rest continues muted in the same paragraph (`<p><strong>Migration support.</strong> We move …</p>`).

## Spacing, layout and radius

- Frame 1264px with a 16px inset. Two hairline rails run down the frame edges through every view (`main::after`) and the footer; rails hide under 700px. Sections are separated by full-width hairlines between the rails (`.ruled`, `.rule-top`); dividers inside a section are dashed (`--dash`).
- Sections are 64 to 112px tall. The home hero adds about 104px of inset on desktop, so the headline starts inside the frame.
- Radius: 4px for buttons, inputs and square toggles, 6px for cards and tiles, 8px for media, pricing cards and rate cards. Pills (filters, status, the pricing section tabs) are fully round.

## Surfaces and depth

- Tiles and product rows are white with a 1px pale hairline and no shadow.
- Interface cards that float over art use `--shadow-soft` (a wide, faint blue shadow). Pricing cards, the featured blog post and story tiles use the layered `--shadow-float`; rate cards use the tighter `--shadow-card`.
- Depth comes from overlap: a checkout in front of a device, a receipt in front of a table, a browser frame over the ribbon.

## Signature elements

Keep at least five on the home page.

1. **The ribbon.** One silky curved band of color (`<svg class="ribbon"><use href="#ribbon"/></svg>`), ice blue at its edge, then orange, coral, magenta and violet, with fine lines along the curve. It sweeps from the top middle of the hero to the right edge and runs behind the header. Product pages flip it behind the browser frame; contact and sign-up put the form card on it. Pricing uses its straight cousin, the sash (`<svg class="sash"><use href="#sash"/></svg>`): a diagonal band from the lower left to the upper right, violet to orange, behind the pricing cards and the section tabs. At most one per view; text-heavy pages (stories, articles, about, legal) and the customers page have none, and it never sits behind body text.
2. **Light two-tone headlines.** Weight 350, ink then slate.
3. **The frame.** Hairline rails at the frame edges, hairlines between sections, dashed dividers inside them, and a 1px indigo bar (`.bar`) on the column line beside stats, dates and categories.
4. **Sub-navigation.** Every inner page starts with a row under the header: the section name (or a breadcrumb) on the left, indigo section links on the right.
5. **Interface cards.** The product's real screens in HTML: checkouts, invoices, payout lists, a card, a browser frame, a table.
6. **Square toggles.** Tiles carry a lavender square with an expand icon in the top right (it turns indigo on hover); accordions and FAQs end in a lavender square plus that turns into a minus.
7. **Dark bands.** A numbers band (centered light headline, four figures, an indigo line burst rising from the bottom) and a developer band (two-tone headline, steps, tabbed code, gradient numerals).
8. **The hover arrow.** A chevron after every call to action that grows a stem on hover (`<i class="ar"></i>`).

## Components

- **Announcement bar:** a 44px navy strip above the header on the home page only, one sentence with an arrow link and a dismiss button.
- **Header:** 76px, transparent, a hairline below; it scrolls with the page. Brand, a Products button that opens a four-column menu (`#mega`: column names over a hairline, indigo product names with a gray line each, a soft "More" column with a promo card, "See all products" below), Customers, Developers, Blog, Pricing; on the right the theme toggle, an outline "Sign in" and the primary "Contact sales". Under 1000px everything moves into the full-screen menu: brand and a lavender close square on top, large rows with chevrons and dashed dividers, a bordered "See all products" card, and two buttons side by side at the bottom.
- **Buttons:** `.btn-primary` indigo with white text; `.btn-secondary` transparent with a lavender border and an indigo label; `.btn-light` white on dark panels. 48px tall, `.btn-sm` 40px. Text links are indigo with the arrow.
- **Logo row:** seven customer names set as type between two rails, spanning the frame.
- **Bento tile:** a 26px title, the expand square, art filling the lower part (the ribbon, a grid-paper background, a warm glow or diagonal hatching) with interface cards on it. The whole tile is a link. Six-column grid: one wide and one narrow, three narrow, one full width.
- **Featured story (home):** the same row as below (initial square, one sentence, outline "Read the story"), then a full-width gradient panel with an interface card, then one line of three facts (a figure in ink, its label in gray).
- **Story rows (home):** a 40px gradient square with an initial, one sentence at 20px, a small secondary "Read the story" button; dashed dividers.
- **Stats:** in dark bands large light figures; on product pages a four-cell row divided by rails; on about and careers pages the same row with gradient-filled figures; in lists a 24px figure with the accent bar.
- **Pricing:** a Standard card split into a description with a button and a tinted rate panel, a navy Custom card with four option tiles, a floating pill of section links, an "Included with every account" grid of check lists, then a sticky product list beside rate cards (a header with a button and checks, then rows of "item | rate" with the rate column tinted and dashed dividers, and an expandable "More features" row), custom pricing and the FAQ.
- **Customers head:** the H1, a lead and buttons on the left; on the right two staggered columns of portrait gradient story cards (company name top left, a type icon top right, "Read story" at the bottom); then a soft band with customer names in a four-column grid.
- **Story tiles:** two columns of colored gradient tiles (`.g1` to `.g6`) with the company name set as type top left, a content-type icon top right and a white title at the bottom.
- **Case study:** a fact card (company, products used, region, size) beside the H1, a sticky column of figures with accent bars and "Ready to get started?", then Challenge, Solution and Results, and an indigo quote card.
- **Blog:** a featured post card (category, title, author, excerpt, gradient art) over the ribbon, category pills, then rows of date with accent bar, category, title and excerpt, and a gradient thumbnail.
- **FAQ:** the heading on the left, questions on the right between dashed dividers, each with the square plus.
- **Forms:** contact sales is a centered card on the ribbon with a three-step indicator (underline on the current step), labels left and fields right, Continue and Back; sign-up is the same card with stacked labels. Errors sit in a reserved line under each field; success is a green-edged panel.
- **Closing block:** one shared section after home, product, pricing, customers and the case study: "Ready to get started?", a lead, two buttons and two small items with a square icon box. Blog and article views get the subscribe version instead.
- **Footer:** soft background, four link columns divided by dashed rules, a newsletter row (field and "Continue"), then the locale, the legal line and the brand mark. Contact and sign-up keep only the last row and a header with the brand, the theme toggle and "Sign in".

## Do and don't

- Do show the product as interface cards. Don't use stock photos of people pointing at laptops, 3D coins or abstract blobs instead.
- Do keep one ribbon per view at most. Don't put gradients behind paragraphs or inside buttons.
- Do keep large headlines light; medium weight is for labels, card names and small figures.
- Do align money in tabular figures. Don't mix currencies without their symbols or codes.
- Don't use emoji, card-network logos, bank logos, fake security seals, neon glows or bouncy motion.

## Voice

Calm, exact and plain. Lead with the outcome, then the mechanism ("Each deposit is matched to its invoice automatically, fees and partial payments included"). Name the money: amounts, currencies, days. Numbers must be real or clearly marked as drafts. No exclamation marks, no em dashes, no "revolutionary", "seamless" or "supercharge", no lorem ipsum.
