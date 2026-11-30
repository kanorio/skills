# Motion

Motion in this style is quiet: things settle into place, panels swap softly, and nothing bounces or loops.

## Tokens

| Token | Value | Use |
|---|---|---|
| `--dur-fast` | 140ms | hover, press, color changes |
| `--dur-base` | 220ms | toggles, chevrons, small transforms |
| `--dur-slow` | 420ms | section reveals, tab panels |
| `--ease` | cubic-bezier(0.2, 0.7, 0.2, 1) | everything |

## What moves

| Element | Effect | Trigger |
|---|---|---|
| `.reveal` blocks | fade in and rise 10px | entering the viewport, once |
| Tab panels | fade in and rise 8px (keyframes, so it plays on the first show too) | selecting a tab |
| Cover cards | cover lifts 2px, the title underlines | hover |
| Buttons | darker fill, 1px press | hover, active |
| Questions and answers | plus turns 45 degrees into a cross | open |
| Course toggles | chevron turns 90 degrees | open |
| Header | hairline appears | scrolled past 8px |
| Resources dropdown | appears under its button | click, closes on Escape or outside click |

Drawings do not animate. Nothing else moves: no parallax, no auto-playing carousels, no looping animations, no animated gradients.

## Fallbacks

- Reveal styles only apply under the `js` class, so content is visible without JavaScript. If the script throws, it removes the `js` class and every view shows as plain content.
- A timer marks everything as revealed after 2.5 seconds, in case the observer never fires (sandboxed frames, print, screenshots).
- `prefers-reduced-motion: reduce` sets every duration to 1ms and removes the rise.
- Animate only `opacity` and `transform`.
