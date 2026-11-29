# Motion

Motion here is quick and physical, like a door swinging open: things rise into place once, buttons lift and press, photographs snap to the next picture. Nothing floats, loops or drifts.

## Timing

| Token | Value | Used for |
|---|---|---|
| `--fast` | 160ms | Button lift and press, tab changes, the header and chapter index turning solid |
| `--base` | 420ms | Picture swaps in the split panel, slider and room page; the place list's buttons sliding in; the stamp tilt |
| `--slow` | 900ms | Reveals as sections come into view; tile picture zoom on hover |
| `--ease` | `cubic-bezier(0.2, 0.8, 0.2, 1)` | Everything: a fast start and a firm stop |

## What moves

- **Reveals** (`.reveal`): rise 0.5em and fade in once, staggered by `--i` (90ms apart). They use the `rise` keyframes, because a class added on page load does not play a transition.
- **Buttons** (`.btn`): hover lifts 2px up and left as the shadow grows to 6px; a press moves 4px down and right and the shadow disappears, so the button lands in its shadow.
- **Place list**: the open name turns red at once; its stamps (or framed buttons on touch screens) slide in from the left (`slide`, 420ms), the stamps grow 8% on hover, and the picture behind the list swaps to that place (`.swap`).
- **Picture swaps** (`.swap`): the new picture starts at 20% opacity and 103.5% scale and settles in 420ms. Used by the split panels, the slider and the room page's picture switcher.
- **Tiles**: the picture zooms to 104% on hover over 900ms.
- **Header**: fades from transparent to solid white in 160ms when the hero has scrolled under it.
- **The stamp**: tilts 8 degrees and grows 5% on hover.
- **Scrolling on home**: on wide screens with a mouse, `html.snap` adds `scroll-snap-type: y proximity`, so a scroll that ends near a page settles on it; the pager's links scroll smoothly. Phones and touch screens scroll freely, and nothing is ever `mandatory`.

## What never moves

Headlines once they are in place, the header's position, the pager, the footer, and any text over a photograph. No parallax, no autoplaying slider, no marquee, no cursor effects.

## Without JavaScript

Every view, the place list with all its buttons, the split panel rows and the plain lists of rooms, happenings and stories are visible in order. Reveals only hide content under `.js`, and a timer adds `.in` to every reveal after 2.5 seconds in case the observer never fires.

## Reduced motion

`prefers-reduced-motion: reduce` shortens every animation and transition to 1ms, shows reveals at full opacity, removes the button and stamp movement, keeps scroll snapping off, and makes in-page scrolling instant. Colour changes (the open name, the active row, the chosen index word) still happen, so nothing is lost.
