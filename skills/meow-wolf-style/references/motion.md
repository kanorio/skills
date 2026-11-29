# Motion

Motion in this style is slow liquid and glowing light: the large wave edges drift sideways like a tide, the hero photograph breathes, and sections float up once as they arrive. Hovers glow magenta. Nothing bounces, nothing flashes.

## Tokens

| Token | Value | Use |
|---|---|---|
| `--fast` | 160ms | hover colors, pill presses, arrow nudges |
| `--base` | 320ms | card lifts, the FAQ plus, menu chevrons, the menu fading in, the pill glow |
| `--slow` | 700ms | reveals and photo zoom on card hover |
| `--ease` | cubic-bezier(0.22, 1, 0.36, 1) | everything that is not a loop |

Loops are long and linear: the edges take 70 seconds to drift one full width and the hero photo 26 seconds per breath.

## What moves

| Element | Effect | Trigger |
|---|---|---|
| `.edge svg` | translates by half its width (`flow` keyframes), a seamless loop because the wave repeats twice | always, only with motion allowed |
| `.hero > img` | scales from 1 to 1.08 and back (`breathe`) | always, only with motion allowed |
| `.rv` | fades in and rises 24px (`rise` keyframes) | entering the viewport, once |
| `.wcard`, `.way` | the card lifts 4px and its photo scales to 1.05 to 1.07 | hover |
| `.tile`, `.erow` | the photo scales slightly inside its frame | hover |
| `.btn-pink`, `.btn-ghost` | a magenta glow appears; arrows move 3px right; presses sink 1px | hover, press |
| `.sheet` | fades in over the page | opening the menu |
| `.sheet .down`, `.faq summary::after` | the chevron flips; the plus turns 45 degrees into a cross | opening a list or a question |

Entry effects use `@keyframes`, not transitions: a class added during page load does not start a transition, so a transition-based reveal would never play on the first screen.

## Fallbacks

- Reveal styles apply only under the `js` class, so everything is visible without JavaScript. If the script fails before the first view renders, it removes the `js` class and every view shows.
- A timer marks every element in a view as revealed 2.5 seconds after the view opens, in case the observer never fires (sandboxed frames, print, screenshots).
- `prefers-reduced-motion: reduce` stops every loop (the waves sit still, the photo does not breathe), shows reveals at full opacity and makes in-page scrolling jump instead of glide.
- Animate only `transform` and `opacity`. Never animate the wave paths, band colors, scrims, the splash mask or text size. Never rotate or scale anything that could reach past the screen edge (it causes sideways scrolling on phones).
