# Style guide

The look in one sentence: a busy game-show palette, with a floating purple console bar of coloured mode buttons on the home page, grape-to-magenta bands with white headlines on most inner pages, a white blog head of underlined topic links, pastel gradient cards with dark folder tabs hanging from their corners, a headline with one word in a sunset gradient, a carousel of saturated tiles that fade toward the bottom, slanted colour cards for stories, dark plan cards with coloured buy buttons under a deep purple link bar, a photograph with a product screen laid over its corner, compact small-cornered buttons, and a charcoal footer with social icons and app badges.

The page is loud on purpose, but it is loud in an organised way: every colour belongs to a job. Five mode colours mark the five things the site does, four answer colours belong to questions, gradients belong to cards and tiles, and the text and canvas stay grey and white so all of that reads as play rather than noise.

## Tokens

All values live as CSS custom properties on `:root` in `assets/template.html`, written as `light-dark(light, dark)`, and as data in `tokens.json`. Change them there, never inline. Light is the default and follows the system setting until the toggle is used; `<html data-theme="light|dark">` pins one.

| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--canvas` | white | near-black aubergine | the page itself, on every view |
| `--bg` (`background`) | light grey with a violet hint | near-black aubergine | the top of the home page (promo strip and hero), which fades to white |
| `--band-a`, `--band-b`, `--band-c` | grape, purple, magenta | deeper versions | the page-head band and one statement band per page |
| `--plan`, `--plan-line` | deep navy violet, a faint white line | the same | plan cards on the pricing band |
| `--plan-band` | deep purple | the same | the pricing view's link bar and the band behind its plan cards, one continuous colour |
| `--surface`, `--surface-2` | white, off-white | deep violet greys | cards, the link bar, the lower half of home, leaderboard rows |
| `--text`, `--text-muted` | charcoal, mid grey | near-white, soft lilac grey | all text; colour never carries body copy |
| `--border`, `--border-strong` | pale and mid grey | violet greys | the link bar line, chips, fields, outline buttons |
| `--accent` / `--accent-text` | grape purple / white | light lilac / deep purple | solid buttons, pressed chips, eyebrows, folder tabs on detail heads |
| `--console` | deep purple | deeper purple | the console bar, the quiz header, the table head, the "next" bar, avatars by default |
| `--go` | green | the same | the main action on every page ("Book a table", "Find a night") |
| `--m-green`, `--m-gold`, `--m-blue`, `--m-red`, `--m-violet` | five saturated mode colours | the same | the console buttons, slanted cards, side rules, small icon chips |
| `--a-1` to `--a-4` | red, blue, gold, green (aliases of four mode colours) | the same | answer tiles and numbered steps, always with letters A to D, never shapes |
| `--gold-a`, `--gold-b`, `--gold-c`, `--gold-ink` | the Study mode's gold warming to orange, dark ink | slightly deeper gold | the study view's head band, with dark text on it |
| `--pc-*-a`, `--pc-*-b` | pastel pairs (lilac to mint, rose to sky, mint to butter) and one deep blue pair | deep jewel pairs | gradient cards |
| `--tab`, `--tab-text` | deep purple, white | pale lilac, deep purple | folder tabs (white on the deep blue card and on detail heads) |
| `--pop-a`, `--pop-b`, `--pop-c` | orange, magenta, violet | lighter versions | the gradient word |
| `--link` | blue | light blue | the outline button in the link bar, small notes under prices, the current link pill |
| `--foot` | charcoal | near-black | the footer in both themes |
| `--ok`, `--error`, `--focus` | green, red, violet | lighter versions | success, field errors, focus rings |
| `--press` | an inset 3px shadow at the bottom | the same | the pressable edge on solid buttons, mode buttons and date blocks |

Items that carry their own hue (tiles, nights, tracks, avatars, detail heads) set one number, `--h`, and the CSS builds the colour from it with `oklch()`. Pick hues where white text stays readable: 300 violet, 280 indigo, 262 blue, 196 teal, 150 green, 48 orange, 22 red, 350 pink. Avoid yellow and cyan for anything with white text.

## Typography

- One family: **Montserrat**, a wide geometric sans, variable, weights 100 to 900, Latin subset. Its broad round letters are what make 700 and 800 headlines read as loud without going bigger.
The scale is moderate: headlines are bold, not huge, and never tracked tight. Letter-spacing stays 0 on every heading.

- Display, `--fs-display` (32 to 44px), weight 800, line-height 1.2: the home headline only.
- H1, `--fs-h1` (28 to 42px), weight 700, line-height 1.35: page heads (white on the band), detail heads, the 404 line.
- H2, `--fs-h2` (24 to 32px), weight 700: section headlines, often centred over a one-line grey lede.
- H3, `--fs-h3` (17 to 22px), weight 700: card titles, form card titles, feature titles. Story card titles are 17px.
- Product names in gradient and plan cards (`.pname`) are 28 to 36px at 900, the one heavy, tight word on the page, followed by a small filled badge (`.badge`) in the same line.
- Body 16px at weight 500, line-height 1.55; ledes 16 to 18px in grey (white on bands); small text 14px.
- Labels and eyebrows: 12px, weight 700, tracked capitals (0.06em). Folder tabs use the same treatment.
- Buttons, links in bars and chips are weight 700. Nothing is italic.

## The gradient word (signature)

One word or short phrase per page is filled with the orange to magenta to violet gradient, always at the end of the headline it belongs to: "Turn any room into a **quiz show!**", "Find a **quiz night**".

```html
<h1 class="display">Turn any room into a <span class="pop">quiz show!</span></h1>
```

- Use it in the home headline, page heads and the closing band. On a gradient band it switches to a light sunrise (gold to coral to pink) so it stays readable. Never on body text, buttons or more than one phrase per heading.
- It is the only place an exclamation mark is allowed, and only once on the home page.

## Layout and spacing

- **Width:** content spans 1320px with a 16 to 32px gutter (`--gutter`); the tile carousel runs to the right edge.
- **Sections:** 64 to 112px apart (`--sec`), headlines 24 to 48px above their content. Home sections that introduce a format (tiles, the warm-up round, features) centre their headline and lede; list sections put the headline left with a "See all" link on the right (`.sec-row`).
- **Canvas:** pages are white. On home, the promo strip and the hero sit on light grey and fade to white. Inner pages open on the gradient band (`.page-head`), the study view on a gold band with a product picture (`.study-head`), the pricing view on a deep purple band that the link bar runs into, the blog list on a white head (`.blog-head`) and the note view on a blue band (`.post-head`); one statement section per page may be a full-bleed band (`.band`, with slanted top and bottom edges as `.band.slant`), and the pricing view adds a magenta-to-pink testimonial band (`.quotes`); closing bands are pastel.
- **Card grids:** three gradient cards in a row on desktop (one column under 1024px, at most 640px wide); night cards fill columns of at least 380px; track cards at least 300px; slanted cards in threes (two on tablets, one on phones).
- **Radii:** 4px on buttons, chips, fields, FAQ rows and mode buttons; 8px on plan cards and the table; 10px on tiles, date blocks, buy buttons and the promo strip; 12px on picture frames and number cards; 16px on the console bar, night cards and panels; 24px on gradient cards, track cards, form cards and detail heads; 4px on slanted cards (they read as paper).

## Surfaces and depth

- Gradient cards, form cards, night and track cards carry a soft violet shadow (`--shadow-card`); the round carousel arrows carry a stronger one (`--shadow-overlay`).
- Solid controls have a pressable edge: an inset 3px darker band at the bottom (`--press`). Pressed, it shrinks to 1px and the control drops 2px. Outline buttons are flat with a 1px border in the text colour.
- Slanted cards, FAQ rows, the table, bands and the footer are flat. Dark mode keeps the structure and loses most shadows; the console, mode colours and slanted cards stay saturated.

## Signature elements

The home page shows the console and elements 2 to 6; most inner pages show the band (7); the blog list shows the white blog head (10) instead.

1. **The console bar** (`.console`, home only): a rounded deep-purple bar floating 10 to 12px inside the window, holding the wordmark with a short tagline, five mode buttons (`.mode`) in five colours each with a darker icon chip (`.mi`), a white search field and the green main action. Under 1024px the mode buttons become icon tiles with labels below; under 768px they move to a second row across the full width. A plain white link bar (`.subbar`) sits under it with section links, a blue outline button and the theme toggle; the current link is a filled blue pill. On every other view the console is gone and the white bar alone carries the purple wordmark (`.mini`), the links, the outline button and the green main action (`.sub-cta`).
2. **Gradient cards with folder tabs** (`.pcard` with `.pc-lilac`, `.pc-rose`, `.pc-mint` or `.pc-deep`, and `.tab`): a 24px-radius card in a two-colour pastel gradient (or the deep blue one, at most one per row), centred text, a tracked-capitals tab hanging from the top-right corner, a big product name with a filled badge, a bold tagline, a grey line, a price with a small blue note, a green button beside a text link, and a picture in a white-edged frame cut off by the card's bottom edge.
3. **The gradient word** (above).
4. **The tile carousel** (`.rail`, `.tile`): 4:5 tiles whose colour runs from saturated at the top to pale at the bottom (deep in dark), a white title and line at the top, a large white line drawing in the bottom-right corner and a few dots; round white arrow buttons sit over both ends and hide at the ends.
5. **Slanted colour cards** (`.scard`, `.feature`): a picture on top, then a full-colour panel whose top edge tilts, with a ringed initials avatar, a white title, a short excerpt, an underlined "Read more", and a white tab with a tilted top edge at the foot naming the topic in the card's colour.
6. **Answer tiles and a live leaderboard** (`.answers`, `.ans`, `.board`): four tall buttons in the four answer colours, each with a white letter disc (A to D, never shapes), a countdown bar in the sunset gradient, and a ranked list that re-sorts after every answer.
7. **The page-head band** (`.page-head`): a full-bleed grape to purple to magenta gradient with a small white eyebrow, a white H1 and a white lede, and a giant faint question mark in the corner. The pricing view puts its plan cards inside a deep purple version of the band (`--plan-band`, glowing violet and magenta at the lower corners) and turns the link bar the same purple, so header and band read as one block; the note view uses a flat blue band with the author beside the title.
8. **Plan cards** (`.plans`, `.plan`): dark navy-violet cards on the band, each with a tab on its top-left edge ("Most booked"), a name with a badge, a big price, a full-width buy button in its own colour with 10px corners, a "Best for" line, a divider broken by a pill with the headcount, and a list with small icon tiles. One card is the best value: a mint to violet to pink border with a soft glow and a gradient button.
9. **Photo with a product screen** (`.media-split`, `.shot`, `.screen`, `.toast`): a 4:3 photograph or scene with 12px corners, a phone-shaped screen (6px near-black frame, 24px corners, the purple quiz header, the gradient timer and four lettered answer bars) overlapping its lower-left corner, and a white score toast hanging over the top-right edge; text and ticks on the other side.
10. **The blog head** (`.blog-head`): white, a 32px headline with the gradient phrase, a row of underlined topic links (the current one blue with a thick underline) that filter the notes, and on the right "Follow us" with coloured social circles and a search field. The featured note follows directly, with no band.
11. **The study band** (`.study-head`): the Study mode's gold warming to orange, dark ink text and the purple-to-magenta gradient word on the left with a green and a white button; on the right a product picture built in HTML (`.study-art`: a tablet with a purple top bar, a progress ring and coloured subject bars, and a white chip hanging off its corner). Each product view can open on its own mode colour this way when the text stays dark.
12. **Testimonial band** (`.quotes`, `.qgrid`, `.quote`): a full-bleed magenta-to-pink gradient with a white H2, then white cards in two columns, each with a bold topic line, an initials disc, the quote and the name in blue over a grey role. Only quotes the client really received.
13. **Share column** (`.share`): on wide screens a column of 44px round outline buttons (copy link, email, two networks) to the left of the article text, under a small tracked label; below 1200px it becomes a row above the picture. The copy button reports "Copied" in a live region and falls back to a hint when the clipboard is refused.

## Components

- **Mode button:** 44px tall, coloured, white 15px label at 800 (home only), a 34px icon chip in a darker shade of the same colour, the pressable edge; it lifts 2px on hover. The current mode gets a white ring.
- **Buttons:** 44px tall, 4px corners, 15px at 700. `.btn-go` (green, the main action), `.btn-solid` (purple), `.btn-line` (1px outline in the text colour, transparent), `.btn-light` (white, on dark or saturated backgrounds), `.btn-ghost` (blue outline, compact, for the link bar), `.btn-buy` (full-width, 10px corners, its own colour, on plan cards). One green button per group; pair it with a `.tlink` (bold text with a chevron) or an outline button.
- **Badge:** a filled box at about half the product-name size, 900 weight, purple (white on the deep card).
- **Folder tab:** `.tab` on any card with `position: relative`; `.tab-inline` for the same label inside text (article topic).
- **Promo strip:** ink to purple gradient, a gold icon tile, an uppercase bold line, a white button and a close button; faint question marks drift behind it. It remembers being closed.
- **Night card:** white, a coloured date block (weekday, big day, month), kind label, title, venue and time, price and a blue availability note on the right.
- **Track card:** a gradient head in the track's hue with a white folder tab and a big line drawing, then title, line, schedule and price.
- **Detail head** (`.dhead`): a gradient block in the item's hue with a white folder tab, a white H1, icon facts in a row and a giant faint question mark in the corner.
- **Steps** (`.steps`): white rows with a numbered square that cycles through the four answer colours.
- **Number cards** (`.stats`): pale lilac boxes with 12px corners, a small tracked label, a big blue number and one grey line.
- **FAQ rows:** full-width white rows with a 1px border, a bold 15px question and a chevron that turns when open.
- **Comparison table:** a white box with a 1px border, plan names in the head, purple group rows (`.grp`) splitting the features, green checks and grey dashes.
- **Offer strip** (`.dock`): on phones, a near-black strip fixed to the foot of the screen with one line and a white button; closing the promo closes it too.
- **Chips:** 40px outline boxes with 4px corners; pressed is purple. Search fields sit beside them; a grey count on the right.
- **Leaderboard row:** grey row, numbered disc (gold for first), name, score in tabular figures; the visitor's row is tinted green with a green left edge.
- **Forms:** labels above 48px fields with a 2px border, violet focus ring, red border when invalid. Errors sit in a reserved line under each field. Success replaces the form with a green-tinted panel, a round check and the email echoed.
- **Footer:** charcoal, four columns of plain links under bold titles; then a row with "Follow us" and named social links on small white circles, and app badges on the right (near-black, 10px corners, a thin light border, a coloured icon chip like a mode button, a small line over a bold platform name, never an app store's own badge artwork); then the wordmark and a copyright line.
- **Social circles** (`.socials`): 34px discs in mode colours with a white outline icon, inside 44px links; in the footer they turn white with the network's name beside them (`.socials-named`). Use plain generic icons unless the user supplies the networks' own marks.

## Do and don't

- Do give every colour a job (a mode, an answer, a card, a topic). Do open inner pages on the gradient band and allow one more full-bleed band for a short statement. Don't colour body text or put long text on a gradient.
- Do keep the console bar and its five colours at the top of the home page, and the white bar with the wordmark and the green action on every other page. Don't add a sixth mode; other links go in the white bar.
- Do use letters on answer tiles. Don't use shape icons (triangles, diamonds, circles, squares) as answer markers.
- Do keep one deep card at most per row of gradient cards. Don't put gradients behind text-heavy sections.
- Do keep buttons compact with 4px corners. Don't use pill buttons or outline buttons for the main action (pills are for labels such as the headcount).
- Don't use emoji, icon fonts, mascots copied from games, or stock 3D renders.

## Voice

Upbeat, quick and inclusive, like a good quiz host warming up a room. Short headlines with one playful turn ("Revision that feels like game night", "Quizzes for teams that actually show up"), plain sentences underneath, real numbers and prices. Buttons are verbs of two or three words ("Book a table", "Find a night", "Check a date"). One exclamation mark on the home page at most; no "ultimate", "revolutionary", "unleash" or "supercharge".
