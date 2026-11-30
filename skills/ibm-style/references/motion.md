# Motion

Motion in this style is productive, not expressive: things respond at once, arrive once, and never perform. The home hero rises into place on load; everything else answers the pointer with a colour change. Nothing bounces, floats or follows the cursor, and nothing moves on its own.

## Tokens

| Token | Value | Use |
|---|---|---|
| `--dur-fast` | 110ms | hover colours on cards, rows, buttons, links, tabs and menu items |
| `--dur-base` | 240ms | chevrons in accordions, filter groups and the mega menu button |
| `--dur-slow` | 400ms | the hero entrance |
| `--ease` | cubic-bezier(0.2, 0, 0.38, 0.9) | everything: a quick start that settles without overshoot |

## What moves

| Element | Effect | Trigger |
|---|---|---|
| `.enter` (home H1 block, illustration, Latest news) | fades in and rises 16px, 80ms apart by `--i` | page load, as keyframes |
| Cards, rows, menu items, links in the mega menu | background steps one grey darker or lighter | hover |
| Tertiary and white-outline buttons | outline fills, text inverts | hover |
| Accordion, filter group and mega menu chevrons | turn 180 degrees | open |
| Section bar and masthead indicators | a 2px blue line under the current item | selection |
| Card pager | the next four cards replace the current ones | the ‹ › buttons only |

Entrances use `@keyframes`, not transitions on a class added at load: a class added in the same frame as the first paint never transitions. No scroll-triggered reveals, no parallax, no auto-advancing carousels, no counters that tick up, no typing effects. The mega menu and the assistant's questions appear at once.

## Fallbacks

- Entrance styles apply only under the `js` class, so everything is visible without JavaScript; if the script fails before the first paint it removes the class and every view shows in order.
- `prefers-reduced-motion: reduce` removes every animation and transition.
- Animate only `opacity` and `transform`.
