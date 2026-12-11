# Motion

Motion in this style is short and mechanical, like a game menu: things switch, slide and press, they do not float. Nothing bounces, nothing eases in slowly, and no picture moves on its own except the hero carousel, which the visitor can pause.

## Timing

| Token | Value | Use |
|---|---|---|
| `--dur-fast` | 120ms | button colour and press, FAQ chevron, hover frames |
| `--dur-base` | 240ms | view change fade, slide-in menu, toast |
| `--dur-slow` | 480ms | the hero picture settling when a slide changes |
| `--ease` | `cubic-bezier(0.2, 0.8, 0.2, 1)` | everything except the trailer progress bar (linear) |

## What moves

- **Buttons:** on hover the face lightens one step; on press the button moves down one pixel and the bevel flips, like a key going down. No scale, no glow.
- **Cards:** on hover the frame turns light green. Pictures do not zoom.
- **Hero carousel:** slides change every 7 seconds while the page is visible; the new picture settles from 103 percent with a short fade (`settle`). The thumbnails and the pause button (`[data-motion]`, "Pause animations") stop it, and the pause adds `still-motion` to the root, which stops every animation on the page.
- **Views:** a 240ms fade when the route changes (`view-in`), as keyframes so it plays on the first load too.
- **Slide-in menu:** the panel slides in from the left (`slide-in`); Escape, the close button and a click outside close it.
- **Trailers:** the progress bar under the playing trailer fills linearly over 20 seconds; it is a stand-in for a real video player.
- **Toast and back to top:** the toast rises 16px into place; the back-to-top square fades in after the first screen.
- **Shelves:** the arrow buttons scroll one page of cards with smooth scrolling; touch scrolling snaps card by card.

## Fallbacks

- `prefers-reduced-motion: reduce` cuts every animation and transition to almost nothing, stops smooth scrolling and stops the carousel's autoplay; slides still change from the thumbnails.
- Without JavaScript nothing moves: the first hero slide and every view show as plain content.
- Entrances use `@keyframes`, never a transition triggered by a class added on load (that transition does not play).
- Do not add parallax, scroll-linked effects, `background-attachment: fixed`, particle effects or looping background animation. A real game trailer goes in the trailer frame, muted, with controls and no autoplay.
