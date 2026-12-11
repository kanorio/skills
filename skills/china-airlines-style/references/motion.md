# Motion

Motion here is service, not show: it confirms that something opened, moved or changed, and then gets out of the way. Nothing moves on its own except the notice bar, and that stops the moment the visitor asks.

## Tokens

| Token | Value | Use |
|---|---|---|
| `--motion-fast` | 150ms | Hover colours, chevrons turning, tab underlines, chip presses. |
| `--motion-base` | 250ms | Mega panels dropping, the drawer sliding in, card shadows on hover. |
| `--motion-slow` | 450ms | A view rising in, reveals, the lift of an arched photograph on hover. |
| `--ease` | `cubic-bezier(0.25, 0.1, 0.25, 1)` | Every transition and animation. |

The values live in `references/tokens/base.tokens.json` and are generated into the template's token block.

## What moves

- **Views** rise 8px and fade in (`@keyframes rise`, 450ms) when the router shows them. Entry effects are keyframes, never transitions on a class added at load, so they play on first paint too.
- **Mega panels** drop 6px and fade in (`@keyframes drop`, 250ms); the trigger's chevron turns. **The drawer** slides 24px in from the right (`@keyframes slide`).
- **The notice bar** swaps its line every six seconds. The pause button stops and restarts it, and the chevron lists every notice at once and pauses the rotation while the list is open.
- **Carousel and fare rail** move by one card per arrow press with smooth scrolling and snap to the card edge; touch and trackpads scroll them freely. Arrows dim at either end.
- **Hover:** fare cards lift their arched photograph by 4px over its blurred copy, picture cards zoom their photograph slightly, offer cards gain a soft shadow, rows and tiles darken one step of grey, links underline.
- **Questions** open without animation; only their chevron turns. The "Show all answers" switch slides its knob.
- **Forms:** errors appear in place without moving anything; the submit button shows "Sending…" for a moment, then the success panel replaces the form and takes focus.
- Nothing parallaxes, autoplays video, counts up or follows the cursor.

## Fallbacks

- **Without JavaScript** every view, notice, slide, card, table and answer is visible in document order; the carousel and rail are plain scrollable rows; nothing waits for a script to appear.
- **If the script fails** the `try` around the start-up removes the `js` class, so the page falls back to the same complete, static layout.
- **With reduced motion** (`prefers-reduced-motion: reduce`) every animation and transition is removed, smooth scrolling becomes instant, and the notice bar starts paused.
