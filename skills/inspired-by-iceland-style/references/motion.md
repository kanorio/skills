# Motion

Motion in this style is slow and sure, like a poster sliding into place: the giant headline rises into position when a view opens, photos lean in a little on hover, long arrows push forward, rails and the timeline glide sideways, and one line of the journal name drifts across the culture page. Nothing bounces, spins or loops for attention.

## Tokens

| Token | Value | Use |
|---|---|---|
| `--fast` | 140ms | button and link colour changes, map pins |
| `--base` | 260ms | arrows on links and cards, the menu fade, the accordion plus, column link notes, sector photo swaps |
| `--slow` | 640ms | the headline rise, photo scale on hover |
| `--ease` | cubic-bezier(0.2, 0.7, 0.2, 1) | everything: quick start, long soft landing |

## What moves

| Element | Effect | Trigger |
|---|---|---|
| Giant headlines (`.mega`, `.hh h1`, `.hero-plain h1`) | rise 28px and fade in (`rise` keyframes) | each time a view opens |
| Home column links (`.hh-col p`) | the note rises 8px and fades in | hover and keyboard focus; always visible on touch and phones |
| Feature cards (`.fcard`) | the photo scales to 1.03, the long arrow moves 8px right | hover |
| Story and event cards (`.sc`, `.ecard`) | the photo scales to 1.05 (1.04 on event cards) | hover |
| Arrow links (`.arrow-link`) | the arrow moves right | hover |
| Rails and timeline | scroll by most of a screen, smoothly | prev and next buttons; also scroll, swipe and keys |
| Menu dialog | fades in (`fade`) | the menu button |
| Accordions | the plus turns into a cross | opening |
| Journal line (`.ticker`) | the text moves left over 48 s, then repeats | always, unless reduced motion |
| Section links | smooth scroll to the section | `?section=` links and the sticky indexes |

Entrances use `@keyframes`, not transitions on a class added at load: a transition from a class set before the first paint never plays.

## Without JavaScript

The `js` class on `<html>` gates every hidden state. Without it every view renders one after another, the home rail shows its cards, each picture shows where its path is written (a view's opening picture) and the repeats the script fills stay empty boxes, script-built rails and the story grid show a short note with a link, tab panels show their first panel, the header shows its links inline on phones instead of the menu button, and accordions open natively. If the script fails during start-up, it removes the `js` class so the page falls back to the same state.

## Reduced motion

`prefers-reduced-motion: reduce` removes every animation and transition, stops the journal line, and makes rail, timeline and section scrolling instant. Layout, colours and states are identical.
