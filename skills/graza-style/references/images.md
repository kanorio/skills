# Images

The pictures carry the appetite. They are photographs, or images that look exactly like photographs: glass jars with ridged lids and wrap labels standing on a stone ledge in front of a plaster wall, food on wooden tables by a bright window, fields seen with a shallow depth of field. Light is warm and soft, colours are a little sun-faded, and the background falls out of focus. Never fill a photo slot with flat vector art, cartoons, emoji or glossy plastic 3D; the solid-ink mascots and the labelled botanical drawing are the only drawn pictures on the site, and they never sit inside a photo frame.

## Picture language

- **Packshots** (product cards, product view, sets, menu cards): one product or a small group, straight on at eye level, centred low on a warm plaster wall with a stone or linen ledge, soft daylight from the upper left, a soft contact shadow, the label facing front. Every packshot in a range shares the same wall, ledge, height and light.
- **Still lifes** (hero): a front or three-quarter view of food and products on a wooden table with a blurred kitchen behind it (window light, a plant, a shelf). Leave calm space where text sits: bottom left in the hero.
- **Macro and place** (photo bands, journal lead, origin pages): a close texture of the raw ingredient or a wide landscape where it comes from, with a strong depth of field.
- **Recipes, journal cards and the footer strip** show food and kitchens on a real site: the finished dish on a plate or board, hands at work, a bowl on the counter, shot like the still lifes. Use the user's own food photography first. Crops of the packshots are only stand-ins until photo-quality food pictures exist; when you stand in, vary them (a lid, a label, part of a set, a corner of the table, the comb) so neighbouring pictures never look the same.
- **People:** the user's own photographs only; never generated faces.
- **No readable text** on generated labels, signs or packaging; use colour bands, dotted rows and a simple badge instead.

## Slots and ratios

| Slot | Ratio or size | Notes |
|---|---|---|
| Home hero | 2:1, 1600 × 800 | Objects on the right two thirds; bottom left stays darkish and calm for the headline and pill |
| Promo photo | 4:3 crop of a packshot | Inside a bordered 20px frame on a sunflower block |
| Product card, product view | 4:5, 600 × 750 | Packshot; the flag and price sit in the top corners, keep them clear |
| Mega menu, phone menu cards | 1:1 crop of the packshot | Same files, cropped by CSS |
| How-to card, journal cards, recipe head | 4:5, 11:9 and half-width | The plated dish or a kitchen scene. Stand-in: a crop of a packshot or the hero, framed differently per recipe through `.ph` (`--pos`, `--z`, `--o`) |
| Photo band, journal lead | about 1.4:1, 1000 × 714 | The macro; text bottom left, the ingredients card top right |
| Footer photo strip | 4:5 crops | Food, kitchens and the raw ingredient, no two neighbours alike. Stand-in: `.ph` crops (a lid, a label, part of a set, either side of the hero, the comb) |
| Origin collage | 3:4 crops | Two photos side by side |

Every `<img>` carries `width`, `height` and an `alt` that says what is in it; thumbnails and decorative copies use `alt=""`. Each image file is written once in the page: the first `<img>` with a given `data-img` key has the `src`, every later copy has only `data-img`, and the script copies the source. This keeps the single-file output small, because `scripts/inline.mjs` embeds every written path separately. Keep the single-file page near 0.6 MB: the stand-ins are 600 × 750 packshots, a 1600 × 800 hero and a 1000 × 714 macro at WebP quality about 60; only the hero needs 1600 to 2400px.

## Keep the picture work bounded

By default, reuse the stand-in files that ship with the template: rename them, rewrite the `alt` text and captions, and accept a subject that is close rather than exact. If you do make new pictures, finish them in the same turn and confirm each file exists before the page refers to it; never hand image work to a background job or a sub-agent. If a picture cannot be made, use a neutral colour block with a short caption in its place. Before delivery, check that every image file the page refers to exists.

## The stand-ins in `assets/images/`

All were rendered for this skill from scratch with shaded procedural forms: glass with refraction-like gradients and highlights, honey with depth colour, ridged lids, wrap labels with a dotted border and a small flower badge, wood grain, plaster and linen, bokeh backgrounds and depth of field. They show no real brand, label, text or person and can stay only as clearly listed placeholders.

- Hero: `hero.webp` (two jars, cherries and a lemon on a table by a window).
- Packshots: `jar-clover`, `jar-buckwheat`, `jar-sage`, `jar-hot`, `jar-whipped` (one squat jar per product, each label a different colour), `set-three`, `set-flight`.
- Macro: `comb.webp` (honeycomb close-up with a shallow depth of field).

## Prompts for an image tool

- Packshot: "Studio product photograph of one [squat glass jar of golden honey with a dark olive ridged lid and a plain cream wrap label with a small flower badge], front view at eye level, on a stone ledge in front of a warm plaster wall, soft daylight from the upper left, soft contact shadow, no text, no brand, 4:5."
- Still life: "Photograph of [two jars of honey, a bowl of cherries and a lemon] on a wooden table, bright window and a plant blurred behind, warm soft light, shallow depth of field, objects on the right, calm space bottom left, no people, no text, 2:1."
- Recipe: "Photograph of [a honey drip cake with cherries on top] on a wooden table, kitchen softly blurred behind, warm daylight, front three-quarter view, no text, 5:4."
- Place: "Wide photograph of [painted hive boxes in a golden meadow below green hills], late afternoon light, foreground flowers out of focus, no people, 2.2:1."

Save as WebP at the slot's size, and check that every packshot in a set shares the wall, ledge, scale and light direction.

## Without an image tool

Keep the stand-ins and list them as placeholders, or ask the user for packshots on a plain wall and a few kitchen and origin photographs. Do not hotlink stock photos, do not draw flat vector food to fill the gaps, and never use another brand's packaging.
