# Motion

Motion here is quiet: the first picture settles as if the light were coming up, the title and the booking box rise a little, and sections fade in once as you reach them. The header does not follow you down the page. Nothing moves on its own after that.

## Tokens

| Token | Value | Use |
|---|---|---|
| `--dur-fast` | 200ms | button fills, chip and month outlines, the switch |
| `--dur-base` | 450ms | underlines growing, tabs, the menu sheet, arrows nudging, slider captions |
| `--dur-slow` | 1200ms | reveals and the hero copy |
| `--ease` | cubic-bezier(0.25, 0.6, 0.3, 1) | everything |

The hero picture takes 2.6s to settle. Card pictures scale over 1.2s on hover.

## What moves

| Element | Effect | Trigger |
|---|---|---|
| `.hero > img` | fades up from 40% and settles from a 1.045 scale | page load (keyframes) |
| `.hero-copy` children | rise 16px and fade in, 160ms apart after a 400ms pause | page load (keyframes) |
| `.slides` | scrolls smoothly by one picture; the new caption fades in | arrow buttons, swipe |
| `.strip` | the form appears in place | click on the line or on Subscribe |
| `.reveal` | rises 16px and fades in; siblings stagger 140ms through `--i` | entering the viewport, once |
| `.btn-line`, `.btn-solid` | the outlined box fills with ink (or white on a picture) and its arrow moves 4px right; the filled button lightens | hover |
| Header links, tabs, months | a 1px (tabs: 2px) underline grows from the left and stays on the current one | hover, current, selected |
| Card pictures | scale to 1.025, the name underlines | hover |
| `.month-panel` | fades in with the new month | month click |
| `.switch` | the square knob slides | change |
| FAQ | the plus loses its vertical stroke | open |
| Menu sheet | fades in | open |

Nothing loops: no auto-advancing slides, no parallax, no video backgrounds, no animated text, no scroll-jacking.

## Fallbacks

- Entrances use `@keyframes`, not transitions: a class added while the page loads would skip a transition.
- Reveal styles apply only under the `js` class, so everything is visible without JavaScript. If the script fails before the first view shows, it removes the `js` class.
- A timer marks every element as revealed after 2.5 seconds, in case the observer never fires (sandboxed frames, print, screenshots).
- `prefers-reduced-motion: reduce` removes every animation and transition and shows hidden reveals at once.
- Animate only `opacity`, `transform`, `background-size` and the header's colours. Layout and type sizes never animate.
- The header is absolute and scrolls away with the page. Do not add `position: fixed` bars, `background-attachment: fixed` or a sticky bottom booking bar: full-page screenshots and some phones paint them only on the first screen. The booking action lives on the picture and in the header.
