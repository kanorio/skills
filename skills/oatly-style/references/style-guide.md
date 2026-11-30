# Style guide: Oatly style

The look in one sentence: a browser-window bar floating over open white pages, heavy condensed capitals over typewriter text, a home page that is a framed canvas of hard-shadowed tiles on grid paper, and black ink stickers, pointing hands and pink marker notes for jokes.

## Tokens

All values live as CSS custom properties on `:root` in `assets/template.html`, and as data in `tokens.json`. Change them there, never inline.

| Token | Light | Dark | Use |
|---|---|---|---|
| `--bg` / `--surface` | white | warm near-black | every open page, caption strips, buttons, inputs |
| `--cream` | white with a cream cast | one step lighter than the page | inside the home window |
| `--mat` / `--grid` | near-white / faint gray-green lines | near-black / faint lines | the 12px grid paper outside the home window; team zones |
| `--surface-2` | light gray | dark gray | hover and the current tab |
| `--studio` | light warm gray | dark warm gray | the backdrop behind recipe and journal pictures |
| `--text` / `--text-muted` / `--line` | black / gray / black | paper / light gray / paper | type and every 1px line |
| `--accent` / `--accent-text` | black / white | paper / black | solid buttons, topic blocks, the jump blocks, ink tags |
| `--tag-*` | gray, pink, orange, blue, lilac, green | the same | category tags, the current menu item tint, the hands, the pink band; text on them is `--tag-text` |
| `--panel-deep` | deep green | deeper green | the home hero and photo-like promo tiles, with white type |
| `--panel-*` | seven bright flat fills | seven deep fills | tile media and the colors drawings are filled with |
| `--scribble` | pink marker | lighter pink | long-read stamps, hollow numbers, outlined "bubble" words |

One category, one tag color, everywhere: products gray, recipes pink, stories orange, planet lilac, other blue. The same color tints the current link in the menu row and the current filter tab.

## Typography

- Three families with fixed jobs. **Anton** (display, one weight) for headlines, prices and big numbers. **Chivo Mono** for everything else: body, the menu row, breadcrumbs, captions, tags, buttons, labels, fields, and the recipe title. **Instrument Serif** only on long reads (the plan and report view): titles, section heads, big numerals and the interrupting sentence.
- Display headlines are uppercase at 0.96 to 1 line height with no extra tracking: the face's capitals are 0.86em tall, so tighter leading makes lines touch. Every line keeps a thin visible gap. Sizes at 1440px: page shouts (home hero, FAQ, about) about 160px, page titles 96 to 124px, section heads ("...Orders") about 80px, card titles 28 to 44px. Product titles and in-page subheads ("Crunchy all the way through.") stay in mixed case at 80px and 28 to 40px.
- Chivo Mono runs at 16px for body and 17px for leads, 14px for the menu row and buttons, 13px for captions, tags and breadcrumbs. Labels are uppercase with no extra tracking; weight stays 400 except prices, quantities and bold lead-ins.
- The recipe title is the one big headline in Chivo Mono: uppercase, about 64px, regular weight, centered.
- Headlines are short claims: "Fermented slowly. Eaten fast." Section heads start with an ellipsis when they finish a sentence above them ("Most days, people write to us about..." then "...Orders").

## Spacing, layout and radius

- Open pages: white, full width, side padding 16 to 64px. Sections are separated by space, not by boxes; long text sits in columns of 40 to 60 characters, accordions in a 760px column.
- The window bar floats 21px from the top and sides (12px on tablets, flush on phones), sticks while you scroll, and carries a 2px hard shadow.
- The home view is the only framed page: grid paper outside (12px squares), a 1px window frame inset 21px, the bar inside the frame, a hero tile that fills the first screen, then a 4-column bento on cream (2 columns on phones) with 37px gaps and square rows.
- The footer is a full-width table of link cells (back-to-top cell, halves, quarters) above a row of small icon cells. No wordmark.
- Radius is 0 everywhere, with two exceptions: the dashed note box (16px) and the one black "Show more" pill on the home canvas. Stickers, avatars and the circled step numbers are round.

## Surfaces and depth

- Flat. Lines are 1px. Depth is a hard offset shadow in the line color: 2px on every tile, the window bar, outlined buttons and the summary box; 4px when a tile is hovered.
- Textures are print-like and visible at a glance: a mottled gray paper on the FAQ, contact and long-read pages, a black mottled grain over the whole about page, a pink grain band on shop and product pages. No gradients, blur or glass.

## Signature elements

