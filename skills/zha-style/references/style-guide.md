# Style guide

The look in one sentence: a black page like a darkened gallery, a wordmark in the corner, every main page opening on a building photograph that fills the screen with a giant white title across its bottom edge, a cool patina gradient on one opening statement, frosted "Watch now" discs on film thumbnails, and hairline grids instead of boxes, so the site feels like walking out of a dark room into a building that curves.

## Tokens

All values live as CSS custom properties on `:root` in `assets/template.html`, and as data in `tokens.json`. Change them there, never inline.

| Token | Black (default) | White | Use |
|---|---|---|---|
| `--bg` | almost pure black | white | the page, the header once scrolled, the menu |
| `--surface` / `--surface-2` | charcoal / a step lighter | pale grey / light grey | panels, the directory search box, success panels / hover on rows |
| `--text` / `--text-muted` | white / grey | near-black / mid grey | headings and body / ledes, descriptions, labels, meta lines |
| `--border` | dark grey | pale grey | every hairline: grid cells, rows, fields |
| `--pill` | mid grey | mid grey | the outline of tag pills and filter boxes |
| `--patina-a` / `--patina-b` | cool teal-blue / sea green | deeper teal / deeper green | the gradient across one opening statement per page, and the middle of the button sweep |
| `--sweep` | light green | light green | the first colour of the button hover sweep |
| `--accent` / `--accent-text` | patina green / black | deep teal / white | the dot before "Received", the current number in the menu; never a fill |
| `--button` / `--button-text` | white / black | black / white | solid buttons at rest: the text colour, never the accent |
| `--error` | soft red | red | field errors only |
| `--photo` | near-black | light grey | behind every picture while it loads |
| `--on-photo` | white | white | words, buttons and controls on photographs, in both themes |

The page is black by default and does not follow the system setting; the white theme appears only after the toggle and is remembered. Heroes, photo bands, films, the project's tinted panel, the factbar and the footer card keep white type in both themes.

## Typography

- One family, **Hanken Grotesk** (an open neo-grotesque), at regular weight 400 for everything, 300 for the wordmark. No bold anywhere.
- Everything is tracked slightly tight: about -0.025em on headings and body, -0.02em on small capitals. There is no positive letter-spacing in this style.
- The **giant title** (`.giant`, `--display`) is 400, about 120px at 1440 wide and 52px on phones, line-height 0.9. It sits at the bottom left of every hero and wraps naturally: the home headline (one or two wide lines) and the single page name on inner pages ("Projects", "People", "News").
- Detail titles (`.dtitle`, project names and article headlines) are 36 to 64px. Section headings are 48px (`--h2`). The opening split uses 36px on both sides (`--h2s`): a white title on the left, the patina statement on the right. Large quotes are 32 to 56px.
- Ledes are 18 to 24px with line-height 1.17, in grey. Long text (`.prose`) is 20px with line-height 1.4; other body text 16px. Card descriptions are 14px, three lines at most.
- Small capitals do the labelling: navigation, buttons and filter boxes at 14px, eyebrows, crumbs and footer links at 11 to 12px, tag pills at 10px. Section labels in the left column of a split (`.label`) are 16px in sentence case.
- The wordmark is live text in capitals, weight 300, about 28px in the header and up to 44px in the footer card.

## Spacing, layout and radius

- Full width with a fluid gutter (16 to 40px) and a 1760px cap. Sections take 72 to 140px of vertical space.
- The **split** is the grid of every section: a label (or the 36px opening title) in the left third, the heading or statement with a grey lede in the right two thirds. Long text sits in a column that starts at the left third (`.text-col`) or hugs the right edge.
- Grids run edge to edge across the page: four columns of cells divided by 1px hairlines, two on tablets, one (people: three) on phones.
- Radius: grid pictures, cards and filter boxes are square (filters 2px); buttons 4px; films, panels, thumbnails, the factbar and the footer card 8px; tag pills fully round.

## Surfaces and depth

