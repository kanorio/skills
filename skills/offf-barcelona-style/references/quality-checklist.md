# Pre-delivery checklist

Walk this list after `node scripts/validate.mjs` prints `ok` and you have opened the site in a browser.

## Look and feel

- [ ] The header is two rows of 20 px colour strips on the grid (first column, middle two, last two) with the black ticket box under the right-hand strips.
- [ ] Every label, "see all" link, filter, chip group heading and submit button is a square strip; none are rounded or outlined.
- [ ] Display type is one size (`--t-display`), line height 0.9, tight tracking, weight 620; card titles use the second size; nothing else is large. Short text in blocks and tables is set at about 1.0; long articles at 1.4.
- [ ] Colour blocks alternate between the left two thirds and the right two thirds, each has a grey label strip above it, and on the home and community pages they stack: each layer is one screen of scrolling, its block about half a screen tall, and the next slides over it.
- [ ] Lists of people, sessions and steps are numbered tables with 1 px ink rules.
- [ ] Every onward link carries the diagonal arrow.
- [ ] The corner wordmark is the user's own mark, fixed bottom-left, first-column wide.
- [ ] The footer has the white, grey and black columns and ends with the two rows of colour.
- [ ] Copy is concrete: dates, rooms, numbers, names. No exclamation marks or superlatives.

## Pictures

- [ ] Event photographs share one light and one viewpoint; work pictures fill their frames.
- [ ] The white hero title reads over the picture at 1440 and 390 px.
- [ ] Every `<img>` has `alt`, `width` and `height`; no `loading="lazy"` in a single file.
- [ ] Placeholder pictures are listed in your reply.

## Motion

- [ ] Strips change colour on hover and focus; arrows nudge diagonally.
- [ ] With reduced motion the hero is still and views appear without fading.
- [ ] Content is visible with JavaScript turned off: every view, every table row, every card.

## Completeness and interactions

- [ ] Every nav strip, arrow row, card, table row and footer link reaches a view, a section or a real page; the 404 view catches the rest.
- [ ] Opening each route directly (`template.html#/speaker?id=…`) shows only that view, filled correctly.
- [ ] The strips stay on one line at 1440, 1024 and 768 px; below 760 px the phone bar and menu take over.
- [ ] The "More" panel opens and closes with the strip, a click outside and Escape; the phone menu closes with its button, a link and Escape.
- [ ] Lineup search, country and field chips, Clear all, the live count and the empty state all work; so do the schedule day and format filters, news categories and archive filters.
- [ ] Ticket quantities update the total; Continue with nothing chosen shows the floating message; checkout validates and shows its success state.
- [ ] Every form shows its errors under the field without moving the button, works from the button's click inside a sandboxed frame, and shows a success state.
- [ ] The theme toggle switches both themes completely, including blocks, strips, the tickets page and the footer.

## Responsive

- [ ] At 390 px nothing scrolls sideways (`document.documentElement.scrollWidth <= innerWidth`), tables keep number, name and place, blocks under a label turn white with a coloured label, and the corner wordmark is hidden.
- [ ] The phone page-name strip shows the current view in its colour.
- [ ] Touch targets reach 44 px on touch screens (strips and chips grow under `pointer: coarse`).

## Accessibility

- [ ] One H1 per view, headings in order, landmarks present, skip link works.
- [ ] Focus rings are visible on white, on colour blocks and on black strips.
- [ ] Text on brown is white; text on the other colours is near-black; reading text meets 4.5:1 in both themes.
- [ ] Filters announce their counts (`aria-live`), toggles expose `aria-pressed` or `aria-expanded`.

## Performance

- [ ] One font file; pictures are WebP and sized close to their largest display width.
- [ ] No network requests in the single file; the template stays near 100 KB before inlining.

## Real requirements

- [ ] Every speaker, partner, price, date, room and number comes from the user or is marked as a placeholder and listed in your reply.
- [ ] Sample names (see the Replace checklist in SKILL.md) are gone.
