# Motion

Motion is crisp and short, like objects being placed on a desk: the hero posters settle one after another, sections rise into view once, and controls over pictures lift a little when you reach for them. Two things move on their own, the hero reel and the row of names; both are slow and both have a pause button.

## Tokens

| Token | Value | Use |
|---|---|---|
| `--dur-fast` | 150ms | hover fills on buttons, chips and round buttons |
| `--dur-base` | 300ms | arrows in links, labels and floating controls on tiles, the pointer, the question arrow, the menu chevron |
| `--dur-slow` | 700ms | entrances and reveals |
| `--ease` | cubic-bezier(0.22, 1, 0.36, 1) | everything (a fast start and a long, soft landing) |

The hero posters use 900ms with the same easing; pictures zoom over 1.2s on hover so the movement is felt more than seen.

## What moves

| Element | Effect | Trigger |
|---|---|---|
| `.reel-track .poster` | each poster rises 28px from 97% scale and fades in, 70ms apart (`--i`) | page load (keyframes) |
| `.prompt .typed`, `.caret` | the hero line types itself once, 45ms a letter; the blue caret blinks | page load |
| `#reel-view` | drifts left about 20px a second and loops; the round arrows step one poster; touching or scrolling it holds the drift for a moment | always, until paused |
| `.enter` | rises 16px and fades in, 90ms apart (`--i`) | page load, on page heads |
| `.reveal` | rises 16px and fades in | entering the viewport, once |
| `.pop` | list items rise 14px, 60ms apart | every filter change |
| `.tile img`, `.story-img img`, `.rail-img img`, `.post-img img` | scale to 1.03 | hover |
| `.tile .lbl` | rises 6px and fades in | hover or keyboard focus; always shown on touch screens |
| `.tile .float` | lifts 4px | hover |
| `.tile .pointer` | moves 6px up and left, toward its control | hover |
| `.arrow-link .icon` | moves 3px right | hover |
| `.nav-btn .icon` | the chevron turns over | the product menu opens |
| `.feat-art img` | the tilted posters turn a little toward you | hover |
| `.marquee-track` | slides left in a 48-second loop | always, until paused |
| `.faq summary .icon` | the arrow turns to point up | open |
| `.rail` | scrolls one card per arrow press (smooth) | the round buttons |

No parallax, no scroll-jacking, no video backgrounds, no cursor followers, and no typing text beyond the hero line. Nothing else advances on its own: the rail, the tabs and the stories move only when asked.

## Fallbacks

- Entrances use `@keyframes`, never transitions: a class added while the page loads would skip a transition.
- Reveal styles apply only under the `js` class, so everything is visible without JavaScript; a timer marks every `.reveal` as shown after 2.5 seconds in case the observer never fires (sandboxed frames, print, screenshots).
- `prefers-reduced-motion: reduce` cuts every animation and transition to an instant, stops the marquee and turns it into a still row you can scroll, hides its repeated names and both pause buttons, keeps the hero reel still (the arrows still step it), shows the hero line complete with a still caret, and skips the observer so reveals show at once.
- Animate only `opacity` and `transform`. Layout, colours and type sizes never animate.
- Do not use `position: fixed`, `background-attachment: fixed` or sticky bars at the bottom of the screen: full-page screenshots and some phones paint them only on the first screen. The header is the only sticky element, at the top.
