# Motion

Almost nothing moves, and what does is quick and quiet: a picture fading in, a page sliding aside, a plus turning into a cross. The work holds still.

## Timing

| Token | Value | Used for |
|---|---|---|
| `--fast` | 150ms | hover colour on links, the wordmark fading into the bars |
| `--base` | 300ms | the push menu, the plus turning, accordions opening |
| `--slow` | 600ms | stream pictures fading in |
| `--ease` | `cubic-bezier(.2, .7, .2, 1)` | everything |

## What moves

- **Stream pictures** fade in once (`fade` keyframes, `--slow`) as the page is drawn.
- **Wordmark to bars**: when the page scrolls past 40px (`html.scrolled`) or the pointer reaches the mark, the lowercase wordmark fades out and three thick bars fade in, in the same place.
- **Push menu**: `html.menu-open` moves `#page` right by `--push` (180px, 150px on phones) and fades in the side links. Escape or a second press closes it.
- **Accordions** (footer, roster, office details): the panel drops 12px and fades in (`drop` keyframes); the `.plus` rotates 45 degrees into a cross.
- **Search placeholder** changes to the next example word every 2.6 seconds while the field is empty and not focused. Text only, no animation.
- **Reel**: on wide screens the vertical wheel scrolls the reel sideways until it reaches an end, then the page scrolls as usual. No inertia or snapping of its own.
- **Hover**: grey words turn black. Colour only, no movement, no zoom on pictures.

All entrance effects are keyframe animations, never transitions on a class added at load (those do not play).

## What never moves

The header position, the categories, the project squares, titles, tables, forms and error messages. No parallax, no scroll-jacking, no autoplaying slides or video, no cursor followers, no hover zoom.

## Without JavaScript

The `js` class is added by the script. Without it every view shows in normal flow, one after another; the reel still scrolls sideways natively (trackpad, Shift with the wheel, or arrow keys once it has focus), journal texts are not clamped, the menu is a plain row of links under the header, the pictures in secondary slots fold away and every accordion still opens because it is a native `details`.

## Reduced motion

`prefers-reduced-motion: reduce` removes every animation and transition and turns smooth scrolling off. The menu still opens, views still switch and accordions still open; they simply appear.
