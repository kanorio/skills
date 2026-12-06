# Style guide

A cream page that feels handmade and pleased to see you. Headlines are big, round, lowercase and grass green; the pictures are real-looking fruit, bottles and everyday objects cut out with scissors and stuck onto skies, fields and pastel paper squares that sit a little crooked. Color arrives in whole bands with torn edges, buttons look drawn with a felt pen, and small ink doodles fill the gaps. Nothing is sleek, nothing is shouty, and every line of copy sounds like a friend talking.

## Tokens

| Role | Light (default) | Dark | Use |
|---|---|---|---|
| `--bg` | `oklch(99.2% 0.016 99)` | `oklch(21.1% 0.023 134)` | The cream page, the recipe card, the success panel |
| `--paper` | `oklch(100% 0 0)` | `oklch(25.8% 0.032 134)` | White bands, journal cards, form fields |
| `--mist` | `oklch(97.9% 0.008 122)` | `oklch(23.8% 0.029 135)` | The strip behind a spark title |
| `--ink` | `oklch(30.7% 0.042 71)` | `oklch(95.1% 0.022 95)` | Body text: a warm dark brown, never black |
| `--ink-strong` | `oklch(22.2% 0.014 72)` | `oklch(97% 0.015 95)` | Spark titles, recipe tiles, ink doodles |
| `--ink-soft` | `oklch(48.4% 0.043 72)` | `oklch(81.4% 0.03 92)` | Dates, hints, captions, the footer small print |
| `--line` | `oklch(86.5% 0.024 88)` | `oklch(37.1% 0.035 130)` | Field outlines, table rules, card hairlines |
| `--leaf` / `--leaf-text` | `oklch(51.8% 0.115 130)` | `oklch(41% 0.09 131)` / `oklch(81.7% 0.139 128)` | The brand green: headlines, the menu tab and panel, filled buttons, the footer |
| `--sage`, `--grass`, `--sky`, `--sun` | soft green, fresh green, sky blue, sunflower | deep muted versions | Light bands and paper tiles |
| `--teal`, `--forest`, `--berry` | `oklch(52.4% 0.106 166)`, `oklch(41.7% 0.082 165)`, `oklch(57.1% 0.189 16)` | deeper | Strong bands with cream text |
| `--spark` | `oklch(61.7% 0.196 17)` | same | The three red strokes beside a spark title |
| `--t-pink` … `--t-green` | eight pastel paper colors | dimmed | Tile papers: pink, butter, mint, lilac, peach, and three stronger blue, rose and green |
| `--berry-text`, `--teal-text` | readable versions | lighter versions | Text set in those colors on the page |
| `--img-dim` | `brightness(1)` | `brightness(0.86) saturate(0.95)` | Filter on every photo and cut-out so they do not glow in dark |

Dark is a night picnic, not an inversion: the cream becomes a deep green-brown, papers and bands keep their hue at low lightness, text turns cream, and the green headlines switch to `--leaf-text`, a lighter green. Never put the light-theme green on the dark ground.

## Typography

Two rounded open faces, both SIL Open Font License, shipped in `assets/fonts/`.

- **Baloo 2** (700 and 800) for every headline, button, label, tab, badge, chip, table head and the big phone number. Headlines are lowercase, set tight (line-height 0.95 to 1.05) with a small negative tracking (-0.01em), in `--leaf-text` on cream or in the band's ink on a color band.
- **Quicksand** (500 for text, 600 and 700 for emphasis) for paragraphs, form fields, captions and the footer. 16px / 24px; product descriptions 18px / 28px.
- Scale: display `clamp(52px, 7.2vw, 104px)` (the greeting on home, the campaign name, the 404), h1 `clamp(40px, 4.6vw, 64px)`, h2 `clamp(32px, 3.4vw, 48px)`, h3 `clamp(26px, 2.8vw, 40px)`, h4 `clamp(21px, 2vw, 28px)`, body 16px, small 13px.
- **Wobbly letters.** A display line with `.wobble` gets each letter nudged a few pixels up or down and turned a degree or two, so the word looks cut from paper. Use it on one line per view at most.
- Sentence case is never used for headlines; product names, menu words and buttons are lowercase too. Proper nouns in running text keep their capitals.

## Layout and spacing

- Content sits in a 1180px column (`.wrap`), narrow text in 760px (`.narrow`), centred. Gutters 24px, 18px on phones.
- Sections are whole-width bands. Every band but the first has a torn top edge (`.rough`, a clip-path with irregular points), so color changes look like paper strips stuck on top of each other.
- Tiles sit in a two-column mosaic (34px row gap, 30px column gap): one wide tile on top, then pairs. Every tile's paper is turned between -1.6 and 1.6 degrees; neighbours tilt opposite ways.
- Spacing steps: 6, 10, 14, 22, 34, 56, 88, 104px. Bands have 88px of padding top and bottom (56px on phones).
- Breakpoints: 1000px (mosaic and product rows go to one column of wide rows, the split rows stack) and 760px (everything one column, the menu becomes a full screen).

