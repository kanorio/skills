# Pictures and images

Pictures are the main content of this style after the words: the food, the rooms and the streets around them. Story pictures are framed and captioned like photographs in a family album; the big pictures behind page titles, goods and cards run without frames.

## The photographic language

One photographer, one way of looking:

- **Food:** straight down from above on a real table (marble, worn wood, enamel trays), or at a low three-quarter angle with steam or a pour. Daylight from one side, soft shadows, plates partly cut off by the edge of the frame, hands allowed.
- **Rooms:** eye level, the lamps on, a little of the street through the window, the room lived in but not crowded. No wide-angle distortion.
- **Streets and buildings:** early morning or dusk, level horizon, signs and shutters, one or two people seen from behind at most.
- **Color:** warm and natural, slightly faded like good film. Never filters, heavy vignettes or teal-and-orange grading.
- **Never:** text or logos inside pictures, posed smiles at the camera, flash, stock photos of people toasting, rounded corners, drop shadows.

## Frames and captions

- Story and feature pictures sit in `.frame` (or `.frame.dbl` for the one feature picture per page), with `.pic` around the `<img>`.
- Every framed picture has a caption: "Above:" under the frame, or "Right:" or "Left:" running vertically beside it in a `.side` figure. Captions name what is in the picture and where ("Kaya toast, soft eggs and a kopi."), in one plain sentence.
- Set the crop with `--r` on the `<img>` (`style="--r:4/3"`) and move the focus with `object-position`.
- Unframed: the home hero picture (4px corners), photograph heads, the location hero, the shop hero, the sign-off band, day cards, goods, location cards and the product picture. Pictures behind text have an empty `alt` because the text on them says what the page or link is.

## Slots and ratios

| Role | Ratio | Source size | Where | Notes |
|---|---|---|---|---|
| Home hero | 8:5 (3:5 on phones) | 1600 x 1000 | `.hero-pic` | A room or a table with dark areas; it is darkened under the quote. Keep the middle quiet and give it a portrait crop for phones. |
| Photograph head | 16:9, shown full-bleed | 2400 x 1350 | `.photo-head` | A room, a street or a table with a calm lower third: the title sits there. |
| Location hero | 16:9 | 2400 x 1350 | `.cafe-hero` | The front of the place or its staircase, darkened under the name. |
| Shop hero and sign-off | 16:9 | 2400 x 1350 | `.shop-hero`, `.sendoff` | A counter or a street with space on the left for the plate or the line. |
| Goods and product | 4:5 | 1200 x 1500 | `.good`, `.pdp-pic` | One object on a real surface, daylight from one side. |
| Introduction, tall | 4:5 | 1200 x 1500 | `.st-a` | The kitchen, the stove, a counter. |
| Introduction, small | 4:5 | 1000 x 1250 | `.st-c` | One dish or drink from above. |
| Day card | 5:6 | 1000 x 1200 | `.dcard` | Keep the bottom third simple: the plate covers it. |
| Split, wide | 4:3 | 1600 x 1200 | `.photos .big` | The signature dish. |
| Split, small | 4:5 | 1000 x 1250 | `.photos` | A drink, a grill, a pair of hands. |
| Locations band | 16:9 | 2400 x 1350 | `.band-bg` | A street at dusk; it is darkened. |
| Feature | 5:4 | 1600 x 1280 | `.feature .frame.dbl` | The special, close up. |
| Location card | 3:2 | 1500 x 1000 | `.cafe-pic` | The room or its best corner. |
| Journal | 4:3 | 1200 x 900 | `.post`, `.feature-post` | One subject per story. |
| Open Graph | 1200 x 630 | 1200 x 630 | `og:image` | Cream, the double-rule frame, the wordmark and one line. Export as PNG for production. |

Every `<img>` has `alt`, `width`, `height` and `decoding="async"`. When you swap in real photos, add `loading="lazy"` to every picture below the first screen and export WebP or AVIF under 300 KB each. Alt text says what is in the picture ("A bowl of laksa with prawns and half an egg, seen from above"), not what it means.

## Generating pictures

When an image tool is available, keep one prompt pattern per role so the set looks like one shoot:

- Dish from above: "Overhead photograph of [dish] on [a marble café table], natural window light from the left, soft shadows, plates partly cut off by the frame, warm faded film colors, no text, no logos, no faces."
- Drink: "Photograph of [drink] being poured, low three-quarter angle, steam visible, [green tiled wall] behind, warm natural light, film grain, no text, no logos."
- Room: "Photograph of a busy-but-calm old café interior with [marble tables, bentwood chairs, ceiling fans, warm lamps], eye level, evening light, no recognizable faces, no text or signage."
- Street: "Photograph of [a row of old shophouses] at dusk, lamps on, level horizon, one person seen from behind, warm faded colors, no readable signs."

Generate at the source size, crop to the slot ratio, and keep one color grade across the set.

## Without an image tool

The template's pictures are flat SVG drawings in the same language: one subject seen from above or straight on, a real-looking surface (marble, wood, tiles), five to eight flat warm colors, no outlines, no gradients, no text. Make new ones the same way, save them as files in `images/`, and reference them with `<img>` like photos so they can be swapped later. Tell the user which pictures are placeholders.

Never hot-link stock photos, and never use pictures, logos or artwork from a real restaurant, photographer or brand unless the user supplies them with permission.

## Wordmark and favicon

- The wordmark is live text: the name in Brygada 1918 italic 600 over a tiny tracked line of Cabin capitals between two short rules (`.brand-name`, `.brand-sub`). It uses `currentColor`, so it reads on paper and over photographs. Replace both lines; if the brand has a real logo, put its SVG in `.brand` instead and keep the size.
- The favicon is an ink square with a thin cream inner rule and a simple object of the brand (the sample uses a lamp). Keep it to three shapes.