- Black, charcoal and photographs. No shadows on cards, no borders around cards: hairlines between cells do the structure.
- Gradients have four jobs only: the dark scrim on a photograph that carries words; the patina on one opening statement; the tinted panel under a project name (two hues taken from the project's picture, dark in the middle); and the colour sweep inside a button on hover.
- Frosted glass (translucent white or black, a blur behind, a thin light rim) is reserved for controls that sit on photographs: the watch disc, the round arrows of sliders, pause buttons, and the project factbar with its panels.

## Signature elements

These make the style recognisable. Home uses all of the first six; every inner page keeps at least three.

1. **The giant white title across the bottom of a full-bleed photograph.** Home opens on 100svh, every list and content page on about 92svh, with the page name alone in white at the bottom left under a clear header.
2. **Label left, statement right.** Every section opens with the split; on home and content pages (practice, careers) the first one carries the patina statement. Articles and project pages have none.
3. **Watch now.** A frosted round disc that names the film, on a thumbnail inset into a video band or on a wide picture. Pressed, it opens the player. Large "Video" bands play muted stills on their own, with a pause button.
4. **Hairline grids.** Expertise cells, project and news cards, people: edge to edge, divided by 1px lines, each cell a picture, a title with an arrow, and (for cards) three grey lines and outline tag pills at the bottom.
5. **Dropdown filter boxes.** Outlined rectangles in small capitals with a chevron, then "Clear all" underlined and a count ("13 projects"), and "Show more" centred under the grid.
6. **Peeking news carousel with round arrows.** Slides 86% wide with neighbours at both edges, a meta line under a hairline (a white pill, `01 / 05`, subject and date) and 88px round arrows straddling the slide edges.
7. **Project detail.** A picture band at the top, then the name on a tinted panel with the summary to the right and place, years and client along the bottom, a "Share" link; a numbered picture slider; text from the left third; an off-set pair of pictures; a large quote; a wide picture with the watch disc; and a frosted factbar fixed at the bottom ("Key facts +", "Team +", "Credits +").
8. **Crumbs and the photo footer.** A small "Home / Projects / Name" trail above a rounded photo card that holds the wordmark, four links, one paragraph of small print and a hairline.

## Components

- **Header:** sticky, 64px. Clear with white text over the first picture (a soft dark gradient at the very top), translucent black with a blur once the page moves. While scrolling down the links and tools fade away and only the wordmark stays; scrolling up brings them back. A hairline separates the links from search and the theme toggle; when the links do not fit (`fitNav()` adds `.compact`), the menu button takes their place.
- **Menu:** a full-screen `<dialog>` in the page colour: huge numbered links with hairlines between, the studio cities below.
- **Search:** a `<dialog>` sheet on the surface colour with one large input ("Enter to search"); results come from the project cards, expertise cells and news cards already on the page.
- **Hero:** `.hero` (home, with a slow drift and a frosted pause button) and `.hero.hero-sub` (every list and content page).
- **Detail hero:** `.dhero` with `.dhero-img` (46svh) and `.dhero-panel` (`.tint` on projects, the page colour on articles).
- **Films:** `.film.ambient` bands (rounded, 8px in from the page edges, "Video" tag, pause button); `.thumb[data-watch]` with the disc; `#player`, a dialog with the stills, chapter lines and captions.
- **Buttons:** rectangles, 50px tall, 24px side padding, 4px corners, 14px small capitals and a small arrow. Solid in the text colour with a faint rim, or outlined (`.ghost`). On hover a gradient sweeps through them, light green, then teal, ending in the opposite colour.
- **Filters:** `.filters` with `.select` boxes (and a full-width `.dsearch` box for directories), `.filter-meta` with `.clear` and `.count`, `.empty` and `.show-more`.
- **Cards:** `.cards > .card` (`.big` spans two columns and two rows, `.wide` two columns): picture 16:7.5, title with arrow, `.cdesc`, `.tags` of `.pill`s.
- **People:** `.people` grid (six columns, three on phones) of `.portrait` tiles in black and white, the name on two lines with an arrow.
- **Slider:** `.slider` with slides 78% wide, a frosted round arrow on the right, a credit pill on each picture and numbered dots ("01 02 03").
- **Quote, pair, panel, photo band:** `.quote` (large text, a hanging open quote, name and role in small type); `.pair` (a small portrait picture offset low on the left, a large one on the right, optionally with an `.over-card` title, text and button); `.panel` (charcoal, 8px corners, text low on one side, picture on the other); `.photo-band` (full-bleed darkened picture, label high, heading low, buttons, an inset thumbnail).
- **Forms:** underline fields, small-capital labels with an asterisk, grey placeholders, errors floating under the field (the submit never moves), a character counter on long text, one solid "Submit" and a success panel.
- **Crumbs and footer:** `#crumbs`, then `.foot-card`.

## Do and don't

- Do open every main page with one photograph and the page name low and large. Don't centre it, box it or replace it with a text header.
- Do keep the interface black, white and grey at rest; colour appears in at most one patina statement per page, in the project's tinted panel and in the button sweep on hover. Don't colour headings, chips or backgrounds.
- Do draw structure with hairlines and keep grid pictures square. Don't add shadows or borders around cards.
- Do use dropdown boxes for filtering lists. Don't use pill-shaped filter chips; pills are only for tags on cards.
- Do keep photographs of buildings, interiors, models and landscapes in one light; people appear as black-and-white studio portraits on the people page.
- Do let "Video" bands play muted on their own with a pause button, and open full films only from the watch disc. Don't play sound, and don't autoplay the full film.
- Don't use emoji, icon fonts, bold weights, positive letter-spacing or a second typeface.

## Voice

Calm, precise and spatial, like an architect describing a building to a client on site. Present tense, first person plural, physical verbs: rise, fold, step back, bend, span. Name the material and the move ("a roof that folds down to the water"), give one fact, stop. Page names are one or two words; headings are two to eight. No superlatives, no "iconic", "world-class" or "award-winning", no exclamation marks. Placeholders stay visibly placeholders ("Placeholder:" in text, the word "Placeholder" in facts).
