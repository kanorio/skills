# Images

## Workflow (read first)

- **Default: reuse the template's picture files.** Rename them, rewrite `alt` and captions, and use them even when the subject does not match the new client. Do not re-render or redraw them. In your reply, list them as stand-ins to replace with real photographs before launch.
- **A new image** (a floor plan, a diagram) only when the page cannot work without it, made in the same turn: write the file, confirm it exists, then reference it. Never hand picture work to a background task or subagent, and never reference a file that does not exist yet.
- **If it cannot be made**, leave the slot as a neutral grey block (an empty `.card-media`) with its caption.
- **Before handing over**, check that every `images/` path in the page exists.

## Picture language

Photo first. Every picture of the work is a photograph: an advertising film still or a product still life, never an illustration, icon or flat graphic. The template ships photo-like stand-ins; the user replaces them with real photographs.

Each campaign gets its own subject, light and colour (the stand-ins show the range), so a grid of cards reads like a reel of different shoots rather than one series:

- Product still life: one product on a seamless white or pale sweep, low hard sun from one side and a long soft shadow (an oat drink carton with a cup and a few oats).
- Night exterior: an empty, wet station platform under a row of lamps, one red signal far away.
- Through glass: city lights blurred into bokeh behind a rain-covered window at dusk.
- Neon interior: a row of machines in a laundrette at night, pink and teal tube light on a checker floor.
- Table top in side light: a cast-iron teapot and two cups on dark walnut, everything else falling to black.
- Hard colour: fruit on cobalt tiles in hard midday sun with crisp shadows.
- Gallery: one brass object on a plinth in a dark teal room, lit from above.
- Landscape: a misty meadow at dawn, one tree, wildflowers out of focus in the foreground.

Rules for every work picture: no faces, no logos, no readable text, no other agency's campaign or composition. One clear subject in the middle third so the picture survives the 4:3 card, the 16:9 case hero and the full-viewport reel. Real lenses: shallow depth of field, a little grain, a soft vignette.

The interface is black, white and grey, so the pictures are the only colour on the page. Alternate warm and cool, light and dark across a grid so neighbouring cards never share a tone.

Portraits are black and white, head and shoulders, on a plain pale wall, all lit the same way. Office pictures are wide 3:1 strips: a street, a facade or a map of the neighbourhood, always in greyscale.

## Large placements

The case hero and the home reel show a picture close to full screen, so only the strongest pictures go there:

- Source at least 2400px wide, or check a 1:1 crop of the displayed area: no blur, no banding, no blocky or plastic-looking geometry.
- Anything weaker is used only as a card or a thumbnail.
- The reel uses the three darkest, most cinematic stills so the white caption and the grey tiles read on top.

## Slots and ratios

| Slot | Ratio | Where |
|---|---|---|
| Hero reel slide | 4:3 source, cropped to fill the viewport (subject in the centre) | home |
| Work card | 4:3 | home, work |
| Case hero | 16:9 crop of the 4:3 source | case study |
| Poster mock-up | 4:3 picture on a 3:2 grey wall | case study |
| Close crops | 1:1, zoomed into the same picture | case study |
| Next project | 21:8 | case study |
| News card | 4:5 | news |
| Office strip | 3:1, greyscale | office |
| Service picture | 1:1 | office |
| Room tile | 2:1, dark with one bright shape | office |
| Portrait | 1:1, black and white | office |
| About object | about 10:11, on the page colour | about |
| Year thumbnails | 4:3, small | about |
| Doodles | inline SVG line drawings | careers, office |

The work pictures are 1600 by 1200 WebP files at about 10 to 60 KB each. Every `<img>` has `width`, `height` and a descriptive `alt`; decorative pictures (room backgrounds, the about object, the next-project picture whose name is in the caption) use `alt=""`. Do not use `loading="lazy"` in the single file.

## Embed each picture once

A picture appears with `src` exactly once in the page, at its first use, with a `data-img` key. Every later use carries the same `data-img` key and no `src`; the script copies the source across at start-up, and the case and office views look pictures up by key. This keeps one copy of each picture in a single-file build, which should stay around 0.6 MB.

## Prompts

Use these when an image tool is available; keep the camera language the same across a set and vary subject, light and colour.

- Product still: "Advertising still life photograph of [product] on a seamless off-white sweep, low hard sunlight from the right, long soft shadow, shallow depth of field, fine film grain, no text, no logo, 4:3."
- Film still: "Cinematic film still of [place] at [time], no people, one practical light source, deep shadow, anamorphic shallow focus, subtle grain, no text, 4:3."
- Portrait: "Black and white head-and-shoulders portrait on a plain pale grey wall, soft window light from the left, neutral expression, 1:1."
- Office strip: "Greyscale wide photograph of a city street facade at eye level, flat morning light, no signage, 3:1."
- About object: "A single folded paper object floating in black space, three tones of one strong colour, hard studio light, 10:11."

## Doodles

The careers perks, the programme block and one card in the first row of the news grid use chalk doodles about 200px tall: each drawing is traced two or three times with slightly offset, broken strokes, then roughened by the `#chalk` filter so the line looks dragged across a blackboard. Round caps, no fill. Draw objects (a cup, a ladder, a bicycle), not mascots, and keep one doodle per idea. Doodles never stand in for a picture of the work.

## Reel frames

The reel is darker than the work grid: low-key stills from the campaigns, one warm practical light (a lamp, a street light, a lit window) against deep shadow, soft vignette and fine grain. It reuses the case pictures by key, so a reel slide and its case hero are the same photograph.

## Without an image tool

Keep the template's photo-like stand-ins as described under Workflow and tell the user they are placeholders to replace with real photographs before launch. Do not swap them for flat illustrations or icons. Never hotlink stock photos or pictures from other sites. If the user has real campaign photographs, use them; they need the client's permission to show.
