# Style guide

The look in one sentence: a dark site of black, navy-to-indigo and purple-to-magenta bands with fixed white content sections, every band joined to the next by a large uneven liquid wave, a black header with a full-height magenta tickets block, magenta pill buttons, and saturated rounded photo cards that fade into each place's own color.

It reads like the front door of a place you can walk into: a big photograph of a glowing room, a bold wide headline, the places listed as bright cards, white ticket cards with big prices, and tickets one click away from every screen. Strange in its pictures, plain about where, when and how much.

## Tokens

All values live as CSS custom properties on `:root` in `assets/template.html`, and as data in `tokens.json`. Change them there, never inline.

| Token | Dark (default) | Light | Use |
|---|---|---|---|
| `--bg` | near-black ink | lavender white | page background and the ink bands (`.b-ink`) |
| `--band` → `--band-2` | navy → bright indigo | pale lavender → lavender | the night bands (`.b-night`), a vertical gradient |
| `--paper`, `--cloud`, `--paper-text`, `--paper-muted` | white, pale lavender, ink, grey plum | the same | the paper sections (`.b-paper.pz`): white in both themes, with lavender cloud shapes |
| `--surface` / `--surface-2` | lifted plum-blacks | white / lavender | form cards, panels / the ticket total |
| `--text` / `--muted` | pure white / near white | ink / grey plum | body copy / metadata only; leads are full `--text` |
| `--border` / `--border-strong` | plum hairline / mid lilac | lilac hairline / grey plum | rows / chips, inputs |
| `--accent` | pink | deep magenta | kickers, small links, world names in lists |
| `--magenta` / `--magenta-hi` / `--magenta-ink` | button magenta / brighter / deep magenta | the same | primary pills, the tickets block, active chips and tabs / links on black / magenta text on white |
| `--black`, `--ink`, `--navy`, `--indigo`, `--teal` | the fixed darks and blues | the same | header and footer (black), sub-navigation (indigo), notice bar and world anchor strip (teal), ticket label strips |
| `--plum`, `--grape` | purple and grape | the same | the portal gradient (plum to grape to magenta) and the cool gradient (plum to indigo to teal) |
| `--pink`, `--cyan`, `--green` | small accents | the same | focus rings, label strips, the "Coming Soon" pages |
| `--tone` | per place | the same | each world card and world page carries its own saturated color (plum, indigo, raspberry, teal, red, blue) |
| `--err`, `--ok` | light red and green | deeper versions | form errors and success |

Three zone classes keep their colors in both themes: `.dz` (dark zone: header, sub-navigation, notice bar, photo heads, portal and cool bands, footer), `.pz` (paper zone: white sections) and the white ticket cards and FAQ bars.

## Typography

- One family: **Poppins**, a wide geometric sans, in three weights: 400 for text, 600 for buttons, labels and small headings, 700 for headlines.
- Headlines: 700, letter-spacing 0, line-height 1.15, title case without a period: "Oddloom Worlds", "Ways to Oddloom", "Have Questions?". Section H2 about 2.75rem; page H1 about 3rem; the home hero headline at most 3.75rem. There is no oversized display type.
- Body: 17px, weight 400, line-height 1.5, pure white on dark bands and ink on paper. Leads are 17 to 20px at full text color, never grey.
- Navigation, the tickets block and footer headings are 700 uppercase with almost no tracking; city names under a world are 600 uppercase with 0.1em tracking; kickers are 700, 13px, 0.16em tracking, in pink (white on gradient bands).
- The current page in the header and sub-navigation, and text links, get a wavy underline: the liquid edge in miniature.

## Spacing, layout and radius

- Page width 1280px with a fluid gutter (16 to 48px); long text sits in a 760px column.
- Sections are tall (64 to 112px of top padding) and always leave room at the bottom for the next band's wave. Separate sections by color only.
- Band order: dark bands (ink, portal, night) alternate with paper sections, so neighbors never share a color. Home runs ink, portal, night, paper, night, photo mosaic, black footer.
- Headings are centered on home, list sections and photo heads; forms and prose are left-aligned.
- Radius: 999px for every button, chip and the segmented switch; 8px for inputs and the glass panel; 18px for world cards and ticket cards; 22px for panels and form cards; 0 for photographs, way cards, event thumbnails and FAQ bars (4px).

## Surfaces and depth

- Dark is the default and does not follow the system. Light turns ink and night bands lavender; the dark zones, the paper sections, ticket cards, world cards and the footer keep their colors.
- Paper sections are white with two or three large lavender cloud shapes behind the content (`#cloud`). Journal, article text, the shop grid, enquiry and contact form sections, legal text and community calls sit on paper. The ticket booking flow is the exception: it stays on a dark band under the ticket cards.
- Photographs of glowing rooms are the only pictures. They fill the hero, photo page heads and world heads, sit square-cornered in cards and rows, or appear inside a paint-splash mask.
- Gradients appear in five places: the portal band, the cool band behind ticket cards, the night band, photo scrims and the fade inside world cards (plus the offset slab behind the featured story).
- Shadows: world cards, ticket cards, panels and form cards get a soft deep shadow; the recommended ticket card and magenta pills get a magenta glow.

## Signature elements

These make the style recognizable. Home uses all six; every other view keeps at least three (the header, the liquid edge and the pills always).

