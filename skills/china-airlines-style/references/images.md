# Pictures and images

Photographs carry this style: large, bright and softly rounded, they show the places the visitor is going and the spaces they will sit in. Icons are thin line drawings; there are no illustrations of people and no decorative graphics.

## The photographic language

- One photographer, one day: clear natural daylight, a slightly cool white balance, clean blues and greens, soft contrast, fine grain and a gentle depth of field. Dawn, morning and early evening, never harsh noon or heavy filters.
- Places and things, not faces: coastlines from above, harbours, piers, landmarks seen from a distance, lounges and cabins with nobody in them, food on a table, luggage, details of rope or wood. When people are needed, use backs, silhouettes or small figures far away.
- Keep vehicles generic: no livery, logos, registration numbers, flags or readable signs in any picture.
- Calm tops: arched windows cut off the top corners and captions sit on the top of picture tiles, so keep the top fifth of those pictures sky or plain water.

## Slots and ratios

| Slot | Ratio | Corners | Notes |
|---|---|---|---|
| Hero (`data-key="hero"`) | about 5:2, full width, 1600px wide | none | Bright, low horizon, quiet where the booking card sits. |
| Carousel slide (`.slide img`) | 16:8.5 | 28px | Wide landscape with one clear subject. |
| Fare card arch (`.arch img`) | fills a 9:16 card, about 3:5 | full round top, 16px bottom | The subject in the middle third. The same file, blurred and tinted, fills the card behind the arch (`.fare .bg`), so it is embedded once. |
| Bento tile (`.bento .big img`) | fills a tall tile | 20px | The caption sits on the top over a scrim. |
| Offer card (`.ocard img`) | 16:9 | top corners of the card | A white tag sits top left. |
| Picture card (`.pcard img`) | 4:3 | 28px | Travel help links. |
| Dining and onboard cards (`.dcard img`) | 16:10 | 28px | Food and spaces. |
| Split card (`.split img`) | fills its half, 16:10 on phones | 20px | One per split. |
| News row (`.nitem img`) | 3:2 | 16px | Small, beside the headline. |
| Full-width band (onboard, story head) | about 5:2 | none | The calmest picture on the page. |

Every picture is written once with `data-key="name"` and reused by `data-img="name"`; the script copies the source, so the single file embeds each image only once. Give every image real `width` and `height` attributes and a plain alt text that says what is in it.

## The sample pictures

`assets/images/` holds 20 rendered stand-ins in one daylight grade: `hero`, `night`, `meadow`, `cove`, `wake`, `stacks`, `lighthouse`, `harbour`, `boats`, `dunes`, `lounge`, `cabin`, `cup`, `suitcase`, `wheel`, `storm`, `terminal`, `rope`, `bowl`, `fish`.

**By default reuse them.** Rename the files to the new subject, rewrite the alt text and captions, and keep them even when the subject is not an exact match: a cove can stand for any coast, a lounge for any waiting room, a suitcase for any luggage page. Use the user's own photographs whenever they have them, and check that they share one grade.

## Generating pictures

Only when an image tool is available in this session and the user wants new pictures. Make them **in the same turn**, one at a time, confirm each file exists in `images/` before the page refers to it, and never hand image work to a background job or a sub-agent. Prompts follow one pattern:

> Bright natural daylight photograph of [subject], [time of day], slightly cool white balance, clean blue and green tones, soft contrast, fine film grain, shallow depth of field, calm sky in the top fifth, no people facing the camera, no text, no logos, no flags, [ratio].

Subjects that fit: a coastline seen from a cliff path, a harbour wall at dawn, an empty lounge with tall windows, a berth under a porthole, a bowl of noodles on a wooden table, a suitcase by a window, a timetable board out of focus.

## Without an image tool

Keep the bundled stand-ins. If a slot truly has no fitting picture, use a neutral placeholder: a block in `--band` with the same ratio and corners, and a short caption saying what photograph belongs there. Never hotlink stock sites or search results, and never leave a broken image.

Before delivering, confirm that every file the page refers to exists.

## Icons and the mark

Icons are inline SVG `<symbol>`s with a 1.7 stroke, round caps and joins, drawn on a 24px grid, in `currentColor` (cobalt in tiles and links, white in the footer). The sample logo is an arch with a low sun and two wave lines: replace it with the user's logo or a simple mark of their own, never a real company's emblem. The fleet drawings (`ship-a`, `ship-b`) are line elevations at a 1.6 stroke; draw the user's own vehicles the same way, or remove the drawings.
