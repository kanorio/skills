# Motion

Motion in this style is quick and practical, with a small bounce on things you touch. Rails glide, the spotlight changes on a gentle timer, hearts pop, and cards lift their shadow; nothing drifts, loops or demands attention, except the slow float of the 404 mark.

## Tokens

| Token | Value | Use |
|---|---|---|
| `--dur-fast` | 140ms | colour and border changes, button press, chevrons turning |
| `--dur-base` | 240ms | card shadow, card lift, tile lift, the play disc |
| `--dur-slow` | 480ms | section rise, image zoom, the menu sheet |
| `--ease` | cubic-bezier(0.2, 0.8, 0.2, 1) | a soft stop for rises, zooms and rails |
| `--ease-pop` | cubic-bezier(0.34, 1.56, 0.64, 1) | a small overshoot for things you touch: hearts, spotlight tiles, featured cards |

## What moves

| Element | Effect | Trigger |
|---|---|---|
| `.reveal` blocks (home sections, plan cards) | rise 14px and fade in (`@keyframes rise`) | entering the viewport, once |
| Featured cards | lift 3px with a soft shadow, picture zooms 3% | hover |
| Product cards, shortcut cards | the soft shadow appears | hover |
| Buttons | darker red, press to 97% | hover, click |
| Hearts and the saved count | pop to 130% and back (`@keyframes pop`) | saving |
| Spotlight | slides scroll smoothly; the current tile scales up with a dark ring; autoplay every 7 seconds, paused on hover, focus, a tile click or the pause button | tiles, arrow keys, autoplay |
| Rails | scroll 80% of their width; the arrow tabs show only when there is more | arrow tabs, swipe |
| Filter groups and FAQ rows | the chevron turns | opening |
| Video play disc | grows 8% | hover |
| Menu sheet | rises from the bottom | opening |
| 404 mark | floats and rocks slowly | always, except with reduced motion |

Entrance effects use `@keyframes`, not transitions: a class added during the first load does not start a transition, but it does start an animation.

No parallax, no auto-playing video, no count-ups, no confetti on submit, no hover effects that move text.

## Fallbacks

- Reveal styles only apply under the `js` class, so content is visible without JavaScript; without it the spotlight and rails are sideways scrollers and their controls are hidden.
- Start-up runs inside `try`; if it throws, the `js` class comes off and every view shows.
- A timer marks everything as revealed after 2.5 seconds, in case the observer never fires (sandboxed frames, print, screenshots).
- `prefers-reduced-motion: reduce` removes every animation and transition, shows reveals at once, scrolls the spotlight and rails without smoothing and starts the spotlight paused.
- Animate only `transform`, `opacity`, `box-shadow` and colours.
