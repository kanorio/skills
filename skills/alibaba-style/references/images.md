# Images

## Workflow (read first)

- **Default: reuse the template's stand-in picture files** in `assets/images/`. Rename the file, rewrite `alt`, point the `IMAGES` entry at it, and use it even when the subject does not quite match the new brief. Do not re-render or redraw them. In your reply, list them as stand-ins to replace with the business's own product photos before launch.
- **A new picture** only when the page cannot work without it, finished in the same turn: write the file, confirm it exists, then write it into the page. Never hand picture work to a background task or subagent, and never reference a file that does not exist yet.
- **If it cannot be made**, leave the slot as a neutral placeholder: the empty `--tile` square of the card or stage, with the product name as `alt` and in your list of pictures to supply.
- **Before delivery**, confirm that every `images/` path in the page and in `IMAGES` exists.

## The picture language

This style sells with honest catalog photographs. Every product is shown the same way, alone and centered on a light, even ground inside a gray tile, so a grid of twelve items reads as one tidy price list. Real photographs, never flat drawings or 3D toys.

- **Product photos.** One studio, one light: the product alone, front three-quarter, soft even light from the upper left, a soft contact shadow, no props, no hands, no text, no packaging other than the product's own. Shoot on white or very light gray so the `--tile` shows around it in both themes.
- **Cloth and other soft goods** must read as cloth: visible weave or slub, soft folded edges with the layers showing, a stitched hem, never smooth slabs.
- **Options.** Products that come in colours have one photo per colour, shot identically (`mug.webp`, `mug-moss.webp`, `mug-slate.webp`). The colour options on the product page are small thumbnails of those photos, not flat swatches.
- **The about page** is the one place for a wider scene: a calm still life of the products on a linen cloth with a plain wall behind (`still.webp`, 2:1), under a dark overlay, and one product photo per colour block. Products and materials, never people or factory floors that are not the user's own.
- Keep one scale per family: every mug the same height in its tile, every box the same width. Never crop a product inside the grid.
- The gallery's three views are front, a close-up of the finish, and the product packed in its carton. Real photos should follow the same three; the template reuses the front photo with a caption for the close-up and the mailer box for the packed view.

## Using photos

`IMAGES` near the top of the script maps every product to its photo:

```js
const IMAGES = {
  mug: "images/mug.webp", "mug-1": "images/mug-moss.webp", "mug-2": "images/mug-slate.webp",
  espresso: "images/espresso.webp",
};
```

The key is the product `id`, or `"<id>-<n>"` for the photo of option `n` (0 is the product's own key). Workshops add `"ws-<id>"` for their wide photo. `art()` reads it for every card, the mega menu bubbles, the product page, the workshop rows, the inquiry list and the toast. Write each path in full and in quotes; never build image paths from variables, or `scripts/inline.mjs` cannot embed them in the single file. Static spots that show a photo directly (the highlight tiles, the new-season slides, the product page's static first product, the about header and colour blocks) are edited by hand: change the `src`, keep `width`, `height` and `alt`.

## Slots and ratios

| Slot | Ratio | Export size | Notes |
|---|---|---|---|
| Product tile, gallery stage, inquiry line, mega menu bubble | 1:1 | 520 × 520 or larger WebP on white or very light gray | Product fills about 70 percent of the frame |
| Colour options, gallery thumbnails | 1:1 | the same files | Shown at 48 to 64px |
| Highlight tiles, new season | 1:1 | the same files | One per tile or slide |
| Workshop rows | 1:1 | the same files | Four per row, with prices |
| Workshop rows | about 2:1 | 600 × 292 or larger | One wide studio photo per workshop (`ws-<id>.webp`): its products together on a cloth or bench, or the real workshop |
| About header | 2:1 | 1200 × 600 or larger | Products on a table; the left half stays calm under the overlay for the headline |
| About colour blocks | 4:3 crop of a 1:1 photo | the same files | One product per promise |
| Company mark | square | SVG | The profile card shows it at 72px |
| Open Graph (`illustrations/og.svg`) | 1200 × 630 | | The mark and the wordmark |

Use WebP (quality 75 to 85) with `width`, `height` and a real `alt` on every image that is not decorative. The template's photos are 520px squares at 5 to 9 KB each and the wide workshop photos 3 to 6 KB, so all of them stay under 150 KB together. In a single-file delivery keep images eager (no `loading="lazy"`); a deployed site can lazy-load below the first screen.

## Prompts for an image tool

Keep one prompt base and change only the product:

> Catalog product photograph of [product], centered, front three-quarter view, on a seamless very light gray background, soft even studio light from the upper left, soft contact shadow, sharp focus, true colours, no props, no hands, no text, no logos, square frame with the product filling about 70 percent.

For the about header: "still life photograph of [three or four of the products] on a pale linen cloth against a plain light wall, soft daylight from the right, generous empty space on the left, no people, no text, wide 2:1 frame".

## Without an image tool

Reuse the stand-in photos as described above and list every product picture the user must supply, product by product, in your reply. Do not hotlink photos from marketplaces, manufacturers or other stores, do not use another company's logo, packaging or watermark, and do not show factory floors or people that are not the user's own.
