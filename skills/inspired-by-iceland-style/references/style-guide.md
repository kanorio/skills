# Style guide

The look in one sentence: a pale grey page ruled by thin column lines, where each part of the site owns a colour pair for its hero and its footer, giant bold grotesque headlines run over the photo below, and a narrow label column sits beside wide, plain text.

## Tokens

All values live as CSS custom properties on `:root` (light) and `[data-theme="dark"]` in `assets/template.html`, and as data in `tokens.json`. Change them there, never inline.

| Token | Light | Dark | Use |
|---|---|---|---|
| `--page` / `--card` | pale cool grey / near white | blue-black / one step up | the page / form cards, the success box, accordions, the newsletter card |
| `--ink` / `--muted` | deep navy / slate | near white / light grey | copy and headings on the page / dates, read times, notes, labels in forms |
| `--line` / `--line-strong` | faint grey-lilac / mid grey | dark hairline / mid grey | the column lines, triple rules and dividers / field borders and the timeline track |
| `--ultra` | saturated ultramarine | the same | the visitor tone field, primary buttons, focus ring in light |
| `--red` | warm signal red | the same | the business pop colour, red feature cards, the red bar, the timeline |
| `--navy`, `--forest`, `--maroon`, `--night` | deep fields | the same | the business, work, culture and events tone fields |
| `--lilac-grey`, `--mint`, `--lilac`, `--lime` | pale pop colours | the same | the giant type and marks on their tone field |
| `--ultra-t`, `--red-t`, `--forest-t`, `--maroon-t` | the field colour | lifted tints | the same colours used as text on the page, kept readable in dark |
| `--err` / `--ok` | red / green | lighter | inline errors / success notes |
| `--shadow` / `--overlay` | soft navy shadow | deeper | story cards only / the menu dialog |

### Tone pairs

A tone is a section's colour pair, set with `data-tone` on a view, and copied by the router onto the header, the footer and the menu. Each tone defines `--field` (the hero and footer fill), `--pop` (giant type on the field), `--on` (small text on the field), `--mark` (the small mark), `--hl` and `--hl2` (headings and accent text on the page), and `--btn` (buttons).

| Tone | Field | Pop | Used for |
|---|---|---|---|
| `sea` | ultramarine | lilac grey | home, visitors, stories, legal, 404 |
| `harbour` | navy | red | business, reasons, opportunities, contact |
| `moss` | forest | mint | work |
| `lime` | lime | ultramarine, with navy text | study |
| `berry` | maroon | lilac | culture |
| `flare` | red | white | the timeline and one-off campaigns |
| `night` | near black | lime | events; dark in both themes |

Colour has jobs. A tone pair fills only its hero, its footer and its feature cards; on the page the second colour appears as heading text, the label column and links. Never put two tone fields side by side, and never use a pop colour as a background behind body copy except the lime and lilac reading bands.

## Typography

- **Inter Tight** (variable weight) for everything: a tight, neutral grotesque that holds together at 160px and stays clear at 14px.
- `--t-mega` (48 to 160px, weight 700, line height 0.9, normal letter-spacing) for hub headlines that run over the photo below. Two or three short lines; the last line overlaps the photo by about a third of its height.
- `--t-xl` (44 to 128px, 700) for page titles on the page colour and the rail headings ("Notes from", "Keep reading"); `--t-l` (36 to 80px, 700) for section headings; `--t-m` (28 to 56px, 500 to 700) for big link lists, card titles and reasons; `--t-s` (22 to 32px) for label-column headings and small card titles.
- Body is 16 to 18px with a line height of about 1.45, at most 62 characters wide. Header links are 18px at 500 on desktop, easing down to 15px on tablets; the current page is underlined. The two-line wordmark is 17 to 20px bold.
- The home headline is the one exception: smaller (44 to 84px, 700), so the photo strip and the column links share the hero with it.
- The vertical line ("Visit Tarnholm") is set with `writing-mode: vertical-rl` and turned half a circle to read bottom to top, at `--t-m` and 700 in the pop colour.
- Huge numbers in stat rows use `--t-l` at 700 with the unit as a small superscript; timeline years use a thin 300 weight at `--t-mega` with tight letter-spacing (-0.04em), the only tracked type on the site.
- Sentence case everywhere. No uppercase labels, no letter-spaced captions.

## Spacing, layout and radius

- `--pad` (16 to 40px) is the page edge; `--lab` (132 to 288px) is the label column; `--x` is where wide content starts.
- `.split` is the core layout: a right-aligned label column, then the content. Below 760px the label sits above the content, left-aligned.
- `.ruled` draws four vertical lines across a section at fixed fractions of the content width, behind everything. Keep them visible through every light section; they disappear only on tone fields and photos.
- `hr.rule` is a 56px block of three horizontal lines that separates major sections.
- Sections breathe: 48 to 120px of vertical space, no boxed containers around sections.
- Radius is small: `--r-control` and `--r-card` 4px for buttons, fields, story cards and event cards; `--r-panel` 12px for the sector card and the map. No pills: filters are flat segments with 2px corners, the pressed one filled with the button colour.

## Surfaces and depth

