# Motion

Motion here is quick and practical: panels slide, switches fill, a bar follows the reader. The loud part of this style is color and type, so movement stays small and never competes with them.

## Tokens

| Token | Value | Use |
|---|---|---|
| `--fast` | 120ms | the drawer's plus turning into a cross, button and chip fills |
| `--base` | 220ms | the drawer and scrim, the minibar, picture saturation on hover |
| `--slow` | 420ms | a view appearing |
| `--ease` | cubic-bezier(0.2, 0, 0, 1) | everything: quick to start, settles softly |

## What moves

| Element | Effect | Trigger |
|---|---|---|
| A view (`.js [data-view].is-active`) | fades in and rises 8px | every route change (keyframes, so it also plays on first load) |
| Menu drawer (`.drawer`) | slides in from the right over a fading scrim (full screen below 600px) | the menu button |
| Drawer sections (`details.menu-sec`) | the mint plus rotates 45 degrees into a cross | opening a section |
| Minibar (`#minibar`) | slides down from the top | scrolling past 560px on the story, review and feature views |
| Headlines | a 2px underline appears | hover or focus on the link, or hover on its card |
| Card and row pictures | saturation and contrast rise a little | hover on the card or row |
| Retailer buttons (`.btn-buy`) | the 4px offset shadow shrinks to 2px and the button moves toward it, like a key pressed | hover |
| Follow buttons, chips, switches | fill with ink or accent; follow gains a check | pressed |
| Podcast player (`.player`) | the play icon becomes pause and a thin bar fills over 30 seconds | the play button |

No parallax, no scroll-triggered reveals, no image zoom, no carousels that move on their own, no tickers, no animated gradients. The watermark and vertical labels never move.

## Fallbacks

- Nothing is hidden waiting for an animation: without JavaScript every view is visible, stacked in order, and the enter keyframes never run because they sit behind the `js` class.
- If the script throws, it removes the `js` class so the page falls back to the same stacked layout.
- `prefers-reduced-motion: reduce` turns every animation and transition off; the drawer and minibar appear instantly and the player bar stays still.
- Animate only `opacity`, `transform`, `filter` and colors.
