# Style guide

The look in one sentence: a white page with a stacked monospace wordmark, monospace capital navigation and a festivals mega menu, a full-bleed photo carousel under it, then alternating full-width bands (white, sand, coral, sand) holding dot-grid festival posters, a colour-dotted month calendar, news on coral, photo cards for tours and radio shows, with outline pills for most actions and one mint pill for the account and for buying.

## Tokens

All values live as CSS custom properties on `:root` in `assets/template.html`, and as data in `tokens.json`. Change them there, never inline.

| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--bg` | white | warm near-black | the page, the header, the menu, white sections |
| `--surface` | sand | warm charcoal | full-width sand bands (agenda, radio, plan) and every inner page |
| `--surface-2` | white | a step lighter | panels and cards that sit on the sand: calendar, event list, tours, radio, ticket rows, forms |
| `--text` / `--text-muted` | near-black / warm grey | warm white / light grey | headings and body / ledes, dates, venues |
| `--border` | sand hairline | dark hairline | list rows, dashed date dividers, fields |
| `--accent` / `--accent-text` | mint / dark green | mint / dark green | the account pill, BUY, "On sale" chips, the basket count, the success bar |
| `--coral` / `--on-coral` | bright coral red / white | deeper coral / white | the news band (white only at large sizes: headings, 19px bold titles), "Sold out" and "Few left" chips (ink text), the plus that opens ticket details |
| `--coral-ink` | darker coral | light coral | coral as small text: SOLD OUT on a tour date |
| `--link` | burnt orange | light orange | links inside reading text and the `\ ` side links |
| `--ink` / `--on-ink` | near-black / white | black / white | the archive band before the footer, the selected ticket tab, filter panels, breadcrumb boxes |
| `--footer-a` / `--footer-b` | mid grey / a step darker | dark grey / darker | the two halves of the footer |
| `--c-festival`, `--c-tours`, `--c-radio`, `--c-club`, `--c-talks` | five programme colours | the same | calendar dots, event tags, the outlines of the agenda filters |
| `--dot-page` | 9% black | 13% white | resting dots on page-coloured posters and tiles |
| `--commit` | deep teal | light teal | the uppercase heading of the commitment card, the venue in schedule headings, the save stars |

Coral and mint are the only brand colours in the interface. The programme colours appear only as dots, tag fills and filter outlines, always next to a text label. Photographs and posters bring every other colour.

The template follows the system setting until the visitor uses the toggle, then remembers the choice. Both themes are complete; the festival posters keep their own pale grounds in the dark theme, like printed paper.

## Typography

- **Three families, three jobs.** **Mona Sans** (an open grotesque with a variable weight axis) sets headings, card titles, navigation-sized copy and short text on photographs. **Chivo Mono** (an open monospace) sets the wordmark, the navigation, every label, button, chip, tag, date and price prefix. **Gelasio** (an open text serif) sets reading: article and artist stories, FAQ answers, legal text, practical notes, the artist names, times and stages in the schedule, and the drop cap.
- **Headings are plain and medium.** Section headings (`.h-sec`: "Festivals", "Agenda", "News") are Mona Sans 520 at up to 56px, letter-spacing -0.02em, sentence case, left-aligned, never uppercase. Carousel titles are only about 36px. Card titles are 600 to 800 at 16 to 28px; artist names on the artist page are 850 at about 44px.
- **Everything small is monospace capitals.** `.label`, `.meta`, nav links, pills, chips, filter buttons, field labels: Chivo Mono 450 to 800, 11 to 14px, uppercase, letter-spacing 0.03 to 0.08em. Dates are written as data: `28/11/2026 | VELAMAR | SALA FARO`, `27 / 11 / 26`.
- **The wordmark** is the brand name in Chivo Mono 800, uppercase, stacked on two lines with tight leading (`.mark`). Use the user's real logo if they have one.
- **Poster words** are lowercase Mona Sans: the series name in 800, the place in 400 (`onda larga velamar`), with the date in small lowercase mono under it. Lineup names on the typeset poster are uppercase Mona Sans 750 in three sizes.
- Reading text is Gelasio 400 at 16 to 17px, line-height 1.6 to 1.65, at most about 40em wide; its subheads are Gelasio 700. Links inside it are orange and underlined.
- **The schedule** uses the serif: artist names Gelasio 700 at 17px, time and stage Gelasio 400 at 14px in normal case; only the day heading and the header row are mono capitals.
- **The wordmark** is Chivo Mono 800 at about 30px, stacked, with slightly open letter-spacing (0.03em).
- Sizes: display (carousel titles) `clamp(26px … 36px)`, section heading `clamp(36px … 56px)`, H2 `clamp(28px … 40px)`, H3 22px, body 16px, labels 12 to 13px.

## Spacing, layout and radius

- Page width 1440px with a narrow fluid gutter (16 to 28px): content runs almost edge to edge, like a programme board. Sections take 56 to 104px of vertical padding (`--sec`).
- **Bands alternate** at full width: white (festivals, tours, lineup), sand (agenda, radio, plan, every inner page), coral (news), ink (the archive band that closes the home page). The footer is two greys side by side. Never two coral bands on one page.
- Grids: four posters or radio cards across, two under 1100px, one on phones. Tours on home: one large feature card spanning two rows beside four smaller cards.
- A section opens with its big heading on the left and its filters or a "See all" text link on the right, on one line when it fits (`.band-head`).
- Radius: 8px for panels and cards, 6px for pictures and posters, 4px for fields, fully round for pills, round for dots. Ticket rows and tabs are square.

## Surfaces and depth

- White panels on sand, no borders. Tour cards alone carry a soft shadow (`--shadow`); everything else is flat.
- The carousel has a dark gradient from the bottom left so the white copy reads on any photograph.
- Hairlines and dashed hairlines divide list rows and the dates inside a tour card.

## Signature elements

These make the style recognizable. Home uses all of them; every other view keeps at least three (the header, a band, the pills).

1. **Monospace capitals for navigation and every label.** The header reads FESTIVALS TOURS AGENDA RADIO NEWS ABOUT in bold mono capitals, with a stacked mono wordmark on the left and the pills on the right.
2. **The full-bleed photo carousel.** Edge-to-edge photographs, a mono kicker, a large white headline, one line of text and one white pill at the bottom left; thin chevrons at the edges and a pager of outlined dots in the middle.
3. **Dot-grid posters.** Every festival, tile and the 404 is a grid of resting dots in which two loose rows light up in the programme palette, with the name set in lowercase over a clean strip. Posters are drawn by the script from the name, so each one is different and the same on every visit.
4. **Full-width sand, coral and ink bands.** Agenda and radio sit on sand; news sits on coral with white titles, a sideways rail of cards and a white "See all" pill; an ink band with an archive rail closes the home page.
5. **The colour-dotted calendar.** A month grid in which each day with events is outlined and carries one dot per event in its programme colour, beside a "next events" list with a big day number, coloured tags and square ticket buttons.
6. **The schedule table.** A lineup is also a table per day: a mono heading with the venue in teal, a grey header row (artist, time, stage), and rows with a star to save, a small dot thumbnail, the name, the time and the stage.
7. **Outline and mint pills.** Most actions are outlined mono-capital pills (TICKETS, BUY TICKETS, SEE ALL); the account pill, BUY on ticket rows and "On sale" chips are mint. White pills only on photographs.

## Components

- **Header** (`.hd`): sticky, white, 76px: wordmark, mono capital links, then small capital text links (HELP, CONTACT, PRESS), a search icon, a hairline, the theme toggle and the two pills. "Festivals" has a chevron that opens the **mega menu** (`#mega`, also on hover with a mouse): festival tabs in mono capitals, the festival name in 800 at about 52px, a mono date line, a `> ` link, a black Tickets pill and four columns of links under grey mono labels. When the links do not fit (measured, not by breakpoint) they move into the full-screen `<dialog>` menu: capital sans links on hairlines (Festivals with a chevron), then small mono links, with the Tickets pill and a close button at the top. The "Tickets" pill shows a mint count when the basket has tickets.
- **Carousel** (`.hero`, `.slide`): stacked slides cross-fade; one `h1` in the first slide, `h2` in the others; arrows, dot pager, swipe on touch; advances every 6 seconds only on the home view, only without reduced motion, and pauses on hover and focus.
- **Festival card** (`.fest`): poster, mono label, name, mono date and venue.
- **Agenda** (`.agenda`): filter buttons outlined in programme colours (`.fbtn[data-c]`), the month panel (`#cal`, built from the list), and the event list (`#events`, the source of truth; each `li` has `data-date` and `data-cat`).
- **News card** (`.ncard`): 4:3 picture, mono meta, title. On home they ride a horizontal rail with scroll snapping.
- **Tour card** (`.tour`): wide picture, name, dated rows (`date | city | room`) with a coral "Sold out" on the right, and a full-width outlined BUY TICKETS pill pinned to the bottom. A fully sold-out tour gets a coral badge and a disabled pill.
- **Radio card** (`.rcard`): a cover in a gradient with the show name in big mono capitals, a round outlined play button, mono date, bold title, a line, outlined tag chips. Playing shows level bars on the cover; one show plays at a time.
- **Dot-field page head** (`.dotfield`): inner pages (tickets, tours, radio) open with the mono kicker and big title on the left and a field of large lit dots on the right that fades out before the text; on phones the field becomes a strip above the title.
- **Ink filter panel** (`.fpanel`): a near-black box with a mono label over a dashed rule, then outlined chips (filled white when chosen) and, for the lineup, a search field.
- **Breadcrumb box** (`.crumbs`): mono capitals on ink, links underlined, the current page in mint; on the artist page it sits on the photograph, with round portraits of the previous and next artist at the edges and a mint heart beside the name.
- **Artist page** (`.show-hero`, `.dcard`): a full-bleed portrait with the name in white, then a "Tickets" column of date cards (name, mono date line, price, mint BUY) beside the story with a large drop cap.
- **News mosaic**: one large tile with the title over the picture, two split tiles beside it, then cards; each with a mint tag chip.
- **Footer** (`.ft`): two greys side by side. Left: the white stacked wordmark, a hairline, then a row of smaller festival marks (every other one dimmed). Right: "Subscribe to our newsletter" over an underline-only field with a small triangle button, a language switch divided by hairlines, a round-ended outlined strip of icon links, and a column of small links.
- **Home tours** (`.spot`): one large picture with the name in capitals, the dated lines and a small outlined Buy pill; beside it a three-column grid of pictures with capital names and dates, no cards and no buttons, ending in an "All tours" tile.
- **News mosaic**: from 1100px the news page is seamless (no gaps, square corners): a large picture tile with the title over it, two split tiles (picture and text, sides alternating), another large tile, repeating.
- **Side links** (`.toc`): white boxes with orange mono capitals after a `\ `, as the table of contents of a long page (help); text links start with `> `.
- **Ticket row** (`.trow`): coral plus that opens details, bold name, `|` then a mono kind, a status chip, "FROM" + big price + "+ fees", and a mint BUY pill. Rows sit 8px apart on sand under square tabs; the selected tab is ink.
- **Basket** (`.basket`): lines with a stepper, subtotal, booking fee and total, then the checkout form.
- **Typeset lineup** (`.lu`): days separated by a rule, a mono date, one headliner row, one second row, one third row, names separated by middle dots and never broken.
- **Dot tiles** (`.tile`): a short row of dots above a lowercase two-weight word, as quick links.
- **Forms**: mono capital labels, square fields, pill choices for topics and genres, errors floating under each field, a success panel with a mint edge.

## Do and don't

- Do keep headings in sentence case and labels in mono capitals; don't uppercase the big headings or set body text in mono.
- Do keep the bands full width and alternating; don't box sections inside cards with borders.
- Do let posters be generated dot grids or the user's real posters; don't draw logos or mascots.
- Do keep one coral band per page and coral for scarcity (sold out, few left); don't use coral for ordinary buttons.
- Don't add more than one mint action in a row of buttons; outlined pills are the default.
- Don't add drop shadows to anything but tour cards and the menus.

## Voice

Plain, specific, a little dry, like a festival office that has done this for years. Lead with names, dates and places ("Santa Lúa opens at the racecourse this weekend"). Labels are nouns in capitals (LINEUP, TICKETS, SEE ALL). No exclamation marks, no "unforgettable", no "epic". Practical answers in full sentences: tram times, doors, what you can bring.
