# Motion

Almost nothing moves by itself. Pages change at once, the way a file opens on an old computer: no fades, no slides, no growing rectangles. The motion in this style is the visitor's own: icons on the desk follow the pointer when they are dragged, a button sinks into its shadow when pressed, and the menu and the lightbox are simply there when asked for.

## Tokens

| Token | Value | Use |
|---|---|---|
| `--dur-fast` | 120ms | reserved for a small state change you add; the template's hover and press are instant |
| `--dur-base` | 240ms | reserved |
| `--dur-slow` | 480ms | reserved |
| `--ease` | `steps(6, end)` | if you must animate something, move in hard steps, never on a smooth curve |

## What moves

| Element | Effect | Trigger |
|---|---|---|
| `.it` (desk items) | follows the pointer while dragged, stays where it is dropped inside a dotted box | a press that moves more than 5px (Pointer Events) |
| `.btn` | moves 2px into its hard shadow | `:active` |
| words, rows, names under squares | turn the accent colour, instantly | hover |
| `.drop` (menu panel) | appears at once; the menu word turns accent and its arrow points down | the menu word |
| `#lightbox` | appears at once on flat grey | the picture on the desk |

No entrance animations, no parallax, no smooth easing curves, no autoplaying media, no cursor trails, no text that types itself, no windows that open or minimise.

## Fallbacks

- Dragging needs Pointer Events and only changes `left` and `top` of the dragged item; a press that does not move is an ordinary click, so keyboard and screen reader users open icons as links. Positions are not stored: a reload puts every icon back.
- Without JavaScript the desk links open their pages, the menu panel shows while the store word is hovered or focused, and every view is visible in order.
- `prefers-reduced-motion: reduce` removes every animation and transition you add; the template has none to remove beyond the button press.
- If you add motion, animate only `opacity`, `transform` and `clip-path`, in steps, and use `@keyframes` for anything that plays on load (a class added during load skips a transition).
- Do not use `position: fixed` for anything that must appear in a screenshot. The header and footer are ordinary flow elements; the lightbox is a modal `<dialog>` and only exists while it is open.
