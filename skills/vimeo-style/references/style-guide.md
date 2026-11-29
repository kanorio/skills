# Style guide: Vimeo style

The look in one sentence: a soft white page, a monospace eyebrow over a large, calm sans headline, bright cyan buttons that end in an arrow, a rounded full-width video stage with its own player bar, grey rounded panels that frame stills and interface shots, one near-black band of player cards with solid buttons, line-icon audience lists, a curated grid of rounded 16:9 thumbnails with chips under a short dark collage banner, a dark theater for each film, and on phones a floating dock at the bottom.

## Tokens

All values live as CSS custom properties on `:root` (light) and `:root[data-theme="dark"]` in `assets/template.html`, and as data in `tokens.json`. Change them there, never inline.

| Token | Light | Dark | Use |
|---|---|---|---|
| `--bg` | soft white with a cool tint | near-black slate | the page |
| `--surface` | white | one step lighter | plan cards, the form card, inputs, header menus |
| `--panel` / `--panel-2` | pale grey-blue / one step darker | dark slate / lighter slate | rounded panels, open FAQ rows, the faint closing kites / chips, grey buttons, the billing track |
| `--text` / `--muted` | near-black / slate | near-white / grey | headings and body / leads, meta, footer links |
| `--border` | pale hairline | dark hairline | inputs, plan cards, dividers |
| `--accent` / `--accent-hover` / `--accent-text` | bright cyan / a deeper cyan / dark navy | the same cyan / the same / near-black | the main button of each area, the dock tile, the player's play button and progress, badges ("Most booked", "Save 15%") |
| `--link` | deep sky blue | light cyan | inline text links (cyan is too light for text on white) |
| `--band` / `--band-2` | neutral charcoal / one step lighter | almost black / one step lighter | the dark band and its player cards |
| `--on-band` / `--on-band-muted` | white / grey | the same | text inside the band |
| `--foot` | a touch brighter than the page | one step lighter than the page | the footer |
| `.theater` tokens | a near-black blue-grey set | the same | the project view: dark in both themes, like a cinema |
| `--second` / `--second-text` | violet / white | a lighter violet / white | the secondary color: the recommended plan's top band, border and small tag, and at most one feature card per site |
| `--danger`, `--ring` | red / blue | coral / cyan | errors / focus outlines |
| `--arrow`, `--check` | percent-encoded SVG masks | the same | the arrow on `.go` actions and `.arrow-chip`, the ticks in plan lists |

Light is the default and follows the system setting until the visitor picks one with `#theme-toggle`; dark is complete. Cyan is the only bright color on controls: it fills one button per area, the dock tile and the player's progress. One violet secondary appears only on the recommended plan (a top band with its label, a 2px border, the small tag in the comparison) and on at most one feature card per site; it never fills buttons or text. The pictures carry the rest of the color. Dark areas (the band, the Work banner, the theater, the dock) are neutral charcoal, not navy.

## Typography

- **Radio Canada Big** for everything: a friendly grotesk with a single-storey g and a variable weight axis from 400 to 700. Headlines at 500 with tracking around -0.02em and a line height of 1.04 to 1.08; titles inside cards at 600; body at 400. Headlines look confident because of their size, not their weight.
- **Red Hat Mono** at 400 for eyebrows, timecodes, durations, the player clock, chapter times, prices in service cards and fact labels. Eyebrows are uppercase with 0.03em tracking, 16 to 20px, in the text color, never in cyan.
- Display (home H1): 40 to 68px, max 16 characters wide per line so it breaks into two or three lines. Page H1: 36 to 64px. Section H2: 32 to 52px. H3: 22px. The Work banner title: 36 to 60px in white.
- Leads are 17 to 20px in `--muted`, at most 62 characters wide. Body text stays at 17px or more.

## Layout, spacing and radius

