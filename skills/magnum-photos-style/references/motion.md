# Motion

Motion here is slow and quiet, like a print coming up in the developer tray: the opening photograph develops from a pale, flat grey into its full contrast, sections arrive once as you reach them, and everything else answers a click without fuss.

## Tokens

| Token | Value | Use |
|---|---|---|
| `--dur-fast` | 160ms | button fills, hover colour |
| `--dur-base` | 360ms | underlines under links, rows indenting, cards rising, the menu and viewer fading in, prints lifting |
| `--dur-slow` | 1200ms | photographs developing |
| `--ease` | cubic-bezier(0.25, 0.6, 0.2, 1) | everything |

## What moves

| Element | Effect | Trigger |
|---|---|---|
| `.hero-img` | develops: fades in from brightness 1.7 and contrast 0.55 to normal | page load (keyframes) |
| `.reveal` and its pictures | the block rises 14px and fades in; its pictures develop | entering the viewport, once |
| `.nav a::after` | a 1px underline draws from the left | hover, current page |
| `.thumb img`, `.reel img` | fades to 86 to 90% | hover |
| `.face` | scales to 1.05 | hover on a photographer |
| `.person`, `.letter` | rise in, 30ms apart | the status filter changes |
| `.framed` | lifts 4px | hover on a print |
| `.wcard` | its pale ground darkens 3% | hover |
| `.btn` | the teal hairline turns solid with a faint teal fill | hover |
| `.more summary svg` | the plus turns into a cross | details open |
| `.strip` | smooth scroll by one page | chevron buttons |
| Menu sheet, viewer | fade in | open |
| `.success` | rises in | a form is sent |

No parallax, no Ken Burns zooms on photographs, no autoplaying slideshows, no video backgrounds, no hover overlays that darken pictures.

## Fallbacks

- Entrances use `@keyframes`, never transitions: a class added while the page loads would skip a transition.
- Reveal styles apply only under the `js` class, so everything is visible without JavaScript; a timer marks every `.reveal` as shown after 2.5 seconds in case the observer never fires (sandboxed frames, print, screenshots).
- If the script fails before the first view is shown, the `js` class is removed and every view is shown in order.
- `prefers-reduced-motion: reduce` removes every animation and transition and shows hidden reveals at once. Pictures appear already developed.
- Animate only `opacity`, `transform` and `filter`. Layout and type sizes never animate.
- The letter bar is the only fixed element. Full-page screenshots paint fixed elements in the middle of the page, so it carries `data-capture-hide` and screenshot tools hide it before a full-page capture; the footer keeps room for it with `padding-bottom: var(--bar-h)`.
