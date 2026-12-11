# Quality checklist

Walk this list before delivering.

## Visual
- [ ] The page ground is warm paper with white panels; black appears only as the stage behind photographs.
- [ ] Every section and page starts with the tracked capital eyebrow and a light, centred title.
- [ ] Buttons are 1px square frames (white on photographs, green on theatre pages); each page has one kind of solid action, repeated only down a long page or in the sticky bar.
- [ ] No rounded corners and no shadows anywhere except the round icon links, banner arrows and dots.
- [ ] The entrance shows only stage photographs, dots, the vertical house words on the right edge and the theme toggle.
- [ ] Every poster has one brush stroke, a small tracked label and a title that does not sit on the stroke.
- [ ] Each house shows its own wordmark line, link row and drawer colour; nothing else changes between houses.
- [ ] The header stays on one row at 1440 and 1024; the theatre's link row is centred under it and folds into the drawer below 960.

## Images
- [ ] Every picture is a stage, building or archive photograph (or reads as one); no illustrations in picture slots.
- [ ] Dancers only against the light, from behind or far away, in costume colour with motion blur rather than flat cut-outs; no faces, logos, readable posters, real venues, real productions or real calligraphy unless supplied with permission.
- [ ] Entrance slides and posters hold up at full width and at the 4:5 phone crop.
- [ ] Brush strokes are your own drawn paths or an open-licensed brush face; none traces a real hand.
- [ ] Each picture has `src` once; repeats use its `data-img` key, script-only pictures sit in `IMAGES`, and the single file stays around 0.6 MB.
- [ ] Every image has `alt` (empty only when a caption or title beside it says the same), `width` and `height`; no `loading="lazy"`.
- [ ] Every `images/` path the page references exists on disk, and no picture work is left running in the background.

## Motion
- [ ] Slideshows crossfade slowly, pause on hover and focus, and do not advance with reduced motion.
- [ ] The drawer slides in from the right and closes with Escape, the close button and the veil.
- [ ] With reduced motion nothing animates and in-page scrolling is instant.

## Completeness and interaction
- [ ] Every link goes to a view, a section ID or a real page; no `href="#"`.
- [ ] Every route opens directly in a new tab, including `?id=` and `?at=` routes.
- [ ] Season filters, repertoire tabs, noticeboard tabs and the list or month switch show the right cards, with an empty message where needed.
- [ ] The work page's section bar sticks and its links reach their sections; the next-work poster links on.
- [ ] Every form shows errors under the fields, keeps the submit button still, and ends in a success panel that takes focus.
- [ ] The seat bar appears only on event pages with performances, after the side button scrolls away.
- [ ] The theme toggle works and both themes are complete.

## Responsive
- [ ] 1440, 1024, 768 and 390 px wide: nothing scrolls sideways; rails, the picture strip and the banner carousel scroll inside themselves.
- [ ] On phones posters crop to 4:5 with the stroke above the title, slideshow dots move to a black strip under the poster, grids drop to one column, the dates table stacks, and the drawer fills the screen width.
- [ ] Touch targets are at least 44 by 44 px, including dots, arrows and the drawer links.

## Accessibility
- [ ] One `h1` per view; eyebrows are real headings where they title a section.
- [ ] White text on photographs keeps contrast (the header veil and the band gradient are in place); coral never carries white text.
- [ ] The drawer moves focus to its close button and returns it to the menu button; slideshows are paused by focus.
- [ ] Tabs expose `aria-selected` or `aria-pressed`, accordions use `details`, form errors are tied with `aria-describedby`.

## Performance
- [ ] Two font files, Latin only, weights 300 to 700; no other family.
- [ ] Pictures in WebP at the sizes in images.md.

## Real needs
- [ ] Dates, prices, rooms, credits and quotes are the brief's own or marked as placeholders and listed in the reply.
- [ ] Seat holds, walk bookings and memberships go to a real endpoint before launch (see `references/kanorio.md`), or the reply says they are not connected.
