# Pictures and images

Pictures do the colourful work in this style, because the page itself is only red and white. They should look like one photographer shot the whole hotel in one long night with a flash.

## The photographic language

- **Light:** night or blue hour, lit by lamps, neon, candles and a direct on-camera flash. Hard shadows, glossy highlights, deep blacks.
- **Colour:** saturated and warm: amber windows, pink skies, turquoise water, and red somewhere in every frame (a chair, a throw, a drink, an umbrella, a sign). One grade across the set.
- **Composition:** bold and central. One subject per picture, close enough to read at a glance: a bed in front of a wall of glass, a cocktail on a bar, a mirror ball, a tray of fries from above. Full-screen pictures keep the left third darker or quieter, because the headline sits there.
- **People:** welcome when the user has them: guests mid-laugh, a DJ, a bartender, shot with flash and attitude, never posed stock smiles.
- **Never:** text, logos or watermarks inside pictures; daylight stock interiors; soft beige minimalism; rounded corners, frames or shadows added in CSS.

## Slots and ratios

| Role | Ratio | Source size | Where | Notes |
|---|---|---|---|---|
| Full-screen page and hero | 16:10 on desktop, cropped tall on phones | 2400 x 1500 | `.page .bg`, `.half .bg`, `.hero .bg` | Subject in the middle; the left third and the bottom quiet enough for white type. |
| Split panel picture | fills two thirds of a screen | 2400 x 1500 | `.split-media img` | The caption sits bottom-left over a dark gradient. |
| Feature and room picture | 16:10 | 1800 x 1125 | `.feature-media img` | Edge to edge on one side. |
| Tile | about 3:2 | 1500 x 1000 | `.tile .bg` | Cropped from the centre; the top quarter carries the white name, so keep it calm. |
| Open Graph | 1200 x 630 | 1200 x 630 | `og:image` | Red, the wordmark tag and the slogan. Export as PNG for production. |

Every `<img>` has `alt`, `width` and `height`. Alt text says what is in the picture ("A red cocktail in a coupe on a black bar"), not what it means; pictures in data use the `ALT` map, and tile pictures use `alt=""` because the name is written on them. Do not add `decoding="async"` or `loading="lazy"` in a single-file delivery (the pictures are embedded anyway, and full-page captures skip them); on a deployed site, lazy-load pictures below the first screen. Export WebP or AVIF under 300 KB each.

## The sample pictures

`assets/images/*.webp` are rendered stand-ins in this language: a concrete tower at night with one red window, a king room, a corner room, a bunk room, a suite, a bathtub by a window, a rooftop bar at dusk, a diner table from above, a red cocktail, a mirror ball, a small stage, a pool from above, a canal of brick warehouses and a record player. They are original and free to use, but they are placeholders: replace them with the user's photographs before launch and list every remaining placeholder in your reply.

## Generating pictures

When an image tool is available, keep one base prompt and change only the subject:

> Night-time hotel photograph, [subject], direct on-camera flash, hard shadows, saturated warm colours with one strong red element, glossy highlights, deep blacks, bold central composition, shot on a 35mm lens, no text, no logos.

Subjects that suit the style: a white bed with a red throw facing a wall of glass and a lit city; a red armchair in a corner of two windows; bunk beds with a red ladder; a bathtub in front of night windows; red umbrellas and string lights on a roof at dusk; burgers and fries on a diner table from above; a red cocktail on a black bar; a mirror ball throwing beams; a microphone on a small stage with a red curtain; a pool from above with a red ring. Generate at the source size, crop to the slot, and check the set side by side: same night, same flash.

## Without an image tool

Keep the template's stand-ins, or make new ones the same way: flat shapes with hard offset shadows, a dark sky or wall, amber windows, one red object, saved as files in `images/` and referenced with `<img>` like photographs so they can be swapped later. List every placeholder, slot by slot, in your reply.

Never hotlink stock photos, and never use photographs, logos or artwork from a real hotel, venue, photographer or brand unless the user supplies them with permission.

## Wordmark and favicon

- The wordmark is live text: the name in white Oswald title case on a plain red rectangle with roomy padding (`.brand span`). If the brand has a real logo, put its SVG inside `.brand` at about 30px high instead of the block.
- The favicon (`illustrations/mark.svg`) is a red square with a white outlined block and one line. Keep it that simple.
- Each place on the home list has a picture (`data-pic`) that replaces the picture behind the list when the place opens: use the same landscape crop as the full-screen pages.
