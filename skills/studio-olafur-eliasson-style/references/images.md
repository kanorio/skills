# Pictures and images

Photographs of the work carry this style. The page around them is white and quiet so the pictures can hold every colour, and every home picture is shown at the same width, so each one has to read at a glance at that size.

## The photographic language

- **Subject:** the work in its place, with people in it for scale whenever the work is meant to be entered or stood in front of. Installation views first, details second, studio and process third.
- **Light:** the work's own light. Exhibition photographs are taken in the light the work makes (a hall of coloured kites in its daylight, a dark room left dark); studio pictures in soft daylight.
- **Colour:** true to the work. No filters, no shared grade forced on the set: the variety of colour from picture to picture is part of the look, and the white page holds it together.
- **Composition:** wide and calm, level horizons, the work in the middle third so a covered corner never hides it. People seen from behind or in profile, small in the frame, never posing.
- **Credits:** every exhibition photograph names its photographer in the caption ("photo: …") or under the picture on a detail page ("Photo: …").
- **Never:** text, logos or watermarks in pictures; mock-ups; renderings passed off as photographs; stock photos; rounded corners, frames or shadows added in CSS.

## Slots and ratios

| Role | Ratio | Source size | Where | Notes |
|---|---|---|---|---|
| Home post | any, 3:2 is common | 1600 on the long side | `.drift .pic` | Every post is the same width; tall pictures make tall bands, which is fine. Keep the subject central. |
| Index tile | any | the installation view | `.tile .ph img` | Shown at its own proportions; bottoms align in each row. Mix landscape and portrait. |
| Detail page | any | 2400 on the long side | `.frame img`, `.thumbs img` | Six to twelve per work: the whole work, other angles, details, the making. Shown whole, up to the height of the screen. |
| Text tile | any | 1600 | `#texts .ph img` | A photograph of the printed page, spread or cover. |
| Text figure | any | 1600 wide | `.post .fig` | Steps out to the right edge of the column. |
| The object | transparent | SVG or PNG with alpha | `.object` | One cut-out thing: folded paper, a stone, a spool, a seed pod, a tool. |
| Open Graph | 1200 x 630 | 1200 x 630 | `og:image` | White, the wordmark and one picture. Export as PNG for production. |

Every `<img>` has `alt`, `width` and `height`. Alt text says what is in the picture ("Rows of terracotta vessels on a grey rooftop in the rain"), not what it means. Do not add `loading="lazy"` or `decoding="async"` in a single-file delivery (the pictures are embedded anyway, and full-page captures skip lazy pictures); on a deployed site, lazy-load pictures below the first screen. Export WebP or AVIF under 300 KB each.

## The sample pictures

`assets/images/*.webp` are rendered stand-ins drawn for this skill (paper kites in a hall seen from seven angles and at the workbench, a room of indigo cloths, a woven band on a staircase in seasonal colours, a folded paper pavilion, a dye garden, clay vessels on a roof, a rope net in a wood, threads across a river, an embroidered map, a sample table, a weaving room, an open book, a printed page, a booklet cover, and details of indigo cloth, a weave and a rain bowl). `assets/illustrations/paper.svg` is the floating object. They are original and free to use, but they are placeholders: replace them with the user's own photographs before launch and list every remaining placeholder in your reply.

## Generating pictures

Only when the user has no photographs yet and asks for stand-ins. Keep one base prompt and change only the subject:

> Documentary installation photograph of [subject], shot in the light the work makes, wide and level, people small in the frame seen from behind, true colours, no filters, no text, no logos.

Generate at the source size, crop to the slot, and label them as stand-ins in your reply: an artist's portfolio must end up showing the real work.

## Without an image tool

Keep the template's stand-ins, or make new ones the same way: a few soft shapes and gradients drawn as SVG and exported to WebP, one subject, saved as files in `images/` and referenced with `<img>` like photographs so they can be swapped later. List every placeholder, slot by slot, in your reply.

Never hotlink stock photos, and never use photographs, artworks or logos from a real artist, museum or brand unless the user supplies them with permission.

## Wordmark and favicon

- The wordmark is live text: the name in the serif at 19px (`.brand`). If the user has a lettered logo, put its SVG inside `.brand` at about 20px tall.
- The favicon (`illustrations/mark.svg`) is a white square with a half-filled circle. Keep it that simple, or use one shape taken from the user's own work.
