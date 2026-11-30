# Motion

Motion in this style is small and physical: things lift off the paper by their hard shadow, drawings wobble like hand-drawn animation, stickers pop, and nothing glides, fades through gradients or scrolls by itself.

## Tokens

| Token | Value | Use |
|---|---|---|
| `--dur-fast` | 120ms | button lift and press |
| `--dur-base` | 220ms | tile lift, cut-out nudge, rows opening, toast |
| `--dur-slow` | 480ms | tile reveals, the basket count pop |
| `--ease` | cubic-bezier(0.2, 0.8, 0.2, 1) | reveals, color and position changes |
| `--ease-pop` | cubic-bezier(0.34, 1.56, 0.64, 1) | the count sticker, the plus turning into a cross, the toast, big-link arrows |

## What moves

| Element | Effect | Trigger |
|---|---|---|
| `.reveal` tiles on the home canvas | rise 16px and fade in (keyframes) | entering the viewport, once |
| Tiles | move 2px up and left, shadow grows from 2px to 4px | hover or keyboard focus on the tile link |
| Outlined buttons | lift 1px with a 3px shadow; press pushes them into the page | hover, active |
| Drawings in tiles, cut-outs, stories and the collage | "boil": a two-frame wobble (`steps(2)`) of about 1.4 degrees | while hovered |
| Jump blocks (FAQ) | lift 2px with a soft-ink shadow | hover |
| Topic blocks (contact) | the chosen one lifts with an orange hard shadow | checked |
| Basket count | pops to 1.35 times with a small tilt | an item is added |
| Toast | rises 24px and fades in, leaves after 3.6 seconds | an item is added, a link is copied |
| Rows | the plus rotates 45 degrees | open |
| Big-link arrows | slide 6px right | hover |
| Menu-row triangle | turns 180 degrees | the row is hidden |

Nothing else moves: no ticker, no carousel, no parallax, no scroll-jacking, no cursor effects.

## Fallbacks

- Reveals are keyframe animations that only run under the `js` class, so content is visible without JavaScript; a timer reveals everything after 2.5 seconds in case the observer never fires (sandboxed frames, print, screenshots).
- `prefers-reduced-motion: reduce` sets every duration to 1ms and removes the reveal animation; the boil runs once and stops.
- The boil is only for drawings and photos, never for text.
- Animate only `transform`, `opacity` and `box-shadow` (the toast also toggles `visibility`).
