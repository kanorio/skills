# Motion

Motion in this style is quick and exact, like a fast tool responding: the hero arrives once, hover answers in about a tenth of a second, and nothing loops, bounces, glows or drifts.

## Tokens

| Token | Value | Use |
|---|---|---|
| `--dur-fast` | 120ms | hover colors, rings, button backgrounds |
| `--dur-base` | 200ms | arrows sliding, FAQ icons, the header hairline |
| `--dur-slow` | 560ms | the hero entrance |
| `--ease` | cubic-bezier(0.2, 0.8, 0.2, 1) | everything: a crisp start and a short, firm landing |

## What moves

| Element | Effect | Trigger |
|---|---|---|
| `.enter` (headline, buttons, the three hero lines) | fades in and rises 10px, 70ms apart by `--i` | page load, as keyframes |
| `.orb` (the hero mark) | fades in from 96% scale over 900ms | page load, as keyframes |
| `.go` arrows | move 3px right | hover on their link or button |
| Header | a hairline appears under it | scrolled past 8px |
| FAQ icon | plus turns 45 degrees into a cross | open |
| Header dropdown chevron | turns over; the panel appears without animation | click |
| Customer reel | scrolls by one card (instantly with reduced motion); the progress bar follows | arrow click or swipe |
| Buttons, nav links, filters, tiles, rows | background, ring or border color changes | hover |

Sections below the hero do not animate in: they are simply there when you scroll. Entrances use `@keyframes`, not transitions on a class added at load: a class added in the same frame as the first paint never transitions. No parallax, no scroll-jacking, no animated gradients, no carousels, no typing effects in headlines.

## Fallbacks

- Entrance styles apply only under the `js` class, so everything is visible without JavaScript; a script error before the first view is shown removes the class.
- `prefers-reduced-motion: reduce` sets every duration and delay to 1ms.
- Animate only `opacity` and `transform`.
