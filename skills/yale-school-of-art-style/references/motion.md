# Motion

Motion here is small and literal, like paper being pinned up or slid across a desk: the menu panel slides in from the left, a news post rises into place, the event card rises while the page turns blue, and on phones the notices crawl along a strip at the bottom. Nothing parallaxes, nothing reveals on scroll.

## Tokens

| Token | Value | Use |
|---|---|---|
| `--dur-fast` | 160ms | hover fills on Menu and grey buttons, the slight press of a notice card |
| `--dur-base` | 280ms | the menu panel, the event card, a slide changing |
| `--dur-slow` | 600ms | the news sheet rising |
| `--ease` | cubic-bezier(0.3, 0.7, 0.2, 1) | everything except the ticker, which is linear |

## What moves

| Element | Effect | Trigger |
|---|---|---|
| `.menu` | slides 24px in from the left and fades in (`drawer`) | Menu |
| `.sheet` | rises 12px and fades in (`rise`) | opening a news post |
| `.ev-dialog[open]` | rises and fades in; the blue tint appears at once | opening an event |
| `.slide-track img.on` | fades in (`fade`) | Previous, Next, or a click on the picture |
| `a.w` (a notice) | scales to 0.985 | hover |
| `.menu-btn`, `.btn` | grey fill | hover |
| `.ticker-track` | scrolls left in a seamless loop over 45 seconds | always on phones and tablets; pauses on hover and focus |
| Jump links | smooth scroll to the section | click, when already on the page |

Every entrance is a CSS keyframe animation, so it plays on first paint without a class change.

## Fallbacks

- **Reduced motion:** `prefers-reduced-motion: reduce` shortens every animation and transition to 1ms, stops the ticker (the strip stays and can be scrolled by focus), and jumps to sections instead of scrolling smoothly.
- **No JavaScript:** nothing animates except the CSS entrances; all views show in order, the slideshow pictures stack, the calendar is the list, the ticker does not scroll, and leader rows still open because they are `<details>`.
- **Keyboard:** Esc closes the menu, the filter panel, the notice sheet and the event card, in that order of priority, and returns focus to the control that opened it.