Keep at least four on every page.

1. **The browser bar.** A home cell, a breadcrumb path cell ("> Shop > Loud Dill Spears") sized to its text, empty space, then square icon cells (contact, basket with count, theme, a triangle that hides the menu row). Under it five evenly spaced uppercase links; the current one sits on a block tinted with its category color.
2. **The framed home canvas.** Grid paper, a 1px window, a full-width hero tile with white display type over a deep picture, and a bento of 1px tiles with a 2px hard shadow, a white caption strip (title left, colored tag right), dot-pattern filler tiles and one centered mission statement with an outlined button.
3. **Heavy condensed capitals over typewriter text.** Anton shouts, Chivo Mono talks. Never swap them.
4. **Cut-outs on white.** Products stand alone on the page with no card, panel or border, a small centered name and price under each.
5. **Black and outlined blocks.** Solid black square blocks for big choices (FAQ jumps, contact topics), outlined buttons with a hard shadow for secondary actions, solid black for the main one.
6. **Stickers, hands and lettering.** A black scalloped sticker with white display text on a product or a plan, a cut-out pointing hand with a white edge beside the choices, hand-lettered marker words in the first cell of the shop, and on long reads a pink hand-drawn ring stamp and hollow pink numbers.
7. **The black about page.** One mottled black page from the head to the links: a centered white display line with tossed white-line drawings, drop-cap paragraphs joined by thin connector lines, one big white ink drawing, and a scattered collage of pictures with small captions.

## Components

- **Window bar:** cells 44px; the menu row 46px links with a 4px inset tint block. Under 860px the menu row and the home cell hide and a menu cell opens on the left.
- **Menu sheet:** full window, white, small uppercase links in rows, sub-links indented with ">", the current one tinted, a row of icon cells at the bottom.
- **Hero tile:** deep panel, a large drawing, a small brand stamp top left, the display headline bottom left in white, a caption strip with the newest thing and its tag. The whole tile is one link.
- **Tile kinds:** picture tile, type tile (black panel, words in white label boxes), letter tile (newsletter), mission statement (no frame), dot filler.
- **Tabs:** centered plain uppercase words; the pressed one sits on a tinted block.
- **Cut-out product:** drawing, name, price, a small outlined "Add" button.
- **Product page:** mixed-case title, lead, price, pack options as small outlined squares (the chosen one has a 2px line), version thumbnails (the current one on gray, others get a dashed outline on hover), quantity stepper, black button; the big drawing on the right with a black sticker. Then two columns of subheads and text with a dashed note box, the accordion, related cut-outs and the pink band.
- **About:** everything on black grain; white 1px connector lines run between blocks; pictures in the collage keep their own light backdrops with black lines.
- **Journal:** a lead story (big picture, display title, excerpt and date to the right) and a 4-column grid of stories with an image, a display title, two lines of text and a "Category · date" line; black "View more" button.
- **Recipe:** split head (centered tags, mono title, date, skill and serving facts, chips; picture on the studio backdrop), "All you need" with amounts and checkboxes, a "How it goes" list with circled numbers and small subheads, one sentence highlighted in ink, "More from" thumbnails.
- **Rows:** questions in 14px mono between 1px rules, a bold plus that turns into a cross.
- **Forms:** uppercase labels above 48px fields with a 1px line; errors under the field in reserved space; a green success box with a hard shadow replaces the form.
- **Footer:** link cells and icon cells, one line of small print.

## Do and don't

- Do keep the frame and grid paper on the home view only. Don't frame open pages or put product cut-outs in boxes.
- Do use the hard 2px shadow on tiles, the bar and outlined buttons. Don't add soft shadows or round corners beyond the two exceptions.
- Do give every category one tag color and use it on tags, tabs and the menu row. Don't use tag colors for decoration.
- Do set prices, big numbers and headlines in Anton and everything else in Chivo Mono; keep Instrument Serif for long reads.
- Do joke with one sticker, hand or marker note per screen. Don't scatter them, and don't put marker notes on shop pages.
- Don't add a ticker, a giant footer wordmark, gradients, emoji or icon fonts.

## Voice

Loud, honest and specific, with a dry sense of humor. Short sentences, first person plural, talking to one reader. Say what is in the product and what it is not ("There is none."). Admit small flaws ("Day 9 smells terrible."). Let the interface joke a little, in your own words ("More, please", "Older stories"). No em dashes, no hype words ("revolutionary", "premium", "artisanal"), no exclamation marks in headlines except on stickers and buttons, no lorem ipsum.
