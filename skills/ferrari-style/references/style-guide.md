# Style guide

The look in one sentence: charcoal chrome around black and white sections that take turns, full-bleed photographs with small extended capitals centred low on them, square outline buttons and circled-arrow links, heavy extended numerals, and one red kept for committing actions, index lines and the meta line on every story.

## Tokens

All values live as CSS custom properties in `assets/template.html`, and as data in `tokens.json`. Change them there, never inline.

| Token | Black (default) | White | Use |
|---|---|---|---|
| `--bg` | pure black | pure white | the page |
| `--surface` | charcoal | pale grey | the header, the menu, the footer, bands that change the subject (numbers, results, closing calls) |
| `--surface-2` | lighter charcoal | pale cool grey | the newsletter band; on white blocks, the tint of a model page and the test-drive form |
| `--charcoal` | warm charcoal | (dark only) | behind the range, where the cars sit like cut-outs |
| `--text` / `--text-muted` | white / grey | near-black / mid grey | headings and body / kickers, captions, labels |
| `--border` | dark grey | pale grey | every hairline: rows, events, filters, fields, the range rows |
| `--line` | white | near-black | the pressed chip, a focused field, the chosen swatch |
| `--accent` / `--accent-text` | red / white | the same | solid buttons that commit (subscribe, request a drive, buy), the hovered arrow ring, the index line, the quote rule |
| `--accent-ink` | a lighter red | the same red | red as text: the index line, meta lines, spec group labels, our rows in a results table |
| `--model-ink` | set per model | the same | the big statement, the numbers and the headings on a model page, taken from the car's paint |
| `--error` | soft red | red | field errors only |
| `--photo` | near-black | near-black | behind pictures while they load |

### Two kinds of block

The page has a theme (black by default, white after the toggle), and some blocks keep their own colours in both themes:

- `.ink` stays dark: the header, the menu, the newsletter, the footer, the range line-up (`.ink.charcoal`), the colour picker on a model page, the model bar and the range group bar.
- `.paper` stays white: the news feature on home, the news list, the article and its related stories, the dealers and the form (`.paper.tint`), the owners page, legal pages, the light parts of heritage and the model page (`.paper.tint`).

So a visitor always sees black and white sections alternate, with the chrome dark around them. Photographs, tiles and heroes carry white words in both themes.

## Typography

- One family, Archivo, with a width axis. Headings, the wordmark, numbers, labels and buttons run at 125% width; reading text runs at 112% width, so the whole site reads wide.
- Headings are uppercase, weight 700, letter-spacing 0, line-height about 1.1, and kept small: hero lines `--fs-display` up to 40px, H1 up to 36px, H2 up to 28px, H3 18px. The width does the work, not the size.
- One large level, `.statement` (800, up to 64px), is used on a model page for the car's headline, coloured with `--model-ink`, and for the 404.
- Numbers are heavy: spec values, years and dates at 800, 125% width, tabular figures, up to 80px, with a small uppercase unit beside them and a tracked label underneath.
- Labels (`.label`, nav links, buttons, chips, meta lines, table heads, `.go` links) are 12px (11px in the header), 500, 125% width, uppercase, letter-spacing 0.08em.
- Kickers above a title (`.kicker`: "New · Vertice", "Season 2027", "Mid-engined berlinetta") are 13px, 500, sentence case.
- Page titles of reading pages may be sentence case (`.title`): "News", "Newsletter".
- Body copy is 15px, 400, line-height 1.6, letter-spacing 0.01em. Ledes are 16 to 18px in the muted colour.
- The wordmark is live text: 800, extended, uppercase, letter-spacing 0.28em.

## Spacing, layout and radius

- Page width 1320px with a fluid gutter (20 to 56px). Sections take 64 to 128px of vertical padding (`--sec`).
- Photographs go edge to edge whenever they carry words: the hero, page heroes, photo bands, the two-by-two tiles, the two red car panels. Elsewhere they sit in the grid at 16:9 or 4:3.
- Heroes centre their words low: kicker, title, then buttons, dots or nothing more. Page heroes fill the first screen like the home hero, with only a kicker, a title and a double chevron; the first section starts below the fold. Photo bands put a heading on the left.
- Reading pages centre a narrow column (720 to 800px) under a left back link.
- On white, a section opens with the index line at the top left and a centred H2 under it.
- Radius is 0 for everything except the circled arrows, the ring buttons, the paint swatches and the map pins.

## Surfaces and depth

- No shadows, no glass, no rounded cards. Depth comes from the photographs and from black, charcoal and white blocks taking turns.
- The only gradients: a dark scrim at the bottom (or left) of a picture that carries words, the dark fade behind the section bar, and the red gradient of the car panels.
- Hairlines (1px `--border`) divide rows, events, showrooms, filters and the range.

## Signature elements

These make the style recognizable. Home uses most of them; every other view keeps at least four.

