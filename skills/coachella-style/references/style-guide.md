# Style guide: Coachella style

The look in one sentence: cream paper, forest-green serif headlines in Title Case over wide uppercase labels, a type-set poster under a dusk sky, gradient page panels that end in grass, and everyday objects made of desert plants beside the titles.

## Tokens

All values live as CSS custom properties on `:root` in `assets/template.html`, and as data in `tokens.json`. Change them there, never inline. Every color token, the shadows included, holds both themes in one `light-dark(day, night)` value.

| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--bg` | cream paper | deep night green | page background, flat |
| `--surface` / `--surface-2` | white card / pale cream | two lifted night greens | cards, inputs / dropdown tiles |
| `--text` / `--text-muted` | blue-teal ink / lighter blue | pale blue / softer blue | body copy, descriptions, prices' labels / metadata |
| `--ink` | espresso | cream | arrow links, prices, expand-all, icons in rows |
| `--heading` | forest green | pale sage | serif headlines, uppercase titles, labels, accordion rows, outline buttons |
| `--accent` / `--accent-text` | espresso / cream | cream / night | primary buttons, pressed letters |
| `--current` | rust | apricot | a header menu item on hover or while open |
| `--border` / `--field` | olive hairline / brown | the same roles in dark | accordion and stage rules / input borders |
| `--teal` / `--teal-deep`, `--olive`, `--blue` | three secondary fields | deeper versions | the teal band (a vertical gradient from `--teal` to `--teal-deep`), the overview panel, the blue help cards |
| `--soldout-bg` / `--soldout-text` | stone / grey | dark stone / grey | the sold-out button |
| `--marigold`, `--berry`, `--sky`, `--stem` | flower colors | brighter versions | stage dots, beads, the stem rule and its bloom |
| `--sp1` to `--sp8` | eight colors | the same | the segmented rule under panel headlines and in the night band |
| `--night`, `--night-tile` | near-black navy, dark green-grey | deeper | the night band and its tiles |
| `--forest` | deep forest green | deeper | the footer and the last layer of its landscape |
| `--dusk-1` to `--dusk-4`, `--ribbon` | plum to rose to apricot, pink ribbon | the same | the poster |
| `--sc-*` | daytime sky, hills, crowd | moonlit | the `#scene` and `#valley` landscapes; panels repaint the sky per color |

Green is for words, blue-teal is for reading, espresso is for doing. Buttons are espresso on cream (cream on night) or a green outline; the flower colors stay small.

## Typography

- Two families. **Libre Caslon Condensed** (600, and 700 for the poster title) sets h1, h2, the brand name, the poster title, day tabs and article headings. **Archivo** sets everything else and uses its width axis for three jobs: 125 percent for every uppercase title, label, menu item and button, 100 percent for reading text, and 62 percent at 800 for the names on the poster.
- h1 (also the home headline): 64px at 1440 (`clamp(2.75rem, …, 4rem)`), line-height 1, no letter-spacing. h2: 44px, line-height 1.04. Title Case, no period: "Passes On Sale March 4", "Getting Here".
- h3: Archivo 125 percent, 700, uppercase, 24px, green; h4: the same at 18px. Card titles, pass names, camping types, night tiles and accordion rows all use this voice.
- Body: 18px, line-height 1.4 (articles 1.65), in the blue-teal ink. Panel leads are 15px cream.
- Buttons, arrow links and menu items: Archivo 125 percent, 700, uppercase, 16px (14px for small buttons), normal tracking; the width does the spacing.
- Questions in the FAQ are sentence-sized Title Case in green, not uppercase.

## Spacing, layout and radius

- Page width 1296px with a fluid gutter; long-form text sits in a 700px column.
- Sections are 56 to 104px tall. Inner pages alternate cream sections and full-width teal bands; a painted grass line can close a block of notes.
- Most inner content is a **two-column section**: a 30 percent column with the serif h2, an info note and one cut-out, and a 70 percent column with accordion rows or a stack of white cards, with "Expand all sections" top right.
- Radius: 2px for buttons and inputs, 20px for page panels, 16px for white cards and panel frames, 8px for covers, artist tiles and dropdown tiles, pills only for tags.

## Surfaces and depth

- The page, the bands and the cards are flat color. Texture lives only inside the illustrations (the `#tex` filter). White cards have a soft shadow.
- Deep color fields: the poster, the page panels (vertical gradients in four colors), the night band and the footer. No glass on content; the header alone is a translucent cream bar with a light blur.

## Signature elements

These make the style recognizable. The home page uses the poster, the stem rule, the beads with landscape cards and the night band; every inner page opens with a panel and uses two-column sections.

