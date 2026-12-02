# Pre-delivery checklist

Walk this list after `node scripts/validate.mjs` prints `ok` and you have looked at the site in a browser.

## Look and feel

- [ ] The header is white with a hairline; home shows the main links, every other view shows "mark name | Section", that section's links and small buttons; the All menu, Search, Cart, theme and Sign in sit on the right; on phones the section folds into a second row; the offer bar sits under it only when there is a real offer.
- [ ] Home opens on the tinted wash with one centered greeting, the pill switch, the ask box with its blue to violet to teal edge, and chips.
- [ ] The product rail shows big 24px cards with a tint, a drawn product or real photo, a navy scrim, white text and a white button; the next card peeks in from the right.
- [ ] Primary buttons are solid blue rectangles with 8px corners; only the switch, pill tabs, chips and round arrows are pills; violet marks new and limited-time, yellow marks savings.
- [ ] Section heads are centered on home, plans and support, and left-aligned under an eyebrow on product, docs and careers pages; sections alternate white, pale blue and the wash, with at most one dark band per page; the footer is the only gray band.
- [ ] Open Sans throughout; big headlines at weight 500 with tight tracking, card titles at 600; uppercase only in eyebrows and docs labels, italics only in the ask box, monospace only for docs commands.
- [ ] Every product overview has the local bar, the eyebrow and headline on gradient art, the audience tab cards, the accordion with art and the FAQ rows with the plus square.
- [ ] Both themes are complete: deep navy surfaces, light blue buttons with navy text, glows in the wash.
- [ ] No emoji, gradient text, glass effects, neon glows or stock photos. Copy is warm and plain, without hype words, exclamation marks, em dashes or lorem ipsum.

## Images

- [ ] Every product has its own drawing or real photo on a tint, and the same product keeps the same tint everywhere.
- [ ] Color options recolor the product through `data-c` (or swap to the right photo).
- [ ] Decorative drawings are `aria-hidden`; drawings that carry meaning have `role="img"` and a label; every raster image has `alt`, `width` and `height`.
- [ ] The mark, favicon and Open Graph image are redrawn for the brand.

## Motion

- [ ] The hero entrance plays once on load; reveals rise once as sections enter.
- [ ] Nothing loops or autoplays; the rail moves only when the arrows or a swipe move it.
- [ ] With reduced motion, everything appears in place and still.
- [ ] Content is visible with JavaScript turned off.

## Completeness and interactions

- [ ] Every nav, footer, card, chip and button reaches a view, a section or a real page; the 404 view catches the rest.
- [ ] The audience switch changes the chips, the rail and the plans; the billing switch changes every price and the buy buttons.
- [ ] The ask box and chips open the help center with matching articles; the help search, topics, count, empty state and feedback work.
- [ ] Shop filters, sort, count and empty state work; `?cat=` opens the right category.
- [ ] The product overview accordion keeps one row open and its picture follows; the pill tabs switch the stats with clicks and arrow keys.
- [ ] Expand all and Collapse all open and close their own FAQ list.
- [ ] The docs contents filter hides titles that do not match and shows the empty line; the job search filters by keyword and location.
- [ ] The product page updates color, configuration, accessories and total; the tabs work with clicks and arrow keys.
- [ ] Adding to the cart updates the header count and shows the toast; quantities, Remove, the empty cart and checkout work.
- [ ] Every form shows an error under each invalid field without moving the submit button, a sending state and a success panel, also inside `<iframe sandbox="allow-scripts">` and with Enter.
- [ ] The theme toggle works and remembers the choice; the phone menu opens, folds its groups, and closes with Escape, the close button and a link.
- [ ] Document titles change per view.

## Responsiveness

- [ ] Checked at 1440, 1024, 768, 390 and 360 px.
- [ ] The header never wraps at 1440, 1024 or 768.
- [ ] No horizontal scrolling at any width (`scrollWidth <= innerWidth` in a normal 390px window); the rail and tables scroll inside their own frame.
- [ ] Rail card text never covers the product; quick links become a two-column grid with icons on phones.
- [ ] Touch targets are at least 34px, and primary actions 40px or taller.

## Accessibility

- [ ] Landmarks: header, nav, main, footer; one `h1` per view.
- [ ] Text contrast meets WCAG 2.2 AA in both themes, including white text on the rail scrim and on violet badges.
- [ ] Focus rings are visible on every interactive element in both themes, including the ask box.
- [ ] Switches and filters use `aria-pressed`; tabs use `role="tablist"`, `aria-selected` and `aria-controls`; counts use `aria-live`.

## Performance and sandbox

- [ ] The single-file page makes no network requests and runs inside `<iframe sandbox="allow-scripts">`.
- [ ] One font family, Latin subset; the file stays under 2 MB.
- [ ] No `alert`, `confirm`, `prompt`, `window.open` or top navigation.

## Real brief

- [ ] Every sample string from the Replace checklist is gone, including product names in the catalog, plans, articles, the cart seed and the footer.
- [ ] Every fact you drafted (prices, specs, plan limits, offers, warranty, support hours, people) is listed in your reply for the user to confirm.
- [ ] Nothing claims certifications, awards, customer counts or reviews the user did not supply; the offer bar and badges are removed unless the offer is real.
- [ ] If the user needs forms that deliver, a real cart and checkout, editable content, member sign-in or a newsletter, you have read `references/kanorio.md`.
