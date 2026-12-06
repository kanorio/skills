# Style guide

A black page, products that glow, and condensed capitals that read like labels on a chassis. Red is the one signal colour; purple and blue come only from the pictures and the highlights band. When a visitor starts choosing, the page turns white and grey so prices and specifications are easy to compare. Thin lines, cut corners and corner brackets make every panel look engineered.

## Tokens

| Role | Dark (default) | Light | Use |
|---|---|---|---|
| `--bg` | `oklch(0% 0 0)` | `oklch(100% 0 0)` | The canvas, the header, dark bands |
| `--surface` / `--surface-2` | `oklch(16.5% 0.008 290)` / `oklch(21% 0.012 290)` | `oklch(95.5% 0.003 290)` / `oklch(92% 0.004 290)` | Panels on black: steps, creators, the article side panel, the support grid |
| `--text` | `oklch(100% 0 0)` | `oklch(13% 0 0)` | Text and icons |
| `--muted` | `oklch(74% 0.006 290)` | `oklch(42% 0.005 290)` | Dates, model numbers, captions, secondary lines |
| `--border` | `oklch(33% 0.01 290)` | `oklch(86% 0.004 290)` | Instrument lines, card frames, table rules |
| `--paper` / `--paper-2` | white / `oklch(96.5% 0 0)` | `oklch(96.5% 0 0)` / `oklch(92.5% 0 0)` | The white and grey product sections, in both themes |
| `--accent` / `--on-red` | `oklch(55.5% 0.222 27.5)` / white | same | Filled buttons, the promo strip, the red band, the active pager dash, the slider fill |
| `--red-ink` | `oklch(66% 0.2 25)` | `oklch(50% 0.2 27.5)` | Red text: double-slash tags, links, match times, points (lighter on black, darker on white so small text passes contrast) |
| `--grad` | indigo to violet | same | The one gradient button (the gear finder) |
| `--deep` | near-black to purple to near-black | pale lilac | The highlights band and the membership rank table |
| `--campaign` | `oklch(82% 0.13 200)` | text darkens to `oklch(47% 0.1 215)` | The campaign view only: dates, prize frames, its button |

Sections switch their local `--tx`, `--mu`, `--ln` and `--card` (`.dark`, `.paper`, `.grey`, `.deep`, `.redband`), so a card or a line inside any band picks the right colour. Pictures never change between themes; bands that hold a picture stay dark in both.

## Typography

- One variable font, Saira, weight 400 to 800 and width 75% to 112.5%.
- Headings (`.h1`, `.h2`): weight 700, `font-stretch: 80%`, uppercase, 46px on desktop and 28px on phones, line-height 1. The news list heading runs at 70px (40px on phones) and an article title at 46px (30px on phones).
- Display words (`.disp`, the hero model name, campaign title): weight 700 to 800, `font-stretch: 112.5%`, uppercase, letter-spacing 0.04em, 52 to 64px (34px on phones).
- Outline capitals (`.outline`, the about hero): weight 800, expanded, transparent fill with a 1.5px white stroke; one line may be filled.
- Card titles and product names: 15 to 21px, weight 700, condensed; product names keep their model number (`Keel 16 (2027) K16-27`).
- Reading text: 16px (15px on phones), `font-stretch: 87.5%`, line-height 1.4 to 1.6.
- Labels: 11 to 13px, weight 600 to 700, uppercase; the eyebrow (`.eb`) starts with `// `, the section kicker (`.k`) with a backslash.
- Numbers in stat rows: 30 to 40px, weight 700, with a small uppercase caption under them.

## Layout and spacing

- Content width 1300px plus 24px gutters (16px on phones). Spacing steps: 4, 8, 12, 16, 24, 32, 48, 72px.
- Sections have 72px of padding above and below on desktop and 52px on phones; most headings are centred, with a one-line lead under them.
- Bands alternate by job: black for stories and launches, white or grey for choosing (series cards, product grids, comparison, membership earn and spend), purple for highlights, red for one call to action.
- Grids: product cards four per row, articles three, creators four, squads four; on phones cards stack to one or two columns and rails scroll sideways.
- Breakpoints: 1240 (navigation folds into the menu), 1000 (four columns become two), 760 (phones).

