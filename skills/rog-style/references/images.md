# Images

The interface is black, white and red, so the mood comes from the pictures: products lit like a stage, sharp and detailed, dark around the edges, with a cold purple and blue glow and a few hot red details. One picture language per site. For a real brand that means its own product shots and event photographs; the sample uses original photo-like renders of fictional machines so that no real product appears.

## Picture language

- **Moody product shots (heroes, highlights, panels):** the product on a black, slightly reflective floor in a dark room. The product is in sharp focus with real detail (bevels, vents, hinge, keycaps, ports) and a clear rim light along its edges; long soft bars of red or violet light hang far behind it. Depth of field blurs only the background, never the product. Keep the product right of centre so copy can sit on the dark side.
- **Cut-outs (gear rail, product cards, comparison, rewards, prizes):** the product alone on a transparent background with a soft contact shadow, three-quarter view, the same camera height and scale across a line-up, filling most of the frame. On white and grey sections the cut-out sits straight on the page; in dark places the `.cutout` class adds a dark studio glow behind it.
- **Scenes (esports, campaign, membership):** an arena seen as a sea of small phone lights facing a wide stage screen, with beams crossing through haze, or a desk at night with warm bokeh. No figures, no faces, no team shirts, no readable screens or signs.
- **Screens:** every product screen shows a different abstract picture (dusk ridges, a neon corridor, ribbons of light, a planet edge, a night road, an aurora, a dashboard). Never the same gradient twice, never a real game, a logo or readable text.
- **Simple shapes:** when a product's form is plain (a box-shaped desktop, a flat lid), crop tighter and let a dark rim light carry it; do not make it the largest thing on the page.

## Slots and ratios

| Slot | Ratio | Notes |
|---|---|---|
| Home hero slides | about 16:7 on desktop, cropped tall on phones | Copy sits on the left; keep the product right of centre and leave the left third dark |
| Section heroes (laptops, esports, campaign, membership, support, downloads) | full width, 360 to 560px tall | Same rule: a dark side for the copy |
| Gear rail tiles | 4:3 | Cut-outs straight on the white section, five per row on desktop |
| Product cards and comparison | 4:3, `object-fit: contain` | Cut-outs on white or grey, same scale |
| Series cards, use tabs, earn and reward cards | 16:10 | Moody shots, or cut-outs on the studio glow |
| Article cards and article pictures | 16:9 | Any of the moody shots or scenes |
| Prize tiles | 1:1 | Three cut-outs per prize |
| Product page hero | 16:9, at most 640px tall | A wide moody shot, or a cut-out centred on the dark glow at no more than its own size |
| Product page band | full width, 16:7 | A wide moody shot under the centred product name |

Every `<img>` carries `width`, `height` and an `alt` that says what is in it; decorative repeats use `alt=""`. Each picture file is referenced once: the first use is an `<img data-key>` in the page and every repeat is an `<img data-img>` that the script fills. Add a new cut-out's key to `CUTOUTS` in the script so its repeats get the `.cutout` class.

Check every large slot at 1:1 before delivery: no soft or blurred product, no stripes, no banding in dark gradients. Keep pictures no wider than their largest slot so they are never scaled up, and keep the single-file page near 0.6 MB.

## Making pictures

By default reuse the template's pictures as they are: change the file name, the `alt` and any caption, even when the subject is not an exact match. If you do make a new picture, finish it in the same turn and confirm the file exists before the page refers to it; do not hand image work to a background job or a sub-agent. If you cannot make it, use a neutral placeholder block with a caption instead. Before delivery, confirm that every picture the page refers to exists.

Prompts for an image tool:

- Moody hero: "Photo-like render of a dark graphite gaming laptop, three-quarter view, lid open, on a black reflective floor in a dark room, crisp edges with a thin rim light, red keyboard backlight, an abstract violet picture on the screen, long soft bars of red and violet light far behind, background out of focus, product sharp, film grain, laptop right of centre, no logos, no text, 16:7."
- Cut-out: "Studio product photograph of a [colour] laptop, three-quarter view, lid open, an abstract picture on the screen, soft overhead light, transparent background with a soft contact shadow, no logos, no text, 4:3."
- Scene: "Esports arena from the back of the hall, the crowd seen only as hundreds of small phone lights, a wide red and blue stage screen, beams crossing through haze, no people visible, no readable screens or text, 2:1."
- Gear cut-out: "Studio photograph of a black [mouse / headset / keyboard], three-quarter view, a small red light, soft rim light, transparent background with a soft contact shadow, no logos, 4:3."

## Without an image tool

Keep the template's pictures, or use flat dark placeholders (`--surface` with a thin `--border` frame and a small uppercase label). Never use flat illustrations in place of product pictures, never hotlink stock photos, and never use photographs of real products, teams or players. Creator panels keep their neutral portrait slot (`.por`, an outlined initial on a dark glow) until the brand supplies its own pictures, which should be back or side views, never a face to camera.
