# Motion

Motion is small and mechanical, like a tool that responds: things nudge, blink and slide into place. Nothing loops in the reading parts.

## Tokens

| Token | Value | Use |
|---|---|---|
| `--t-fast` | 140ms | button lift, chevron turn, hover colours |
| `--t-base` | 240ms | switches, card lift, clue text colour |
| `--t-slow` | 600ms | section reveals, the ring moving across the screen |
| `--ease` | `cubic-bezier(.2, .8, .2, 1)` | everything above |

## What moves

- **Buttons** lift 1px with a hard 4px shadow on hover and press down 1px on click.
- **Reveals:** `.rv` blocks rise 18px and fade in once, with keyframes, when they enter the viewport.
- **The hero mascot** bobs 8px on a six-second cycle.
- **The terminal caret** blinks in the first lime panel.
- **The ring** slides to the next clue when a clue row is pressed; the clue bar turns lime-to-pink.
- **Switches** slide their knob (hype filter, billing period).
- **The tour progress bar** fills over eight seconds after the play button is pressed.
- **Cards** in lists lift 3px on hover.

## Fallbacks

- Without JavaScript every view is visible in order and nothing waits on a reveal.
- Reveals use keyframes after the script adds the `js` class, and a 2.5-second timer reveals anything the observer missed.
- `prefers-reduced-motion: reduce` stops the bob, the caret, reveals and every transition; content stays where it lands.
- No `background-attachment: fixed`, no parallax, no autoplaying carousel.
