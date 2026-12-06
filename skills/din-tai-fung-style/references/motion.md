# Motion

Motion is ink settling into paper: slow, soft and once. A drop blooms while the page loads, the hero's film plays or its pictures cross-fade slowly until paused, the inscription writes itself down its columns when you reach it, and sections fade up as you reach them. Apart from the hero, nothing loops and nothing moves on its own.

## Tokens

| Token | Value | Use |
|---|---|---|
| `--dur-fast` | 300ms | chip and link colour, pin scale |
| `--dur-base` | 900ms | button fill, link rule growth, the lift on the chosen dish, the tag shortening on scroll, the menu sheet, panel fades |
| `--dur-slow` | 1800ms | reveals and the hero copy |
| `--ease` | cubic-bezier(0.25, 0.1, 0.25, 1) | everything |

## What moves

| Element | Effect | Trigger |
|---|---|---|
| Loader (`.loader`) | an ink drop blooms from a point and fades; a brush circle draws itself around it; the wordmark fades in; the sheet fades away at 1.5s | first view of a visit only (`sessionStorage`), never with reduced motion |
| Hero media | the film plays muted; pictures cross-fade over 1.8s every eight seconds; the ink slides blur into focus over 2.8s (`bleed`) after the loader (`--intro`) | page load; the pause button stops it, the dots pick a picture; with reduced motion it starts paused |
| Inscription columns | revealed top to bottom like a brush writing (`write`, clip-path), the second column 0.5s later; the vertical gloss and seal fade in last | entering the viewport |
| Wash band and ink at the edges | fade in; the band's ink comes out of a blur | entering the viewport |
| Dish reel | dishes slide along the arc and grow or shrink over 900ms; the count and caption update | the arrows, arrow keys on them, or a click on a dish |
| Flow diamonds | each diamond fills with gold and empties again, 0.8s apart | the diamond button on the film band |
| Lotus | fades in slowly | entering the viewport |
| `.reveal` blocks | rise 12px and fade, once, staggered with `--i` | entering the viewport |
| Dish selector | the chosen dish lifts 6px and gains a gold ring; the count updates; the panel fades in | click or arrow keys |
| Buttons | gold fills in over 900ms | hover |
| Text links | the trailing rule grows from 28 to 48px | hover |
| Menu sheet | fades in | open |

No parallax, no auto-advancing carousels other than the pausable hero, no drifting clouds, no cursor effects, no scroll-jacking, no sound.

## Why keyframes

Entrance effects use keyframe animations, not transitions on a class added at load: a transition does not run when the class arrives in the same frame as the first paint, and keyframes replay each time a hidden view is shown again. Animate only `opacity`, `transform`, `filter` on images and `clip-path` on the inscription (and the fill of a lit diamond). Never animate `filter` on an element that also carries `--wash`: the wash sits on the wrapper (`.wash`), the blur on the image inside. In the hero it is the other way round: the wash sits on each ink image and the blur runs on the `.slide` (with `backwards` fill, so the cross-fade still works).

## Fallbacks

- Without JavaScript the loader never shows, every view is visible in order, every dish panel and course shows, and reveals hide nothing.
- A timer marks every `.reveal` as revealed after 2.5 seconds, in case the observer never fires (sandboxed frames, print, full-page screenshots), and the loader is removed after 2.6 seconds whatever happens.
- `prefers-reduced-motion: reduce` removes the loader, every animation and transition, and shows reveals immediately; the page simply appears.
