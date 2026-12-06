# Style guide

The look of a patient newsroom: a light grey page, white cards, serif headlines in dark grey, one strong red used only for marks and labels, and a bronze brown for links and bands. Photographs carry the colour. Long reading is the point, so the article column is narrow, the body is a calm dark sans, the lede and headline are serif, and nothing moves while you read.

## Tokens

| Token | Light | Dark | Use |
|---|---|---|---|
| `--bg` | `oklch(95.8% 0 0)` light grey | `oklch(19.8% 0.037 256)` night navy | page ground |
| `--surface` | white | `oklch(24.7% 0.053 258)` | cards, picks band, footer, forms |
| `--band` | `oklch(91.9% 0 0)` | `oklch(22.5% 0.046 257)` | the desks band on the front page |
| `--ink` | `oklch(34.8% 0 0)` | `oklch(94% 0.006 81)` | headlines, strong text |
| `--text` | `oklch(44.6% 0 0)` | `oklch(84% 0.009 85)` | reading text |
| `--muted` | `oklch(51.5% 0 0)` | `oklch(73% 0.018 251)` | dates, captions, credits |
| `--lede` | `oklch(59.9% 0 0)` mid grey | `oklch(70% 0.016 251)` | the article lede, lighter than the body |
| `--line` | `oklch(87% 0 0)` | `oklch(33.3% 0.05 257)` | hairlines |
| `--red` / `--red-ink` | `oklch(52.1% 0.206 25)` | fill `oklch(54.7% 0.212 24)`, text `oklch(73.5% 0.163 22)` | logo, labels, Donate, rules, chart bars |
| `--gold` | `oklch(53.3% 0.078 69)` bronze | `oklch(76% 0.086 71)` | links in text, bylines, "More" links, squiggle |
| `--gold-band` / `--brown` | bronze band, deep brown | darker versions | support band, podcast button, series chapters band |
| `--navy` / `--navy-head` | `oklch(21.1% 0.046 254)` | deeper navy | photo essay, photography front and their header |

Red is a marker, never a background for reading: the logo, the Donate pill, outlined pills, the small section labels, the filled chip that names a front-page band, the left rule on quotes, chart bars, the line above credits. Bronze is the second voice: links inside articles, bylines, "More from …" links and the two warm bands. Everything else is grey.

## Type

- **Noto Serif** (variable, 400 to 700) for every headline, the article lede, pull quotes, series introductions and tier prices. Bold at 700.
- **Noto Sans** (variable, 400 to 700) for the article text and its subheads, and for the interface: navigation, labels, meta, captions, buttons, forms, footers, page titles of index pages.

Inside an article only the title and the lede are serif. The lede is bold and a lighter grey than the body, so the eye starts on it and then settles into darker, plainer text.

| Role | Size / line height | Font |
|---|---|---|
| Series hero title | 46px / 1.3, letter-spacing .02em | serif 700, white on photograph |
| Article title | 40px / 50px (phones 28px / 35px) | serif 700 |
| Article lede | 1.1em of the text (about 20px) / 1.7, bold, `--lede` | serif 700 |
| Article text | 18px / 1.95, letter-spacing .015em, paragraphs 1.5em apart, `--text`; reader can switch to 16px or 20px; 18px on phones too | sans 400 |
| Article subhead | 1.15em / 1.5 | sans 700 |
| Article hero caption | 16px, centred (phones 14px) | sans 400 |
| Photo essay title | 44px / 1.3 | serif 700, white |
| Front-page band title | 32px / 1.3, centred | serif 700 |
| Editor's pick title | 30px / 1.4, centred | serif 700 |
| Index page title (Latest, Series, Search) | 36px / 1.25 | sans 700 |
| Card title | 17px / 1.5 (15px in the top strip) | serif 700 |
| Section label | 12px, red, sentence case | sans 400 |
| Chip label | 11px capitals, .08em tracking, white on red | sans 700 |
| Caption, meta | 12 to 13px / 1.6 | sans 400 |

Headlines use `text-wrap: balance`. Latin text gets slightly less leading and tracking than the Chinese settings below, because its letters are narrower and its x-height is lower.

### Chinese long-form (Traditional and Simplified)

The style was born for long Chinese reading; set it like this when the copy is Chinese. These values are measured from the reference site's article pages.

- **Fonts.** Keep Noto Serif and Noto Sans first for Latin letters and numbers, then add **Noto Serif TC** (or SC) to the serif stack and **Noto Sans TC** (or SC) to the sans stack, both SIL Open Font License. Load weights 400 and 700 only, subset if you can.
- **Article text is sans.** Noto Sans TC 18px on a 38px line (about 2.1), letter-spacing 0.6px, colour #404040, 40px between paragraphs, in a 580px column (about 31 characters a line). Left-aligned or `text-align: justify`; never centred. Do not set the body in the serif.
- **Title.** Noto Serif TC 700, 40px on a 50px line; 28px on a 35px line on phones. No negative letter-spacing; `font-feature-settings: "palt"` is allowed on headlines only.
- **Lede.** The only other serif text in the article: Noto Serif TC 700, 20px on a 34px line, colour #808080, so it reads lighter than the body below it.
- **Subheads.** Noto Sans TC 700, about 22px, a little darker than the body, with extra space above.
- **Hero caption.** Noto Sans TC 18px under the lead picture on desktop, 14px on phones, in `--muted`.
- **Quotes.** Use corner brackets (U+300C and U+300D) for quotations and white corner brackets (U+300E and U+300F) inside them. Pull quotes keep the red left rule, attribution below in Noto Sans TC 13px after a doubled em dash.
- **Other captions.** Noto Sans TC 13px / 1.7 in `--muted`, full-width punctuation, the credit at the end after a full-width slash or colon (the word for "photo", the slash, then the name). Captions sit beside the break-out picture on desktop and under it on phones.
- **Punctuation.** Full-width punctuation, no spaces around it; a thin space between CJK and Latin or numbers (`text-autospace: normal` where supported, otherwise a normal space). `line-break: strict` so closing punctuation never starts a line.
- **Labels and chips.** Section labels at 13px; chip labels drop the capitals and tracking.

