# Pictures and images

Photographs are the only decoration in this style. The interface is black, white, charcoal and one red; the pictures bring the paint, the light and the feeling of speed. Every picture has one strong light and true colours, whether it was taken in a dark studio or outdoors.

## The photographic language

- **Two settings, one light.** Product shots in a black studio under one softbox or strip light, the subject drawn by highlights along its edges; and stories outdoors in hard daylight or under floodlights: a car on a circuit or a coast road, a close-up of paint in the sun, a pit lane at night. Either way, one light source leads and the shadows stay clean.
- **Subjects:** the product whole and in profile; close-ups of a wheel and brake, a dial, a light strip, stitching, carbon weave, a gear lever, a watch movement, a buckle; motorsport: light trails, start lights, rain on a track, a car leaving a bend.
- **Colour:** true paint colours, neutral blacks, no tint on the shadows. Red appears in the pictures as paint, lamps and stitching, which echoes the interface red.
- **Composition:** product shots are side profiles or three-quarter views with space above; close-ups fill the frame with shallow depth of field. Keep the bottom third (or the left third for photo bands) quiet when words will sit on it.
- **Cut-outs:** on the range, cars sit on the warm charcoal like cut-outs. Use pictures on a plain dark or plain light field; the template fades the edges of a studio picture into the charcoal with a radial mask (`.cut`).
- **People:** only the user's own photographs of drivers, mechanics or owners, at work. Never posed smiles at the camera.
- **Never:** flat or overcast stock with no light direction, busy streets, filters, text, watermarks or logos in the picture, rounded corners, frames or shadows added in CSS.

## Slots and ratios

| Role | Ratio | Source size | Where | Notes |
|---|---|---|---|---|
| Home and model hero | fills the first screen (about 16:9 on desktop, cropped to 9:16 on phones) | 2400 x 1350 | `.hero > img`, `#m-hero` | Keep the subject in the upper two thirds and the middle half, so the phone crop and the words both work. |
| Page hero | about 21:9 | 2400 x 1030 | `.page-hero > img` | Range, racing, heritage. Dark at the bottom. |
| Photo band | about 21:9 | 2400 x 1030 | `.photo-band > img` | Quiet on the left, where the heading sits. |
| Model stage and paints | 16:9 | 1600 x 900 or larger | `#m-img`, `.cut`, `.card .ph`, `.sheet-feature img` | One picture per model and paint, all shot from the same angle and distance on the same plain field, so a swatch changes only the colour. |
| Tiles | 4:3 or 16:9 | 1400 x 1050 | `.tile > img` | Edge to edge, words centred low. |
| Collage | 4:3 and a small 4:5 inset | 1400 x 1050 | `.collage .ph` | A close-up and a second detail. |
| Cards (news, principles) | 16:9 or 4:3 | 1600 x 900 | `.card .ph`, `.feature .ph` | The featured news card shows 4:3. |
| Article | 16:9 | 2000 x 1125 | `.article-hero` | The widest picture on a white page. |
| Open Graph | 1200 x 630 | 1200 x 630 | `og:image` | Black, the wordmark, a short red rule and one line. Export as PNG for production. |

Every `<img>` has `alt`, `width` and `height`. Alt text says what is in the picture ("A red mid-engined coupé in a dark studio, its roofline caught by one light"), not what it means. Do not add `decoding="async"` or `loading="lazy"` in a single-file delivery (the pictures are embedded anyway, and full-page captures skip them); on a deployed site, lazy-load pictures below the first screen. Export WebP or AVIF under 300 KB each.

## The sample pictures

`assets/images/*.webp` are rendered stand-ins: three invented car shapes in a dark studio, each in three paints (`gt-*`, `mid-*`, `spider-*`), a hero crop (`hero`), close-ups (`wheel`, `dial`, `lamp`, `leather`, `carbon`), night scenes (`trails`, `lights`, `rain`), a car under a cover (`cover`), a pencil drawing under a lamp (`sketch`) and a dark showroom (`hall`). They are all studio or night pictures; a real site mixes in daylight pictures for the hero, the photo band and the stories. They are original and free to use, but they are placeholders: replace them with the user's photographs before launch and list every remaining placeholder in your reply. They are not real cars and must not be presented as a real product.

## Generating pictures

When an image tool is available, keep one base prompt per setting and change only the subject:

> Studio: low-key product photograph, [subject], black studio, single overhead softbox, crisp highlights along the edges, plain floor, deep blacks, true colours, no people facing the camera, no text, no logos, no badges.

> Outdoors: editorial automotive photograph, [subject], hard low sun from one side, clean shadows, true colours, a circuit, a coast road or a mountain pass, no crowds, no text, no logos, no badges.

Subjects that suit the style: a sports car in side profile under one strip light; the same car in three paints from the identical angle; a car leaving a bend on a desert circuit with dust behind it; a coupé on a cliff road above the sea; a close-up of a body panel in hard sun; a wheel and brake caliper; an analogue dial with a red needle; quilted leather with contrast stitching; woven carbon fibre; light trails through a floodlit bend; five red start lights; rain on a track at night; a car under a cover; a pencil drawing on a workbench. For a watchmaker: a movement under a loupe, a case side in profile, a wrist on a steering wheel in daylight. For a hotel or a yacht: a hull at noon, a suite at night lit by one lamp, a pool lit from inside. Generate at the source size, crop to the slot, and check the set side by side: one light, true colours.

Never generate a real brand's car, badge, livery or logo, and never use a real model name in a prompt.

## Without an image tool

Keep the template's stand-ins, or make new ones the same way: a plain background, one light, the subject drawn by a few highlights, saved as files in `images/` and referenced with `<img>` like photographs so they can be swapped later. List every placeholder, slot by slot, in your reply.

Never hotlink stock photos, and never use photographs, logos or artwork from a real maker, team or photographer unless the user supplies them with permission.

## Wordmark and favicon

- The wordmark is live text: the brand name in Archivo 800 at 125% width, uppercase, letter-spacing 0.28em (`.brand`). If the brand has a real logo, put its SVG inside `.brand` at about 16px tall, in `currentColor` so it works on the charcoal header.
- The mark (`#i-mark` in the menu rail, `illustrations/mark.svg` as the favicon) is a letterform with a short red rule. Keep it that simple: no shields, crests or animals.
