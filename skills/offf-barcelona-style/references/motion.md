# Motion

Motion here is short and mechanical: colour swaps on strips, arrows that nudge along their own diagonal, and one slow drift in the hero. Nothing bounces, scales or blurs.

## Tokens

| Token | Value | Use |
|---|---|---|
| `--fast` | 120 ms | strip colour swaps, arrow nudges, chevrons, picture dimming |
| `--base` | 240 ms | view changes, the "More" panel, the menu, the corner wordmark stepping aside |
| scroll | one screen per layer | stacked blocks: CSS `position: sticky`, no script |
| `--slow` | 600 ms | reserved for one larger reveal per page, if you add one |
| `--ease` | `cubic-bezier(0.2, 0, 0, 1)` | everything |

## What moves and why

- **Strips** swap to black (or to grey when they are black) on hover and keyboard focus. It is the only hover state, so the bars read as buttons.
- **Diagonal arrows** move 2–4 px down and to the right on hover: they point where you are going.
- **Chevrons** in filter strips rotate 180° when their panel opens.
- **View changes** fade in over `--base` with a keyframe animation (`enter`), so it also plays on the first view.
- **The "More" panel** drops 6 px and fades in.
- **The hero** drifts the second photograph 70 px over 24 seconds, back and forth, inside the wordmark cuts. It is the only continuous motion.
- **Stacks** (`.stack > .layer`) pin each layer under the header for one screen of scrolling while the next layer slides up over it. It is plain CSS, so it works without JavaScript; on phones, on screens under 600 px tall and with reduced motion the layers simply follow each other.
- **The corner wordmark** fades out while the hero or the footer is in view, and back in after.
- **FAQ plus signs** turn 45° into a cross when a question opens.

## Fallbacks

- `prefers-reduced-motion: reduce` stops the hero drift and every keyframe, and cuts transitions to 1 ms; hover colours still change.
- Without JavaScript every view is shown one after another, the wordmark stays in the corner, and nothing animates except hover colours.
- Never add parallax, scroll-jacking or `background-attachment: fixed`.
