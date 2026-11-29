# Motion

Motion here is the last second before the lights go up: short, firm and rare. The poster arrives once, numbers tick, underlines stretch under the pointer. Nothing loops, nothing bounces, nothing parallaxes.

## Tokens

| Token | Value | Use |
|---|---|---|
| `--fast` | 140ms | Hover color changes, the button triangle, thumbnail fades. |
| `--base` | 260ms | Underline strokes stretching, the FAQ chevron. |
| `--slow` | 640ms | Sections and posters rising into place, poster card photo zoom. |
| `--ease` | `cubic-bezier(.2, .7, .2, 1)` | Everything: a quick start that settles. |

## What moves

- **Poster hero:** the framed poster scales from 0.975 and fades in once (900ms); the date numerals rise 18px a beat later (200ms delay). Both are keyframes, so they play on load without JavaScript.
- **Countdown:** when a number changes, it drops in from above (`tick`, 320ms). Only after start-up and only with motion allowed.
- **Reveals:** posters on home and in the line-up, and the home news cards (`.rv`), rise once when they enter the viewport. A timer reveals anything still hidden after 2.5 seconds.
- **Hover and focus:** the button's play triangle nudges 3px right; ruled rows and news cards stretch their orange stroke to 1.6 times; poster photographs zoom to 1.04 within their frame; the film's play block grows to 1.08.
- **Tabs, chips, steppers, the lightbox:** state changes are instant; only colors transition.

## Fallbacks

- Without JavaScript nothing is hidden: `.rv` only hides under the `js` class, every view stacks, and the countdown's note gives the date.
- If start-up throws, the script removes the `js` class so every view shows.
- `prefers-reduced-motion: reduce` shortens every animation and transition to 1ms: the poster is simply there, numbers change without ticking, underlines change without stretching.
- Animate only `transform` and `opacity`. Do not add scroll-linked parallax to the hero photograph; the fade into black is static.
