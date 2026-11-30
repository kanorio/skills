# Style guide: Roblox style

The look in one sentence: a near-black wall of square project art tilted a few degrees, with thin colored outlines tucked behind the tiles and one dark see-through card in the middle; past the wall, a plain catalog with a compact pale header, bold sans page titles, square tiles in sideways shelves between pale arrow bars, big blue buttons that mean "go", and a wide, chunky display face kept for the few marketing headlines.

## Tokens

All values live as CSS custom properties on `:root` (light, the default unless the visitor's system is dark) and `[data-theme="dark"]` in `assets/template.html`, and as data in `tokens.json`. Change them there, never inline. The same dark set is applied to the wall (`.hero`), the header while it sits on the home wall (`.on-wall .bar`), the header and footer of the log-in page (`.dark-page`) and the gift band (`.gift`), so those stay dark in both themes.

| Token | Light | Dark | Use |
|---|---|---|---|
| `--bg` | white | blue-tinted near-black | the page and the footer |
| `--bar` | the faintest grey | one step up | the header bar, the pale squares behind shop items |
| `--surface` / `--surface-2` | pale greys | two and three steps up | event cards, plan cards, badge rows, tab bars, arrow bars, pill filters and chips / grey buttons, the age box, empty tile backgrounds |
| `--text` / `--muted` | near-black / slate grey | near-white / light grey | titles and body / stats, meta lines, labels, footer links |
| `--border` | light hairline | dark hairline | the stats strip, FAQ boxes, the pack panel, the header edge |
| `--accent` / `--accent-hover` / `--accent-text` | electric blue / deeper blue / white | the same blue, lighter on hover / white | Join, Play, Buy, Save a spot, the first plan, focus rings, ready form buttons on light pages, the active nav underline |
| `--link` | a deeper blue | a lighter blue | blue used as text: links, maker handles, the highlighted words in a statement |
| `--ink` / `--ink-text` | charcoal / white | near-white / near-black | the first pill filter, selected chips and segments, Remind me, Add to basket, tooltips, toasts |
| `--card`, `--card-line`, `--field` | white / grey line / white | near-black / grey line / darker | forms on the page; on the wall they turn into a 92% near-black card with see-through light lines and fills |
| `--wall`, `--on-wall` | near-black / white | the same | the wall section in both themes |
| `--good`, `--bad` | green / red | green / red | the success tile, the item flag, error text and outlines |

The interface is neutral and cool; the project art brings every other color. On light pages there is one blue and it means "go": white text on it is about 4.8:1 in both themes. On the dark wall the go button is white instead: see-through white while the form is incomplete, solid white with dark text once it is ready. Blue text uses `--link`, never `--accent`. Green appears only on success and on the item flag, red only on errors.

## Typography

- **Lexend** for the interface: a wide, round-shouldered sans with a variable weight axis. Body 16px at 400, labels 500, tile titles 15px at 700, section and shelf headings 20px at 700, page titles 32px at 800.
- **Unbounded** for marketing headlines only: a very wide, chunky sans, the stand-in for an extended display cut. The hero headline on the wall, the membership headline, the gift band title, band titles and the about statement. Never page titles, buttons, nav, tiles or paragraphs.
- Page titles (`.page-title`, the project and item titles, log in) and shelf headings: Lexend 800 (headings 700), 24 to 32px, line height 1.3, letter-spacing -0.01em. They are bold and plain, not wide.
- Hero headline (`.hero-title`): Unbounded 600, 28 to 44px, line height 1.1, letter-spacing -0.015em, centered, one line on desktop. Membership headline (`.promo-title`): Unbounded 600, 32 to 54px, two lines, centered. Band, gift and statement headings are 600 too: the extended cut is bold but its strokes stay lighter than Unbounded's 700.
- Shelf and section headings (`.head h2`) 20px at 700 (17px on phones); sub-titles on the membership page 24px at 700.
- Card titles (`.card-title`) on the wall: Lexend 700, 20px (17px on phones), uppercase ("BOOK A FREE TASTER"). The caps heading over the badges (`.caps`) is the same with -0.01em. Event titles are uppercase too, 15px at 700.
- Stats lines are 13px muted with 15px icons: a thumbs-up and a percentage, a play triangle and a count. The stats strip is a 12.5px muted label over a 14px value at 400.

## Layout, spacing and radius

- **One column, 1240px**, with a 24px gutter (16px on phones). Project, item and membership pages narrow to 1020px. The wall runs edge to edge.
- **The header** is a compact 48px pale bar: mark and name, four text links, a search field with a hairline in the middle, then the theme toggle, a small outlined Log in in slate grey and a small blue Join. Under 1180px the field becomes a search icon; under 940px the name hides; on phones the links drop to a second row. On home the bar has no fill or edge, takes the dark colors and scrolls away with the wall; the log-in page keeps a solid dark bar and a dark footer.
- **Shelves.** A heading with a small info icon and a "See all" link with an arrow on the right, then a row of 156px square tiles with 16px gaps between two pale 30px arrow bars as tall as the tiles; the bar with nowhere to go fades. The last tile is cut by the edge. On phones the bars hide, tiles shrink to 96px (about three and a half to a row) with a 13px title and an 11px stats line, and the row is swiped.
- **Results grids** (a filtered showcase) use wide 16:9 thumbnails, five to a row on desktop and two on phones; shelves keep the squares.
- **Rhythm.** Sections are 44px apart; shelves 30px apart; the wall has about 84px above the headline (the header sits there) and 40px below the badges.
- **Radius.** 8px for buttons, fields, segments, tiles, FAQ boxes and item squares; 10px for event cards, plan cards and the card on the wall; 12px for bands, panels and the pack panel; 16px for the gift band; 4px for arrow bars, tab bars and badge rows; pills only for filter selects, chips, the date chip and small count tags ("+6 free"). Avatars and the tilted icon squares are 11 to 16px.
- **Shadows** only on things that float: the card on the wall, hovered tiles, the stacked art in the parent band, gift cards and toasts. Cards on the page have none.

## Signature elements

Keep the wall, the dark card, the shelves and the blue on every build; keep at least five of the ten on the home page.

1. **The tilted wall.** A 9-column grid of square art tiles rotated -12 degrees and bled past every edge, on a near-black ground, the tiles kept bright and saturated, drifting slowly. A veil darkens only the edges and the strip behind the header and headline. Behind about every third tile sits a 1px outline square a little larger than the tile, in red, blue, orange, teal or pink at about 50%, turned 12 to 33 degrees further, so only its corners show in the gaps. The log-in page reuses it.
2. **One dark card on the wall.** A 520px near-black card at 92% with a slight blur, an uppercase title, stacked fields with labels above, a joined trio of selects, a segmented choice, fine print with underlined links, and a full-width button that stays see-through white until the form is complete, then turns solid white.
3. **The header on the home wall.** No bar: the links, search and buttons sit straight on the art in light colors. The log-in page has a solid near-black bar instead.
4. **Outlined badges under the card.** An uppercase caps heading and a row of near-black rectangles with a light outline, each with an icon, a small first line and a bold second line ("In the studio / Saturdays").
5. **Shelves of square tiles.** Title, info tip, See all, pale arrow bars at both ends, a stats line under every tile.
6. **The project page.** Art on the left, a right column with a bold title, "By @maker" with a seal, an age line, then a tall full-width blue Play button with only a triangle, and under it Favorite, a thumbs-up with a percentage, a thin ratio bar and a thumbs-down. Below: the grey tab bar with a 4px underline, event cards and a full-width grey See more bar, the description, an age box, a centered stats strip and badge rows (round picture, name, description, three small stats).
7. **Event cards with a date chip.** A 16:9 picture with a white pill date in the corner, an uppercase title, one line of detail and a full-width button: blue to sign up, ink to be reminded.
8. **Pill filters.** The first filter is an ink pill, the rest pale pills with muted text, each with a chevron, next to a pill search field.
9. **Membership.** A wide display headline over a faint line grid, a row of plan cards (a swiped row with dots on phones) (name and price with a struck-out price, perks with icons, a full-width button: blue on the first, grey on the rest), then a bordered panel of pack rows (an icon, a big bold amount, a struck-out amount, a "+N free" tag and a grey price button on the right), boxed FAQ and a dark gift band.
10. **Shop.** A title with a blue button on the right, a search row with a category select, plain text dropdowns, a row of pale suggestion chips, then items on pale squares with the name, "By …" and a price. The item page puts the item on a pale square stand with a flag, and a right column with the title, a hairline, price, a 52px blue Buy over an ink Add to basket, and a label and value list.

## Components

- **Buttons** (`.btn`): 44px tall (36px for `.btn-sm`, 34px in the header, 52px for `.btn-lg`, 44px on touch screens), 8px radius, 600 weight. `.btn-blue` for the main action, `.btn-ink` for a strong secondary, `.btn-line` outlined, `.btn-soft` grey. One blue button per group. `.go` is the full-width form button: grey to blue on the page, see-through white to white on the wall.
- **Fields** (`.field`): a 13.5px label, a 44px input with an 8px radius, and 20px reserved underneath for the error (`.err`), so errors never move the button.
- **Trio** (`.trio`): three selects in one outlined box, divided by hairlines. **Segments** (`.seg`): equal buttons in one outlined box; the selected one fills with ink.
- **Tiles** (`.tile`): a picture, a title, a stats line; square in shelves, 16:9 in the results grid. **Items** (`.item`): a pale square with the drawing, a name, "By …" with a seal for the club's own, a price.
- **Arrow bars** (`.arrow`), **pill selects** (`.pill`, `.pill.ink`), **chips** (`.chip`, selected with `aria-pressed="true"`), **text dropdowns** (`.drop`) and **suggestion chips** (`.sugg .chip`).
- **Votes** (`.vote`, `.ratio`), **tabs** (`.tabs`), **stats strip** (`.strip`), **log rows** (`.log`), **badge rows** (`.badge-list`), **See more bar** (`.see-more`).
- **Plans** (`.plans`, `.plan`, `.perks`, `.dots`), **pack rows** (`.packs`, `.amt` with the ticket icon, `.more-tag`), **boxed FAQ** (`.faq details`), **gift band** (`.gift`, `.redeem`, `.gcards`).
- **Item page** (`.stand`, `.flag`, `.kv`, `.buy`, `.fav-row`).
- **Boxes** (`.box`) with a tilted blue icon square (`.tilt`). **Bands** (`.band`): a grey panel with a display title, two buttons and three tilted pictures.
- **404** (`.lost`): an outlined warning sign, a 20px title, the code in small muted text, a small ink button and a small grey button.
- **Toast** (`#toast`): ink, bottom center, short.

## Do and don't

- Do keep the wall, its card and the header on it dark in both themes, and the rest of the page plain: white or near-black, no gradients. The only texture is the faint line grid behind the membership headline.
- Do keep shelf tiles square with the art edge to edge and the title underneath, never on top; results grids may go 16:9.
- Do use real numbers in stats lines, badge rows and prices, or drop them.
- Do keep the card narrow and the form short: four fields is the ceiling.
- Don't put a second accent color in the interface. Color comes from the art; green and red are only for status.
- Don't set page titles in Unbounded. Don't use it for anything smaller than 22px or longer than a sentence.
- Don't round tiles or buttons into pills; only filters, chips, the date chip and small count tags are pills.
- Don't put shadows on cards that sit on the page.
- Don't let the header wrap on desktop or tablet; collapse the search and the name first.

## Voice

Short, friendly and direct, written for young people and the adults beside them. Second person, plain verbs, no hype: "Make the game you wish existed", "Book my taster", "Remind me", "This level does not exist yet." Card and event titles shout in capitals; everything else is sentence case. Name safety plainly ("Nicknames only", "Adults in every room"). One small joke per page at most.
