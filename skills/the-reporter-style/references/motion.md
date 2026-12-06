# Motion

Motion in this style is a page turning, not a show. Readers come for long text, so nothing moves while they read.

## Durations and easing

| Token | Value | Use |
|---|---|---|
| `--fast` | 140ms | colour changes on links, pills, icons and tabs |
| `--base` | 240ms | the menu drawer fade, toasts, success messages |
| `--slow` | 520ms | a view entering, picture zoom on hover, chart bars growing |
| `--ease` | `cubic-bezier(.25, .1, .25, 1)` | everything |

## What moves and why

- **View change.** The new view rises 12px and fades in (`rise`, 520ms) so the reader feels the page change without a flash. The page scrolls to the top, or to the band named by a right-edge index link.
- **Hover on cards.** The picture scales to 1.035 inside its frame over 520ms (only on devices that can hover) and the title turns red.
- **Editor's picks.** The side links swap the featured story at once; the text and picture change in place without a slide, because a sliding carousel pulls the eye away from the headline.
- **Photography carousel.** The arrows swap the picture and the title card in place, with no slide and no autoplay.
- **Chart bars** grow from the left once, when the story opens.
- **Menu drawer** fades in over the page at 240ms and closes on Escape, the close button or a link.
- **Toasts** (text size, saved, link copied) rise from the bottom and leave after 2.2 seconds; a new toast replaces the old one.
- **Forms.** The success message rises in place of the form; errors appear under their fields without moving anything.

Never: parallax, scroll-linked animation, autoplaying carousels, animated counters, entrance animations on every card, or anything that moves inside the article column.

## Without JavaScript

Views are shown in order and nothing waits for a script. The entrance keyframes run on the views themselves, so content never stays hidden if the script fails; initialisation runs inside `try` and an error removes the `js` class.

## Reduced motion

`prefers-reduced-motion: reduce` turns every animation and transition off, including the hover zoom and the chart bars (they appear at full length), and makes index links jump instead of scrolling smoothly.
