# Pictures and images

Photographs carry this style: dusty daylight on wide open ground, low sun, and art lit up after dark. Every picture should look as if one photographer covered the same week from first build to last night.

## The photographic language

- **Time:** any hour of the week. Dusty, bright daylight and haze for builds, crowds and wide views; golden hour and blue hour for art; long exposures at night so lights draw trails and the sky fills with stars.
- **Place:** a wide, empty, flat ground (dry lakebed, salt flat, desert floor, open field, beach or car park at night) with a low horizon, a faint ridge or skyline and a lot of sky.
- **Light:** by day, a pale, dusty sky and warm sand; at night the art is the light source, warm amber, ember orange and soft pink against a cold blue-violet sky. Glow and haze are welcome at any hour.
- **People:** small silhouettes for scale, seen from behind or in profile, often rim-lit by the art. Never posed at the camera, never close-up faces unless the user supplies photos of their own people with permission.
- **Grade:** deep blacks, gentle grain, no HDR, no teal-and-orange crush, no added vignettes or borders in CSS.
- **Never:** text, logos or watermarks inside photos; stock smiles; studio or city backdrops; photographs of real artworks, artists or events the user did not supply.

## Slots and ratios

| Role | Ratio | Source size | Where | Notes |
|---|---|---|---|---|
| Home hero | 16:9 on desktop, short on phones | 2000 x 1125 | `.hero > img` | No words go on it. Keep the subject in the upper two thirds: the peach band covers the bottom edge. |
| Band photo | any, cropped tall | 1600 x 1000 | `.band-photo` | Shown with a torn right edge, rising into the hero; hidden below 760px. A long path or field of lights works best. |
| Photo strip | wide, shown about 320px tall | 1600 x 1000 | `.banner > img` | Keep the left third calm for the white H1. |
| Pass card | 16:10, shown in grey | 1600 x 1000 | `.pass .ph` | The template turns it grey with a filter. |
| Intro card | any | 1600 x 1000 | `.intro img` | The black card at the top of the FAQ. |
| Black card | 16:10 | 1600 x 1000 | `.dcard img` | The card title sits below the photo, not on it. |
| Card | 4:3 | 1600 x 1000 | `.card .ph` | Subject centered; the crop takes the sides. |
| Feature, slider | 1:1 and 16:7 | 1600 x 1000 | `.feature .ph`, `.slide` | The slider caption covers the bottom third; keep the subject above it. |
| Work page | wide | 1600 x 1000 | `.work-hero` | The same file as the work's card. |
| Article | wide, then 16:10 | 1600 x 1000 | `.article-photo`, `.prose figure` | |
| Open Graph | 1200 x 630 | 1200 x 630 | `og:image` | Night sky, one peach torn band, the brand mark and name. Export as PNG for production. |

Every `<img>` has `alt`, `width` and `height`. Alt text says what is in the picture ("Fire bowls burning in a spiral, sparks rising"), not what it means; card pictures inside a link that already names the work use `alt=""`. Do not add `loading="lazy"` in a single-file delivery (the pictures are embedded anyway, and full-page captures skip lazy images); on a deployed site, lazy-load pictures below the first screen. Export WebP or AVIF under 300 KB each.

## The sample pictures

`assets/images/*.webp` are rendered stand-ins in this language, original and free to use: a lattice tower lit from inside (`tower`), a field of lanterns (`lanterns`), a tunnel of neon rings (`rings`), fire bowls in a spiral (`fire`), a glowing dome (`dome`), bicycle light trails around a lamp (`trails`), a crew raising a frame at dawn (`dawn`), a fire spinner over a seated crowd (`spin`) and a steel flower at dusk (`flower`). They are placeholders: replace them with the user's photographs before launch and list every remaining placeholder in your reply.

## Generating pictures

When an image tool is available, keep one base prompt and change only the subject:

> Long-exposure night photograph on a wide empty desert lakebed, [subject], warm amber and ember light against a deep blue-violet starry sky, low horizon with a faint mountain ridge, small silhouetted people for scale, soft glow and light haze, deep blacks, fine grain, no text, no logos, no recognizable faces.

Subjects that suit the style: a lattice tower glowing from inside; thousands of small lanterns on stems; a row of neon arches; fire bowls in a spiral; a dome lit from within; bicycles drawing light trails; a fire spinner and a ring of people; a crew raising a timber frame under work lights before sunrise; a giant flower sculpture at dusk; a lit art car crossing the flats; a lantern procession. Generate at the source size, crop to the slot, and check the set side by side: same sky, same warmth, same grain.

## Without an image tool

Keep the template's stand-ins (they are all night scenes; daylight scenes fit just as well), or render new ones the same way: a gradient sky, a dark ridge, a flat ground, one subject drawn with soft light and a blur, small silhouettes, saved as files in `images/` and referenced with `<img>` like photographs so they can be swapped later. List every placeholder, slot by slot, in your reply.

Never hotlink stock photos, and never use photographs, logos or artwork from a real festival, artist or organization unless the user supplies them with permission.

## Brand mark and favicon

- The mark (`#mark` in the sprite) is a ring with a small peach flame and a short base line, drawn in `currentColor` so it works on the black header and in the footer. Replace it with the user's logo at the same 40px height, keeping the name in Bitter 700 and the small uppercase line beside it.
- Line ornaments (`#o-build`, `#o-gift`, `#o-trace`, `#o-care`) and the footer's lantern are single-color strokes in `currentColor`. Draw new ones for the user's own principles in the same weight; never copy another organization's symbols.
- The favicon (`illustrations/mark.svg`) is the same mark on a dark rounded square.
