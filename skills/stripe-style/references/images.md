# Interface cards, gradients and images

This style shows the product instead of decorating it. The bento art, the browser frame, the product-row panels and the article figures are HTML and SVG, so they stay sharp, follow the theme and can be edited like text. Color comes from one family of gradients, not from photos.

## Building interface cards

1. List the objects the product handles (invoices, payouts, cards, accounts, transfers, API keys) and the one screen that proves the promise.
2. Put that screen in the product page's browser frame (`.browser`: three dots, a URL pill, then the screen) and build the bento art from two overlapping cards on a background: the ribbon, grid paper (`.art-grid`), a warm glow (`.art-glow`) or diagonal hatching (`.art-hatch`).
3. Use real-sounding content in the brief's vocabulary: amounts with currency symbols, due dates, invoice numbers, country codes, status pills (`.pill-s`, `.pill-s.wait`, `.pill-s.info`). Every amount uses tabular figures. Small field labels inside a card may be capitals, as on a real dashboard.
4. Give each composition `role="img"` and an `aria-label` that says what it shows, or `aria-hidden="true"` when the tile title already says it.
5. On phones the cards keep their places inside the tile; hide a secondary card (the device, the receipt) rather than shrinking it. Check that nothing overflows at 360px.

Charts are plain HTML or inline SVG: bars are flex rows of `<i>` elements with heights in percent, in indigo.

## The ribbon and other gradients

- The ribbon is one SVG group in the sprite (`#ribbon`, drawn in a 1000 by 800 box): a region bounded by one long curve, filled with a gradient across the curve (`--w1` ice blue at the edge, then `--w2` lavender, `--w3` orange, `--w4` coral, `--w5` magenta, `--w6` violet), a soft ice-blue feather along the edge, a faint white strand and fine lines that follow the curve. Use it with `<svg class="ribbon" viewBox="0 0 1000 800"><use href="#ribbon"/></svg>`; `.flip` turns it upside down, `.sm` makes it smaller. To recolor it for a brand, change the six `--w` tokens only; keep the edge color light and the middle warm.
- The sash (`#sash`, drawn in a 1440 by 520 box and stretched to the page width) is the pricing page's straight band: one parallelogram from the lower left to the upper right, filled left to right with `--w6`, `--w2`, `--w5`, `--w4` and `--w3`, with a few fine white lines along it.
- Story tiles, portrait story cards and blog thumbnails (`.g1` to `.g6`) are three-stop diagonal gradients from the same family with a fine silk texture; the customer's name is real text on top.
- The company card (`.pcard`) is a portrait card in the same gradient with a chip drawn in CSS. Do not draw card-network or bank logos.
- Gradient numerals clip `--numeral` (or one pair of `--w` colors per cell) to the text.

## Photos

Use photos only when the user supplies them, for customer stories, careers or a team page. Prefer bright, natural-light pictures of real work (a warehouse floor, a clinic front desk, a team at a table), cropped 16:9 or 4:3, inside a 4 to 8px radius. A photo can replace a story tile's gradient: tint it with one `--w` color at about 70 percent so the white title stays readable. Never hot-link stock photos. Every image has `alt`, `width` and `height`; images below the first screen of a delivered site can load lazily.

If an image-generation tool is available and the user wants photos, ask for "an editorial photograph of <the real work>, soft daylight, clean modern space, cool blue and white tones with one warm accent, no text, no logos, no screens with readable content". Without such a tool, keep the gradient tiles.

## Line drawings

The about page uses one slanted line drawing (`#ledger-art`): thin strokes in `--text-muted`, no fills, skewed a few degrees inside its frame. Draw the brief's own object the same way (a ledger, a warehouse, a clinic) or remove it.

## Brand mark, favicon and Open Graph

- The mark is a 26px rounded square filled with the azure-violet-magenta gradient and cut with a simple white glyph; it lives in the sprite as `#mark` and repeats at 40px at the end of the footer.
- The favicon is the same mark as an SVG file with plain hex colors.
- The Open Graph image is 1200 by 630: white, the ribbon on the right, the mark and name at the top left, and the headline in Onest at a light weight. Export it as PNG for production; social networks do not render SVG.
