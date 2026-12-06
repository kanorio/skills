# Images

## Workflow (read first)

- **Default: reuse the template's stand-in image files.** Rename them, rewrite `alt` and captions, and use them even when the subject does not quite match the new client. Do not re-render or redraw them. In your reply, list them as stand-ins to replace with real photographs before launch.
- **A new image** only when the page cannot work without it, finished in the same turn: write the file, confirm it exists, then write it into the page. Do not hand it to a background task or a subagent, and never reference a file that does not exist yet.
- **If it cannot be made**, use a neutral placeholder colour block (an empty `.media`, which shows a faint tint of the ink) with a caption.
- **Before delivery**, confirm every referenced image file exists.

## Picture language

The work is shown as photographs and product screens, never as flat illustrations.

- **Stills with depth.** Natural light, shallow depth of field, a little grain: a phone on wet slate with harbour lights blurred behind, a celadon bowl in hard low sun, a radio lamp glowing in a dark room, a forest trail in fog. One clear subject per picture, kept near the centre so it survives square, 4:5 and 3:2 crops.
- **A colour of its own.** Each case picture brings its own palette, and its page ground picks it up (navy for the night ferry, plum for the festival, mist for the bank). Neighbouring cards alternate warm and cool, light and dark.
- **Screens drawn in HTML.** Interfaces are drawn as markup tiles rather than pictures: phone screens with a savings ring and goal bars, a wordmark on a colour field, a big numeral for news. They stay sharp at any size and cost nothing to embed. Add new ones as `tile:` entries.
- **People** appear only from behind, as silhouettes, far away or in soft focus, until real portraits are supplied. Leadership placeholders are backlit soft-focus figures against coloured windows.
- **No logos, readable text or faces** in the pictures themselves.

## Large placements

The home showreel (1356 by 720 at 1440, 4:5 on phones), the case hero (1440 by 860, full bleed) and the contact and studio loops (16:9) are the largest slots. Only the best pictures go there, at 1600 to 2400px wide, so they stay sharp on a retina screen. Pick calm, wide compositions with space around the subject; busy close-ups belong in cards.

## Slots and ratios

| Slot | Ratio | Source size | Where |
| --- | --- | --- | --- |
| Showreel | 1356:720 (4:5 on phones) | 2000 x 1125 | `.hero .media` |
| Case hero | 1440:860 (4:5 on phones) | 2000 x 1250 or wider | `.case-hero` |
| Wall, big card | 3:2 | 1600 x 1200 | `.wall [data-p="1"]`, `[data-p="4"]` |
| Wall, small card and grid | 1:1 | 1600 x 1200 | `.wall [data-p="2"]`, `[data-p="3"]`, `.wall.grid` |
| Recent work and journal cards | 1:1 | 1600 x 1200 | `.grid4 .media.r11` |
| Stepped pairs | 4:5 and 4:3 | 1600 x 1200 | `.stack2`, `.pair`, `.offer` |
| Services scroller | 4:5 and 4:3 | 1600 x 1200 | `.scroller` |
| Studio and contact loops, article figure | 16:9 | 2000 x 1200 | `.media.r169` |
| Leadership | 4:5 | 800 x 1000 | `.leads` |

The bundled files: `harbour-dawn.webp` (showreel and contact), `ferry-phone.webp`, `worktable.webp`, `ceramics-sun.webp`, `blocks-floor.webp`, `battery-wall.webp`, `studio-lamp.webp`, `forest-trail.webp`, `festival-dusk.webp`, and `lead-1.webp` to `lead-4.webp`.

## Embed each picture once

A picture appears with `src` exactly once in the page, at its first use, with a `data-img` key. Every later use carries the same `data-img` key and no `src`; the script copies the source across at start-up, and the case, article and service views build their pictures from the key in `WORK[].m` or `POSTS[].m`. This keeps one copy of each picture in a single-file build, which should stay around 0.6 MB. Without JavaScript the later copies show as tinted blocks.

## Prompts

When the user has an image tool and asks for new pictures, describe each one like this and keep the set consistent:

- "Photograph, natural light, shallow depth of field, fine grain. A [product or object] on [a surface] in [time of day] light, [one or two props], [background] softly out of focus. Centred subject, calm composition with space around it. No people facing the camera, no logos, no readable text. Colour palette: [two or three colours that match the page ground]."
- For a loop: "A wide, calm scene with slow movement implied: [water, fog, lights, leaves], seen from [distance], no faces."
- For people: "A person seen from behind or backlit in soft focus against [a window or wall in a colour], no visible face."

## Without an image tool

Keep the template's photo-like stand-ins as described under Workflow and tell the user they are placeholders to replace with real photographs before launch. Do not swap them for flat illustrations or icons. Never hotlink stock photos or pictures from other sites. If the user has real project photographs, use them; showing a client's work usually needs the client's permission.
