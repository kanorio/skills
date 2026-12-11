# Images

## Workflow (read first)

- **Default: reuse the template's picture files.** Rename them, rewrite `alt` and captions, and use them even when the subject does not quite match the new posts. Do not re-render or redraw them. In your reply, list them as stand-ins to replace with the community's own pictures before launch.
- **A new image** (a screenshot of the real app, a map, a team photo the user supplies) only when the page cannot work without it, made in the same turn: write the file, confirm it exists, then reference it. Never hand picture work to a background task or subagent, and never reference a file that does not exist yet.
- **If it cannot be made**, drop the picture: a post without pictures is normal in a forum, and the company pages keep working with a `--band` block in place of a photo.
- **Before handing over**, check that every `images/` path in the page exists.

## Picture language

Pictures look like what members post from their phones: everyday, close, warm and a little imperfect. A bowl on a counter, a market at night, a ferry at dusk, a bike in a stairwell, plants on a sill, rain on a window, a rented room, a cat in the sun. Natural light or practical light (lamps, stalls, windows), shallow depth of field, slightly warm colour, no staging. People appear only on the company pages, seen from behind or out of focus at a distance, never as recognisable faces. No text, signs or logos that can be read.

Board avatars, reaction badges, the logo and the board banners are not pictures: they are inline SVG drawn in the template and change with the brand.

## Slots and ratios

| Slot | Where | Ratio | Shown at |
|---|---|---|---|
| Post pictures | the row under a list post | 4:3 | 148px tall, one to three in a row |
| Side thumbnail | search and topic results | square crop | 84px (72px on phones) |
| Small thumbnail | pinned cards, More from the board | square crop | 48px |
| Post figure | inside the post body | 4:3 | up to 608px wide |
| Sponsored card | right rail | 6:5 crop | 296px wide, text on a dark gradient |
| Partner row | right rail list | 16:9 crop | 112 by 64px |
| Sponsored pair | under the post | 16:9 crop | half the column |
| About hero | full-bleed photo | 16:9 | full width, up to 86vh, dark gradient from the left |
| Product and news pictures | about | 16:10 and tall crops | half the wrap; news cards 380px tall |
| Careers wide photo | under the title | 2.16:1 | full width |
| Reason pictures | careers | 4:3 | half the wrap |

The template ships twelve 720 by 540 pictures for posts and slots, a 1440 by 810 office, a 1280 by 600 team table and a 720 by 480 wall of notes, about 0.37 MB in all.

## Embed each picture once

Each picture path is written once: as the `src` of its first `<img>` in the markup, or in the `IMAGES` map for pictures that only appear in lists built by the script. Every other use carries the same `data-img` key and no `src`; the script copies the source at start-up and when it builds lists. Alt text for list pictures lives in `PIC`. This keeps one copy of each picture in a single-file build, which comes to about 0.7 MB for this template.

## Prompts

Use these when an image tool is available; keep the phone-camera look the same across a set and vary subject and light.

- Food or object: "Casual phone photo of [a bowl of noodles / keys on a café table / a latte] seen from slightly above, warm natural light, shallow depth of field, real and slightly messy, no people, no readable text, 4:3."
- Place: "Casual phone photo of [a night market / a ferry crossing a harbour / a quiet street] at [dusk / night / after rain], practical lights, slight grain, no recognisable faces, no readable signs, 4:3."
- Interior: "Casual phone photo of [a small rented room / a desk by a window / plants on a sill] in soft daylight, eye level, lived-in, no people, no readable text, 4:3."
- Company: "Bright photo of [an open office with long tables / a team around a table] with people seen from behind or out of focus, daylight, calm, no faces, no logos, 16:9."

## Without an image tool

Keep the template's stand-ins as described under Workflow and tell the user they are placeholders for real pictures. Do not swap them for flat illustrations, stock icons or emoji. Never hotlink pictures from other sites, and never use members' real photos without their permission.
