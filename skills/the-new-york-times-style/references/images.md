# Pictures and images

The interface is black, white and grey; photographs bring the color, the place and the proof. On a news page every picture must show what the story says, and every picture carries a credit.

## Workflow (read first)

- **Default: reuse the template's picture files.** Rename them, rewrite `alt`, captions and credits, and use them even when the subject does not quite match the new stories. In your reply, list them as stand-ins to replace with the paper's own photographs before launch.
- **Making new pictures is optional and has a hard limit.** If you do make them, do it in the same turn, check that each file exists before you write it into the page, and never hand the work to a background job or another agent. If a picture cannot be made, use a neutral grey block (`--surface-2`) with a caption instead.
- **Before delivery, check every referenced picture file exists** and every `data-pic` key has a source: an `<img>` with that key and a `src` in the markup, or an entry in `<template id="pics">`.
- Never hotlink stock photos or pictures from other sites. Real photographs need the photographer's name in the credit.

## The visual language

One picture desk, one way of seeing:

- **Documentary news photography** at eye level in available light: overcast daylight, dusk, fog, streetlights, a lamp in a window. Places and things that carry the story (a reservoir at low water, a bridge, a market at night, a frosted orchard, a harbour at blue hour, an empty stage).
- **Color** natural and slightly muted, with one warm light where there is one. Alternate warm and cool, light and dark across a row so neighbouring pictures never share a tone.
- **People** small in the frame, from behind or far away, doing what the story is about. The stand-ins contain no people at all; the paper's real photographs follow its own consent rules.
- **Never** posed stock handshakes, staged smiles, text or logos in the picture, frames, rounded corners, drop shadows, filters across every picture, or a picture that suggests a different event.

## Slots and ratios

| Role | Ratio | Source size | Where |
|---|---|---|---|
| Front-page package, section and topic lead | 3:2 | 1440 × 960 | `.pkg figure`, `.lead3` first column |
| Smaller lead, feature, index | 3:2 | 960 × 640 | `.lead3` second column, `.feature`, `.index` |
| Five-up rows, stream, related, inset | 1:1 (cropped by CSS) | 960 × 640 source | `.tile`, `.feed .thumb`, `.related`, `.inset` |
| Article picture | 3:2 | 1440 × 960 | `.art-fig`, with caption left and credit right |
| Video player and cards | 16:9 player, 2:3 cards (cropped) | 1600 × 900 or 960 × 640 | `.player`, `.vcard` |
| Magazine hero and entries | full-bleed 16:9, entries 3:2 | 1600 × 900 | `.mag-hero`, `.entry` |
| House advertisement | 16:9 | 1600 × 900 | `.adslot` |
| About | full-bleed, darkened at the bottom by `--scrim` | 1600 × 900 | `.owners` (calm, darker lower half so white text reads) |
| People | none | none | `.avatar` initials; real portraits only when supplied |

The thirteen stand-ins are WebP files of about 330 KB together, 960 to 1600px wide. Each file is embedded once: give its first visible `<img>` the `src` (the front page then shows its pictures without JavaScript), list pictures that only the script places in `<template id="pics">`, and use `data-pic` alone everywhere else. Every `<img>` has `width`, `height` and an `alt` that describes the scene (thumbnails that repeat a linked headline use `alt=""`). Do not use `loading="lazy"` in the single file.

## Prompts (only if you make new pictures)

- Place: "Documentary news photograph of [place] in [overcast daylight / fog / dusk], eye level, muted natural color, fine grain, no people, no readable text or logos, 3:2."
- Night: "Documentary photograph of [a harbour, a market, a civic building] at blue hour, real lamps and lit windows, soft reflections, no people, no readable signs, 3:2."
- Object: "Close documentary photograph of [object] in side light on a plain surface, shallow depth of field, muted color, no text, 3:2."
- Stage or interior: "Documentary photograph of an empty [stage, hall, workshop] lit by one practical light, dark surroundings, no people, 16:9."

## Without an image tool

Keep the template's stand-ins as described above. Do not replace them with flat illustrations, icons or gradients; they read as a different kind of publication.
