# Style guide: Claude style

The look in one sentence: warm paper and near-black ink, serif headlines at a medium weight under large hand-drawn objects, compact ink buttons, the product shown as light or dark windows resting on soft contour-lined tiles, hand-drawn objects with a flat peach fill, and a near-black closing band that runs into the footer.

## Tokens

All values live as CSS custom properties on `:root` (light, the default), repeated for dark under `@media (prefers-color-scheme: dark)` and `:root[data-theme="dark"]` in `assets/template.html`, and as data in `tokens.json`.

| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--bg` / `--bg-alt` | warm paper / oat, one step darker | warm charcoal / one step darker | page / alternating bands, featured cards, callouts |
| `--surface` | white | lifted charcoal | plan cards, journal cards, forms, light windows, the floating note |
| `--text` / `--text-muted` | near-black ink / warm gray | paper / light warm gray | headlines and body / leads, captions, meta |
| `--border` / `--border-strong` | faint hairline / stronger | charcoal steps | card edges and rules / inputs, outline buttons, table and FAQ rules |
| `--soft` / `--soft-text` | pale oat / dark gray | charcoal / paper | the soft secondary button |
| `--accent` / `--accent-text` | terracotta / paper | lighter terracotta / ink | the brand mark, the send button, one detail in a drawing, focus |
| `--primary` / `--primary-text` | ink / paper | paper / ink | primary buttons and selected chips |
| `--footer`, `--footer-raised`, `--footer-line` | ink steps | deeper ink steps | the closing band, its raised card and the footer |
| `--sand` / `--line` | soft peach / ink | dark peach / paper | the fill and the stroke of tile illustrations |
| `--sketch` | oat gray | dark oat | the flat fill of the sketch objects above section heads and on plans |
| `--t-clay`, `--t-peach`, `--t-sage`, `--t-sky`, `--t-lilac`, `--t-sand` | muted tile hues | the same hues, deeper | tiles behind windows, illustrations and cover strips |
| `--t-deep` / `--on-deep` | deep clay / paper | darker clay / paper | the one full-bleed statement band on the customers page |
| `--tile-line` | white at 34% | white at 13% | the contour lines on tiles |
| `--card`, `--card-2`, `--card-line`, `--card-text`, `--card-muted` | ink steps and paper text | darker ink steps | dark product windows; `.ink.paper` swaps them for paper values |
| `--c-clay`, `--c-sage`, `--c-sky` | bright clay, sage, sky | the same | code dots, highlights, bars and citations inside windows only |

Terracotta is rare on purpose: the mark, the small send button and one detail in a drawing. Links, list markers, quote marks and the current nav item are ink or gray. Text buttons are ink, soft gray or hairline, never terracotta. Tile colors are muted and never carry body text; a tile may hold a window, a drawing, or a name set large as type.

## Typography

- **Source Serif 4** (variable weight and optical size) for display, H1 to H4, plan names, quotes, story figures and the wordmark. Weight 500, normal letter-spacing (display at -0.005em). No bold serif, no italic.
- **Instrument Sans** for everything else: body, article text, leads, buttons, forms, labels and meta, weight 400 to 600.
- **The system monospace** (`--mono`) only inside product windows (timestamps, file names, code) and for file-format chips. Labels and eyebrows are small sans, never mono.
- Scale at 1440px: display 72px, H1 64px, H2 52px (section heads), H3 32px (plan names, featured titles), H4 20px (card and step titles). The home hero headline is smaller and lighter, about 56px at weight 400; the statement band on the customers page is about 70px with a tight 1.0 line height. Leads are the sans at 23px, body 17px with line-height 1.6, meta 12 to 13px.
- Articles set the sans body at 20px in a 640px column, the lead at about 22px, serif H2s at about 36px, with generous space above the title. No drop caps.
- Labels are sentence case. The only capitals are tiny New badges and the parent company's wordmark in the footer. No exclamation marks.

## Spacing, layout and radius

- Frame 1280px with a 20 to 72px gutter. Sections are 72 to 128px tall; bands alternate between paper and oat.
- **Section heads are centered**, with a hand-drawn sketch object about 92px tall (`.sk.sec-icon`, a different object for each section) above an H2 and an optional lead. Left-aligned heads are for the "heading on the left, content on the right" rows (`.side-row`, `.head-row`) and for page heads beside media.
- Inner pages start with a thin breadcrumb bar (`.subnav`) under the header: crumbs on the left, an "Explore here" drop-down of in-page links on the right.
- List pages put filters in a left column (`.with-side`): a plain list or folding groups, plus a small newsletter card on the journal.
- Radius: 8px buttons and inputs (6px for the smallest buttons), 24px plan and form cards, 16px journal cards, tiles and callouts, 12px for floating cards and segmented controls. Chips and filter pills are fully round.

## Surfaces and depth

- Cards are white with a faint hairline and no shadow. A featured plan or a floating card gets a soft, wide shadow.
- Product windows carry the only strong depth: a title bar with three dots and a mono title, dashed row dividers, and a deep shadow when dark or a soft one when paper. On a tile with `.crop` the window runs off the right and bottom edges.
- The closing band and the footer share one near-black field in both themes; the band's newsletter card is one step lighter.

## Signature elements

Keep at least six on the home page and the product page.

1. **Warm paper, near-black ink, white cards.** The page is never pure white; cards are.
2. **Centered serif section heads under a large hand-drawn object** with a wavering ink line and a flat oat-gray fill.
3. **Product windows on contour tiles.** Light (`.ink.paper`) or dark (`.ink`) windows built in HTML, resting on clay, peach, sage, sky, lilac or sand tiles traced with faint white contour lines (`#contours`).
4. **Compact buttons.** Ink at 40px with an 8px radius; a soft gray secondary; a hairline outline; 36px in the header, 28px in tables and floating cards.
5. **Breadcrumb bar on every inner page.**
6. **Hand-drawn objects.** On tiles: a 1.7 ink line over a flat peach fill nudged a little off the line, with one terracotta detail. Above sections and on plans: larger sketch objects (`.sk`), a slightly wavering ink line over a flat oat-gray fill, a different object for each section and a set that grows more complex from plan to plan.
7. **The near-black close.** A closing band with a serif line, a paper button, a dark button and a raised newsletter card, then the footer with an "ask" field and a small terracotta send button, and a bottom row with the parent company's wordmark, small icon links and an outline language picker.
8. **One quiet accent.** Terracotta on the mark, the send button and one detail in a drawing; everything else is ink.

