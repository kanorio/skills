# Pictures and images

The type does the shouting, so pictures can be quiet: the work itself, photographed straight on, or a plain view of a room with the work in it. In rows they shrink to the height of a capital letter and sit inside the line like a word.

## The picture language

- **What is shown:** artworks and design objects photographed flat and frontal, installation views of white rooms with one or two visitors for scale, the building in daylight, the occasional portrait of an artist at work.
- **Light:** even daylight or gallery light; no dramatic spotlights, no tinted filters.
- **Colour:** whatever the work is. Rooms are white and pale gray, so the work brings the colour.
- **People:** small and real, looking at the work, never posing for the camera. Portraits are honest and close, in the studio or in front of the work.
- **Never:** text on top of pictures, colour overlays, rounded corners, shadows, frames added in CSS (the work page draws one 1px line around a pale work so its edge shows), mock-ups.

## Slots and ratios

Pictures keep their own shape; nothing is cropped into a fixed card except the slots below.

| Role | Ratio | Source size | Where | Notes |
|---|---|---|---|---|
| Row thumbnail | any, often 3:2, 4:5 or 1:1 | 600 px on the long side | `.row img` | Shown at 1.24 em tall on home (130px) and 1.06 em in lists (70px). The subject must read at that size. |
| Exhibition and visit hero | 16:9 or 16:10 | 2400 × 1350 | `.hero img` | Up to 640px tall, edge to edge with no side margin. |
| Split band picture | 1:1 or 4:3 | 1600 × 1600 | `.band.split img` | Fills the right half of a black band. |
| Picture rail | any | 1600 on the long side | `.slides img` | All the same height (450px desktop), widths follow the pictures. |
| Card in the drifting columns | any | 1000 on the long side | `.card img` | Full column width. Mix tall and wide. |
| Work | the work's own shape | 2000 on the long side | `.work figure img` | Never cropped. |
| Story picture | 4:5 or 3:2 | 1600 × 2000 | `.two figure img` | With a 12px caption. |
| Ticket option | 3:2 | 600 × 400 | `.opt img` | Cropped to 160 × 110. |
| Open Graph | 1200 × 630 | 1200 × 630 | `og:image` | White, rows of type, the sticker. Export as PNG for production. |

Every `<img>` has `alt`, `width` and `height`. Thumbnails inside rows, cards and options use `alt=""` because the row text already names them; heroes, band pictures, rail pictures, works and story pictures carry a real description. Keep the paths written out in full (`"illustrations/red-weather.svg"`), including in the `IMAGES` table, so `scripts/inline.mjs` can embed them. Do not add `loading="lazy"` in a single-file build.

## The sample pictures

`assets/illustrations/*.svg` are original flat drawings standing in for photographs: soft sculptures in a pale room, a red horizon painting, a wall of posters, painted letters on a wall with a ladder, a lit office block at night, a gallery wall with framed paintings, wave lines, three chairs, five upright works, the museum building, and small works (a grid, discs, stripes, a lamp, a vase, a harbour, a poster, tally marks, light streaks). `mark.svg` is the favicon and `og.svg` the share image. Replace them with the user's own photographs.

## Generating pictures

When an image tool is available and the user has no photographs yet, keep one base prompt and change only the subject:

> Documentary photograph of [subject] in a white-walled modern art museum, frontal, even daylight, true colours, one or two visitors small in the frame, no text, no logos, no recognisable artworks by real artists.

Subjects that suit the style: a soft sculpture on a white plinth; a long gallery wall of paintings with a bench; posters pasted edge to edge; a chair on a platform; a film projected in a dark room; the museum entrance on a bright morning. For single works: "A flat frontal photograph of an abstract painting of [colours and shapes], evenly lit, edges visible, on a white wall." Never generate an artwork and attribute it to a real artist.

## Without an image tool

Keep the template's drawings, or draw new ones the same way: flat shapes, a pale wall and floor, one object or a few works, a small figure for scale, saved as files in `illustrations/` and referenced with `<img>` like photographs. List every placeholder, slot by slot, in your reply.

Never hotlink stock photos or museum images, and never use photographs of real artworks or people unless the user supplies them with permission.

## Wordmark and favicon

- The wordmark is live text: the name in capitals in Inter Tight 400, sized by `--fs-mark` to fill the width (adjust the `vw` value until the name fits on one line at 390px and 1440px), with the sticker positioned over its right end. If the brand has a real logo, put its SVG in `.mast` instead and keep the sticker only if it belongs to the brand's campaign.
- The sticker text is a short campaign phrase in lowercase ("open late"); it is not part of the name and can be removed.
- The favicon (`illustrations/mark.svg`) is three white bars on black with a small yellow tab: an original sample mark.
