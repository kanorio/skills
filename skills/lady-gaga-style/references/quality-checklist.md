# Pre-delivery checklist

Walk this list after `node scripts/validate.mjs` prints `ok` and you have looked at the site in a browser, in dark and light.

## Look and feel

- [ ] Stage pages are black by default and the light theme is complete; the shop, product, join, help and legal views are white in every theme; the hero, the route map and 404 stay black in both.
- [ ] At least four signature elements are on the home page: era lettering over grainy art, the year as a scrapbook with captions over pictures, stamps and figures, fan notes, the docked strip, doodles.
- [ ] Each era has one colour pair, used as its head block and introduction block; the site accent is the current era's colour.
- [ ] Stage titles, captions, stamps and cities are serif capitals; page, record, shop and help titles are the grotesk at 40px weight 400; dates and tags are mono capitals.
- [ ] "Current" is always the thin outlined box: nav, era index, filters, section index, video thumbnails, view buttons. Sizes are underlined.
- [ ] No coloured backgrounds except the era blocks; no gradients on controls, card shadows or emoji; cards and covers have 4px corners.
- [ ] Copy is short and concrete, with no exclamation marks, hype words, lorem ipsum or em dashes.

## Images

- [ ] Every drawn image follows one language: one object, one hard light, darkness, grain, duotone in its era colour, no faces or text.
- [ ] The hero's brightest area sits away from the lettering at 1440, 768 and 390 wide.
- [ ] Product images share one backdrop and ratio.
- [ ] Every image has `alt`, `width` and `height`; decorative ones have `alt=""`; none uses `loading="lazy"` in a single file.

## Motion

- [ ] The hero art settles and the copy rises once; timeline items rise as they enter; nothing loops.
- [ ] With reduced motion, everything is shown at once and nothing moves.
- [ ] Content is visible with JavaScript turned off: every view, every era and every moment.

## Completeness and interactions

- [ ] Every sample name from the Replace checklist is gone, including storage keys and the `titles` map.
- [ ] Every link reaches a view, a section or a real page; no `href="#"`.
- [ ] From 1024px the timeline slides sideways while scrolling down and ends exactly at its last item; below that, with reduced motion and without JavaScript it stacks.
- [ ] The strip shows one thumbnail per moment, docks to the bottom of the screen on home, shrinks after the hero, and its marker follows scrolling; a thumbnail jumps to its moment.
- [ ] Filters (formats, regions, categories) update, show an empty message when nothing matches, and accept their URL parameter; "Load more" opens the rest of the collection.
- [ ] Every era is featured from the index and opens its release page; the collection switches between grid and list; the release section index and video thumbnails work.
- [ ] City rows open and list each night with a working ticket link or a clear status, the route map lights the open city, and each city has a night page.
- [ ] The product page fills from the card, asks for a size, adds to the bag, and the bag count and drawer agree.
- [ ] Every form shows inline errors that do not move the submit button, a sending state and a success state, from the button and from Enter.

## Responsive

- [ ] At 1440, 1024 and 768 the header stays on one line; below 960 the menu button takes over.
- [ ] At 390 nothing scrolls sideways (check with a normal 390px window, not only phone emulation); the timeline stacks, the collection is two columns, the route map hides and the tour head docks to the bottom.
- [ ] The lettering fits the width at every size and never touches the edges.

## Accessibility

- [ ] One H1 per view; lettering used as a heading has `role="img"` and an `aria-label`; scattered timeline items never overlap each other at 1024 to 1440.
- [ ] Text contrast is at least 4.5:1 on black and on paper, including gray dates and accent city names.
- [ ] Every control is reachable by keyboard with a visible focus ring; dialogs close with Escape.
- [ ] Status never relies on color alone: sold out is struck through and says so, few left says so.

## Performance

- [ ] One file under a few megabytes after inlining; fonts are the four families only, the script only in figures and the cut-out caption.
- [ ] Art files are SVG or compressed images sized to their slot.

## Real brief

- [ ] Only real facts: dates, venues, prices, track lists, credits and quotes the user gave. Drafted ones are listed in your reply.
- [ ] Ticket buttons point to the real sellers; checkout and the list form say plainly what is not connected yet.
