# Motion

Motion here is soft and short, like a toy settling on a shelf: things rise a few pixels into place, cards lift on hover, and only the hero scene keeps moving, so slowly that it reads as light shifting rather than animation.

## Tokens

| Token | Value | Use |
| --- | --- | --- |
| `--fast` | 140ms | hover colors, chip and button feedback, arrow nudges |
| `--base` | 240ms | card lifts, menu fades, FAQ icon, header border |
| `--slow` | 520ms | view entrance |
| `--ease` | `cubic-bezier(.2, .7, .2, 1)` | everything except the hero drift |

The hero drift is its own 24-second `ease-in-out` loop, alternating.

## What moves

- **View entrance.** When a view becomes active, its first block rises 14px and fades in over `--slow`; the second follows 80ms later. Keyframes (`rise`), not transitions, because a class added on load does not trigger a transition.
- **Hero drift.** The clay scene behind the home headline scales from 1 to 1.04 and slides 1 percent to the left over 24 seconds, then back. Nothing else in the hero moves.
- **Dropdown menus.** Panels drop in 6px with a fade (`pop`, `--base`); the chevron in the trigger turns.
- **Phone sheet.** Fades in over `--base`; the page behind stops scrolling.
- **Hover.** Buttons darken and their arrow moves 2px to the right. Bento cards, customer tiles, blog thumbnails and playbook thumbnails lift 3px. Chips and outline buttons darken their border. Footer, index and contents links turn from muted to full text color.
- **Header.** A hairline appears under the sticky header once the page scrolls more than 8px.
- **FAQ.** The plus rotates 45 degrees into a cross when a row opens.
- **Quote rail.** The arrow buttons scroll the rail by one card with smooth scrolling; cards snap to their start edge.
- **State changes.** Play tabs, filters, the billing switch and the grid or list switch swap content instantly; only the pressed state changes color over `--fast`. Do not animate table rows or cards in and out.

## Fallbacks

- `prefers-reduced-motion: reduce` turns every animation and transition off and disables smooth scrolling; the hero scene stands still.
- Without JavaScript every view is visible in order and nothing animates in, because the entrance rules live under the `js` class.
- If the script fails during start-up it removes the `js` class, so the page falls back to the same static, fully visible state.
- Never animate layout properties (width, height, top) or the clay pictures themselves; only `transform` and `opacity`.
