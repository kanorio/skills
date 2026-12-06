# Motion

Motion here is quick and plain, like turning pages in a portfolio: the hero cross-fades from one project to the next, tiles rise into place when the selection changes, and a swapped word rolls up into the sentence. Nothing moves for its own sake.

## Tokens

| Token | Value | Use |
|---|---|---|
| `--dur-fast` | 160ms | hover fills on buttons and chips, the option list appearing |
| `--dur-base` | 320ms | the word roll, label slides, arrows, the facts row, the menu sheet |
| `--dur-slow` | 700ms | tile entrances, reveals, the hero cross-fade |
| `--ease` | cubic-bezier(0.2, 0.7, 0.2, 1) | everything |

Pictures zoom on hover over 1.2s so the movement is felt more than seen.

## What moves

| Element | Effect | Trigger |
|---|---|---|
| `.slide` | cross-fades over 700ms | every six seconds, or a dot; pauses on hover and focus; never with reduced motion |
| `.pill` | fades in after 400ms | page load (keyframes) |
| `.pill.dock` | fades in | the hero leaves the window, or the work view opens |
| Pictures in tiles and cards | scale to 1.02 to 1.025 | hover |
| `.w` (a word of the sentence) | rolls up 0.35em and fades in | its value changes |
| `.word .chev` | turns 180 degrees | the list opens |
| `#fog` | fades in over the whole page | a sentence word opens its panel |
| `.sentence-wrap.is-open` | rises 16px into place at the bottom centre | the panel opens |
| `.tile.enter` | rises 16px and fades in, 50ms apart | every filter or layout change, and a cue sentence swapping its row |
| `.reveal` | rises 16px and fades in, 80ms apart through `--i` | entering the viewport, once |
| `.btn .go` | moves 3px right | hover |
| `.index a` | turns grey and indents 10px | hover |
| `#p-facts` | drops in | "About the project" |
| The plus on that button | turns into a cross | open |
| `.rows svg` | slides in from the left | hover or focus on a studio row |
| Menu sheet | fades in | open |

The hero is the one thing that advances by itself. No parallax, no video backgrounds, no cursor followers, no text that types itself.

## Fallbacks

- Entrances use `@keyframes`, not transitions: a class added while the page loads would skip a transition.
- Reveal styles apply only under the `js` class, so everything is visible without JavaScript; a timer marks every `.reveal` as shown after 1.2 seconds in case the observer never fires (sandboxed frames, print, screenshots).
- `prefers-reduced-motion: reduce` removes every animation and transition and shows hidden reveals at once. The hero stays on its first project; the words and the tiles simply appear.
- Animate only `opacity` and `transform`. Grid layout, type sizes and colours never animate.
- Fixed to the window: the docked sentence pill, the fog and panel while a sentence is open, and the "About the project" button on phones. Keep the pill small and centred so it never covers a caption for long, and give it the `dock` class: full-page screenshots hide bottom-anchored fixed elements. Never use `background-attachment: fixed`.
