# Pictures and images

Two kinds of picture carry this style: **live photographs** (crowds, stages, light, taken from inside the audience) and **artist portraits** (one person or a band against a plain coloured backdrop). Posters are not pictures: they are drawn by the script as dot grids, or they are the user's own artwork.

## The photographic language

**Live photographs**
- **Point of view:** from inside the crowd or just behind it, at head height. Hands, phones and silhouettes fill the lower third; the stage, the sky or the light fills the rest.
- **Light:** stage light from behind the subject, haze, flares, dusk over water, plain afternoon sun. Strong backlight is welcome; flash is not.
- **Colour:** natural, slightly warm, with the colour of the lights left as it is (magenta, teal, amber). No heavy filters, no black and white for the carousel.
- **One subject per frame:** a crowd-surfer, a flag held up, a wall of light, a canopy stage with flags.

**Artist portraits**
- One person or a group, from the chest up, filling the frame, against a plain backdrop (a painted wall, a curtain, foliage at night, a gradient).
- Direct, uncomplicated light: one gel colour or daylight. The same crop for every card in a grid.
- Use the photographs the artists' teams supply, with credit where the user asks for it.

## Slots and ratios

| Role | Ratio | Source size | Where | Notes |
|---|---|---|---|---|
| Carousel slides | cropped to the hero (about 16:8 on desktop, tall on phones) | 2400 × 1350 | `.slide img` | Keep the subject in the right half on desktop; set `--x` on the image to steer the crop on phones. |
| Festival posters | 16:8.4 | none | `.poster` | Drawn from `data-dots`; replace with `<img>` inside `.poster` if the user has real artwork. |
| News cards | 4:3 | 1200 × 900 | `.ncard figure` | Any live photograph or portrait. |
| Tour cards and the artist page | 16:7 on cards (feature card: tall), full-bleed on the artist page | 1200 × 1500 portrait | `.tour figure`, `.show-hero` | Portraits; `object-position: 50% 30%` keeps heads in frame. The artist page reuses the card's picture. |
| Schedule thumbnails | 6:5 | none | `.thumb` | Small dot grids drawn from the name; swap in a 96 × 80 crop of the artist photo when there is one. |
| Radio covers | 7:5 | none | `.cover` | A gradient from `--h` with the show name in big mono capitals; a real cover image can go in as a background. |
| Commitment and about | 1:1 to 16:9 | 1800 × 1000 | `.split img` | A daylight scene. |
| Open Graph | 1200 × 630 | 1200 × 630 | `og:image` | The dot poster of the main festival. Export as PNG for production. |

Every `<img>` has `alt`, `width` and `height`. Alt text says what is in the picture ("A crowd facing a lit stage on the seafront at sunset"). Do not add `loading="lazy"` in a single-file delivery (full-page captures skip lazy pictures); on a deployed site, lazy-load pictures below the first screen. Export WebP or AVIF under 300 KB each.

## The sample pictures

`assets/images/*.webp` are rendered stand-ins in this language, original and free to use: four live scenes (`hero-crowd`, `hero-dusk`, `hero-beams`, `hero-day`) and six silhouette portraits on coloured backdrops (`artist-curtain`, `artist-chalk`, `artist-quartet`, `artist-duo`, `artist-fern`, `artist-ember`). They are placeholders: replace them with the user's photographs before launch and list every remaining placeholder in your reply.

## Generating pictures

When an image tool is available, keep one base prompt per kind and change only the subject:

> Live photograph: concert photography from inside the audience at an outdoor music festival, [subject], backlit by stage lights through light haze, raised hands and phone screens in the foreground, natural warm colour, 35mm, no text, no logos, no recognisable faces.

> Portrait: editorial portrait of [a solo musician / a four-piece band], chest up, against a plain [colour] backdrop, one soft coloured light, direct and calm, 50mm, no text, no logos.

Generate portraits only for fictional acts in a sample; for a real lineup use the artists' own press photographs.

## Without an image tool

Keep the stand-ins, or make new ones the same way: silhouettes of a crowd, a stage and its light on a canvas, saved as files in `images/` and referenced with `<img>` so they can be swapped later. List every placeholder, slot by slot, in your reply.

Never hotlink stock photos, and never use photographs, posters or logos of real festivals, venues, artists or sponsors unless the user supplies them with permission. Do not put sponsor logos in the header or on the posters.

## Wordmark, posters and favicon

- The wordmark is live text: the brand name in Chivo Mono 800, uppercase, stacked on two lines (`.mark`). If the brand has a real logo, put its SVG inside `.mark` at about 40px tall.
- Posters are generated from the text in `data-dots` (same text, same poster) on the `--ground` colour; change the ground per festival or edition. Keep the poster words lowercase: the series in 800, the place in 400.
- The favicon (`illustrations/mark.svg`) is a 4 × 4 dot grid with four lit dots on near-black; replace it with the user's own mark when they have one.
