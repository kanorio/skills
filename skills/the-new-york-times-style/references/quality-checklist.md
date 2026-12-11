# Quality checklist

Walk this before handing over. Fix anything that fails, then look again at 1440, 1024, 768 and 390 px wide, in light and dark.

## Look and feel

- [ ] The nameplate is the blackletter, centred, on one line, with the date and volume on the left and one local reading on the right (front page).
- [ ] Inner pages use the slim bar: section name left, small nameplate centred, Subscribe and Log in right.
- [ ] The section row sits under a double rule and never wraps; below 1100px it scrolls.
- [ ] Columns are split by hairline vertical rules centred in the gap; stories in a column are split by hairlines.
- [ ] Headlines are serif; one light headline per block at most; kickers and bylines are small capitals in the sans.
- [ ] Section and topic titles are the heavy slab over a capital sub-row and a 2px rule.
- [ ] The stream is date | headline and summary | square picture.
- [ ] No boxes, borders or shadows around news; square pictures.
- [ ] Steel blue only on the header buttons, red only for flags and errors, link blue only in reading text and reader services.
- [ ] Video and the magazine are dark in both themes; the footer follows them.

## Pictures

- [ ] Every picture file exists and is written once (on its first visible `<img>` or in `<template id="pics">`); the front page shows its pictures without JavaScript; nothing is hotlinked.
- [ ] Every `<img>` has `width`, `height` and `alt`; credits sit right-aligned under pictures.
- [ ] Neighbouring pictures differ in tone; no text or logos in pictures; stand-ins are listed in the reply.

## Motion

- [ ] Only the dropdown, drawer, dialog, toast and promo bar animate, with keyframes; nothing moves on its own.
- [ ] With reduced motion, nothing animates.

## Completeness and interaction

- [ ] Every view opens directly from its address (`template.html#/section?s=…`, `#/article?id=…`) with nothing left over from another view.
- [ ] Dropdowns, drawer and its search, log-in dialog, theme toggle, sub-row filters, in-section search and Show more, numbered pages, Listen, Share, Save, video chips and player, plan tabs and checkout, search filters, the answers filter and the promo bar's dismiss all work.
- [ ] Every form shows errors under the field without moving the button, then a success state.
- [ ] Every link reaches a view, an address or a real page; there is no `href="#"`.
- [ ] The page title changes with the view.

## Responsive

- [ ] At 1440, 1024 and 768 the header is one line; at 390 the nameplate sits centred with a one-line date under it.
- [ ] When columns stack, vertical rules become horizontal rules; nothing scrolls sideways at 390 (check `scrollWidth` in a normal 390px window too).
- [ ] Five-up and video rows scroll sideways on phones; the promo bar spans the bottom edge.

## Accessibility

- [ ] One `<h1>` per view; headings in order.
- [ ] Text contrast at least 4.5:1 in both themes, including grey bylines and white on steel blue.
- [ ] Focus is visible on every control; dialogs trap focus and close with Escape; the dropdown closes with Escape and returns focus.
- [ ] Toggles use `aria-pressed`, tabs `aria-selected`, chevrons `aria-expanded`; icon buttons have labels.
- [ ] Touch targets are at least 44px on phones.

## Performance

- [ ] One file, no external requests; four font files and the pictures embedded once each.
- [ ] No `loading="lazy"` in the single file; pictures are sized to their slots.

## Real brief

- [ ] Every sample name, place, byline, price, phone number and date from the Replace checklist is gone, including in `DESIGN.md` beside the page.
- [ ] Drafted headlines, figures and quotes are listed in the reply for the user to confirm; nothing claims awards, circulation or official figures that were not given.
- [ ] `node scripts/validate.mjs <file>` prints `ok`.
