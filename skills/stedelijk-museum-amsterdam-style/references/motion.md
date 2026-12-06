# Motion

The page itself barely animates. What moves is type: long rows run sideways like a ticker, and the card columns under an outlined headline drift up and down. Both are slow enough to read and both stop when you point at them.

## Tokens

| Token | Value | Use |
|---|---|---|
| `--fast` | 150ms | hover changes: button fills, the row arrow nudging right, the accordion chevron |
| `--base` | 300ms | the menu sliding in, the view fade, the small wordmark appearing in the bar |
| `slow` | 28s | one cycle of the drifting card columns (34s for every second column) |
| `--ease` | cubic-bezier(0.2, 0, 0, 1) | everything that is not linear |

## What moves and why

- **Row ticker.** After the font loads, every row whose content is wider than the screen gets a cloned copy of its line and runs `marquee` (linear, endless) at about 80 pixels a second, so long and short rows move at the same speed. Rows that fit stay still. Hover or keyboard focus pauses the row. Recalculated after filters change, on resize and when a view opens. This is the style's signature movement: keep it.
- **Drifting columns.** `.drift` moves each column of cards between its top and its bottom (`ease-in-out`, alternate), neighbouring columns in opposite directions. Pointing at the block or tabbing into it pauses all four. A small note above the columns says so.
- **Row arrow.** Moves right by a tenth of an em on hover and focus.
- **Menu.** The dark panel slides 48px in from the right and fades in over `--base`; the page behind dims.
- **Views.** A new view fades in over `--base` (a keyframe, so it also plays on the first load).
- **Small wordmark.** Fades into the bar once the big wordmark has scrolled away.

Nothing bounces, scales, parallaxes or reveals on scroll. Pictures never animate.

## Without JavaScript

Rows wrap onto several lines instead of running, every view is shown one after another, the drifting columns still drift (pure CSS) and the menu button does nothing; the footer carries the same links.

## Reduced motion

`prefers-reduced-motion: reduce` removes every animation and transition: rows do not get a ticker copy and flow onto several lines like a paragraph (pictures stay inline and the arrow stays with the last word) so nothing is cut off, the columns stop and show all cards at full height, the menu appears without sliding and smooth scrolling is turned off.
