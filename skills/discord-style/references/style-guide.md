# Style guide: Discord style

The look in one sentence: a deep blurple night sky full of sparkles on the home page, a blurple sky that fades into black space on every other page, enormous glass frames with huge rounded corners that hold bright media panels, soft 3D toys floating around the content, wide heavy uppercase titles, and a word marquee and a giant wordmark as bookends.

## Tokens

All values live as CSS custom properties on `:root` in `assets/template.html`; `tokens.json` has the same values as data. The night is the default whatever the system says (`:root`, `color-scheme: dark`); the day is `:root[data-theme="light"]`, reached through the toggle and remembered. Change values there, never inline.

| Token | Night (default) | Day | Use |
|---|---|---|---|
| `--sky-0` / `--sky-1` / `--sky-2` | near-navy / indigo / bright blurple | near-white lavender / pale lavender / periwinkle | the home page gradient, top to middle |
| `--sky-glow`, `--sky-art` | violet haze; `illustrations/sky.svg` | pink haze; `illustrations/sky-day.svg` | glows and the tiled sparkle field on the home page and the sign-up sky |
| `--space-top` / `--space-mid` / `--space` / `--space-rise` | blurple / indigo / near black / deep indigo | periwinkle / pale lavender / near white / pale lavender | inner pages: a full-width sky with sparkles at the top, black from about 860px, blurple rising into the footer |
| `--paper` | lavender | the same | posts and patch notes (reading pages) |
| `--glass` / `--glass-line` | white at 22 to 6 percent / white hairline | white at 92 to 55 percent / blurple hairline | frames, cards, event rows, panels, plan cards |
| `--tile` / `--tile-line` | solid dark grey / faint hairline | white / blurple hairline | directory tiles, job cards, timeline cards, plan table columns |
| `--card-solid` / `--well` | grey card / darker field | white / pale lavender | the sign-up card and its fields |
| `--hover`, `--field`, `--ghost` | white at 12, dark ink at 50, white at 10 percent | blurple tints | hovers, inputs, the translucent second button |
| `--ui` / `--ui-2` / `--ui-text` / `--ui-muted` | dark grey-indigo product card | white product card | the small product cards inside media panels |
| `--text` / `--text-muted` | white / lavender grey | deep indigo / slate indigo | body and leads |
| `--accent`, `--blurple` | blurple / white text | the same | the blurple button, picked choices, the menu sheet |
| `--btn` / `--btn-text` | white / near black | deep indigo / white | the main button |
| `--link` | light periwinkle | deep blurple | text links and focus rings |
| `--pink`, `--mint`, `--sun`, `--col-star` | candy pink, mint, sunshine, violet | deeper versions | badges, highlighted perks, the recommended plan column |
| `--g1` / `--g2` (`.g-pink`, `.g-mint`, `.g-blurple`, `.g-sun`, `.g-sky`) | a dark base and a bright glow | the same in both themes | media panels, date tiles, icon tiles |

Blurple is the brand. White carries the main action on the dark; blurple carries the second one. Bright colour lives inside media panels, date and icon tiles, number tiles, the plan and closing panels, tags and toys; the canvas itself is sky, space or paper.

## Typography

- **Unbounded** (500 to 900), a wide, round, heavy display face, sets every page and section title in uppercase, plan names, prices, versions, date numbers, timeline dates and the wordmark. **Manrope** (500 to 800), a friendly grotesk, sets everything else.
- Page H1: up to 4.5rem (72px), weight 800, uppercase, line height 0.9, tracking -0.02em. Home hero H1: up to 3.5rem. Section H2: up to 3rem (48px), 800, uppercase, line height 0.94. Titles inside frames and closing panels: up to 2.25rem. The finale: up to 3.75rem. The plans page slants its title, plan names and table heads (a synthesised italic: Unbounded has no italic).
- Reading pages switch: the article or patch-note title is Manrope 600 in sentence case (up to 3.5rem), and its section heads are Manrope 600 at up to 2rem.
- Card and tile titles are Manrope 600 at 20 to 21px in sentence case. Leads, frame paragraphs and article text are 18 to 20px with a line height of about 1.5; body is Manrope 400 at 17px. Footer column heads are small muted Manrope, not capitals.
- The wide face fills lines fast: keep titles to two or three lines (three to seven words) and never set body text in it.

