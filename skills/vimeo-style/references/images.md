# Images

## The language

Every picture is a still from a film: wide 16:9 frames, one clear subject, a cinematic grade with cool blue-grey shadows and warm practical light (a lamp, a low sun, an oven, a stage spot). Think of one cinematographer shooting every project, so the grid looks like one reel. Frames have room at the bottom for the player bar and on the top-left for the title chip.

The template ships flat vector stills drawn in that grade (`assets/images/*.svg`, 320 by 180 view box): a workshop under a lamp, a lake at dawn, a bakery before sunrise, a night market under string lights, a pottery wheel in daylight, a harbour with a lifeboat, a conference stage, a lamp on a turntable and a studio set. Replace them with the user's own stills or with new pictures in the same language.

## Slots and crops

| Slot | Ratio | Notes |
|---|---|---|
| Video stage (home, project) | 16:7 on desktop, 4:3 on phones, from a 16:9 source | Keep the subject in the middle third; the bottom 70px sits under the player bar, the top-left under the title chip. |
| Panel still (`.shot`) | 16:10 | Inside a grey panel with a small player bar over its bottom edge. |
| Thumbnail (`.card .thumb`) | 16:9 | The duration tag covers the bottom-right corner, the badge the top-left. |
| Work banner collage (`.collage`) | 16:10 tiles from 16:9 sources | Ten tiles from the work itself, tilted -11 degrees under a dark gradient; any still works because they are small and dimmed. |
| Quote picture (`.qmedia`) | 5:6, from a 16:9 source | Shown in black and white by CSS; the frosted quote covers the lower third. |
| About still, article picture | 16:7 or 16:8 | Wide establishing frames. |
| Open Graph image (`illustrations/og.svg`) | 1200 by 630 | The brand on the page color over a rounded stage. |

The real video for a stage or a card is a still from that video (a frame, not a designed poster). One still per project is enough: the same file serves the card, the stage and the chapters, unless the user has frames for each chapter.

## Prompts

When an image tool is available, generate stills with one prompt shape and change only the subject:

> Film still, 16:9, cinematic color grade with cool blue-grey shadows and warm practical light, shallow depth of field, natural composition with the subject in the middle third and empty space at the bottom of the frame, no text, no logos, no watermark. Subject: {a baker shaping loaves at a steel bench before sunrise, an oven glowing behind}.

For people, prefer hands, backs and silhouettes at work, or ask the user for their own photographs with permission; do not generate recognizable faces of real people.

## Without an image tool

Draw flat vector stills like the template's: a two- or three-stop gradient for the light, two or three layers of simple shapes for the setting, one subject silhouette, one radial glow for the light source. Keep each file under 3 KB, use a `viewBox` of 320 by 180, and write every path in full in the page (`"images/name.svg"`) so `scripts/inline.mjs` can embed it. Never hot-link stock photos or frames from other sites.
