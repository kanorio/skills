# Motion

Motion in this style feels like a remote control: things answer quickly, settle without bounce, and the pictures move more than the interface. Nothing plays sound by itself. Only the poster wall drifts and a title's artwork pushes in slowly, like a muted preview with a pause button.

## Tokens

| Token | Value | Use |
|---|---|---|
| `--dur-fast` (`--fast`) | 150ms | colors, outlines, the floating label, arrow and chevron nudges |
| `--dur-base` (`--base`) | 250ms | the FAQ plus, the search field opening, the menu and dialog, help answers |
| `--dur-slow` (`--slow`) | 450ms | view fades, picture zoom inside posters and thumbnails, success boxes, the Up next card |
| `--ease` | cubic-bezier(0.2, 0.7, 0.2, 1) | a quick start and a long, soft stop |

## What moves

| Element | Effect | Trigger |
|---|---|---|
| Poster wall | drifts 3 to 4% over 90 seconds and back (`@keyframes drift`, the `translate` property, so the 3D tilt stays) | always, unless reduced motion |
| Title-page artwork | pushes in 8% over 40 seconds and back (`@keyframes push`); the round pause button stops it | while the title page is open |
| Posters and thumbnails | the picture zooms 4 to 5% inside its frame | hover or keyboard focus |
| Row title chevrons | slide 3px to the right | hover |
| Row arrows | appear only when there is more to scroll; scroll 90% of the row | click |
| Search | the field opens to 130 to 210px | the search button |
| FAQ | the plus turns 45 degrees into a cross; the answer fades down 6px (`@keyframes open`) | opening a question |
| Help topics | the chevron flips; the answer fades down | opening a question |
| Dialog, menu, success boxes | rise 14px and fade in from 98% scale (`@keyframes pop`) | opening |
| Up next card | rises 16px and fades in (`@keyframes rise`) | the article opens |
| Docked Join Now | rises 16px and fades in | the screen's own form scrolls out of view (an `IntersectionObserver`) |
| Views | fade in (`@keyframes fade`) | route change |
| Player | the big play button fades out while playing and back on hover | play and pause |

Entrance effects use `@keyframes`, not transitions: a class added during the first load does not start a transition, but it does start an animation.

No parallax, no scroll-triggered reveals, no autoplaying sound, no count-ups, no carousels that move by themselves. Content never waits for an animation to be readable.

## Fallbacks

- Without JavaScript every view is shown one after another; the poster wall, numbered posters, the catalog grid, the static title page with its episodes, the FAQ, the journal and every form are readable. Arrows, search, chips, the season picker, the section nav, the dock and the preview controls are hidden.
- `prefers-reduced-motion: reduce` removes every animation and transition: the wall and the title artwork stand still, views appear without fading.
- Animate only `transform`, `translate`, `scale`, `opacity` and colors.
