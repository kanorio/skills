# Pictures and images

Two kinds of picture carry this style. **Scenes** are wide, soft photographs of everyday streets at the edges of the day, where the vehicle is part of a life rather than a studio subject. **The product** is shown clean, on its own: in the template three drawn scooter bodies, recoloured from data, on the pastel hero, in the line-ups, on offer art and spec cards. Icons are thin line drawings; there are no illustrations of people.

## The photographic language

- One grade for every scene: soft morning or evening light, warm highlights and cool shadows, low contrast, gentle grain and a shallow depth of field. No harsh noon sun, no heavy filters, no high-contrast night shots with neon.
- Everyday places, seen calmly: a road at dusk, a city waking up, rain on glass, a kiosk glowing at night, a park path, a harbour, a workshop bench, an evening market. People appear small, from behind or out of focus; never posed faces looking at the camera.
- Keep the top third quiet: scene banners put a centred title and link near the top over a light scrim, so the top of every scene is sky, wall or soft blur.
- No logos, number plates, shop signs or readable text in any photograph. Vehicles in scenes stay generic or out of focus.
- The product: on a plain or gradient ground with a soft ground shadow, in one angle per row (side views, or three-quarter front views, never mixed in one line-up). Use the user's cut-out photographs when they have them; otherwise keep the drawn symbols.

## Slots and ratios

| Slot | Ratio | Corners | Notes |
|---|---|---|---|
| Home hero (`.hero`) | full screen | none | No photograph: the pastel gradient, the handwritten name and the product. |
| Promo tile (`.tile`) | half width, 520px tall | none | Patterned colour, not a photograph; the product sits cropped at the bottom. |
| Scene banner (`.banner img`) | about 16:9, full width, 1280 to 1600px wide | none | Calm top third for the title; the subject in the lower half. |
| Rail card (`.rcard img`) | 4:5 | 20px | One clear subject in the middle; the caption sits on a bottom scrim. |
| Counter band (`.odo img`) | full width, about 21:9 | none | The darkest scene; the figure sits in the middle in white. |
| News card (`.ncard .ph img`) | 16:9 | none | Square-edged; zooms slightly on hover. |
| Featured story (`.nsplit .ph img`) | 16:9 | none | Beside the charcoal text panel. |
| Split story (`.split .ph`) | 5:4 | 20px | A scene with the product drawn over it. |
| About hero (`.ahero img`) | full width, 86 percent of the screen tall | none | The brightest, most open scene, with the title in the middle. |

Every picture is written once with `data-key="name"` and reused by `data-img="name"`; the script copies the source, so the single file embeds each image only once. Give every image real `width` and `height` attributes and a plain alt text that says what is in it, or an empty alt when the picture only sits behind a headline that already says it.

## The sample pictures

`assets/images/` holds 8 rendered stand-ins in one soft grade, each 1280 by 720: `dusk-road`, `sunrise-city`, `rain-bokeh`, `kiosk-night`, `park-morning`, `harbour-dusk`, `workshop`, `market-evening`.

**By default reuse them.** Rename the files to the new subject, rewrite the alt text, and keep them even when the subject is not an exact match: a dusk road can stand for any commute, a workshop for any service page, a kiosk at night for any charging point. Use the user's own photographs whenever they have them, and check that they share one grade.

## Generating pictures

Only when an image tool is available in this session and the user wants new pictures. Make them **in the same turn**, one at a time, confirm each file exists in `images/` before the page refers to it, and never hand image work to a background job or a sub-agent. Prompts follow one pattern:

> Soft [morning or evening] photograph of [everyday street subject], warm highlights and cool shadows, low contrast, gentle film grain, shallow depth of field, calm sky or wall in the top third, people small or from behind, no text, no logos, no number plates, [ratio].

Subjects that fit: a cycle lane after rain, a corner café at opening time, a school gate in the morning, a rooftop car park at dusk, a delivery rider's helmet on a seat, a charging kiosk under a canopy.

For the product, generate on a plain light ground, the same angle for every model in a set: "[Side view or three-quarter front view] of a [colour] electric scooter, rounded body, plain light background, soft ground shadow, no logo, no text, studio light, 3:2".

## Without an image tool

Keep the bundled stand-ins and the drawn product. If a slot truly has no fitting picture, use a neutral placeholder: a block in `--tile` with the same ratio and corners, and a short caption saying what photograph belongs there. Never hotlink stock sites or search results, and never leave a broken image.

Before delivering, confirm that every file the page refers to exists.

## The drawn product, icons and the mark

- `#scooter-city`, `#scooter-sport` and `#scooter-tour` are side-view symbols on a 640 by 420 grid that share one `#wheel`. Each model names its body in `MODELS`; the body takes `currentColor`, so `COLOURS` recolours it through palette tokens, while wheels, seat and trim stay fixed greys. For another product draw new symbols the same way (soft rounded shapes, one body colour, one angle for the whole set, ground shadow) instead of tracing a real model.
- `#kiosk` is the drawn swap station used on the network page and map.
- Icons are inline SVG `<symbol>`s on a 24px grid with a 1.7 stroke, round caps and joins, in `currentColor`. Help tiles tint them orange, lime, violet or blue.
- The sample logo is a lowercase wordmark with a cyan dot, and the mark in `assets/illustrations/mark.svg` (also the favicon) is a blue circle with a white line letter. Replace both with the user's logo or a simple mark of their own, never a real company's emblem. `assets/illustrations/og.svg` is the share image: rebuild it with the new name and tagline.
