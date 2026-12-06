# Style guide

The look in one sentence: a white canvas, one neutral grotesque at regular weight, one project at a time filling the top of the home page, a sentence whose words you can swap to filter the work, dark feature bands that alternate with white rows of work, and a black footer that ends in the studio's name across the whole width.

The page is a gallery wall. The interface stays black, white and grey so the work can be every colour; the only colour on the page comes from the pictures.

## Tokens

All values live as CSS custom properties on `:root` in `assets/template.html`, and as data in `tokens.json`. Change them there, never inline. Both themes are complete; light is the default and follows the system setting until the toggle is used.

| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--bg` (`background`) | white | charcoal, 16.5% | the canvas |
| `--surface` | 95.5% grey | 23% grey | buttons, chips, fields, tags, the segmented control |
| `--surface-2` | 91.5% grey | 28% grey | hover on grey |
| `--text` | near-black, 17% | 95% | headlines, captions' first line, links, the header links |
| `--text-muted` (`textMuted`) | 48% grey | 71% grey | the second line of every caption, labels, counts, the words around the sentence's choices |
| `--border` | 88% grey | 31% grey | hairlines |
| `--accent` / `--accent-text` | near-black / white | near-white / charcoal | the one solid button per form, pressed chips |
| `--band`, `--band-inset` | 25% / 11% | 9.5% / 19% | the dark feature bands and the panel inside them |
| `--band-text`, `--band-muted` | 97% / 73% | 96% / 72% | words on a band |
| `--tile` | 93% grey | 24% grey | behind pictures while they load |
| `--pill` | 92% grey at 80% | 27% grey at 82% | the sentence pill and its panel (with a 16 to 22px backdrop blur) |
| `--fog` | white at 42% | charcoal at 50% | the frosted layer over the whole page, header included, while a sentence panel is open (14px blur) |
| `--foot` | black | black | the footer and the menu sheet, in both themes |
| `--error` | brick red | light brick | field errors only |

The footer and the menu sheet redefine the colour tokens locally (white text, grey at 68%, translucent white fills), so every component inside them works unchanged.

Every grey has zero chroma. Do not tint the canvas warm or cool, and do not add a brand colour to the interface: a client's colour belongs in their pictures, nowhere else. A brand colour of the studio itself may colour the wordmark at most.

## Typography

- Interface: **Instrument Sans**, variable, weights 400 to 700. Use 400 for every word of the interface and 500 for the few labels that need emphasis (the byline name, field headings). Never bold, never italic, never all caps.
- Wordmark: **Bodoni Moda**, an open high-contrast serif with optical sizes, for exactly two things: the wordmark in the header and the menu (24px, weight 500, -0.02em) and the studio's name across the foot of every page (weight 400, -0.035em, sized to fill the width). Both are lowercased by CSS; that lowercase name is the sample's own mark, drawn for it and not borrowed from another studio. A brand with a real logo puts its SVG there instead.
- H1, `--fs-h1` (34 to 52px): page titles ("Work", "Journal", "Contact"), project names, band titles, the next project. Letter-spacing -0.02em, line-height 1.05. Titles are short and sit top left; there is no larger display size.
- H2, `--fs-h2` (24 to 32px): section titles, city names with their local time, event dates, the studio rows, quotes on a band. Letter-spacing -0.01em.
- Lead, `--fs-lead` (17 to 19px): the hero caption, card titles, the one-line summary on a project page, the centred cues between sections.
- Body and captions, 16px, line-height 1.3, also the header links; article text 16px at 1.45 in a 36em column.
- Labels, 14px in `--text-muted`, sentence case: "Next project", "Coming up", years on the retrospective strip. No tracked capitals, no eyebrows in a second font.
- Headlines are short names or plain statements without a full stop. Sentences end with one.

## Layout and spacing

- **Full width.** The page uses the whole window with a 16 to 24px gutter (`--gutter`); there is no centred container. Text blocks are held to a measure instead (30 to 38em).
- **Twelve columns**, 8 to 12px apart (`--gap`). Tiles take 4, 6 or 8 columns. Two-column page heads put the H1 in the left half and the text, or the filters, in the right half.
- **Rows breathe.** Between rows of tiles 48 to 96px (`--row`); between sections 72 to 144px (`--sec`). Tiles in a row align at the top and end at different heights, because their pictures have different sizes.
- **Alternation.** On the home page, dark bands and white rows of work take turns: hero, band, work, band, writing, footer. Inner pages have at most one band.
- **The footer rows** use the same grid: a label in the first four columns, the content in the other eight, hairlines between.
- Radius: 4px on buttons, chips, fields, tags, the sentence pill and the options inside its panel; 8px on the band's inset panel, the sentence panel and the success panel; 0 on every picture.
- Under 760px: tiles, offices and footer rows stack full width; band cards and the retrospective strip scroll sideways; two-column heads stack.

## Surfaces and depth

- No cards with borders, no shadows on content. Pictures sit straight on the canvas.
- Grey fills mark things you can press or type into: buttons, chips, fields, tags.
- Only the sentence floats with a shadow and a blur: the pill, and the large panel it opens over a frosted layer that covers the whole page, header included. On phones the "About the project" button borrows the pill's frosted grey when it docks.
- Full-width colour changes are the dark bands and the black footer. The white canvas always returns between two bands.

## Signature elements

1. **The hero.** The top of the home page is one project at a time, full bleed and about 43% as tall as the window is wide, cropped to fill. The client and one line sit in white at the bottom left, small dots at the bottom right choose the project, and the sentence pill floats in the middle. It advances every six seconds, pauses on hover and focus, and stays still with reduced motion.
2. **The sentence.** "We make [anything] for [anyone]": a plain sentence in a small translucent grey pill, whose two choices are buttons. Each one fogs the whole page, header included (a 14px blur under white at 42%), and opens a large frosted panel fixed at the bottom centre of the window, about 900 by 630px on a desktop and the full width on a phone: the sentence moves to the bottom of the panel and every alternative sits above it as a small grey tag, the chosen one a deeper grey (never black), with no numbers. The pill sits in the middle of the hero and, once the hero has scrolled away and on the whole work page, stays docked at the bottom centre of the window. Choosing sends you to the filtered work. Rewrite it for the user's trade ("We photograph [anything] for [anyone]", "We build [houses] in [the city]"), keep two blanks at most, and keep each word a noun phrase that reads naturally in the sentence. The same panel serves the centred cue sentences between the rows of the home page: "3 latest [print] projects" lists only the kinds that have work and swaps the row beneath it without leaving the page.
3. **Captions under pictures.** Two short lines, name then one sentence, in the same 16px, black then grey. The hero is the one place where the caption sits on the picture.
4. **Dark bands.** A 52px title, a grey paragraph, then either an 8px-radius inset panel of four cards, or a retrospective: a title with a count in brackets, a strip of tall pictures each under its year, a "Show more" button and a large quote with its speaker.
5. **The black footer.** Labelled rows (latest writing with thumbnails and tags, new-project emails per city, open positions, the studio letter, about), then the studio's name in weight 500 spanning the full width, then one line of small links.

## Components

- **Header:** 60px. The serif wordmark at 24px, weight 500, lowercase, on the left; 16px links on the right, the current page in text colour and the others grey, never underlined (on the home page, where none is current, all are in text colour; hover swaps the two), then the theme toggle. When the links do not fit, `fitNav()` hides them behind a menu button that opens a full-screen black `<dialog>` with 32px white links and a row of small grey links at the bottom; its close button is a plain ×, with no box.
- **Buttons (`.btn`):** grey rectangles, 44px tall, 4px radius, text then a 14px arrow or plus that moves on hover. `.btn.solid` is black (white in dark and in the footer) and is used once per form. On a band, buttons are 12% white.
- **Tags (`.tag`):** small grey rectangles with grey text, on project pages (links back to the filtered work) and before the date on journal cards.
- **Chips (`.chip`):** 44px grey rectangles for the people filter, pressed state black with white text.
- **Radio list (`.radio`):** the journal filter, a small ring before each word in two columns beside the H1; the chosen ring is filled and its word turns black.
- **Segmented control (`.seg`):** Tiles and Index on a grey track; the pressed one is a white key with a hairline shadow.
- **Index (`.index`):** rows between hairlines, five columns (client, line, work, sector, year), the row turns grey and indents 10px on hover. On phones only client and year remain.
- **Tiles (`.tile`):** a picture (3:2, or 4:5 for `.tall`) and the two-line caption. `.drop` lowers a tile to break the row line. The work page shows nine, then "Load more": a centred grey bar six columns wide and 55px tall, the full width on phones.
- **Cues (`.cue`):** a centred grey line with a small down arrow ("See the latest work") that introduces a row of work after a band.
- **Cue sentences (`.cue-line`):** the same centred grey line with one word you can change, "3 latest [print] projects", above a row of up to three tiles. Put several on the home page, between bands and rows of work. The word opens the sentence panel; choosing swaps the row in place.
- **Project page:** H1, the one-line summary, tags and an "About the project" button that opens a facts block (client, year, partner, scope, the brief, the idea); then the pictures in sequence: a 16:9 hero, a short quote in the right third, two close-ups side by side, another short note in the right third; a closing line with a solid button; and the next project on white, with a small label, its name at H1 size and a wide picture. On phones the "About the project" button docks at the bottom centre of the window in the pill's frosted grey and scrolls the facts into view when it opens them.
- **Journal:** H1 with the radio list beside it, a "Coming up" row of four dates at H2 size with place and title, then the writing in two columns, in pairs: two small rows (a square picture a third of the column wide beside the tag, date and title, under a hairline), then two big cards (a 3:2 picture, tag and date, title and one grey line), and so on; the pairs are recounted after every filter. The home page keeps its cards in threes.
- **Post:** two halves. Left: only the title at 52px, the kind and date in small grey, and the lead at 32px. Right: the first picture with its small grey credit, the byline, the text, further pictures, and the way back to the journal.
- **Contact:** one card per studio in threes: a tall picture of the building, the city with its live local time in grey beneath at H2 size, the address, the email and one line about the place. The form follows under "Write to us".
- **Forms:** labels above grey fields with no border, a hairline on hover, a 2px outline on focus, a 1.5px red ring when invalid. Errors float in the 26px reserved under each field, so the submit button never moves. Success replaces the form with a grey panel that repeats what was sent.

## Do and don't

- Do let the pictures carry the colour. Don't colour headings, links, buttons or backgrounds.
- Do keep the interface in one sans at regular weight. Don't set interface text (headings, links, captions, buttons, labels) in a serif, and don't add a mono or bold headlines for "contrast": the serif belongs to the wordmark and the footer name only.
- Do put captions under pictures. Don't put text on pictures except the hero's caption.
- Do keep picture corners square. Don't add frames, rounded corners, drop shadows or hover overlays that darken the work.
- Do vary tile sizes in a repeating rhythm. Don't make a uniform grid of equal cards.
- Do alternate dark bands with white rows of work. Don't stack two bands without white between them, and don't add grey bands.
- Do keep fixed elements to the docked sentence pill, its fog and panel while open, and the "About the project" button on phones. Don't add sticky headers, cookie-style bars or other floating buttons.
- Don't use emoji, icon fonts, gradients, glass panels other than the sentence, or decorative illustrations around the work.

## Voice

Plain, confident and specific, the way a studio describes its own work in a portfolio review. Name what was made and for whom; say the problem in one sentence and the idea in one more. Use numbers when they are real ("nine glasshouses", "forty stall signs"). No "award-winning", "world-class", "bespoke", "cutting-edge" or "we're passionate about", no exclamation marks, no em dashes in running text. Project lines are one sentence that fits on two caption lines.
