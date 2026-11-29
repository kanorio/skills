# Motion

Motion in this style is smooth and quiet, like a well-made instrument: the ribbon drifts slowly, the first screen rises into place once, and every interaction answers in a quarter of a second. Nothing bounces, flashes or loops for attention.

## Tokens

| Token | Value | Use |
|---|---|---|
| `--dur-fast` | 150ms | hover and press colors, border changes, the expand square turning indigo |
| `--dur-base` | 240ms | the hover arrow, plus turning into minus, the Products menu, chevrons |
| `--dur-slow` | 700ms | entrances and reveals |
| `--ease` | cubic-bezier(0.25, 1, 0.5, 1) | everything (a quick start and a long, soft landing) |

The ribbon drifts 1.5 percent left and right over 26 seconds.

## What moves

| Element | Effect | Trigger |
|---|---|---|
| `.ribbon use` | slides 1.5 percent left and right | always, only with motion allowed (the one loop) |
| `.enter` (ticker, headline, buttons, browser frame, cards) | fades in and rises 18px, staggered by `--i` | page load, as keyframes |
| `.reveal` | fades in and rises 18px | entering the viewport, once |
| `[data-count]` | counts up to the figure in the markup over 1.6s | page load, once |
| `.ar` hover arrow | the stem draws in and the chevron moves 3px right | hover and focus on its link or button |
| `.tile .sq` | fills with indigo, the icon turns white | hover and focus on the tile |
| `.pcard` | lifts 6px | hover on its tile |
| `.stile` | lifts 2px | hover |
| `#mega` | fades in and drops 6px | Products hover or click |
| `.pm` | the vertical bar turns flat: plus becomes minus | an accordion or FAQ item opens |
| `.chev` | turns 180 degrees | the Products menu opens |

Entrances use `@keyframes`, not transitions on a class added at load: a class added in the same frame as the first paint never transitions. No parallax, no scroll-jacking, no cursor-following glows, no auto-playing carousels.

## Fallbacks

- Entrance and reveal styles apply only under the `js` class, so everything is visible without JavaScript; a script error before the first view renders removes the class.
- A timer marks every `.reveal` as revealed after 2.5 seconds, in case the observer never fires (sandboxed frames, print, screenshots).
- `prefers-reduced-motion: reduce` sets every duration to 1ms, stops the ribbon drift and skips the ticker count.
- Animate only `opacity` and `transform`. Never animate the gradient colors, blur radius or layout properties.
