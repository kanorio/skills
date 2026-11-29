# Style guide

The look in one sentence: an almost empty white page with a few pixel folders left on it like things on a desk, three small grey words at the top edge, and every folder opening onto a black page that holds only a back arrow, a tiny date and a narrow column of text or one picture.

The site behaves like a desk, not like a brochure. Nothing shouts. The visitor finds the work by opening things, and the reward for opening something is a quiet black page that reads like a note left for them.

## Three kinds of page

Every view is one of three kinds, and the kind decides its surface:

| Kind | Surface | What it holds | Template views |
|---|---|---|---|
| **The desk** | white (`--desk`) | three to five icons placed loosely on an empty canvas, the three header words and one footer line, nothing else | home |
| **A folder** | white (`--desk`) | the folder's contents as small squares on an icon grid or as a list | records, store, notes |
| **A file** | black (`--file`) | one thing to read or do: a back arrow and a date, then a narrow column, one picture or one paper document | record, item, note, shows, about, contact, letter, legal, 404 |

Only the desk has the header words and the footer. Every folder and file starts with the back arrow and a small date or count at the top left, and the only other thing in its top edge is the small theme toggle at the right. The script puts `sub` on the root away from the desk and `on-file` while a file is open. Each file view also sets the file tokens on itself, so without JavaScript the files still read as black sheets between the white folders, and the header and footer stay in place.

## Tokens

All values live as CSS custom properties on `:root` in `assets/template.html`, and as data in `tokens.json`. Components never read the desk or file tokens directly: they draw with the page tokens `--pg`, `--ink`, `--muted`, `--line`, `--fill`, `--hard` and `--err`, which point at the desk set or the file set. Change values there, never inline.

| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--desk` (`background`) | white | charcoal, 17% | the desk and every folder page |
| `--desk-ink` (`text`) | near-black, 15% | 93% | labels, titles, the menu frame |
| `--desk-muted` (`textMuted`) | 47% grey | 71% grey | the header and footer words, counts, menu items, second lines |
| `--desk-line` (`border`) | 88% grey | 32% grey | hairlines between rows, the frame around a paper document |
| `--desk-fill` (`surface`) | 95.5% grey | 22.5% grey | fields |
| `--desk-hard`, `--file-hard` | black at 25%, white at 22% | black at 60%, white at 20% | the hard offset shadow of the menu panel, buttons and the success panel |
| `--file` (`file`) | black, 7% | black, 5% | every file page |
| `--file-ink`, `--file-muted`, `--file-line`, `--file-fill` | 96%, 71%, 31%, 14% | 91%, 68%, 29%, 12.5% | the same roles on black |
| `--accent` / `--accent-ink` | red-orange / white | lighter red-orange / near-black | hover, the open menu word, selected text. Never a fill |
| `--f-yellow` (`folderYellow`) | bright yellow | softer yellow | the yellow folder, checkered with silver |
| `--f-edge` / `--f-light` (`folderEdge`, `folderLight`) | 58% grey / white | 60% grey / 88% grey | the outer line and the lit inner edge along the top and left of every folder |
| `--f-grey` (`folderGrey`) | 76% grey | 52% grey | the grey folder |
| `--f-shadow` (`iconShadow`) | near-black | black | the hard edge and drop along the bottom and right of every icon |
| `--dither` | black at 30% | black at 36% | the checkerboard laid over the ink, grey and paper folders |
| `--error`, `--file-error` | brick red, light brick | light brick | field errors on white and on black |

Every grey has zero chroma. Two colours exist besides the greys and they never meet: the yellow of a folder, which is part of the drawing, and the red-orange accent, which only ever colours a word under the pointer, the menu word while its menu is open, and selected text. Colour otherwise comes from pictures.

Files are black in both themes. In dark, the desk and folders turn charcoal and files go one step darker, so opening a file still feels like stepping into a darker room; toggling the theme on a file page changes almost nothing, because the page is already dark. That is intended, not a missing theme.

## Typography

- One family: **Red Hat Mono**, weight 400 only, a plain monospace with no typewriter flourishes. Everything is monospace: labels, navigation, titles, body text, prices, dates, form fields. Never a second family "for readability", never bold.
- One size does almost everything: `--fs-body` 13px, line-height 1.4. Titles, section heads, labels, header and footer words, prices, buttons and the 404 line are all 13px. A page title is just the first line of the column; position and the blank line after it do the work.
- The only smaller size is `--fs-small` 10px: the date or count beside the back arrow, the counts after filter words, the kind under a square in a folder.
- Body text sits in a column of 440px (`--col`, 27.5rem); a list of dates may widen to 46rem and a paper document to 900px. Paragraphs are separated by a blank line (1.35em), never indented.
- Names of things are lowercase: folder names, navigation, dates ("march 06 2026"), record and product titles, button words ("add to bag"). Sentences in body text use normal capitals.
- Durations and prices use `font-variant-numeric: tabular-nums` so columns line up.

## Layout and spacing

- **The desk** fills the first screen: `min-height: max(540px, 100svh - 128px)`, with the footer at the bottom. Each icon is absolutely placed by two custom properties on its own `style` (`--x`, `--y` as percentages of the desk), with a second pair for phones (`--mx`, `--my`). Leave at least two icon-widths of empty space around every icon; the emptiness is the point.
- **The header** is three words pinned to the left edge, the centre and the right edge, 24px in from the top and sides, in the muted grey. The right group also holds the theme toggle. It is the same three words on a phone; there is no menu sheet.
- **Folder and file pages** start at the top left with the back arrow and a 10px date or count, 16 to 24px from the edges, then 18 to 28px of space and the content. Nothing is centred except a picture inside a note.
- **Folder icon grid**: 84px squares on a pitch of 104 to 122px (`repeat(auto-fill, minmax(104px, 122px))`), left to right, 32px between rows, the name under each square and a 10px second line. Three across on a phone (a fixed three-column grid under 640px).
- **Rows** (notes, shows): a grid of date, title and kind between hairlines, 9px of padding.
- **Pictures in files**: a note's picture is 210px wide, centred in the column; a picture-only note shows one picture 300px wide at the column's edge; a record or item shows its square at 200px above the title; a paper document fills a frame up to 900px wide.
- Spacing steps: 4, 6, 8, 12, 16, 24, 32, 40, 56, 88px.
- Radius: 0 everywhere. Fields, buttons, chips, pictures and panels are square.
- With a mouse, words stay compact (28 to 36px targets). On touch screens one `@media (pointer: coarse)` block raises every word link, filter word, button, option and field to 44px without changing how they look.

## Surfaces and depth

- No cards, no soft shadows, no borders around groups of content. Things sit straight on the page.
- Icons carry their own depth, lit from the top left: a grey outer line and a white inner edge along the top and left, and a two-pixel black edge along the bottom and right (`--f-shadow`), drawn inside the icon, never with CSS shadows.
- The one piece of chrome is the **menu panel**: a 2px ink frame, square, on the page colour, with a hard 4px offset shadow at 25%. Buttons, chosen options and the success panel after a form borrow that frame and shadow. Nothing else is framed except a paper document, which sits in a 1px hairline frame on its black page.
- The header, footer and page always share one surface. There are no bars or bands of a different colour.

## Signature elements

Keep all of them on every site built with this style.

1. **The desk.** A home page that is an empty canvas with three to five things left on it: pixel folders (`#i-folder`) for the sections that hold many things, at most one pixel document (`#i-doc`) for a single page, and at most one small square picture (84px) for the newest thing. Most icons have no label at all; one or two carry a small lowercase label on a block of the page colour. There is no headline, no hero, no introduction; the H1 is visually hidden.
2. **Folder icons.** Drawn on a 34 by 28 grid with `shape-rendering: crispEdges` and shown at whole multiples only (68 by 56 on the desk, 34 by 28 in folder heads) so every pixel stays square. They look raised: light along the top and left, a hard black edge along the bottom and right, and no line across the front. Four fills, each with a checkerboard over the front: ink, grey, yellow checkered with silver (the most recognisable one, use it at least once) and paper (outline only). Do not draw folders any other way (no rounded, gradient or emoji folders).
3. **Three grey words.** The header is three lowercase words at the left, centre and right of the top edge, in the muted grey, turning red-orange under the pointer. The centre word may end in a small arrow and drop the menu panel.
4. **Black files.** Everything you open is a bare black page that starts with a back arrow and a 10px date (or the file's name or count), followed by a narrow column. No header, no footer. Notes end with a short signature line; a note may also be just one picture, or one sheet of typed paper in a thin frame.

## Components

- **Hover:** words (header, footer, menu items, back arrows, next links, rows, filter words, names under squares) turn the accent colour. That is the only hover effect: nothing inverts, lifts or underlines, and desk icons do not change at all.
- **Desk item (`.it`):** an icon or picture, then an optional `.lab` label, centred, 4px apart, in a 90px slot. It can be dragged anywhere on the desk; once moved it keeps a 1px dotted box around its slot (`.picked`) until the empty desk is clicked; a press that does not move opens it. An icon without a visible label carries `aria-label`.
- **Menu word and panel (`.dd`, `.drop`):** the centre header word with a small arrow; while its panel is open the word turns accent and the arrow points down. The panel lists three to five destinations in muted words with 4px by 8px padding, and closes on a click outside, Escape or a choice.
- **Lightbox (`#lightbox`):** the desk picture opens large, centred on a flat, opaque mid grey that hides the desk, with no caption. Any click or Escape closes it.
- **Filter words (`.chips`):** muted 13px words with a 10px count after each; the pressed one is ink and underlined. The layout switch (`.seg`: icons, list) uses the same look. An empty result shows one sentence and a "show everything" word.
- **Rows (`.row`):** date, title, kind; on hover or when open the row turns accent. Shows use `<details>`, so a date opens to doors, prices and how to buy, with or without JavaScript.
- **Buttons (`.btn`):** only for an action that sends or adds something (add to bag, send, tell me, sign up): 36px tall, square, 13px, a 2px ink frame on the page colour with the hard shadow and a pixel arrow; pressing moves it 2px into its shadow. Anything that only goes somewhere (buy links on a record, back to the desk) is `.btn.ghost`: the bare word with an arrow.
- **Fields:** labels above in muted lowercase, grey-filled square inputs with a 1px line, a 2px ink outline on focus, a red line when invalid. Errors sit in a reserved 1.75em line under each field, so the submit button never moves.
- **Options (`.opt`):** square word boxes with a hairline; the chosen one takes the 2px frame and hard shadow; sold-out ones are struck through and disabled.
- **Tracklist (`.tracks`):** numbered rows with the length at the right in muted figures.
- **Paper (`.paper`):** one sheet photographed or drawn flat, inside a 1px hairline frame on a black file. Typed text on the paper may be any face, because it is a picture of paper, not interface type.
- **Footer:** one line of slash-separated muted words, centred under the desk, and only on the desk.

## Do and don't

- Do leave most of the desk empty and most icons unlabelled. Don't fill it with a grid, a hero, a slideshow, an announcement or a block of text.
- Do keep everything in one monospace family at 13px, with 10px only for dates and counts. Don't add a display face, a serif interface, bold or a bigger headline.
- Do make every file page black and bare. Don't put the header or footer on it, and don't make some files white "for variety".
- Do keep pixel icons at whole-number scales. Don't scale them to 50px or 75px, and don't anti-alias them.
- Do write names in lowercase. Don't use title case or all caps in the interface.
- Do let desk icons be dragged. Don't build the rest of an operating system: no windows with title bars, no close and minimise buttons, no dock, no menu bar with a clock, no double-click to open, no trash can. Folders and documents open with one click or tap.
- Don't use emoji, icon fonts, gradients, rounded corners or soft shadows; don't fill anything with the accent; don't frame a link as a button.

## Voice

Quiet, first person and plain, like a note on a desk. Short sentences, specific facts ("nine songs, one hall", "posted twice a week"), no exclamation marks, no hype ("iconic", "unmissable", "world-class"), no em dashes. Labels are one or two lowercase words. Notes are signed with a short line. Lists of facts use plain terms on the left ("ships", "returns") and short answers on the right.
