# Motion

Motion in this style is light and helpful: scenes cross-fade, sections rise into place once, icons and arrows nudge when you point at them. The art stays still except for one slowly turning starburst in the hero.

## Tokens

| Token | Value | Use |
|---|---|---|
| `--t-fast` | 160ms | hover and press colors, pins |
| `--t-base` | 320ms | icon lifts, arrow nudges, tile motifs |
| `--t-slow` | 700ms | scene cross-fades, reveals, the sheet rising |
| `--ease` | cubic-bezier(0.22, 0.8, 0.3, 1) | everything |

## What moves

| Element | Effect | Trigger |
|---|---|---|
| `.slide` | cross-fades to the next scene every 6 seconds | auto-advance on home; stops on pause, with reduced motion and on other views |
| `.hero .spin` | the starburst turns once every 80 seconds | always, only with motion allowed |
| `.rv` | fades in and rises 18px with the `rise` keyframes | entering the viewport, once |
| `.sheet` | rises the same way | each time an inner view opens |
| Icon bar icons | lift 2px | hover |
| `.more` and `.btn-g` arrows | nudge 4px right | hover |
| `.fcard` tile art | scales to 1.05 | hover |
| `.pin` | grows and turns vermilion | hover, selection |
| `.daydot` | lifts 2px | hover |
| FAQ circled plus | becomes a minus | open |

No parallax, no marquees, no animated gradients, no scroll-jacking. The grain is static.

## Fallbacks

- Reveals use keyframes, not class-triggered transitions, so they also play for content that is visible on load. They apply only under the `js` class, so everything is visible without JavaScript.
- A timer marks every `.rv` as revealed after 2.5 seconds, in case the observer never fires (sandboxed frames, print, screenshots).
- `prefers-reduced-motion: reduce` turns off every animation, shortens transitions to nothing and stops the scene carousel; the pause button stays for everyone.
- Animate only `opacity` and `transform`.
