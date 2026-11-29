# Style guide

The look in one sentence: a warm limewash page, small regular-weight serif titles centred above wide photographs, tiny tracked capitals on cards, square charcoal and outlined buttons, words with a thin underline, and hairlines instead of boxes, so the site feels like a quiet house rather than a brochure.

## Tokens

All values live as CSS custom properties on `:root` in `assets/template.html`, and as data in `tokens.json`. Change them there, never inline.

| Token | Limewash (default) | Evening | Use |
|---|---|---|---|
| `--bg` | warm limewash white | warm near-black (never `#000`) | the page |
| `--surface` | paper, a step lighter | a step lighter than the page | feature bands, the menu's side panel |
| `--surface-2` | stone, a step darker | a step lighter still | quiet bands ("Getting here") |
| `--surface-3` | white | a step lighter than the page | the footer, card bodies under pictures, booking boxes, the menu |
| `--text` / `--text-muted` | warm charcoal / warm grey | limewash / soft limewash | headings, body and eyebrows / captions, footer links, the inactive menu items |
| `--border` | pale stone | dark stone | every hairline: lists, rows, fields, the property row |
| `--line` | charcoal | limewash | underlines, outlined buttons, booking box edges, the progress line |
| `--accent` / `--accent-text` | charcoal / limewash | limewash / warm black | solid buttons, the booking summary head |
| `--bar` | soft charcoal grey | dark grey | the phone's fixed Reserve bar |
| `--error` | muted clay | soft clay | field errors only |
| `--photo`, `--photo-filter` | stone, none | dark stone, slightly dimmed | behind pictures while they load, and the sea on the map |

There is no brand colour. The palette is limewash, paper, stone, white and charcoal; colour comes only from the photographs. If a brand insists on a colour, use it for nothing larger than the wordmark or a single small mark.

## Typography

- Two families. **Cormorant Garamond** (a fine, high-contrast serif with true italics) sets everything you read: titles, headings, body, captions, quotes and the property name. **Mulish** (a plain, open sans) sets the things you press or scan: the wordmark, navigation, menu links, text links, buttons, tabs, eyebrows, field labels and footer links.
- Titles are small and regular, never light and never bold. Page titles (H1) and section titles (H2) share one size, 38px on desktop and 29px on phones, at weight 500 (Cormorant runs light, so 500 reads like a regular text weight) with +0.02em tracking. H3 on cards is 23px. The display size (up to 84px, weight 400) is used once on the whole site: the title of a feature article. Never put display type on the home page or over a picture.
- Body copy is the serif at 17px, weight 500, line-height 1.62, tracked +0.02em: small words beside large pictures. Lists, captions and footer text are 15px.
- Eyebrows (`.eyebrow`) are Mulish 10.5px, uppercase, tracked 0.2em, in the same charcoal as the text. They sit above card titles and feature blocks ("Wellness", "Featured experience", "Place | October 2026"); page titles and centred section titles have none.
- Text links (`.tlink`) are Mulish 13px tracked 0.06em with a 1px underline the full width of the words.
- The property name in the second header row and the footer is the serif in tracked capitals (`.prop`, `.foot-name`).
- The wordmark is live text: Mulish 300, uppercase, tracked 0.32em.

## Spacing, layout and radius

- The page is almost full width: a 24px gutter on every screen and a 1600px ceiling. Sections have 72 to 128px of space above and below (`--sec`).
- Inner pages share one skeleton: a centred title, an optional row of sub-tabs, a wide 2:1 picture, a centred introduction of two or three sentences with one text link, then picture modules that swap sides down the page, a two-column hairline list, a sideways rail of related things and an action row between two hairlines.
- Picture modules carry the asymmetry: two pictures beside a text column (`.mod`, three equal columns), or one picture over two thirds with a text column (`.split`). The next module mirrors the last. Text columns start at the top and end with a hairline and the action at the bottom.
- Centre the page title, the introduction, section titles over lists and rails, the progress line and the gallery controls. Keep body text left-aligned everywhere else.
- Radius is 0 everywhere: pictures, cards, fields, buttons and booking boxes. The only round things are the booking step dots (`swatch`).

## Surfaces and depth

- The page is flat limewash. Depth comes from whitespace and hairlines, never from shadows.
- Bands change the ground in three steps: paper (`.paper`) for a band of featured cards, stone (`.stone`) for "Getting here", and white for the footer and for the bodies of cards in a rail (`.sheet`).
- No gradients, no glass, no blur. The menu dims the page behind it; nothing else overlays anything. Text never sits on a picture.

## Signature elements

These make the style recognisable. Home uses all of them; every other view keeps at least four.

