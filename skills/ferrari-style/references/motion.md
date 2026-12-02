# Motion

Motion here is the moment the lights come up: a picture brightens, the words rise once, and controls answer quickly and precisely. Nothing drifts, bounces or loops.

## Tokens

| Token | Value | Use |
|---|---|---|
| `--dur-fast` | 160ms | buttons filling, chips, the nav underline, the arrow ring turning red |
| `--dur-base` | 360ms | the menu fading in, the FAQ plus turning |
| `--dur-slow` | 900ms | reveals, picture zoom on hover, the hero copy rising |
| `--ease` | cubic-bezier(0.2, 0, 0, 1) | everything: fast out, long settle |

The hero picture takes 1.8s to light up; a new paint on the model stage takes 0.9s.

## What moves

| Element | Effect | Trigger |
|---|---|---|
| `.hero > img`, `.page-hero > img` | "lights up": brightness from 15% to full, scale from 1.04 to 1 (`@keyframes lightsup`) | page load |
| `.hero-copy`, `.page-hero-copy` | rises 24px and fades in after 0.5s | page load (keyframes) |
| `#m-img` | lights up again (`.swap`) | a paint swatch is chosen |
| `.reveal` | rises 24px and fades in over 0.9s | entering the viewport, once |
| `.btn` | fills with the text colour (outline), clears (solid) or turns a darker red (red) | hover |
| `.go i`, `.ring` | the ring fills red and the chevron turns white | hover on the link, or on the card or tile around it; white on the red car panels |
| `.nav a` | a short underline grows from the middle | hover; it stays on the current link |
| Card, tile and range pictures | brighten slightly and scale to 1.03 | hover |
| Chips | fill with the text colour when pressed | click |
| News feature, highlights | the story or slide, its picture and the dot change at once | a ring button or a dot, never on a timer |
| `.calm` on `<html>` | removes every animation and transition, like reduced motion | the footer's accessibility toggle, remembered |
| Menu sheet | fades in | open |
| FAQ and footer plus | turns 45 degrees into a cross | open |

No auto-advancing carousels, no parallax, no ticking counters (the countdown is worked out once on load), no video backgrounds, no animated text.

## Fallbacks

- Entrances use `@keyframes`, not transitions: a class added while the page loads would skip a transition.
- Reveal styles apply only under the `js` class, so everything is visible without JavaScript; if the script fails, it removes the `js` class.
- A timer marks every element as revealed after 2.5 seconds, in case the observer never fires (sandboxed frames, print, screenshots).
- `prefers-reduced-motion: reduce` removes every animation and transition; pictures appear at full brightness and reveals are visible at once.
- Animate only `opacity`, `transform` and `filter` on pictures, and the width of the nav underline. Layout, type sizes and the colours of large areas never animate.
- The model bar sticks under the header on desktop and is fixed to the bottom on phones, as is the range group bar, only under the `js` class; full-page captures hide bottom bars, and the footer gets room so they never cover the legal line. Do not use `background-attachment: fixed`.
