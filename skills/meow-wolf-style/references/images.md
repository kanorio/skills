# Pictures and images

Photographs carry this style, and they are always of light in the dark: rooms, tunnels and gardens that glow from inside, shot as if one photographer covered every place on the same night.

## The photographic language

- **Place:** an interior you can walk into: a corridor, a cave, a hall, a garden, a mirrored room. The art is the room, not a picture on a wall.
- **Light:** the art is the only light source. Saturated magenta, cyan, violet, gold and lime, glowing and reflected in a dark floor. Shadows go to deep blue-black, never grey.
- **Composition:** a strong center or vanishing point (rings, arches, aisles), the subject in the middle third so world cards and phone crops both work, and the top of the frame calm enough for a headline.
- **People:** small silhouettes for scale, seen from behind or in profile, walking into the light. Never posed at the camera, never close-up faces unless the user supplies photos of their own visitors with permission.
- **Grade:** rich blacks, saturated color, soft bloom around lights, very light grain. No HDR halos, no added vignettes or borders in CSS, no black-and-white.
- **Never:** text, logos or signage inside photos; daylight exteriors as decoration; stock smiles; photographs of real artworks, venues or artists the user did not supply.

## Slots and ratios

| Role | Ratio | Source size | Where | Notes |
|---|---|---|---|---|
| Home hero | 16:10, cropped tall on phones | 1280 x 800 | `.hero-img` | A central subject or vanishing point; the radial scrim darkens the middle for the headline. |
| World card | 4:3 crop of a 16:10 file | 1280 x 800 | `.wcard img` | The bottom quarter fades into the tone, so keep the subject in the upper two thirds. |
| World head and banners | wide | 1280 x 800 | `.whero > img` | The left half sits behind the glass panel; put the subject right of center. |
| Way card | 2:1 | 1280 x 800 | `.way .ph` | Subject centered; the crop takes top and bottom. |
| Experience tile | about 6:5 | 1280 x 800 | `.tile img` | The label covers the bottom 70px. |
| Event thumbnail | 16:10, square corners | 1280 x 800 | `.erow img` | Small: one clear shape or color reads best. |
| Splash photo | 1:1 | 1280 x 800 | `.splash img` | Clipped by the paint-splash path; radial or symmetric subjects (a dome, a doorway) fill it best. |
| Photo page head | wide | 1280 x 800 | `.phead.photo > img` | A centered white title sits on it under a scrim; keep the middle calm. |
| Ticket card | 16:9 | 1280 x 800 | `.tcard img` | Subject centered; the label strip sits right under it. |
| Mosaic | 4:3 | 1280 x 800 | `.mosaic-grid img` | Eight different rooms; the waves cover the top and bottom edges. |
| Story card, featured story, article | 16:9 and 3:2, square corners | 1280 x 800 | `.pcard img`, `.feature > img`, `.art-img` | |
| Open Graph | 1200 x 630 | 1200 x 630 | `og:image` | The portal gradient, glowing rings, the mark and the name. Export as PNG for production. |

Every `<img>` has `alt`, `width` and `height`. Alt text says what is in the picture ("A tunnel of glowing neon rings in pink, blue and violet with two visitors walking toward the light"), not what it means; pictures inside a link that already names the place use `alt=""`, and so do the mosaic photos. Do not add `loading="lazy"` in a single-file delivery (the pictures are embedded anyway, and full-page captures skip lazy images); on a deployed site, lazy-load pictures below the first screen. Export WebP or AVIF under 300 KB each.

## The sample pictures

`assets/images/*.webp` are rendered stand-ins in this language, original and free to use: a tunnel of neon rings (`tunnel`), a garden of glowing light-stems (`grove`), a mirrored room of tiny lights (`mirror`), a cave of glass crystals (`crystal`), glowing jellyfish lanterns over a crowd (`jelly`), a stained-glass dome seen from below (`dome`), laser beams over raised hands (`laser`), a glowing arched doorway (`portal`) and giant glowing flowers (`blooms`). They are placeholders: replace them with the user's photographs before launch and list every remaining placeholder in your reply.

## Generating pictures

When an image tool is available, keep one base prompt and change only the subject:

> Photograph inside a dark immersive art installation, [subject], the art is the only light source, saturated magenta, cyan, violet and gold light with soft bloom, reflections on a dark glossy floor, one or two small silhouetted visitors seen from behind for scale, deep blue-black shadows, very light grain, no text, no logos, no recognizable faces.

Subjects that suit the style: a corridor of neon rings; a forest of glowing fiber-optic stems; a mirrored room of tiny colored lights; a cave of glowing crystals; giant jellyfish lanterns over a crowd; a kaleidoscope dome; a glowing doorway at the end of a dark hall; oversized glowing flowers; a staircase of colored light; a room of hanging lanterns; a laser show over a dance floor. Generate at the source size, crop to the slot, and check the set side by side: same blacks, same saturation, same bloom.

## Without an image tool

Keep the template's stand-ins, or render new ones the same way: a dark gradient room, one glowing subject drawn with additive light and a soft blur, a faint reflection on the floor, small silhouettes, saved as files in `images/` and referenced with `<img>` like photographs so they can be swapped later. List every placeholder, slot by slot, in your reply.

Never hotlink stock photos, and never use photographs, logos or artwork from a real venue, artist or organization unless the user supplies them with permission.

## Brand mark and favicon

- The mark (`#mark` in the sprite) is two interlocking rings in magenta and cyan with a small yellow dot, used at 38px beside the name in Poppins 700. Replace it with the user's logo at the same height; keep the name in 700 weight if the logo is only a symbol. The sub-navigation badges show the mark in a white circle; a real site can give each place its own badge.
- The favicon (`illustrations/mark.svg`) is the same mark on a near-black rounded square.

## Line drawings

Values, visit steps and help topics use original single-line drawings (`#l-*` symbols): a 64-unit grid, a 1.6px round stroke in the text color, no fill, one simple object each (a ticket with a clock, a door ajar, a key, an hourglass, a hand, a palette, three people). Draw new ones the same way; never trace a brand's own illustrations.
