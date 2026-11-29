# Motion

Motion here is quick and light, like flipping through pictures: tiles rise into place as they arrive, the Save pill slides in when you point at a picture, and a press gives a small bounce. Nothing waits for the motion; it is over in a fraction of a second.

## Tokens

| Token | Value | Use |
|---|---|---|
| `--dur-fast` | 120ms | button and chip fills, the button press |
| `--dur-base` | 200ms | the scrim and the Save pill on hover, the suggestions dropping in, the FAQ chevron, tab underlines |
| `--dur-slow` | 400ms | tiles rising, the menu sheet, the toast, the Save bounce |
| `--ease` | cubic-bezier(0.2, 0, 0, 1) | everything |

## What moves

| Element | Effect | Trigger |
|---|---|---|
| `.tile.enter` | rises 16px and fades in, 35ms apart (`--i`); the class is removed after 900ms so a relayout does not replay it | the script renders a wall |
| `.collage img` | rises and fades in, 90ms apart | page load (keyframes) |
| `.tile-media::after` | the scrim fades in | hover, focus inside the tile |
| `.tile .save` | fades in and drops 4px into place | hover, focus inside the tile |
| `.save.pop` | squeezes to 0.9 and springs back | pressing Save |
| like (heart) | fills red | pressing it |
| `.btn:active` | scales to 0.96 | press |
| `.suggest`, `.menu-pop` | drops 6px and fades in | focusing the search, opening a "⋯" or filter menu |
| `.sheet` | slides in from the right | opening the menu |
| `.toast` | rises 16px and fades in | saving, sharing |
| `.board:hover .cover img` | darkens a little | hover |
| `.tab`, category tabs | the ink underline appears | select |
| FAQ plus, chosen "+" chip | the plus turns 45 degrees into a cross | open, choose |
| `.cat-tile`, `.rchip` | the scrim deepens; the chip darkens a little | hover |

Nothing loops and nothing moves on its own: no auto-advancing carousels, parallax, infinite scroll or video backgrounds. "See more ideas" is a button.

## Fallbacks

- Entrances use `@keyframes`, not transitions, so they also play on elements the script adds and on the first paint.
- Without JavaScript the wall is CSS columns and every view is visible in order; nothing is hidden waiting for a reveal.
- `prefers-reduced-motion: reduce` removes every animation and transition; the Save pill still appears on hover, instantly.
- Animate only `opacity`, `transform`, `filter` and background colours of small controls. Layout and type sizes never animate.
- The fixed elements are the phone tab bar (bottom, below 600px; the page keeps room for it) and the toast, which exists only for a few seconds after an action and sits above the tab bar. Never use `background-attachment: fixed` (full-page screenshots paint it only on the first screen); a bar fixed to the bottom of the screen is fine when the brief needs one, as long as it adds `data-capture-hide` or sits at `bottom: 0` and leaves room for the footer.
