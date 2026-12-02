# Style guide

The look in one sentence: a deep night-teal page, light geometric type at modest sizes, widely tracked eyebrows over regular-weight titles, a plum band where the visitor names where they are going, an espresso strip of circled shortcuts, cream panels wherever there is something to fill in or read closely, taupe buttons, champagne kept for text accents and the pressed tab, and cinematic photographs that cross-fade slowly behind the words, so the site feels like a quiet cabin after the lights are dimmed.

## Tokens

All values live as CSS custom properties on `:root` in `assets/template.html`, and as data in `tokens.json`. Change them there, never inline.

| Token | Night teal (default) | Cream | Use |
|---|---|---|---|
| `--bg` | deep night teal | warm cream | the page and every content band |
| `--surface` | a lighter teal | blush | the header, the crumb bar, every second band, the article aside |
| `--surface-2` | a third teal | deeper blush | table heads |
| `--header` | lighter teal at 94% with blur | cream at 95% with blur | the sticky header |
| `--text` / `--text-body` / `--text-muted` | warm white / near white / teal grey | teal ink / softer ink / slate | headings and eyebrows / reading text, ledes and card descriptions / only dates, meta, captions and counts |
| `--border` | teal hairline | sand hairline | rows, tier rows, fields on the page |
| `--accent` / `--accent-text` | champagne / teal ink | bronze / cream | the pressed chip or tab, the chosen filter |
| `--accent-ink` | champagne | bronze | champagne as text, icon or line: links, prices, dates, tier names, privileges, the current crumb, the tab underline, the hairline under card titles |
| `--taupe` | taupe | the same | the pill: the main action on the page and on photographs |
| `--btn` | light taupe | the same | the 6px button inside cream panels and forms, the composer button |
| `--panel` / `--panel-2` | cream / deeper cream | white / blush | forms, questions, fares / open answers, banners, picture cards |
| `--panel-text` / `--panel-ink` / `--panel-error` | teal ink / rose brown / red | the same | text on cream / From and To, fare values / required marks and errors |
| `--plum`, `--plum-deep` | translucent plum | the same | the composer band and the journey search panel, in both themes |
| `--espresso` | warm espresso | the same | the shortcut strip under the hero, in both themes |
| `--footer`, `--footer-base` | taupe, deeper taupe | the same | the footer and its base strip, in both themes |
| `--gold` | champagne | the same | anything on a photograph: links, the slideshow controls, prices in the plum panel |
| `--error`, `--focus`, `--photo`, `--alert` | | | field errors on teal; focus rings; behind pictures while they load; the notice dot |

The template is night teal by default and does not follow the system setting: cream appears only after the toggle and is remembered. Both themes are complete. Photographs, the plum band, the espresso strip, the taupe buttons and the footer look the same in both themes; only the page between them changes.

## Typography

- One family: **Urbanist**, an open geometric sans with a weight axis from 100 to 900.
- Sizes are modest and weights regular. The slide line is the only big type: 64px at weight 300. Page titles and section titles are 36px at 400, page-hero titles 30px at 400, sub-titles 24px, card titles 20px, all at 400. The centred section titles on home are 30px at 300. Nothing is bold; line-height 1.3 to 1.45 for titles.
- The eyebrow (`.eyebrow`) is the signature line of type: 20px capitals at weight 400 with 0.48em tracking, in the text colour, above section titles and on rows. It may align right when the section does.
- The composer words ("From", "To") are 36px at weight 200, set beside small pickers; inside cream panels they turn rose brown.
- Body copy is 16px, 400, line-height 1.55. Ledes are 18px at weight 300 in the muted colour. Navigation links are 16px at 300.
- Small labels (`.label`: dates, the journey kicker, the aside title) are 14px, 500, uppercase with light tracking, in champagne. Buttons, chips, tabs and crumbs are never in tracked capitals: they use sentence case at 16 to 18px.
- The wordmark is live text in uppercase at weight 600 with 0.05em tracking, after a small champagne mark.

## Spacing, layout and radius

- Page width 1320px with a fluid gutter (16 to 60px). Sections take 56 to 104px of vertical padding (`--sec`).
- Bands alternate: the deep teal, then `--surface`, then the deep teal. Rows of pictures and text alternate the same way (`.rows-alt`), and the text in every second row aligns right, against its picture.
- Section titles on home are centred; on inner pages they sit left, with the eyebrow above them.
- Pictures, cards, cream panels and the full-width card buttons carry an 8px radius; form buttons 6px; fields 4px; tier cards 12px; pills, chips and round icon buttons are full. Full-bleed photographs (hero, page heroes) and the cream banner are square.

## Surfaces and depth

- No shadows. Depth comes from the photographs, from the alternating teal bands, from the translucent header and plum panels (with a blur behind them), and from cream panels set on the teal.
- Gradients appear only as scrims on photographs, the champagne hairline, and the metallic tier cards.

## Signature elements

Home uses most of them; every other view keeps at least four.

