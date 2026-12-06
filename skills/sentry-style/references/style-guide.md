# Style guide

A developer-tool site that talks like a friend on the night shift: a grainy violet night canvas with faint sparkles, chunky display headlines whose second line turns hot pink, small uppercase controls, lime-framed panels with tiny product screens inside, flat shape-built mascots, and crisp white paper bands for the reading and comparing parts. Copy is dry, specific and a little funny.

## Tokens

| Token | Night (default) | Day | Use |
|---|---|---|---|
| `--vi` | deep violet `oklch(22.8% 0.055 296)` | pale lilac | the canvas behind the header, heroes, feature bands, quotes, CTA and most footers |
| `--vi-2`, `--vi-3` | raised violet, violet line | white, lilac line | entry cards, rules, pager borders |
| `--tx`, `--tx-2` | white, lavender grey | violet ink, muted violet | text on the canvas |
| `--pk` | hot pink | deeper pink | second headline lines, the tilted hero word, eyebrows, quote marks, footer column titles, the ring |
| `--lm` | lime | deeper lime | the frame of product panels, text inside screens |
| `--lv`, `--lv-2` | lavender, deep lavender | same | the announcement pill, feature cards, dropdown hover, newsletter card |
| `--plum` | plum | same | solid and outline buttons on white paper |
| `--pa`, `--pa-2`, `--pa-hd` | white, faint lilac, violet heading | same | paper bands, plan cards, form cards, table header |
| `--screen` | near-black violet | same | every product screen, terminal and code block, in both themes |

The night theme is the default and does not follow the system setting; day is one click away on `#theme-toggle` and is remembered. Screens, terminals, lime panels and the newsletter card keep their night colours in both themes.

## Typography

- **Display** (Bricolage Grotesque 800, 700 for section titles): the home headline (88px at 1440, line-height 1.1), big section titles (60px), careers and about heroes, the one- or two-word closing CTA, the "Office Hours." promo. Never for body copy or inner-page H1s.
- **Body** (M PLUS Rounded 1c): inner-page H1 40px/700, paper H2 32px/700, H3 24px/500, body 16px/1.6, leads 24–30px/500, small 14px. Long articles use 16px/1.75 in violet ink.
- **Controls**: nav, buttons, chips, eyebrows and footer links are 12–14px, 700, uppercase, letter-spacing 0.015–0.06em.
- **Mono** (Fira Code): terminals, code blocks, screen rows, the commands in the install picker.
- Two-line titles: first line in the text colour, second line in pink on its own line (`<em>` inside the heading, set to block, not italic). Use it for section titles on the canvas, not on white paper.

## Spacing, layout and radius

- Container 1152px; text columns 720px; sections 64–112px apart vertically; card gaps 16–40px.
- Header 72px, sticky, same violet as the canvas.
- Radii are small: 8px controls, 12px panels and screens, 4–6px white cards, plan cards and FAQ rows. Pills are rare (the video play button, switches).
- Home is all canvas. Inner pages alternate: a violet hero band, white paper for detail, tabs, tables and articles, violet again for features, FAQ, CTA. Product, pricing, docs, contact and about end on a white footer; home, blog, careers, events and stories end on a violet footer.

## Surfaces and depth

- The canvas carries two repeating layers: a fine grain and a sparse field of plus and cross sparkles. Never a flat colour, never a photo.
- Product panels: a 2px lime border, translucent violet fill, a faint lime outer glow and a lavender inner glow; inside, a tiny screen (terminal, toggles, a short list).
- Screens: `--screen` fill, 2px violet border, mono rows; a pink ring (6px border, round) circles the detail that matters.
- White cards on violet have no border and a soft shadow; on day theme they gain a 1px lilac outline.
- The closing CTA has a pink-to-lavender radial glow rising from its bottom edge.

## Signature elements

