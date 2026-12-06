# Pictures and images

## The picture language

The work is the only imagery. Every picture on the site is a still from a campaign: a film frame, a poster, a social post, a pack shot, an event photograph. They are photographs, bold and different from each other, because they come from different clients: one is a night street in neon, the next a pale morning kitchen, the next a dusk highway. The interface stays black, white and red around them so they can clash freely.

The interface itself adds three kinds of picture only: black-and-white studio pictures on about and careers (a table of layouts, a wall of proofs, people at work seen from behind, never posed portraits), portraits on the team page (head and shoulders on a pale grey ground, in black and white) and the coloured blocks of the idea cards, which are type, not pictures.

## Slots and ratios

Mosaic tiles keep each picture's own proportions; elsewhere pictures are cropped by `object-fit: cover`, so keep the subject in the middle third.

| Role | Ratio | Source size | Where | Notes |
|---|---|---|---|---|
| Mosaic tile | its own: 2:1, 16:9, 3:2, 1:1, 4:5 or 2:3 | 1600 on the long side | `#mosaic .tile img` with `style="--a:…"` | Set `--a` to width divided by height. Mix shapes so justified rows hold three to five pictures. Twenty or more tiles make the wall feel endless. |
| Reel picture | 3:2 | 600 x 400 | `.reel-grid img` | Twenty slots that name mosaic pictures by `data-img` key, shown at 96 to 188px wide; pick stills that read at that size: one subject, strong light. |
| Case picture | 16:9 | at least 1600 x 900 | `#case-img` | Takes the tile's picture full width. A picture under 1200px wide or listed in `THUMB_ONLY` is shown at its own size on a pale band instead. A real case adds more stills or a film below. |
| Studio rows | 3:2 | at least 1600 x 1067 | `.split img` | Black and white: a table of layouts, a wall of proofs, a film set from behind the camera. |
| Portraits | 4:5 | 1200 x 1500 | `.p-card` | Head and shoulders, pale grey ground, black and white, the same light for everyone. This is where real portrait photographs go. The template only shows initials and a Portrait to come line (`<span class="pt">`) as placeholders; replace each with an `<img class="pt">` of the same ratio. |
| Office reel | 3:2 | 600 x 400 | `#o-reel` | Twenty pictures, that office's tiles first, copied from the mosaic. |
| Open Graph | 1200 x 630 | 1200 x 630 | `og:image` | Red, the wordmark in white, a row of small work pictures. Export as PNG for production. |

Every `<img>` has `alt`, `width` and `height`. In the mosaic, `alt` describes the picture ("Three glass milk bottles on a fence plank at sunrise"), because the case view reuses it.

## One copy of each picture

Each picture appears once in the markup with its `src` and a `data-img` key, normally in the home mosaic. The reel slots and the case picture carry only `data-img`; a few lines at the start of the script give them the same `src`. The work grid and the office pages copy the mosaic's `<img>` elements. A single-file build therefore embeds every picture once, which keeps the stills and both fonts under 0.6 MB. Never write image paths inside script strings: the inliner only embeds files referenced in markup and CSS.

## Large slots and thumbnail-only pictures

The case picture and the studio rows are the large slots: they fill most of the screen width, so their sources must be at least 1600px wide, sharp at the edges and with visible texture. Put only the strongest pictures there. A picture that only holds up small (low resolution, soft, or busy when large) goes in `THUMB_ONLY` in the script: the wall, the reel and the office pages still use it, and the case page shows it at its own size on a pale band instead of stretching it. A picture under 1200px wide is treated the same way even when it is not listed. With real stills at full size the list is usually empty.

## The sample pictures

`assets/images/*.webp` are twenty-one original stand-ins rendered for this skill, all in one picture language: studio product stills, each on its own saturated backdrop with a soft key light and clear shadows, so the wall reads as one set of photographs. Three are 1600 by 900, the only ones big enough for the case page: milk bottles with coloured foil caps on a pale plank, two refill bottles on an aqua floor, and a camping lantern on a red wool blanket. The other eighteen are thumbnails listed in `THUMB_ONLY`: two phones on violet, folded towels on yellow, an alarm clock on green, a suitcase on orange, a lifebuoy on navy, two mugs on periwinkle, a games console on lime, books on terracotta, loaves on a board, a football on turf, tennis balls on clay, citrus on pink, a striped umbrella on teal, a cereal bowl on yellow, a bank card and a flask on indigo, coins in window light, an espresso in steam and a candle in the dark. Two black-and-white studio stills at 1600 by 1067 (a table of printed layouts with a mug and pencils, a cork wall of pinned proofs) fill careers, and the about page borrows the first by key. No faces, readable text or logos appear in any of them. Keep one language across the wall: do not mix drawn or flat pictures with photographs. They are placeholders: a real agency always uses its own work, and the reply should say which pictures are stand-ins.

## Generating pictures

When an image tool is available and the agency has no stills yet (for a pitch or a new agency), keep one base prompt and change only the subject, palette and light, so every client looks different:

> Photographic advertising campaign still of [subject], one clear idea, [palette] colours, [light: low sunrise, neon at night, soft window light, hard noon], shallow depth of field, natural grain, no text, no logos of real brands, no recognisable faces.

Subjects that suit the style: a product in a real place at a telling hour; an everyday object large in the frame; a crowd seen from above or from behind; hands using a product; a street, a shop or a vehicle at night. For about and careers, the same prompt in black and white: a team facing a screen, seen from behind; a wall of pinned proofs; a film set from behind the camera.

Never generate a client's real campaign, logo or product: those must come from the agency, with the client's permission.

## Without an image tool

By default keep the template's stills: rename the files and rewrite the alt text and captions for the new clients, even when the subject is not an exact match. Only make new ones if there is time to finish them in this same turn: never hand rendering to a background task or sub-agent, never reference a file before it exists, and if a render fails use a plain colour block with a caption instead. Before handing over, check that every picture the page references exists. New stills are made the same way: ray-march a simple product scene in code (rounded boxes, cylinders and spheres on a coloured studio sweep, one key light with soft shadows, a little procedural texture and depth of field), render above the slot size, downscale and save it as WebP: about quality 60 for thumbnails (5 to 10 KB) and 70 for 1600px large pictures (about 20 to 30 KB). Bright, saturated backdrops that differ from client to client keep the wall lively. One subject per picture, no people's faces, no text. Anything that comes out soft goes in `THUMB_ONLY`. Reference them with `<img>` and a `data-img` key like photographs so they can be swapped later.

Never hotlink stock photos, and never use photographs, logos or work from a real agency, client or photographer unless the user supplies them with permission.

## Wordmark and favicon

- The wordmark is live text in the open serif (Newsreader): 40px, weight 500, letter-spacing -0.025em, in coral `--red` on white and white on red; the small header links stay in the deeper `--red-ink`. The reel shows the same word at up to 196px. It is the sample's own mark; never copy another agency's logo or handwriting. If the brand has a real logo, put its SVG in both places and keep the docking.
- The favicon (`illustrations/mark.svg`) is a red square with the first letter in white serif.
