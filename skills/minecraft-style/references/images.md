# Pictures and images

This style is block art, not photography and not painting. Every picture is a small diorama built from square blocks: each block shows a light top face and a darker side, terrain rises in steps with right-angle edges, and the sky is two or three flat bands. The picture is drawn small and scaled up with hard edges (`image-rendering: pixelated`), so at 1440px each block reads as a tile about 36 to 45 pixels wide. The pictures carry the warmth and the colour; the interface stays near-black, green and paper.

## Default: reuse the bundled pictures

- **Use the user's own art first.** Game key art, screenshots and block or pixel art the user owns go into the slots below.
- **Otherwise reuse the stand-ins in `assets/images/` by default.** Rename the files to the brand's subjects, rewrite every `alt` text and caption, and adjust `object-position` so the subject sits clear of the caption panel. This is fine even when the subject is not an exact match: a harbour islet can stand for any calm open world, the storm for any dramatic update, the market dock for any shop.
- **A new picture only when the page cannot work without it, finished in the same turn.** Write the file, confirm it exists in `images/`, and only then reference it in the page. Never hand picture work to a background job or a sub-agent and end the turn: a page that points at missing files is broken.
- **If a picture cannot be made**, use a neutral placeholder block (`background: var(--surface-2)` at the slot's ratio) with a short caption naming what belongs there, and list it in your reply.
- **Before delivery**, confirm that every image file the page references exists.

## The picture language

- **Blocks:** at the native 320 x 180 a block is 8 pixels wide (4 pixels in the footer diorama). Every solid thing is a stack of whole blocks: islands, cliffs, houses, trees, boats, clouds. A block has three faces: a light top, a front in the material colour and a side about a fifth darker, with a one-pixel darker line along the bottom edge. Nothing is round; slopes are stairs.
- **Viewpoint:** heroes and game cards are three-quarter dioramas seen from a little above, so tops and sides both show. Wide scenes can be straight on, but terrain still steps back in rows.
- **Terrain:** stepped terraces with right-angle cliffs, two to four levels high, standing in flat water. Water is a plane of blocks with short runs of light foam, not noise.
- **Sky:** two or three flat horizontal bands, a square sun or moon, and clouds made of thin slabs. No gradients and no dithering anywhere.
- **Materials:** the brand's own. The sample uses sand, wet sand, pale stone, planks, sea glass, kelp, teal and cream cottages, red and white lighthouse bricks, brass and lamp light. Pick five to eight materials per picture and keep each one to a flat front colour, a lighter top and a darker side.
- **Life:** objects carry the story instead of figures: boats, lamps, stalls, crates, buoys, bunting. If a creature is needed, build it as a low stack of blocks in a sea colour.
- **Never:** grass blocks with a dirt side texture, square-headed humanoid figures, green four-legged creatures, pickaxes, diamonds, or any other block, character, creature, item, tool or world from an existing game. No text or logos inside pictures, no real people.

## Slots and ratios

| Role | Native size | Where | Notes |
|---|---|---|---|
| Hero and page hero | 320 x 180 | `.slide .art`, `.game-hero`, `.m-hero`, `.mk-hero`, `.a-hero` | Full-bleed and cropped by `object-fit: cover`; set `object-position` so the subject stays visible beside the caption panel at 1440 and above it at 390. |
| Card picture | 320 x 180 | `.gcard` (square crop), `.ncard` (16:9), `.mcard`, `.make-cards` | One file serves every crop; move the focus with `object-position` in the data (`pos`). |
| Icon | 64 x 64, transparent | `.how img`, guide cards, the 404, the byline avatar | One block object on a single block of ground, centred, drawn at 64 and shown at 160 (112 on phones). |
| Footer diorama | 72 x 28, transparent | `.diorama` | A tiny islet of the brand's world in 4-pixel blocks. |
| Open Graph | 1200 x 630 | `og:image` | The mark scaled up on the dark page colour with a green ground strip; add the name and export PNG for production. |

Every `<img>` has `alt`, `width` and `height`; decorative thumbnails in tab lists use `alt=""` because the button's label names them. Do not add `loading="lazy"` in a single-file delivery; on a deployed site, lazy-load pictures below the first screen. Block art compresses well: save scenes as lossless WebP or PNG (a 320 x 180 scene is 2 to 6 KB). Paths are written once in the `IMG` map in the script and in the static first-screen HTML; never assemble a path from a variable.

## The sample pictures

`assets/images/` holds original block-built stand-ins at 320 x 180: `sunset-dock` (a stepped sand and stone islet with a lighthouse and cottages beside a plank dock at sunset), `harbor-day` (a terraced island with cottages, pines and a lighthouse on a sunny day), `frost-festival` (snowy terraces above a frozen bay with lantern posts), `undertow` (sand terraces under the sea with kelp columns, sea glass and a whale), `regatta` (block sailing boats racing between buoys), `night-pier` (a lantern pier under stepped northern lights), `postboat` (stilt houses under bunting and a mail boat), `storm` (a lighthouse on a stone cliff with a stepped beam in the rain), `market-dock` (striped stalls on a plank dock), `kelp-farm` (floating kelp lines and a boat of crates), `workshop` (a hull on a bench in a plank room) and `tide-pools` (a sandbar with rock pools and crabs). The 64 x 64 icons are `how-tide` (a buoy), `how-trade` (crates and jars), `how-home` (a cottage) and `how-chart` (a sea chart), and `diorama` is the footer islet. They are free to use but they are placeholders: replace them with the user's art before launch and list every remaining one in your reply.

## Making a new picture

**With an image tool:** keep one base prompt and change only the subject, then reduce the result to the native size with nearest-neighbour scaling and cut the palette to 24 colours or fewer:

> Original voxel diorama, 320 x 180, built from large square blocks with light top faces and darker sides, [subject], stepped terraces with right-angle edges, sky in three flat bands, square [sun / moon], slab clouds, flat colours, no dithering, no anti-aliasing, a calm empty area on the [left / right], no text, no logos, no characters, blocks or items from existing games.

**Without an image tool:** draw it in code in the same turn. A short Python script with Pillow is enough:

1. Paint the sky as two or three flat bands and add a square sun and slab clouds.
2. Place blocks on a grid with `(x, y, z)` coordinates. Project each block with an oblique view: block front `B = 8` pixels, top face `T = 4` pixels tall, each step back in `z` shifts the block 3 pixels right and 4 pixels up.
3. Draw from the back row to the front, bottom to top, left to right. For each block, draw the top face (the material lightened by about 15 percent), the side face (darkened by about 20 percent) and the front face, then a one-pixel darker line along the bottom of the front.
4. Lay a water plane of blocks one level below the land, with short light runs for foam, and make it wider than the canvas so the skewed rows reach both edges.
5. Build the subject from boxes of blocks: terraces two to four levels high, cottages with stepped roofs, lighthouses as stacked red and white rings, boats as a hull row with a sail column.

Save it as lossless WebP in `images/`, open it to check, and only then reference it. Check a set side by side: the same block size, the same viewpoint, the same palette warmth, one light per picture.

## Wordmark and favicon

- The wordmark (`.word`) is the brand name in Pixelify Sans 700 capitals with a hard two-pixel shadow, after the mark (`#mark`: a 16 x 16 pixel tile with a kelp stalk). Replace the mark with the brand's own pixel symbol drawn on a 16 x 16 grid, or with the user's logo file.
- The pixel foam at both ends of the header (`#foam`) is decoration; replace it with a texture from the brand's world (leaves, sparks, stars) or delete it.
- The favicon (`illustrations/mark.svg`) is the same 16 x 16 tile.
- The studio lockup in the footer is a teal block mark beside the studio name. Keep it in a sand, teal or neutral colour of the brand's own; do not make it a red square.
