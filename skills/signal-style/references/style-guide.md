# Style guide: Signal style

The look in one sentence: a white header with one blue rounded button and a language picker, a pale strip with a tiny drawing, a full-bleed soft periwinkle hero with a heavy plain headline and two tilted dark phones running off its bottom edge, then black-outlined flat illustrations with blue halftone dots inside big pastel panels, white cards on a pale grey band, tinted band heads on the inner pages, square framed blog cards and a charcoal footer.

## Tokens

Every color is a custom property on `:root` in `assets/template.html`, written as `light-dark(<light>, <dark>)`. `:root` follows the system; `[data-theme="light"]` and `[data-theme="dark"]` pin it. The same values are in `tokens.json`.

| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--bg` / `--surface` | white / white | near-black violet / one step up | the page and header / cards, form cards, blog cards |
| `--band` | pale grey | a step above the page | the feature-card band, the blog page, the install band, grey band heads, note bars |
| `--rose` | pale rose-grey | deep rose-brown | the band head of the volunteer or jobs page |
| `--strip` | very pale blue | dark blue-grey | the announcement strip and the "Still stuck?" box |
| `--text` / `--text-muted` | near-black / grey | near-white / light grey | headlines, body and article text / card text, guide descriptions |
| `--meta` | blue-grey | light blue-grey | the date in bylines |
| `--border` / `--border-strong` | light grey / mid grey | dark / mid | rules, blog card frames / inputs, chips, amount tiles |
| `--blue` / `--on-blue` | strong blue / white | the same | the header button, primary buttons, selected chips, the donation card head, year badges |
| `--link` | strong blue | light blue | text links, the wordmark, outline buttons, bylines, guide titles, feature icons |
| `--tint` | blue-white | deep blue | selected amount tile, tags, outline-button hover, the summary box, the open menu button |
| `--peri` / `--on-peri` | soft periwinkle / ink | deep indigo / white | the hero, the closing call to action, the panels behind phones |
| `--lilac`, `--slate` | pastel lilac, pastel slate-blue | muted versions | illustration panels, band-head frames and blog covers |
| `--foot` | charcoal violet | deeper charcoal | the footer, in both themes |
| `--device`, `--device-2` | graphite, silver | the same | phone frames (graphite by default; the screens keep their own app colors) |
| `--i-ink`, `--i-line` | ink | ink / light grey | illustration outlines / free-standing strokes (ground lines, sun rays) |
| `--i-paper`, `--i-lilac`, `--i-peri`, `--i-slate`, `--i-blue`, `--i-coral`, `--i-sun`, `--i-grey` | flat pastel fills | slightly dimmed | illustration fills and avatar colors |
| `--error` / `--focus` | red / blue | lighter versions | form errors / focus rings |

Blue is the only strong color on the page. It marks actions, links and feature icons and appears in the illustrations as halftone dots and one solid shape; everything else is white, pale grey, a pale band or a pastel panel. Coral and yellow are small accents inside drawings (a pin, a heart, a coin, a sun), never surfaces. The scene pill on the first home panel is a dark teal tone of the slate panel.

## Typography

- **Rethink Sans** (variable, 400 to 800) for everything. A plain grotesque at its natural spacing: letter-spacing stays 0 everywhere.
- **Page and section headlines are weight 800**, line-height 1.07 to 1.14: display 40 to 60px (the hero and the band heads), H2 30 to 40px, H3 22 to 28px.
- **Utility pages use a small 32px H1 at 800** (donate, contact, legal, 404), with 28px H2 and 24px H3 inside legal text. Do not blow these up to display size.
- **Post titles are 30px at weight 600** (line-height 1.33), on blog cards and on the post page; headings inside an article are 24px at 600.
- **Case:** marketing headlines on home and download are usually Title Case ("Go Anywhere, Step-Free", "Routes Without Guesswork"); band heads and post titles are often sentence case ("Make the next street easier", "Measuring a kerb, properly"). Use one case per heading level within a page. The centred question that opens the reasons stays a plain question ("Why use Evenpath?").
- Body 16px at line-height 1.5; leads 18 to 20px; article text 20px at line-height 1.5 in the full text color. Copy next to panels is 19px and stays in the full text color; card text is 16px and muted.
- Buttons 16px at 600 (20px on large buttons). Labels 15px at 600. Bylines 16px: the author in blue, the date in blue-grey (`--meta`).
- No eyebrows or letter-spaced labels. Italics only for emphasis inside article text.

## Spacing, layout and radius

- Content sits in a 1344px page (`.wrap`) with 16 to 48px gutters; the header is 88px tall (68px on phones).
- The hero is full bleed and 680px tall on desktop: copy in the left 47%, phones in the right 53%, the lower phone running about 90px below the band into the white section, which starts with 150px of top padding.
- Reasons alternate: copy at most 430px wide beside a panel at most 680px wide (`.split`). The first row spans the page; the second hugs the left (`.short`), the third is flipped and hugs the right (`.flip`), so the panels step across the page instead of lining up. On phones the panel comes first.
- Feature cards sit two by two on the grey band with 24px gaps and 32px of band above and below.
- **Inner pages have three kinds of head, by page type:**
  - **Band head** (`.band-head`) for marketing inner pages (mission, volunteer or jobs, help or docs): a pale grey or rose band at least 452px tall, the display headline and a lead on the left, a collage of framed pictures on the right.
  - **Centred utility head** for task pages (download, donate, contact): a 32px H1 (or 40px column headings on the download page) and nothing else above the work.
  - **404**: a 64px "404" and one muted line with two links, nothing else.
  - **Left document head** (`.legal-head`) for legal and long reference text: a 32px H1, a muted line, a short table of contents and a rule.
  - The blog has **no visible head**: a quiet filter bar (text tabs and a small search) and the first card open the page.
- Section spacing 56 to 104px.
- Radius: buttons, inputs and amount tiles 8px (rounded rectangles, never pills); home cards, panels and band-head frames 8 to 12px; blog cards and blog covers square; the donation card 4px; chips, tabs, tags, searches and the scene pill fully round; phones 46px outside, 36px inside; avatars circles.
- Spacing steps: 4, 8, 16, 24, 32, 48, 56, 104, 150px.

## Surfaces and depth

- Flat white and pastel. Home cards, steps, roles and band-head frames get a soft two-layer shadow (`--shadow-card`) and no border; form cards add a 1px border.
- Blog cards are flat: white, a 1px light grey frame, square corners, no shadow, with the avatar sitting half over the top edge. The donation card is the same, with 4px corners.
- Only the phones float: `--shadow-pop` under each, plus a thin inner rim.
- The header is white with a hairline bottom rule in a near-white grey, so it reads as one surface with the pale strip, and stays at the top while scrolling.
- The footer is charcoal in both themes.

## Signature elements

Keep at least five of these on the home page, and the band head, blog card and footer on the inner pages.

1. **The periwinkle hero with tilted phones** (`.hero`, `.devices`, `.phone`). A heavy headline, a plain lead, one white button with blue text, and two graphite phones turned 24 degrees: the one on the right in front with a dark detail screen, the one behind with the light main screen, running off the band's bottom edge.
2. **The white header with one blue button** (`.site-header`, `.hdr-give`). Wordmark left in blue at weight 600, five plain dark links, one 8px rounded blue button, a globe language picker (`.lang`), the theme toggle. Nothing else is blue in the header.
3. **The announcement strip** (`.strip`). A pale band right under the header with a tiny drawing at its left edge and one sentence ending in a bold blue link. Home only.
4. **Outlined illustrations with halftone dots** (`svg.il` with `<use href="#il-…">`). Flat pastel shapes, 3px ink outlines with round joins, one patch of blue dots (`.ht`) and often one patch of ink dots (`.hk`) behind the subject, a dotted blue route line (`.rt`) when something moves.
5. **Pastel panels that step across the page** (`.panel`, `.lilac`, `.peri`, default slate). Large 12px-rounded color blocks holding one illustration, alternating sides with uneven offsets. The first one can hold several scenes behind a small dark scene pill (`.scenes`, `.scene-pill`).
6. **Two-by-two white cards on a grey band** (`.cards`, `.card`). Each card is an illustration, a centred H3 and one muted sentence.
7. **The centred question** (`.why`). "Why use …?" with one muted line, opening the reasons.
8. **The band head** (`.band-head`, `.collage`). A tinted band with the display headline on the left and two overlapping framed pictures on the right, a halftone patch peeking out between them.
9. **The donation card** (`.don-card`). A wide two-way tab bar above it, a blue head with the step name and three dots, amount tiles in a grid, and a full-width blue button.
10. **The blog column** (`.post-card`). One centred column of square, framed white cards on grey, each with a round avatar on the top edge, a centred 30px title at 600, a blue author, a square cover narrower than the card and a left-aligned excerpt.

## Components

- **Header** (`.site-header`, `.hdr`, `.nav`, `.hdr-give`, `.lang`, `#theme-toggle`, `#menu-btn`, `#menu`): five links at most. Below 1200px the language picker moves into `#menu`; below 1024px the links move into `#menu`, which opens under the bar in the flow with plain 18px links, the blue button and the picker; below 520px the blue button moves into the menu too. The menu button is blue and turns pale blue when open.
- **Buttons** (`.btn`): `.btn-blue` (primary), `.btn-white` (on periwinkle), `.btn-line` (2px outline, secondary), `.btn-lg` for heroes and forms. 8px corners always.
- **Phone** (`.phone` > `.screen`): set `--x`, `--y` and `--r` to place and turn it; `.silver` gives a light frame when a brand needs it; `.screen.dark` for a dark app screen. Inside: `.s-bar`, `.s-card`, `.s-tags`, `.s-sheet`, `.s-title`, `.s-list`, `.s-share`, and the drawn map `#map-art`. Decorative: `aria-hidden="true"`.
- **Browser window** (`.window`): a bar with three dots, a side list and the map, cropped at the bottom of its panel.
- **Illustration** (`svg.il` + `<use>`): set the viewBox to the symbol's (320 by 240 for panels and cards, 200 by 100 for the strip). Fill classes: `.fp` paper, `.fl` lilac, `.fb` periwinkle, `.fs` slate, `.fa` blue, `.fc` coral, `.fy` sun, `.fk` ink; `.ht`/`.hk` halftone; `.ln` free line; `.lg` grey detail line; `.sw` white stroke; `.th` thick stroke; `.rt` dotted route.
- **Scene pill** (`.panel.scenes` > `svg[data-scene]` and `.scene-pill`): two to four pictures in one panel, a dark round pill of dots at the bottom left. Clicking a dot swaps the picture; nothing plays on its own.
- **Band head** (`.band-head`, `.band-head.rose`, `.collage`, `.collage.single`, `.frame-a`, `.frame-b`, `.patch`): headline and lead left; right, a large frame and a small overlapping frame (or one large frame) with drawings or the owner's photographs, and a halftone patch.
- **Avatar** (`svg.av.p1`…`.p6` with `<use href="#av1|av2">`): drawn heads in an outlined circle; the person class sets background, shirt, skin and hair.
- **Segmented control** (`.seg`, `.seg.wide`): a pill with a blue selected half; `.small` inside cards, `.wide` for the tab bar above the donation card.
- **Amount tiles** (`.amounts`, `.amt`): radio inputs drawn as 8px tiles, `USD` in small grey before the number; `.money` for the custom amount.
- **Chips and search** (`.chips`, `.chip[aria-pressed]`, `.search`, `.found`, `.empty`): round, white, blue when pressed. On the blog they shrink to plain text tabs (the pressed one blue and underlined) and a small search, with the count read to screen readers only.
- **Post end** (`.post-end`, `.share`, `.share-link`, `.try`): centred icon-and-text links (copy link, email, all posts), then one centred 20px line inviting readers to try the product.
- **Feature icons** (`.perks`): 32px bold blue icons over a 28px H3 and a sentence, three across.
- **Guides** (`.guides`): two columns of blue 600-weight link titles, each with one muted line under it.
- **FAQ** (`details.qa`): bold question, a CSS chevron, a muted answer, hairlines between.
- **Role card** (`.role`): tag, H3, meta line with icons, one sentence, an outline "Apply" button that fills the form.
- **Timeline** (`.timeline`): blue year pills on a thin line.
- **Person** (`.person`): avatar, name, role, in a white card.
- **Forms** (`.form-card`, `.field`, `.two`, `.pills`, `.check`): labels above 48px inputs with 8px corners; errors float under each field in reserved space; success states replace the form with an illustration, a heading and a reset button.
- **Footer** (`.site-footer`, `.foot`): copyright, a short paragraph and the press contact on the left, four link columns under bold labels.

