# Pictures and images

## The visual language

Three kinds of picture, never mixed inside one block:

1. **Photographs of the physical world**, full bleed or full container width: ports at dusk, wind farms over a grey sea, solar fields, rail yards at night, hospital wards, an empty meeting room at dusk over a harbour. Real places, real light, no people posing for the camera, no screens glowing with fake dashboards. Colour is natural but muted; dusk, night and overcast skies suit the charcoal pages best. Photographs are never rounded and never framed.
2. **Line drawings on charcoal**, thin 1px white strokes, no fills: side elevations of aircraft, ships and trains, a row of turbines, an isometric building or network. Each drawing has one to three small labels joined by a hairline (a leader or an underline). They live in the featured panel, the platform tabs and anywhere a product needs explaining without a screenshot.
3. **Typographic posters** where no photograph exists: a flat coloured field with a mono meta line under a hairline, a short title and one geometric motif (dots, concentric rings or stacked bars) in a corner. Posts, explainer parts and some stories use them.

The product itself appears as an HTML mock (the tilted console and the light screen stills on the platform page), never as a screenshot pasted in. The contact page carries `images/globe.svg`: two hemispheres drawn with a 1px graticule, land as a field of dots and one ringed dot per office. Regenerate it for the user's own offices, or move the dots; it is inverted in the dark theme.

## Slots and ratios

| Slot | Ratio | Where |
|---|---|---|
| Hero | fills the screen, cropped with `object-fit: cover` | front page |
| Wide media (`.media`) | 16:7, 4:3 on phones | industry, story, impact, about and contact heads |
| Photo and card (`.duo`) | 3:2 | front page |
| Card picture (`.card img`) | 4:3 | story grid, impact spotlight |
| Poster (`.poster`) | 4:3; `.big` 16:10; `.wide` 21:9 | post cards, explainer series, featured post |
| Line drawing | its own viewBox, scaled to the column | panel, platform tabs |
| Office globes (`.globe`) | 1600 by 760, two hemispheres | contact, under the offices |

Every `<img>` carries `alt`, `width` and `height`. Decorative words laid over photographs (`.overword`) are `aria-hidden`.

## Drawing new line drawings

Add a `<symbol>` to the sprite at the top of the body with a viewBox sized to the object (a side elevation is about 4:1, an isometric block about 3:2), draw with paths only, and reference it with `<svg class="d" viewBox="0 0 400 100"><use href="#id"/></svg>` (the same viewBox as the symbol) so it takes `stroke: currentColor` at 1px. Keep the level of detail of an engineering sketch: outline, windows or containers as repeated rectangles, wheels as circles, one baseline. Add the labels in HTML (`.lbl`), not inside the SVG, so they use the caption font and translate. Draw systems, machines and buildings only: no weapons, no vehicles of war, no people being watched.

## Prompts for an image tool

Use these when the user has no photographs and an image tool is available. Generate at 16:9 or wider, then crop.

- "Container cranes on a quiet quay at dusk, long exposure, deep blue sky with a warm band at the horizon, a few lights on, no people, documentary photograph, muted colour"
- "Offshore wind turbines in a grey sea under an overcast sky, wide angle, calm water, documentary photograph"
- "A rail yard at night with wet tracks converging to the horizon under sodium lamps, no trains moving, documentary photograph"
- "A quiet hospital corridor with natural light and beds along one side, no faces visible, clean and calm, documentary photograph"
- "Rows of solar panels in a field at sunset, low sun behind clouds, wide angle, documentary photograph"

Avoid: blue holograms, glowing data overlays, people pointing at screens, robots, maps with targets, anything military.

## Without an image tool

The sample scenes in `assets/images` are flat SVG drawings in the same muted palette and can stay as placeholders; tell the user which slots still need real photographs. Where even a placeholder would mislead (a named customer's site, a real office), use a poster: pick a colour from `COLOR`, a motif, and write the place or subject as its title.