## Components

- **Header:** paper and blurred, sticky, a hairline after scrolling. Mark and serif wordmark, five muted sans links, three of them drop-downs with a small chevron (`details.dd`; the current page gets a thin ink underline), the theme toggle, a hairline "Talk to us" button and an ink "Join the waitlist" button, both 36px. Below 1120px the outline button hides; below 960px the links move into a drop-down inside the header; below 520px the ink button moves there too.
- **Breadcrumb bar:** 44px, 13px text, hairlines above and below, sticky under the header; the right side is an "Explore here" drop-down.
- **Home hero:** a centered stack on the left (serif headline, a serif tagline, a sign-in card with a hairline single sign-on button, "or", an email field and an ink button, fine print, then a small outline button) and a tall tile with a cropped window and a floating suggestion note on the right.
- **Product hero:** H1, lead, a column of ink and soft buttons and a fine line on the left; a paper window on the right. Below it a row of small "ways in" tiles and the customers' names set as type; further down, rows of customer voices (the name set in serif on the left, the quote, the role and a small soft Read button on the right).
- **Trio:** three tiles in different colors, each holding a cropped window, with an H4, one line and format chips underneath.
- **Tabs:** a segmented control (12px radius, a white chip for the selected tab), then copy beside a tile.
- **Plans:** four white cards with a 72px sketch object (one set that grows more complex from plan to plan), the serif name, a sans tagline, the price in the sans at 600, a fine billing line, a full-width ink button, a fine "no commitment" line, a rule, and "Everything in X, plus:" above a check list.
- **Comparison table:** plan names in serif with tiny ink buttons in the header, serif group rows, filled ink dots with a paper check for included, a muted cross for not included.
- **Journal cards:** white, 16px radius, a meta row (small icon and kind on the left, date on the right), a serif H4, one line, and small tag chips at the bottom. The featured card is oat with a large drawing.
- **Article:** a lilac app tile, H1 and lead on the left with an ink button; a meta column (kind, author, date, reading time, share) on the right; a left table of contents beside the sans body; an oat callout card.
- **Customer cards:** an oat cover with the organization's name set in serif and a colored contour strip along the bottom, then a one-line sans title and a fine sector line.
- **Case study:** a centered tag chip, a centered H1 and an ink button; a wide sand tile with the name; a facts row (a definition list and two serif figures between hairlines); a small sticky card on the left of the story; a centered serif quote; more stories.
- **Forms:** white cards with a 24px radius; labels above 44px fields; a reserved error line under each field; radio choices as round chips; success replaces the form.
- **Floating news card:** one dismissible card in the bottom right on wide screens, with a label, a serif title, a line, a 28px ink button, a lilac tile and a close button.
- **Footer:** the closing band, then the wordmark with the ask field, four link columns with muted sans headings, and a bottom row: the parent company's wordmark in small spaced capitals over the legal line, small original icon links and an outline language picker.

## Do and don't

- Do show the real product in windows. Don't use screenshots of other products, laptop mockups or glowing abstract shapes.
- Do use photos when the brief has them (see `images.md`). Don't hot-link stock photos.
- Do keep tiles muted and lines faint. Don't use gradients, neon, glass effects or saturated fills.
- Do keep headlines in the serif at 500 with normal letter-spacing. Don't set display text in bold, in the sans, or tightly tracked.
- Don't paint text buttons, backgrounds or headlines terracotta; the send button is the only terracotta fill.
- Don't draw starbursts, sparkles, asterisk marks, robots or chat bubbles as logos or decoration.
- Don't use emoji, icon fonts or more than two layers of overlap.

## Voice

Warm, precise and unhurried, like a good editor. Say what the product does in plain words, then why it matters to the reader ("Every sentence in a memo can carry its sources"). Prefer verbs about attention and care: read, notice, keep, check, write. Short sentences, no hype words ("revolutionary", "supercharge", "magic"), no exclamation marks, no em dashes, no lorem ipsum. Numbers and quotes must be real or clearly marked as drafts.
