# Motion

Motion here belongs to the films. Stills cross-fade and drift slowly, as if a camera were breathing in front of the cloth, and a small square at the corner pauses them. Everything else is calm: the header tucks away and comes back, the menu panel slides in over a blurred page, words rise once, pictures lean in a little when you point at them.

## Tokens

| Token | Value | Use |
|---|---|---|
| `--fast` | 160ms | buttons, chips, fields, the pins |
| `--base` | 360ms | the header, the menu and filter panels, the dimming half on the threshold, the player's progress line, the looks counter |
| `--slow` | 1200ms | the cross-fade between stills, picture zoom on hover |
| `--still` | 6s | how long one still holds before the next |
| `--ease` | cubic-bezier(0.25, 0.1, 0.25, 1) | everything except the drift, which is linear |

## What moves

| Element | Effect | Trigger |
|---|---|---|
| `.film .frame.on` | drifts from scale 1.0 to 1.05 over the still, linearly | the film is playing |
| `.film .frame` | cross-fades over 1.2s; the outgoing still keeps its last size while it fades | every 6 seconds while playing |
| `.film-btn` | swaps play and pause, `aria-pressed` and its label | press |
| Films | play while at least 45% on screen, pause when they leave; a film the visitor paused stays paused | scrolling, view changes |
| `.player` | the time and the progress line follow the still; the chapter name changes | the still changes |
| `.site-header` | clear over the first picture; white with a hairline once the page moves; slides up while scrolling down past 320px and back while scrolling up | scrolling |
| `.half` on the threshold | the other half dims | pointing at one half |
| `.drawer`, `.sheet` | slide in 16px from their side and fade; the page behind blurs | open |
| `.reveal` | rises 12px and fades in over 0.9s; siblings stagger 100ms through `--i` | entering the viewport, once |
| Tiles, picture cards, film cards | the picture scales to 1.03 over 1.2s | hover |
| `.looks` | scrolls by one frame; the count and the progress line follow | previous, next, or a swipe |
| `#addbar` | appears at the foot of the screen whenever the main add button is off screen: on phones for every piece, on desktop for fragrance | scrolling |
| `.pin` | grows; other pins dim when the list is filtered | picking an address, filtering |

Nothing else loops. No auto-advancing product carousels, no parallax, no animated text, no counters.

## Fallbacks

- The first still of every film has `.on` in the markup, so a film without JavaScript is a photograph with its words. The control and the player bar only appear under the `js` class.
- Entrances use `@keyframes`, not transitions: a class added while the page loads would skip a transition.
- Reveal styles apply only under the `js` class. A timer marks every element as revealed after 2.5 seconds, in case the observer never fires (sandboxed frames, print, screenshots).
- `prefers-reduced-motion: reduce` removes every animation and transition and films never start by themselves; the control still changes the still when pressed.
- Animate only `opacity` and `transform` (and the pins' radius).
- Do not use real video files or `background-attachment: fixed` in the single file. The floating filter bar and add bar are sticky to the foot of their view; full-page screenshots hide them. On a deployed site, a real film may replace the stills: keep the same control, poster (the first still), player bar and reduced-motion rule, and give it captions.
