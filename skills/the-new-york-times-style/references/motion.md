# Motion

A newspaper page holds still so it can be read. Nothing moves on its own; what moves answers the reader's hand, quickly, and then stops.

## Tokens

| Token | Value | Use |
|---|---|---|
| `--motion-fast` | 120ms | button fades, chevrons turning, answer arrows |
| `--motion-base` | 200ms | the section dropdown dropping in, the drawer sliding in, the log-in dialog and toast fading in |
| `--motion-slow` | 360ms | the promo bar rising from the bottom edge |
| `--ease` | cubic-bezier(0.25, 0.1, 0.25, 1) | everything |

## What moves and why

- **Section dropdown** (`.dd`): fades and drops 6px when a chevron opens it; the chevron turns 180°. Closes on a second click, Escape or a click elsewhere.
- **Menu drawer** (`.drawer`): slides in from the left. **Log-in dialog** and **toast**: fade up 8px.
- **Promo bar**: rises 14px and fades in once per view; dismissing it removes it with no animation.
- **Listen**: the thin line in the pill fills once a second while "playing"; the time counts down.
- **Video player**: the still zooms in very slowly (6 percent over 8 seconds) while playing and the progress line fills; pausing stops both.
- **Answers**: the arrow turns 90° when a question opens.
- Page changes are instant: the router swaps views and scrolls to the top without a transition, like turning a page.

Entrances use `@keyframes`, not transitions added on load (a transition added when the page loads never plays).

## Not here

No parallax, no scroll-triggered reveals, no auto-playing carousels or tickers, no hover lifts or shadows on stories, no animated headlines. The magazine's giant capitals are static.

## Fallbacks

- `prefers-reduced-motion: reduce` turns off every animation and transition; the dropdown, drawer, dialog and bar simply appear, and the video still does not zoom.
- Without JavaScript nothing animates: every view is shown, stacked, and the promo bar, chips, tabs and buttons that need the script are hidden.