1. **The slow slideshow.** A full-bleed photograph with a light display line bottom left, one sentence and a champagne link; bottom right, the place name above a small black control box (pause, previous, "1 / 4", next). Slides cross-fade over a second and drift from 107% to 100% scale. Paused under reduced motion, on hover and on focus.
2. **The composer band.** A translucent plum band across the top of the hero: "From" and "To" in big light type, each with a small picker on a hairline, a champagne swap arrow between them, a dark plum "When" box, and one taupe button. Pressing it opens the enquiry, prefilled.
3. **The espresso floor.** Under the hero, a warm espresso strip of three shortcuts, each a circled line icon and a few words, divided by hairlines.
4. **Cream panels on teal.** Every form, every question, every fare table and the membership banner is cream on the teal page: outlined fields with red asterisks, a hairline divider, and the taupe 6px button at the right.
5. **Eyebrows and the champagne hairline.** A widely tracked line of capitals over section titles, and under every card title a 2px line that fades in from the left into champagne (`hr.rule`).
6. **Crumb bar and tabs.** Inner views open with a photograph and a small centred title over a taupe pill (or straight with the crumb bar and a left title on task pages), then a lighter teal crumb bar with small triangles and the current page in champagne. Sections switch with tabs that share the width equally, each over its own 2px line (light when idle; champagne, with a small upward champagne triangle under the word, when chosen); filters are chips that fill with champagne when pressed and are plain text otherwise.
7. **Tier rows with metallic cards.** Membership tiers are rows, each with a metallic card on the left, the tier name in champagne capitals, one qualifying line and a grid of privileges with champagne line icons.
8. **Flat illustrations.** Membership privileges and travel notes use flat illustrations in muted periwinkle and slate with one terracotta accent, on cream or slate grounds.

## Components

- **Notice bar:** one line above the header with a small red alert dot, the notice as a link, a pager (previous, "1 / 2", next) and "All notes" in champagne after a hairline.
- **Header:** two rows on the lighter teal. The mark and wordmark on the left with two utility links (the second in champagne with a person icon) and the theme toggle on the right; under them, up to seven links spread evenly across the page (`justify-content: space-around`), the current one in champagne with a hairline under it. The header is sticky by its second row only. Links never wrap: whenever they do not fit (`fitNav()` adds `.compact`), they move into `#menu`, a full-screen `<dialog>` with large light links.
- **Rail:** square pictures with the place name centred under each, five across on desktop, scrolled sideways by champagne chevrons outside the page edge; about 1.5 across on phones.
- **Card:** a 4:3 picture, a muted meta line, a 20px title, the hairline, one near-white sentence; offer cards add "From" and the price in champagne and a full-width taupe button with an 8px radius.
- **Note card (journal):** a 16:10 picture, the date in champagne, a small document mark beside the title.
- **Cream banner:** the mark, one sentence and a taupe button on deeper cream, edge to edge of the page width.
- **Page hero:** a photograph 400 to 620px tall, a scrim, and centred: a 30px title, one small sentence, a taupe pill with tracked letters. The about page puts one statement bottom left instead.
- **Journey search panel:** on the journey page, a plum panel over the photograph: the meta line, the title with "from" and the price in champagne, one sentence, two dark plum pickers and the taupe button.
- **Fare panels:** cream panels with a coloured strip naming the room or class, then columns of ways to book, each a list of grey labels with rose-brown values.
- **Departures:** a hairline list: the day as a light numeral with the month and year in small capitals under it, the title and one line, a status in champagne when places are open, and a small taupe pill.
- **Tier rows:** see the signature elements; a champagne link at the end of each row preselects the join form.
- **Forms:** a cream panel; labels above outlined fields with a 4px radius; red asterisks on required fields; errors floating under the field in red (space is reserved, so nothing moves); pace as pill radios that fill with taupe; a guests stepper; a hairline above the consent box; the taupe 6px button at the right; and a success panel with a circled tick that repeats the choices. The enquiry form opens with "From" and "To" as big rose-brown words with the swap arrow between them.
- **Questions:** each question a cream box with an 8px radius, the question at 20px, a chevron, and the open answer on deeper cream.
- **Travel notes:** an underlined tab list, a 24px title, champagne bullets, three flat illustrations in cream frames with a caption, and a deeper cream panel that pairs an illustration with a list.
- **Footer:** taupe, four columns each headed by a light name over a hairline, small light links, three round icon links, then a deeper taupe strip with the wordmark, the legal line and a round "back to top" button. On phones the columns fold into rows with a chevron.

## Do and don't

- Do keep the page night teal and the type light and modest. Don't set headings bold, in a serif, or at display sizes outside the slideshow.
- Do put every form and every question on a cream panel. Don't leave fields floating on the teal.
- Do use taupe for actions: full pills on the page and on photographs, 6px buttons in forms, full-width 8px buttons on offer cards, a cream pill for "read more".
- Do keep reading text near white; the teal grey is only for dates, meta, captions and counts. Don't fill buttons or bands with champagne; keep it for text, icons, lines and the pressed chip or tab.
- Do put words on photographs only over a scrim, in warm white, with champagne for links.
- Do let the slideshow move slowly and stop it whenever the visitor is reading. Don't use fast transitions, bouncing or parallax.
- Don't use emoji, icon fonts, shadows, or photographs and illustrations from a real company.

## Voice

Calm, warm and exact, like a host speaking quietly in a dim room. Name the thing and the hour ("a boat of four suites", "the canals to yourselves after ten"), promise little and specifically, never shout. Headlines are three to eight words. No exclamation marks, no "unforgettable", "luxury", "world-class" or "once in a lifetime". Placeholders stay visibly placeholders ("Placeholder:", sample prices labelled as samples).
