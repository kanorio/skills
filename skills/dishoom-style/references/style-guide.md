# Style guide: Dishoom style

The look in one sentence: cream paper and charcoal ink, widely tracked serif titles, story pictures in double-rule frames with small direction captions, big photographs of the rooms with their names in huge spaced capitals, and a staggered layout that tells a story before it sells a table.

## Tokens

All values live as CSS custom properties on `:root` in `assets/template.html`, and as data in `tokens.json`. Change them there, never inline.

| Token | Day (default) | Evening | Use |
|---|---|---|---|
| `--bg` | cream paper | warm near-black | page background, the footer |
| `--surface` / `--surface-2` | fresh paper / sand | two lifted browns | forms, letters, feast cards / the location sub-navigation and the locations field |
| `--text` / `--text-muted` | cool charcoal / grey | cream / soft cream | body copy / ledes, notes, metadata |
| `--rule` | charcoal | cream | frames, double rules, outline buttons, rails |
| `--border` | pale sand | dark brown | hairlines between rows, menu columns, accordion lines |
| `--accent` / `--accent-text` | slate blue / cream | pale slate / near-black | dish names, the solid button's hover |
| `--chilli` | brick red | coral | diamond chains, tags, error text |
| `--brick` | deep brick (both themes) | | the recipe head panel |
| `--navy` | deep navy | darker navy | one deep field on a page (the journal archive) |
| `--house` | soft pink | dusk pink | one location's own colour: rails, the story flag, shop tags |
| `--leaf`, `--saffron` | green, saffron | lighter versions | tags, the focus ring on dark fields |
| `--ink`, `--ink-text`, `--ink-muted` | near-black | deeper black | the home band and the scrims over photographs, in both themes |

Inside `.ink` and `.navy` fields the tokens are re-mapped (`--bg` becomes the field, `--text` and `--rule` become cream), so frames, buttons and captions work there without extra classes. Color is quiet: almost everything is charcoal on cream. Slate blue is for dish names, brick for chains and tags. A page may add one coloured field: a navy band, a brick recipe head, the sand locations field, or the location's own colour in its rails.

## Typography

- Two families. **Brygada 1918** (a period serif, 400 to 700 with italics) sets everything you read: headings, body, quotes, captions, prices, footer links. **Cabin** (a humanist sans) sets small tracked capitals (navigation, eyebrows, buttons, dish names, tags, form labels), the location story and the location name on its photograph.
- Every heading is weight 400. Nothing is bold and tight.
- Photograph heads (`.head-title`): uppercase serif, up to 80px, letter-spacing 0.2em, at the bottom left of a full-bleed picture under a tracked kicker.
- Hero quote: up to 32px, letter-spacing 0.1em, line-height 1.42, sentence case inside curly quotes. One per page at most.
- Section titles (`.caps`): uppercase serif, up to 30px, letter-spacing 0.2em. They sit centered under a kicker and a diamond row. Caption-plate titles are the same at 21px.
- Page H1 (`.h1`): sentence case, up to 42px, letter-spacing 0.02em. H2 (`.h2`): sentence case, up to 30px.
- Kickers (`.kicker`): upright serif, 20px, letter-spacing 0.12em, above titles and on photographs.
- Ledes (`.lede`): up to 32px, tracked 0.1em and muted, split into two lines with the second indented, like a sentence read aloud with a pause.
- Body: 19px, line-height 1.5; leads 21px. Story paragraphs are justified with hyphenation (`.prose`); short notes and availability lines are italic (`.note`).
- Labels and eyebrows: Cabin 700, 12 to 15px, uppercase, letter-spacing 0.15 to 0.2em. Dish names: Cabin 700, 15px, letter-spacing 0.16em, in slate blue, with the price on the same line.
- The location name on its photograph (`.deco`): **Poiret One**, a thin monoline face with deco proportions, uppercase and tracked 0.08em, with the place name tracked 0.24em under it. It appears nowhere else.

## Spacing, layout and radius

