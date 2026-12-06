# Images

## Workflow (read first)

- **Default: reuse the template's picture files.** Rename them, rewrite `alt` and captions, and use them even when the subject does not quite match the new stories. Do not re-render or redraw them. In your reply, list them as stand-ins to replace with the newsroom's own photographs before launch.
- **A new image** (a map, a diagram, a chart the template cannot draw) only when the page cannot work without it, made in the same turn: write the file, confirm it exists, then reference it. Never hand picture work to a background task or subagent, and never reference a file that does not exist yet.
- **If it cannot be made**, leave the slot as a neutral grey block (an empty `.ph`, which has the grey background) with its caption.
- **Before handing over**, check that every `images/` path in the page exists.

## Picture language

Documentary photography, one photographer's eye: places, objects and work seen in natural light, slightly hazy, colour held back (grey, sand, sea green, dusk blue, one warm lamp). Pictures look like evidence rather than decoration: a reservoir at low water, cracked mud, case files on a desk, an empty clinic corridor, an apartment block at night, a street through a rain-streaked window, a road in fog, a town's lights across a bay.

- Natural or available light only: overcast daylight, low sun, blue hour, dusk with street lamps, fluorescent or sodium interiors, rain on a window at night.
- Real lenses: eye-level or slightly raised viewpoint, depth of field, fine grain, a soft vignette.
- People only from behind or far away, never as cut-out silhouettes or posed figures, and nothing floating or passing through anything else. The stand-ins contain no people at all, and large placements are better without them; the newsroom's real photographs follow its own consent rules.
- No logos, no readable signs or text, no real events, no staged emotion.
- Charts are drawn as inline SVG symbols in the interface colours (red, bronze, grey), never as pictures.

The interface is grey and white, so the photographs bring the colour. Alternate light and dark, warm and cool across a row so neighbouring cards never share a tone.

## Large placements

The series hero, the photo essay hero, the editor's pick and the story hero show a picture close to full width, so only the strongest pictures go there:

- Source 1280 to 2400px wide, or check a 1:1 crop of the displayed area: no blur, no banding, no blocky, toy-like or plastic-looking geometry. If a subject cannot be made to look photographed, choose another one (an empty place, an interior, a night street) or leave the grey block.
- Anything weaker is used only as a card or a thumbnail.
- Heroes that carry white text (series, photo essay, support) need calm, darker lower halves; the template adds a gradient but does not rescue a busy picture.

## Slots and ratios

| Slot | Ratio | Where |
|---|---|---|
| Strip, story cards, break-out figure, photo plates | 3:2 | home, section, story, photo |
| Editor's pick, story hero | 16:9 | home, story |
| Series hero, photo hero, support hero and manifesto band | full width, cropped from a 16:9 source | topic, photo, support |
| Photography carousel | 16:8 (4:5 on phones) | photography front |
| Photography list | 3:2 thumbnail beside the title | photography front |
| Mosaic (first picture 21:9 across both columns), list rows | 16:10 | home, latest, search, author |
| Series pairs | 16:11 | home |
| Series thumbnails | 1:1 | series index |
| Tall plate | 4:3 | photo |
| Data cards | 4:3 chart symbol on white | home, story |
| Avatars | 1:1 circle, line drawing | people, about |

The eleven stand-ins are WebP files about 235 KB together. Pictures that fill a large slot are 1280 to 1600px wide at 11 to 36 KB; `fogroad`, which only ever appears on cards, is cut to about twice its largest card width at quality 62 and listed in `THUMB_ONLY`, so the mosaic, the editor's picks and the photography carousel skip it. On the front page no picture appears more than twice: when a band would repeat one, give it a chart story or fewer items instead. Keep a picture in `THUMB_ONLY` whenever it is too small or too soft for a full-width slot, and embed each file once. Every `<img>` has `width`, `height` and a descriptive `alt`; captions name the place and the photographer. Do not use `loading="lazy"` in the single file.

## Embed each picture once

Each picture path is written once: as the `src` of its first `<img>` in the markup, or in the `IMAGES` map for pictures that only appear in lists built by the script. Every other use carries the same `data-img` key and no `src`; the script copies the source at start-up and when it builds lists. This keeps one copy of each picture in a single-file build, which should stay around 0.6 MB.

## Prompts

Use these when an image tool is available; keep the camera language the same across a set and vary subject, light and colour.

- Place: "Documentary photograph of [place] in [overcast daylight / low sun / dusk], eye level, slight haze, muted colour, fine grain, no people, no text, no logos, 3:2."
- Interior: "Documentary photograph of an empty [room] lit by [window light / fluorescent strips], wide lens at eye level, quiet and slightly worn, no people, no readable text, 3:2."
- Night: "Documentary photograph of [a street, a block of flats, a harbour] at night or blue hour, long exposure, real lamps and lit windows, wet reflections, no people, no readable signs, 16:9."
- Object: "Close documentary photograph of [object: case files, a rain gauge, work gloves] in natural side light, shallow depth of field, muted colour, no readable text, 3:2."

## Without an image tool

Keep the template's photo-like stand-ins as described under Workflow and tell the user they are placeholders for the newsroom's own photographs. Do not swap them for flat illustrations or icons. Never hotlink stock photos or pictures from other sites. Real photographs need the photographer's credit in the caption.
