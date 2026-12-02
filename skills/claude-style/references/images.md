# Illustrations, product windows, tiles and photos

The style mixes three kinds of image: the product itself as windows built in HTML, small hand-drawn objects, and quiet editorial photos when the brief has them. Soft contour-lined tiles tie them together. Windows and drawings are inline HTML and SVG, so they stay sharp, follow the theme and can be edited like text.

## Hand-drawn illustrations

Each illustration is a `<symbol>` in the sprite (`ill-pages`, `ill-lens`, `ill-pen`, `ill-card`, `ill-cards`, `ill-cabinet`, `ill-lock`, `ill-bird`), used with `<svg class="ill"><use href="#ill-…"/></svg>`. The `.ill` class sets the fill to `--sand` (a soft peach) and the line to `--line`, so one drawing works in both themes and on any tile.

To draw a new one for the brief's own objects (a notebook, a microphone, a mug, a chart, a stack of books, a lamp, a compass):

1. Use a 64 by 64 viewBox and simple, slightly imperfect shapes: a gentle curve where a ruler would draw a straight line, round caps and joins.
2. First a fill layer: the object's main silhouette with `stroke="none"`, shifted 2 to 4 units right and down from where the line will be. It inherits the peach fill.
3. Then a line layer: `<g fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round">` with the outline and two or three interior details.
4. At most one terracotta detail, written as `style="stroke:var(--accent)"` or `style="fill:var(--accent)"` (a style attribute, because `var()` does not work in presentation attributes): a written line, a key hole, a label, a leaf. A solid terracotta shape without an outline is also in the language.
5. No faces on objects, no robots, no sparkles or stars, no chat bubbles. Animals and hands are fine when they belong to the brand, drawn as simply as the wren.

Sizes: 64px in steps, 112 to 190px on tiles and featured cards, 88 to 140px for success panels and the 404.

## Sketch objects (section and plan icons)

Every centered section head carries a larger hand-drawn object, and every plan card one from a matched set. They are `<symbol id="sk-…">` drawings used with `<svg class="sk"><use href="#sk-…"/></svg>`: the `.sk` class sets 92px, the flat fill to `--sketch` (an oat gray) and the line to `--line`; plans shrink them to 72px.

1. Draw a real object from the brief's world, a different one for each section: the sample uses a folder of papers, a desk lamp, a stack of index cards, a notebook with a pencil, a cassette, a card-catalog drawer, a balance, an open book, a mug of tea and a birdhouse.
2. 64 by 64 viewBox. A fill layer (`stroke="none"`) on the main surfaces, aligned with the line, not offset; leave the rest open.
3. A line layer with `stroke-width="1.8"`, round caps and joins, and lines that waver a little: curves where a ruler would be straight, corners that do not quite meet the same way twice.
4. At most one terracotta detail (`style="stroke:var(--accent)"` or `style="fill:var(--accent)"`): a label, a ribbon, a clip, a knob.
5. For plans, draw one family that grows: one card, a card with a pencil, a clipped stack, a cabinet with a drawer pulled out. Keep the step from plan to plan readable at 72px.
6. No UI glyphs (gears, arrows, checkmarks) and no sprouts or flowers; these are objects people keep on a desk.

## Tiles

A tile (`.tile.t-clay`, `.t-peach`, `.t-sage`, `.t-sky`, `.t-lilac`, `.t-sand`) is a 16px-radius block in one muted color with faint white contour lines drawn by `<svg class="lines"><use href="#contours"/></svg>`. Use tiles behind windows, behind drawings (`.tile.art`, the article app tile, the mini card), as the strip along the bottom of customer covers, and once as a full-bleed statement band (`.hero-band`, deep clay with paper text). Vary colors side by side. Text on a tile is limited to a name set large (the case-study tile) or the statement band; body text never sits on a tile.

## Product windows

1. List the objects the product handles and the one screen that proves the promise for each view: for a research tool a transcript, a theme board, a memo; for a writing tool a draft, comments, a version list; for a course a lesson outline, an exercise, feedback.
2. Build the window from `.ink` (dark) or `.ink.paper` (light), `.ink-bar` (three dots and a mono title), and an `.ink-body` holding the content: `.tr` rows (mono speaker and time, text with `<mark class="m-clay">` highlights, `.tag` chips), `.th` rows with `.bar` meters, a `.memo` with `.cite` chips, `.cmt` comments with `.av` initials, a `.ws` workspace (three panes, or `.ws.two` for two), or a `.code` block.
3. Mix both kinds: a paper window alone on the page for the product hero, dark windows for terminals, transcripts and boards, a paper window on a tile for written output.
4. Use real-sounding content in the brief's vocabulary and keep it short: four rows, two paragraphs, three comments.
5. Give the tile (or a bare window) `role="img"` and an `aria-label` that says what it shows; its children are then presentational.
6. In the hero, the trio and the product page, add `.crop` to the tile so the window runs off its right and bottom edges. One light `.note` may float over the empty lower area of the hero window.

## Photos

Photos are part of this style when the brief has them: a warm, natural-light picture of a person at work fills the large media slot of the home hero, a quiet landscape (grass, sky, water) fills the statement band on the customers page and the cover strips, and small portraits sit beside quotes. Keep one photographer's eye: soft daylight, paper and wood tones, real work in progress, nothing staged.

- Crop to the slot: 4:5 or taller for the hero slot, 16:6 to 21:9 for a band, 16:10 for covers, square for portraits. Use the slot's radius (16px tiles, 12px covers, round portraits).
- Text on a photo band is paper, large and serif, with a darkening layer under it when the picture is bright.
- Never put a photo inside a window. Never hot-link stock photos. Every image has `alt`, `width` and `height`; do not lazy-load images in a single-file page that may be captured as a screenshot.
- Without photos, keep the template's tiles in those slots; they are designed to stand in.

If an image-generation tool is available and the user wants pictures, ask for "an editorial photograph of <the real work>, soft daylight, warm paper and wood tones, a person absorbed in the task, no text, no logos, no screens with readable content" for the hero, "a quiet landscape of <grass, clouds or water> in soft light, muted warm colors, no people, no text" for bands and strips, and "a simple hand-drawn line illustration of <object>, near-black ink line, flat soft peach fill, one small terracotta shape, on plain paper, no text" for drawings.

## Brand mark, favicon and Open Graph

- The mark is a small terracotta silhouette (the sample uses a wren) beside the serif wordmark; it lives in the sprite as `#mark` and takes its color from `currentColor`. Replace it with the user's own mark, or draw a simple silhouette of an object from the brand's name. Never a starburst, an asterisk or a sparkle.
- The favicon is the same mark as an SVG file with plain hex colors on a paper square.
- The Open Graph image is 1200 by 630: paper, a tile with a window on the right, the mark, the name in a serif and the headline. Export it as PNG for production; social networks do not render SVG.
