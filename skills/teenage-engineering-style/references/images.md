# Images

One picture language: physical objects shown like product photography. Every picture is a studio render or photograph of a real object with clean materials (powder-coated metal, soft plastic, felt, anodised knobs), one large soft key light and a soft contact shadow. Matte and glossy parts read differently, grilles are drilled holes with depth, and edges are crisp. No flat illustrations, no people's faces, no logos, no readable text or screens: displays show bars or arcs, never characters.

Four uses of that language:

1. **Product renders**: one object, three-quarter view from slightly above, on the exact tile grey (`--tile`, `#f5f5f5`) with a short contact shadow that fades out well before the edge. The object takes about 45 percent of the square, so on a tile it fills about a third of the width with plenty of air around it. No transparency: the picture's ground is the tile.
2. **Studio scenes**: one or a few objects on a seamless ground (black, dark grey, pale paper), lit from one side, with room around them.
3. **Staged views**: objects among stones or on a cutting mat, low three-quarter or straight from above, with space between them.
4. **The parts cabinet**: a cabinet front in one colour of clay, seen straight on, with drawers of different widths, recessed label slots and pulls. The labels stay blank in the picture; the page writes the numbers and names on top.

## Slots and sizes

Render or export every picture at about twice the width it is shown at, and keep at most two or three pictures full-bleed; everything else is shown smaller.

| Slot | Where | Shown at | File | Notes |
|---|---|---|---|---|
| Product | `#shop .pic img` and every copy (featured, accessories, related, cart, gallery) | about 300 to 400 px | 1:1, 960 px | ground exactly `--tile`; the outer eight percent is pure tile colour, so no shadow meets the edge |
| Full-bleed | `figure.bleed img` on home and story (two pictures) | the screen width | 16:10, 2880 px | a studio scene; the object fills about a third of the height |
| Cabinet | `.cab-face img` on home | about 1000 px | 9:5, 2880 px | `--clay` matches the picture's edge colour; the script reads the drawer rectangles from the markup |
| Range and journal | `figure.home-range img`, `figure.media img` | up to 860 px | 16:9 or 16:10, 1720 px | a staged view or a studio scene; keep the subject away from the top and bottom edges, which may be cropped |
| Gallery scene | the second `#slides` slide | about 640 px square | any scene above | cropped to a square with `object-fit: cover` |

Each picture is written once with its `src` and a `data-img` key; every repeat carries only `data-img="<key>"` (no `src`), and the script copies the source in. The open cabinet drawer reuses the cabinet picture through the `--cab` custom property the script sets. This keeps one embedded copy per picture in the single-file build. Keep paths written out in full (`images/p-radio.webp`) so `scripts/inline.mjs` finds them.

Use WebP at quality about 70. Check the decoded ground colour of one product file and set `--tile` to it, so the picture and the tile meet without a seam.

## The sample pictures

All files in `assets/images/` are original renders of fictional products made for this skill: the round radio, ramp sampler, pocket recorder and column clock, ten accessories (`p-*.webp`), the radio under a spotlight on black, the sampler on a dark table, the four products in a row on pale paper, the recorder among smooth stones, a green cutting mat with parts laid out from above, and the clay parts cabinet (`cabinet.webp`). Replace them all with the user's own product pictures.

## Prompts, if the user has an image tool

- Product: "Studio product render of [object], three-quarter view from slightly above, [material and colour], matte body with glossy controls, fine surface detail, on a plain seamless background of #f5f5f5, one large soft key light from the upper left, short soft contact shadow, object in the centre taking under half the frame, no text, no logo, no screen content, high detail."
- Scene: "[Object] standing alone on a matte black floor under one soft overhead spotlight, falling off to black at the edges, product photography, no text, no logo."
- Staged view: "[Object] among smooth grey stones on pale sand, low three-quarter view, soft daylight from the upper left, no text, no logo."
- Cabinet: "Front view of a parts cabinet made of matte sage clay, twelve drawers of different widths in four rows, each with a blank recessed label slot and a rounded bar pull, three drawers with a round lock instead, soft light from the upper left, no text."

Ask the user for real product photographs before generating; never imitate a real company's product design.

## Without an image tool

Use the user's photographs on the tile ground, cropped square with the object centred and small. If there are none, leave the tile empty with only the name and price, and list the missing pictures in your reply. Do not draw flat vector stand-ins, hot-link stock photography or take pictures from other sites.
