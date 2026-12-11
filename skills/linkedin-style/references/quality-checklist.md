# Quality checklist

Walk this before handing over.

## Visual
- [ ] Canvas is the warm off-white; cards are white with a 1px hairline and no resting shadow.
- [ ] Every button and chip is a full pill; only one filled blue pill per card or section.
- [ ] People are circles, organisations are squares, everywhere (lists, faces, rails, posts, mocks).
- [ ] Product pages have the right rail at 1440; list and detail sit side by side in one card.
- [ ] Marketing headlines are light (300 or 400); display titles at 500 at most, with normal tracking.
- [ ] Brick appears only in the home section headlines; gold only in the membership eyebrow and plan rules; green only for pressed filters, active page tabs, tags and success.

## Images
- [ ] Photographs share one warm, shallow-focus grade; circle crops show a person at work with a visible face; no stock photographs of real people, no text or logos in frame.
- [ ] Illustrations are flat, simple and in the muted earth palette.
- [ ] Each picture file appears once in the HTML; repeats use `data-img`.
- [ ] Every referenced file exists; every `img` has `alt`, `width` and `height`; no `loading="lazy"`.

## Motion
- [ ] Only hover washes, the view fade, the sheet, the slim role bar and the carousel move.
- [ ] Nothing autoplays; reduced motion removes all of it.

## Completeness and interaction
- [ ] Header search runs on Enter and lands on the list with the query applied.
- [ ] Filters combine, the count updates, "Clear all" appears and works, the empty state shows.
- [ ] Clicking a row fills the detail panel at 1440 and opens the detail view on phones.
- [ ] Save, Follow and Applaud toggle and keep their state; page tabs and class tabs work with arrow keys.
- [ ] Carousel arrows scroll and fade at the ends; story arrows cycle; FAQ rows open.
- [ ] Every form shows inline errors under the field without moving the button, and a success panel that echoes the entry.
- [ ] Every link reaches a view, a section or a real page; every view opens from a fresh deep link.

## Responsive
- [ ] Header never wraps at 1440, 1024 and 768; labels drop at 1180, tabs move into the sheet at 820.
- [ ] At 390 nothing scrolls sideways (check `scrollWidth` in a non-mobile 390 window too).
- [ ] Grids step 5 → 4 → 3 → 2 columns; the rail drops under the main column at 1000.

## Accessibility
- [ ] One H1 per view; headings in order; landmarks for header, main, footer and the rail.
- [ ] Focus rings visible on every control; the menu sheet traps focus and closes on Escape.
- [ ] Text contrast at least 4.5:1 in both themes, including meta lines and text on bands.
- [ ] Toggles expose `aria-pressed`, `aria-checked` or `aria-selected`; the detail panel is a live region.

## Performance
- [ ] One font file; pictures as WebP; no external requests; the single file stays well under 1 MB.

## Real brief
- [ ] Only facts the user gave; every drafted fact (counts, pay, quotes, survey numbers) listed in the reply as a placeholder.
- [ ] Sample names, venues, people and store keys all replaced (see the Replace checklist).
