# Motion

Motion is small and functional, like a terminal: things appear, a cursor blinks, bars fill. Nothing floats, parallaxes or bounces.

## Durations and easing

| Token | Value | Use |
|---|---|---|
| `--fast` | 120ms | Hover colour and opacity, chips, switches, copy labels |
| `--base` | 200ms | Theme change, accordion icon rotation, switch knob |
| `--slow` | 360ms | View entrance, chart columns, table bars |
| `--ease` | `cubic-bezier(0.2, 0.7, 0.2, 1)` | Everything |

## What moves and why

- **View entrance.** The active view fades in and rises 6px (`@keyframes enter`). Keyframes, not a class-triggered transition, so it also plays on first load.
- **Cursor.** The block cursor in the terminal tile blinks with `steps(1)` at 1.1s. It is the only looping animation.
- **Chart.** Columns grow from the baseline with a 12ms stagger when the period changes.
- **Ranked bars.** Widths ease to their new value when a task chip re-sorts the table.
- **Accordions.** The `+` turns 45 degrees; the content appears without height animation.
- **Buttons.** Opacity drops to 0.86 on hover; dark sub-site buttons change fill. No movement.
- **Copy.** The label swaps to Copied for 1.4 seconds.
- **Ask button.** Scales to 1.06 on hover.

## Without JavaScript

Every view is rendered in order, one after another, with a hairline between them. Tiles, tables, release entries and forms are all present in the markup; only the generated pieces (contributor squares, the footer wordmark, the chart and the included models list) need the script.

## Reduced motion

`prefers-reduced-motion: reduce` removes every animation and transition, including the blinking cursor and the chart growth. State changes still happen instantly.
