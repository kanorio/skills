# Motion

Motion here is about colour and slow pictures, not about things flying in. The page changes colour under you, pictures drift, and the interface answers quickly and quietly.

## Durations and easing

- `--fast` 180ms: hover tints, the arrow gap on buttons.
- `--base` 360ms: header slide, spotlight fade on cards, accordion plus, stat-list colour.
- `--slow` 700ms: the background repaint between grounds, the footer colour, each view's entrance.
- Easing `cubic-bezier(.2, .7, .2, 1)` everywhere except the marquee, which is linear.

## What moves and why

- **Scroll repaint.** When the root has the `flow` class (JavaScript on and motion allowed), sections inside the view lose their own backgrounds and an IntersectionObserver with a `-50%` root margin sets the body's ground as each section crosses the middle of the screen. Body background and text colour transition over 700ms, so the page feels like it is moving through rooms.
- **View entrance.** The active view fades in and rises 14px with a keyframe animation when the route changes.
- **Header.** Transparent at the top, it takes the current ground after 8px of scroll, slides up out of view when scrolling down past 160px and comes back on any upward scroll. It never hides while focus is inside it.
- **Loops.** Pictures marked `.loop` drift with a 24-second alternating scale and pan (1.02 to 1.10). The small round pause button stops and restarts one loop; on a case hero the big play button starts the drift and then gives way to the small pause button.
- **Spotlight.** Hovering or focusing a card fades every other card in the same grid to 32 percent opacity and 70 percent grey in 360ms.
- **Roster.** Each client cell crossfades between two names in different lettering every 3.4 seconds.
- **Marquee.** The case title repeats across the page in the serif and scrolls sideways once every 30 seconds.
- **Accordions** turn their plus by 45 degrees; the stat list rows go from faded to full ink on hover.

## Without JavaScript

No `js` class: every view shows in order, each painted in its own ground, sections keep their own backgrounds, pictures stand still at their first frame and clocks show the UTC offset text. If start-up throws, the script removes `js` and `flow` so the page falls back to the same state; a three-second guard in the head does the same if the script never finishes.

## Reduced motion

With `prefers-reduced-motion: reduce`, all animations and transitions are cut, the pause and play buttons disappear, the roster stops on its first names, the header still sticks but does not slide, and the scroll repaint is replaced by each section painting its own ground, so the colour story survives without movement.
