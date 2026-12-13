# Motion

A market moves only where the hand is. Nothing animates on its own: no autoplaying banners, no parallax, no counters.

| Token | Value | Used for |
|---|---|---|
| `--motion-fast` | 120 ms | button and switch colour, switch knob |
| `--motion-base` | 200 ms | poster dots stretching, FAQ chevron, toast entrance |
| `--motion-slow` | 360 ms | product photo zoom on hover, view fade-in |
| `--ease` | cubic-bezier(0.25, 0.1, 0.25, 1) | everything |

## What moves and why

- **Product photo hover.** The image scales to 1.03 inside its square while the card stays put: the grid feels alive without reshuffling. Poster images scale to 1.04.
- **Buttons.** Background and outline colours shift on hover; no lift, no shadow.
- **Switches.** The knob slides 14 px and the track fills blue.
- **Poster row.** Scrolls natively with snap points; the dot under the centred poster stretches into a dash. Dots scroll smoothly unless reduced motion is on.
- **Views.** A route change fades the new view in over 360 ms with a keyframe (`view-in`), so it plays on first load too.
- **Toast.** Fades in at the bottom centre, stays 2.4 s, then disappears.
- **Sticky bars.** Product tabs, edit tabs and the seller bar stick without animation; their current item updates on scroll.

## Fallbacks

- **No JavaScript.** Every view renders in order with its static content; posters scroll by hand; FAQ answers open natively; script-built rows are hidden instead of empty.
- **Reduced motion.** `prefers-reduced-motion: reduce` turns off every transition and animation, including the hover zoom and view fade, and makes smooth scrolling instant.
- **Script error.** The `js` class is removed, so hidden views show and images fill from their keys.
