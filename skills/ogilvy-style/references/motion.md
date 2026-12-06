# Motion

Motion here is one big gesture and many small ones. The big gesture is the home page: the wordmark that fills the red screen shrinks and rises as you scroll until it lands on the header, while the reel pictures fade back and the red melts into white. Everything after that is small and quick: captions fading in, plus signs turning, red overlays on portraits, panels rising a few pixels into place.

## Tokens

| Token | Value | Use |
|---|---|---|
| `--fast` | 160ms | portrait overlays, floating field labels, hover colour on links and rows |
| `--base` | 320ms | header colour changes, the plus turning into a cross, panel and menu entrances, the header wordmark fading in |
| `--slow` | 700ms | tile, card and portrait entrances, the picture zoom on hover |
| `--ease` | cubic-bezier(0.2, 0.7, 0.2, 1) | everything except the reel drift |

The reel pictures drift with `ease-in-out` over 7, 9 and 11 seconds so the grid never moves in step.

## What moves

| Element | Effect | Trigger |
|---|---|---|
| `.big-mark` | fixed in the middle of the screen; moves up by half a screen and scales down to 21 percent as `--p` goes from 0 to 1, then hands over to the header wordmark | scroll over the first 55 percent of the reel; wide screens only; never with reduced motion |
| `.hdr .mark` | hidden while the reel wordmark is in flight (`.is-reel`), fades in when it lands | the same scroll |
| `.reel-grid` | fades to 15 percent opacity as the wordmark docks | the same scroll |
| `.reel-grid img` | slow zoom between 100 and 112 percent, alternating | always, on the reel and the office reel |
| `.hdr` | background and text colour change to match the band beneath (red, charcoal, transparent, white) | scroll and every view change |
| `.tile img` | grows 3.5 percent; the caption fades in over a dark gradient | hover and focus |
| `.tile`, `.idea`, `.person` | rise 16px and fade in, 40ms apart | when a view opens or a filter changes |
| `.p-hover` | red overlay fades in | hover and focus on a portrait |
| `.ic` in `.acc-btn` and `#info-btn` | turns 45 degrees from plus to cross | open and close |
| `.sheet`, `.menu` | rise 16px and fade in | an article or form panel opens; the menu opens |
| `.fld label` | floats up and shrinks above the field | focus or a value |
| `.idea .blk` | brightens slightly | hover |

## Fallbacks

- `prefers-reduced-motion: reduce` turns off every animation and transition. `syncHome()` (which drives the home page and the office pages) also returns early, so the wordmark stays in the middle of the red reel and the header shows its own wordmark from the start.
- At 760px and below the reel and manifesto are hidden and the home page starts at the mosaic, so the docking never runs on phones.
- Entrance animations are keyframes scoped to `.js .view.is-active`, so without JavaScript every tile, card and portrait is visible at once.
- The scroll handler is passive and throttled to one `requestAnimationFrame`; it only writes one custom property and two classes.
