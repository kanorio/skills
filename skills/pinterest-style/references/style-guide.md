# Style guide

The look in one sentence: a white page with a wall of pictures at their own ratios in tight columns, every corner rounded, a warm grey pill search, 16px-rounded grey buttons and chips, soft tints taken from the pictures, one red for Save, and heavy headings at modest sizes that stay out of the pictures' way.

## Tokens

All values live as CSS custom properties on `:root` in `assets/template.html`, and as data in `tokens.json`. Change them there, never inline.

| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--bg` | white | warm near-black (never `#000`) | the page; pictures carry the colour |
| `--surface` / `--surface-hover` | warm grey / a step darker | dark grey / a step lighter | the search pill, chips, secondary buttons, the filter button, note numbers |
| `--surface-2` | warm off-white | a step above the page | the home band, feature panels, the explore collage panel, the mark tile, people cards |
| `--raised` | white | a step above the page | the close-up card, form cards, menus, the search suggestions |
| `--text` / `--text-muted` | plum-black / warm grey | warm white / soft grey | headings, body and leads / meta lines, counts, handles |
| `--border`, `--field` | pale grey, mid grey | dark grey, mid grey | hairlines (FAQ, footer); 1px field outlines |
| `--accent` / `--accent-text` / `--accent-hover` | red / white / deeper red | the same red | Save, the one main button per screen, Follow, the mark and wordmark |
| `--ink` / `--ink-text` | plum-black / white | warm white / near-black | chosen chips and "+" chips, Saved, Following, the current nav link, the toast |
| `--tint-sage`, `--tint-clay`, `--tint-butter`, `--tint-sky`, `--tint-rose`, `--tint-oat` | pale tints | deep muted tints | the secondary palette, taken from the pictures (below) |
| `--scrim` | black at 32% | black at 42% | over a picture while you point at it |
| `--error` | deep red | soft red | field errors only |
| `--focus` | blue | light blue | the focus ring: the only other hue, and it is functional |
| `--photo` | warm grey | dark grey | behind a picture that has no tone |

**The red** means "do it": Save, Subscribe, Start exploring, Follow. Never use it for text links, headings, tags or backgrounds larger than a button.

**The tints** are the second palette, and they come from the pictures. Every idea in `IDEAS` names the tint closest to its picture's main colour (`tone`: `sage`, `clay`, `butter`, `sky`, `rose` or `oat`), and an element with `data-tone` picks it up as `--tone`. Tints appear in four places only: behind a picture while it loads, on the search refinement chips (a thumbnail with its own tint), behind the interest tiles, and behind the topic banner while its picture loads. Buttons, nav and the "+" chips stay grey; the red stays the only accent. With the user's own photographs, pick each tone by eye from the photograph, or keep the six tints and change their hues to the brand's set.

## Typography

- One family: **Plus Jakarta Sans**, an open geometric grotesque, variable from 200 to 800. No second family.
- Headings are heavy but not big. Display (`.display`) 36 to 48px at 800, letter-spacing -0.012em, line-height 1.08: the home and explore headlines, About, the sign-up stage and the 404. H1 (`.h1`) 28 to 36px at 700, -0.014em: category, board, sub-topic and list pages. `.h1.sm` is 28px for the close-up and profile names. H2 (`.h2`) 22 to 28px at 700 for sections; `.h2.heavy` is the home section size (36px at 800). H3 20px at 700 ("2 comments", "What makes it work"). Sentence case, `text-wrap: balance`, never uppercase.
- Body 16px at 400, line-height 1.5, in the text colour. Leads (`.lead`) 16 to 20px, also in the text colour, not grey.
- Small things: tile titles 14px at 600 (two lines at most); board titles 16px at 700; buttons and tabs 16px at 600; chips 16px at 500. Meta lines (counts, "6 ideas · 2 sections · 3d", handles) are 12 to 14px in the muted colour. The small tag (`.tag`, "Explore") is 12px at 600 on grey with 8px corners.
- The wordmark is live text: lowercase, 800, letter-spacing -0.05em, in red, beside the round mark.

