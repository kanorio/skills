# Pictures and images

Photographs carry this style, and they are always stage photographs at night: what the crowd sees from the floor. Every picture should look as if one photographer shot the whole festival.

## The photographic language

- **Subject:** performers on stage seen from the crowd, the crowd itself with hands up, the stage rig and its beams, the site at dusk. One clear subject per frame.
- **Light:** the stage is the only light source. Beams fan down from a truss at the top of the frame through light haze. Each picture has one dominant color (warm orange, red, blue, violet, cyan or green) with orange or white as the second light at most.
- **Composition:** a low point of view, the crowd as dark silhouettes along the bottom third, performers as rim-lit silhouettes against the light, so headlines and captions can sit over the lower part.
- **Grade:** deep blacks, saturated stage colors, a little grain, no HDR, no added vignettes or borders in CSS (the frames are the layout's job).
- **Never:** text, logos or watermarks inside photos; recognizable faces of real people; real artists, bands or festivals unless the user supplies the photographs with permission; daytime stock crowds.

## Slots and ratios

| Role | Ratio | Source size | Where | Notes |
|---|---|---|---|---|
| Hero background | 16:9, shown as a wide band | 1600 x 900 | `.hero-bg` | Faded into the page by a mask; keep the brightest part in the top half. |
| Inner-page banner | wide, about 8:3 | 1600 x 600 | `.banner`, `.banner.b2` (CSS background) | A crowd from behind with open hands raised into warm light, filling the frame; the scrim darkens it so the tag stands out. Two or three different crowds across the views. |
| Date band strip | 5:4 | 800 x 800 | `.db-photos img` | Six different colors in a row. |
| Poster card | 1:1 | 800 x 800 | `.pc img` | Subject in the top two thirds; the caption covers the bottom third. |
| Artist page | 1:1 | 800 x 800 | `.framed img` | The same file as the act's card. |
| News card | 16:10 | 800 x 800 or 1600 x 900 | `.nc img` | Cropped by `object-fit`. |
| Film still | 16:9 | 1600 x 900 | `.film img` | The play block sits in the center: keep it clear. |
| Media background | any | 800 x 800 | `.media-bg` | Shown at 28 percent over black; a crowd works best. |
| Gallery | 1:1 and 3:2 | 800 x 800 | `.gallery img`, `.thumbs img` | Full frame in the lightbox. |
| Open Graph | 1200 x 630 | 1200 x 630 | `og:image` | The poster: concrete grey in a frame on black, the mark, the date in orange. Export as PNG for production. |

Every `<img>` has `alt`, `width` and `height`. Alt text says what is in the picture ("A guitarist backlit in orange"); pictures inside a link or button that already names the act use `alt=""` with the name on the control. Do not add `loading="lazy"` in a single-file delivery (the pictures are embedded anyway, and full-page captures skip lazy images); on a deployed site, lazy-load pictures below the first screen. Export WebP or AVIF under 300 KB each. List every path once in `IMAGES` and refer to pictures by key in `data-img` and `PHOTOS`, so `scripts/inline.mjs` can embed each file.

## The sample pictures

`assets/images/*.webp` are rendered stand-ins in this language, original and free to use: the main stage with an LED wall and fireworks (`main-stage`), cranes over the harbour at dusk (`harbour`), a singer under blue beams (`blue-beams`), two singers in red (`red-wash`), hands up in orange (`hands`), a backlit guitarist (`guitar`), a drum riser in violet (`drums`), green lasers (`lasers`), keys and guitar in purple (`keys`), flags above the crowd (`flags`), one white spotlight (`spotlight`), a duo in amber (`amber-duo`), a singer in cyan (`cyan-singer`), a full tent (`tent`), and two wide crowds with raised hands for the banners (`crowd` in amber, `crowd-red`). They are placeholders: replace them with the user's photographs before launch and list every remaining placeholder in your reply.

## Generating pictures

When an image tool is available, keep one base prompt and change only the subject:

> Concert photograph from the crowd at night, [subject], stage beams fanning down from a lighting truss through light haze, one dominant [color] light with warm orange as the second, crowd in dark silhouette across the bottom third, deep blacks, saturated color, fine grain, no text, no logos, no recognizable faces.

Subjects that suit the style: a singer at a microphone stand; a guitarist leaning back; a drum riser lit from above; a crowd with hands up; confetti over the front rows; a DJ booth under lasers; flags above the crowd at dusk; the main stage from the back of the field; cranes or a skyline behind an outdoor stage. Generate at the source size, crop to the slot, and check the set side by side: one dominant color each, the same haze and grain.

## Without an image tool

Keep the template's stand-ins, or render new ones the same way: a dark gradient, a truss of glowing lamps along the top, beams drawn as soft additive triangles, silhouettes of performers and a crowd, grain, saved as files in `images/` and referenced with `<img>` like photographs so they can be swapped later. List every placeholder, slot by slot, in your reply.

Never hotlink stock photos, and never use photographs, posters, logos or artwork from a real festival, venue or artist unless the user supplies them with permission.

## Brand mark and favicon

- The mark (`#mark` in the sprite) is three slanted bars rising from left to right, drawn in `currentColor`: orange in the header and footer, deep orange with a hard offset shadow on the poster, white at low opacity in the date block. Replace it with the user's logo at the same size, keeping the two-line wordmark in Big Shoulders Display 900 beside it.
- The favicon (`illustrations/mark.svg`) is the same mark on a black square.
