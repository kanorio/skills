# Motion

Motion is bouncy and brief, like paper being pressed onto a board: things rise into place with a little overshoot, tiles wobble when you point at them, and the menu drops down from the tab. Nothing loops except the floating brand mark in the hero, and nothing is tied to the scroll position.

## Tokens

| Token | Value | Use |
|---|---|---|
| `--fast` | 160ms | Button and chip feedback, the FAQ plus turning, link underlines |
| `--base` | 320ms | Tile tilt and grow on hover, cut-outs lifting, the back-to-the-top object |
| `--slow` | 620ms | Sections rising into view |
| `--ease` | `cubic-bezier(0.34, 1.4, 0.64, 1)` | A soft overshoot used for every movement |

## What moves

- **Reveal.** Elements with `.reveal` start 24px low and transparent once the script has added the `js` class, and rise into place (`rise`, `--slow`) when they enter the viewport. A timed fallback reveals everything after 2.5 seconds, so nothing stays hidden if the observer never fires.
- **Tiles.** On hover a linked tile turns about 0.8 degrees and grows 1.5 percent; its cut-outs lift 6px. Recipe tiles turn the other way.
- **Buttons.** Buttons rest half a degree off straight; on hover they turn a little further and grow 3 percent. Pressed chips change color only.
- **Menu.** The green panel drops 30px from the top while fading in (`drop`, `--base`). The tab badge grows a few pixels on hover and shrinks once the page has scrolled.
- **Badges.** Product badges pop in from 40 percent scale when their row is shown.
- **Hero mark.** The brand mark in the hero bobs 8px up and down over five seconds.
- **FAQ.** The plus turns into a cross as the row opens; the answer appears without a height animation.
- **Back to the top.** The object lifts 10px on hover; the click scrolls smoothly to the top.

## Rules

- Animate transform, translate, rotate and opacity. The only height change is the tab badge, which is absolutely positioned and moves nothing else.
- Keep every movement under a second; nothing waits for an animation to finish before it can be used.
- `prefers-reduced-motion: reduce` removes every animation and transition, shows reveals at once, stops the bobbing mark and makes the back-to-the-top scroll instant.
- Without JavaScript nothing is hidden, so nothing needs to animate in.
