# Motion

Motion here is quiet and quick: things fade up a few pixels once, controls answer immediately, and nothing bounces or loops except the typing caret.

## Tokens

| Token | Value | Use |
|---|---|---|
| `--dur-fast` | 120ms | hover, press, color changes |
| `--dur-base` | 220ms | switches, disclosure chevrons |
| `--dur-slow` | 700ms | page-load entrance and section reveals |
| `--ease` | cubic-bezier(0.25, 0.46, 0.45, 0.94) | everything (a gentle ease-out) |

## What moves

| Element | Effect | Trigger |
|---|---|---|
| `.enter`, `.enter-2` | fade in and rise 10px, the second 120ms later (keyframes, so it plays on load) | the view becoming active |
| `.reveal` blocks | fade in and rise 12px | entering the viewport, once |
| `.caret` | blinks once per second | always (the only loop; removed with reduced motion) |
| Buttons and links | opacity or color shift | hover |
| `.switch` | knob slides, track turns indigo | click |
| `.disclose` chevron | rotates 90 degrees | open |

No parallax, no cursor-following light, no animated gradients, no scroll-jacking, no number count-ups, no tilting windows.

## Fallbacks

- Reveal styles only apply under the `js` class, so content is visible without JavaScript; a script error removes the class.
- A timer marks every `.reveal` as revealed after 2.5 seconds, in case the observer never fires.
- `prefers-reduced-motion: reduce` sets every duration to 1ms, removes the rise and stops the caret.
- Animate only `opacity` and `transform`.