## Do and don't

- Do set page and section headlines in weight 800 and post titles in 600, at letter-spacing 0. Don't use light weights or tracked capitals.
- Do size headings by page type: display on the hero and band heads, 32px on utility pages, 30px on posts. Don't put a display-size headline on a donate, legal or contact page.
- Do keep one blue button in the header and blue for actions and icons. Don't add a second accent color to buttons or links.
- Do draw with ink outlines, flat pastel fills and halftone dots. Don't use gradients, 3D renders, glossy icons or stock illustration packs in the drawings; a blog cover may be a photograph or another artwork the owner supplies.
- Do let the panels step across the page at uneven offsets. Don't line every panel up on the same side.
- Do keep buttons and inputs as 8px rounded rectangles. Don't turn them into pills (chips, tabs, searches and the scene pill are the round ones).
- Do put photographs in a frame: a panel, a band-head frame, a blog cover or a phone screen. Don't float a cut-out photograph on white.
- Do keep the blog cards square and framed. Don't give them shadows or rounded corners.
- Don't use emoji; use the SVG icons and drawings in the template.

## Voice

Plain, warm and a little dry, like a nonprofit explaining itself to a friend. Headlines are short promises ("Lifts You Can Trust", "No Ads. No Tracking. No Fine Print.", "Make the next street easier"). Body copy says what happens and who does it, in short sentences with no jargon. One light joke per page at most, never at the visitor's expense. No exclamation marks in headlines, no superlatives, no invented numbers.
