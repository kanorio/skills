# Pictures and images

Photographs carry this style. The page around them is almost empty on purpose, so every picture has to look as if one photographer made all of them on one quiet trip.

## The photographic language

- **Light:** natural only. First light, overcast noon, or the last half hour of the day; interiors by window light, with lamps only at dusk. Soft shadows, no flash.
- **Colour:** natural and warm: stone, limewash, cedar, lacquer, slate-blue water, moss. Shadows can go deep, but never crushed or blue. One grade across the whole set; never teal-and-orange, HDR or heavy vignettes.
- **Composition:** one subject and a lot of nothing: a horizon, a bed facing a window, a bowl on a tray, a path. Level horizons, eye-level or slightly low, no wide-angle distortion. Mix wide landscapes with close details and the occasional portrait-shaped frame; the photo strip and the gallery need all three shapes.
- **People:** rarely, small in the frame, seen from behind or at work (a cook, a gardener, someone at the bath). Never posed at the camera.
- **Never:** text, logos or watermarks in pictures; drone shots of crowded pools; champagne toasts; stock smiles; rounded corners, frames or shadows added in CSS.

## Slots and ratios

| Role | Ratio | Source size | Where | Notes |
|---|---|---|---|---|
| Home hero | about 1.85:1 on desktop (`min(84vh, 54vw)` tall), 16:9 on phones | 2400 x 1350 | `.hero .ph` | Full width, nothing on it. Keep the subject in the middle third. A muted, text-free video can replace it (see motion.md). |
| Photo strip | 13:8, 3:4 and 1:1 mixed | 1500 x 1000 and 1000 x 1250 | `.strip .land`, `.port`, `.sq` | Five to eight frames; alternate the shapes. |
| Wide picture | 2:1 (21:9 on home, 21:8 with `.cinema`) | 2400 x 1200 | `.wide .ph` | The first picture of every inner page. |
| Two pictures and text | 15:16 each | 1200 x 1280 | `.mod > .ph` | One wider view and one detail. |
| Picture over two thirds | 16:10 | 2000 x 1250 | `.split > .ph` | |
| Duo and trio cards | free height (duo), 4:5 (trio) | 1500 x 1000, 1200 x 1500 | `.duo`, `.trio-cards` | |
| Pavilion card | 8:9 | 1200 x 1350 | `.cards3 .slides` | Two or three pictures per card: the room first. |
| Room slider | 2:1 | 2400 x 1200 | `.gallery-main` | Four to nine pictures, each with a caption in `data-cap`. |
| Rail card | 3:2, or 1:1 in `.rail-split` | 1500 x 1000 | `.rail .ph` | |
| Journal | 1:1 | 1400 x 1400 | `.posts2 .ph` | |
| Gallery | per picture (`--r`): 3:4, 4:3, 1:1, 3:2, 2:3, 4:5 | the same files | `.masonry .ph` | Mix the shapes so the columns stagger. |
| Article | 2:1 wide, 12:11 pairs, 16:9 full | 2400 x 1200 | `.art-*` | |
| Menu feature | 1:1 | 1000 x 1000 | `.feature .ph` | |
| Open Graph | 1200 x 630 | 1200 x 630 | `og:image` | Limewash, the wordmark and one line. Export as PNG for production. |

Every `<img>` has `alt`, `width` and `height`. Alt text says what is in the picture ("A long stone bath under a high window, steam rising into the light"), not what it means. Card pictures inside a link that already names the place use `alt=""`. Do not add `decoding="async"` or `loading="lazy"` in a single-file delivery (the pictures are embedded anyway, and full-page captures skip them); on a deployed site, lazy-load pictures below the first screen. Export WebP or AVIF under 300 KB each.

## The sample pictures

`assets/images/*.webp` are rendered stand-ins in this photographic language (a misty headland, two rooms facing sea and forest, a stone bath, a long pool, a cove, a boat in mist, a table at dusk, a house at dusk, cedars in fog, stone steps, a tea bowl, a limewash wall). They are original and free to use, but they are placeholders: replace them with the user's photographs before launch and list every remaining placeholder in your reply.

## Generating pictures

When an image tool is available, keep one base prompt and change only the subject:

> Quiet editorial travel photograph, [subject], soft natural window or daylight, warm natural colours of stone, wood and water, deep soft shadows, generous empty space, level horizon, shot on a 50mm lens, no people facing the camera, no text, no logos.

Subjects that suit the style: a low bed facing a wall of glass and a pale sea; cedar trunks in fog; a stone bath with steam under a high window; a long pool running to the horizon; a wooden tray with a tea bowl; stone steps through long grass; a limewashed wall with the shadow of a branch; a single boat on still water; a long table at dusk with one lamp; a cook's hands over a bowl; a sitting room facing a garden. Make some portrait-shaped for the strip and the gallery. Generate at the source size, crop to the slot, and check the set side by side: same light, same grade.

## Without an image tool

Keep the template's stand-ins, or make new ones in the same way: a few soft shapes, a gradient sky or wall, one subject, muted warm colours, and lots of empty space, saved as files in `images/` and referenced with `<img>` like photographs so they can be swapped later. List every placeholder, slot by slot, in your reply.

Never hotlink stock photos, and never use photographs, logos or artwork from a real hotel, photographer or brand unless the user supplies them with permission.

## Wordmark and favicon

- The wordmark is live text: the brand name in Mulish 300, uppercase, letter-spacing 0.32em (`.brand`). If the brand has a real logo, put its SVG inside `.brand` at the same height (about 24px) and keep the space around it. The property name in the second header row and the footer stays live text in tracked serif capitals.
- The favicon (`illustrations/mark.svg`) is a limewash square with two or three thin charcoal lines (the sample draws a horizon and a rising sun). Keep it that simple.
