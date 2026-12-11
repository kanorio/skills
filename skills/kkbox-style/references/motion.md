# Motion

Motion is slow and ambient on night pages and almost absent on paper pages. Nothing bounces; nothing moves on scroll except the header.

| Token | Value | Use |
|---|---|---|
| `--motion-fast` | 160 ms | Hover lift on pills and plan cards, chevrons, header fill |
| `--motion-base` | 280 ms | Sound switch columns, header background |
| `--motion-slow` | 640 ms | Hero copy entrance |
| `--ease` | cubic-bezier(0.22, 0.61, 0.36, 1) | Everything except linear loops |

## What moves

- **Layered shape**: the whole shape turns between -2 and 3 degrees over 44 s, while each of the five layers grows to 1.02 on its own period (17 to 31 s, alternating), so the thin outlines along the top-right edge widen and narrow like a slow breath. Keyframes only; it starts on load without JavaScript.
- **Hero copy**: rises 24 px and fades in once with keyframes (`rise`), not a class-triggered transition.
- **Scroll cue**: the 24 px line under "Scroll" draws down and fades every 2.2 s.
- **Cover rail** on the features page: the two copies of the cover row slide left at a constant speed (60 s per loop).
- **Sleeve lines**: four credit lines light up in cyan one after another on an 8 s step loop.
- **Playing track**: three 2 px bars scale between 30 and 100 percent while a row is previewing.
- **Pills and plan cards** lift 2 to 3 px on hover; chevrons rotate 180 degrees when a dropdown or answer opens.
- **Header**: fills with the page colour after 8 px of scroll on night pages; on the features page the navigation gives way to one pill after 480 px.

## Fallbacks

- `prefers-reduced-motion: reduce` stops every animation and transition: the shape, rail and bars stand still, and the first sleeve line stays lit.
- Without JavaScript every view is shown in order; the shape still drifts because it is pure CSS; dropdowns stay closed and the footer carries every link.
- Do not add scroll-triggered reveals: full-page screenshots and some readers never scroll, and the content would stay invisible.
