# Images

## Workflow (read first)

- **Default: reuse the template's stand-in picture files** in `assets/images/`. Rename the file, rewrite `alt` and captions, and use them even when the subject does not quite match the new brief. Do not re-render or redraw them. In your reply, list them as stand-ins to replace with the business's own product photos before launch.
- **A new picture** only when the page cannot work without it, finished in the same turn: write the file, confirm it exists, then write it into the page. Never hand picture work to a background task or subagent, and never reference a file that does not exist yet.
- **If it cannot be made**, leave the slot as a neutral placeholder: the empty `--surface-2` square of the card, with the product name as `alt` and in your list of pictures to supply.
- **Before delivery**, confirm that every `images/` path in the page and in `IMAGES` exists.

## The picture language

The market sells with honest, daylight product photographs, one piece per square, so a grid of six from six different studios still reads as one shelf.

- **Product photos (1:1).** The piece alone or with one quiet companion (a cup beside a tin, a lid beside a jar), soft daylight from the upper left, a soft contact shadow, a plain wall and tabletop in a muted colour that suits the piece (sage, sand, blush, pale blue, butter), no text, no logos, no hands holding it. Small things (jewellery, cards, tape, spoons) are shot from above on paper or linen. Fill most of the frame; the square is cropped edge to edge, never framed by a border.
- **Room scenes (3:2 or wider).** The same light in a lived-in corner: a shelf of pots, a set table, a desk at dusk. Used on the mosaic, the journal, the edit hero and the seller hero. No faces; people appear as hands or not at all.
- **Banners.** Poster banners are built in HTML: a solid content colour, a headline in type, and a product photo filling the lower square. Do not bake text into pictures.
- **Studio logos** are monograms in a content colour until the studio supplies its own square logo.

## Slots and ratios

| Slot | Ratio | Size in the template | Notes |
|---|---|---|---|
| Product card, results, ranks, cart | 1:1 | 520 × 520 | One file per product; the product id is its key. |
| Product gallery | 1:1 | 520 × 520 | The photo, then two settings at home (a set table, a desk, a shelf) by category. Real shops add their own angles and in-use pictures. |
| Mosaic big tile, journal lead, edit hero | 3:2 to 16:9 | 900 × 600, 1200 × 700 | Room scenes. |
| Seller hero | full width, about 520 px tall | 1200 × 700 | Under a 60% scrim with white text. |
| Circle shortcuts | 1:1 shown round | 520 × 520 | Reuses product photos. |

## Using photos

Each picture path is written once. The first `<img data-img="key" src="images/key.webp">` in the page carries it; every other `<img data-img="key">` copies it at runtime. Pictures that no static `<img>` carries go in `IMAGES` near the top of the script with their full quoted path (`mug: "images/mug.webp"`), never built from a variable, so `scripts/inline.mjs` can embed them. Give every `<img>` `alt`, `width` and `height`; never `loading="lazy"` in the single file.

## Prompts

When an image tool is available and a new picture is truly needed:

- Product: "Square product photograph of [piece, material, colour], alone on a [muted colour] tabletop against a plain wall of a slightly lighter shade, soft window light from the upper left, soft contact shadow, shallow depth of field, fine film grain, no text, no logos, no people."
- Flat lay: "Top-down photograph of [small piece] on [paper or linen] in [colour], soft daylight, gentle shadow to the lower right, no text."
- Room: "Wide photograph of [shelf of ceramics / set table / desk with a lamp at dusk], warm natural light, calm composition, no people, no text, no brands."

## Without an image tool

Keep the stand-ins, or use the `--surface-2` placeholder square with the product name as `alt`. Never hotlink stock or marketplace photos, and never use another shop's product pictures.
