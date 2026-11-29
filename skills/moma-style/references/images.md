# Pictures and images

Pictures carry almost all the color in this style. The page is black, white and gray, so every photograph has to be bright, clear and documentary: people looking at art, art on white walls, objects on plain grounds.

## The photographic language

- **Light:** even and bright, like a well-lit gallery or an overcast day. No dramatic spotlights, no colored gels, no heavy shadows except under objects.
- **Color:** true to life and saturated where the art is saturated. White walls stay white, gray floors stay neutral. One grade across the set; no filters, no teal-and-orange.
- **Composition:** straight-on, eye level, level horizons. Art is shown whole and square to the camera. Visitors are seen from behind or in profile, looking at the work, sometimes soft in the foreground. Leave the subject in the middle so the hero survives both crops (2.5:1 and 4:3).
- **Subjects:** visitors in front of a large work, a gallery room, a single object on a plinth, a wall of prints or posters, a workshop table, a screening room, the building entrance, the café, the store.
- **Never:** text over pictures, dark overlays, rounded corners, frames or shadows added in CSS, stock smiles at the camera, real artworks or real museums.
- **Pictures and color tiles sit side by side, never on top of each other.** The exhibition color is a flat block next to or under the picture; do not tint the picture to match.

## Slots and ratios

| Role | Ratio | Source size | Where | Notes |
|---|---|---|---|---|
| Home hero | about 2.5:1 on desktop, 4:3 on phones | 1920 x 760 or larger | `.hero img` | People and the main work in the middle third. Nothing on top. |
| Exhibition rail | any: 3:4, 1:1, 3:2, 2:1 | long side 1200 to 1600 | `.xcard img` | Keep each picture's own shape; set `--ar` on the card to width divided by height. |
| Exhibition row and detail | 3:2 in rows, natural on the detail | 1500 x 1000 | `.xrow img`, `.bleed img` | The detail picture runs full width and is capped at 78% of the screen height, so frame the subject in the middle. |
| Works | natural ratio of the artwork | long side 800 to 1000 | `.work img` | The whole artwork, nothing cropped, no wall around it. |
| Event cards and tiles | 3:2 and 4:3 | 800 x 600 | `.card img` | Activities, rooms, people from behind. |
| Pair cards | 3:2 | 1500 x 1000 | `.pair .card img` | The store, the café, a terrace. |
| Building | 3:2 | 1500 x 1000 | `.split img` in the visit panel | The entrance, frontal. |
| Second location | 3:2 | 1500 x 1000 | `.invert img` | The other building, frontal, in daylight so it reads on black. |
| Products | 1:1 | 800 x 800 | `.product img` | One object centered on a pale gray seamless ground with a soft shadow. |
| Open Graph | 1200 x 630 | 1200 x 630 | `og:image` | White, the wordmark, one line, the blue ticket block. Export as PNG for production. |

Every `<img>` has `alt`, `width` and `height`. Alt text says what is in the picture ("Four visitors stand in front of a large orange, yellow and blue painting"). Pictures inside a link whose text already names the exhibition use `alt=""`. Do not add `loading="lazy"` in a single-file delivery (the pictures are embedded anyway, and full-page captures skip them); on a deployed site, lazy-load pictures below the first screen. Export WebP or AVIF under 300 KB each.

## The sample pictures

`assets/images/*.webp` are rendered stand-ins in this language: flat scenes of a white gallery with visitors, installations, prints, sculptures, posters, a workshop, a screening room, a garden, the building, the café, the store, invented artworks and products. They are original and free to use, but they are placeholders: replace them with the user's photographs before launch and list every remaining placeholder in your reply. Never present an invented artwork as a real one.

## Generating pictures

When an image tool is available, keep one prompt pattern per role so the set looks like one shoot:

- Gallery: "Documentary photograph inside a modern art museum, white walls, pale gray concrete floor, bright even light, [two or three visitors seen from behind] looking at [a large abstract painting in orange, yellow and blue], eye level, straight-on, natural colors, no text, no logos."
- Object: "Museum catalogue photograph of [object], centered on a pale gray seamless backdrop, soft even studio light, straight-on, a soft shadow below, no text, no people."
- Activity: "Candid photograph of [a family printmaking workshop] in a bright museum studio, people from the side or behind, faces not the subject, natural light, no text."
- Building: "Architectural photograph of [a museum entrance with a wide canopy] at dusk, warm light inside, level horizon, frontal view, no text."

Generate at the source size, crop to the slot ratio, and check the set side by side: same light, same white walls.

## Without an image tool

Draw stand-ins the same way as the samples: simple shapes, a wall and a floor line, flat saturated artworks, soft blurred figures, a shadow under objects. Save them as files in `images/` and reference them with `<img>` like photos so they can be swapped later. If you have no way to make raster files, a gray box with the correct ratio and a short caption of the photo to take is better than a stock photo. Tell the user which pictures are placeholders.

Never hot-link stock photos, and never use pictures of real artworks, logos or buildings unless the user supplies them with permission.

## Wordmark and favicon

- The wordmark is the brand name set in the display font at 850 weight with tight letter-spacing, as live text. If the brand has a real logo, use it as an SVG at the same height and keep the row layout.
- The favicon (`illustrations/mark.svg`) is the first letter in white on a black square, drawn as a path.