The page is flat. Story cards in rails carry a soft shadow because they float over the headings around them; nothing else has one. Feature cards are flat fills (red, dark navy, or a photo with a dark gradient). Forms sit on `--card` with a hairline border. The menu dialog takes the tone field and fills the screen on phones.

## Signature elements

1. **Ruled paper.** Thin vertical column lines through every light section and triple horizontal rules between major parts.
2. **One tone pair per part.** Hero, footer and menu share the field; headings on the page take the second colour.
3. **Headline over the photo.** The giant headline on the tone field runs down into the full-width photo below it.
4. **Label column.** A narrow right-aligned column of small headings, notes and one button, beside wide text or big links.
5. **The story rail sandwich.** A huge heading, a row of portrait story cards with a tag and a read time, then a second huge heading that the cards half cover.
6. **Stat rows.** A thick line icon, an enormous number with a small superscript unit, and a short caption, alternating red and navy.
7. **Feature cards with one long arrow.** Flat red or dark cards, a big title top left, a short line bottom left and a long thin arrow bottom right.
8. **The footer wordmark.** Every footer is mostly a two-line wordmark at giant size on the tone field, with two small link columns, one changing fact and an operator line.
9. **The vertical line.** One short vertical line of text on the home hero, beside the photo strip.

## Components

- **Header** (`.site-head`): no background, absolute over the hero, wordmark in two short lines with the mark beside it, six 18px links, a theme toggle; `.on-page` swaps it to ink on views that open on the page colour.
- **Home hero** (`.hh`): six columns: a photo strip, the vertical line, the headline block and four column links (`.hh-col`) separated by faint field lines, each with a big word and a note that rises on hover and focus.
- **Hub hero** (`.hero-over`): tone field, crumbs, an intro line in the label column, the mega headline, then `.hero-img` pulled up underneath it.
- **Page hero** (`.hero-plain`): crumbs and an `--t-xl` title on the page colour, for reasons, opportunities, contact, stories and legal.
- **Feature card** (`.fcard`, `.dark`, `.red`, `.photo`): 4px corners, title top left, line bottom left, `.fc-arrow` bottom right; the arrow slides right on hover.
- **Story card** (`.sc`): portrait 1:2 in rails and 3:5 in the grid, photo, optional tag, title and read time at the bottom on a dark gradient.
- **Big links** (`.biglinks`, `.rows`): `--t-m` text links stacked with hairlines, each with an arrow in rows.
- **Seasons** (`.seg` and `.trio`): a row of flat segment buttons, the pressed one filled; three pictures below with short captions.
- **Map** (`.map`): a drawn outline with `.pin` buttons; the selected pin opens `.map-card`.
- **Sector card** (`.sector`): a 12px panel on the tone field with a dimmed photo, a tab row of sectors with icons, a panel with text and an arrow link.
- **Band** (`.band`): a tone field strip with a heading in the pop colour and a list of journey links with arrows.
- **Reasons** (`.reasons`): numbered `--t-m` statements with a paragraph each; **facts** (`.facts`): a definition list in two columns.
- **Sticky index** (`.opp-nav`, `.sched-nav`): a left column of links that stays in view and marks the current section.
- **People** (`.people`): portrait cards with name, role, email and phone.
- **Testimonials** (`.quotes`): mint slides with a big quote and a name, moved by dots.
- **Directory** (`.dir`): rows with a short code, a name and a line, filtered by `.seg` buttons.
- **Journal line** (`.ticker`): one line of the journal name repeating slowly across the page.
- **Timeline** (`.tl`): a sideways strip of years in thin red figures on a red line with dots, each with a title and a paragraph; arrows step it.
- **Event cards** (`.ecards`): photos with stacked dates in lime, city and a "next up" tag; **programme** (`.day`, `.slot`): a big date number and weekday, then slots with a thumbnail, a lime title and When and Where columns.
- **Forms** (`.form`, `.fld`, `.input`, `.err`, `.done`): labels above fields, 4px corners, errors in reserved space, a success box that takes focus.
- **Accordions** (`.acc`): native `<details>` with a plus that turns into a cross.
- **Footer** (`.site-foot`): tone field, `.fw` giant wordmark, `.foot-links`, `.fact` in the tone's accent (`--fact`: lime on ultramarine and forest, light red on navy, deep red on lime, mint on maroon, lilac on black, white on red), `.run`.

## Do and don't

- Do keep the column lines visible; they are what makes the page feel measured.
- Do let the giant headline overlap the photo; do not shrink it to fit above.
- Do give every part of the site one pair and stick to it from hero to footer.
- Do keep body copy plain ink on the page colour and the pop colours for type.
- Don't add gradients, glass, rounded pills on buttons or drop shadows outside story cards.
- Don't put flags, coats of arms or real national symbols anywhere.
- Don't set headlines in all caps or with added letter-spacing.
- Don't mix two tone fields on one screen except the footer of the previous section's tone, which never happens within a view.

## Voice

Plain, warm and a little proud. Short sentences, real numbers, one idea per line. Headlines are short statements ("Land, heat and a deep harbour", "Made by hand, sung out loud"), never slogans with exclamation marks. Labels say what is behind them ("Browse the schools", "Send question", "Register"). Facts in the footer are specific and true ("212 choirs and nine traffic lights"). Speak to the reader as "you" and of the place by name, never as "we" boasting.
