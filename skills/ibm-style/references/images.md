# Photographs, illustrations and the geometric art

This style is picture-led on inner pages and calm everywhere else. Dark documentary photographs open the story, company, event and contact pages; flat illustrations and product screens sit beside light heroes; a set of flat geometric squares carries the brand colours in feature panels, card pictures and empty corners. Pictures are square-cornered when they bleed, and take the card's 4px corners when they sit in one.

## The pictures in the template

| File | Slot | Size | What it stands in for |
|---|---|---|---|
| `images/hero-flat.svg` | home hero, industry hero | 960 × 680 | a flat illustration on a pale blue grid: a filler and conveyor with boxes, a sensor sending readings to a trend card and a figure card, status rows and a work order note |
| `images/product-ui.svg` | services hero, about accordion | 960 × 640 | a product screen: gauges, a bar chart, a status list |
| `images/dark-cubes.svg` | case study hero | 1600 × 640 | a dark, cool photograph of the client's operation |
| `images/dark-facade.svg` | about hero | 1600 × 640 | the company's building or office at dusk |
| `images/dark-stage.svg` | events hero, Stay connected on home and about | 1600 × 640 | a speaker, a screen with a vibration trace and an audience at the company's own briefing |
| `images/dark-lines.svg` | contact hero | 1600 × 640 | a person at work, or a dark abstract network |

They are drawn stand-ins, referenced with `<img>` like photographs so the user can swap them. Keep the dark ones dark on the left third: the white H1 and lead sit there. List every stand-in that remains, slot by slot, in your reply.

## Photographs

- One photographic language: documentary, cool and slightly dark for heroes, daylight for card pictures; people engaged in work rather than posing; screens and machines in use. No lens flare, no heavy filters.
- Hero photos are 16:9 or wider, cropped so the subject sits right of centre; card pictures are 2:1 on top of a card, square on the left of a short card.
- If an image tool is available and the user wants photos, ask for "a documentary photograph of <the real work>, cool neutral colour, dark background on the left third, no text, no logos, no readable screens". Without one, keep the stand-ins.
- Never hot-link stock photos or use pictures of real companies' products or people the user has not supplied.
- Every raster image needs `alt`, `width` and `height`, and no `loading="lazy"` above the fold. Decorative heroes take `alt=""`.

## Illustrations

- Flat, light and technical: a pale blue grid, white and blue interface pieces, a few black outlines, one or two warm accents (a yellow or orange note). No gradients except soft background glows behind product screens.
- One idea per picture, readable at half size, drawn from the brand's own work: its product, its machines, its screens. Do not trace another company's campaign artwork; invent the scene and the composition.

## The geometric art

- Ten symbols in the sprite, all on an 80 by 80 square: `t-q` quarter circle, `t-h` half circle, `t-c` ring, `t-t` triangle, `t-a` three concentric arcs, `t-d` a grid of small squares, `t-s` diamond, `t-e` an eye, `t-n` a node with spokes, `t-v` a chevron. Each fills its square with `--q` and draws its shape in `--p`; shapes that meet an edge run 2 units past it, and each square overlaps its neighbour by 1px, so the squares join without seams.
- Seven colour pairs set `--p` and `--q`: `.k1` blue on grey, `.k2` navy on pale blue, `.k3` pale blue on blue, `.k4` ink on grey, `.k5` blue on the page colour, `.k6` pale blue on navy, `.k7` purple on grey. Rotate a square with `.r1`, `.r2` or `.r3`. `.mosaic.dk` turns any block into the dark version used in feature panels: black ground, blue, purple and white shapes.
- Composition: never put the same symbol or colour pair side by side; let curves of neighbours meet or point at each other; one or two purple squares per block at most.
- Places: the dark feature panel on home (6 × 3), field note pictures (2 × 1 on top of a card, single squares on the left of short cards and list rows, drawn in the script by `art()`), the services and pricing hero pictures, industry rows, contained-tab panels, the careers hero, the 404. Never more than two blocks per view.
- To fit another brand, change `--m1` (the blue) and `--m6` (the purple); `--m2` and `--m3` follow as the pale and deep versions of the blue.

## Pictograms

- 48 by 48 line drawings in the sprite (`p-connect`, `p-monitor`, `p-predict`, `p-automate`, `p-team`, `p-clock`, `p-book`, `p-route`, `p-pin`, `p-phone`, `p-mail`), stroked 1.5px in `--link`, no fill, built from circles, straight lines and right angles.
- Draw new ones the same way for the brief's services: one idea each, centred, about 4px from the edge. Never fill them, never add a second colour.

## Brand mark, favicon and Open Graph

- The mark is a square split by quarter circles in the accent, the deep blue and the page colour, kept in the sprite as `#mark` so it follows the theme. Draw a new one from the same shapes for the brand. Avoid stripes, globes and letters that read as an existing company's logo.
- The favicon is the same mark as an SVG file that switches its cut-out colour with `prefers-color-scheme`.
- The Open Graph image is 1200 by 630: white, the mark and name at the top left, the headline in a light blue sans, one line of grey description, a 3 by 2 geometric block on the right edge and a blue rule along the bottom. Export it as PNG for production; social networks do not render SVG.