- **Two widths.** Text and grids sit in a 1232px column (`.wrap`, 16px gutters on phones, 32px from 768px). Media blocks (`.bleed`: the home stage, the about still) widen to 1376px, so they nearly touch the page edge with an even margin. The project theater's player runs edge to edge.
- **Left-aligned heroes, centered section titles.** Page heads are left-aligned: eyebrow, H1, lead, actions. Sections with a grid below them open with a centered H2 and one muted line. Pricing and 404 heads are centered.
- **Section rhythm** is 64 to 120px. Grids use 24px gutters and 40px between rows.
- **Header** (desktop): sticky, 76px, a translucent page color with a blur and a hairline once scrolled. Brand on the left; Work, Services with a small menu, Pricing, Learn with a small menu, About; then a plain "Contact" link, the cyan "Start a project" button and the theme toggle. Contact steps aside between 981 and 1180px so the bar never wraps.
- **Phones and tablets** (980px and below): the header is the logo plus two icons with small labels under them (Contact, and the theme switch). Navigation moves to the floating dock at the bottom (see the signature elements), and the page keeps 92px of room at the bottom for it. Main buttons in page heads stretch to the full width with the arrow pushed to the right.
- **Radius.** 10px buttons, fields, chips and thumbnails; 14px stills inside panels; 16px cards, the dock and menus; 20px the video stage, the Work banner and media; 24px panels; 999px only for toggle tracks and avatars.
- **Shadows** are rare: the form card, the highlighted plan, header menus and the phone menu sheet. Everything else is flat on grey panels.

## Signature elements

Keep the video stage, the cyan arrow buttons, the dock on phones and at least two of the others on the home page.

1. **The rounded video stage** (`.stage[data-player]`). A full-width 16:7 rounded rectangle (4:3 on phones) with a still that fills it, a title chip top-left (avatar, title, "from …"), a dark gradient at the bottom and a floating player bar: a cyan play button, a seek track with chapter cues, a mono clock, a speed button and a captions button. Captions appear as a dark box above the bar. It plays as a demo clock that steps through chapter stills; swap in a real `<video>` when there is one.
2. **Eyebrow over a big headline.** A monospace uppercase line, then a large calm headline, then a muted lead, then a cyan button and a plain text link, both ending in an arrow.
3. **Cyan arrow buttons.** The main action is a cyan rectangle with 10px corners, dark text and an arrow that nudges right on hover. On light backgrounds secondary actions are grey (`.btn-grey`), ink (`.btn-ink`) or a bold text link (`.link`) with the same arrow. On dark backgrounds buttons stay solid: white (`.btn-white`) or a 12% white glass (`.btn-glass`); there are no outline buttons. "See all" links put the arrow in a small ink tile (`.link.go.boxed`), and footer buttons carry it in a rounded chip inside the button (`.arrow-chip`).
4. **Grey panels framing pictures.** A still sits inside a pale rounded panel with 16px of padding and a tiny player bar on it; the title and text sit below the panel, not inside it.
5. **The dark band of player cards** (`.band` with `.pcard`). One near-black charcoal section per page at most, with a centered head and three cards. Each card holds an interface vignette (`.pshot`: a review timeline with comment markers, a version list with status tags, aspect-ratio frames with caption languages), a title, a line of text and a solid glass button with an arrow.
6. **Line-icon audience list** (`.aud`). Five rows, each a 28px line icon, a label at 20px and an arrow, beside a black-and-white picture with a frosted quote card over its lower third.
7. **The curated grid under a collage banner** (`.banner`, `.grid` of `.card`). A short dark rounded banner with a tilted collage of the work's own stills behind it, a large white title on the left, and a short line with a white button and a cyan button on the right; below it a search field and a row of chips, then rounded 16:9 thumbnails with a mono duration tag bottom-right and an optional round star badge top-left, a colored initial avatar, the title and the client.
8. **The theater** (`.theater`). Each film's page is dark in both themes, header and footer included (`html.is-theater`): the player runs edge to edge under the header, then the title with a row of actions (Like, Watch later, Share), the brief, chapters, a fact panel, results, a quote and more work.
9. **The dock** (`.dock`). On phones and tablets a floating bar sits 12px above the bottom edge: a dark glass block with four icon-and-label tabs (Menu, Work, Reel, Pricing) and, beside it, a cyan tile with the mark and "Start a project". Menu opens a rounded sheet just above the dock. It is fixed and marked `data-capture-hide` so full-page screenshots leave it out.
10. **Faint kites behind the closing call.** Two huge, tilted brand shapes in the panel color, about as tall as the section and partly cropped, sit behind a centered closing headline and a cyan button.

