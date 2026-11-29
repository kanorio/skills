# Motion

Motion here is functional and quick: things slide in place, pills fill, the carousel cross-fades. Nothing bounces, nothing parallaxes.

## Tokens

| Token | Value | Use |
|---|---|---|
| `--fast` | 160ms | pill and filter fills, hover states |
| `--base` | 320ms | nav underlines, poster lift, the plus turning into a cross |
| `--slow` | 700ms | carousel cross-fade, the slide copy rising, news picture zoom |
| `--ease` | `cubic-bezier(0.2, 0.7, 0.2, 1)` | everything |

## What moves and why

- **Carousel.** Slides cross-fade over `--slow`; the copy of the active slide rises 16px with a keyframe animation (`rise`), so it also plays on the first load. It advances every 6 seconds only while home is the active view, pauses on hover and on keyboard focus, and restarts after a manual change. Arrows, dots and swipe work at any time.
- **Nav underline.** A 2px line grows under the hovered or current link.
- **Posters and tiles** lift 3 to 4px on hover.
- **Ticket rows.** The coral plus turns 45 degrees into a cross when details open; FAQ pluses do the same.
- **Radio.** Three level bars bounce on the cover while a show plays. It is decoration for a sample without audio; with real audio, drive it from the player's state.
- **News pictures** zoom 3% on hover.

Animate `transform` and `opacity` only (the nav underline uses `background-size`, which does not trigger layout).

## Without JavaScript

The first slide shows with its copy; arrows and dots are hidden. All views are stacked and visible; posters show their resting dot grid from CSS (`radial-gradient`); the agenda shows the full event list without the month panel.

## Reduced motion

`prefers-reduced-motion: reduce` turns animations off and transitions down to 1ms: the carousel does not advance by itself, the slide copy appears in place, and level bars stand still at mid height. Manual carousel controls still switch slides instantly.