## Spacing, layout and radius

- Content width 1240px with a 16 to 48px gutter; the header bar spans 1360px; articles, patch notes and FAQ sit in 780 to 900px; plans and the comparison table in 1060px.
- Home sections are tall: 72 to 128px between frames. Inner pages open with a centred page head (uppercase H1 limited to 15ch, lead, sometimes a search field or a switch) with a toy on each side, and most close with a gradient panel.
- Radii: frames 64px, plan and closing panels 56px, media panels 44px, job and timeline cards 48px, number tiles 32px, cards and rows 28 to 30px, product cards 20px, directory tiles and buttons 12px, tabs 12px, tags 8px, the sign-up card 16px with 8px fields. Full pills only for the billing switch, choice pills and the highlighted perk; the header button is a soft 16px.
- On phones frames drop to 40px and media to 28px, copy goes above the media, toys shrink to 60 percent and page-head toys hide.

## Surfaces and depth

- The home page is the sky: a vertical gradient from near-navy to bright blurple and back, two soft glows and a tiled field of four-point sparkles, pixel squares and dots. It scrolls with the page (never `fixed`).
- Every other page opens under a full-width sky: a vertical blurple gradient with the sparkle tile behind the header and page head, fading to near black by about 860px, with blurple rising again into the footer. The plans page runs magenta to purple instead. The 404 page is plain white.
- In the day theme the home page keeps a blurple sky at the top, with night ink in the hero and the header over it, then turns pale lavender.
- Reading pages (posts, patch notes) are flat lavender paper with dark text; the header follows.
- Glass containers are a diagonal white gradient at low opacity plus a 1px inner hairline; on space they read as dark grey. Directory tiles, job and timeline cards are solid tiles.
- Media panels, number tiles, plan and closing panels are opaque and saturated: a dark base with a bright glow rising from one corner.
- Real shadows only on floating things: product cards inside media, the hero screen, the menu sheet, the sign-up card, the reading pill, toasts and the scrolled header pills.

## Signature elements

The home page uses the first seven; every other page keeps at least four (space or paper, uppercase titles, toys, and the footer wordmark always ship).

1. **The night sky.** Deep blurple gradient with tiled sparkles and a few twinkling four-point stars (`.tw`) on the home page; on every other page a blurple sky with sparkles at the top that fades into black space.
2. **The double frame.** A glass slab with 64px corners holding a 44px media panel on one side and an uppercase H2, a paragraph and an arrow link on the other; rows alternate sides (`.frame`, `.frame.flip`). The media holds art (`.media.pad` with an image) or a small product card (`.ui`) such as a playtest card, a leaderboard, patch notes or a platform grid.
3. **Floating toys.** Soft 3D objects (planet, cube, star, gamepad, mushroom, heart, coin, gem, a moth mascot) drift around the hero, peek over the top edge of frames (`.toy.peek`), flank page heads and sit on the corners of closing panels; the far ones are blurred (`.toy.far`).
4. **Wide heavy uppercase titles.** Unbounded 800, two or three short lines, centred on inner pages.
5. **The hero.** Title and lead on the left, a slightly tilted screen with key art on the right, toys around it and a product card overlapping its corner, then two large buttons centred under both columns (white, then blurple).
6. **The word marquee.** A translucent band of huge uppercase words separated by the brand mark, sliding sideways.
7. **Bookends.** The finale line, one button and a row of toys standing on the footer; a blurple footer whose giant wordmark, solid pale lavender and as wide as the page, sits on the bottom edge. The header floats: a bar at the top, two white pills (brand and tools) once you scroll.
8. **Lavender reading paper.** Posts and patch notes switch to paper with a wide rounded art panel, a centred category, title, author and date, and a dark reading pill fixed near the bottom (paper or night, jump to a section).

## Components

