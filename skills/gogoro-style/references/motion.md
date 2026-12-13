# Motion

Motion here is soft and short: it confirms a choice, slides a rail or turns the header solid, then rests. The pictures do the work; nothing bounces, spins or follows the cursor.

## Tokens

| Token | Value | Use |
|---|---|---|
| `--motion-fast` | 150ms | Hover colours and opacity, chip presses, the chevron sliding on "more" links. |
| `--motion-base` | 300ms | The header turning solid, rail dots stretching, the map zooming, footer chevrons turning. |
| `--motion-slow` | 600ms | A view rising in, news pictures zooming on hover. |
| `--ease` | `cubic-bezier(0.4, 0, 0.2, 1)` | Every transition and animation. |

The values live in `references/tokens/base.tokens.json` and are generated into the template's token block.

## What moves

- **Views** rise 10px and fade in (`@keyframes rise`, 600ms) when the router shows them. Entry effects are keyframes, never transitions on a class added at load, so they play on first paint too.
- **The header** on home starts transparent over the pastel hero and fades to solid charcoal once the page scrolls past 40px; on inner pages it is solid from the start.
- **Rails** move by one card per arrow press with smooth scrolling and snap to the card edge; touch and trackpads scroll them freely. The current dot stretches from 8px to 24px; arrows dim at either end.
- **The distance counter** adds a few kilometres every 900ms while the home view is shown, in tabular figures so nothing shifts.
- **Colour swatches** recolour the drawn vehicle instantly and update the colour name; the spec sheet does the same.
- **The map** zooms in and out by scaling its SVG around the centre (300ms); pins gain a soft shadow on hover and focus, and the popup appears in place.
- **Hover:** "more" chevrons slide 3px, news pictures zoom to 103 percent, spec cards lift 2px, header links fade to 65 percent, pills deepen and press to 98 percent.
- **Forms:** errors appear in place without moving anything; the submit button shows "Sending…" for a moment, then the success panel replaces the form and takes focus.
- Nothing parallaxes, autoplays video or loops on its own other than the counter.

## Fallbacks

- **Without JavaScript** every view, rail card, plan, offer, story, help question and footer column is visible in document order; rails are plain scrollable rows; the map shows its drawn land and the static network figures.
- **If the script fails** the `try` around the start-up removes the `js` class, so the page falls back to the same complete, static layout.
- **With reduced motion** (`prefers-reduced-motion: reduce`) every animation and transition is removed, smooth scrolling becomes instant, and the counter stays still.
