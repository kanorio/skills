# Pictures and images

Photographs carry this style. The first screen is one picture, so every picture has to look as if the same photographer made them all in one season: daylight, close to the ground, things that grow and things on a table.

## The photographic language

- **Light:** daylight only, soft and a little overcast; a window or a lamp at dusk for rooms. No flash, no studio rim light, no hard noon sun.
- **Colour:** natural and slightly muted: leaf greens, earth, linen, stoneware, the occasional red of a poppy or a berry. One grade across the set. Never teal-and-orange, HDR or heavy vignettes.
- **Subjects:** the garden and the landscape around the place; ingredients laid flat on linen or standing against a wall; one dish from above; the room set for service; the shelves of the store room; finished products on a plain paper sweep.
- **Composition:** landscapes at eye level with a calm sky, so white type can sit at the top and bottom; still lifes from directly above or straight on, with air around them. Keep the important part of a hero in the middle band, since the top and bottom carry the header and the title.
- **People:** hands at work, a cook seen from the side, the team together once on the about page. Never posed at the camera for a hero.
- **Never:** text, logos or watermarks in pictures; stock smiles; steam effects; rounded corners, frames or shadows added in CSS.

## Slots and ratios

| Role | Ratio | Source size | Where | Notes |
|---|---|---|---|---|
| Home hero | 80% of the screen: about 2:1 on desktop, tall on phones | 2400 x 1600 | `.hero > img` | Set `--pos` so both crops keep the subject; a calm sky helps the header. |
| Photo head | the same as the hero | 2400 x 1600 | `.photo-head > img` | Flat lays, rooms and landscapes crop well; keep the lower left calm for the title. |
| Tile | 4:3 | 1600 x 1200 | `.duo .ph` | One subject each; the pair should differ (a product, a room). |
| Letter and about | 4:5 | 1200 x 1500 | `.letter .ph` | A still life standing up or a dish from above. |
| Card (pantry, journal) | 4:5 | 900 x 1125 | `.card .ph` | Products on one paper sweep, centred, the same distance from the camera. |
| Product page | 4:5 | 1200 x 1500 | `[data-p="img"]` | The same picture as the card, larger. |
| Wide picture | 21:9 (4:3 on phones) | 2400 x 1030 | `figure.wide` | The room or the landscape, inside the gutter. |
| Slider | 16:7 (4:3 on phones) | 2400 x 1050 | `.slide .ph` | Two to five pictures of one set; subjects centred, the edges get cropped. |
| Menu sheet | tall, about 3:5 | 1200 x 1500 | `.sheet-photo` | One still life or detail, calm and light; it sits beside the links on paper. |
| Article figure | 16:9 | 2400 x 1350 | `.prose figure` | Bleeds past the text column. |
| Open Graph | 1200 x 630 | 1200 x 630 | `og:image` | Paper, the wordmark and one line. Export as PNG for production. |

Every `<img>` has `alt`, `width` and `height`. Alt text says what is in the picture ("Quince, plums and rosehips laid out on blue linen"), not what it means. Card pictures inside a link that already names the thing may use `alt=""`. Do not add `loading="lazy"` or `decoding="async"` in a single-file delivery (the pictures are embedded anyway, and full-page captures skip lazy pictures); on a deployed site, lazy-load pictures below the first screen. Export WebP or AVIF under 300 KB each.

## The sample pictures

`assets/images/*.webp` are rendered stand-ins in this language, original and free to use: a glasshouse and a timber barn behind a meadow (`garden`), a flat lay of fruit and berries on linen (`linen`), a dish from above (`plate`), a bottle and jars on oak (`pantry`), bowls on a counter under lamps (`counter`), vegetables against a wall (`harvest`), the dining room (`room`), a shore with dune grass (`shore`), shelves of ferments (`ferments`), a basket of mushrooms on moss (`foraging`), and eight products on paper (`p-*`). They are placeholders: replace them with the user's photographs before launch and list every remaining placeholder in your reply.

## Generating pictures

When an image tool is available, keep one base prompt and change only the subject:

> Natural daylight photograph, [subject], soft overcast light, muted natural colours, leaf greens and earth tones, shot close to the ground, calm and uncluttered, no people facing the camera, no text, no logos.

Subjects that suit the style: a kitchen garden in early summer with a greenhouse behind it; heritage vegetables standing against a pale plaster wall; berries, rosehips and leaves laid flat on blue linen; one plated course on a speckled stoneware plate, from above; jars of ferments on wooden shelves by a window; a long table set for dinner at dusk; a basket of wild mushrooms on moss. For products, use one paper sweep and one light for the whole set. Generate at the source size, crop to the slot, and check the set side by side: same light, same grade.

## Without an image tool

Keep the template's stand-ins, or make new ones the same way: an SVG scene with a few soft shapes, one subject and the palette above, rendered to WebP and referenced with `<img>` like photographs so they can be swapped later. List every placeholder, slot by slot, in your reply.

Never hotlink stock photos, and never use photographs, logos or artwork from a real restaurant, photographer or brand unless the user supplies them with permission.

## Wordmark and favicon

- The wordmark is live text: the brand name in Jost at weight 300, lowercase (`.brand` in the header and the menu, `.foot-mark` in the footer, all the same size). If the brand has a real logo, put its SVG inside `.brand` at about 34px high and keep it white over pictures (use `currentColor`).
- The favicon (`illustrations/mark.svg`) is a forest-green square with a thin light sprig. Keep it that simple: one line drawing, two colours.
