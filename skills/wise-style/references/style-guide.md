# Style guide: Wise style

The look in one sentence: a full-bleed lime field, an all-caps headline so heavy it reads like a poster, big rounded cards in lime, aqua, ink and plum that hold the product's own numbers, full-bleed forest-green bands, and fat pills that are forest on lime and lime everywhere else.

## Tokens

All values live as CSS custom properties on `:root` (light, the default), repeated for dark under `@media (prefers-color-scheme: dark)` and `:root[data-theme="dark"]` in `assets/template.html`, and as data in `tokens.json`.

| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--bg` / `--bg-soft` | white / pale sage | deep forest / one step lighter | page / soft cards, the footer, tables |
| `--surface` / `--surface-2` | white / warm pale gray | forest steps | widgets, form cards / chips, input fills, bar rows |
| `--text` / `--text-muted` | near-black with a green cast / gray-green | pale mint / soft mint | body / descriptions, captions |
| `--border` / `--border-strong` | pale hairline / stronger | forest steps | rules, row dividers / input borders |
| `--accent` / `--accent-hover` / `--accent-text` | lime / paler lime / forest | lime / paler lime / forest | the primary pill, selected chips, switches; `.band-lime` and `.t-lime` re-point it to forest |
| `--soft-accent` / `--soft-accent-text` | forest / lime | lime / forest | the brand mark and the pill on pale-lime tops |
| `--focus` | forest | lime | focus rings, input focus, checkboxes |
| `--top` / `--top-text` | lime / forest | forest / lime | the lime field at the top of home, pricing and 404 |
| `--top-soft` / `--top-soft-text` | pale lime / forest | soft forest / pale mint | the field at the top of inner pages |
| `--band` | forest | deeper forest | full-bleed forest bands (`.band-forest`), the forest header (`data-top="forest"`) |
| `--lime`, `--aqua`, `--peach`, `--ink`, `--plum`, `--forest` | the card palette | the same (aqua and ink adjust) | colored cards, icon badges, avatars, guide covers |

Lime and forest always travel together: lime surfaces carry forest text and forest buttons, while white, grey and forest surfaces carry lime buttons with forest labels, and forest bands set their headlines in lime. `.band-lime` and `.t-lime` re-point `--accent` to forest, so the primary pill flips by itself. Aqua and peach carry dark forest text; ink carries pale text with a lime heading; plum carries pale text with a peach heading.

## Typography

- **Barlow Semi Condensed 900** for the display, H1 and H2, always uppercase through CSS (`text-transform`), line-height 0.86 to 0.9, letter-spacing about zero, `text-wrap: balance`. The same face sets every large figure (`.num`): prices, totals, counts, the 404 and the guide covers. Cents and units sit beside the figure at 42 percent size (`<small>`).
- **Golos Text** for everything readable: body 18px with line-height 1.5, leads 18 to 21px at weight 500, H3 22 to 28px at weight 600 with -0.022em tracking, buttons and labels at 600.
- Uppercase belongs only to the display face. Never set body copy, buttons or labels in capitals, and never track the display face wide.
- One display headline at the top of a view, usually three to four short lines, centered; on phones it grows to fill the width in about five lines. Write it as a plain claim with a rhythm ("Your books done, your tax filed, your fee fixed"), not a slogan with punctuation tricks. Section titles below it may also use the display face at H2 size (about 58px), centered or left.
- The second voice is sentence case at weight 600: `.h-feature` (32 to 46px, -0.03em, line-height 1.07) titles every feature row, story row and the forest trust band; `.h-plain` (28 to 36px) introduces small proof rows; `.h-title` (30 to 38px) is the H1 of articles and the help page, which never use the display face.

## Spacing, layout and radius

- Frame 1252px with a 16 to 32px gutter; the trio of hero cards widens to 1400px.
- Sections are 64 to 120px apart (`--space`). White sections alternate with full-bleed grey (`.sec-soft`) and full-bleed forest (`.band-forest`) bands; a home page has at least one forest band.
- About pages open on a centered lime head and a wide media panel lifted into the field (`.lift`); product pages that sell on a price open on a forest head (`.top-forest`) with lime capitals, three ticks and two pills beside the white calculator card. Both continue into alternating feature rows (`.feature`, `.feature.flip`): media on one side, a sentence-case heading, a muted paragraph, a lime pill and an underlined link on the other.
- Lists of articles open under a slim forest bar with the filters; each category gets a left-aligned display H2 with a chevron and a grid of cards.
- The hero is a full-bleed lime field with a centered headline, a lead and two pills; the first row of cards rises out of the field so the lime ends behind them.
- Radius: 999px pills for every button, chip and bar row; 18px inputs; 24px widgets; 32px cards, media panels and covers; 40px full-width blocks; circles for icon badges and avatars.

## Surfaces and depth

- Color does the layering, not shadows. Cards are flat fills; only white widgets inside them (`.mock`), form cards and featured plans carry a soft forest-tinted shadow.
- In dark, widgets get a hairline ring (`--mock-ring`) so a dark widget still separates from a dark card.
- Never more than two levels: a colored card holding one white widget.

## Signature elements

Keep at least four on the home page.

1. **The lime field with a poster headline.** Full-bleed lime, three or four lines of ultra-heavy capitals in forest, a lead in forest, a forest pill and a tinted pill. In dark the field turns forest and the headline turns lime.
2. **The colored card trio.** Three big rounded cards in different colors, rising out of the field: each has a sentence-case title, one sentence, an underlined link and a white widget showing the product's real numbers in the heavy face.
3. **The quote calculator.** A white widget with pill chips, a stepper and a switch; the total updates in huge heavy numerals with small cents. The figures are computed from a `RATES` object, never typed by hand.
4. **Pill bar rows.** Full-round rows that shorten one after another, each with a circular icon, a two-line label and a heavy figure; the top row is lime. Here they show where the fee goes and follow the calculator.
5. **Circular icon badges.** Lime, aqua or peach circles with a single-weight line icon, at 32, 48 and 96px; the 96px aqua ones carry the proof row; on forest they become outline circles (`.ic.ring`).
6. **Two-way pills.** Every action is a pill: forest with lime text on a lime field, lime with forest text on white, grey and forest; the second action is a 10 percent tint or a 1.5px outline pill.
7. **The forest band.** A full-bleed deep-forest section with a lime sentence-case heading, a muted lead, a lime pill, one glossy object illustration and three outline-badge facts under a hairline.
8. **Feature rows with media panels.** Big rounded panels (a photo, or a color fill holding a white widget) with a floating white chip at a corner, alternating sides with sentence-case headings.

## Components

- **Header:** sits on the same color as the top of the view (`data-top` on `<html>`: lime, soft, forest or plain); on forest the links and mark turn lime. Brand mark and wordmark, four links with a tinted pill for the current page, the theme toggle, a "Book a call" text link and the primary pill. Under 1000px the links fold into a full-screen sheet with the links in the display face; under 480px the primary pill joins them, leaving the brand, the theme toggle and the menu button. On the sign-up flow (`data-top="flow"`) it keeps only the brand, the theme toggle and a close button, and the footer hides.
- **Buttons:** `.btn-primary` (lime with forest text, forest with lime text inside `.band-lime` and `.t-lime`), `.btn-tint` (10 percent of the current text color), `.btn-outline` (1.5px ring in the current text color, for a quieter second action such as "Contact us"), `.btn-lime` (on ink and plum surfaces). 48px tall, 56px for `.btn-lg`, 40px for `.btn-sm`. They press to 97 percent.
- **Chips:** 42px pills on `--surface-2`; the selected chip takes the accent. Filter chips use `aria-pressed`; the calculator's tier chips are a radio group with `aria-checked`.
- **Widget (`.mock`):** white, 24px radius, a small header row, one heavy figure, one supporting row with a small badge.
- **Service card:** soft sage, a 48px badge, an H3, one muted sentence, "From $45 a month" with the figure in the heavy face, an underlined link.
- **Plan list:** one white 32px card overlapping the bottom of the lime field, a row per plan: name with an optional tag, who it is for, a bold price in the heavy face, a lime round arrow to sign-up; hairlines between rows. Never a grid of plan cards.
- **Fee table:** "Fees at a glance": groups under a bare line icon and a semibold title; rows with the item on the left and the price right-aligned, hairlines between, included items in the link color.
- **Guide card:** no card fill; a 32px-radius colored cover with one or two words in the heavy face, then a category tag, read time, an H3 and one sentence. Rendered from the `GUIDES` array, grouped by category on the guides view.
- **Reviews:** a left-aligned display H2 with a grey back arrow and a lime next arrow; saturated lime and forest cards (avatar on top, the quote at 600, the name in a pill at the bottom) scroll sideways to the page edge.
- **Media panel (`.media`) and floating chip (`.float`):** a 32px color panel holding one white widget, or a photo; the chip is a white pill with a 40px badge, a short label and an optional heavy figure.
- **Topic tiles (`.tiles`, `.tile`):** soft squares with a badge, a bold title and a small line; on help they double as the category filter.
- **Promise and step cards (`.belief`):** white cards on a grey band with a plain number, an H3 and one muted sentence.
- **Rows (`.rows`):** a hairline list where each item is a badge, a bold lead-in and a muted sentence.
- **FAQ:** `<details>` with a plus inside a thin circle that turns into a cross.
- **Forms:** contact sits inside a white card with a soft shadow, sign-up in a plain narrow column; labels above 56px fields; the error line is reserved under every field so nothing shifts; success replaces the form in place.
- **Footer:** soft sage; four link columns first, then a hairline row with the brand on the left and round icon links on the right, then the legal lines in small muted text. No newsletter field.

## Do and don't

- Do let one lime field and one heavy headline carry each view. Don't add gradients, glows, textures or photos behind the headline.
- Do show the service through its own numbers in white widgets, and through candid photos in big rounded frames when the user has them. Don't use generic stock shots of people at laptops; one glossy object illustration per band or block is enough.
- Do keep cards flat and colorful. Don't add borders and heavy shadows to the colored cards.
- Do use pills for every action, filled, tinted or outlined. Don't use square or slightly rounded buttons.
- Do give a long page at least one full-bleed forest band. Don't make the whole page forest unless it is a business or partner landing page.
- Don't set the display face in lowercase or at small sizes, and don't use it for paragraphs.
- Don't use currency symbols as decoration or real bank and card-network logos. Round country or currency badges are fine when the content is about countries or currencies.

## Voice

Plain, direct and a little dry, like a friend who is good with money. Short sentences, second person, no jargon without a plain gloss. Lead with what the visitor gets ("Know your fee before you sign"), state limits honestly ("Sales tax, if you charge it, is on top"), and keep jokes to one per page (the 404). Never promise returns, savings or outcomes the business cannot guarantee.
