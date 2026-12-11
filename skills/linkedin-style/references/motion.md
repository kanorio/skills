# Motion

Motion here is utility, not decoration: it confirms that something changed and never performs. Most of the page does not move at all.

## Durations and easing

| Token | Value | Used for |
|---|---|---|
| `--motion-fast` | 120ms | Hover washes on pills and rows, the alert switch, outline thickening |
| `--motion-base` | 200ms | View change fade, menu sheet, FAQ chevrons, the slim role bar, the chat chevron |
| `--motion-slow` | 360ms | Story slide cross-fade |
| `--ease` | `cubic-bezier(0.3, 0, 0.2, 1)` | Everything: quick start, soft landing |

## What moves and why

- **View change:** the new view fades up 6px (`view-in` keyframes). It tells the reader the page changed without a full reload feel.
- **Hover and press:** pills fill or thicken their outline; list rows and tiles take a pale wash; tiles gain a soft shadow. No scaling.
- **Selected row:** the tint and blue edge appear without delay; the detail panel updates in place, never slides.
- **Slim role bar:** slides down from under the header when the title scrolls out, and back up when it returns.
- **Menu sheet:** slides in 24px from the right with a fade (keyframes, because it starts on open).
- **Carousel:** scroll-snap with smooth scrolling from the arrow buttons; the arrows fade out at the ends.
- **Stories:** cross-fade between slides; no automatic rotation.
- **FAQ and chat:** the chevron rotates 180 degrees; the content appears at once.

Nothing autoplays, nothing parallaxes, nothing counts up.

## Fallbacks

- **Without JavaScript:** every view is visible in order, the carousel scrolls by hand (arrows hide with `.needs-js`), FAQ rows open natively, and the first item fills the detail panel.
- **Reduced motion:** `prefers-reduced-motion: reduce` removes every animation and transition and turns smooth scrolling into jumps. State changes still show instantly.
- **Entrance animations** use keyframes, not classes added on load, so they play in a fresh page and in screenshots.
