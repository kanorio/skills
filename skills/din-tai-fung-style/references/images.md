# Pictures and images

Three kinds of picture live in this style. **Hero media** (the brand's film or photographs) fills the first screen. **Ink paintings** (the mountains, crags, plum branch, birds, lotus, cloud scrolls and the map) are part of the style and stay. **Content pictures** (dishes, gifts, rooms, people) belong to the user: dishes float on the paper, people sit in a circle, rooms are plain rectangles.

## Hero media

The hero is a full-bleed slot: one `figure.slide` per picture. Use the brand's own film (a muted, looping, inline `video` with a poster frame, 20 to 40 seconds, no words burnt in) or two to four landscape photographs at 2400 x 1350 or larger: hands folding at the window, steam lifting off a basket, the dining room in daylight, a cook at work. Keep the subject away from the centre, where the pause button sits, and from the lower right, where the scroll-down button sits. Never put words on it. With no media yet, keep the template's ink slides (`.slide.ink`) and list the slot as a placeholder.

## The ink paintings (keep them)

- `illustrations/mountains.svg` (1600 x 700): karst peaks left and right, a misty valley with water lines, a small boat and birds. The first ink slide of the hero.
- `illustrations/crag.svg` (520 x 720): a cluster of dark karst peaks with clear brush outlines, texture strokes and pines, fading into mist at the foot. Leans in from the left (`.l`) or, mirrored, the right (`.r`) of a section.
- `illustrations/plum.svg` (680 x 460): a gnarled plum branch with crimson five-petal blossoms and buds, entering from the left.
- `illustrations/birds.svg` (300 x 100): a loose line of six birds in two strokes each.
- `illustrations/ridge.svg` (1600 x 280) and `far-peaks.svg` (1600 x 240): the one band on home, the menu sheet, 404, and the foot of the hero's ink slides.
- `illustrations/lotus.svg` (640 x 640): one flower, one bud, leaves and reeds in watercolour.
- `illustrations/clouds.svg` (1600 x 560): cloud scrolls in light and dark lines, clustered in two corners, over the red of the film band.
- `illustrations/paper.svg`: the rice-paper fibre tile behind the light theme.

They are original SVG drawings built from SVG filters (turbulence, displacement and blur) over generated ridge lines, branches and petal shapes, with no raster images inside. They render crisply at any width and turn into moonlit mist at night through the `--wash` filter. To vary them, change the ridge heights or the filter `seed` values; keep the grey ink, the fade into mist at the bottom and the transparent sky. Do not replace them with stock landscapes or another artist's paintings.

## Content pictures: floating dishes, round people, plain rooms

| Role | Fan size | Source | Where |
|---|---|---|---|
| Signature dish | 112px in the arc, up to 400px in the panel | square, the dish centred | `.dish-tab .fan`, `.stage-panel .fan` |
| Dish reel | 130 to 220px, the middle one largest | square, a cut-out dish on transparency | `.reel-item img` |
| Dish page | up to 420px on the patterned band, 52px in the sibling row | square, 1200 x 1200 | `.dish-stage .fan`, `.siblings .fan` |
| House photo | 136px wide (240px on phones) | 4:3, a storefront or the room | `.house .shot` |
| Home belief picture | half the width, at least 380px tall | any, shown in greyscale | `.belief-art img` |
| Card (gifts, pairings) | up to 260px | square | `.card .fan` |
| News row | 108px | square | `.news-row .fan` |
| Article | up to 420px | square | `.article-fan` |
| Story | up to 380px; the opening picture half the width | square; 4:3 | `.quote-block .fan`, `.begin .shot` |
| Open Graph | 1200 x 630 | paper, a wash, the wordmark and the seal | `og:image`; export PNG for production |

- **Photographs of people** go in `.fan.photo`: the picture fills the circle (`object-fit: cover`). **Photographs of rooms and storefronts** go in `.shot`, a plain 4:3 rectangle with no border or shadow. **Cut-out dish photographs** (transparent PNG or WebP) go in `.fan` like drawings. Shoot or crop square, the subject in the middle third, on a plain pale surface: a plate from 30 degrees or straight above, a teapot on linen, hands folding on a floured board, a shopfront at eye level. Soft daylight, no flash, natural colour, nothing busy at the edges because the circle will cut them.
- **Drawings and cut-outs** go in `.fan` without `.photo`: a transparent SVG, PNG or WebP with the subject centred in a square canvas, floating straight on the paper with a soft shadow, like the template's `images/*.svg`. No circle or box behind them.
- Keep one kind per page where you can: all photographs or all drawings.

Every `<img>` has `alt`, `width` and `height`. Alt text says what is in the picture ("Five soup dumplings on a celadon plate"). Pictures inside tabs or links that already name the dish use `alt=""`. Do not add `loading="lazy"` in a single-file delivery; on a deployed site, lazy-load pictures below the first screen. Export WebP or AVIF under 250 KB each.

## The sample pictures

`assets/images/*.svg` are original brush-and-wash drawings: soup dumplings on a celadon plate, wontons in chilli oil, beef noodles lifted with chopsticks, garlic greens, steamed buns on a leaf, rice balls in syrup, a clay teapot with two cups, a gift box with a red cord, a jar of chilli oil, a shopfront with lanterns, and wrappers with a rolling pin. They are placeholders: replace them with the user's photographs or new drawings and list every remaining placeholder in your reply.

The sample keeps them as drawings on purpose. Realistic cut-out dishes and black-and-white portraits, like the photographs a restaurant shoots for itself, cannot be drawn by hand in SVG at a quality worth shipping, and photographs taken from a real restaurant may not be used. When the user has photographs, use cut-out dish photographs in `.fan` and the reel, and black-and-white portraits of the cooks in `.fan.photo` or the belief picture (`.belief-art` turns any picture grey).

## Generating pictures

When an image tool is available, keep one base prompt and change only the subject:

> [subject], centred in a square frame on a plain warm-white surface, soft diffused daylight, natural colour, shallow shadow, generous empty space around the subject, photographed from 30 degrees, no text, no logos, no hands unless asked.

For drawings instead of photographs:

> Chinese brush-and-ink line drawing with light watercolour washes of [subject], thin wavering ink outline, pale celadon and ochre washes, transparent background, subject centred in a square canvas, no text, no seal, no signature.

Subjects that suit the style: a plate of folded dumplings, a bowl of noodles with chopsticks, a pot of tea and two cups, a box tied with cord, a jar of chilli oil, hands pleating a wrapper, a steaming kitchen window, a scroll of calligraphy on a table, a tea bowl and whisk. Check the set side by side: same light, same surface.

## Without an image tool

Keep the template's drawings, or draw new ones the same way: a few simple shapes for the plate or bowl, the food as soft domes and strokes, a filtered brush outline (`feTurbulence` plus `feDisplacementMap` at a small scale) and light washes in a few colours, centred in a square `viewBox`, saved as files in `images/` and referenced with `<img>` so they can be swapped for photographs later. List every placeholder, slot by slot, in your reply.

Never hotlink stock photos, and never use photographs, illustrations, logos or packaging from a real restaurant or brand unless the user supplies them with permission.

## Wordmark, seal and favicon

- The wordmark is live text in the hanging tag: the brand name in EB Garamond 500, uppercase, one letter under the next (`.brand`, `writing-mode: vertical-rl; text-orientation: upright`). On phones it runs across beside the seal. A name of two words sets as two upright columns read right to left, the first word on the right, like the inscription; if that would confuse the brand's readers, put one word or the initials in the tag and the full name in the phone bar. If the brand has a real logo, use a vertical version in the tag and the horizontal one on phones.
- The seal (`#i-seal`, and `illustrations/mark.svg` for the favicon) is a cinnabar square with a carved mark in paper white. Draw the user's own mark: an initial, a simple plant or object, never a real seal, a character you cannot read or a copy of someone else's logo. In CJK, a real seal with the brand's own characters, designed or approved by the user, is the best choice.