- **Header:** transparent; brand mark and Unbounded wordmark, six links centred, the theme toggle and a small white button with 16px corners. After 40px of scrolling the links hide and the brand and tools become white pills with a blurple button and a menu button. Below 1200px the links live in the sheet.
- **Menu sheet:** solid blurple, full height (a 460px side panel on wide screens), brand and a square close button on top, links as large rows split by white hairlines with chevrons, one white button at the bottom.
- **Product card (`.ui`):** dark (night) or white (day) card, 20px corners, a bold head row with a live dot or icon, list rows on a lighter fill with tabular numbers on the right, a seat meter (mint to sun gradient), an avatar stack and a full-width button.
- **Directory tile (`.card.srv`):** solid tile with 12px corners and a hairline, a 2:1 banner, a 54px gradient icon tile with a toy overlapping the banner edge, a 20px title, a muted line and a meta row of dotted facts (status dot coloured).
- **Post card (`.card.bare`):** no container: a 32px-cornered picture, a muted category, a sentence-case title and the date.
- **Tabs (`.chip`):** 48px, 12px corners, muted text; the selected one gets a grey translucent fill and hairline.
- **Search (`.search`):** a 60px translucent field with 12px corners and a search icon, under the page lead.
- **Event row:** glass row, a 78px gradient date tile (month in tracked caps, day in Unbounded), title and meta, then a seat meter and a small button on the right.
- **Patch notes:** the article skeleton on paper: wide art, centred category, title, author and date, then one H2 per update (game, version and name), the date and a list of New, Fixed and Balance rows.
- **Plans:** two cards with 56px corners: a glass card with a translucent outlined button, and the recommended card in a violet gradient with a light hairline, a white button, "Everything in …, plus" and one perk in a glowing mint pill. Plan names are uppercase Unbounded. Under them a comparison table: feature rows split by hairlines, uppercase gradient band rows for groups, the middle column on a solid tile and the recommended column on violet with a Popular tag on top, check marks and crosses.
- **Sign-up card:** the header keeps only the brand and the footer is gone; a 500px solid card centred on an illustrated sky that runs under the header: centred title and line, small uppercase labels with a red asterisk on required ones, flat 46px wells, choice pills, a full-width blurple button, a small line with a link under it. An invite note above the form names the event or plan from the link.
- **Closing panel (`.cta`):** a blurple-to-pink gradient slab with 56px corners, an uppercase title, a line, a white button and two toys on its corners.
- **About:** the story frame, a timeline of solid cards alternating on a centre line with dots and uppercase dates, three blurple number tiles with huge Unbounded figures, the team, open roles as large solid cards (tag on top, title and place at the bottom).
- **Forms:** 52px fields with 12px corners on `--field`, a thick periwinkle ring on focus, errors in reserved space under each field, choice pills, and a success panel with the mascot that repeats the visitor's name and email.
- **FAQ:** uppercase group titles, questions as rows split by hairlines with a plus on the right that turns into a minus.
- **404:** a white page: a blurple uppercase title on the left, a line and three text links under it, the mascot on the right.
- **Footer:** blurple gradient band, mark, a short line, a language select, "Follow along" with three plain icon links, four link columns with small muted heads (an accordion on phones), the legal line, the giant wordmark shown whole with a small gap under it.

## Do and don't

- Do keep the home page on the sky, inner pages on space and reading pages on paper, and put colour in panels, tiles and toys. Don't add grey or white bands across the page.
- Do use huge corners on frames, media, plans and closing panels, and small 12px corners on directory tiles and buttons. Don't use square corners or full-pill main buttons.
- Do alternate frame sides down the home page. Don't stack two frames with the media on the same side.
- Do keep toys at the edges of text, peeking over frames, flanking page heads or on panel corners. Don't let a toy cover a word.
- Do set page and section titles in uppercase Unbounded; switch to sentence case Manrope only for reading pages, cards and body.
- Do use real product cards inside media (events, scores, notes) for whatever the site is about. Don't build a fake chat client or message thread.
- Don't use emoji, icon fonts, stock photos as decoration, or anyone else's mascot or logo.

## Voice

Friendly, playful and short, like a good host. Speak to "you" and "friends"; promise a feeling plus a plain fact ("Games you can finish in one evening"). Jokes are welcome in small doses ("Burgers float; so do the orders"). No hype words, no exclamation marks, no em dashes, no invented player counts, ratings or press quotes.
