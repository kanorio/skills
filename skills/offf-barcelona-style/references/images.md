# Images

Two kinds of picture, never mixed in one slot:

1. **Event photographs**: the festival seen from above or from the side, never from the back rows towards a stage: workshop tables with proofs, pencils and cutting mats, a courtyard from the roof with stalls and long shadows, a wall of light boxes at dusk. Daylight or one clear light source, no faces turned to the camera, no posed groups. People are small; the things they make are the subject.
2. **Work**: the speakers' own graphics, filling the frame edge to edge. Flat colour, patterns, type, renders, prints. Shown as they are, never put in a device mock-up or a frame.

The page itself is white and flat, so pictures carry all the colour that the blocks don't.

## Slots and ratios

| Slot | Where | Ratio | Notes |
|---|---|---|---|
| Hero base | home `svg.hero-art` | fills the screen, `slice` | an event photograph seen from above; the title sits on a page-coloured panel in the bottom-left, so any picture works |
| Hero cut | second `<image>` in the hero | same frame | a contrasting picture (dark ground, bright shapes) shown only inside the wordmark, so the letters read against the base |
| Band | `img.band` | about 3:1 on desktop; one full screen inside a stack | a wide view from above: a courtyard, a row of tables |
| Work strip | speaker `#sp-works img` (four) | one row about 630 px tall, widths 34 / 17 / 29 / 20 | the speaker's work, each picture cropped to its own width |
| Card | `.card img` | about 1.9:1 | either kind |
| Community | `.comm-hero img` | fills two thirds of the grid | the crowd outdoors at dusk |
| Article top | `img.po-band` | about 3.4:1 on desktop | an event photograph seen from above |
| Article grid | `.pgrid img` | 1:1 | three details |
| Archive | `.agrid img` | 4:3 | one per entry |

Keep every path written out in full (`"images/work-tiles.webp"`) so `scripts/inline.mjs` can embed it; when the script swaps pictures, add them to the `IMAGES` map with their `ALTS` text.

## The sample pictures

The files in `assets/images/` are rendered stand-ins: a workshop table from above (`desk-top`), cut-paper shapes on a black board for the hero cut (`desk-cut`), a courtyard from the roof with stalls and a painted floor (`plaza-top`), a courtyard at dusk with light boxes, and five pieces of flat graphic work (pattern tiles, a halftone print, coloured waves, glossy spheres, cut slabs). Replace them with the user's own photographs and the speakers' own work.

## Prompts, if the user has an image tool

- Event: "Photograph straight down onto a long workshop table during a design festival: printed proofs, pencils, a green cutting mat, colour swatches and coffee cups, soft daylight, hands at the edge of the frame at most, documentary."
- Above: "The courtyard of a riverside venue seen from the roof at midday, striped market stalls along one edge, a floor painted with six bands of colour, small visitors casting long shadows, documentary."
- Outdoor: "The courtyard of a riverside venue at dusk, a wall of coloured light boxes, a dense crowd in silhouette in front, sky going from violet to pink, documentary."
- Work: describe the speaker's real practice; never imitate a living artist by name.

## Without an image tool

Use the user's photographs, or flat colour fields from the six strip colours with a word or a number set at display size. Do not hot-link stock photography or pictures from other sites, and list every placeholder in your reply.
