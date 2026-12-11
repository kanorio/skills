# Images

Two picture languages share the page, and each has its own job.

1. **Photographs of people at work.** Natural light, warm grade, shallow depth of field, a little grain. Wide shots keep hands, tools and the thing being made in focus. The circle crops on marketing pages show one person at work with their face visible, mid-task and at ease: the user's own photographs of their team, or generated or drawn fictional people like the bundled `cook.webp` and `barista.webp`. Never stock photographs of real, identifiable people, never text or logos in frame.
2. **Flat people illustrations.** Simple geometric shapes, muted earth colours (terracotta, mustard, sage, slate blue, cream), no outlines, faces reduced to a few shapes or left out, no gradients. People are always doing something with an object (a bench, a machine, a tablet). Used for the home hero, the strip above the footer, feature spots and empty states.

Avatars are flat busts in circles (the `av-*` symbols). Organisations are square logo tiles (the `lg-*` symbols). Neither is a photograph.

## Slots and ratios

| Slot | Shape | Ratio | Template file |
|---|---|---|---|
| Home hero | flat illustration, no frame | 9:7 | `illustrations/hero.svg` |
| Home strip | flat illustration, full width | 24:5 | `illustrations/team.svg` |
| Home "who is it for" | circle crop, a person at work | 1:1 | `images/cook.webp` |
| Learning hero | large circle crop, a person at work, bleeding below the band | 1:1 | `images/barista.webp` |
| Plans hero, quote photo | 16px rounded | 5:4 | `images/espresso.webp`, `images/terrace.webp` |
| Solution hero | 16px rounded | about 1:1 | `images/pass.webp` |
| Organisation cover | 8px top corners | 4:1 (3:1 on phones) | `images/dining.webp` |
| Post image | square, full card width | 16:9 | `images/bread.webp` |
| Course and resource thumbnails | 4 to 8px corners | 16:9 | any of the above |
| Certificates feature | flat illustration | 4:3 | `illustrations/cert.svg` |

Every file is written once in the page (`src` plus `data-key`); repeats use `data-img="<key>"` and the script copies the source, so the single-file build embeds each picture once.

## Default: reuse the bundled pictures

Keep the files in `assets/images/` and `assets/illustrations/` unless the user supplies their own. Rename them, rewrite the `alt` text and captions for the new brief, and swap which picture sits in which slot. A picture that does not quite match the subject is acceptable; an empty slot is not.

If you do make new pictures, do it in the same turn: generate or draw them, confirm each file exists, then reference it. Never hand image work to a background job or a sub-agent. If you cannot make a picture, use a neutral block in `var(--surface2)` with a short caption, and say so in your reply. Before handing over, check that every referenced file exists.

## Prompts (when an image tool is available)

- Portrait for a circle crop: "Warm natural-light photograph of a fictional [cook / barista / sommelier] at work, face visible and relaxed, [plating at the pass / pouring milk into a cup / opening a bottle], chest-up, subject centred for a circle crop, background soft and out of focus, slight film grain, muted warm grade, no text, no logos."
- Wide photograph: "Close, warm, natural-light photograph of [hands or a tool at work: plating at a restaurant pass / shaping dough / pouring espresso], shallow depth of field, people in the background soft, slight film grain, muted warm grade, no text, no logos."
- Illustration: "Flat vector illustration, simple geometric shapes, muted terracotta, mustard, sage and slate blue on cream, a person without facial features [doing the task] at [a bench / a counter / a desk], no outlines, no gradients, plenty of empty space around the figure."

## Without an image tool

Draw scenes in SVG with soft gradients, blurred background shapes and a grain filter, the way the bundled pictures were made, or keep the bundled files. Do not hotlink stock libraries or copy pictures from other sites.