## Surfaces and depth

- Corners are square everywhere except the round help button and avatar dots.
- Product cards sit white on grey with no border; on hover a soft shadow (`0 10px 30px` at 12% black) lifts them. Nothing else carries a shadow except the floating help bubble.
- Depth on black comes from light in the pictures, the purple gradient band and the vertical side labels, not from shadows.

## Signature elements

1. **The red promo strip** under the black header, one line of regular-weight text linking to the membership; phones get a shorter line so it never wraps.
2. **The slanted dash pager**: skewed 34 x 3px dashes under the hero, the active one red, with a pause button.
3. **Double-slash tags**: every article and category label starts with a red `// `.
4. **Instrument lines** (`.hud`): a 1px rule with a short thick segment at the left and a tick at the right, under section heads and in the footer.
5. **Cut corners** (`.cut`): one corner clipped at 18px on side panels and feature cards.
6. **Corner brackets** (`.frame`): two 22px brackets at opposite corners, red (or the campaign colour) around prizes and feature panels. A box that scrolls sideways (the rank table) uses the chamfer frame (`.chamf`) instead, with red cuts at two corners, because overflow would clip the brackets.
7. **The highlights band**: a saturated violet glow with fine grain over the purple gradient, a founding year in a vertical label on the left and the wordmark in outline on the right.
8. **The sticky product bar**: name with model number, price and a red Select button, with page tabs under it.
9. **The red band**: one full-width red section per page for the main call to action, with a white button.

## Components

- **Header**: black, 52px, the wordmark in red at the left (it stays, centred, on phones), centred uppercase links with a red underline on hover and for the current page, then search, theme, account and bag icons. The promo strip sits under it.
- **Buttons**: square, 40px (44px on phones), uppercase 14px. Red filled; outline (`.line`) in the text colour; white on red bands; the gradient button only for the finder.
- **Text links** (`.link`): red uppercase with a chevron.
- **Hero slide**: full-bleed render, a left-to-right black fade, model name in display capitals, one sentence, two buttons.
- **Gear rail**: 4:3 cut-outs standing straight on the white section, five per row on desktop, a label under each, red arrows at the sides.
- **Product card**: optional boxed tag (Best seller, New, Coming soon), render, name with model number, a short spec list, "store price from", price, red button, "Learn more" link.
- **Finder**: budget slider with a red fill, then four selects; a live count and an empty message.
- **Comparison**: columns with stock flag, render, name, SKU, price, button and a compare checkbox, then a spec table; the switch highlights rows that differ.
- **Article card**: render, red double-slash category, uppercase title, one line, author and date.
- **Creator card** (`.pl`): dark panel, expanded handle, uppercase role and city, a faint rotated square in the corner.
- **Rank table**: columns per rank with a coloured hexagon icon, ticks per perk.
- **Forms**: uppercase 11px labels, 44px square fields, an error line under each field, a success panel that echoes what was sent.
- **Help bubble**: round black button with a red ring at the bottom right, a dismissible prompt and a small link panel.

## Do and don't

- Do keep red for actions and labels; never fill large areas with it except the promo strip and one red band.
- Do keep headings condensed and uppercase; never set reading text in capitals.
- Do show model numbers, prices and stock states where a product appears.
- Do keep every corner square.
- Don't add a second accent colour outside a campaign page.
- Don't put product cards on black; choosing happens on white and grey.
- Don't use shadows or glows on interface elements; the glow belongs in the pictures and the highlights band.
- Don't use photographs of faces; use back or side views, crowds as lights, and gear.

## Voice

Short, confident and specific. Numbers carry the claims: hours of testing, decibels, refresh rates, grams. Headlines are three to six words in capitals ("Built for the long match"); body lines explain one thing each. Labels are plain verbs ("Select", "Compare", "Notify me"). No hype words, no exclamation marks.
