# Illustrations, scenes and images

This style decorates with everyday objects made of desert plants, and with landscapes. A guitar is two cactus pads with a flower for its sound hole; a speaker is a block of moss with succulent rosettes for cones; a coffee pot is shingled with leaves. The poster is type; the page panels, the landscape cards and the footer are layered landscape drawings. The template ships without photos, and the user's own photos slot into the panel frames, covers and artist tiles.

## The illustration language

- **Subject:** one recognizable everyday object per drawing, from the brief's own world, built entirely out of plants: leaves, cactus pads, agave blades, moss, petals, succulent rosettes, vines and dried stems. A wine weekend gets a bottle of grape leaves and a corkscrew of vine; a book fair a stack of books made of leaves. Do not copy a drawing from a real festival's site; invent the object and the arrangement.
- **Materials:** the template's sprite defines them once. Gradients `gA` to `gD` (fresh, deep, blue-green and olive greens), `gP` (cactus pad), `gM` (moss), `gR`, `gY`, `gO`, `gK` (red, yellow, orange and pink petals), `gV` (dark berry), `gW` (dried stem) and `gG` (lantern glow). Primitives grow upward from their base at 0,0: `#lf` (narrow leaf), `#lw` (wide leaf), `#pd` (cactus pad), `#pt` (petal), petal rings `#p5` to `#p16`, flowers `#fl-r`, `#fl-y`, `#fl-k`, the rosette `#ros` and the leaf wreath `#wr`.
- **Look:** naturalistic and painted. Every leaf and pad carries a light-to-dark gradient, and the `#tex` filter roughens every outline into ragged, leafy edges and adds fine dark-green speckle and soft mottling inside the drawing. Use three to five greens with one or two flower colors as accents. No outlines, no paper edge, no drop shadow: the objects sit directly on the flat page.
- **Placement:** one beside each two-column section title, one on each landscape card and night tile, a flower in each panel corner (added by the script), tiny ones in the dropdown tiles, one floated beside prose. Tilt them slightly with `--tilt` (between -6 and 12 degrees). Never inside running text and never behind text.

## Making a new illustration

1. Pick the object and block out its silhouette in a viewBox of about 120 to 260 units wide.
2. Fill the large masses with a material: `fill="url(#gM)"` for moss bodies, `url(#gP)` for cactus pads, `url(#gW)` for stems and straps.
3. Add plant parts on top with the primitives: `<use href="#lw" transform="translate(x y) rotate(a) scale(s)" fill="url(#gB)"/>` for a leaf, `<use href="#fl-r" transform="translate(x y) scale(s)"/>` for a flower, `#ros` for anything round. Overlap leaves along edges so the object reads as grown, not drawn.
4. Wrap everything in `<g filter="url(#tex)">` inside `<symbol id="cut-name" viewBox="…">` in the sprite.
5. Use it with `<svg class="cutout settle" viewBox="…" aria-hidden="true"><use href="#cut-name"/></svg>`; give it `role="img"` and an `aria-label` instead when it carries meaning.
6. Check it at 90px and at 220px wide, on cream and on the dark theme.

An image-generation tool can help for a richer accent: ask for "a <object> made entirely of desert leaves, cactus pads and flowers, naturalistic painted texture, soft light from the upper left, no outline, no shadow, transparent background". Export a transparent WebP at 2x and give it `alt`, `width` and `height`, or rebuild it as SVG with the primitives so it stays small.

## Scenes

Four landscapes share one vocabulary of flat layers: a sky, clouds, a sun or moon disc, far ridges, rolling hills, a crowd texture (the `#crowd` dot pattern), a stage and palms from the `#palm` symbol.

- `#scene` (640 by 376) fills the frame on the right of a page panel. Each panel color repaints its sky and sun through `--sc-sky` and `--sc-sun`, and each page crops it differently with `preserveAspectRatio`.
- `#valley` (900 by 600) sits behind the three landscape cards on home; each card shows a different third.
- The poster horizon keeps fixed dusk colors over a green field.
- The footer horizon fades from the page color to `--forest` through four layers (`.hz1` to `.hz4`): misty ridges, a ridge with palms, a tree line with palms, the forest floor.

The `--sc-*` colors turn to night in dark mode. Change the landmarks to match the place (pines and a lake, vineyards and a farmhouse, rooftops and water towers), but keep three to four flat layers. The hand-drawn vine along each panel's bottom edge (`#grass`) uses `--vine` and `--vine-2` (brighter in dark mode); the painted grass rule (`#blade`) is a fixed green.

## The poster

The poster is never an image. Keep it as HTML text so it stays sharp, searchable, translatable and accessible. Replace the names, the days or dates and the ribbons; keep the sky gradient, the alternating ribbon and headliner line, the edge-to-edge rows and the horizon. The past posters on the about page are smaller CSS versions of the same idea.

## Photos

Use photos only when the user supplies them: artists, the grounds, food, past editions. Keep one treatment: warm, late-afternoon light, square for artist tiles, 16:9 in panel frames (16px radius) and 4:3 or square in covers (8px radius), no border. Crowd and grounds photos fit the panel frames and the landscape cards in place of the drawings; never put a photo behind running text. Never hot-link stock photos. Every image has `alt`, `width` and `height`.

## Brand mark, favicon and Open Graph

- The mark is a circle in the heading green with a marigold sun rising behind a hill cut in the page color, so it follows the theme.
- The favicon is the same mark in fixed colors.
- The Open Graph image is 1200 by 630: cream paper, the headline in the serif, the stem with its bloom, and a small poster on the right. Export it as PNG for production; social networks do not render SVG.