## Spacing, layout and radius

- Listing walls (search, boards, profiles, saved, related ideas) run nearly edge to edge (`.edge`, a 12 to 32px gutter). Home, the explore hub, topic and sub-topic pages keep the 1240px reading column (`.wrap`) for the wall too.
- The wall has 16px between columns and between pictures (10px on phones); a titled wall leaves 24px. A short wall keeps its column width and starts at the left column. Columns are at least 220px wide (140px on phones, always two); up to seven.
- Sections are close together (48 to 88px, `--sec`). On listing pages the wall starts on the first screen; home and the explore hub may open with a headline and collage first, with the wall at the bottom of the first screen.
- Radius: 16px on buttons, chips, choice chips, the board picker, pictures, cards and covers; 12px on form fields; 20px on the picture inside the close-up and on the mark tile; 32px on large panels (the close-up card, form cards, the cropped home wall, feature panels, profile and board covers, the search suggestions). The search field and avatars are fully round. Nothing is square, except the hairline rows of the FAQ.

## Surfaces and depth

- The page is flat white. Pictures have no border and no shadow; the rounded corner is the frame.
- Only things that float get a shadow: the close-up card and form cards (`--shadow-card`), menus, the search suggestions and the toast (`--shadow-overlay`). In dark mode cards trade the shadow for a 1px border.
- Grey is the fill for buttons and plain chips; a chosen chip turns ink, not red. The tinted refinement chips are the one coloured control, and they take their colour from their own thumbnail.
- The footer is black with white type in both themes (the token block on `.site-footer` sets it; add `.light` for a light footer).

## Signature elements

These make the style recognizable. Home uses most of them; every other view keeps at least four.

