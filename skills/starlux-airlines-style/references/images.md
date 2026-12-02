# Pictures and images

The photographs set the mood more than anything else on the page: they are cinematic, from clear daylight to deep night, and they all look as if one cinematographer graded them for the same film. Flat illustrations carry the practical pages: privileges, luggage, papers.

## The photographic language

- **Light:** any hour. Clear daylight over water or mountains opens a slideshow as well as blue hour, dusk or night; practical lights in the frame (lanterns, windows, a lamp, a candle) are warm amber.
- **Colour:** deep teal shadows, slate and violet skies, amber highlights, clean turquoise and snow in daylight. One grade across the set; rich but not oversaturated, no HDR.
- **Composition:** wide and calm, one subject placed off-centre with room for words: a lodge at the end of the water, a train on a viaduct, a tent in the dunes, a table, a lamp. Keep the lower third of hero pictures dark and quiet, because the words sit there.
- **People:** rare and never posed at the camera; seen from behind, in silhouette, or as a hand on a glass.
- **Never:** text, logos or watermarks inside pictures; aircraft cabins, liveries or uniforms of a real company; harsh flash; generic stock with people smiling at the camera.

## Slots and ratios

| Role | Ratio | Source size | Where | Notes |
|---|---|---|---|---|
| Slide | about 16:10 on desktop, 9:16 crop on phones | 2400 x 1500 | `.slide > img` | Keep the subject in the right half and the lower third dark; on phones the centre is kept. |
| Page hero | 16:10, shown wide and short | 2400 x 1500 | `.page-hero > img` | Centred words: the middle of the frame should be calm. |
| Place square | 1:1 crop | the slide files | `.sq-card .ph.sq` | The crop is from the centre. |
| Journey hero | 16:10, shown wide | 2400 x 1500 | `.dest-hero > img` | The plum panel covers the lower left; keep the subject upper right. |
| Card | 4:3 | 1600 x 1200 | `.card .ph` | |
| Note card, article header | 16:10 | 1600 x 1000 | `.note-card .ph`, `.art-head .ph` | |
| Row | 3:2 | 1800 x 1200 | `.split .ph` | |
| Wide figure | 16:10 | 2000 x 1250 | `.figure-c`, `.prose figure` | |
| Illustration | 16:10 | 320 x 200 SVG | `.card-illo .ph`, `.illos img`, `.note-panel img` | Flat, see below. |
| Line plan | about 5:3 | 640 x 380 SVG | `.plan img` | Thin champagne-brown lines on transparent. |
| Open Graph | 1200 x 630 | 1200 x 630 | `og:image` | Night teal, the mark, the wordmark and one line. Export as PNG for production. |

Every `<img>` has `alt`, `width` and `height`. Alt text says what is in the picture ("A night train with lit windows crossing a stone viaduct under a full moon"); square place pictures inside a link that already names the place use `alt=""`. Do not add `loading="lazy"` in a single-file delivery (the pictures are embedded anyway, and full-page captures skip lazy pictures); on a deployed site, lazy-load pictures below the first screen. Export WebP or AVIF under 300 KB each.

## The sample pictures

`assets/images/*.webp` are rendered stand-ins in this photographic language (a fjord at blue hour, a lantern-lit canal, a lagoon with a jetty, dunes under stars, snow peaks over a lodge, a night train on a viaduct, a lounge with lamps, a candlelit table, a bedroom over a harbour, a boat at dawn, a harbour skyline, an atoll from the air, a curved timber wall with a line of light, an amber drink at a bar). They are original and free to use, but they are placeholders: replace them with the user's photographs before launch and list every remaining placeholder in your reply.

## Generating pictures

When an image tool is available, keep one base prompt and change only the subject:

> Cinematic travel photograph, [clear morning | blue hour | night], [subject], deep teal shadows, warm amber practical lights, calm composition with a quiet lower third, soft film grain, anamorphic feel, no people facing the camera, no text, no logos.

Subjects that suit the style: a lodge lit at the end of a fjord; a canal at night with lanterns on a bridge; a night train on a viaduct under the moon; dunes under the Milky Way with one tent glowing; a lounge with conical lamps over leather chairs; a candlelit table for two; a tall window over harbour lights; a boat on still water at dawn; a jetty across a turquoise lagoon under soft cloud. Generate at the source size, crop to the slot, and check the set side by side: same grade, same warm-against-cool light.

## Without an image tool

Keep the template's stand-ins, or make new ones the same way: a gradient sky from deep teal to a warm horizon, dark silhouettes, a few amber lights with a soft glow, reflections in water, and light grain, saved as files in `images/` and referenced with `<img>` like photographs so they can be swapped later. List every placeholder, slot by slot, in your reply.

Never hotlink stock photos, and never use photographs, logos, aircraft, uniforms or artwork from a real airline, hotel, photographer or brand unless the user supplies them with permission.

## Flat illustrations

Practical pages (membership privileges, luggage, papers) use flat illustrations instead of photographs: simple shapes without outlines, a muted periwinkle or slate ground (or warm cream for papers), slate-blue objects and figures, one terracotta accent, and an amber glow where a lamp is lit. No gradients, no shadows, no text inside the drawing. Draw the brand's own subjects (the sample shows a designer at a desk with a route on the wall, an armchair under a lamp, a calendar with a train, a soft bag with a tag, a garment bag on a rail, a tray with a key, a folder with tickets); never redraw an illustration from another company's site. Each is a 320 x 200 SVG in `illustrations/`, referenced with `<img>` and a describing `alt`.

The salon plan (`illustrations/plan.svg`) is an isometric line drawing: two floor plates, rooms as thin outlines, small tracked capitals for the levels, all in one champagne-brown line that reads on teal and on cream.

## Wordmark and favicon

- The wordmark is live text: the brand name in Urbanist, uppercase, letter-spacing 0.36em, after the small mark (`.brand`). If the brand has a real logo, put its SVG inside `.brand` at about 26px tall and keep the space around it.
- The favicon (`illustrations/mark.svg`) is a night-teal rounded square with one champagne shape (the sample draws a crescent and a small dot). Keep it that simple; the same shape is the `#i-mark` symbol in the page.