1. **Pink second line.** Every big title on the canvas splits into a white statement and a pink answer.
2. **The tilted word.** One pink word in the home headline is rotated about -5 degrees and dropped below the baseline.
3. **Lime-framed panels** holding a product screen that is larger than the frame and cropped by its right and bottom edges (mono text about 20px), with an H3 and a short paragraph with underlined links below. One or two frames run a pink-to-lime gradient instead of solid lime.
4. **Clue rows.** A list of statements with 3px left bars beside a screen; the active bar is a lime-to-pink gradient and moves the pink ring on the screen.
5. **Squiggles.** A tight pink wave (10px period, about 730px wide, tilted -2 degrees) divides the white feature rows; a white wave (dark on paper) sits above the footer's bottom row.
6. **Shape-built mascots** (see images.md) in the hero, beside the install terminal, beside the newsletter and on the 404.
7. **The hype switch.** A small translucent card at the top right of the home hero with a switch that swaps the marked copy for blunt plain sentences.
8. **Dry-brush strokes.** A pink zigzag and a looping coil, ragged at the edges and streaky inside, spill out on both sides of the plan cards; lavender scrubs hug two corners of the product hero screen.

## Components

- **Header:** wordmark, PLATFORM dropdown (white panel, three columns, uppercase lavender links, pink NEW badges, the last column tinted), plain links, theme toggle, GET DEMO (gradient outline pink to orange), GET STARTED (white solid). Below 1180px the links fold into a white MENU button that opens a full-screen violet menu with large uppercase rows, chevrons and two big buttons at the bottom.
- **Buttons:** 40px high (44px on phones), 8px radius, 14px uppercase bold. White solid is primary on the canvas; gradient outline is secondary; on paper use plum solid and plum outline. Small outline buttons (32px) sit under feature text.
- **Announcement pill:** lavender, 8px radius, bold 14px, trailing arrow; one per page at most.
- **Feature cards:** lavender fill, white text, 8px radius, icon plus bold title plus two lines. Use-case cards are the same with only an icon and a title.
- **Plan cards:** white, centred name, one line, large price, "Plan, plus:" label, check list, button pinned to the bottom; the recommended plan gets a pink ring.
- **Comparison table:** violet heading row, uppercase group rows on faint lilac, lavender row labels, centred values and checks.
- **Filters:** outlined uppercase chips (the pressed one fills pink), checkbox groups in a left sidebar, lavender selects, a live count and an empty state with a reset link.
- **Lists:** blog cards (16:9 illustration, pink eyebrow, bold title, muted excerpt, avatar line, KEEP READING); job rows (title, location in small caps, chevron, divider); event table rows; changelog entry cards with a month index.
- **FAQ:** white rows on violet, 4px radius, the open row tinted pink-lavender, chevron turns.
- **Forms:** white card, 13px bold labels, 44px fields, errors in red under the field without moving the button, a success state that replaces the form.
- **Footer:** four columns with pink titles and uppercase bold links, the wave, then legal links, the wordmark and social icons in one row, and a centred copyright line.

## Do and don't

- Do keep the canvas violet and grainy on heroes, features, quotes and the CTA, and switch to white paper for reading and comparing.
- Do keep every control uppercase and small; let only the display headlines be big.
- Do keep the humour in the copy, never in the layout: grids stay tidy.
- Do use outline buttons; they are half of the button system here.
- Don't lead with stock photography; use mascots and drawn product screens. Real photos (speakers, the team, a video still) belong small, inside cards or story thumbnails.
- Don't round cards more than 12px or add heavy drop shadows on the canvas.
- Don't put the pink second line on white paper titles; paper titles are one colour.
- Don't copy any real product's screens; draw simple, generic rows and bars.

## Voice

Short, dry and specific, as an engineer who has been paged at 2 a.m. would write it: "Install over lunch. Forget it by dinner." Lead with the outcome in numbers and time ("ends in ten minutes, not two hours"), name the pain plainly, and keep jokes to one per section. Buttons say exactly what happens: START FREE, BOOK A DEMO, KEEP READING.
