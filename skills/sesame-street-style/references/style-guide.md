# Style guide: the colour-coded playground

The look in one sentence: a white header with a row of saturated pill buttons, one colour and icon per section, over full-bleed canvases painted in that same saturated colour and sprinkled with faint paper confetti; small white-framed tiles with round corner badges, light airy titles, and a calm grey grown-ups side held together by one green.

## Tokens

All values live as CSS custom properties on `:root` in `assets/template.html`, written as `light-dark(light, dark)` so one line holds both themes; `tokens.json` has the same values as data. Change them there, never inline. The theme follows `color-scheme`: `:root` uses `light dark` (the system setting), and `data-theme="light"` or `"dark"` on `<html>` pins one.

| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--bg` / `--surface` | white / white | deep slate / one step lighter | header, drawer, panels, cards |
| `--page` | pale grey (#f8f8f8 family) | near black | the page behind grown-ups panels, the home shelves band |
| `--surface-2` | light grey | lifted slate | grey pill, stage fill |
| `--text` / `--text-muted` | charcoal / warm grey | near white / grey | headings / body, tile names, meta |
| `--border` / `--border-strong` | pale grey / mid grey (3:1) | the same roles | dividers / inputs, radios |
| `--frame` | white | lifted slate | the 4px frame of every tile, the stage, friend cards, badge rings |
| `--accent` | green | light green | links, outline pills, green titles, ticks |
| `--green` | green fill | the same | primary pill buttons, footer, grown-ups banner, check circles |
| `--sky`, `--orange`, `--magenta`, `--purple`, `--red` | five section fills | the same | pills, badges, player strips, banners |
| `--cv-sun`, `--cv-sky`, `--cv-orange`, `--cv-magenta`, `--cv-purple`, `--cv-red` (+ `-2`) | the saturated section colour itself (and a deeper band) | a deeper but still saturated version of the same hue (home is a dark mustard, never navy), so one section, one colour still reads at night | full-bleed kids' canvases |
| `--cc` | white paper at 38% | white paper at 14% | the confetti |
| `--new` | blue | the same | the "New!" flag |
| `--focus` | ink | sunshine yellow | the 4px focus ring (white on purple, red and fills) |

**One section, one colour.** Each kids' section owns a colour: games sky, stories orange, making magenta, friends purple, favourites red, and the home page is the yellow canvas. The colour shows in five places at once: its header pill, the canvas of its pages, the deeper band under the header, the badge on its tiles and the strip on top of its player. Never give two sections the same colour.

**Canvases are saturated, fills are deeper.** A canvas is the bright colour itself, edge to edge; almost no text sits on it, because everything readable sits inside white frames. The pill, badge and strip fills are a step deeper than the canvas so their white labels pass (titles and pill labels are large text, 3:1; banner and button text 4.5:1).

**Why games are a deeper blue.** The pill, badge and strip fills sit a step deeper than their bright canvas (games most of all: the bright sky canvas cannot carry white labels), so the white labels keep their contrast. Keep that step when you change the palette.

**Green runs the grown-ups side.** Primary buttons are green pills, secondary buttons are green outline pills, titles on white panels are light green, the footer is green and the grown-ups banner is green. On a coloured canvas the secondary button is a white outline pill.

**Grown-ups pages are grey with white panels.** Classes, timetable, booking, about, contact, privacy and search sit on the pale grey page, with content in white panels or white cards. A page either opens with a coloured banner (light white title, one line, two friends cut out at the bottom edge) or with a white title band (light title on the left, a "Filter by" select or a search pill on the right) above the grey.

## Typography

- Two families. **Figtree** sets the wordmark, titles, pills, buttons, the header links and the story text. **Andika** (400 and 700) sets body copy, tile and card names, leads, lists and forms; its single-storey a and g are kind to early readers.
- Titles are light. Page titles: Figtree 300 at 48 to 60px (`clamp(2.5rem, …, 3.75rem)` on banners, up to 3rem on panels). Section titles: 300 at up to 2.5rem, green on white. Small headings: 400 at 1.5rem. Bold (700) is for pill labels, buttons and the wordmark (800).
- Tile and card names are small: Andika 700 at 16 to 17px in grey, on one line with an ellipsis. Body is Andika 16px, leads 18 to 20px, line-height 1.5 to 1.6, grey.
- Uppercase only in two places: the header links ("CLASSES │ GROWN-UPS ≡") and the footer column heads, both 13 to 14px Figtree 700 with 0.08em tracking. Everything else is sentence case. No italics, no negative letter-spacing.
- Pill labels are 19px 700 so they count as large text on their fills.

## Spacing, layout and radius

- Content width 1300px with a fluid 16 to 40px gutter. Canvases and banners are full-bleed; their content sits in the same width.
- Kids' lists: the band under the header, then a grid of four columns whose first tile spans two columns and two rows. Gaps 22 to 24px. No heading on the canvas (the H1 is visually hidden): the lit pill and the colour say where you are.
- The home page opens with a mosaic: one big tile over two rows, two tiles and two round portraits.
- Grown-ups pages: 28 to 48px between panels, 24 to 56px inside them.
- Radius: full pills for every button and header pill; 4px for tiles, cards, panels, inputs and the stage; 8px for the home promo cards, info panel and friend cards; circles for badges, portraits, age buttons, arrows and swatches.

## Surfaces and depth

- **The white frame.** A tile is a 4px white frame around its picture with 4px corners and one short soft shadow (`0 3px 6px` at 10% black), like a photo print lying on the canvas. The same frame wraps the stage, the friend cards and the info panel. In dark mode the frame is a lifted slate.
- On hover a tile lifts 4px and tilts slightly, like paper picked up by a corner.
- The header carries a soft shadow under it instead of a border.
- No gradients, no glass, no blur.

## Signature elements

These make the style recognisable. The home page uses all of them; every kids' page keeps at least five, every grown-ups page at least three (header, drawer, green footer).

1. **The pill header.** A white bar with the wordmark, a row of saturated pills (each with its own colour, a 28px solid white icon and a white label), and quiet uppercase links on the right: "CLASSES", a thin divider, "GROWN-UPS ≡" and the theme toggle. The current pill keeps its fill and grows a small downward tail, like a speech bubble pointing at the page. Below 1320px the pills become round icon buttons; below 640px they take their own evenly spaced row.
2. **The saturated canvas and its band.** Each section's pages sit on a full-bleed canvas in that section's colour with faint confetti (bars, rings, triangles, zigzags, dots), and a deeper band right under the header holds the filters.
3. **Framed tiles with corner badges.** The small white-framed tile, a picture on top, a short grey name below, and a 44px round badge in the section colour, ringed in white, on the picture's bottom-right corner. New items get a small blue rectangular "New!" flag that sticks out of the top-left edge.
4. **Round portraits.** Characters appear in circles: in the home mosaic (with a badge), in the band as small filter buttons without names (a green circle with a yellow star means everyone), as answer buttons in games and on the friend cards (with a ring in their colour).
5. **The player.** A game or story opens as a full-screen layer on its section colour that covers the site header: a strip in the deeper fill with the title in light white type, an ⓘ for grown-ups, a heart, and a round outlined ✕ that returns to the page the player was opened from. The stage sits centred in a white frame with big white chevrons straight on the colour either side, and the list continues below.
6. **The street of friends.** The friends page is one wide illustrated scene under the purple band, with the cast standing in it; tapping someone picks their card.
7. **The green grown-ups system.** GROWN-UPS ≡ opens a white drawer from the right (search pill, red round ✕, a list with chevrons and dividers, a grey pill at the bottom); grown-ups pages are grey with white panels, green titles and green pills; the footer is green with a white "made at" strip above it.

## Components

- **Header:** see signature 1. Not sticky.
- **Drawer:** white, 360px, slides in from the right over a dim shade; Esc, the shade and ✕ close it; focus stays inside while it is open.
- **Band:** a strip of `--cv-*-2` with a green star circle for everyone and one small round portrait per character, the same on games and stories; the pressed portrait gets a white ring and a soft outer ring.
- **Tile:** see signature 3. The whole tile is one link; the badge carries a visually hidden type ("Game", "Story", "Colour-in").
- **Lead tile:** the first visible tile of a list spans two columns and two rows; filters move the lead to the first match.
- **Stage:** a framed panel holding an activity: the picture, a bar with the prompt and stars, then big round answer buttons or a palette of round swatches.
- **Story pages:** inside the same stage, picture left and large text right (stacked on phones); the side arrows turn pages and dots sit under the stage.
- **Favourites:** the red canvas; empty, it shows a yellow circle with a red heart ringed in white, a light white title, one line and a white outline pill; with saved items it is a grid.
- **Shelves:** on the home page, a grey band of three small carousels, each with a label on the left and dots on the right; cards are 8px promo pictures with a two-word title in heavy ink type. They move only when a dot is tapped or the track is swiped.
- **Banner:** a coloured block (green by default, purple for about) with a light white title, one line and two friends cut off by the bottom edge.
- **Title band:** a white strip with a light charcoal title on the left and a "Filter by" select or a search pill on the right.
- **Topic heading:** a 34px green check circle and a light green heading, then a line and a card grid.
- **Card:** a white card with 4px corners and the soft shadow: a framed picture with a badge, a bold name, a line, meta with icons, a price and a small green pill.
- **Timetable row:** time and day, class name with a colour dot, ages and room, places left (red when full), and a Book pill or a Waitlist outline pill; rows separated by thin lines inside a white panel.
- **Forms:** inside a white panel with a light green title; 46px fields with a 1px mid-grey border and 4px corners, bold labels, the error under the field in reserved space, round age buttons that turn green, a consent checkbox, a green pill, and a success panel with two friends.
- **Search:** a search pill, radio filters with counts per kind, a "Showing x of y" line, a tile grid and an empty state.
- **Footer:** a white strip ("Made at" the wordmark, and the safety line), then the green footer: wordmark, a line and a row of white circles with solid green social glyphs, three link columns with uppercase heads, two white-framed promo cards on the right, and a bottom line above a thin white rule.
- **Icons:** section icons are solid white shapes with knocked-out details (a puzzle piece with a hole, an open book with a red bookmark, a brush with a yellow ferrule, a face with cut-out eyes and smile, a heart with a cut-out shine). Draw new ones the same way: one solid silhouette, details cut out with `fill-rule="evenodd"`, at most one small colour accent. Line icons are only for actions.

## Do and don't

- Do give each kids' section its own colour and use it for the pill, the canvas, the band, the badges and the player strip. Don't put two section colours on one canvas.
- Do keep titles light and names small. Don't set headings heavy and chubby, or tile names large.
- Do frame every kids' picture in white with 4px corners and a corner badge. Don't use bare images or large rounded corners on the kids' side.
- Do keep the confetti faint, sparse and still.
- Do keep labels on fills white and readable text inside white frames. Don't put body text straight on a bright canvas.
- Do draw original characters from simple shapes. Don't use, trace or imitate any existing puppet, cartoon or mascot, and don't give characters fur, googly eyes or noses.
- Don't put ads, outside links, pop-ups, streaks, timers or "buy" buttons on the kids' pages. Outside links, if any, live on grown-ups pages only.
- Don't use emoji, icon fonts, outline icons for sections, real platform logos, stock photos of children or gradients. Uppercase stays in the header links and footer heads.

## Voice

Two registers on one site. **For children:** very short, warm and playful sentences they can follow when a grown-up reads them out: "Tap a game to play.", "Who is hiding in the shadow?", "Not that one. Look again!". Mistakes are never wrong, only "not that one". Exclamation marks are fine in games and greetings. **For grown-ups:** plain, calm and specific: ages, times, group sizes, what a class practises, what happens on the first visit, what data is kept. No hype, no invented statistics, no em dashes, no lorem ipsum.
