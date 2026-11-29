# Motion

Motion here is slow and continuous, like walking along a curved wall: the hero picture drifts, the title rises once, Video bands change still quietly, and buttons fill with a colour sweep. Everything eases out over a long tail. Nothing bounces, nothing snaps.

## Tokens

| Token | Value | Use |
|---|---|---|
| `--fast` | 180ms | icon buttons, field underlines, round arrows filling |
| `--base` | 450ms | arrows moving on hover, nav underlines, the header turning solid or tucking away, dialogs and fact panels opening, text colour inside buttons |
| `--slow` | 1100ms | the title rising, reveals, pictures scaling on hover, the button colour sweep |
| `--ease` | cubic-bezier(0.22, 1, 0.36, 1) | everything: a quick start and a long, soft settle |

The hero drift takes 26 seconds each way; Video band stills hold for 7 seconds and cross-fade over 1.4 seconds; film chapters last 7 seconds.

## What moves

| Element | Effect | Trigger |
|---|---|---|
| `.hero.drift > img` | scales from 1.08 to 1 and slides 1.5% sideways, back and forth (`@keyframes drift`) | page load; the frosted pause button stops it |
| `.hero .giant` | each line (or the single page name) rises 0.3em and fades in, 110ms apart (`@keyframes rise`) | view opens |
| `.film.ambient` | the next still cross-fades in and settles from 1.07 to 1 (`@keyframes settle`) | on screen, unless paused or reduced motion |
| `#player .film` | stills settle, the chapter line fills (`@keyframes fill`), the next chapter starts when it ends; stops on the last | the watch disc |
| `.btn` | a vertical gradient (button colour, light green, teal, opposite colour) slides up through it and the label switches colour | hover |
| `.watch` | scales to 1.06 and brightens | hover on the disc or its thumbnail |
| `.reveal` | rises 28px and fades in | entering the viewport, once |
| Pictures in cells, cards, slides, portraits and thumbnails | scale to 1.03 to 1.05 | hover |
| `.ctitle .i`, `.xname .i`, `.more .i` | the arrow moves 4 to 5px right | hover |
| `.nav a::after` | a hairline draws from the left | hover, current page |
| `.site-header` | clear to translucent black with blur; links and tools fade out while scrolling down and back in when scrolling up | scroll |
| Carousel and slider | smooth scroll to the next slide (scroll-snap does the settling) | arrows, dots, arrow keys, swipe |
| Dialogs, fact panels | fade and rise 12px | open |
| Role plus, factbar plus | turns 45 degrees into a cross | open |

No sound, no parallax, no ticking counters, no cursor effects.

## Fallbacks

- Entrances use `@keyframes`, not transitions: a class added while the page loads would skip a transition.
- Views, reveals, the factbar and the film controls depend on the `js` class; without JavaScript every view shows in order, Video bands show their first still, fact panels show as sections and the carousel scrolls by hand. If the script throws before the first view is shown, the `js` class is removed again.
- A timer marks every reveal as shown after 2.5 seconds, in case the observer never fires (sandboxed frames, print, screenshots).
- `prefers-reduced-motion: reduce` shortens every animation and transition to nothing, stops the hero drift and the Video bands (their pause buttons hide), shows reveals at once, and the player changes still only from its chapter lines.
- Animate only `opacity`, `transform` and `background-position`. Layout and type sizes never animate.
- The factbar is the only element fixed to the bottom of the screen, and only on the project view; it carries `data-capture-hide` so full-page screenshots leave it out. Do not add `background-attachment: fixed`.
