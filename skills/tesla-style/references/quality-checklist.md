# Pre-delivery checklist

Walk this list after `node scripts/validate.mjs` prints `ok` and you have looked at the site in a browser.

## Look and feel

- [ ] Every product hero has the name, one sub-link and two buttons at the top, and the product in the lower half. Buttons are 40px tall with 4px corners.
- [ ] Blue appears only on order and submit buttons; other primary actions use the dark button; the second button beside blue is white.
- [ ] White page, ash cards and black bands alternate; specs and statistics sit on black and the footer turns black after them. The dark theme is pure black, not blue-black.
- [ ] Pictures inside the page width have 8px corners; heroes and bands are square edged. No drop shadows on cards; no gradients except the promo strip and fades into black.
- [ ] Headings, buttons, navigation, tabs and labels are in Title Case at weight 500; body copy is 14px, intros 17 to 20px muted.
- [ ] Figures are large with small units, short labels and thin dividers between them.
- [ ] Copy is calm and exact: no exclamation marks, em dashes, slogans or lorem ipsum.

## Pictures

- [ ] One photographic language; each slide's and card's `data-tone` matches its picture where the text sits.
- [ ] Products sit on the ground line and never cover the name or the buttons, at 1440 and at 390.
- [ ] Every image has `alt`, `width` and `height`; no lazy loading on hero slides.
- [ ] Placeholder pictures and drawings are listed in your reply.

## Motion

- [ ] Hero text rises into place, colours change at one speed, the mega panel drops; the hero carousel advances by itself only without reduced motion and pauses on hover and focus.
- [ ] With reduced motion everything appears at once, the carousel stays still and scrolling is instant.
- [ ] Content is readable with JavaScript turned off.

## Completeness and interactions

- [ ] Every link reaches a view, a section or a real page; the 404 view catches the rest.
- [ ] Carousel arrows, dots and swipes agree; track arrows disable at the ends.
- [ ] The promo strip, sub-navigation and dock appear on the right views; the sub-navigation shows after the hero and turns black over black bands.
- [ ] The dock's question opens support with the answers filtered; the phone dock's buttons work.
- [ ] The model page shows the right name, pictures, figures and links for each `?m=`; both trim switches change the figures; the + on each feature card opens its detail.
- [ ] The configurator repaints the drawing, and every choice updates its label, the summary, the total and the monthly estimate; cash hides the finance lines; "Continue to Order" opens the order form.
- [ ] Inventory condition, model, range, payment and sort combine; the count updates; the empty state offers a reset.
- [ ] The demo-drive picture follows the chosen model; day chips show real upcoming dates; `?m=` and `?loc=` preselect.
- [ ] Progress tabs switch, and swap the picture where a step names one.
- [ ] Location search, type filter, list, pins and zoom agree; choosing one highlights both.
- [ ] Support search and topics filter the answers, with an empty state; the article's list jumps to its sections.
- [ ] Every form shows errors under the fields without moving anything, a sending state and a success message that repeats what was entered, and works inside a sandbox without `allow-forms` (Enter included).
- [ ] The theme toggle switches light and dark and remembers the choice; the system setting is the default.
- [ ] Document titles change per view and per product.

## Responsiveness

- [ ] Checked at 1440, 1024, 768, 390 and 360 px, in light and dark. The header never wraps (the links fold into "Menu" below 1120px).
- [ ] No horizontal scrolling at any width (check `scrollWidth <= innerWidth` in a normal browser window at 390, not only in device emulation).
- [ ] On phones: hero buttons sit side by side at full width, the promo strip takes two lines, photo cards turn portrait, the dock's main button matches the page (drive on home, dark order plus back to top on product pages), inventory filters start closed, the finder panel sits under the map.
- [ ] Touch targets are at least 40px.

## Accessibility

- [ ] Text over every picture passes 4.5:1 where it sits; muted text passes 4.5:1 on white, ash and black; white on the blue passes 4.5:1.
- [ ] The focus outline is visible on every control, including swatches, chips, pins, progress tabs and listing cards.
- [ ] One `h1` per view; landmarks for header, nav, main and footer; carousels have their role description and slide labels.
- [ ] Form fields have labels; errors are linked with `aria-describedby`; toggles and tabs use `aria-pressed`; live totals and counts are announced.

## Performance and sandbox

- [ ] The single-file page makes no network requests and runs inside `<iframe sandbox="allow-scripts">`.
- [ ] One font family; the file stays under 2 MB.
- [ ] No `alert`, `confirm`, `prompt`, `window.open` or top navigation.

## Real brief

- [ ] Every sample name and string from the Replace checklist is gone, including product names, locations, the phone number, the promo lines and the wordmark.
- [ ] Every number you drafted (prices, ranges, speeds, capacities, warranties, finance rates, order fee, delivery times, hours, statistics) is listed in your reply for the user to confirm. Safety ratings, awards, incentives and certifications are never invented.
- [ ] If the user needs orders, bookings or quote requests that really arrive, payments, owner accounts, or products and prices they can edit, you have read `references/kanorio.md`.
