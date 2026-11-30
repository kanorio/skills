# Style guide: IBM style

The look in one sentence: white pages on a strict grid, one corporate blue with a purple kept for highlights, large light headlines, outlined cards with 4px corners and a blue arrow in the corner, a thin masthead with a mega menu, dark photo heroes on inner pages, grey "next step" bands and a near-black footer.

## Tokens

Every color is one custom property on `:root` written as `light-dark(<light>, <dark>)` in `assets/template.html`. The page follows the system setting; the toggle pins a theme by setting `data-theme="light"` or `"dark"` on `<html>`, which only changes `color-scheme`. The same values are in `tokens.json`.

| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--bg` | white | near-black | the page and outlined cards |
| `--layer` / `--layer-hover` | light grey / one step darker | dark grey / one step lighter | grey cards, bands, fields, the mega menu side, hover on cards, rows and menu items |
| `--layer-on` | white | a step above the layer | fields that sit on a grey card |
| `--text` / `--text-2` | near-black / mid grey | near-white / light grey | headlines and body / eyebrows, captions, labels |
| `--border` / `--border-card` / `--border-strong` | pale grey / light grey / mid grey | dark greys | rules and list lines / card and plan outlines / field underlines and select boxes |
| `--accent` / `--accent-hover` / `--accent-text` | blue / deeper blue / white | the same | primary buttons, the section bar action, active indicators, promo cards |
| `--link` | blue | lighter blue | text links, the home headline, link lists, pictograms, arrows |
| `--tint` / `--tint-text` | pale blue / deep blue | deep blue / pale blue | blue tags, the careers hero, text selection |
| `--accent-2`, `--tint-2`, `--line-2` | purple, palest purple, lavender | lighter purple, deep purple, mid purple | the featured plan's flag, fill and outline, plan check marks, "new" and report tags, soft promo cards |
| `--promo` | dark grey | the same | the promo strip under a section bar |
| `--band` | near-black | darker black | the footer |
| `--danger` / `--success` | red / green | lighter versions | form errors / the success notice edge |
| `--m1` to `--m6` | blue, pale blue, navy, grey, ink, purple | adjusted per theme | the geometric art and initials blocks only |

Blue does the work: buttons, links, indicators, arrows. Purple is a second, smaller voice for "this one is special": the featured plan, a "new" tag, a soft promo card. Everything else is a grey. Red and green appear only inside forms. Photo heroes keep white text in both themes; the footer re-maps the tokens locally (`.ft`), so components placed in it work unchanged.

## Typography

- **Public Sans** (variable, 100 to 900) for everything readable; **DM Mono** (400) for small machine-like figures: dates in lists, durations, counts, filter counts, the 404 code and the big figures in industry outcomes.
- Display and H1: weight 300, 36 to 54px, line-height 1.17, no letter-spacing. The home H1 (`.display`) is set in `--link` blue; every other H1 is near-black, or white on a photo hero.
- Large section heads (`.h2`): the same size and weight as H1. Most sections open with one.
- Mid headings (`.h3`, 24 to 32px) and `.h4` (22 to 28px) are weight 400: grey-band headings, tab panels, the featured article, mega-menu-sized titles. Card titles (`.ct`) are 20px at 400. Small section labels (`.h5`, "Latest news", "Upcoming briefings") are 20px at 600.
- Leads and split-head intros are 18 to 22px at weight 400, line-height 1.4. Body is 16px at 400, line-height 1.5; card text is 14px.
- Two kinds of label above a title. **Kickers** (`.kicker`) open sections on offering, pricing and industry pages: 14px, weight 500, uppercase, 0.05em tracking, grey ("OVERVIEW", "FEATURES", "CASE STUDIES"). **Eyebrows** (`.eyebrow`) sit inside cards and heroes: 14px, regular, sentence case, grey.
- Big figures come in two kinds. Company facts (`.stats`) are large, light and blue on white. Results in a case study (`.stats.ink`) and prices are bold: 36 to 48px at weight 600 in near-black, with a small bold caption or unit.
- Quotes in case studies and articles use a serif (`--serif`, the system's serif) at 20 to 24px with a hanging opening quote and a bold sans name under it.
- Headlines are plain statements without a full stop. Two lines at most for H1.

## Grid, spacing and radius

- Page width 1376px with 16 to 32px gutters; columns are separated by 32px, cards in a row by 16px.
- **Split heads**: the H2 in the left half and a 22px intro (plus an optional text link or button) in the right half (`.split`). Content follows full width below.
- Section padding 64 to 112px; page heads 24px above, 40 to 64px below. Spacing steps: 2, 4, 8, 12, 16, 24, 32, 40, 48, 64, 80, 96, 112px.
- **Radius**: 4px on buttons, cards, plans, the empty state and grey form cards; pill tags are fully round; the suggested-question chips are 8px with one square corner. Fields, the masthead, the section bar, bands, photo heroes, tabs and the mega menu stay square.

## Surfaces and depth

- Flat. The default card is white with a 1px light grey outline (`.card`); the quieter grey card (`.card.grey`) has no outline. Hover fills them one grey step. No card shadows.
- Lists are separated by 1px rules, never boxed.
- Down a page: white sections, an occasional grey band (`.band-grey`), a grey "next step" band before the footer (`.next`), the Stay connected strip, the near-black footer. Inner pages for stories, the company, events and contact open on a dark photo hero.
- The only shadow (`--shadow-overlay`) is under the mega menu, the assistant button and its chips.

## Signature elements

Keep at least five on the home page and the matching ones on inner pages.

1. **Large light headlines.** 54px at weight 300 for H1 and section heads; the home H1 in blue.
2. **Blue buttons with the arrow on the right.** 48px tall, 4px corners, label left and a 20px arrow right. Primary is solid blue, tertiary a blue outline that fills blue on hover, ghost is blue text, white outline on photos. Small 40px buttons inside plans and cards.
3. **Outlined cards with the corner arrow.** White, 1px grey outline, 4px corners; eyebrow, title, a short line and a blue arrow 16px from the bottom-right corner. Variants: a small square picture on the left (`.card-h`), a picture on top (`.card-img`), a wide card with a tag on the picture (`.card-w`), a client card with a bold blue name and one big figure.
4. **The masthead and the section bar.** A 48px masthead: brand, a short vertical rule, plain grey menu items with a chevron on the one that opens a mega menu, and icon buttons (search, theme, contact) on the right. On section pages a second bar (`.l1`) carries the section name in bold, its links with a 2px blue indicator, and a full-height blue action at the right edge.
5. **The mega menu.** A full-width white panel under the masthead: a grey category column with a blue "all" button at its foot, a blue arrow link and three columns of bold names with one grey line each; the page dims behind it.
6. **Kicker, split head, content.** Uppercase grey kicker, big light H2 on the left, 22px intro and a blue arrow link on the right.
7. **Dark photo heroes.** Case study, about, events and contact open on a full-width dark picture with a white light H1 at the top left, light blue breadcrumbs and the lead at the bottom left; on phones the text sits on a dark band above the picture.
8. **The catalog.** Lists of results, notes and products: checkbox groups in collapsible sections on the left with counts, a full-width search field, "1–8 of 8 items" and a sort select, a grid of outlined cards or a ruled list, and a pager.
9. **Grey "Take the next step" band.** A 32px heading, one line and two buttons before the footer.
10. **Big figures.** Fast facts as big light blue numbers on white; case study results as bold black numbers with a bold caption.
11. **The assistant.** A round blue-to-purple button fixed bottom right that opens three suggested questions as chips.

## Components

- **Masthead:** sticky, 48px, hairline below. Under 1056px the menu moves into a full-width panel (`<dialog class="sheet">`) opened by a menu button before the brand: one 48px row per item in 16px text with a rule under each, a chevron on rows that open a sub-panel (with a Back row at its top), the close button outlined in blue where the menu button was. The mega menu is hidden there.
- **Section bar:** 56px, under the masthead on offering, pricing, industry, field notes, article and careers views. The action at the right hides under 672px; the links scroll sideways.
- **Promo strip:** dark grey, centred: a bold light blue lead-in, one sentence and an arrow (`.promo`).
- **Home hero:** three columns: the blue H1 with the lead and two buttons at the bottom, a large flat illustration, and a "Latest news" link list. Four short cards with square pictures follow.
- **Light page hero (`.lh`):** breadcrumb and H1 at the top left, the lead and buttons at the bottom left, a product picture or illustration filling the right half.
- **Feature:** a dark geometric panel with a grey card overlapping its bottom-right corner, next to a blue link list ("More client results").
- **Link lists (`.ll`):** blue text, a rule between rows, an arrow at the end. Hairline lists (`.rl`) are black text with a small grey label.
- **Accordions:** native `<details>` rows with rules and a turning chevron. Feature accordions (`.acc.big`) use 20px titles next to a sticky picture; one opens at a time.
- **Contained tabs (`.ctabs`):** grey boxed tabs; the selected one turns white with a 2px blue line on top. Used for years in the origin story and clients in industry outcomes. Arrow keys move between them.
- **Plans:** four outlined columns. Name, "Starting at", the bold price and its unit, a small blue button, then a rule, a description and a list with purple check marks. The featured plan has a purple flag above it, a pale purple fill and a lavender outline. A pale purple "Compare every plan" bar opens a table.
- **Catalog:** see the signature list. Filter groups start closed on narrow screens so the results come first.
- **Case study and contact:** a sticky table of contents on the left where the section in view gets a 3px blue bar; sections separated by rules, each opening with a big light H2. On narrow screens the contents become a sticky row of links.
- **Article:** three columns: a boxed contents list, the text with "By <name>" in blue, and a rail of promo cards (solid blue, or pale purple with a lavender outline).
- **Forms:** labels 12px above; fields are grey with a bottom rule and no radius; focus and errors are a 2px inset outline; errors sit in a reserved line so nothing moves; a success notice with a green left edge replaces the form.
- **Stay connected:** a 32px heading and the newsletter field above the footer. Home and about show the heading over a photo card instead, with "Field notes newsletter subscription" as a large blue link on the right.
- **Footer:** near-black: a large brand on the left, two by two link groups, a region and language select on the right, then a rule and the legal links. Under 1056px the groups become an accordion of 48px rows with chevrons.

## Do and don't

- Do let white space, outlined cards, rules and grey bands carry the structure. Don't add card shadows or glows; gradients belong only inside illustrations and on the assistant button.
- Do keep blue for actions and links, and purple for the few things that must stand out. Don't use other hues outside pictures and form states.
- Do keep big headlines light. Don't bold, uppercase or track a headline; kickers are the only uppercase text.
- Do pin arrows to the right edge of buttons, cards and rows. Don't centre button labels or make buttons into pills.
- Do use documentary photographs and flat illustrations as the pictures, with the geometric art as an accent. Don't use stock photos as decoration, emoji or icon fonts.

## Voice

Plain, specific and calm, like an engineer explaining a plan: short sentences, concrete nouns, numbers with units, and the reader's own vocabulary ("lines", "shifts", "stops"). Claims are measured and qualified ("typical", "usually"). No exclamation marks, no superlatives, no hype words ("revolutionary", "seamless", "cutting-edge"), no em dashes.
