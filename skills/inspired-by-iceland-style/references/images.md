# Images

This style is carried by wide, quiet pictures of a place: open landscapes, harbours, light in the dark months, people at work and at play. Every photo sits under or beside giant type, so it needs calm space where the headline lands and a clear subject below it. Pictures are full bleed or sit in flat 4px frames; there are no collages, stickers or rounded blobs.

## Picture language

- **Wide and low.** Landscape pictures with a low horizon and a lot of sky or water at the top, where the mega headline overlaps. Keep faces and key subjects in the lower two thirds.
- **Natural light, honest weather.** Overcast, blue hour, low sun, snow and steam are all welcome. No heavy filters, no drone clichés, no fake skies.
- **People doing real things.** Passengers on a ferry deck, a market at night, a lab, a lecture room, a kitchen. Real people at work, never models posing with a product.
- **One subject per picture.** A boat, a lighthouse, a greenhouse, a stage. The story card title has to read over the bottom third.
- The sample pictures in `assets/images/` are original drawn renders (boat, campus, coast, cranes, data hall, ferry, glacier, greenhouse, harbour, lanterns, lighthouse, observatory, pipes, road, stage, workshop), 1600 by 900 except the portrait lighthouse (900 by 1200). Replace them with the user's own photos.
- People on the contact page and in the testimonials are drawn portraits in the sprite (`p-a`, `p-b`, `p-c`). Replace them with real staff photos, cropped head and shoulders on a plain light ground, or keep the drawings and list them as placeholders.

## Using photos

1. Put the files in `images/`. Every `<img>` names its picture with a `data-pic` key. Write each path once, as the `src` of the one `<img>` with that key that has to show without JavaScript (a view's opening picture); every other use carries `data-pic` only, and the script fills it from the `IMG` table it reads off those first uses. `scripts/inline.mjs` embeds each file once per written path, so writing a path once keeps the single file small (about 0.6 MB for the sample, against 1.5 MB with the paths repeated). Keep the path a full quoted string so the script can embed it.
2. Export WebP or AVIF at about 1600px wide for full-width slots and 900px for cards; keep each under about 200 KB.
3. Give every `<img>` its real `width` and `height`, and `alt` text that says what is in the picture. Story and event card photos are decorative (`alt=""`) because the title next to them says the same.
4. Credit photographers in the caption or the legal view when the licence asks for it.

## Slots and ratios

| Slot | Class | Ratio | Notes |
|---|---|---|---|
| Hub hero photo | `.hero-img` | full width, 280 to 580px tall | sky or water at the top for the headline overlap |
| Home photo strip | `.hh-photo` | tall column, cover | portrait source; a dark fade at the bottom holds a link |
| Events hero | `.hero-photo` | full screen, cover at 80% opacity | night scenes, lights, a crowd from behind |
| Feature card | `.fcard.photo` | cover behind the text | dark enough at the top for a white title |
| Story card | `.sc` | 1:2 in rails, 3:5 in the grid | subject low, calm top; a navy gradient keeps the title readable |
| Seasons | `.trio` | 4:3, then 4:5 twice | one wide and two tall pictures of the same place in other seasons |
| Sector card | `.sector` | cover at 42% opacity | texture rather than subject; it sits behind tabs |
| Opportunities pictures | `.opp-sec .pics` | 16:10, two per sector | one place and one detail |
| Wide picture | `.wide-pic` | 16:9 | inside a text column |
| Reading band | `.rcard` | 16:11 | three cards |
| Timeline panels | `.tl li.panel` | 16:10 | one per era, not every entry |
| Event card | `.ecard` | 4:3.2 | the city or the venue at night |
| Programme slot | `.slot` | 1:1 thumbnail | the dish, the act or the room |
| Testimonial | `.qslide` | 4:3 | a drawn portrait in the sample; a photo of the person at work in a real site |
| Open Graph image | `illustrations/og.svg` | 1200 by 630 | the wordmark on the main tone field with the column lines |

## Prompts for an image tool

Write prompts that describe a real place in plain words, then add the shared style line:

- "A wide view of a small harbour town at blue hour, coloured wooden houses along the water, a calm sea in the foreground, low mountains behind, a large empty sky at the top. Natural light, documentary photography, no people facing the camera, no text."
- "Two passengers in rain jackets at the stern rail of a small car ferry, the wake curving back towards a dark coast, grey morning light. Natural light, documentary photography, no logos, no text."
- "The inside of a long greenhouse at night, rows of tomato plants under warm lamps, a worker at the far end. Natural light from the lamps, documentary photography, no text."

Shared line: "Natural light, honest weather, documentary photography, wide framing with calm space at the top, no text, no logos, no flags."

## Without an image tool

Keep the drawn sample renders as placeholders and say so in your reply, or ask the user for photos. Never use stock photos of real landmarks presented as the client's own place, never use another organisation's campaign photos, and never draw flags, coats of arms or official seals.
