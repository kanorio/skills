# Images

## Workflow (read first)

1. **Default: keep the template's pictures.** Every picture in the template is CSS: a gradient field (`.glow` with `--g-sky`, `--g-tide`, `--g-apricot`, `--g-meadow` or `--g-dusk`; sky is the default on feature, safety and download pages, the violet mixes lead on Buildings) holding a white interface chip, menu card, window or phone mock. Change the chip's text and icon to the user's product and keep the field. This works for any subject, even when it is not a perfect match.
2. **User screenshots** go inside the existing `.win` or `.phone` frame, or sit on a gradient field the way the chips do. Crop to the frame; never stretch.
3. **Photographs** only when the user supplies them or asks for them (team, places, customers). Put them in the same rounded squares (24 px radius) at the ratios below, one per slot.
4. **New pictures in the same turn.** If you do make a new image file, make it now, confirm the file exists, then reference it. Never hand picture work to a background task or another agent. If you cannot make it, keep the gradient field with a chip and a caption.
5. Before delivering, check that every referenced image file exists.

## Picture language

- Soft light, not illustration: two or three blurred colour glows over a gentle linear base, with a faint brushed streak (`.glow::after`). No hard edges, no shapes, no texture photos.
- One small piece of white interface per picture, centred or anchored to the bottom edge, with a soft shadow: a pill with an icon and two to four words, a four-row menu with one row highlighted and a cursor, a two-line card.
- The interface inside pictures is always white with near-black text, in both themes.
- Neighbouring pictures use different fields; a page uses at most three.
- Swatch walls (the library) are flat material patterns with a soft top light and a darker foot for the label; swap them for real product or template images when the brief has them.

## Slots and ratios

| Slot | Ratio | Notes |
|---|---|---|
| Feature hero | 1:1, up to 560 px | one large `.chip-ui.chip-xl` centred on `--g-sky` |
| Accordion picture | 1:1 | `.card-ui.steps`: a title row and four menu rows, the highlighted row carries the cursor, on `--g-sky` |
| Rail card foot | full width × 250 px | `.card-ui` anchored bottom |
| Link tiles, department panels | 4:3 | one `.chip-ui` |
| Download blocks | 5:4 | window or phone mock |
| Testimonial band | free height | dark translucent quote card on `--g-dusk` |
| Safety collage | 3:4, 4:5, 4:3, 1:1 | gradient squares with toggle chips |
| Library tiles | 4:5 | label pill bottom left |

## Prompts for optional photographs

When the user wants photographs and you have an image tool: "Soft natural light, shallow depth of field, calm everyday scene of [subject], muted colours with one warm accent, no faces looking at the camera, no logos or readable text, generous empty space, square crop." Place the result in a `.glow`-sized rounded square and keep a chip on top if it explains the product.

## Without an image tool

Use the gradient fields. They are part of the style, not a placeholder.
