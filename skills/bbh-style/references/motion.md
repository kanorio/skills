# Motion

Motion is slow, quiet and mostly photographic: the pictures move, the interface barely does.

## Durations and easing

| Token | Value | Used for |
|---|---|---|
| `--fast` | 160ms | tile and link hover fills, chevrons and plus icons turning |
| `--base` | 320ms | a view fading in, the menu grid unfolding, the veil, filter panels rising |
| `--slow` | 900ms | the hero crossfade, picture zoom on hover |
| `--ease` | `cubic-bezier(0.2, 0.7, 0.1, 1)` | everything except the logo strip (linear) |

## What moves and why

- **Hero reel.** One campaign at a time, crossfading every six seconds, each frame pushing in slowly by 7 percent over 16 seconds and back. Dots let visitors jump; focusing inside the reel pauses it. It stops on other views, and reduced motion stops the push-in too.
- **Tile row.** On home the full row folds to the logo and menu tiles once the reel scrolls away, and the link cells unfold again (the same 320ms slide and fade) when it comes back.
- **Picture zoom.** Work cards, room tiles and the next-project block scale their picture by 3 to 5 percent on hover. Text never moves.
- **Menu.** The link grid unfolds from the logo tile with a 10px slide and fade; the frosted veil fades in behind it. The menu tile swaps its three lines for a cross.
- **Filter panel.** Rises 14px and fades in under its button; the chevron turns over.
- **View change.** The new view's children fade in over 320ms (a keyframe animation, so it also plays on the first load).
- **Logo strip.** Client marks drift left at a steady pace, 38 seconds a loop.
- **Clocks.** Update every 20 seconds; the change is instant.
- **Accordions and bios.** Open instantly; the plus turns 45 degrees.

## Without JavaScript

Every view is visible in order, the first hero slide shows, clocks show their UTC offsets, the work grid shows every card and the link grid is always open. Nothing starts hidden that needs a script to appear.

## Reduced motion

`prefers-reduced-motion: reduce` removes every animation and transition, stops the hero on its current slide, scrolls the people strip without smoothing, and turns the logo strip into a still, wrapped row (the duplicate set is hidden).
