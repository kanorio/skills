# Images

## Workflow (read first)

- **Default: reuse the template's stand-in picture files.** Rename the file, rewrite `alt` and the caption, and use it even when the subject does not quite match the new brief. Do not re-render or redraw them. In your reply, list them as stand-ins to replace with real photographs before launch.
- **A new picture** only when the page cannot work without it, finished in the same turn: write the file, confirm it exists, then write it into the page. Never hand picture work to a background task or subagent, and never reference a file that does not exist yet.
- **If it cannot be made**, leave the slot as a neutral placeholder block (an empty element with the slot's ratio on `--stage` for stage slots, `--tag` elsewhere) with its caption.
- **Before delivery**, confirm that every `images/` path in the page exists.

## Picture language

One photographer, always in the theatre. Stage pictures are shot from the stalls in performance light: a black or near-black ground, one hard source (a shaft from above, a line along the floor, a frame of light, a lamp row), warm tungsten amber or cold blue, real haze and fine grain. Dancers are small in the frame, against the light or from behind, caught at the top of a movement with a slow shutter: limbs and cloth smear along the movement, and the lit side shows the costume colour (rust, saffron, ultramarine, white linen) and the folds of the fabric. Never posed portraits, never faces in close-up. The stage objects carry each work (threads, paper, coats, doors, a chair) and nothing is staged for the camera. Building pictures are the venue at dusk with its windows lit, empty rooms under working light, and the garden in late sun. Archive pictures are black and white with soft grain. One poster in the set may be a saturated two-colour print (deep ultramarine shadows, vermilion lights) made from a stage photograph; keep the lights dark enough for white text. No illustration, icon or flat graphic in a picture slot.

## Brush strokes

The strokes are part of the interface, not pictures: filled SVG paths in the sprite (`#br-fall`, a vertical stroke that runs down the left of a poster; `#br-sweep`, a horizontal stroke across its lower half; `#br-mark`, the short stroke before the wordmark), drawn in `currentColor` so they turn white on dark posters and ink on pale ones (`.poster.ink`). To make a new one, draw a single filled path in one motion, as if made with a wide brush: a thin entry, a loaded belly and a tapering tail, with broken dry-brush streaks running the whole length where the bristles ran out of ink. Crop the symbol's `viewBox` to the paint so layout can measure the stroke. Never trace or imitate a real calligrapher's hand, a company's title lettering or a written character. One stroke per poster, behind the title, never through it.

## Large placements

- **Entrance slides and posters**: the strongest pictures only, at 1440 by 900 or larger. Keep the subject in the middle 60 percent of the width (phones crop posters to 4:5), the left third darker for the stroke and the right third quiet for the title.
- **Photograph heads**: 1600 by 700, cropped to 370px tall (240px on phones); the subject sits in the upper middle and the bottom left stays dark enough for the credit.
- **Members' band**: a wide outdoor or audience picture with an even lower half for the white text.

## Slots and ratios

| Slot | Class | Ratio | Source size | Notes |
|---|---|---|---|---|
| Entrance slide | `.void-s` | fills the screen | 1440 × 900+ | Black stage, subject centred, room on the right for the house words. |
| Poster | `.poster` | 16:10, 4:5 on phones | 1440 × 900 | One per work; stroke left, title right. |
| Photograph head | `.crop` | 1600:700 | 1600 × 700 | About, people, membership. |
| Date card | `.ec` | 3:2 | from the work's poster | The work's own picture. |
| Notice card | `.nc` | 10:7 | 1440 × 900 | Any topic picture. |
| Picture strip | `.shots` | 44:29 | 1440 × 900 | Three or more per work. |
| Banner slide | `.bn-s` | about 4:3 beside the panel | 1440 × 900 | Theatre programme highlights. |
| Venue picture | `.offset img` | 8:5 | 1440 × 900 | The building, at dusk. |
| Split card | `.split img` | fills the half | 1440 × 900 | Walks, visiting companies, the garden. |
| Event banner | `.ev-banner` | 16:10 framed | 1440 × 900 | The event's picture. |
| Programme cover, shop cover | `.clip img`, `.cover` | 4:3, 5:7, 3:4 | from existing pictures | Covers reuse stage pictures under a label. |
| Archive | `.offset img` on membership | 4:3 | 1200 × 900 | Black and white. |

## Embed each picture once

A picture appears with `src` exactly once in the page, at its first use, with a `data-img` key. Every later use carries the same `data-img` key and no `src`; the script copies the source across at start-up. Pictures that only the script uses are listed once in the `IMAGES` table. This keeps one copy of each picture in a single-file build, which should stay around 0.6 MB.

## Prompts

Write prompts as a photographer's notes, with the same light and grain every time:

- "Contemporary dance performance photographed from the stalls, black stage, one dancer in a cream linen dress mid-leap under a narrow shaft of white light through haze, slow shutter so the arms and hem blur, a pale cloth hanging in the beam, fine film grain, no faces, wide 16:10."
- "Two dancers in rust red and saffron costumes turning fast on a black stage, a thin line of amber light along the floor, long motion blur and a trailing red scarf, embers in haze, warm tungsten, grain, low angle, 16:10."
- "A dancer spinning in a cone of light beside a heap of coats, printed as a two-colour poster in deep ultramarine and vermilion, coarse grain, 16:10."
- "A long red-brick weaving mill with a tall chimney at dusk, rows of warm lit windows reflected in a still river, dark trees, two small figures on the bank, 16:10."
- "An empty black-box theatre under working light, lighting grid, two crossing beams in haze, no people, 16:10."
- "A long rehearsal studio with tall windows, three dancers in red, blue and beige practice clothes warming up against the light, pale wooden floor, 1600 by 700."
- "An empty factory floor in black and white, a skylight throwing one beam across the concrete, soft grain, 4:3."

Avoid named venues, real productions, recognisable dancers, logos, posters with text and real calligraphy.
