# Motion

Motion is quick and mechanical, like a status light changing on a machine: a slide hands over, an underline locks in, a card lifts when you reach for it. The drama stays in the pictures; nothing moves on scroll and nothing bounces.

## Tokens

| Token | Value | Use |
|---|---|---|
| `--fast` | 120ms | Button fills, nav underlines, pager dashes, the switch knob, chevrons in links and questions, card borders |
| `--base` | 220ms | Gear tile lift, product card shadow, the article card bar, use tab pictures |
| `--slow` | 600ms | Hero slide crossfade and the hero copy rising in |
| `--ease` | `cubic-bezier(0.2, 0, 0, 1)` | Everything that eases; colour changes are plain |

## What moves

- **Hero carousel:** slides crossfade every 6 seconds. The copy on the incoming slide rises 14px into place, line by line, 80ms apart. The pause button stops and restarts the timer; a dash click jumps and restarts it. The active dash turns red.
- **Navigation:** a 2px red underline scales in from the centre on hover and stays under the current page.
- **Gear rail:** tiles lift 4px on hover; the arrows scroll the rail by one tile width, smoothly.
- **Cards:** product cards gain a soft shadow on hover; the short bar under an article card grows to full width.
- **Product page:** the use tabs swap their picture with a short fade; the sticky bar never animates.
- **Switches and questions:** the switch knob slides 22px; the question chevron turns half a circle when opened.
- **Help bubble:** appears without animation and stays dismissed once closed.

## Fallbacks

- `prefers-reduced-motion: reduce` turns off every animation and transition and starts the carousel paused on its first slide (the dashes and the play button still work); rail and in-page scrolling jump instead of gliding.
- Without JavaScript every view is visible in sequence, only the first hero slide is shown, and nothing animates.
