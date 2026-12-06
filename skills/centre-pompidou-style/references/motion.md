# Motion

Motion is quiet and functional, like a programme being turned to the next page. Nothing moves for decoration except the venue line under the hero.

## Durations and easing

| Token | Value | Use |
|---|---|---|
| `--fast` | 150ms | chip and button colour, dropdown arrow |
| `--base` | 260ms | view fade, menu rise, artwork zoom |
| `--slow` | 520ms | picture scale on card hover |
| `--ease` | `cubic-bezier(0.2, 0.7, 0.2, 1)` | everything |

## What moves

- **View change.** The new view fades in over `--base`. The page scrolls to the top, or to the `?at=` target.
- **Venue ticker.** The line under the hero steps through the venues every three seconds (`steps(1)`, no sliding), so it reads as a changing caption rather than an animation.
- **Card hover.** Pictures in tall cards and the mosaic scale to 103% over `--slow`; card titles underline. Event cards only underline the title.
- **Dropdowns.** Open on click (`<details>`), the arrow turns 180 degrees; a click outside or Escape closes them.
- **Phone menu.** Rises 10px and fades in over `--base`; Escape or the close button closes it and returns focus to the menu button.
- **Rail arrow.** Scrolls the rail by 460px (about two cards), smoothly unless reduced motion is set.
- **Artwork zoom.** The picture scales to 135% inside its frame over `--base`; the button toggles back.
- **Forms.** No animation: errors appear under fields and the success message replaces the form at once and takes focus.

## Fallbacks

- **Without JavaScript.** Every view shows in order, the first venue line of the ticker shows, dropdown panels open on click (they are `<details>`), and all links still point at sections.
- **Reduced motion.** `prefers-reduced-motion: reduce` removes every animation and transition, stops the ticker on its first line and makes in-page scrolling instant.
- **Sandboxed frame.** Routing works from state when the frame refuses URL changes; nothing depends on scroll events.
