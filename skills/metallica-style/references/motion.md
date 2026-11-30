# Motion

Motion in this style is quick and plain: things fade up into place once, pictures move a little under the cursor, rails slide when asked, and everything stops dead. Nothing bounces, drifts in on its own or loops, and nothing advances by itself.

## Tokens

| Token | Value | Use |
|---|---|---|
| `--dur-fast` | 120ms | button inversion, color changes (linear) |
| `--dur-base` | 240ms | nav underlines, toggle icons, the rail progress line, the quick view bar |
| `--dur-slow` | 620ms | reveals and image zoom |
| `--ease` | cubic-bezier(0.12, 0.9, 0.2, 1) | a fast attack and a hard stop, for every movement |

## What moves

| Element | Effect | Trigger |
|---|---|---|
| Picture head copy, the current home slide copy | rises 18px and fades in over 700ms (`@keyframes rise`) | the view opening or the slide changing |
| Home slides | cross-fade over 500ms | the arrows or dots only |
| `.reveal` cards | fade in and rise 24px | entering the viewport, once |
| `.wm` watermark words | slide 6% sideways as the section scrolls through (`animation-timeline: view()`) | scrolling, in browsers that support it |
| Rails | smooth scroll by one view; the progress segment slides | the arrows, or scrolling by hand |
| Buttons, price squares | invert fill and text | hover |
| Nav links | 2px underline grows from the left | hover, current page |
| News, video, product and tile pictures | zoom 4 to 5% inside their frame | hover on the card |
| Quick view bar | fades in over the product picture | hover or focus on the card |
| Toggles | plus icon turns 45 degrees into a cross | open |

No parallax, no auto-playing slides or rails, no animated noise, no count-ups, no flicker effects on text.

## Fallbacks

- Reveal styles only apply under the `js` class, so content is visible without JavaScript.
- A timer marks everything as revealed after 2.5 seconds, in case the observer never fires (sandboxed frames, print, screenshots).
- The watermark drift lives inside `@supports (animation-timeline: view())`; elsewhere the words stay still.
- `prefers-reduced-motion: reduce` removes every animation, shortens every transition to 1ms and shows reveals already in place.
- Animate only `transform`, `opacity` and `left` on the small progress segment.
