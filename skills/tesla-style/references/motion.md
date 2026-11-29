# Motion

Motion here is quiet: colours change, text settles into place, carousels glide. Nothing bounces and nothing grows on hover. The one thing that moves on its own is the hero carousel, and it stops for anyone who asks for less motion.

## Tokens

| Token | Value | Use |
|---|---|---|
| `--dur-fast` | 160ms | small state changes |
| `--dur-base` (`--t` with the easing) | 330ms | every hover and selection colour, the header turning clear or solid, the sub-navigation appearing, the mega panel, the menu, the swatch ring, the map zoom |
| `--dur-slow` | 700ms | text settling into a hero, reveals |
| `--ease` | cubic-bezier(0.45, 0, 0.1, 1) | everything: a firm start and a long, quiet finish |

One duration for every colour change is part of the look: buttons, links, choices, tabs and the header all answer at the same speed.

## What moves

| Element | Effect | Trigger |
|---|---|---|
| Hero name, sub-link and buttons | fade in and rise 14px (`rise`) | the view opens |
| Hero carousel | glides to the next slide every 7 seconds | on its own; paused while hovered or focused, when the tab is hidden, and never with reduced motion |
| Carousels and photo-card tracks | scroll with snap, smoothly | arrows, dots, swipes |
| Cards and sections further down | the same `rise` | scrolling them into view |
| Header | background and text colour cross-fade between clear and solid | scrolling from a picture onto the page |
| Product sub-navigation | fades in, turns solid black over black bands | the hero scrolling away; reaching a black band |
| Mega panel | drops 8px and fades in (`drop`), scrim fades in | opening |
| Mobile menu | slides in 40px from the right | opening |
| Detail dialog | `rise` | the + on a feature card |
| Progress tabs | the top bar thickens and the text darkens; the picture above swaps | choosing a step |
| Configurator drawing | paint colour cross-fades | choosing a paint |
| Map | scales by 25 percent per step | the zoom buttons |
| Buttons, links, choices, swatch rings | colour only | hover, focus, selection |
| FAQ and filter chevrons | turn 180 degrees | opening |
| Success messages | `rise` | a form is sent |

No parallax, no scroll-jacking, no counters that tick up, no hover lifts.

## Why keyframes

Entrances are keyframe animations, not transitions on a class. A class added while the page loads does not run a transition, so a transition-based entrance would never play on the first view; keyframes run every time a view is shown.

## Fallbacks

- Without JavaScript every view is visible in order, carousels scroll by touch or trackpad, the order form is open, feature-card details show on the cards, and all text, prices and answers are readable.
- `prefers-reduced-motion: reduce` cuts every animation and transition to 1ms, shows reveals at once, stops the hero carousel and makes scrolling instant.
- Animate only `opacity`, `transform`, `translate`, `scale`, `rotate`, `color` and `background-color`.
