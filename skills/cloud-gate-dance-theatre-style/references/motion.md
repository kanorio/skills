# Motion

Motion is slow and theatrical where pictures change, and quick everywhere else. Nothing bounces, nothing reveals on scroll.

## Durations and easing

| Token | Value | Used for |
|---|---|---|
| `--motion-fast` | 160ms | Button fills, link colour, tab underlines. |
| `--motion-base` | 360ms | The drawer sliding in, the veil fading, the line beside a house word, the accordion plus turning. |
| `--motion-slow` | 1200ms | Crossfades between slides on the entrance and the company slideshow. |
| `--ease` | `cubic-bezier(0.25, 0.1, 0.25, 1)` | Everything. |

## What moves

- **Entrance and company slideshows.** Slides crossfade over 1.2 seconds every 7 and 6.5 seconds. They pause while the pointer or focus is inside, while the tab is hidden and while the view is not shown; a dot jumps straight to its slide and restarts the timer.
- **House words.** A 1px line draws down beside the current house word, and beside any word on hover or focus.
- **Drawer.** The panel slides in from the right over 360ms while the black veil fades in. Closing is instant.
- **Rails, picture strip and banner carousel.** Arrow buttons scroll smoothly by half a rail or one slide; touch and trackpads scroll natively with snap points.
- **Seat bar.** Appears at the top of the event page once the side button has scrolled out of view, without animation.
- **Accordions and the programme note.** The plus turns into a cross; the content opens without a height animation.
- **Back to top.** In-page jumps and the back-to-top button scroll smoothly.

## Fallbacks

- **Reduced motion.** Slideshows do not advance on their own (the dots still work), every transition and animation drops to 1ms, and in-page scrolling is instant.
- **Without JavaScript.** Every view shows in order; the first slide of each slideshow and the first poster stay visible, the others are hidden by CSS, and the rails scroll natively.
- **Hidden tabs and other views.** Timers check `document.hidden` and whether the slideshow is on screen before they advance.
