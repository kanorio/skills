# Motion

Motion here is almost absent, on purpose. The page behaves like a printed guide that happens to respond: views fade in, arrows nudge, buttons change color, the navigation row stays in reach. Nothing slides in from the side, nothing bounces, nothing plays by itself.

## Tokens

| Token | Value | Use |
|---|---|---|
| `--dur-fast` | 120ms | button fills, arrow nudges, color changes |
| `--dur-base` | 200ms | the header hairline, the FAQ plus |
| `--dur-slow` | 360ms | a view fading in after a route change |
| `--ease` | cubic-bezier(0.25, 0.1, 0.25, 1) | everything |

## What moves

| Element | Effect | Trigger |
|---|---|---|
| The active view | fades in from 0 to 1 opacity (keyframes, so it also runs on first load) | route change |
| Wordmark row | scrolls away with the page while the navigation row sticks to the top | scrolling (CSS `position: sticky` with a negative `top`) |
| Donate and Tickets | move from the wordmark row into the sticky navigation row, instantly | the navigation row sticks (the script moves `#actions` into `#bar-end`) |
| Header | a 1px hairline appears under the sticky row | scrolled past 40px |
| Buttons | black lightens toward gray, gray darkens, blue deepens, outline fills black | hover |
| Arrow links | the arrow moves 3px right and the text underlines | hover |
| Card and row titles | underline | hover on the card |
| Exhibition rail | scrolls by most of a screen, smoothly | the arrow buttons |
| FAQ plus | rotates 45 degrees into a cross | open |
| Ticket total, bag line, collection count | update in place, announced politely | input |

No parallax, no reveal-on-scroll, no carousels that advance on their own, no zooming pictures, no cursor effects, no marquees. If something needs attention, make it bigger or blacker, not animated.

## Fallbacks

- Without JavaScript every view is visible one after another; only the `js` class hides inactive views.
- A script error before the first view renders removes the `js` class, so the page never goes blank.
- `prefers-reduced-motion: reduce` sets every animation and transition to 1ms and turns smooth scrolling off; the rail jumps instead of gliding.
- Animate only `opacity`, `transform` and colors.
