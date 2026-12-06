# Images

The pictures carry the cheer. They are photographs, or images that look exactly like photographs: real fruit with real skin, glass bottles with condensation and a printed label, objects from a kitchen drawer, all lit by soft daylight. Many of them are cut out along their edge, with a transparent background and a soft contact shadow, so they can be stuck onto skies, fields and paper tiles like a scrapbook. Never swap them for flat vector fruit, cartoon illustration, emoji or glossy 3D renders; the ink doodles are the only drawn pictures on the site.

## Picture language

- **Scenes** (hero, tile backgrounds, page heads): wide daylight photographs of a pale blue sky with soft clouds over rolling green grass, an orchard, a picnic cloth, a crate of fruit on a table. Fresh saturated color, soft shadows, a gentle grain, no strong filters, no people's faces.
- **Cut-outs** (fruit, bottles, cans, objects): one object, photographed straight on or at a slight angle, cut along its edge, on transparent background (WebP with alpha), with a soft shadow under it. Whole fruit and halves showing the inside, a leaf or two, bottles with the label facing front.
- **Combinations:** a cut-out may sit on a scene (fruit piled on the grass in the hero) or on a plain pastel paper; two or three cut-outs per tile, overlapping each other and the tile's edge.
- **Products:** the user's own packshots, cut out, front view, all at the same scale and angle within a range.
- **People:** the user's own photographs only, in a polaroid frame or on a paper tile; never generated faces.

## Slots and ratios

| Slot | Ratio or size | Notes |
|---|---|---|
| Home hero | about 2.2:1, 1600 × 720 | The middle third stays calm: the brand mark floats there. Weight on the left and right edges |
| Wide tile scene | about 3:1 | Inside the wide tile's paper; the headline sits top left |
| Square tile | the paper is 1:1 | Plain pastel paper, or a scene cropped to the lower half; cut-outs anchored to the bottom |
| Sky head, photo head | about 2.5:1 on desktop, 4:3 on phones | The h1 label covers the middle; keep the sky calm there |
| Wide photo (contact) | 2.5:1 | Full width, a still life of the products |
| Polaroid | 3:1 crop of a scene, or the user's own 4:3 photographs | One per story moment |
| Bottle cut-out | 2:5 (200 × 500) | Label facing front, the cap included |
| Can cut-out | about 1:2 | Same light as the bottles |
| Fruit cut-outs | as the fruit, 150 to 350px wide | Halves show the cut face; keep a leaf where the fruit has one |
| Back-to-the-top object | about 2:1 | Any everyday object with a sense of play (a skateboard, a kite, a trampoline) |

Every `<img>` carries `width`, `height` and an `alt` that says what is in it; cut-outs that only decorate a tile with a heading use `alt=""`. Each image file is written once in the page: the first `<img>` with a given `data-img` key has the `src`, every later copy has only `data-img`, and the script copies the source. This keeps the single-file output small, because `scripts/inline.mjs` embeds every written path separately.

## Keep the picture work bounded

By default, reuse the stand-in files that ship with the template: rename them, rewrite the `alt` text and captions, and accept a subject that is close rather than exact. If you do make new pictures, finish them in the same turn and confirm each file exists before the page refers to it; never hand image work to a background job or a sub-agent. If a picture cannot be made, use a neutral colour block with a short caption in its place. Before delivery, check that every image file the page refers to exists.

## The stand-ins in `assets/images/`

All were rendered for this skill from scratch: shaded 3D forms with procedural skins (peach fuzz and speckles, seeds sitting in dimples on the strawberries, a dusty bloom on the plums, a ring of seeds and pale rays in the kiwi), soft lighting, contact shadows and grass growing in front of anything that sits on a lawn, then cut out with an alpha channel. Kites are paper with fibre, creases and spars showing through. They show no real brand, label or person and can stay only as clearly listed placeholders.

- Scenes: `hero.webp` (sky and hills with a kite and a pile of fruit), `sky.webp`, `kites.webp`, `crate.webp`, `picnic.webp`.
- Bottles: `bottle-plum`, `bottle-rasp`, `bottle-kiwi`, `bottle-carrot`, `bottle-apple` (one per sample smoothie or juice: a squat glass bottle with rounded shoulders, a paper wrap label with one colored dot and no lettering).
- Cans: `can-grapefruit`, `can-currant`.
- Fruit and veg: `orange-half`, `kiwi-half`, `lemon`, `plum`, `peach`, `pear`, `raspberry`, `strawberry`, `mint`, `carrot`.
- Objects: `canphone.webp` (two tin cans on a string, for "got something on your mind?") and `skate.webp` (the back-to-the-top object).

## Prompts for an image tool

- Cut-out fruit: "Photograph of one [ripe plum cut in half, showing the stone], soft natural daylight from the upper left, isolated on a transparent background, soft contact shadow under it, crisp edge, true colors, no text."
- Bottle: "Studio photograph of a small clear glass juice bottle filled with [deep purple smoothie], blank label in [color], screw cap, front view, isolated on a transparent background, soft shadow, no brand, no text."
- Scene: "Wide daylight photograph of gently rolling green hills under a pale blue sky with small white clouds, fresh saturated colors, calm middle area, no people, no buildings, 2.2:1."
- Still life: "Photograph of [three juice bottles, strawberries and mint] on a [checked picnic cloth on grass], bright soft daylight, overhead three-quarter view, no brand, no text, 2.5:1."

Cut the background away (or ask the tool for transparency), save as WebP with alpha at the slot's size, and check that every cut-out in a set shares the light direction and shadow softness.

## Without an image tool

Keep the stand-ins and list them as placeholders, or ask the user for product packshots and a few daylight photographs. Do not hotlink stock photos, do not draw flat vector fruit to fill the gaps, and never use another brand's packaging.