1. **Liquid edges.** Every band begins with a large, uneven wave of its own color rising into the band above, with a few rounded knobs (`.edge` with `#wave` or `#wave2`, mirrored with `.flip`). The wave is twice as wide as the screen and drifts sideways very slowly. The footer and the photo mosaic end every home page with one more.
2. **Black header with a magenta tickets block.** Brand mark and name, five uppercase links, the theme toggle and a full-height magenta "Tickets" block flush right; a teal notice bar with a magenta pill under it. Inner pages add a bright indigo sub-navigation with a round badge, a name in capitals and links.
3. **World cards.** A photo filling the top three quarters of an 18px-rounded card that fades into the place's own saturated color, with the name in 700 and the city in tracked capitals, centered at the bottom.
4. **Magenta pills.** The primary button is a solid magenta pill with white text and a glow on hover; every secondary button is a white pill with magenta text and a magenta border.
5. **Dark site, white paper sections.** White sections with lavender clouds interrupt the dark bands; the featured story sits on them in a white card with a plum frame and an offset purple-to-magenta slab.
6. **White ticket cards.** On a purple-to-teal band: a magenta and white segmented switch, then white rounded cards with a photo, a full-width colored label strip in capitals, a centered title and short lines, "Starting at" over a very large price and a one-line kids price, and a small centered magenta pill. The recommended card has a magenta frame and glow.

Also characteristic: a full-bleed photo mosaic that the band above pours over, the portal band with a paint-splash photo, square way cards with a white hairline frame and a black caption bar, white FAQ bars with a plus, original single-line drawings for values and steps, and a pure black footer with the places listed in magenta.

## Components

- **Header:** see signature 2. Five links at most (worlds, events, shop, journal, about); groups, FAQ and contact live in the menu sheet and footer. Below 1024px the links move into `#menu`, a `<dialog>` sheet sliding in from the right, and the menu icon turns magenta; under 420px only the mark shows.
- **Sub-navigation (`.locnav`):** bright indigo, a white round badge with the mark, the place or section name in capitals, then links; the current link has a wavy underline. World, about and journal pages use it (on the journal it is the topic filter).
- **Notice bar:** teal, one sentence, one small magenta pill, a close button that remembers the choice.
- **Hero and photo page heads:** a full-bleed photograph, a radial scrim, a centered white headline, one lead, and (on home) a magenta and a white pill. The next band's wave rises over the bottom.
- **Portal page head (`.phead.b-portal`):** for FAQ, contact, article and legal pages: the purple-to-magenta gradient with squiggle confetti.
- **World head (`.whero`):** a photograph with a dark glass panel on the left (kicker city, H1 name about 2.25rem, one line, a magenta and a white pill), then a teal anchor strip with links to the sections.
- **World card:** see signature 3. **Way card:** a 2:1 photo over a black caption bar with a chevron, square corners and a 1px white frame.
- **Promo strip:** a black card with a thin magenta frame, a photo on the left and one line plus a pill on the right.
- **Splash photo:** a photo clipped by the many-lobed `#splash` path, no frame.
- **Event row:** a square-cornered 16:10 thumbnail, then the date and time, the title, the place in `--accent` and the kind with its icon, in two columns separated by hairlines.
- **Experience tiles:** photos in a seamless 3-column grid, each with a dark label box outlined in magenta, uppercase pink text and a round magenta plus.
- **Ticket cards and the segmented switch:** see signature 6. The switch is a white pill holding two buttons; the selected one is magenta.
- **Values and steps:** centered, each with an 84px single-line drawing (`#l-*` symbols, 1.6px stroke in the text color), an H3 and two lines.
- **FAQ bars:** white bars in both themes, 4px corners, black text and a plus that turns into a cross, on a night band.
- **Facts list:** a 2px top rule and hairlines; terms bold, answers in text color.
- **Booking form:** numbered fieldsets (magenta number discs), world choices as outlined tiles, round steppers, a running total in a soft well, one full-width magenta pill.
- **Forms:** labels above 50px fields with a 1.5px border and 8px corners, errors in reserved space under each field (the submit button never moves), and a success card with a gradient check disc.
- **Product card:** a square photo, the name in 600, the maker muted, the price in the accent color. No buttons on the card.
- **Footer:** pure black, starting with a wave. Brand and a short tagline, three columns with white uppercase headings, the places as magenta underlined links with the city and a white "Coming Soon" tag, a dark grey rounded newsletter card with the email field joined to a magenta "Subscribe" pill, teal icons, then the legal line.

## Do and don't

- Do let photographs and band colors carry the color, and put reading-heavy content on paper. Don't make every section dark or every section light.
- Do start every band with a wave. Don't put waves on cards or inside a band, and don't use straight dividers between bands.
- Do keep magenta for actions, the tickets block, tabs and active chips; use `--magenta-ink` for magenta text on white.
- Do give every place its own `--tone` and keep it on its card and page. Don't reuse a tone for two places.
- Do use original single-line drawings for values, steps and help topics. Don't add stickers, mascots or copied artwork.
- Do write headlines in title case, short and inviting. Don't write all-caps headlines, exclamation marks or slogans stacked on slogans.
- Don't use emoji, icon fonts, glassmorphism blur, neon text shadows, tight negative letter-spacing or grey lead text on dark bands.

## Voice

Curious, warm and a little strange, then immediately practical. Invite people in ("Pick a portal and get lost", "Open every door") and answer the real questions right after: hours, address, how long a visit takes, what it costs, who it suits. Second person, short sentences, concrete details. No hype words ("epic", "mind-blowing"), no em dashes, no lorem ipsum, and no visitor numbers, awards, press quotes, reviews or prices the user did not supply.
