# Motion

Motion is small and functional, like the lights on a mixing desk: something is live, something changed, something opened. Nothing moves on scroll.

## Tokens

| Token | Value | Use |
|---|---|---|
| `--fast` | 120ms | Hover borders on cards and tags, button fills, switches |
| `--base` | 200ms | View change fade, the more menu dropping in, the mini player rising, chevrons turning |
| `--slow` | 420ms | Carousel crossfade, picture zoom on rail tiles |
| `--ease` | `cubic-bezier(0.2, 0, 0, 1)` | Everything except the progress line, which is linear |

## What moves

- **On-air dot:** blinks between full and quarter opacity every 2.4s, in steps rather than a fade.
- **Carousel:** slides crossfade every 6.5s; a thin white line fills from left to right over the same time. Hover or focus pauses it; the arrows restart it.
- **Cards and tags:** the hairline turns full contrast on hover. Rail and rotation pictures zoom 4% or brighten.
- **Menus and drawers:** the more menu and the tracklist row menu drop 6px into place; the up-next drawer opens without animation, its chevron turns.
- **Card rows:** the picks arrows scroll the row by one width, smoothly (instantly with reduced motion).
- **Mini player:** rises 10px into place when something starts playing.
- **Views:** a 200ms fade in, using keyframes so it plays on first load as well.

## Fallbacks

- `prefers-reduced-motion: reduce` turns off every animation and transition: the carousel stays on its slide (arrows still work), the progress line shows the position as a static fraction, the dot stays lit.
- Without JavaScript every view is visible in sequence, the first carousel slide is shown, and nothing animates.
