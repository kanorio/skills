# Pictures and images

Pictures in this style are 3D renders of matte, hand-shaped toys: soft modelling-clay surfaces with faint fingerprint grain, rounded edges, warm light and gentle shadows. They are the brand's warmth; everything informational (tables, charts, logs, maps) is drawn in HTML instead.

## The visual language

- **Material:** matte clay or plasticine, no gloss, no metal, no glass. Forms are pressed by hand: edges a little uneven, surfaces with shallow dents and fingerprint grain, never the perfect smoothness of a molded toy. Soft ambient occlusion in the creases, a little film grain.
- **Color:** saturated toy colors (cobalt, coral, sun yellow, lilac, teal, lime, pink) on warm neutral or sky backgrounds. One or two hues lead each picture.
- **Two kinds of picture.** Wide scenes: a whole small world seen from slightly above (sea and islands, dunes, a bank of clouds) with a few toy objects in it, a sky gradient and atmospheric depth. Studio objects: one toy on a colored round plinth against a warm beige backdrop, centered, lit from the upper left, shot square.
- **Subjects:** objects that suggest direction, signals and reach (kites, a pinwheel, balloons, a lighthouse, a sailboat). Pick objects that fit the brand's own story; keep them friendly and slightly abstract.
- **Never:** photos, people or faces, readable text, logos, UI inside the render, flat vector illustration, or a scene that recreates another company's illustration or characters.

## Slots and ratios

| Slot | Where | Ratio and size | Kind |
| --- | --- | --- | --- |
| Home hero | `.hero::before` CSS background | 2880 by 1600 (2x of the 1440 by 800 slot, so it stays sharp on high-density screens) | wide scene; keep the lower left calm and dark enough for white text |
| Customers hero | `.bleed` CSS background | 1440 by 640 | wide scene; keep the top band calm for the giant title |
| Skyline | `.scape` CSS background behind the footer | 1440 by 900 | wide scene, anchored at the top; kites and balloons in the upper third, the top of a cloud bank at about 30 percent, then soft clouds to the bottom. The `.shore` spacer shows the upper part; the footer card floats over the rest with the scene visible on both sides |
| Feature panels | `.feat .shot` | square, 640 | studio object |
| Bento lead | `.bcard .b-img` | 4:3 crop of a square | studio object |
| Story head | `.s-media .shot` | square shown whole on a darker band | studio object |
| Article figure | `.pfig` | square centered in a 2:1 pastel frame | studio object |
| Blog thumbnails | `.thumb` | 16:10 crop of a square | studio object, or a word on a saturated card |
| Careers and about band corners, event feature, 404 | `.fband .corner`, `.efeat .shot`, `.nf .shot` | square | studio object |
| Customer tile minis | `.tmini` on tiles whose story has `mini: true` | square shown at 84px | studio object; give it to at least half the tiles |

The three wide scenes are CSS backgrounds, each written once in the stylesheet. Every square picture is an `<img>` filled from the `IMAGES` map.

## Wiring pictures

- The `IMAGES` map in the script lists every square file once: `balloon: "images/balloon.webp"`.
- Static tags carry the key instead of a `src`: `<img data-img="balloon" alt="..." width="640" height="640">`. `fillImages()` sets the sources when a view renders.
- `STORIES` and `POSTS` entries use `img: "balloon"`; a post without a picture uses `word: "Fair maps"` and gets a saturated word card instead.
- To add a picture, save it in `images/`, add one line to `IMAGES`, and use the key. Do not write `images/...` paths anywhere else, or `inline.mjs` will embed the file again.
- Never show the same picture twice in one view. The story page shows the customer's picture once and its name tile in the sticky index.
- While a picture loads, its slot shows a warm beige or the panel's tone, never an empty white box.

## Image work has a limit

Pictures are the slowest and most expensive part of a build. Keep them bounded:

1. **Default: reuse the bundled renders.** Copy `assets/images/` and give each picture a new file name, alt text and caption that fit the brief, even when the subject is not an exact match. A kite or a lighthouse can stand for almost any product promise.
2. **New pictures only in the same turn.** If you make a new picture, finish it in the same turn, check that the file exists in `images/`, and only then reference it in the page. Never hand picture work to a background job or a subagent and end the turn waiting for it.
3. **If a picture cannot be made, use a placeholder.** A neutral block in the slot's ratio (warm beige `#e4d2b8` or the panel's tone) with a short caption of what belongs there. Tell the user which slots hold placeholders.
4. **Before delivery,** confirm that every key in `IMAGES` and every CSS `url()` points to a file that exists. `inline.mjs` fails on a missing file; fix the reference rather than deleting the slot.

## Generating pictures

When an image tool is available, keep one prompt pattern per kind so the set looks like one family:

- Studio object: "3D render of a [hot-air balloon with lilac and white stripes] made of matte modelling clay, hand-pressed shapes with slightly uneven edges, shallow dents and faint fingerprint texture, standing on a [teal] round clay plinth, warm beige studio backdrop, soft light from the upper left, gentle shadow, centered, square, no text, no logos, no people."
- Wide scene: "Wide 3D render of a miniature [sea with sandy islands, a striped lighthouse, a small sailboat and two kites] made of matte modelling clay, toy-like, seen from slightly above, soft warm afternoon light, blue-to-peach sky, gentle depth of field, calm empty area in the [lower left], no text, no logos, no people."

Generate at the slot size or larger, export WebP under 60 KB for squares, under 120 KB for the footer and customers scenes and under 130 KB for the 2x home hero, and keep the whole page under about 0.6 MB once inlined. Do not recreate an illustration, mascot or composition from a real company's site.

## Without an image tool

The bundled renders are original and free to reuse: five square studio objects (`balloon`, `lighthouse`, `pinwheel`, `kite`, `boat`, 640 by 640) and three wide scenes (`hero`, `dunes`, `shore`). Reuse them as described above; if a slot has no fitting picture, use a word card (`.thumb` with `.word`) or the neutral placeholder. Never fall back to stock photos, emoji or flat clip art.

## Brand mark and wordmark

- The wordmark is live text in Hanken Grotesk at weight 700 with -0.055em tracking, in lowercase, after the mark. Replace it in the header, the phone sheet, the footer and `og.svg`.
- The brand mark (`illustrations/mark.svg` and the inline `#mark` symbol) is a cobalt rounded square with a white diamond kite, its two spars cut in cobalt, and a lime tail curling below it. Redraw it for the brand at the same size, keep it readable at 16px, and give it a meaning from the brand's own story.
- Customer glyphs (`#g1` to `#g4`) are simple filled shapes that stand in for customer logos. Replace them with the customers' real marks only when the user supplies them.
