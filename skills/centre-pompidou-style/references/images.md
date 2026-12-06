# Images

## Workflow (read first)

- **Default: reuse the template's stand-in picture files.** Rename the file, rewrite `alt` and the caption, and use it even when the subject does not quite match the new brief. Do not re-render or redraw them. In your reply, list them as stand-ins to replace with real photographs before launch.
- **A new picture** only when the page cannot work without it, finished in the same turn: write the file, confirm it exists, then write it into the page. Never hand picture work to a background task or subagent, and never reference a file that does not exist yet.
- **If it cannot be made**, leave the slot as a neutral placeholder block (an empty element with the slot's ratio on `--band`) with its caption.
- **Before delivery**, confirm that every `images/` path in the page exists.

## Picture language

Photographs carry the whole site. The interface is white, grey and black, so the pictures bring the colour, the light and the season. Every picture is a photograph (or reads as one): exhibition rooms, sculpture and installations, buildings and their details, events seen from the back of the room, and flat, evenly lit reproductions of artworks. Never an illustration, an icon or a flat graphic in a picture slot.

The stand-ins show the range:

- **Rooms with work in them.** A white hall with a skylight and rough field stones on a low plinth; models on plinths in a warm room; a long corridor with small lit pictures. Daylight or warm gallery light, a few distant visitors for scale.
- **Buildings.** One building per picture, seen at an angle, at golden hour or blue hour: a glass pavilion on water, a sawtooth brick depot, a round brick tower, a concrete library with lit window bands, a vaulted harbour shed. Show the street or the landscape around it (paving, kerbs, rails, trees, lamps, neighbours) and a few people far away, never close to the lens.
- **Events.** A stage or screen seen from the seats, lit in one beam; chairs set out for a talk; a workshop table from above; a small group walking behind a guide. Always from behind or far away.
- **Artworks.** Flat, square-on reproductions on a neutral background with even light and no frame glare: drawings on paper, a collage, a woven piece, a painting, a night photograph, a sculpture on a grey sweep.
- **Still life.** Catalogues, a print and a vase on a concrete shelf for the shop.

Rules for every picture:

- People only from behind, in silhouette or far away. No faces, no recognisable visitors, no children's faces.
- No logos, no readable signage, no real buildings and no real artworks unless the user supplies them with permission.
- Invented artworks must not resemble any known work; keep them simple, specific and plausible (ink washes on a ledger page, torn paper strips, a woven grid).
- One clear subject with room around it, so it survives the 5:8 tall card, the 16:10 event card and the wide page head.
- Alternate warm and cool, light and dark across a row so neighbouring cards never share a tone.

## Large placements

The hero and the article head show a picture across the whole screen, so only the strongest pictures go there:

- Source 1600 to 2400px wide, or check a 1:1 crop of the displayed area: no blur, no banding, no blocky or plastic-looking geometry.
- People in a hero stay small and far back, out of focus if they are close enough to read as figures.
- Page heads on exhibition and event pages sit at 55% opacity on dark grey, so the card picture can be reused there; still check it at 1440 wide.
- Anything weaker is used only as a card or a thumbnail.

## Slots and ratios

| Slot | Ratio | Where |
|---|---|---|
| Hero | 2:1 source, cropped to fill about 86% of the viewport | home |
| Tall card | 5:8 | home, exhibitions |
| Exhibition and event head | wide crop of the card picture, at 55% opacity | exhibition, event |
| Event card | 16:10, bottom-right corner rounded | home, calendar, detail rails |
| Venue mosaic | 8:5, the first spans two rows | home |
| Venue picture | about 3:2, with a caption pinned bottom right | venues |
| Journal card | 16:10 | home, journal, article |
| Film still | 16:10 with a play icon | home film band |
| Listing picture | the card picture in a 300px column, captioned | programme |
| Artwork | the work's own proportions on a dark panel | artwork, collection |
| Work card | the work's own proportions on a pale tile | collection, rails |
| Article head | 2:1 | article |
| See also tile | 1:1 | event, membership |

Stand-ins are WebP: the hero 2000 by 1000, the article head 1600 by 800, tall cards 800 by 1280, venue pictures 960 by 600 (the mosaic's large one 1200 by 750), event pictures 640 by 400 (the dance picture 1440 by 900, because it also fills a page head), artworks about 500 to 600px. Every `<img>` has `width`, `height` and a descriptive `alt`; decorative uses (page-head backgrounds, the search head) use `alt=""`. Do not use `loading="lazy"` in the single file.

## Embed each picture once

A picture appears with `src` exactly once in the page, at its first use, with a `data-img` key. Every later use carries the same `data-img` key and no `src`; the script copies the source across at start-up. Pictures that only the script uses (works further down the collection) are listed once in the `IMAGES` table. This keeps one copy of each picture in a single-file build, which should stay around 0.6 MB.

## Prompts

Use these only when an image tool is available and the workflow above allows a new picture; keep the camera language the same across a set and vary subject, light and season.

- Gallery room: "Photograph of a large white exhibition hall with a skylight, [one sculpture or installation] in the middle, two or three distant visitors seen from behind, soft daylight, 35mm, slight grain, no text, 2:1."
- Building: "Architectural photograph of [a building type] at [golden or blue] hour, seen at an angle from the ground, clear sky, no people, no signage, 3:2."
- Event: "Photograph from the back of a dark hall during [a talk, a dance, a screening], one beam of light on the stage, audience as silhouettes, no faces, 16:10."
- Artwork reproduction: "Flat square-on reproduction of an original [medium] artwork, [simple subject], on a neutral background, even light, no frame, no text."
- Still life: "Exhibition catalogues, a rolled print and a ceramic vase on a concrete shelf, soft side light, pale wall, 16:9."
