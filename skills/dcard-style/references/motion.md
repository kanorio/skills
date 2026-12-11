# Motion

Motion here is the motion of an app: short, small and only in answer to a tap. Nothing moves on its own, nothing parallaxes, and nothing waits for the reader to scroll before it appears.

## Durations and easing

| Token | Value | Used for |
|---|---|---|
| `--motion-fast` | 120ms | hover lifts, menus opening, chevrons turning, the reaction badges in the popover |
| `--motion-base` | 200ms | a view rising in, the reactions popover, the scrim, the active tab rule |
| `--motion-slow` | 320ms | the chosen reaction bumping in its stack, the slow zoom on news cards |
| `--ease` | `cubic-bezier(0.4, 0, 0.2, 1)` | everything |

## What moves and why

- **Changing view.** The new view rises 6px and fades in over 200ms (`rise`); the page jumps to the top, except `#/post?c=1`, which scrolls to the comments.
- **Tabs.** The 2px azure rule under the active tab grows from 30% width (`grow`), so the reader sees which tab took the tap.
- **Reactions.** The popover pops up 4px with a slight scale (`pop`); hovering a badge lifts it 3px and scales it to 1.12. After a choice the badge at the front of the stack bumps to 1.35 and back (`bump`) and the count changes at once.
- **Menus and dialog.** The sort and account menus pop in over 120ms; the compose dialog pops from the centre over 200ms and on phones slides up as a sheet (`sheet`); the scrim fades.
- **New comment.** The comment you post scrolls into view and its background flashes from the azure wash to clear over 1.2s (`flash`).
- **Accordions.** The chevron on directory and FAQ rows turns 180 degrees over 120ms; the content opens without animation.
- **Company pages.** News card pictures zoom to 1.04 on hover over 320ms; buttons brighten on hover. Nothing else on the wide pages moves.

All motion is CSS keyframes and transitions triggered by a class or attribute change; there is no scroll-linked animation and no animation library.

## Without JavaScript

Every view shows in order with its content, the `js` class is never set, and no element starts hidden or transparent waiting for a script. Menus, the popover and the dialog simply do not open.

## Reduced motion

`prefers-reduced-motion: reduce` turns off every animation and transition and sets `scroll-behavior: auto`. Views, menus and dialogs appear at once, counts still change, and the azure flash on a new comment is skipped; the comment still scrolls into view.
