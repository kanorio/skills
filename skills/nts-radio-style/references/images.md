# Images

The interface has no colour, so every colour on the site comes from the pictures, and they should be loud: saturated, grainy, full-bleed, never softened. One picture language per site. For a real station that is usually the hosts' own photographs (in their studio, at the decks, in their city) or their cover art; the sample uses original abstract cover artworks with a fine grain so that no real person or record appears.

## Picture language

- **Cover artwork (sample):** bold flat shapes (waves, rings, contour lines, halftone dots, stripes, checkered floors) in two or three strong colours, edge to edge, with a fine monochrome grain over the top. No text inside the picture.
- **Host photographs (real brief):** natural light or a single flash, colour, close to mid shot, the host doing something (holding a record, at the desk, outside the studio). Keep the grade consistent: rich colour, slight grain, no heavy filters.
- **Product shots:** front view, centred, on a flat light grey ground (`oklch(93% 0 0)`), even light, same scale within a category.

## Slots and ratios

| Slot | Ratio | Notes |
|---|---|---|
| Home carousel | 16:9 (1:1 on phones) | The caption box covers the lower left; keep the subject right of centre |
| Rail tiles, cards, residents, results | 16:9 | Cropped from the same picture as the show or episode |
| Show and episode heads | about 2.6:1 on desktop, 4:3 on phones | Full width; the solid box covers the lower left |
| Rotation page | fills a tall left column | Big play button in the middle |
| Members wall | 1:1 tiles | Any mix of show pictures, darkened and desaturated |
| Funding tiles | width follows the share, 250px tall | Abstract pictures; the label sits top left and the figure bottom left, so keep those corners calm |
| About blocks | about 2:1 | The solid box covers a corner |
| Products | 1:1 | Light grey ground |

Every `<img>` carries `width`, `height` and an `alt` that says what is in it; decorative copies (rail, wall, thumbnails next to a title) use `alt=""`.

## Prompts for an image tool

- Cover art: "Abstract square-edged cover artwork, bold flat shapes of [waves / rings / dots / stripes], two strong colours [colour] and [colour] on [dark colour], fine film grain, no text, no people, 16:9."
- Host photograph: "Colour photograph of a radio host in a small studio holding a vinyl record, natural window light, slight grain, documentary style, mid shot, 16:9." Only for fictional sample content; a real site uses real photographs of the real hosts.
- Product: "Flat front view of a black T-shirt with a small white print, centred on a plain light grey background, soft even light, square."

## Without an image tool

Keep the template's artworks or draw new ones as small SVG files in the same way (two or three colours, simple repeated shapes, a grain filter), give each show its own, and reuse it for that show's cards. Never hotlink stock photos or use pictures of real artists or records.
