# Motion

Motion in this style is calm and product-like: the home window arrives with a little lift, one note breathes, the customer stories advance on their own with a visible rule, and everything else answers the pointer at once. Nothing spins, bounces, counts up or follows the cursor.

## Tokens

| Token | Value | Use |
|---|---|---|
| `--dur-fast` | 140ms | hover colors, the chevron nudge, buttons, tabs, fields |
| `--dur-base` | 260ms | the FAQ chevron, card shadow, the story card swap |
| `--dur-slow` | 560ms | entrances and reveals (the product window takes 800ms) |
| `--ease` | cubic-bezier(0.22, 1, 0.36, 1) | everything: a quick start that settles softly |

## What moves

| Element | Effect | Trigger |
|---|---|---|
| `.enter` (home headline, line, button) | fades in and rises 18px, 90ms apart by `--i` | page load, as keyframes |
| `.app.enter` (the product window) | fades in, rises 28px and scales from 97% over 800ms | page load, once |
| `.note` | bobs 6px, 6s loop, starting after a second | always (stops with reduced motion) |
| `#car` | advances to the next story every 7 seconds; the chosen tab's rule fills over the same 7 seconds | while playing; the pause button stops it |
| `#car-media` | a short fade when another story is chosen | tab or timer |
| `.fab` | rises in 700ms after load | page load, once |
| `.reveal` (home sections) | fades in and rises 18px | entering the viewport, once |
| Chevron links | chevron moves 3px right | hover |
| Outlined cards | gain the floating shadow | hover |
| FAQ chevron | turns 90 degrees to point down | open |

Entrances use `@keyframes`, not transitions on a class added at load: a class added in the same frame as the first paint never transitions. The story carousel is the only thing that changes by itself; it shows a pause button, and with reduced motion it never starts. No parallax, no scroll-linked animation, no typing effects in the product window.

## Fallbacks

- Entrance and reveal styles apply only under the `js` class, so everything is visible without JavaScript, and a start-up error removes the class.
- A timer marks every `.reveal` as revealed after 2.5 seconds, in case the observer never fires (sandboxed frames, print, screenshots).
- `prefers-reduced-motion: reduce` removes every animation and transition, keeps the carousel still and shows hidden reveals at once.
- Animate only `opacity`, `transform` and the width of the carousel rule. Keep loops slow (6 seconds or more) and small (10px or less).
