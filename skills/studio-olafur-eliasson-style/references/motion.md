# Motion

Motion here is slow and quiet, like light changing in a room: posts rise into place once as they arrive, the paper object drifts, the menu drawer slides in while the page moves aside under a glow, and on a detail page the header turns light over the charcoal band. Nothing is quick and nothing moves for its own sake.

## Tokens

| Token | Value | Use |
|---|---|---|
| `--fast` | 160ms | the solid button's hover |
| `--base` | 420ms | the drawer sliding in, the page moving aside, the glow fading in, the header changing colour |
| `--slow` | 1100ms | posts rising into place |
| `--ease` | cubic-bezier(0.2, 0, 0, 1) | everything except the object's drift |

## What moves

| Element | Effect | Trigger |
|---|---|---|
| `.drift` | rises 18px and fades in over `--slow` | entering the viewport, once (IntersectionObserver adds `.in`, keyframes `rise`) |
| `.object` | drifts 16px up and down and turns 5 degrees, 9s each way | always (keyframes `drift`, ease-in-out, alternate) |
| `.drawer` | slides in from the right | opening the menu (keyframes `slide`) |
| `.site-header`, `main`, `.site-footer` | move left by the drawer's width | `html.menu-open` |
| `.drawer::backdrop` | the two-colour glow fades in over the page | opening the menu |
| `.site-header` | text turns light, and back | scrolling a detail page past its charcoal band (`html.in-room`) |
| Header words and thumbnails | smooth scroll to the band or picture | click |
| `.yearmark`, `#hd-count` | the held year and the count change | scrolling an index |
| Links and text buttons | underline appears | hover, focus, chosen |

No parallax, no hover zoom on pictures, no carousels that advance on their own, no cursor followers, no scroll-jacking.

## Fallbacks

- Entrances use `@keyframes` started by a class, not transitions: a class added while the page loads would skip a transition.
- The hidden state (`.js .drift:not(.in)`) exists only under the `js` class, so everything is visible without JavaScript. A timer marks every `.drift` as shown after 1.6 seconds in case the observer never fires (sandboxed frames, print, full-page screenshots).
- If start-up fails, the `js` class is removed and every view shows in order.
- `prefers-reduced-motion: reduce` removes every animation and transition; the drawer and the glow simply appear.
- Animate only `opacity` and `transform` (the header's colour change is the one exception).
- The header is `position: sticky` at the top, which captures correctly in full-page screenshots. Do not use `background-attachment: fixed`.
