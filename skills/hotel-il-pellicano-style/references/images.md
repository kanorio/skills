# Pictures and images

## The photographic language

Photographs carry this style. They look like colour film from a 1960s summer: strong Mediterranean daylight, the last warm hour or blue dusk, deep shadows, saturated reds and sea blues, a warm to slightly magenta cast, lifted blacks, a little halation around bright whites and a light vignette. Frame them the way a guest with a 35 to 50 mm lens would: full scenes with fabric that sags and drapes, worn plaster, cotto and stone with texture, pines and plants, a little clutter (a towel, a book, a straw bag), and a soft background. Subjects are places and things a guest would photograph: rock decks and clear water, striped deck chairs, parasols and towels, limewashed walls and green shutters, linen beds by arched windows, a laid table with gingham and lemons, a wooden boat, a lit boathouse at dusk. Most pictures have no people at all. When someone has to appear, keep them small in the distance or in silhouette, never as posed faces; a rendered stand-in figure reads as a doll, so leave a towel, a hat or a book behind instead. Colour comes from the pictures (sea blue, awning yellow, terracotta, faded red); the page itself stays blush, white and grey.

Grain is not baked into the files. The page lays one fixed film-grain layer over everything (`body::after`, an SVG noise tile in `overlay` blend), so the pictures stay small and share the same grain. Old pictures (the story strip, many gallery prints) are black and white: the archive file is black and white itself, and any other print turns black and white with the `.bw` class (`filter: grayscale(1)`), so no second file is needed.

## Slots and ratios

| Slot | Where | Ratio | Source size |
|---|---|---|---|
| Home hero | `[data-view="home"] .hero` | full width, `100svh` minus the header (250px tall on phones) | 1440 × 900 |
| Inner hero | `.hero.titled` | full width, `100svh` minus the header up to 960px (210px on phones); keep the middle calm for the title | 1440 × 900 |
| Wide print | `.collage .wide`, `.cards` | 3 : 2 | the same file |
| Tall print | `.collage .tall`, `.trio` | 3 : 4.15 / 3 : 4.1 | the same file, subject in the centre third |
| Gallery | `#pic-grid` (three columns about 430px wide at 1440) | per picture: `r` in `PICS` (3 : 2, 4 : 5 or 1 : 1) | the same file |
| Lightbox | `#lb-img` | uncropped | the same file |
| Story strip | `.strip` | 1 : 1, black and white | the same file |
| News card | `#postcard .print` | 4 : 5, about 100px wide | the same file |
| Small-only pictures | used only in prints, cards, the strip or the gallery | any of the above | 800 × 500 |

All pictures are `<img>` elements with `width`, `height` and an `alt`; `object-fit: cover` crops them. No `loading="lazy"` in the single file.

**Size budget.** The finished single file should stay around 0.6 MB, so the pictures together stay around 300 KB: WebP at quality 45 to 55 for the 1440 × 900 files (without baked grain they compress well), 800 px wide for pictures that never fill a hero. Use about ten pictures and reuse them across views rather than adding near-duplicates. Do not preload fonts in the single file (the inliner would embed them twice).

**One registry.** Every picture file is named once, in the `--img-*` registry at the top of the stylesheet (`--img-hero: url("images/hero.webp");`), listed by key in `PICTURES` and described in `ALT`. The script reads the registry into `IMAGES` and fills every static `<img data-img="hero">` from it; heroes also carry `style="--pic: var(--img-hero)"`, so with scripts off they still show their photograph as a background. `scripts/inline.mjs` therefore embeds each file once. Inner heroes list extra keys in `data-cycle` for their round arrows.

## The sample pictures

`assets/images/` holds eleven original renders in this language: `hero` (two deck chairs and a red parasol on a stone bathing deck, a lighthouse across the water), `loungers` (a row of parasols and wooden loungers on the rock deck), `suite` (a linen bed and a sheer curtain at the French window), `sea-room` (through the arched door to a balcony with two chairs and the bay), `garden-room` (twin beds under a window onto pines), `terrace` (a candlelit table and a string of bulbs at dusk), `table` (lunch on red gingham under a vine pergola), `darsena` (the lit boathouse at blue hour), `boat` (a rowboat in clear shallow water), `archive` (a black-and-white print of the house from the water) and `towels` (striped towels, a straw hat and lemons in shutter light, 800 px wide).

**Default: reuse them.** For a new brief, keep these files and change their names, `ALT` text and captions to fit, even when the subject is not an exact match (a terrace is a terrace, a boat is a boat). This is the expected path, not a fallback.

## Generating pictures

Only make a new picture when you can finish it in the same turn: write the file, confirm it exists in `images/`, and only then add it to the registry. Never hand rendering to a background job or a sub-agent and end the turn; a page that points at missing files is broken. If a picture cannot be made, use a neutral placeholder block with a caption instead (below). Before delivery, confirm that every file named in the `--img-*` registry and every `data-img` key exists.

When an image tool is available, keep one base prompt and change only the subject:

> 1960s colour film photograph, [subject], 35 to 50 mm lens, strong Mediterranean light with deep shadows, saturated red and sea blue, warm slightly magenta cast, lifted blacks, soft halation on bright whites, light vignette, shallow depth of field, no grain, people only from behind or far away, no faces, no text, no logos.

Subjects that suit the style: a rock deck with deck chairs and a parasol; parasols and loungers in a row; linen beds under beams and an arched window; a candlelit table on a terrace at dusk; lunch on gingham under a vine pergola; a rowboat in clear water; a lit boathouse at blue hour; striped towels in shutter light. Generate at 1440 × 900, crop to the slot, and check the set side by side: same summer, same light, same grade.

## Without an image tool

Reuse the template's stand-ins as described above. Where nothing fits, put a placeholder in the slot: a `.print` whose inside is a plain block in a muted photo tone (sand `oklch(80% 0.04 75)`, sea `oklch(62% 0.06 220)`, olive `oklch(60% 0.05 120)`) at the slot's ratio, with a short typewriter caption naming the picture that belongs there. List every placeholder, slot by slot, in your reply.

Never hotlink stock photos, and never use photographs, logos or artwork from a real hotel, venue, photographer or brand unless the user supplies them with permission.

## Wordmark and favicon

- The wordmark (`#wm`) is the hotel's name drawn as SVG outlines from a condensed open font, in capitals with wide tracking, filled with `currentColor` so it follows the theme. At full width it is about 205px wide in an 80px header. Redraw it for a new name (convert the text to paths with any font tool, or set the name as live text in a condensed open font inside `.brand` at about 21px high). Keep its `viewBox` ratio in the CSS `aspect-ratio`.
- The seal (`#stamp`) is a filled wine-red rosette with a scalloped edge and no rings, with one simple drawing in the light ink (`var(--accent-text)`): the sample's parasol over two waves stands for the hotel's name. Draw a new emblem for a new brand; never an animal, a ring-in-ring stamp or anything borrowed from a real hotel.
- The favicon (`illustrations/mark.svg`) is the seal on its own. The Open Graph image (`illustrations/og.svg`) is the wordmark and the seal on blush above a strip of awning stripes.
