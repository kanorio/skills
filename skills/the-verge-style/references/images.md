# Pictures and images

The color lives in the page heads, the drawer and the bands. Pictures are photographs in natural color that report what a thing looks like and where a story happened. They should look like one photo desk shot them for this week's site, and they never compete with the heads by adding color of their own.

## The visual language

Photography first, one way of working:

- **Product photos (reviews, gadgets, how-tos).** A real-looking device on a real surface: a wooden desk, a stone ledge, a concrete step, a fabric sofa arm. Soft daylight from a window or overcast sky, a three-quarter view or a straight top-down view, shallow depth of field, honest materials (brushed metal, matte plastic, glass). The product fills about half the frame.
- **Documentary photos (news, science, transport, culture).** Places and things at work: a tram at a stop, a radio mast on a ridge at dusk, a repair bench, a night sky over a valley, a shelf of tapes. Eye level or slightly above, natural light, candid, unposed.
- **Collage (features and reports only).** One per long read: a black-and-white cut-out of the subject on two or three torn shapes of neon paper (lime, violet, mint), a little paper grain, no outlines. It is the only place where the block colors enter a picture.
- **Composition:** the subject centered and big enough to survive a 3:2 card, a 1:1 thumbnail and a 16:9 article head from the same source. Keep the edges quiet.
- **One view, one use.** A picture never appears twice in the same view. Bands and "More from" rows skip pictures already shown above them.
- **Strongest pictures in the largest slots.** The front-page lead, the article and review heads, the long-read head, the themed group lead and the section leads get only sharp, convincing pictures at least as wide as the slot. A picture that only holds up small goes in `THUMB_ONLY`.
- **Never:** faces you do not have the rights to, real brand logos or product names, readable text or signage, stock photos of people pointing at screens, tinted color washes, flat illustrations on saturated color fields, drop shadows, rounded corners, frames, gradients, glow.

## Slots and ratios

| Role | Ratio | Source size | Where | Notes |
|---|---|---|---|---|
| Front-page lead | 5:4 | 1800 x 1440 | `.lead .pic` | The white lead card overlaps its bottom quarter, so keep the subject in the upper two thirds. Documentary or product photo. |
| Cards, hub leads, themed group lead | 3:2 | 1200 x 800 | `.card .pic`, `#sec-leads .pic`, `.group-lead .pic` | |
| Small stories and rows | 1:1 | 600 x 600 | `.card-s .thumb`, `.row .thumb` | Cropped from the 3:2 source with `object-fit: cover`. |
| News article | 16:9 | 2400 x 1350 | `.hero-pic img` | Full container width, caption and credit under it in monospace. |
| Review head | 1:1 | 1200 x 1200 | `.art-grid .pic` | The product alone on a plain real surface. |
| Scorecard | 3:2 | 1200 x 800 | `.scorecard .shot img` | The same product from another angle; the score badge sits on its top right corner, so keep that corner empty. |
| Long read | 3:2 | 2400 x 1600 | `.feat-head .pic` | Across the 1100px container, edge to edge on phones. The collage goes here; the photos of the same subject go in the figures. |
| Inline figure | 3:2 | 1360 x 907 | `.fig img` | Inside the 680px column, with a caption. |
| Podcast episodes | 16:9 | 1600 x 900 | `.player img` | One per episode or one per show. |
| People | none | none | `.avatar`, `.portrait` | A lilac circle with a simple silhouette. Use real portraits only when the user supplies them; crop them square and show them as circles. |
| Open Graph | 1200 x 630 | 1200 x 630 | `og:image` | `illustrations/og.svg`: the wordmark large on violet with its watermark behind and one monospace line. Export as PNG for production. |

Every `<img>` has `alt`, `width` and `height`. Thumbnails next to a headline that already links to the story are decorative (`alt=""`). Lead, review, long-read and inline pictures get real alt text that says what is in the picture.

Captions are short monospace lines in `--muted`; credits follow after a slash ("Photo: Name", "Collage: Name").

## Wiring pictures

The template names each picture once and refers to it by key, so a single-file build embeds each file only once:

- The `IMAGES` map in the script lists every file: `tram: "images/tram.webp"`.
- Static tags carry the key instead of a `src`: `<img class="pic" data-img="tram" alt="..." width="900" height="600">`. A line at the end of the script fills them.
- Each entry in `STORIES` has `img: "tram"`; lists, rows, bands and search build their `src` from the map.
- `THUMB_ONLY` names keys whose pictures only work as thumbnails (low resolution, or busy when large). Section leads, closing bands and the themed group lead skip them; the stream, rows and small stories still use them. With real photos at full size it is usually empty.
- To add a picture, save it in `images/`, add one line to `IMAGES`, and use the key. Do not write `images/...` paths anywhere else, or `inline.mjs` will embed the file again.
- While a picture loads, or if it fails, the slot shows the pale gray `--surface`, never a block color. In dark mode a 1px inset light outline keeps a dark photo's edge visible.

## Generating pictures

When an image tool is available, keep one prompt pattern per kind so the set looks like one desk:

- Product photo (the default for reviews and gadgets): "Product photograph of [a compact camera with a silver top plate] on [a pale stone ledge], soft window daylight from the left, three-quarter view, shallow depth of field, natural color, realistic materials, no people, no text, no logos, no branding."
- Documentary photo (the default for news): "Documentary photograph of [a cream and teal tram at a stop between apartment blocks] in [early morning light], eye level, candid, natural color, no faces in focus, no readable signage, no logos."
- Collage (features and reports only): "Editorial collage: a black-and-white cut-out photograph of [a lattice radio mast] on torn sheets of neon lime, electric violet and mint paper, visible paper grain, flat light, no text, no logos."

Generate at the source size, crop to the slot ratio, and export WebP or AVIF under 250 KB each. Do not recreate the composition of a photo from a real publication.

## Without an image tool

The template's pictures are photo-like renders of fictional devices, desks and streets (WebP, natural color, no faces, logos or readable text): 900 by 600 for cards and thumbnails, 1440 by 810 for the news-article head, and a 1200 by 800 collage for the long read. Five of them (`glasses`, `hinge`, `shelter`, `tv`, `consoles`) are in `THUMB_ONLY`. Reuse one when its subject fits the story. Otherwise use a pale neutral placeholder: a file in `images/` at the slot ratio filled with a light warm gray, with no text and no color, registered in `IMAGES` like a photo so it can be swapped later. Never fall back to flat illustrations on saturated color. Tell the user which pictures are placeholders.

Never hot-link stock photos, and never use pictures, logos or artwork from a real publication, artist or brand unless the user supplies them with permission.

## Brand mark and wordmark

- The wordmark is live text in the sans at weight 700 with -0.06em tracking, in lowercase, followed by a small rotated square (`.wordmark i`). Replace the name in the header, the drawer, the watermarks (`.watermark`, `.home-wm`, `.drawer-wm`), the footer and `og.svg`. On phones the front-page wordmark grows to about 80 percent of the screen width on its own row; a long name may need a smaller `font-size` there.
- The brand mark (`illustrations/mark.svg`, used as the favicon) is a violet square with a white ring and a mint diamond. Redraw it for the brand at the same size and keep it readable at 16px.
- Watermarks are decorative copies of the wordmark (`aria-hidden="true"`). If the new name is much longer, lower their font size until about two thirds of the word shows.