## Surfaces and depth

Paper, not glass. Tiles have a soft drop shadow (`--shadow-card`) and a 4px corner; photos inside are square-cornered. Cut-outs carry their own contact shadow inside the image. The menu panel and the recipe card are the only raised overlays (`--shadow-overlay`). No gradients behind text, no blur, no outlines on cards.

## Signature elements

1. **The hanging tab.** A green badge hangs from the top edge in the middle of the header, the brand mark on top and the word "menu" below. It opens a tall green panel (about 800px on a desktop screen) that drops from the top with the menu in 36px lowercase words, one per line about 76px apart, and a close button that hangs from the panel's lower edge like a second tab. On phones the panel fills the screen and each group opens with a drawn plus.
2. **Cut-out collage.** Photo-like fruit, bottles and objects with transparent backgrounds, placed over a scene or a paper tile with `--x`, `--b`, `--w` and `--r`, overlapping the paper's edge so they look stuck on.
3. **Tilted paper tiles.** Pastel squares, each a few degrees off straight, holding a lowercase headline at the top and a cut-out or a small scene below. The whole tile is the link.
4. **Torn-edge bands.** Sage, grass, sky, sun, teal, forest and berry strips with ripped top edges; the footer is the last strip.
5. **Spark titles.** A page title flanked by three short red strokes on each side (about half the cap height wide, set well clear of the word), on the mist strip, for utility pages (recipes, contact, legal).
6. **Hand-drawn controls.** Buttons are capsules with fully round ends, outlined by a pen line of slightly uneven width in the section's colour, tilted half a degree and finished with a long drawn arrow; the first button on a view is filled green. The selected tab is circled by an open pen loop with a tail. FAQ rows open with a plus in a circle and have a wavy rule.
7. **Ink doodles.** Small line drawings (a kite, a leaf, a cup, a sun, swirls) in `--ink-strong`, at most two per band, never behind text.
8. **The back-to-the-top object.** Above the footer, a cut-out object (a skateboard in the sample) with "back to the top" in green; clicking it scrolls up. Under the footer one small, dry line of copy.

## Components

- **Buttons:** `.btn` is a capsule (`border-radius: 999px`) with a 2 to 3px outline in `--btn-line`: green on cream, the band's ink on colour bands, berry in rows that carry a red blob. The text stays dark; the arrow takes the line colour. `.btn-fill` is the filled green capsule with cream text, used for the first button on a view and for form submits. 44px minimum height, Baloo 2 700 17px. On hover they turn a little further and grow slightly.
- **Chips** (`.chip`): white capsules with a pale pen outline and `aria-pressed`; the pressed chip turns its outline and text green.
- **Tabs** (`.tabs`): lowercase words; the selected one is circled by an open pen loop with a tail, an inline SVG path used as a CSS mask on `::after` and filled with `--leaf-text`, so it follows the theme.
- **Product row** (`.product`): a butter paper tile with the bottle on the left, name, size, about text and tabs on the right; badges in green circles (portions of fruit, no added sugar) pop in; the nutrition table is built from `data-nutri`.
- **Polaroid carousel:** a white-framed photo turned a degree, the year in the frame, the story line below, round arrow buttons and a counter.
- **Cards** (`.card`): journal entries with a 4:3 paper tile holding the photo, a date line, a lowercase title, one sentence and a small outline button.
- **Recipe tile** (`.rtile`): a square in a pastel color with a cut-out and a name; opens the recipe card (`.sheet`), a dialog with ingredients and steps.
- **FAQ** (`.qa`): native `<details>` in a band, plus-in-circle marker, wavy separators.
- **Forms:** white fields at least 48px tall with a 2px dark pen outline and slightly uneven corners, labels above in Baloo 2, a red error line below with its space reserved so nothing jumps, and a success panel with a big lowercase thanks.
- **Barn-day note** (`.note`): a lined paper note held on with a strip of tape, turned two degrees, with a short timetable; use it for any small list that deserves a personality.
- **Role row** (`.role`): a white paper strip with a soft shadow and a slight tilt holding the job title, team, place and an outline button.

## Do and don't

- Do keep every headline lowercase and round; do let cut-outs break out of their tiles.
- Do use one strong band per screen height at most; the cream page should always be visible somewhere.
- Do keep photos in a single language: natural daylight, soft shadows, real textures.
- Don't use flat vector fruit, emoji, clip-art or 3D plastic renders instead of photographs.
- Don't straighten the tiles, square off the buttons or replace the torn edges with straight lines or waves.
- Don't use black text or pure white backgrounds for whole pages; text is warm brown, pages are cream.
- Don't put more than one display line with wobbly letters on a view.

## Voice

Short, warm, curious and a little silly; never smug. Talk to one person. Lowercase headlines that read like something said out loud ("good fruit, windy hill.", "say hello", "blown away"). Facts are plain and exact (percentages, origins, nutrition); jokes live in the asides, captions, button labels and the line under the footer. No exclamation marks in headlines, no buzzwords, no health claims the data cannot support.