1. **The wall.** Pictures at their natural ratios in tight columns, so the bottoms never line up. Without JavaScript it is CSS columns; the script deals tiles into the shortest column, left to right. Walls show pictures only; a titled wall (`.wall--titled`, a person's own ideas) adds the title and the name.
2. **Rounded everything, at three sizes.** 16px on controls and pictures, 32px on panels and covers, fully round search and avatars.
3. **The grey pill search across the header**, with popular searches and interest tiles that drop down on focus.
4. **Tints from the pictures.** Placeholders, refinement chips and interest tiles share the colour of their picture.
5. **The Save button that appears on hover**: a red 16px-rounded button in the corner of the picture over a light scrim. It turns into an ink "Saved", and a toast confirms the board.
6. **Boards**: a cover of three pictures (one large, two stacked, 2px apart), a 16px title and "N ideas · N sections · 3d".
7. **Words left, cover right**: profile and board pages open with the text on the left and a 32px-rounded cover with a share button on the right.
8. **The close-up**: one card with the picture beside its details, and related ideas flowing up the right-hand column and around the card.
9. **One red.** Save and the main button only.

## Components

- **Header:** sticky white bar: the red mark and wordmark, three nav links (the current one an ink pill), the search pill filling the middle, a small red "Subscribe", the Saved icon with an ink count badge, the theme toggle. It never wraps: below 900px, or whenever it does not fit (`fitNav()` adds `.compact`), the links and Subscribe move into `#menu`, a side sheet. On phones the header keeps the mark, the wordmark, the red Subscribe and the theme toggle; the search pill opens as a second row from the tab bar (and stays open on search results).
- **Phone tab bar:** `.tabnav`, fixed to the bottom below 600px: Home, Search, Boards, Saved (with the count) and More (the menu sheet), icon over a small label, the current one in the text colour. The page keeps 72px at the bottom so the footer is never hidden.
- **Category tabs:** `#catbar`, a row of plain words under the header on the explore hub and topic pages; the open one is underlined in ink. It scrolls sideways on phones.
- **Search:** `.search` with the icon inside the pill, a clear button, and `#suggest` (popular searches as chips, four interest tiles). Enter searches; Escape closes.
- **Search results:** no visible title. A square grey filter button (`.icon-btn.sq`, a menu with "All ideas" and "Boards") and a row of refinement chips (`.rchip`: thumbnail flush left, label, the thumbnail's tint) sit straight above the wall.
- **Topic page:** a 16px-rounded banner filled by one of the category's pictures under a 30% scrim, with a grey tag, a white centred H1 (36px, 700) and one line (the tint shows only while the picture loads); then "Explore … boards" with See more, "Related interests" as interest tiles (`.cat-tile`, 2:1, the word over the picture) and "Ideas like this".
- **Sub-topic page:** a start-aligned H1 with a "⋯" menu, the "+" chips that add words (only here), then the wall whose first row is cropped to one height (`data-lead`).
- **Tile:** `.tile` > `.tile-media` (the picture link named by the idea's title, an optional white label such as "24 h" top left, the Save button). Nothing under the picture. In a titled wall (`.wall--titled`, used for a person's own ideas, where the author matters) a two-line title link and the person (initials avatar and name) follow. The whole picture is a link to the close-up.
- **Close-up:** one 32px card, the picture on the left in a 20px frame with a round back button; on the right a tool row (like, share, "⋯") beside the board picker and red Save, the source link underlined, the H1, the description, three numbered notes, the person with a Follow button, comments (a reader's made-it photo can sit under a comment) and a comment field. Related ideas take the column to the right of the card and continue under it.
- **Board card:** `.board` with `.cover` (a 3:2 cover, one picture over two thirds and two stacked), title and "N ideas · N sections · 3d".
- **Board and profile pages:** `.page-hero`: words on the left (H1, a meta line, the description, "By" with the avatar, red Follow; on profiles a 120px avatar beside the name and handle, counts in bold), a 16:9 cover on the right with a share button on it. On phones the cover runs edge to edge on top and the profile avatar overlaps its lower edge.
- **Home band:** `.band-full`, the off-white full-width band with a centred heavy heading, a line, the wall cropped inside a 32px frame (`.wall-crop`) and a grey "See more ideas".
- **Feature rows:** `.feature`, a 32px off-white panel with two overlapping pictures beside an H2, a line and a red button, alternating sides.
- **Sign-up stage:** `.stage`, a dimmed wall of pictures behind a white headline and a white 32px card with the mark in a 20px tile, the form and a full-width red button. Home ends with a short one (email only) right above the footer; the letter page holds the full form.
- **Forms:** a raised card; labels above 52px fields with a 1px outline and 12px corners; choice chips (`.opt`) for checkboxes and radios; errors float under the field; one red submit; the success panel replaces the form with a red tick and repeats the details.
- **FAQ:** hairline rows with a plus that turns into a cross.
- **Toast:** an ink bar at the bottom with the saved picture, "Saved to <board>" and a View button.
- **Footer:** black, the wordmark and one line, two link lists, the letter signup with a field and a red button, the legal line.

## Do and don't

- Do keep pictures at their own ratios. Don't crop the wall to a uniform grid; uniform crops belong to board covers, collages, interest tiles and the first row of a sub-topic page.
- Do round every corner at the three sizes. Don't make buttons and chips full pills; only the search field and avatars are round.
- Do use red only for Save and the main action. Don't colour links, tags or headings red.
- Do take the second palette from the pictures. Don't invent unrelated accent colours or tint buttons.
- Do start listing pages with the wall. Don't put a tall hero above search results, boards or profiles.
- Do show the Save button on hover and focus. Don't add captions or icons on pictures in the wall; the small white label (a time, a count) top left is the one overlay.
- Don't use illustrations, emoji, icon fonts, gradients or glass. Words sit on pictures only on interest tiles, the topic banner and the sign-up stage.

## Voice

Friendly, practical and short, like a friend who has made the thing: "Leave 30 cm between boards so a jug fits." Titles say what is in the picture ("Plum and almond tart"), not what it means. Notes give numbers, orders and the mistake to avoid. No hype ("stunning", "must-have", "aesthetic", "inspo"), no exclamation marks, no follower counts or popularity claims the brief does not supply.