- Page width 1320px with a fluid gutter (20 to 56px); articles and legal text sit in a 720px column.
- Sections are generous: 56 to 112px of vertical padding. Separate them with whitespace, a diamond row or a ruled bar, never with boxed dividers (the location page's ruled boxes are the one exception).
- The layout staggers: text and pictures start at different heights, pictures sit in uneven columns (`.stagger`, `.photos .low`), and the second line of a lede is indented.
- Three page heads, chosen by page kind: the **black home band**; a **photograph head** (`.photo-head`) for journal, story, gatherings, delivery and careers; a **split head** (`.head-split`) for menus, locations, FAQ and contact, with the text between two thin double rules and an unframed picture beside it. Flows (booking, gift cards) put the form on a cream card over a darkened photograph (`.over-photo`).
- Menus run in two columns with a hairline rule between them (`.menu-cols`); a dish never breaks across columns.
- Radius is 0 everywhere, except the pill booking button in the header, the round accordion buttons and 4px on the home hero picture.

## Surfaces and depth

- The page is flat cream paper. Depth comes from rules, not shadows: frames, inner rules on buttons and plates, double borders on forms and letters (`border: 5px double`).
- Dark fields: the black home band, the darkened locations band, the photograph heads and the photograph sign-off before the footer. They stay dark in the evening theme. The footer itself is paper.
- No gradients except the legibility scrims over photographs. No glass, blur or drop shadows.

## Signature elements

These make the style recognizable. The home page uses most of them; every other page keeps at least three.

1. **Double-rule frames.** Story and feature pictures sit in `.frame`: a 3px rule, a paper gap and a hairline. Feature pictures use `.frame.dbl`. Grids of goods, journal cards, location cards, product pictures and photograph heads are unframed.
2. **Direction captions.** Framed pictures are labelled "Above:", "Right:" or "Left:" in bold serif capitals, then one plain sentence. "Right:" and "Left:" captions run vertically beside the frame (`.side`).
3. **Tracked serif.** Photograph heads and section titles in widely spaced capitals; the hero quote and ledes tracked in sentence case.
4. **The black home band.** A small darkened picture centered on near-black, the quote over it, a tiny tracked link in the corner, and the locations band straight after it.
5. **Location rails.** On a location page, a striped rail (charcoal, the location's colour, charcoal) with half-discs beside the story, boxes ruled in the location's colour (`.deco-box`), short striped links with a diamond node between them (`.deco-link`), and one or two single-line drawings of the location's objects in the same colour above box titles (`.house-art`: a kettle, a tiffin carrier). Draw your own objects; keep them to one stroke weight.
6. **Printer's ornaments.** A row of eleven small diamonds above section titles (`.diamonds`), a chain of outlined brick diamonds above and below a signature dish (`.chain`), an asterisk between two rules under feature titles (`.flourish`), a heavy quote mark before pull quotes (`.pull`), and a short double rule above eyebrows (`.ruled`).
7. **Inner rules.** Square buttons, caption plates, date plates, the shop plate and feast cards carry a second thin rule inside their border, drawn with inset box-shadows.
8. **The sign-off.** A full-bleed photograph with one line in serif small capitals, then the cream footer with big serif links.

## Components

- **Header:** paper with a hairline on paper pages; transparent with cream type over dark photographs (views with `data-head="over"`), turning to paper once the page scrolls. "Explore" with a short divider opens the full-screen sheet, then four tracked links, the wordmark centered, the theme toggle, search, account and basket icons and the **pill** "Book a table". On phones search and account step aside. Links never wrap: below 1180px, or whenever they do not fit (the script adds `.compact`), only the menu button stays.
- **Buttons:** `.btn` is a square 2px outline with an inner rule that fills with ink on hover; `.btn.solid` is ink with a cream inner rule and turns slate on hover; `.btn.pill` is only for the header booking link. Arrow links (`.arrow`) are tracked capitals with a long feathered arrow that slides 6px.
- **Day card:** an unframed picture with a caption plate across its bottom: cream, ruled twice, a tracked title and an italic line. The whole card is the link.
- **Locations band:** a darkened street picture, a tracked sentence and an arrow link on the left, location names in large serif on the right, grouped under town eyebrows.
- **Carousel:** a row of square pictures with a tracked kind and a serif title, four and a half cards wide so the last is cut in half, between two square buttons carrying the long feathered arrow. Phones swipe instead.
- **Menu:** split head, sticky tab bar with tracked tabs (underlined when selected) and dietary chips, which on phones open from a "Filter by diet" button fixed to the bottom; each panel has a title, an italic note, and courses in two columns. A signature dish is centered inside a diamond chain.
- **Location list:** a toolbar with the town chips between hairlines, then wide cream cards on the sand field: a tag, the name in serif, one sentence, address and hours rows with small icons and hairlines, a "View" and a solid "Book" button, and an unframed picture on the right.
- **Location page:** a full-bleed photograph with the tall location name, a sand sub-navigation with dot separators (fixed to the bottom on phones), the story in sans aligned right beside the rail and a framed picture, ruled boxes in the location's colour for welcome, specials and the visit (hours with dotted leaders, getting there, an SVG map), a booking letter and questions.
- **Forms:** labels in tracked capitals above square 50px fields; time slots and amounts are square chips; errors float under the field in red capitals; the success panel replaces the form and repeats what was asked for.
- **Shop:** a photograph with a ruled cream plate (eyebrow, caps title, one line, a button), a shelf of categories in serif with brick diamonds between them, a ruled filter bar, a four-column grid of unframed goods with a tag, name and price, and three caption-plate cards.
- **Product:** the picture fills the left half; on the right a breadcrumb, name and price, a tag, a paragraph, ruled accordion rows with round chevrons, a quantity stepper and a solid "Add to basket" (fixed to the bottom on phones).
- **Ruled filter bar** (`.rulebar`): tracked capitals spread between two rules with a diamond at each end; the chosen one is underlined.
- **Accordions:** the question, a hairline running to a round chevron button. FAQ questions are serif; product rows are tracked sans.
- **Article:** a recipe head with the picture on the left and the brick panel on the right (tag, H1, kicker, a ruled row of facts), then justified prose with a drop cap, uppercase tracked H2s, a pull quote with the heavy mark, framed figures and a recipe card with a double border.
- **Footer:** the photograph sign-off, then paper: tracked eyebrows, big serif links in two columns, smaller lists, a follow row and the legal line.

## Do and don't

- Do frame story and feature pictures and caption them. Don't frame goods, cards, product pictures or photograph heads, and don't round any picture except the home hero's 4px.
- Do track headings out. Don't set headings bold, condensed or tight.
- Do keep the color to charcoal, cream, slate dish names and brick chains, plus one coloured field per page. Don't paint whole pages in brand color or add gradients.
- Do stagger pictures and text. Don't line every block up into an even grid, except the shop and the journal list.
- Do use the diamonds, the chain, the flourish and the rails sparingly: one ornament per section. Don't invent new ornaments or use emoji.
- Don't use pill buttons anywhere but the header booking link, and no drop shadows, glass, icon fonts or stock photos of people toasting.

## Voice

Warm, specific and a little wry, like a host who knows the history of the room. Describe food by what it is and how it is made ("charred over coals", "cut into fingers for dipping"), give real times ("from half past seven"), and tell small true stories. Short sentences, no exclamation marks, no hype ("authentic", "world-class", "elevated", "experience"), no lorem ipsum.
