# Motion

Motion here is the motion of a good video player: quick, quiet and only where something changes. Nothing loops on its own, nothing bounces.

## Tokens

| Token | Value | Use |
|---|---|---|
| `--fast` | 140ms | button fills, chip presses, the seek knob appearing |
| `--base` | 240ms | arrows nudging, the billing knob, the FAQ plus turning, the header hairline |
| `--slow` | 520ms | the hero rise, section reveals, the stage frame fade, thumbnail zoom |
| `--ease` | cubic-bezier(0.2, 0.7, 0.2, 1) | everything; a soft ease-out |

## What moves and why

- **Hero rise.** The H1, lead and actions rise 18px and fade in once on load, staggered by 80ms, with `@keyframes rise` (a class added on load would not animate a transition).
- **Section reveals.** Elements with `.rv` rise the same way when they enter the viewport. An `IntersectionObserver` adds `.in`; a timer adds it to everything after 2.4 seconds, so content never stays hidden.
- **The stage.** While playing, the progress fill and the knob follow the demo clock every quarter second; at each chapter the still swaps with a short fade (`.frame.swap`). Captions and speed change instantly.
- **Arrows.** Every arrow (`.go`, `.arrow-chip`, `.aud .ar`) slides 3 to 4px right on hover. It is the only hover movement on buttons besides a 1px press.
- **Thumbnails.** Grid images zoom to 1.035 inside their rounded frame on hover; the frame itself does not move.
- **Toggles.** The billing knob slides; an open FAQ row turns its plus 45 degrees into a cross and becomes a grey panel; a header menu's chevron turns over when it opens. The dock and its menu sheet appear without movement.
- **Header.** A hairline fades in once the page scrolls.

## Fallbacks

- `@media (prefers-reduced-motion: reduce)` cuts animations and transitions to 1ms and shows every `.rv` element at once; the player still works, without the fade between stills.
- Without JavaScript every view shows one after another, `.rv` content is visible (the hiding rule needs the `js` class), the stage shows its first still with the bar, and parts that only work with JavaScript (`.needs-js`: filters, recent work, chapters, the billing switch, the comparison table) are hidden.
- If the script throws before the first view renders, it removes the `js` class so the whole site stays readable.
- Animate only `transform` and `opacity`. Do not add scroll-jacking, parallax, autoplaying video with sound, or looping background motion.
