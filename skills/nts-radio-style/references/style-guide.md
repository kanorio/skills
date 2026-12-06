# Style guide

A black page, condensed capitals, and boxes drawn with one hairline. The interface is only black, white and grey; colour comes from the pictures, and the one exception is a small red dot that means "live". The design reads like a broadcast desk: dense, labelled, always showing what is on now.

## Tokens

| Role | Dark (default) | Light | Use |
|---|---|---|---|
| `--bg` | `oklch(0% 0 0)` | `oklch(100% 0 0)` | The canvas, the header, caption boxes |
| `--surface` | `oklch(14% 0 0)` | `oklch(96% 0 0)` | The members box in tracklists, picture placeholders |
| `--text` | `oklch(100% 0 0)` | `oklch(0% 0 0)` | All text and icons |
| `--muted` | `oklch(72% 0 0)` | `oklch(43% 0 0)` | Times, cities, frequencies, secondary lines |
| `--line` | `oklch(36% 0 0)` | `oklch(80% 0 0)` | Card frames, tag boxes, section rules, list dividers |
| `--rule` | `oklch(100% 0 0)` | `oklch(0% 0 0)` | The live bar's frame and dividers (full contrast) |
| `--accent` / `--accent-text` | white / black | black / white | Filled buttons, the members button, channel numbers |
| `--inv-bg` / `--inv-text` | white / black | black / white | The inverted reading panel |
| `--field` | `oklch(19% 0 0)` | `oklch(95% 0 0)` | The explore search box |
| `--live` | `oklch(63% 0.23 27)` | same | The "on air" dot, the current schedule slot, switches |

Light is a straight inversion: every rule keeps its meaning, only black and white swap. Pictures never change between themes.

## Typography

One variable family, Archivo, used at two widths.

- **Condensed capitals** (`font-stretch: 72%`, uppercase): every heading, label, navigation word, button, tag, date and city. Bold (700) for headings, titles, buttons and tags; regular (400) for navigation, dates and cities.
- **Reading text** (`font-stretch: 100%`, sentence case, 13px / 18px, letter-spacing 0.1px): descriptions, tracklist song titles, form hints, footer sentences. Use the `.desc` class.
- Scale: 62px / 62px (members and 404 headline), 42px / 42px (statements on banners and about blocks), 28px / 32px (page titles), 24px / 28px (section titles inside a page), 22px (caption-box titles), 18px / 20px (home section titles, day headings, resident names with 1px tracking), 15–16px (card and result titles), 14px (navigation, live bar), 11–12px (dates, cities, frequencies, "view all"), 10px (tags).
- Headings are tight (line-height equal or close to the size) and never get negative letter-spacing. Large type is reserved for a few statement blocks; most of the site is 14–18px capitals.

## Layout and spacing

- Full width with a 16px gutter (12px on phones). Cards, tiles and residents sit in four columns at 1440 with 16px gaps; three at 1180 and below; one (home rows scroll sideways) on phones.
- Sections on a page are separated by a 1px `--line` rule across the full width, with the section title and a small "view all" link on one line at the top left.
- Narrow content is centred: the schedule (980px, rows about 700px wide inside it), search results (760px), rotations (928px) and the members page.
- Spacing steps: 4, 8, 12, 16, 24, 32, 48, 64px. Inside a card the picture is inset 8px from the frame.

## Surfaces and depth

Flat. No shadows, no rounded cards, no gradients behind text. Depth comes from boxes: a solid black (or white) box laid on a picture, or a 1px hairline around a card. The only inverted surface is the reading panel on an episode and on a rotation page.

## Signature elements

1. **The two-channel live bar.** Under the 50px header, a 34px bar framed by full-contrast hairlines: "on air" with a blinking red dot, then each channel as a filled number square, a play triangle, the show name in bold capitals and its city on the right, divided by vertical hairlines; four square icon buttons at the end: the up-next drawer, the full schedule, the latest tracklist and mute. On phones the channels stack into two rows and a slanted tab hangs from the bar's right edge with the drawer and schedule buttons.
2. **Hairline cards with boxed tags.** A 1px frame, the picture inset, date left and city right in tiny capitals, a bold capital title, and at the bottom a row of genre tags, each in its own 1px box. Tags line up along the bottom of every row.
3. **Solid caption boxes on full-bleed pictures.** Any sentence placed on a picture sits in a solid `--bg` box: the carousel caption, the show head, the about blocks. A square filled play button sits just above or beside the box.
4. **The inverted reading panel.** The thing being read (an episode, a rotation) gets one panel in the opposite colours, overlapping the picture on desktop and following it on phones.
5. **Small live signals.** The red dot, the red edge on the current schedule slot, the mini player that appears at the bottom left once something plays.

## Components

- **Header:** wordmark left, navigation words in regular capitals, the members link as a filled box; search field with an underline, a "log in" link with a person icon, theme toggle and a "more" button on the right. Below 960px the words move into the more menu; below 700px the search field and the log-in link become icons.
- **Buttons:** filled (accent fill, square, bold capitals, 36px), outline (1px `--text`), text links in bold capitals with an underline. The only rounded controls are the follow pill and "back to now".
- **Tags and chips:** tags are 10px bold capitals in a 1px box; chips (filters) are 30px high, bold capitals, hairline box, filled when pressed.
- **Carousel:** a 16:9 stage beside a 220px rail; caption box bottom left, a thin progress line, a counter like "2 / 5", square arrow buttons.
- **Schedule:** each day heading (weekday bold, date regular) sits on a hairline; the rows below have no rules between them and are 64px tall: time range in muted capitals, show name in bold capitals linking to the show, a marker button to save the slot. The current slot gets a red left edge and "on air".
- **Result row:** a 16:9 thumbnail, a bold title, a muted line of kind, date and genres, two lines of reading text, a chevron.
- **Tracklist row:** a muted timestamp column, the artist in bold capitals, the title in reading text below, and a 34px hairline square with a vertical three-dot icon on the right that opens a small menu (episodes with this artist, episodes with this record). A hairline box with a filled button breaks into the list after the third track.
- **Forms:** labels in small bold capitals, inputs with one bottom hairline, errors in reading text below with space reserved, success replaces the form and repeats what was sent.
- **Picks row:** one row of cards that scrolls sideways on its own (scroll snap, works without JavaScript), with two square hairline arrow buttons at the right of the heading that page it and grey out at either end.
- **Funding tiles:** one row of pictures whose widths follow each share, the label in bold capitals top left and the share in a 46px bold figure bottom left; on phones they stack, taller for bigger shares.
- **Footer:** two centred columns (links, newsletter), then the mark, one capital line about the station, a row of 44px hairline squares with plain line icons (photos, video, chat, feed, email), and small legal links.

## Do and don't

- Do keep every corner square, except the follow pill and "back to now".
- Do put every heading, label and button in condensed capitals, and every sentence longer than a line in normal-width reading text.
- Do put sentences that sit on pictures in a solid box; only one- or two-word tile labels sit straight on a darkened picture.
- Do keep the live bar on every page and the play state in sync between the bar, the page and the mini player.
- Don't add colour to the interface: no coloured buttons, cards, tags or section backgrounds.
- Don't use shadows, gradients behind text, or large rounded shapes.
- Don't enlarge body text or headings to fill space; the density is the point.

## Voice

Short, plain and specific, like a presenter reading the next item: who, where, when, what it sounds like. Titles are names and episode subtitles, not slogans. Numbers and places carry the copy ("Monthly from Rotterdam", "two hours, one take"). Calls to action are two or three words ("Become a member", "Back to now", "Send the pitch").