1. **Small extended capitals.** Titles in a wide grotesque, uppercase, at 28 to 40px, centred low on photographs.
2. **Dark chrome, alternating blocks.** A thin charcoal header and a charcoal footer on every page; black and white sections take turns between them.
3. **Square outline buttons and circled arrows.** Buttons are 56px tall, at least 250px wide, square, with a 1px border at 40% that fills on hover; links that go somewhere are tracked capitals with a 36px ring, the ring after the label (or before it in stacked lists and back links), which fills red on hover.
4. **The red, rationed by job.** Solid red only for actions that commit (subscribe, request, buy); red text only for index lines, meta lines and spec labels. Navigation never turns red.
5. **Meta lines and index lines.** Every story carries `14 Oct 2026 —— Racing` in red; every section opens with a red number, a rule and its name.
6. **Heavy numbers.** Power, time, speed and weight, wins and years set heavy and large, centred, with a tracked label under each.
7. **Photographs.** One strong light and true colours: cars in a dark studio and cars outdoors in daylight, close-ups, night racing. Pictures are the only decoration.

## Components

- **Header:** a charcoal bar, 44px. The wordmark on the left, five 11px tracked links right after it, the theme toggle and a "Test drive" text link on the right. The current link gets a short white underline. Whenever the links do not fit (`fitNav()` adds `.compact`), the bar shows "Menu" on the left, the wordmark centred and the toggle on the right.
- **Menu:** `#menu`, a full-screen charcoal `<dialog>`: a rail with the mark and a ring close button, the sections in wide sentence case with chevrons (grey, white when current; 24px on phones), a second column with the cars, and a black featured panel with a car, an outline button and two text links split by a hairline. On phones only the rail and the sections show.
- **Section bar:** `.subbar` over the top of a photo hero: a menu icon, the section's name in tracked capitals, two text links and one circled link on the right.
- **Hero and page hero:** one photograph filling the first screen, a scrim, the kicker and the title centred low; home adds two outline buttons, page heroes a double chevron (`.cue`) and nothing else.
- **Highlights:** a second full-screen hero on home, filled from `SLIDES`, with one outline button and dots; it never moves on its own.
- **News feature:** a white band on home with the story on the left, its picture on the right, ring buttons to step through, dots and an "All stories" link. It never moves on its own.
- **Card:** a picture, a meta line or a kicker, an extended H3 and one muted line. The picture brightens and scales to 1.03 on hover.
- **Range row:** on warm charcoal, the car faded into the background like a cut-out, the name, a paragraph, three mini specs and a stack of circled links; rows swap sides and are split by hairlines. On phones a bar fixed to the bottom jumps between the groups and marks the one in view.
- **Model page:** a full-bleed hero with the name; a pale page with small fact lists, a statement in the car's colour, heavy numbers; a photo band; two picture collages; the colour picker on black with round swatches and a white solid button; the specification table; a closing band; and the model bar: the name, two links and a share ring, sticky under the header on desktop and fixed to the bottom on phones.
- **Tiles:** two by two, edge to edge, each a whole link: picture, scrim, sentence-case kicker, H2 and a circled arrow; on phones the words sit on the left.
- **Car panels:** `.duo`, two red panels side by side with a huge dark number behind the name.
- **Countdown:** `.clock`, a skewed box in the text colour with heavy numbers, worked out once on load.
- **Filters:** square chips with a 1px border, the pressed one filled; a live count; an empty message with a reset link.
- **Events:** a hairline list: the day in heavy numerals with the month under it, the round and title, a status box (red outline when tickets are on sale) and a circled link.
- **Locator:** the showroom list beside a dotted map with red pins; the region chips filter both.
- **Forms:** square fields on a pale tint (white fields), tracked labels above, errors floating under the field (space is reserved, so the submit never moves), one red submit, and a success panel that repeats the choices.
- **Article:** a back link with a left ring, the meta line, the title, a wide picture, a narrow column with a red-ruled quote, a facts list and square tag links.
- **Footer:** charcoal, four centred columns, a row of follow links each ending in a plus, the wordmark and one line, an accessibility toggle for calmer motion, the legal links and a language menu; on phones the columns fold into plus rows.

## Do and don't

- Do let a photograph fill the screen and keep the words small and low. Don't set hero titles at poster size.
- Do alternate black and white sections and keep the header and footer dark. Don't turn the whole site black, or the chrome white.
- Do keep solid red for committing actions; each package or showroom may carry its own. Don't colour headings, backgrounds, icons or navigation red.
- Do set numbers heavy and large. Don't hide the specification in a paragraph.
- Do keep corners square. Don't add pill buttons, rounded cards or shadows.
- Do use one strong light per photograph. Don't use flat, busy or filtered pictures.
- Don't use emoji, icon fonts, gradients on surfaces, auto-advancing carousels, parallax or video backgrounds.

## Voice

Short, certain and technical, like an engineer who loves the thing. Name the part and what it does (a carbon tub, a manual gearbox with an open gate), give the number, stop. Headlines are three to seven words. No superlatives, no exclamation marks, no "unleash", "ultimate", "luxury" or "experience the". Placeholders stay visibly placeholders: zeros in the numbers, "Placeholder:" in the text.
