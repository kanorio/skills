# Motion

Motion is sparse and mechanical: things slide a few pixels, fade in, or ink in as the reader arrives. Nothing loops except the typing caret, nothing bounces, and nothing moves on its own after the page settles.

## Tokens

| Token | Value | Use |
|---|---|---|
| `--fast` | 140ms | button, chip and square-button fills on hover |
| `--base` | 280ms | view and dialog fade-ins, panel swaps, arrow slides, the index name slide, the accordion cross |
| `--slow` | 700ms | statement words and numbered rows turning from pale to charcoal |
| `--ease` | `cubic-bezier(.2,.7,.1,1)` | every transition and animation except the typing steps |

## What moves

- **Views:** each view fades in and rises 12px when it opens (`@keyframes show`), only under the `js` class.
- **Menu and search:** the full-screen sheets fade in the same way when opened.
- **Featured panel:** switching tabs or pressing the arrows swaps the label, title, drawing and captions with the same fade (`.panel.swap`).
- **Statement:** each word of the front page statement turns from `--faint` to `--text` as it passes about 85 percent of the screen height, so the paragraph inks in as the reader scrolls. The work is done in one `requestAnimationFrame` per scroll.
- **Numbered list:** on the platform page each capital phrase lights up when it passes about 72 percent of the screen height.
- **Index rows:** a product name slides 10px right on hover.
- **Arrows:** the arrow in line links, bar buttons and circled card arrows slides 5px right on hover.
- **Typed headline:** on the careers page the two lines type themselves once, the second after the first, then a caret blinks.
- **Quote rail:** the round arrows scroll the rail by one card, smoothly.
- **Accordion:** the plus rotates into a cross when a question opens.

The header does not animate: it switches between transparent, white and charcoal as the view changes. The giant words, photographs and drawings never move.

## Fallbacks

- `prefers-reduced-motion: reduce` shortens every animation and transition to almost nothing, shows all statement words and numbered rows inked in at once, types the careers headline instantly without a blinking caret, and scrolls the quote rail without smoothing.
- Without JavaScript every view is shown in order, the statement is fully charcoal, and the first item of every generated list is already in the HTML.
- A script error removes the `js` class, so the page falls back to the same complete, static state.
