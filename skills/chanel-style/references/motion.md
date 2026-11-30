# Motion

Motion is restrained and photographic: a plate's caption rises into place once as the plate arrives, the photograph settles from a very slight zoom, product pictures lean in a little when pointed at, panels fade or slide in. Nothing loops and nothing moves on its own.

## Tokens

| Token | Value | Use |
|---|---|---|
| `--fast` | 160ms | button fills, the theme switch, pins |
| `--base` | 360ms | the header hairline, the menu panel, the mega menu, the summary bar, chevrons, gallery swaps |
| `--slow` | 900ms | plate captions rising, the intro fading in, tile pictures scaling |
| `--ease` | cubic-bezier(0.25, 0.1, 0.25, 1) | everything |

Photographs take longer than words: a plate's picture settles over 2.4s.

## What moves

| Element | Effect | Trigger |
|---|---|---|
| `.plate-copy` | rises 18px and fades in over 0.9s, after 120ms | the plate is a quarter visible, once (`.in`, keyframes) |
| `.plate-media` | settles from a 1.06 scale to 1 over 2.4s | the same moment, once |
| `.reveal` (the house intro) | fades in | the view opens |
| `.btn`, `.btn-line`, `.btn-plate`, `.btn-ghost` | fill and text colour swap | hover |
| `.tlink` | the underline disappears | hover |
| Category row, chips | the 3px underline appears; it stays on the current one | hover, current, pressed |
| `.tile-media img`, `.card .ph img`, `.appt img`, `.duo-media img`, `.families img` | scale to 1.03 to 1.035 | hover |
| Header | a hairline appears under it | the page has scrolled |
| `#mega` | fades in under the category row | the first category link |
| `#menu` | slides in from the left | the menu button |
| `#pbar` | fades in under the header | "Add to bag" scrolls out of view |
| `.catbar`, `#pbook` | fade and rise into place | the page has scrolled 240px |
| `.catbar` | the chevron turns over and the list opens above | its button |
| Gallery | the new picture fades in | thumbnail click |
| Accordions, locator entries | the chevron turns | open |
| Looks | the next look replaces the current one | arrows, dots |
| Rail | scrolls by one screen of tiles | arrow buttons, swipe |
| Pins | the chosen pin grows | list or pin click |

No auto-advancing carousels, no parallax, no scroll-jacking, no animated text. A plate film (see the style guide) is the only thing that may move by itself, and it always has a pause control.

## Fallbacks

- Entrances use `@keyframes`, not transitions: a class added while the page loads would skip a transition.
- Caption hiding applies only under the `js` class, so everything is visible without JavaScript; if the script fails before the first view is shown, it removes the `js` class.
- A timer marks every plate as arrived after 2.5 seconds, in case the observer never fires (sandboxed frames, print, screenshots).
- `prefers-reduced-motion: reduce` removes every animation and transition and shows captions at once.
- Animate only `opacity` and `transform` (plus colours on small controls). Layout and type sizes never animate.
- The header is `position: sticky; top: 0`; the filter bar sticks under it. The category switch, the summary bar and "See the looks" are `position: fixed` and show only with JavaScript; full-page captures hide the ones anchored to the bottom. Do not use `background-attachment: fixed`.
