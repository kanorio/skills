# Motion

Motion here is slow and light, like a room as the morning comes in: pictures settle, words rise a few pixels and fade in, the hero drifts a little closer, and underlines slide away when you point at them. Everything happens once and then stays still.

## Tokens

| Token | Value | Use |
|---|---|---|
| `--dur-fast` | 240ms | button fills and opacity, menu item colour |
| `--dur-base` | 600ms | underlines growing and sliding away, the wordmark shrinking, the menu drawer, the progress line |
| `--dur-slow` | 1400ms | reveals and page titles |
| `--ease` | cubic-bezier(0.22, 0.61, 0.36, 1) | everything |

Pictures take longer than words: 2.4s to settle, 2.8s for the hero. Card pictures scale over 1.6s on hover.

## What moves

| Element | Effect | Trigger |
|---|---|---|
| `.hero img` | fades in from a 1.025 scale, then drifts to 1.06 over 26 seconds, once | page load (keyframes) |
| `.page-title` and `.home-intro` children | rise 14px and fade in, 160ms apart | each time a view opens (keyframes) |
| `.reveal` | rises 14px and fades in over 1.4s; siblings stagger 160ms through `--i` | entering the viewport, once |
| Pictures inside or on a `.reveal` | fade in from a 1.025 scale over 2.4s | entering the viewport, once |
| `.tlink` | the underline slides away to the right, and grows back from the right | hover |
| Property row links, sub-tabs | a 1px underline grows from the left and stays on the chosen one | hover, current, pressed |
| `.btn-line` | fills with charcoal, the words turn limewash | hover |
| Card pictures | scale to 1.03 | hover |
| Header | the bar shortens to 60px and the wordmark scales to 0.8 | scrolled past 64px |
| Menu drawer | slides 24px in from the left and fades in; on phones it only fades | open |
| Rails, strip, sliders | scroll smoothly by one card or picture; the progress line, count and caption follow; cards outside the visible part fade to 0.4 and back | arrows, swipe, mouse drag |
| Fold rows | the plus loses its vertical stroke | open |

Nothing loops. Carousels never advance on their own, and nothing moves with the scroll position.

## Video

A muted, text-free hero video is part of this style when the user has footage: `<video autoplay muted loop playsinline poster="…">` in place of the hero `<img>`, the poster frame showing the same scene, no sound, no controls over the picture, and a small pause button beside it. With `prefers-reduced-motion`, show the poster and do not autoplay. Without footage, keep the still picture and its slow drift.

## Fallbacks

- Entrances use `@keyframes`, not transitions: a class added while the page loads would skip a transition.
- Reveal styles apply only under the `js` class, so everything is visible without JavaScript. If the script fails before the first view renders, it removes the `js` class.
- A timer marks every element as revealed after 2.5 seconds, in case the observer never fires (sandboxed frames, print, screenshots).
- `prefers-reduced-motion: reduce` removes every animation and transition, including the hero drift, and shows hidden reveals at once.
- Animate only `opacity`, `transform` and `background-size`. Layout, type sizes and colours of large areas never animate.
- The phone's Reserve bar is the only fixed element. Do not use `background-attachment: fixed` or other fixed effects: full-page screenshots and some phones paint them only on the first screen.
