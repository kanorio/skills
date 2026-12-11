# Motion

Motion is quiet and functional: it shows that the product is working, never decorates.

| Token | Value | Used for |
|---|---|---|
| `--motion-fast` | 150 ms | hover fills, pill opacity, toggles, nav colour |
| `--motion-base` | 250 ms | accordion icon, sidebar drawer, sub-navigation, card lift |
| `--motion-slow` | 500 ms | headline rise on entering a view, tile zoom |
| `--ease` | `cubic-bezier(0.22, 1, 0.36, 1)` | everything except the thinking dot |

## What moves

- **Entering a view**: the H1 and the line under it rise 14 px and fade in (`rise`, keyframes, so it plays when the view appears; a second element waits 90 ms).
- **Thinking**: a single dot in the text colour breathes (scale 0.7, 1.1 s, ease-in-out, infinite) until the reply starts.
- **Streaming**: reply paragraphs appear word by word, 22 ms a word; lists and the quote card appear whole once the text before them is done.
- **Send button**: fades from 40 percent to full opacity when the ask bar has text.
- **Sub-navigation**: drops 12 px and fades in once the business hero leaves the viewport.
- **Accordion**: the plus rotates 45 degrees into a cross in the FAQ; feature rows swap the highlighted menu item and move the cursor.
- **Rails**: arrow buttons scroll by about 60 percent of the row, smoothly.
- **Hover**: pills fade to 86 percent; rows, icons and nav links take the `hover` wash; idea cards lift 2 px with a shadow; library tiles zoom 4 percent inside their frame.

## Fallbacks

- **Reduced motion**: every animation and transition is switched off; replies appear in one piece with no thinking delay, rails and anchors jump instead of scrolling.
- **No JavaScript**: nothing animates and every view is visible in order; the first tab panel and every accordion panel are open.
- Nothing loops except the thinking dot, and nothing moves on scroll except the sub-navigation.
