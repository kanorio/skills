# Pre-delivery checklist

Walk this list after `node scripts/validate.mjs` prints `ok` and you have looked at the site in a browser.

## Look and feel

- [ ] The wordmark is huge, black and alone on its row; the navigation row under it is large and bold; Donate and Tickets sit top right and move into the sticky row on scroll.
- [ ] Page titles are near 60px and section titles near 40px at 1440, with 19px text; nothing in between is display-sized.
- [ ] Exactly one blue button per screen, and it is the ticket action. No blue links, tabs or icons; at most one blue band, about free admission.
- [ ] The home view opens on a full-bleed photograph with nothing on top, then the welcome block and the 4px rule.
- [ ] Section titles sit in the left column with a short paragraph and an arrow link; nothing is centered.
- [ ] Each exhibition has one flat color with black text, the same in the list, on its own page and in related tiles; neighbors never share a color.
- [ ] The exhibition list has two or three featured rows (color a third, picture two thirds), then a gapless three-column mosaic.
- [ ] The footer is charcoal: bold links, bold addresses with today's hours, the newsletter, a small wordmark and bold legal links.
- [ ] Corners are square everywhere; no shadows, gradients or glass. One gray panel per page at most.
- [ ] At most two poster bands per page, never next to each other; every color tile has black text.
- [ ] The notice bar holds one short, real, current sentence, or it is gone.
- [ ] Copy is plain and specific: names for titles, real floors, times and prices; no hype, lorem ipsum or em dashes.

## Pictures

- [ ] One photographic language: bright, documentary, white walls, saturated art.
- [ ] Rail pictures keep their own shapes at one height (`--ar` matches each picture).
- [ ] Every image has `alt`, `width` and `height`; placeholder pictures are listed in your reply.
- [ ] No real artworks, museums or logos unless the user supplied them.

## Motion

- [ ] Views fade in; hover states change color or nudge arrows; nothing slides, zooms or plays by itself.
- [ ] With reduced motion, everything is instant and the rail jumps instead of gliding.
- [ ] Content is visible with JavaScript turned off, and a script error never blanks the page.

## Completeness and interactions

- [ ] Every nav, card, row, footer and band link reaches a view, a section or a real page; the 404 view catches the rest.
- [ ] The wordmark row scrolls away and the navigation row sticks; the current section is underlined.
- [ ] The menu opens full screen under 1000px and closes with Escape, the close button and any link.
- [ ] The theme toggle switches light and dark, remembers the choice, and the system setting is the default.
- [ ] Tabs and the filter bar filter their lists, show the empty message, and read their value from the URL; the notice bar closes and stays closed.
- [ ] The booking month grid starts on the right weekday and only bookable days are options; the form checks day, time, at least one ticket, name and email; the total updates as you change quantities; the success message repeats the booking and the step line moves to Confirmation.
- [ ] The plan switch updates every price and period; plan buttons preselect the plan in the join form.
- [ ] Every form shows errors under the field without moving the button, a sending state and a success message, and works inside a sandbox without `allow-forms`.
- [ ] Today's hours in the welcome block and the "Today" mark in the hours table match.
- [ ] Document titles change per view.

## Responsiveness

- [ ] Checked at 1440, 1024, 768, 390 and 360 px, in light and dark.
- [ ] The header stays on one line at 1440, 1024 and 768.
- [ ] No horizontal scrolling at any width (the rail scrolls inside itself).
- [ ] Under 1000px the splits stack with the title first; under 760px grids drop to two columns and bands stack.
- [ ] Touch targets are at least 44px.

## Accessibility

- [ ] Body text and muted text meet 4.5:1 in both themes; black text on the blue button and on both bands.
- [ ] The focus ring is visible on every interactive element, including inside bands and the footer.
- [ ] Landmarks: header, nav, main, footer; one `h1` per view.
- [ ] Form fields have labels; errors are linked with `aria-describedby`; radio groups are fieldsets with legends.
- [ ] The rail is a labelled region that can be scrolled with the keyboard.

## Performance and sandbox

- [ ] The single-file page makes no network requests and runs inside `<iframe sandbox="allow-scripts">`.
- [ ] One font family; pictures are WebP or AVIF under 300 KB each.
- [ ] No `alert`, `confirm`, `prompt`, `window.open` or top navigation.

## Real brief

- [ ] Every sample name and string from the Replace checklist is gone.
- [ ] Every fact you drafted (exhibitions, dates, prices, hours, addresses, people) is listed in your reply for the user to confirm.
- [ ] Nothing claims awards, visitor numbers, partners, funders or press the user did not supply.
- [ ] If the user needs bookings, memberships, donations, a newsletter or editable listings that really work, you have read `references/kanorio.md`.
