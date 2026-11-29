# Quality checklist

Walk this before you hand the site over. `node scripts/validate.mjs <file>` checks the mechanical rules; this list covers what it cannot see.

## Visual

- [ ] One red, used for type, frames, panels and shadows; no second accent, no gradients on type, no rounded corners.
- [ ] Headlines in heavy condensed type at full size; nav, kickers, labels, hours, hero indexes, tabs and the footer bar in capitals with no extra tracking; buttons in title case at about 15px.
- [ ] The footer is a small white contact block and a thin red bar of capital links, not a big band; the newsletter sits in the page.
- [ ] Long paragraphs (articles, legal, menu descriptions) in ink, not red.
- [ ] Every button is white (or red on red panels) with a 2px frame and a hard offset shadow; a press visibly lands in the shadow.
- [ ] The red split panel works: the active row is white with red type, the picture and caption follow it.
- [ ] Each home page fills the window with one picture and one headline; the pager on its right edge marks the current page.
- [ ] Every inner page except booking, FAQ, legal and 404 opens on a photo hero with the title bottom-left; the header floats over it and turns solid below it.
- [ ] Lists are photo tiles with the name on the picture; room and event pages carry their facts in the red side panel.
- [ ] Night theme complete: near-black page, the same red panels and buttons, lighter red type, no white flashes.

## Pictures

- [ ] One night-time, flash-lit language across the set, with red in most frames.
- [ ] Full-screen pictures keep the type side dark enough; white text never sits on a bright patch.
- [ ] Every placeholder picture is listed in the reply.

## Motion

- [ ] Reveals rise once; nothing loops, drifts or autoplays.
- [ ] With reduced motion, nothing moves and nothing is hidden.
- [ ] Scroll snapping is `proximity` and only on wide screens with a mouse; phones scroll freely through the pages.

## Completeness and interaction

- [ ] Every nav, menu sheet, footer and pager link reaches a view, a section or a real page; no `href="#"`.
- [ ] The place list opens on hover, focus and tap; every name's buttons lead somewhere real.
- [ ] Hero indexes filter the list, mark the chosen word, update the count and show the empty state with a working link back to everything.
- [ ] Every room id and happening id opens its page; the picture switcher, dates form, RSVP from the facts panel and the "Other" and "More" tiles work.
- [ ] The journal's hero index filters by kind and marks the current one.
- [ ] Menu tabs switch with clicks and arrow keys; the RSVP dialog opens, validates, succeeds and closes.
- [ ] The booking estimate updates with room, dates and guests; offers passed in the link show in the summary.
- [ ] Every form shows inline errors that never move the submit button, then a success state; Enter submits.
- [ ] The theme toggle works and remembers the choice.

## Responsive

- [ ] At 1440, 1024 and 768 the header stays on one line (the nav folds into the menu sheet when needed).
- [ ] At 390 nothing scrolls sideways (check `document.documentElement.scrollWidth <= innerWidth` in a normal browser window, not only in phone emulation), split panels stack above their pictures, and the promo card sits in the flow.
- [ ] Touch targets are at least 44px.

## Accessibility

- [ ] One `h1` per view; headings step down one level at a time.
- [ ] Red on white, white on red and night red on near-black all meet 4.5:1 for body text.
- [ ] Visible focus on every control, including on red panels and photographs.
- [ ] The chosen index word, the active split row and the section in view use `aria-current`; tabs use `role="tab"` and `aria-selected`.
- [ ] Error messages are linked with `aria-describedby`; the dialogs have labels.

## Performance

- [ ] Two font families at most, `font-display: swap`.
- [ ] Pictures exported as WebP or AVIF under 300 KB each.
- [ ] No network requests in the single file; the console shows no errors.

## Real brief

- [ ] Every sample string from the Replace checklist is gone; the validator prints `ok`.
- [ ] Rates, hours, dates, capacities and policies are the user's, or marked as placeholders and listed in the reply.
- [ ] No invented reviews, awards, press quotes, star ratings or famous guests.
