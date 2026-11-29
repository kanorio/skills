# Images

The artwork is the whole palette of this style. One picture per title (a series, a course, a film, a talk) is reused everywhere that title appears: wall, poster, curved screen, dialog, episode and extra thumbnails, player, journal. It must work cropped tall (2:3 posters), wide (16:9 and wider) and tiny (a thumbnail zoomed in).

## One visual language

Pick one and keep it for every title:

- **Key art (the template).** Flat cinematic scenes: one dominant hue per title, a gradient sky or wall, one light source (a sun, a moon, a kiln mouth, a spotlight), one subject in silhouette at the center, layered shapes for depth. No text in the picture; the title treatment goes on top in HTML.
- **Film stills.** Real frames from the user's own films or classes: one color grade for the catalog, faces or hands in the central third, no burnt-in subtitles or logos.
- **Studio photographs** for courses and the journal: the maker at work, shot from the same height and distance for every course, with a dark or deeply colored background.

## Composition rules

- Keep the subject inside the central 35% of the width and between 30% and 70% of the height: posters crop to the middle third, the curved screen crops top and bottom, thumbnails zoom 1.7x into different spots (`--o` on `.thumb`).
- Leave the bottom fifth calm: the title treatment and the red badge sit there over a dark gradient.
- Mostly mid to dark tones. One or two light pictures in a row are welcome, but put white title text on them only over the gradient.
- If the user's artwork already has its title lettered in, remove the `.tt` span from that title's cards and keep the name in `.cap`.

## Slots and ratios

| Slot | Ratio | Where | Notes |
|---|---|---|---|
| Key art | 16:9 source, at least 1600x900 for photos | `images/<title-id>.(svg|webp)` | one file per title; the catalog card's `img` is the source every copy reads |
| Wall tile | cropped to 2:3 | `.wall img` | decorative copies, `alt=""`; repeats are fine |
| Poster | cropped to 2:3 | `.card .art img`, `.rank-item .art img` | rows, grid, More like this, numbered row |
| Curved screen and dialog | 16:9, cropped | `.screen-art`, `#m-img` | the title's own art |
| Episode and extra thumbnails | 16:9, zoomed | `.thumb img` | per-episode stills replace the zoom when the user has them |
| Journal pictures | 16:9, square-cornered; 1:1 in side lists | `.j-hero img`, `.jcard img`, `.side img`, `.a-hero` | the lead story's picture under the masthead |
| About tiles | 16:9, 20px corners | `.tiles img` | |
| 404 | full bleed | `.lost > img` | |
| Mark and social image | monogram / 1200x630 | `illustrations/mark.svg`, `illustrations/og.svg` | |

Every `img` has `width` and `height`. Decorative copies next to the title's own text have `alt=""`; pictures that carry meaning on their own (journal stories, the article hero) get a short description.

## Prompts for an image tool

Write one prompt per title from this base and change only the subject, hue and light:

> Flat vector key art, cinematic, 16:9. A [subject] in silhouette at the center, [light source] behind it, a [hue] gradient sky fading to near-black at the top, layered shapes for distance, gentle grain, no text, no logos, no people's faces in detail, lots of calm space in the bottom fifth.

For photographs: "Documentary still, 16:9, [maker] at work on [craft] in their own studio, single window light from the left, deep [hue] background, shot at bench height, natural color grade, no text."

## Without an image tool

Draw the key art as SVG files like the template's: a 320x180 `viewBox`, one `linearGradient` for the sky, one `radialGradient` for the light, three to six flat shapes for land, water or walls, and one silhouette for the subject. Keep each file under 3 KB. Do not hotlink stock libraries, studio sites or posters of real films; do not use logos or posters of real titles, studios or services.
