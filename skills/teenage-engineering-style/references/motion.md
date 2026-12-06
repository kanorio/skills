# Motion

Motion is small and mechanical, like a switch or a dial: things fade, slide a few pixels or turn a quarter. Nothing bounces, nothing loops for decoration, and the only thing that runs on its own is a countdown.

## Tokens

| Token | Value | Use |
|---|---|---|
| `--fast` | 120 ms | colour changes on filters and links, button presses |
| `--base` | 240 ms | slides, the menu, a drawer pulling out, the cart tab |
| `--slow` | 600 ms | a view fading in, a render scaling on hover |
| `--ease` | `cubic-bezier(.2, 0, 0, 1)` | everything |

## What moves and why

- **View change**: the new view fades in over `--slow`; the ground colour of the header and page changes with it over `--base`. The page scrolls to the top without smooth scrolling.
- **Cabinet drawers**: pressing a drawer pulls it towards the viewer (scale 1.035, up 2.5 percent, a soft shadow below) and shows its note beside the cabinet. Pressing another drawer pushes the first back. Locked drawers do not move; they only show their "opens on" note.
- **Countdowns**: every `[data-countdown]` rewrites its text once a second. Tabular figures keep the width steady.
- **Cart tab**: on desktop, once the header scrolls out of view, the cart tab slides in from the right edge over `--base`, and slides out when the header returns.
- **Product tiles**: the render scales to 1.04 on hover. The plus button turns 90 degrees for half a second after a product is added.
- **Gallery**: slides cross-fade over `--base`; arrows and dots change the slide.
- **Menu**: the phone menu fades in over `--base`.
- **Filters and links**: colour only, over `--fast`.

## Fallbacks

- `prefers-reduced-motion: reduce` removes every animation and transition. Countdowns still tick, because they carry information, but nothing fades or scales.
- Without JavaScript nothing moves: every view is shown in order, all twelve drawer notes are listed beside the cabinet, and the gallery slides stack in one place with the last one showing.
- Never animate layout properties; transforms and opacity only.
