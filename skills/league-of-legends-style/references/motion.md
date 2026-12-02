# Motion

Motion in this style is slow air and quick metal: mist drifts across the night, embers rise, and when you choose something the gold answers at once with a sweep, a glow or a frame that opens out. Nothing bounces.

## Tokens

| Token | Value | Use |
|---|---|---|
| `--fast` | 160ms | button fills, chip borders, icon opacity |
| `--base` | 320ms | the nav underline, the gold rule under the class picker, card frames, the framed button's outer frame, view fades |
| `--slow` | 700ms | section entrances, the ring's sweep, a hero stepping in, the map changing, card art growing |
| `--ease` | cubic-bezier(0.2, 0.7, 0.2, 1) | everything that moves; a fast start and a long, soft landing |

## What moves

| Element | Effect | Trigger |
|---|---|---|
| Hero mist (`.mist`) | drifts 9 percent sideways and back over 24 seconds | always, very slowly |
| Hero embers (`.embers`) | rise and fade over 9 seconds, then repeat | always; the only other loop |
| Sections and figures (`.reveal`) | rise 26px and fade in | entering the viewport, once |
| Views | fade in | changing route |
| The ring (`.ring .arc`) | the gold arc sweeps 230 degrees round to its rest position | choosing a class or an arrow |
| The hero in the ring (`.figure`) | slides in from the right and fades in | choosing a class |
| The map disc | the picture fades in | choosing a way to play |
| Class icons | lift 3px and light up | hover and the chosen class |
| Gold rule under the classes | slides to the chosen class | choosing a class |
| Hero cards | the figure grows 6 percent inside its scene; a double gold inset frame appears | hover and focus |
| News cards | the picture grows 5 percent | hover |
| Framed button | the outer frame opens from 6 to 9px | hover |
| Gold and arcane buttons | lighten and glow | hover |
| Ability tiles | the chosen tile lights up and lifts 2px, its label turns white; the hero slides into the framed preview and the caption fades in | click |
| Art gallery | the large picture fades to the chosen scene and tint; the rule slides | a thumbnail or an arrow |
| Guide marker (`.pin`) | the glowing ring glides across the board to the chosen spot; the caption fades in | a toggle |
| Promo strip | rises from the bottom once | page load |
| Menu | fades in over the page | the menu button |
| Nav links | a grey pill appears behind the link and the dropdown panel opens under the bar | hover and focus; the current section keeps the pill with a gold line |

No parallax, no autoplaying carousels, no counting numbers, no shaking, no particles following the cursor. On a deployed site a muted, looping video may replace the home scene when the brand has one: keep a still poster, no sound and no controls in the way, and show only the poster with reduced motion. The template never ships video.

## Fallbacks

- Every entrance uses `@keyframes`, not transitions, so it plays even when the class is added during page load. Restart a keyframe on repeat clicks by removing the class, reading `offsetWidth`, and adding it again (`.swap` in the script).
- Hidden starting states apply only under the `js` class, so everything is visible without JavaScript; a timer marks every `.reveal` as shown after 2.5 seconds in case the observer never fires.
- `prefers-reduced-motion: reduce` removes every animation and transition: mist and embers stand still, the ring and figures change in place, and nothing rises.
- Animate only `opacity` and `transform`.
- Only two elements are fixed: the full-screen menu (open only on request) and the promo strip at the bottom, which closes for good and which full-page screenshots leave out. The header is sticky at the top. Do not use `background-attachment: fixed`.
