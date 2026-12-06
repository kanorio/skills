# Pictures and images

Pictures in this style are documents, not decoration: the building, the studios, work on the wall, a poster. They sit inside the reading column at its wide measure, contained rather than cropped, with a plain caption underneath.

## The picture language

- **Documentary and even.** Straight-on views of rooms and work in flat daylight or gallery light, shot at eye level, colour true to the work. No dramatic angles, no shallow depth of field, no people posing for the camera.
- **The work is the colour.** Walls are white or concrete, floors grey; the colour on the page comes from paintings, prints and posters.
- **Consistent framing.** Wide shots of spaces at 3:2, single works as they are (portrait works stay portrait). Never stylise or filter a photograph of a student's work.
- **Posters are type.** Exhibition posters are flat graphic designs, usually typographic, shown whole.

## Slots and ratios

| Slot | Ratio | Notes |
|---|---|---|
| Slideshow (home, program, visit) | 3:2, `object-fit: contain` | a portrait picture keeps its shape inside the frame; caption below |
| Exhibition list | any, full column width | one picture per exhibition at most; many have none |
| Exhibition poster | 3:4 | up to 272px wide, centred |
| Exhibition side pictures | 3:2, cropped to fill | two or three, in the notice column's place on wide screens |
| News post | 3:2 | full width of the sheet |
| Event card | 4:3 or 3:2 | chosen by category through `CAT_IMAGE` |
| Facilities | 3:2 or 4:3 | up to 480px wide, with a three-line caption |
| Browser notice | 16:9 | the front page of a website or newsletter |
| Favicon and breadcrumb mark | 1:1 | a simple geometric mark, 64px |
| Open Graph image | 1200 × 630 | the name in tracked capitals and the four main sections |

## The sample pictures

The files in `assets/illustrations/` are flat vector stand-ins drawn for this skill: an atrium with a steel stair and red lockers, a gallery wall, a sculpture room, the print shop, a gallery window lettered in white dots, a black poster with dot lettering, a figure drawing, a lecture hall and a faculty website. Replace every one with the school's own pictures; keep the same slots.

## Generating pictures

Use generated pictures only for spaces, never to fake student work or real people. Prompts that hold the look:

- "Wide documentary photograph of a white-walled art school studio with large windows, work-in-progress paintings leaning on the walls, concrete floor, flat overcast daylight, eye-level, true colour, no people, 3:2"
- "Straight-on photograph of a small gallery room with four abstract paintings hung at even height, white walls, grey floor, even gallery lighting, no people, 3:2"
- "Photograph of a printmaking workshop with an etching press, proofs pinned on a corkboard, soft daylight, documentary style, 4:3"
- "Exterior of a long brick industrial building converted into an art school, street level, overcast sky, documentary style, 3:2"

Ask for the same light (flat, overcast or even gallery light) and the same eye-level framing in every prompt so the set reads as one photographer's work.

## Without an image tool

Keep the stand-in illustrations from the template, or drop pictures from the slideshow and the exhibition list entirely; the style works with text alone. Never hotlink stock photos or pictures from another school's site. For posters, set the exhibition title in large type on a flat colour as an inline SVG.

## Wordmark and favicon

The wordmark is text: the school's name in Cardo capitals, tracked 0.18em, centred. The mark in the breadcrumb and the favicon is a small square drawing; replace `illustrations/mark.svg` with the school's own mark, or draw a plain geometric one in the blue and red of the page. Update `illustrations/og.svg` with the real name.
