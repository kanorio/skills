# Motion

Things settle into place once, slowly, the way a photograph is laid on a table. Nothing loops, bounces or follows the cursor.

## Timing

| Token | Value | Used for |
|---|---|---|
| `--fast` | 160ms | hover colour on links, buttons and filters |
| `--base` | 320ms | the drawer sliding in, the page colours changing with the theme |
| `--slow` | 900ms | reveals as prints and captions come into view |
| `--ease` | `cubic-bezier(.25, .6, .3, 1)` | everything |

## What moves

- **Reveals** (`.reveal` → `.in`): rise 16px and fade in with the `rise` keyframes, staggered by `--i` × 110ms inside a row. An IntersectionObserver adds `.in` once; a 2.5 s timer adds it to anything left, so nothing stays invisible.
- **Hero photographs** fade in (`fade`, 1.2 s) when their view becomes active.
- **Drawer** slides in from the left (`slide-in`) over a soft veil.
- **News card** rises in (`rise`, after 0.4 s) in the bottom corner of the home page.
- **Hero arrows** swap the picture in place; the new one fades in with the same `fade`.
- **Hover**: buttons fill with the text colour, links and filter words turn red, the Book button brightens. Colour only, no movement.

All entrance effects are keyframe animations, never transitions on a class added at load (those do not play).

## What never moves

The header, the seal, the tab, the striped footer, the calendar, forms and error tags. No parallax, no scroll-jacking, no autoplaying slides or video, no tilt on prints.

## Without JavaScript

The `js` class is added by the script. Without it every view, panel and reveal shows in normal flow and fully opaque; only the interactive extras (filters, tabs, lightbox, calendar) are inert, with plain lists and native date fields in their place.

## Reduced motion

`prefers-reduced-motion: reduce` removes every animation and transition and sets reveals to full opacity at once. Views still switch, the drawer still opens; they simply appear.