1. **The line-up poster.** A tall panel with a plum-to-apricot sky, a small presents line, the event name in spaced serif capitals, then per day a pink brush ribbon and one headliner on the same line (sides alternate per day), then rows of condensed names that run edge to edge, separated by middle dots, ending in a palm horizon over a green field. It is real text; the script sizes each row to the full width.
2. **The page panel.** Every inner page opens with a rounded panel in one of four vertical gradients (forest to olive, deep teal to sea, magenta to rose, orange to marigold): the cream h1, a short segmented rule in eight colors, a short lead, a "Jump to" list with a vertical arrow line and underlined links, a framed landscape or photo on the right, a hand-drawn vine about 5px thick with uneven grass blades along the bottom edge and a flower in the corner that follows the panel color (a sunflower on orange, a red wildflower sprig on forest and teal, a marigold on rose). The script adds the grass and the flower. On phones the frame hides and the jump list folds into a translucent button.
3. **The stem rule.** A hand-drawn green stem that ends in a marigold flower, under the home headline and on the 404 page. It grows once and the flower opens.
4. **Two-column info sections with wide uppercase rows.** Serif h2 and a cut-out on the left; on the right, rows in green wide capitals with a plus that turns into a cross, separated by olive hairlines.
5. **Objects made of desert plants.** Everyday things (a guitar, a speaker, a coffee pot, a bicycle, a lantern) assembled from leaves, cactus pads, moss, petals and succulent rosettes, painted with shading, ragged leafy edges and a fine green speckle, with no outline, paper edge or shadow. One beside each section title, one on each landscape card and night tile, tiny ones in the dropdown tiles.
6. **The teal band, the beads and the night band.** A teal field darkening downward behind camping and presale cards; a string of berry beads sagging over three landscape cards on home; a near-black navy band with stars, a centered cream h2, the eight-color rule and three dark tiles.
7. **The forest footer.** Misty ridges, palms and a tree line fade from the page color into deep forest green, which carries the brand, plain link lists and the legal line.

## Components

- **Header:** translucent cream bar without a rule. The brand mark and the name in spaced serif capitals, a vertical rule and the dates in small wide capitals, four uppercase menu items with chevrons, the theme toggle and one espresso button. Hovering or focusing an item opens a cream dropdown with a row of tiles (tiny cut-out, uppercase title, arrow, one line of text). An item turns rust on hover and while open; the current page is not colored. A search button follows the primary button and opens a blurred overlay with a white rounded search bar, a dark round close button and up to six results (pages and artists). The theme toggle is a small icon; a second one sits in the footer. Below 1040px a menu button opens a full-screen cream menu with the brand and dates, groups in 20px bold capitals that open with a chevron, a Search row and the button.
- **Buttons:** primary is a solid espresso rectangle; secondary is a 2px green outline that fills green on hover; sold out is a stone fill with grey text and `disabled`. Arrow links are wide uppercase espresso with an arrow that nudges right.
- **Landscape card (home):** a tall `#valley` landscape slice with a white card inside it: a cut-out on top, a centered uppercase title over an olive rule, two lines of text and an arrow link.
- **Stage rows:** a colored dot, the stage name in wide capitals, a note, an arrow; the row links to the schedule filtered to that stage.
- **Night tile:** cut-out on the left, uppercase title, one line, an arrow link.
- **Artist index:** a promo card, text tabs (Artists | Schedule) split by a rule, a search box, A–Z | By day, a row of boxed letters, then four columns of artist cards: a gradient tile with a rising sun over a horizon and the name in a white strip in wide capitals.
- **Set times:** serif day tabs with a rust underline, square outline chips for stages, a counter and "Only my plan", then one white card per stage with times, condensed names and a star.
- **Pass card:** a white card with an uppercase title, a description, two options each with an h4, a block with an olive rule on its left holding a note and price columns (label over price), then its button, and an "Additional information" row with a plus.
- **Camping card:** a cover square with a cut-out, an uppercase title with an outline "View availability" button on the right, text, a price and a "What to expect" row.
- **Presale:** an olive overview panel, numbered white step rows with a ringed numeral, and the form in a white card.
- **Field notes:** a feature row (cover and text), a square outline topic select, and white cards with a cover, a meta line, an uppercase title and an arrow link, all centered.
- **Forms:** uppercase wide labels above 48px fields with a 1px brown border and a 2px radius, a teal focus ring (marigold in dark), the error under the field and a green success panel that replaces the form.
- **FAQ:** two-column groups (serif h2 and a cut-out, then questions in Title Case with a plus); two blue help cards close the page.
- **Past posters:** a grid of small posters with the year in wide capitals and one line under each.
- **Footer:** see signature 7.

## Do and don't

- Do let the poster be the loudest thing on the home page, and open every other page with a panel. Don't put the stem rule under every headline.
- Do write h1 and h2 in the condensed serif, in Title Case, without a period. Do set every smaller title, label, menu item and button in wide uppercase sans.
- Do keep body copy in the blue-teal ink and leave green for titles. Don't set long text in green or espresso.
- Do use espresso and green-outline buttons, square. Don't make marigold, teal or pill-shaped buttons.
- Do keep one illustration per section column and let it sit beside the title. Don't scatter them like confetti or use them as icons in running text. Don't give them outlines, paper edges or drop shadows, and don't put noise on the page or the bands.
- Don't use emoji, icon fonts or neon. The template ships without photos; when the user supplies them, they go in panel frames, covers and artist tiles, never behind running text.

## Voice

Warm, plain and specific about the place and the hours. Speak to someone planning a trip: what time, how to get there, what to bring. Headlines are short labels in Title Case ("Camping Rules & Hours", "Still Looking for an Answer?"). Use real-sounding numbers ("every twenty minutes", "ten minutes from the stage"). No exclamation marks, no em dashes, no hype ("epic", "unforgettable", "the ultimate"), no lorem ipsum.
