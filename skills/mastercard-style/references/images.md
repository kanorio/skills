# Pictures and images

This style is people first: warm, candid photographs of real moments. Every page opens on one of them, full bleed and darkened from the left so a white headline reads; further down, people are cropped into circles, stadiums and arches with a thin orange ring beside them, and smaller photos sit in 32px rounded cards, often with a white title laid over a dark shade. Only the heads run edge to edge; no photo has hard corners inside the page, and no image file carries text.

## The photographic language

One photographer, one way of looking:

- **People:** one or two people doing something ordinary (reading a letter, talking across a table, holding a phone, serving at a stall), mid-moment, often smiling, never posing at the camera. Waist-up or closer, so faces survive a circle crop. Leave space around the head.
- **Places:** neighborhoods, markets, rooms with daylight, a hall set up for a talk. Eye level, natural perspective.
- **Light and color:** warm and natural; golden indoor light with soft bokeh, daylight by a window, evening light outdoors. Slightly warm white balance, no heavy filters, no black and white.
- **Variety:** mix ages, backgrounds and settings across one page; at least one close detail (hands, a notebook) for rhythm.
- **Heads:** evening, golden hour or lamp light, so the left side falls naturally into shadow; shoot or crop wide (2:1) with the people on the right.
- **Never:** stock photos of handshakes, piles of coins, cards or calculators as the subject, people pointing at laptops, text or logos inside photos, collages.

## Slots and crops

| Role | Crop | Source size | Where | Notes |
|---|---|---|---|---|
| Home stage | wide, rounded panel | 1600 x 800 | `.hero-photo > img` | Dark, warm grade; people on the right third, back-lit or in evening light; the left half calm and dark for the white headline; the light disc sits around the people. |
| Photo heads | full bleed | 1600 x 800 | `.photo-head > img` | Same grade; subject on the right half; nothing important in the bottom 120px, which the rising panel covers. Use `object-position` to keep the subject when the head narrows. |
| Overlay cards | 32px rounded, about 4:5 | 1200 x 1200 | `.ocard > img` | Any photo or illustration; the shade darkens the top for the white title. |
| Photo cards | 16:10, 32px radius | 1600 x 1000 | `.pcard img` | Subject centered. |
| Carousel | stadium (16:9), circle on phones | 1600 x 900 | `.slide img` | The bottom fifth holds the two labels; keep it simple. |
| Service tiles | circle or tall (3:4, 48px radius) | 1200 x 1200 or 900 x 1200 | `.tile .port`, `.port.tall` | Alternate shapes down the field. |
| Lanes | stadium (5:3) | 1500 x 900 | `.lane .port` | Subject centered; edges are cut by the round ends. |
| Quote and figures | circle | 1000 x 1000 | `.quote .port`, `.figure .port` | The person quoted, with permission. |
| People | none | none | `.avatar` | Initials in tinted circles unless the user supplies real portraits with permission. |
| Open Graph | 1200 x 630 | 1200 x 630 | `og:image` | Cream ground, a white panel, the headline, one circle photo with its ring. Export PNG for production. |

Every `<img>` has `alt`, `width` and `height`. Do not use `loading="lazy"` above the fold or in anything a screenshot needs; below the fold, lazy loading is fine in a real deployment. Alt text says what is in the picture ("Two people talk across a table covered in papers").

## Generating pictures

When an image tool is available, keep one prompt pattern so the set looks like one shoot:

- Person: "Candid photograph of [a woman in her sixties in a teal cardigan holding a mug], smiling, warm indoor light, soft background bokeh, waist up, centered with space above the head, natural colors, no text."
- Pair: "Candid photograph of [two people talking across a wooden table with papers], daylight from a window, eye level, natural warm colors, no text."
- Place: "Photograph of [a fruit stall with a striped awning at a morning market], eye level, warm natural light, a vendor behind the counter, no text or logos."
- Detail: "Top-down photograph of [hands writing in a notebook beside a calculator and a coffee] on a wooden desk, soft daylight, no text."

Generate at the source size, crop to the slot, export WebP or AVIF under 300 KB each.

## Without an image tool

The template ships faceless scene stand-ins, all `*.webp`. Six wide scenes (two friends on a hillside bench at sunset seen from behind, a café window at dusk, a lamp-lit table, a workshop room, a morning market, a desk by a window) keep the bright subject on the right third for the home stage and the photo heads; nine centered still lifes (a notebook and coffee, bread on a counter, a calculator and receipts, keys in a door, two mugs and forms, a phone at night, a shoebox of letters, seedlings, chairs and a flip chart) fill circles, stadiums and cards. They are placeholders only: before the site goes live, replace them with real photographs that follow the rules above. Without an image tool, reuse them or make new ones the same way, give each `<img>` its full `images/` path and a `data-img` key, and reference them with `<img>` like photos so they can be swapped later. Tell the user which pictures are placeholders.

Never hot-link stock photos, and never use photos of real people unless the user supplies them with permission.

## Brand mark and favicon

- The sample mark (`#mark` in the sprite) is one orange dot inside a single tilted ellipse, drawn with `currentColor` so it turns cream on the ink band. Replace it with the user's own mark.
- Do not draw two overlapping or interlocking circles, side-by-side colored discs, or anything close to that composition, as a mark or as decoration.
- The favicon is the mark on a cream circle (`assets/illustrations/mark.svg`).
