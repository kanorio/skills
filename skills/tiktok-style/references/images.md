# Images

The interface is black, grey and one red, so the videos bring every color. Each video is a tall picture that has to read at two sizes: full screen in the feed and as a 160px tile in a dense grid, where it is cropped to 3:4.

## The image language

- **Vertical first.** Every picture is 9:16 (1080 by 1920 for photos and frames; the sample files are 540 by 960 WebP). The subject sits in the middle band, between about 30 and 65 percent of the height: the sticker covers the top fifth and the caption and actions cover the bottom third. Tiles show the picture cropped to 3:4 around its centre, so keep the subject there.
- **A real frame from a real table.** The sample posters are photo-like renders of hands-free tabletop scenes: a paper crane on a cutting mat, cuttings in green bottles, a carved block, a mug mended with a gold seam, a stool in a bar clamp, a phone on a small tripod. Warm window or lamp light, a shallow depth of field, real materials (paper, wood grain, glass, rubber, metal), a little grain. Each video has its own surface and light, so the grid reads as a wall of different moments.
- **A paused moment, not a poster.** No lettering, no logos, no faces and no figures: hands and objects only. Titles, steps, counts and handles are HTML on top of the picture, never baked in. Nothing should look like a game screenshot, a toy or a clay model.
- **No other platform's look.** Never draw another app's logo, note mark, two-color glitch edges or interface into a picture.

## Slots and ratios

| Role | Ratio | Template files | Notes |
|---|---|---|---|
| Video poster and tile | 9:16 (tiles crop to 3:4) | one per video in `images/` (`crane.webp`, `pothos.webp`, `mug.webp`…) | The same file is the feed frame, the tile, the watch page frame and its blurred background, the playlist cover and the hashtag cover. Only the tile carries `src`; every other copy has `data-img="<id>"` and is filled by the script, so the single file embeds each picture once. A second video may reuse a picture with its own crop (`.lk`, `--z` zoom, `--o` focus point, `.flip`), but only as a last resort: a reused picture must never show twice in the first two rows of the feed, explore, a hashtag, a profile or a search. Avatars are close crops of the same files (`data-face`). |
| Real video | 9:16 | none (`data-src` on the tile) | MP4 (H.264) or WebM hosted beside the page or on the user's video host; the poster stays the first frame. |
| Course cover | 9:16 | reuses a video picture | Shown at 210px wide (132 on phones). |
| Lesson tiles | 9:16 | none, drawn in CSS | A gradient of the lesson's hue (`--h`) with the number. |
| Avatars | 1:1, shown round | none, initials in CSS | Replace with the creator's own photo in a square crop if the user has one. |
| Favicon and Open Graph | 64px and 1200 by 630 | `illustrations/mark.svg`, `illustrations/og.svg` | Export the Open Graph image as PNG for production; social networks do not render SVG. |

Every `<img>` has `alt` (the tile's `alt` is the video title and is reused as the poster's alt; background copies use `alt=""`), `width` and `height`. The template loads every image eagerly; on a real site with dozens of videos, add `loading="lazy"` to tiles below the first screen.

## Where the pictures come from

Keep the image work bounded:

1. **The user's frames first.** A still from each of their videos, or a photo of the thing being made.
2. **Otherwise keep the posters that ship** in `assets/images/`, reassigned to the closest video, until the user sends their own.
3. **Make a new picture only in the same turn**, with an image tool you can call now. Never hand it to a background job or a subagent. Check that the file exists before the page points at it.
4. **If you cannot**, use a neutral block (the `--surface` grey with the title in the middle) and say in your reply which videos need a frame.

Before you deliver, check that every image the page references exists. Keep the single file at about 0.6 MB: WebP at quality 65 to 75, 540 by 960.

## With an image tool

Ask for: "photograph of [object] on [surface], hands-free tabletop scene, warm side light from a window, shallow depth of field, a little film grain, vertical 9:16, subject in the middle, plain space above and below, no text, no logos, no people, no faces". Ask for real materials and soft shadows; reject anything that looks like a toy, a 3D game or a clay model.

## Photos and real video

When the user supplies frames, photos or video files:

- Crop or export to 9:16 and keep the subject in the middle band, where the 3:4 tile crop will also find it.
- Keep the rounded frames and the top and bottom gradients; do not add borders, filters or drop shadows to pictures.
- Use the user's own videos and frames, never ones from other accounts, and never hot-link images or embed another site's player.