## Layout and spacing

- Content width 1130px (`--wrap`), reading column 600px (`--read`), side gutters 24px (18px on phones).
- Front-page bands alternate grey, white and the darker `--band` grey, each with 56px vertical padding, so the page reads as a stack of shelves.
- Article layout: a 200px meta column on the left (category, date, byline, photographer, editor, tags, tools) and the reading column; break-out pictures pull out past both edges with the caption in a 220px column beside them.
- Grids: six across for the top strip, three for series and data, four for desks and related stories. Gaps 22 to 30px.
- Radius 0 everywhere except pills (999px) and avatars (50%). No shadows; surfaces separate by tone.

## Signature elements

1. **Red marks on grey.** The red logo, an outlined red pill beside a filled red Donate pill in the header, and the small red label above every headline. Lose these and the style is just grey.
2. **Series as compilations.** A series page opens on a dark full-bleed photograph with a centred white title and a short white rule, then a centred serif introduction, a folded-corner "How we reported it" card, a credits line under a red rule, and a bronze-brown band of numbered chapter cards with a red line under each picture.
3. **Deep reading layout.** A bold serif lede in light grey over a dark sans body, a bronze squiggle divider, the corner-bracket meta box, the tool rail (text size, save, copy link), break-out pictures with side captions, a red-ruled pull quote, a bar chart figure, and a "How we reported this story" box before the ask.
4. **Navy photography.** The photo essay and the photography front turn the whole page navy, header included: a wide carousel with a translucent white title card, a two-column list of picture and headline, and a black "More" bar at the bottom.
5. **The front-page shelf.** The six-story strip under the header, the editor's pick centred around one wide photograph with the neighbouring picks named at the sides, centred band titles under red chips, and the vertical red index on the right edge at wide screens.

## Components

- **Header.** Logo mark and wordmark with a two-line tagline, the motto in grey serif, then Newsletters (outlined red pill), Donate (filled red pill), search, saved and theme icons. Below, between two hairlines, a menu button and the centred category row; the current one turns red. On phones the row hides and a five-item tab bar sits at the bottom.
- **Card.** Picture 3:2, red section label, serif title, optional grey dek, date right-aligned in sans 12px.
- **Chip label.** White capitals on a red block, centred above a band title.
- **Row.** Used by Latest, Search and author pages: label and date, title, dek, and a 3:2 thumbnail on the right. Latest ends with a dark Load more pill.
- **Tags.** Outlined pills with a hash. Red on section pages; grey inside articles, where red is kept for the label and the rules.
- **Reading toolbar.** On phone story pages the tab bar gives way to five reading tools: text size, share, save, related stories and the series.
- **Manifesto band.** A full-bleed dark photograph at 55 percent opacity with one serif sentence in white and a small capitalised source line; used on the support page.
- **Meta box.** A column with corner brackets drawn by two half-open 10px boxes; category in bronze bold, definitions in grey and bronze.
- **Folded card.** White card with the top-right corner clipped at 22px.
- **Support form card.** White card with a 4px red top border: Monthly / One-off switch, three amount buttons and an Other field, name, email, consent tick and a full-width red pill whose label follows the choice.
- **Tier.** Three columns; the top tier has a black header.
- **Buttons.** Red pill (primary), outlined red pill (secondary in the header), dark square-cornered button (inside asks), dark pill for Load more, white pill on bronze bands.
- **Forms.** Square fields on the page grey, 44px tall, labels above in sans 13px, errors in red under the field in reserved space.

## Do

- Put a small red label above every headline and let the photograph do the rest.
- Keep article text in the sans at 18px, on phones too, with generous line height, and save the serif for the title and a lighter bold lede.
- Name the method: every long story ends with how it was reported, and every series credits the reporters, photographers, data and editing.
- Use bronze for links inside text and for "More" links, never blue.
- Let the photo essay go dark navy, header included, and give the pictures the width.
- Keep the ask modest and specific: what the money pays for, then one button.

## Don't

- Don't use red for large areas, body text or backgrounds behind reading.
- Don't add rounded cards, drop shadows or gradients behind text (the only gradient darkens the bottom of hero photographs).
- Don't animate while the reader reads: no parallax, no scroll-jacking, no autoplaying carousels (the photography carousel moves only when its arrows are pressed).
- Don't set article body text in the serif, in any language.
- Don't use stock-looking illustrations or icons in place of reporting photographs.
- Don't put more than one filled red button in a view besides the header's Donate.

## Voice

Plain, specific and calm. Headlines state what was found with a number or a place ("Eleven village schools, one bus and a closing date"). Deks add the evidence in one sentence. Labels are short nouns. The ask speaks to readers as funders of the work, never with guilt or urgency; it says what a gift pays for and that the reporting stays free.
