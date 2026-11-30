# Pictures and images

The stripes and the type carry the color; pictures carry the content. Every picture is a square-cornered rectangle that fills its stripe, or two stripes, edge to edge. The home hero is the one dark, full-bleed photograph, with the outlined wordmark drawn over it.

## The photographic language

One photographer, one way of looking:

- **Objects and installations:** one object or one room per frame, shot straight on at eye level, soft even light, a plain seamless ground (pale warm gray, stone, pale blue or one deep color), and generous empty space around the subject. Like a good catalogue.
- **Events and people:** candid, natural window light, people seen from the side or from behind, hands at work, no posed smiles, no flash.
- **Buildings:** level horizon, frontal or a clean three-quarter view, an overcast or early-morning sky, no wide-angle distortion.
- **Color:** natural and slightly warm. Never tint or filter pictures to match the stripes; the contrast between a quiet picture and a loud stripe is the point.
- **Never:** text or logos inside pictures, collages, drop shadows, rounded corners, frames, duotones, or stock photos of people pointing at screens.

## Slots and ratios

| Role | Ratio | Source size | Where | Notes |
|---|---|---|---|---|
| Home hero | 16:10, cropped to the screen | 2400 x 1500 | `.hero-img` | A dark interior or the building at dusk; calm on the left for the headline. A shade sits over it. |
| Exhibition card | 12:7 (home), 8:5 (listing), 16:9 (wide card) | 1600 x 1000 | `.xcard .media` | Keep the bottom-left corner calm: date plates sit there, and a tag sits top left. |
| Event row and agenda thumbnail | 16:10 and 3:2 | 1200 x 750 | `.erow .media`, `.srow .thumb` | Middle stripe; the agenda shows them at 150px. |
| Detail header | about 16:7, cropped | 2400 x 1050 | `.dhero > img` | Full width under the header row; keep the lower left calm for the title plates. |
| Detail strip and related events | 16:10 and 4:3 | 1200 x 750 | `.strip`, `.minis` | Installation views and event pictures, with a caption under each. |
| Column tops | 8:5 | 1200 x 750 | `.cols3` | One picture per stripe across the top of visit, tickets and about. |
| Perks | 4:5 | 900 x 1125 | `.perk` | People using the place; the lower third is darkened for the title plate. |
| Collection scatter | 1:1 | 400 x 400 | `.scatter` | Single objects on plain grounds, shown small. |
| Wide picture | 12:5 | 2400 x 1000 | `.wide-pic`, menu | The building, a gallery, or a crowd from far away. |
| People | 1:1 | 600 x 600 | people rows | Use initials in an outlined circle unless the user supplies real photos. |
| Open Graph | 1200 x 630 | 1200 x 630 | `og:image` | The three stripes, the outlined wordmark and one line of type. Export as PNG for production. |

Every `<img>` has `alt`, `width`, `height` and `decoding="async"` (decorative ones, like the hero photograph behind the headline, get `alt=""`). The template does not lazy-load, so full-page captures stay complete; on a deployed site, add `loading="lazy"` below the first screen. Alt text says what is in the picture, like a label ("A wooden rocking chair on a pale floor"), not what it means.

## Generating pictures

When an image tool is available, keep one prompt pattern per role so the set looks like one shoot:

- Object: "Museum catalogue photograph of [object], centered on a plain [pale warm gray] seamless backdrop, soft even studio light, straight-on at eye level, generous empty space around the object, natural colors, no text, no people, no logos."
- Installation: "Photograph of a quiet museum gallery showing [works], frontal view, soft daylight, white walls, polished concrete floor, no visitors, no text or signage."
- Event: "Candid photograph of [activity] in a bright museum workshop room, natural window light, people seen from the side or behind, faces out of focus, no text, no logos."
- Building: "Architectural photograph of [building] on a waterfront, level horizon, overcast sky, frontal view, no people, no text."

Generate at the source size, crop to the slot ratio, export WebP or AVIF under 300 KB each.

## Without an image tool

The template's pictures are flat SVG drawings in the same language: one object or scene on a plain ground, three to five flat colors, no gradients, no text. Make new ones the same way (simple shapes, a floor line, a soft shadow ellipse), save them as files in `images/`, and reference them with `<img>` like photos so they can be swapped later. Tell the user which pictures are placeholders.

Never hot-link stock photos, and never use pictures, logos or artwork from a real museum, artist or brand unless the user supplies them with permission.

## Brand mark and favicon

- The wordmark is one SVG `<symbol>` with one `<path>` per letter (outer contour and counters together, `fill-rule="evenodd"`). The same paths render filled in the header and as a hairline outline in the hero.
- Draw it on a grid: letters about 300 units wide and 420 tall, 40 units apart, strokes about 86 units thick, counters generous so the outline reads at hero size.
- The favicon is the three stripes in a rounded square with the first letter outlined in white.
- The hero photograph in the template is a flat SVG drawing of a dark concrete atrium (`images/atrium.svg`); replace it with a real photograph of the place.
