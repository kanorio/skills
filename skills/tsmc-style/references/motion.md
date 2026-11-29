# Motion

Motion in this style is a slow presentation, not a performance. The renders slide past one at a time, the headline settles in once per slide, and everything else answers a pointer with a small, quick change. Nothing bounces, floats, loops on its own outside the hero, or follows the cursor.

## Tokens

| Token | Value | Use |
|---|---|---|
| `--dur-fast` | 150ms | hover colours, chevron nudges, chip and row states |
| `--dur-base` | 280ms | the red bar under nav links and tabs, the accordion chevron, the drawer and search panel opening |
| `--dur-slow` | 600ms | the hero headline entrance, card render zoom, chart bars growing |
| `--ease` | cubic-bezier(0.25, 0.1, 0.25, 1) | everything: a soft start and a calm stop |

## What moves

| Element | Effect | Trigger |
|---|---|---|
| Render carousel | slides scroll horizontally (smooth scroll on a scroll-snap track), every 7 seconds | timer; pauses on hover, on focus, when the tab is hidden, when the view is not shown, and with the pause button |
| Hero copy (`.slide.on .hero-copy > *`) | fades in and rises 18px, 90ms apart | each time a slide becomes current, as keyframes |
| Highlight cards | scroll by a page | the edge arrow, the markers or a swipe |
| Slide markers | the current one turns into the long red pill | slide change |
| Card and tile renders | scale to 1.04 inside their frame | hover |
| Chevrons after "Learn more", band headings, portals and tiles | move 4px right | hover |
| Nav links and tabs | a 5px red bar grows from the centre (`scaleX`) | hover, current page, selected tab |
| Node detail panel | rises 18px while fading in, under the clicked card's row | opening a node card |
| Read more | the faded block opens to full height | the Read more + pill |
| Footer rows (phones) | the chevron turns and the links open | tapping a column name |
| Share rail | back to top scrolls smoothly; a small "Link copied" note appears for two seconds | the rail buttons |
| Drawer and search panel | slide in 40px or rise 18px while fading in | opening |
| Chart bars | grow from the baseline (`scaleY`) | drawing a year |
| Accordion chevron | turns 180 degrees | open |

Entrances use `@keyframes`, never transitions on a class added at load: a class added in the first frame never transitions. No parallax, no scroll-linked reveals, no counters that tick up, no video backgrounds.

## Fallbacks

- Without JavaScript the hero and the highlights are plain horizontal scroll-snap rows that people can swipe or scroll; every slide's text is in the markup. Markers, the pause button and the edge arrow only appear once the script runs.
- The slideshow never starts on its own with `prefers-reduced-motion: reduce`; the pause button then shows "Play". Reduced motion also removes every animation and transition and stops the render zoom.
- Animate only `opacity` and `transform`. Colour changes on hover are the only exception.
