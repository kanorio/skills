# Style guide: MoMA style

The look in one sentence: a huge black wordmark over a row of large bold links, one bright blue ticket button, a photograph that runs edge to edge, heavy black grotesque headlines in a wide left column, and flat blocks of poster color that give every exhibition its own color.

## Tokens

All values live as CSS custom properties on `:root` in `assets/template.html`, and as data in `tokens.json`. Change them there, never inline. Light is the default and follows the system setting; the dark theme is complete and sits behind the toggle.

| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--bg` (`background`) | white | near black | the page |
| `--surface` | very light gray | dark gray | the gray panel behind practical information (address, admission, hours), the gray filter bar, the ticket summary |
| `--surface-2` (`surface2`) | light gray | mid-dark gray | the gray button (Donate) |
| `--text` | near black | near white | every word, the wordmark, rules |
| `--text-muted` | mid gray | light gray | date lines under titles, secondary lines, the small side link in page heads, credits |
| `--hairline` | light gray | dark gray | 1px dividers between rows |
| `--border` | near black | near white | the 4px rule, 2 to 3px outlines on fields, options, checkboxes and outline buttons |
| `--ink` / `--ink-text` | black / white | white / black | the black button, pressed options |
| `--accent` / `--accent-text` (`accent`) | bright sky blue / black | the same | the Tickets button; also allowed as one band about free admission |
| `--lime`, `--coral`, `--mint`, `--yellow`, `--pink`, `--orange`, `--stone` (`tint*`) | poster colors and a light gray | slightly deeper | color tiles, always with black text: exhibitions, bands, membership cards, explore tiles, the notice bar |
| `--green` (`onView`) | mid green | light green | the "On view, Floor 5" line under works, nothing else |
| `--invert` | black | dark gray | the inverted block for the second location |
| `--error` | red | light red | form error text and the outline of an invalid field |
| `--footer` | charcoal | dark gray | the footer, which sets its own light-on-dark tokens |

Two color rules hold the style together:

1. **Blue means tickets.** The blue button is always the ticket action, with black text, and it is the only blue control on screen. The same blue may fill one band that invites people in for free (free evenings, a free-admission day); never links, tabs, icons or focus rings.
2. **Color comes in flat tiles with black text.** Each exhibition is given one tile color (or the light gray `stone`) and keeps it everywhere it appears: its row or tile in the list, the header of its own page, its caption in "More exhibitions". Bands, membership cards, explore tiles and the notice bar take colors from the same set. Put the `tinted` class on a tile and set `--tile` (`style="--tile: var(--mint)"`): it switches the text, focus ring and black button to work on color in both themes.

## Typography

Measured against the reference pages at 1440 wide: page titles about 60px, section titles 40px, card titles 30px, text 18px, all heavy except the text.

- One family: **Libre Franklin**, a variable Franklin-style grotesque from 100 to 900. Use it for everything.
- Wordmark: 850 weight, letter-spacing -0.045em, line-height 0.82, about 90px on desktop and 44px on phones. It is plain set type, not a drawn logo. The second location's name is set the same way at about 60px (`.small-mark`); the footer repeats it small, about 40px.
- Page titles (`--fs-display`): about 63px at 1440 and 36px on phones, 800 weight, letter-spacing -0.02em, line-height 1. One per view: the home "Welcome", every page title, the exhibition title in its color header.
- Section titles (`--fs-h2`): about 40px, 800, -0.02em. Card and event titles (`--fs-h3` and 20px): 800.
- Navigation and the bold lead line under page titles: 750 weight, 18 to 24px. The main navigation reads as part of the masthead.
- Text: 19px at 400, line-height 1.45. Small text is 15px. Ratio of page title to section title to text: about 3.3 to 2.1 to 1.
- Exhibition titles split in two: in list rows and tiles the main title at 24 to 32px with the rest as a small bold line under it; in the color header of the exhibition page the main title at page-title size and the rest at about 30px.
- Muted date lines are 750 weight in gray. Inside a color tile, dates and floors are 750 weight in black at the bottom of the tile.
- Italic only for artwork and film titles ("*Counting Rain*, 1966"). No all-caps, no letter-spaced labels, no serif.
- Headlines are names and short plain sentences without a full stop ("Exhibitions", "Events for everyone", "Free on Thursday evenings").

## Layout, spacing and radius

- Content sits in a 1184px column with a 16 to 48px gutter (`.wrap`). Full-width pieces: the notice bar, the hero photograph, the featured exhibition rows, the exhibition color header and its photograph, the gray filter bar, the gray panel, the inverted block, the exhibition rail (it starts at the column edge and runs off the right side), and the exhibition mosaic, which is wider than the column (1280px, about 80px from each edge at 1440).
- **The split.** Most sections are a 4:8 grid (`.split`): the H2, two lines of text and a bold arrow link on the left, the content on the right. Calendar days use it too: the short date at section-title size on the left, the events on the right.
- **The exhibition list.** The first two or three current exhibitions are full-width rows: a color block a third wide (title at the top, dates and floor at the bottom) beside a picture two thirds wide, about 384px tall, alternating sides. The rest sit in a three-column mosaic with no gaps: picture on top, the exhibition's color block with title and dates under it. Upcoming and recently closed shows are a plain three-column grid of picture, bold title and date, with normal gaps.
- **Page heads.** The page title, then a bold lead on the left and, when useful, a small gray link on the right on the same baseline ("What's on at Arlen Yard"). Membership is the exception: its page head is centered, like a campaign page.
- Sections are separated by space (64 to 120px). The 4px black rule appears under the home welcome block, above each booking step and above the first FAQ row; rows inside use 1px hairlines.
- Radius is 0 everywhere. No shadows.
- Under 1000px the splits stack and the header becomes one row; under 760px grids drop to two columns, featured rows stack and the mosaic becomes two columns, then one.

## Surfaces and depth

- White page, black type, gray panels, flat color tiles, one inverted black block. No borders around cards, no shadows, no blur, no gradients.
- The gray filter bar runs full width under the page head of searchable lists (events, collection) and holds the controls: outlined selects with bold text and a 3px border, a "From" day switch with arrows, a search field, square checkboxes.
- **The footer** is charcoal, not black. From the top: a row of bold links at navigation size with one small link on the right; two bold address blocks (each location, its address, and today's hours or "Free for everyone"); the newsletter field; then, at the bottom, the wordmark small, bold legal links, and the copyright in gray.

## Signature elements

These make the style recognizable. Every page keeps the first three; the home page shows most of the rest.

1. **The masthead.** A huge black wordmark on its own row at the top left. In the same row, top right: Membership with a chevron, the theme toggle, a gray Donate button and the blue Tickets button. Below, a row of large bold links (Visit, Exhibitions and events, Art and artists, Store, search). When the page scrolls, the wordmark row scrolls away, the navigation row sticks to the top, and Donate and Tickets move into it on the right. The current section is underlined with a 3px line. Booking pages use a slim header: the wordmark and the step line only.
2. **One blue button.** The ticket action is the only blue control on the page.
3. **The left-column headline.** Section titles sit in the left third, heavy and tight, with a short paragraph and a bold arrow link under them; the content fills the right two thirds.
4. **The full-bleed photograph.** The home view opens on one edge-to-edge picture with nothing on top of it. The welcome block (a page-title "Welcome", one bold line, today's hours and a black "Plan your visit" button) sits under it, followed by the 4px rule.
5. **Exhibition colors.** Every exhibition owns one flat color: its block in the list, its full-width header on its own page (title, subtitle, dates and floor in black), and its caption block wherever it is suggested.
6. **The exhibition rail.** On the home view, pictures of different shapes at one shared height, each keeping its proportions, in a row that scrolls sideways and bleeds off the right edge, with a bold title and a gray date line under each and two plain heavy arrows above.
7. **Poster bands and tiles.** Flat bands with a big black headline left and a paragraph plus an arrow link right, for offers and invitations; membership cards and explore tiles in the same colors.
8. **The notice bar and the inverted block.** A thin orange bar above the masthead for today's practical news, dismissible; a black block for the second location, with its name set like the wordmark.

## Components

- **Buttons:** `.btn-ink` (black), `.btn-gray` (gray), `.btn-ticket` (blue, the ticket action only), `.btn-line` (2px outline, fills black on hover), `.btn-white` (white, for the second action on a color tile and the footer's Subscribe). 44px tall (56px with `.btn-lg`), 16px side padding, 750 weight, square corners, sentence case.
- **Arrow link (`.more`):** bold text plus an arrow icon that moves 3px right on hover. The default way to say "see more".
- **Tabs (`.tab`):** bold words in gray; the active one turns black and gets a 3px underline, like the current page in the navigation. Used for short choices (collection medium, store category).
- **Filter bar (`.filterbar`):** a full-width gray band with outlined selects (bold, 3px border, chevron), a day switch with arrows, a search field and checkboxes, plus a count on the right.
- **Checkboxes:** 26px squares with a 2px black outline; checked fills with black inside a white inset.
- **Featured exhibition row (`.xpair`, `.xblock`):** color block a third wide and picture two thirds wide, the whole row a link.
- **Exhibition tile (`.xtile`, `.xcap`):** a 3:2 picture with the exhibition's color block under it, holding the title at the top and the dates at the bottom. Tiles sit edge to edge in `.mosaic`. Plain tiles (`.xtile.plain`) drop the color for upcoming and past shows.
- **Exhibition page:** a full-width color header (back link, page-title, subtitle, dates and floor), the full-bleed picture, then a split: on the left a bold "Exhibition" label, the place on one plain line, a gray credit line, arrow links (tickets, the exhibition book) and a small pink member card; on the right the text. Below, an "Events" split with the related events (title, kind, bold date, gray place), then "More exhibitions" as a mosaic.
- **Rail card (`.xcard`):** picture at the rail height, bold H3, gray date line.
- **Work (`.work`):** picture at its natural proportions, artist in bold and title in italic right under it, and "On view, Floor 5" in green when it is on display. The collection shows works small, five to a row, aligned at the top.
- **Calendar day (`.day`, `.ev`):** the short date ("Sat, Dec 5") at section-title size on the left; on the right, each event as a bold title, then the time in bold, the place and the kind on their own lines.
- **Info rows (`.rows`):** label on the left (bold, with a gray small line under it), value on the right (bold). Used for admission prices, hours (today's row is marked with a 4px bar and "Today") and contact details.
- **Booking:** a slim header with the step line (Tickets › Details and payment › Confirmation), a month grid where bookable days are outlined boxes and other days are plain gray numbers, time options as outlined boxes, 44px square steppers, and a gray summary panel with the running total and the submit button.
- **Fields:** bold small label above, a 52px field with a 2px black outline. The error line under each field reserves its height, so nothing moves when a message appears.
- **Membership cards (`.plan`):** four color cards side by side. Each has the level name large, the number of cardholders with person icons, the price as a short bold line ("$95 / year") with a small italic note, a bulleted list of benefits ("Everything in Dual, plus:"), and two buttons, a black Join and a white "Gift it". An admission-only pass follows, centered, with Join and an outline "Gift it".
- **FAQ:** rows between hairlines under a 4px rule, bold questions, a plus that turns into a cross.
- **Notice bar (`.notice`):** orange, small bold text with a megaphone icon and a close button.

## Do and don't

- Do keep the wordmark huge and plain at the top, and small at the bottom of the footer. Don't shrink the top one into a logo beside the navigation on desktop, or blow the footer one up.
- Do keep one blue button. Don't use the blue for links, tabs, icons or focus rings.
- Do let the hero photograph speak alone. Don't put text, buttons or a dark overlay on it.
- Do give each exhibition one color and keep it. Don't color tiles at random or put white text on them.
- Do put section titles on the left. Center only the membership page head and its admission-only pass.
- Do keep corners square and surfaces flat. Don't add rounded corners, shadows, gradients or glass.
- Don't put two bands next to each other, and keep the notice bar to one short sentence.
- Don't use emoji, icon fonts or more than one font family.

## Voice

Plain, warm and practical, like a good museum front desk. Say what is on, where, when and what it costs. Names for titles, real details in the copy (floors, times, prices, minutes on foot). Short sentences. No exclamation marks, no em dashes, no "immersive", "world-class" or "unmissable", no lorem ipsum.