## Components

- **Buttons** (`.btn`): 48px tall, 20px side padding, 10px radius, 600 weight. `.btn-cyan`, `.btn-grey`, `.btn-ink`, `.btn-white` and `.btn-glass` (on dark), `.btn-wide` (full width, arrow pushed right). Add `.go` to any button or `.link` to give it the arrow.
- **Header menus** (`.dd`, `.dd-btn`, `.dd-panel`): a label with a small chevron that turns over when open; a white panel with a hairline, 16px corners and a soft shadow; closes on a click outside, Escape or a route change.
- **Chips** (`.chip`): 44px tall, grey fill, 10px radius; `aria-pressed="true"` inverts to ink.
- **Cards** (`.card`): thumbnail link (`.thumb`, hidden from assistive tech because the title links to the same place), `.by` row with `.av` (hue set with `--h`), title and `.c` client line.
- **Player** (`.stage`, `.bar`, `.pp`, `.track` with `.cues`, `.fill`, `.knob`, `.time`, `.pbtn`, `.cap`): the track is a slider with arrow-key, Home and End support.
- **Actions** (`.acts`, `.act`): grey buttons with an icon and a word; pressed ones invert. Share opens a field with the link selected for copying.
- **Chapters** (`.chapters`): mono time plus title; the current one is shaded and marked `aria-current`.
- **Fact panel** (`.facts.panel`): mono uppercase labels, values below, a full-width cyan button at the bottom.
- **Results** (`.results`): line icons in solid circles with one short line each.
- **Plans** (`.plan`): white cards with a hairline; the recommended one gets a violet band across its top with the label ("Most booked") and a 2px violet border; price at 40 to 52px; a full-width button above the description; a tick list below a hairline. The billing switch ends with a cyan "Save 15%" tag shaped like a speech bubble pointing left.
- **Comparison** (`.cmp`): a row of pale grey plan panels on top (name, price, a full-width cyan button; the recommended one a step darker with a small violet tag), then groups of rows that open and close (`details` with a chevron, the first open). Cells are neutral grey with a hairline between rows, the recommended column a step darker all the way down; included is a thin ink check, not included a faint grey cross, amounts are plain text. No green or red.
- **Fields** (`.field`, `.input`): label above, 48px input with a hairline and 10px radius; errors float in reserved space below (`.err`), a counter sits opposite; radio choices are chips (`.opts`).
- **FAQ** (`.qa`): mono group labels, rows separated by hairlines; an open row becomes a grey rounded panel and its plus turns into a cross.
- **Steps** (`.steps`): numbered ink dots joined by a vertical line, each step in a grey panel.
- **Journal cards** (`.posts`, `.post-card`): the first story is featured large on the left with the next two stacked beside it; each card carries a small outlined topic label (`.label`) above its title.
- **Footer** (`.foot`): a closing "Start a project" block, then large group titles (Work, Resources, Company) with smaller sub-heads and links, and a base row with plain icon links, a language select and the copyright.

## Do

- Let one cyan button lead each area, and end every action with an arrow.
- Put pictures in rounded frames: the stage, panels, thumbnails, the banner. Nothing touches the page edge except the theater's player.
- Keep dark areas neutral charcoal and their buttons solid.
- Show the product or the process as interface vignettes (timelines, version lists, formats) rather than abstract icons.
- Keep the dark band to one per page and fill it with cards that hold real detail.

## Don't

- Don't use cyan for text, borders or large backgrounds; it is for buttons, the dock tile, progress and small badges.
- Don't spread the violet: it marks the recommended plan and at most one feature card, nothing else.
- Don't color comparison cells green and red.
- Don't use outline buttons, on light or on dark.
- Don't center long paragraphs or page heroes; only section heads and closing calls are centered.
- Don't add drop shadows to every card; panels are flat and grey.
- Don't use the monospace face for headlines or body text, and don't make headlines heavier than 500.
- Don't invent client logos for a trust strip; name real clients in text only when the user supplies them.

## Voice

Plain, calm and practical, like a producer who has done this many times. Short claims in sentence case ("Films people finish watching.", "Find the right package"), then a concrete line about what happens and when. Speak to "you" and say "we" for the studio. No exclamation marks, no superlatives, no buzzwords.
