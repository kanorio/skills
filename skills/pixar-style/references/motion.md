# Motion

Motion is quiet and slow, like a film fading up. Pictures fade in, titles rise a few pixels, and hover makes a picture lean in very slightly. Nothing bounces, nothing slides in from the side, nothing moves on scroll.

## Tokens

| Token | Value | Used for |
|---|---|---|
| `--motion-fast` | 160ms | Dropdown menus opening and closing, button opacity on hover. |
| `--motion-base` | 320ms | Poster zoom on hover, the accordion icon turning. |
| `--motion-slow` | 900ms | The hero picture fading in, the hero title rising, banner and tile zoom on hover. |
| `--ease` | `cubic-bezier(0.25, 0.1, 0.25, 1)` | Everything. A plain ease, no overshoot. |

## What moves

- **Hero, on every view change.** The picture fades from 0 to 1 over `--motion-slow`; the title rises 10px and fades in over the same time, 120ms later. This is the only entrance animation, and it replays when a view opens so each page feels like a new scene.
- **Dropdowns.** Hover or focus on a menu item fades its panel in over `--motion-fast`; the menu item gets a hairline underline.
- **Picture links.** Banners and tiles scale their picture to 1.03 over `--motion-slow`; posters scale to 1.04 over `--motion-base`. The frame stays still, only the picture inside moves.
- **Buttons.** Opacity drops to about 0.8 on hover. No colour change, no lift, no shadow.
- **Accordions.** The plus turns 45 degrees into a cross (chevrons turn 180 degrees); the answer appears without height animation.
- **Trailer player.** The thin bar under the still fills over 12 seconds, linear, to suggest playback.
- **Route change.** The page jumps to the top instantly (no smooth scroll); in-page anchors scroll smoothly.

Never animate on scroll, never parallax the hero, never autoplay a slideshow.

## Fallbacks

- **Without JavaScript:** every view is visible one after another, the hero pictures and titles are simply there, accordions and dropdowns work with `<details>` and `:focus-within`.
- **Reduced motion:** `prefers-reduced-motion: reduce` switches off every animation and transition and smooth scrolling; the hero shows at once.
- **Slow connections:** each picture slot has a `--control` background, so an unloaded picture is a calm grey block, not a hole.
