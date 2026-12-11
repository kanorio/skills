# Motion

Motion here is quiet and functional: the hero carousel cross-fades, a view settles in when it opens, and controls change colour. Nothing slides in from the side, bounces or loops quickly; a service site should never make the visitor wait for an animation.

## Tokens

| Token | Value | Use |
|---|---|---|
| `--motion-fast` | 150ms | button and tab colour, hover states |
| `--motion-base` | 250ms | a view rising into place, route-map and seat-map highlighting |
| `--motion-slow` | 700ms | the carousel cross-fade |
| `--ease` | cubic-bezier(0.25, 0.1, 0.25, 1) | everything |

Slides change every 6 seconds.

## What moves

| Element | Effect | Trigger |
|---|---|---|
| `.slide` | cross-fades (`opacity`) | the timer, a dot |
| `.disc` words | text swaps with the slide | the same |
| `[data-view].is-active` | rises 8px and fades in (keyframes `rise`, so it also plays on first load) | route change |
| `.btn`, `.tab`, `.pill` | background and border colour | hover, selection |
| `.map .line`, `.map .dot` | other networks fade to 12% | network tab |
| `#seatmap .s` | other cabins fade to 18% | seat-map tab |
| `#to-top` | appears after 480px of scrolling | scroll |

## Rules

- The carousel pauses while the pointer is over the hero or focus is inside it, stops when another view is open, and has a visible pause button that switches to play.
- With `prefers-reduced-motion: reduce`, all animation and transition is removed and the carousel starts paused on the first slide; smooth scrolling becomes instant.
- Without JavaScript, the first slide shows, every view is visible in order, and nothing depends on motion to reveal content.
- Accordions and questions open instantly with the native `details` element; do not animate their height.
- No parallax, no scroll-linked effects, no `background-attachment: fixed`.
