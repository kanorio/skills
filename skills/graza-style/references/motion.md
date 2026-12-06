# Motion

Motion is small and mechanical, like a label press: buttons press down into their checkered shadow, panels slide in, sections rise into place once, and two thin bands of type scroll slowly. Nothing bounces and nothing is tied to the scroll position.

## Tokens

| Token | Value | Use |
|---|---|---|
| `--fast` | 140ms | Button press, FAQ circle fill, accordion plus |
| `--base` | 260ms | Bag drawer slide, header background, theme change |
| `--slow` | 520ms | Sections rising into view, product photo zoom |
| `--ease` | `cubic-bezier(0.3, 0.7, 0.2, 1)` | A quick start and a soft landing, used for everything |

## What moves

- **Pill press.** On hover the face of a filled pill moves 1.5px towards its checkered shadow; on press it covers the shadow completely. The shadow never moves.
- **Reveal.** Elements with `.reveal` are transparent once the script has added the `js` class and rise 18px into place (`rise`, `--slow`) when they enter the viewport. A timed fallback reveals everything after 2.5 seconds.
- **Hero copy.** The headline and pill rise in on load with a 120ms stagger.
- **Ticker and marquee.** The ticker under the hero loops in 38 seconds, the marquee on the uses block in 30 seconds; both are decorative and `aria-hidden`; the markup holds one set and the script makes the copies for the loop.
- **Bag drawer.** Slides in from the right (`slidein`, `--base`).
- **Product photos.** Card photos zoom 3 percent on hover; colour swatches lift 3px.
- **Header.** Turns from transparent to the page colour once the home page scrolls past 40px.
- **FAQ and accordions.** The circle fills green and the plus turns into a cross; content appears without a height animation.

## Rules

- Animate transform and opacity only; the header changes colour, never size.
- Keep every movement under a second; nothing waits for an animation before it can be used.
- `prefers-reduced-motion: reduce` removes every animation and transition, stops the ticker and marquee, and shows reveals at once.
- Without JavaScript nothing is hidden, so nothing needs to animate in.