1. **The two-row header.** "Menu" with a three-line icon on the left, the spaced sans wordmark in the centre, an underlined control and a square charcoal "Reserve" on the right; below it, a hairline row with the property name in tracked serif capitals and the property's own pages, the current one underlined. It shrinks a little once the page scrolls.
2. **Small serif titles centred over wide photographs.** One size for page and section titles, regular weight, with the picture doing the talking.
3. **Two pictures beside a text column.** The three-column module, mirrored down the page, with a hairline and an underlined action at the foot of the text.
4. **Square buttons in three ranks.** Solid charcoal for Reserve, Sign up and the booking step; outlined 1px for Check availability, Make an enquiry and Contact us; underlined words for Discover more.
5. **Hairline lists and rails.** "All stays include" in two columns of hairline rows, and rails of cards that scroll sideways above a centred progress line.
6. **The phone's Reserve bar.** A full-width soft charcoal button fixed to the bottom of the screen on phones.

## Components

- **Header:** `.bar` (Menu, wordmark, theme control, Reserve; a magnifier beside Menu only when the site has search) and `.subnav` (property name and up to ten links). `fitNav()` hides the property row whenever its links do not fit on one line, and it is hidden below 1100px; the menu then carries everything. On phones the bar is the icon, the wordmark and the theme icon.
- **Menu:** `#menu`, a `<dialog>` drawer from the left. A white column with the wordmark and plain sans links at 24px, in two groups; items with an arrow open a second column of links behind a vertical hairline and grey out their siblings. A paper panel on the right holds the close button, one "New and noteworthy" feature card and two outlined buttons. On phones the drawer is full screen with the close button and wordmark over a hairline.
- **Reserve bar:** `.reserve-bar`, phones only, fixed to the bottom, with the page colour around the button.
- **Hero:** one picture across the page, nothing on it. Below it: a centred eyebrow, the property name as H1, and a short centred paragraph.
- **Photo strip:** `.strip`, pictures of different shapes (landscape, portrait, square) on one centred line, scrolled to the middle, with the progress line.
- **Sub-tabs:** `.subtabs`, small sans words centred under the title; the chosen one underlined. They filter lists, switch tabs or jump to sections.
- **Card:** picture, eyebrow, H3, one or two lines, "Discover more". In rails the picture can sit on a white body with centred text (`.sheet`).
- **Pavilion card:** `.cards3`, three equal columns: a small slider with two thin arrows under the picture's right edge, the kind as an eyebrow, the name, one line, an outlined "Check availability" and an underlined "Discover more".
- **Slider:** `[data-slides]`, a track that scrolls by touch, a caption in tracked serif capitals on the left, "1/4" and two arrows on the right.
- **Hairline list:** `.incl`, a centred H2 and two columns of 15px rows with a hairline above each.
- **Fold rows:** `.fold`, `<details>` between hairlines with a thin plus on the left that loses its vertical stroke when open. Used for opening hours, sample menus and questions.
- **Action row:** `.action-row`, a centred block between two hairlines: H2, one sentence, an outlined button. `.info-row` is the same frame with a title and a bulleted list.
- **Rail:** `[data-rail-wrap]` holds the `.rail` and its `.progress`. Rails run off the right edge of the page, scroll by touch, trackpad or mouse drag, and show 2.6 cards on desktop; cards that are not wholly in view, like the half-shown one at the edge, fade to 0.4 until they scroll in. The photo strip does the same. `.rail-split` puts a title and a sentence in the left third.
- **Gallery:** "Grid" and "Single" with their icons; the grid is three columns of mixed shapes, "Single" one picture per row with its caption.
- **Booking:** `.steps` (four numbered dots on a line), a white box with a charcoal edge for the current step, and a side column with the dark-headed Arrival and Departure summary and boxed selects. One submit button reads "Continue" until the last step.
- **Forms:** tracked labels above fields that are a single hairline; errors float under the field in small clay text; the success panel replaces the form and repeats the details.
- **Footer:** white. The property name, address, telephone and email with "Get directions"; a hairline; "Letters" with a field and a solid "Sign up"; a hairline; "More information" with quiet sans links and an outlined "Contact us" beside three columns of links; a hairline; the wordmark, an optional "Follow us on" with thin line icons, the copyright and the legal links.

## Do and don't

- Do centre titles and introductions and let the pictures be wide. Don't set titles large or light, and don't put display type on the home page.
- Do use the three button ranks: solid for reserving and signing up, outlined for second actions, underlined words for going further. Don't use pills, rounded corners, shadows or coloured buttons.
- Do put eyebrows on cards and feature blocks. Don't put them over every heading.
- Do keep photographs unframed and square-cornered. Don't put text, gradients or logos over them.
- Do keep colour in the pictures. Don't add accent colours, badges, ratings or price tags.
- Do use a muted, text-free hero video when the user has footage. Don't autoplay sound, add controls over the picture, or auto-advance carousels.
- Don't use emoji, icon fonts or parallax.

## Voice

Calm, sparse and sensory, like a host who does not need to persuade. Describe what is there (cedar floors, a stone bath, the tide) and what happens (we meet every train). Short sentences, few adjectives, no superlatives, no exclamation marks and no hype ("luxury", "world-class", "unparalleled", "curated", "experience the"). Prices and rates are often "on enquiry"; times and distances are exact. Button words are plain verbs: Reserve, Check availability, Make an enquiry, Discover more.
