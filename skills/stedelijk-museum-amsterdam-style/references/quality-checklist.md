# Quality checklist

Walk through this before you hand a site over. Every item comes from a real mistake.

## Visual

- [ ] One family, one weight (400) everywhere except the sticker. No bold, no serif, no second family.
- [ ] Display text is in capitals by CSS and at the sizes in the style guide: home rows 104px, every inner list 66px, H1 103px, sub 66px, lead 30px, section titles 30px, body, meta and breadcrumbs 22px, tables and accordions 20px.
- [ ] The home page opens with the wordmark across the full width, the tagline in capitals and the tilted yellow sticker; the small wordmark appears in the bar after scrolling.
- [ ] The page is a stack of rows split by heavy rules (6px desktop, 3px phone), not a grid of cards.
- [ ] Every row has a real destination and an arrow; captions after the arrow are two short lines.
- [ ] The green button is used only for tickets, in the bar and the menu.
- [ ] At most one coloured box or band per page; text is black (or white on bands), apart from the red "New".
- [ ] Square corners everywhere except the round badge; no shadows, no gradients.
- [ ] The footer is black with the stepped name, arrowed links, the newsletter note with its small white button, the follow icons and the partner marks.

## Pictures

- [ ] Every picture has `alt`, `width` and `height`; row and card thumbnails use `alt=""`.
- [ ] Thumbnails still read at row height; works are never cropped.
- [ ] No text on pictures, no overlays, no rounded corners.
- [ ] Placeholder pictures are listed in your reply.

## Motion

- [ ] Rows wider than the screen run as a ticker and pause on hover and focus; rows that fit stand still.
- [ ] The drifting card columns stop under the pointer.
- [ ] With reduced motion nothing moves, rows wrap and every card is visible.

## Completeness and interaction

- [ ] Every link leads to a view, a section ID or a real page; no `href="#"`.
- [ ] Menu opens, closes with the button, Escape and a click on the dimmed page.
- [ ] Theme toggle switches both themes completely, and bands invert in dark.
- [ ] What's on: tabs, date switch, type, audience and member filters work, read the URL and show an empty state.
- [ ] Collection: search, highlights, on view and kind filter work, the count updates, the empty state resets.
- [ ] Tickets: the running total, the timed-entry surcharge, step checks, back and next, the success summary.
- [ ] Every form shows errors in reserved space under the field and a success state; nothing moves under the pointer.
- [ ] Every detail route opens directly from a fresh tab (`template.html#/exhibition?id=…`) with no trace of another view, and an unknown id shows the 404 view.

## Responsive

- [ ] At 390px: the bar fits on one line (Visit, search, theme, Book ticket, menu), rows run or wrap without sideways scrolling, two-column blocks stack.
- [ ] At 768 and 1024px the bar does not wrap.
- [ ] `document.documentElement.scrollWidth <= innerWidth` at 390px in a normal (not mobile-emulated) window.

## Accessibility

- [ ] One H1 per view; headings go down one level at a time.
- [ ] Focus rings are visible on rows, buttons, chips and fields in both themes.
- [ ] Ticker copies are `aria-hidden`; the stepper buttons and icon buttons have labels.
- [ ] Contrast: body text, red errors and white text on the blue box pass 4.5:1 in both themes.

## Performance

- [ ] One font file, preloaded, `font-display: swap`.
- [ ] No network requests in the single-file build; `node scripts/inline.mjs` leaves no `illustrations/` or `fonts/` paths behind.
- [ ] The validator prints `ok`.

## Real brief

- [ ] Every name, date, price, hour and address comes from the brief or is listed as a placeholder in your reply.
- [ ] No invented awards, visitor numbers, funders, partner logos, quotes or artworks attributed to real artists.
- [ ] The sample name, its streets, people and works are all gone (see the replace checklist).
