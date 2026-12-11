# Pictures and images

Photographs carry the travel feeling on otherwise orderly pages: bright, clean, true-colour daylight scenes of places, cabins, food and the work behind the service. Flat illustrations explain practical things. Both sit in square-cornered frames; the arcs around them come from the layout, never from the picture.

## Default: keep the stand-ins

By default, reuse the stand-in files that ship in `assets/images/`: rename them to fit the brief, rewrite the `alt` text and captions, and keep them even when the subject is not an exact match (a lake for a mountain town, a cabin for a train carriage). If you decide to make new pictures, make them in the same turn, check that every file exists, and only then reference it in the page; never hand the work to a background job or another agent. If you cannot make a picture, use a neutral placeholder block (the `.ph` square with a short caption) instead. Before delivery, confirm that every referenced image file exists.

## The photographic language

- **Light:** clear daylight or soft golden hour; one dusk or night scene at most per set (a harbour, a lantern street). Interiors are evenly lit, warm-white.
- **Colour:** true colour with clean skies, turquoise water, fresh greens and warm stone; no heavy grading, no filters, no HDR.
- **Composition:** calm and centred or on a gentle diagonal, with the subject readable at tile size. Hero pictures keep the left third quiet, because the round colour field and the words sit there.
- **People:** optional and never posed at the camera; seen from behind, at a distance, or as hands. The stand-ins have none.
- **Never:** text, logos or watermarks inside pictures; real liveries, aircraft markings, uniforms or characters of a real company; rounded corners on the image itself.

`assets/images/` holds rendered stand-ins in this language: a wingtip over clouds at sunrise, a harbour city at dusk, a lounge window onto the apron, eight destinations (a stone harbour, a lantern lane, snow peaks over a village, a cove under cliffs, a lagoon island, dunes, a lake with a pier, terraced hills), a hotel room, a train on a viaduct, three cabins, a meal tray, a hangar and an operations room. They are original and free to use, but they are placeholders: replace them with the user's photographs before launch and list every remaining placeholder in your reply.

## Slots and ratios

| Role | Ratio | Source size | Where | Notes |
|---|---|---|---|---|
| Hero slide | 5:2 (cover) | 2400 x 960 | `.slide img` | Quiet left third; the bottom 20% is cut by the arc. |
| Fare tile | 4:3 | 1200 x 900 | `.fare img` | Place, no people. |
| Photo tile | 4:3 | 1200 x 900 | `.tile img` | The lower edge is clipped into a curve. |
| Wide tile, big photo | 12:5 | 2400 x 1000 | `.tile.big img`, `.feature img` | The overlapping card covers the lower left. |
| List row | 1:1 | 800 x 800 | `.row img` | Centre crop. |
| Mini row | 1:1 | 300 x 300 | `.mini img` | |
| Split, duo | 4:3 | 1600 x 1200 | `.split img`, `.duo img` | |
| Article figure | 4:3, 600px wide | 1200 x 900 | `.article figure` | With a caption. |
| Flat illustration | 16:10 | 320 x 200 SVG | `.ease svg` | Two to four flat colours, simple figures, no outlines. |
| Open Graph | 1200 x 630 | 1200 x 630 | `og:image` | White, the arc and the wordmark. Export as PNG for production. |

Every `<img>` has `alt`, `width` and `height`. A picture used more than once is written once with `src` and `data-key`, and every other use is `<img data-img="key">`, filled by the script, so the single file embeds it once. Do not add `loading="lazy"` in a single-file delivery; on a deployed site, lazy-load pictures below the first screen. Export WebP or AVIF under 300 KB each.

## Prompts

Base: "Documentary travel photograph, clear daylight, true colour, clean sky, calm composition, sharp, no people facing the camera, no text, no logos, no aircraft markings."

- Hero: "a wingtip of an unmarked white aircraft above a sea of cloud at sunrise, subject in the right half, quiet left third"
- Destination: "a small stone harbour with fishing boats at golden hour" / "a still mountain lake with a wooden pier in the morning"
- Cabin: "rows of modern lie-flat suites in an unbranded aircraft cabin, warm-white light, centred aisle"
- Food: "a meal tray seen from above on a grey table, grilled fish, salad, a small dessert"
- Work: "an unmarked widebody aircraft inside a bright maintenance hangar, wide view"

Generate at the source size, crop to the slot, and check the set side by side: same daylight, same true colour.

## Without an image tool

Keep the stand-ins (see above). For a slot with no suitable stand-in, use the `.ph` placeholder (a grey square with tracked small text such as "Travel notice") and list it in your reply. Never hotlink stock photographs.
