# Pre-delivery checklist

Walk this list after `node scripts/validate.mjs` prints `ok` and you have looked at the site in a browser.

## Look and feel

- [ ] A pale grey page with white panels and a grey product stage by day; slate and charcoal at night; both themes complete, the system setting followed until the toggle is used.
- [ ] The header has only the menu button, the centred mixed-case serif wordmark and a few icons; it is clear over the first picture, tucks away going down and comes back white going up.
- [ ] Titles are the serif at weight 400, 20 to 40px, never bold; nothing is set in tracked capitals; names, buttons and labels are sentence case.
- [ ] Words on films and picture cards sit small and centred at the foot (eyebrow, title, underlined link); each film has the small pause square at the bottom left.
- [ ] Pages mix full-bleed and inset pictures; long pages have at least one quiet line under a film.
- [ ] Products stand alone on grey 2:3 tiles in a wide grid with large gutters; names and prices are small underneath.
- [ ] Actions are slate rectangles with 6px corners (the price inside the add button), outlined rectangles for the second action, underlined words for the rest; pills only on filters.
- [ ] The footer opens with the three-service strip and closes with the wordmark in the centre; on the fragrance line it turns sand and the notice bar turns near-black.
- [ ] The notice bar closes and stays closed.
- [ ] Copy is quiet and material: short headlines, no superlatives, no exclamation marks.

## Pictures

- [ ] Film stills of one film share one light and grade; product pictures share one scale and camera height.
- [ ] Product pictures have transparent backgrounds and look right on the grey stage by day and at night.
- [ ] White words on films stay readable over the scrim; `--fx` keeps the subject in frame on phones.
- [ ] Every `<img>` has `alt`, `width` and `height`; extra stills inside a film and decorative cut-outs have `alt=""`.
- [ ] No ornament copies a real house's emblem; placeholder pictures are listed in your reply.

## Motion

- [ ] Films play only on screen, pause and resume with the control, and stay paused once paused.
- [ ] With reduced motion nothing moves by itself and every reveal is visible.
- [ ] Content is visible with JavaScript turned off: every view, every product tile, film still, date, address and answer.

## Completeness and interactions

- [ ] Every tile, card, row, footer link and underlined link reaches a view, a section or a real page; the 404 view catches the rest.
- [ ] The header never wraps at 1440, 1024, 768 or 390 px.
- [ ] The menu panel opens, keeps focus inside, opens and closes its second level, switches lines, and closes with Escape, the close button, a link and the blurred backdrop.
- [ ] The theme toggle works and remembers the choice.
- [ ] `#/piece?id=<id>` fills name, price, colour and kind, "New", description, swatch, picture, sizes, the second action and "You may also like" for every product; fragrance shows three columns with thumbnails, the serif name, quantity and the floating add bar; the fragrance list shows series of three with "Add to bag" and the range buttons.
- [ ] Adding without a size shows the error under the sizes without moving the button; adding updates the header count and the selection.
- [ ] The selection's stepper, remove and totals work, and "Send to a client adviser" carries the list into the form.
- [ ] The category row, the floating bar and the filter panel stay in step; counts and empty states update; `?cat=`, `?kind=`, `?city=` and `?type=` preselect; sorting keeps the editorial row after the eighth tile.
- [ ] "Show more" reveals the remaining films; the looks count and progress line follow the scroll; "Read more" opens the film notes.
- [ ] The boutique search and chips filter the list and dim the pins; picking an address lights its pin.
- [ ] `?service=`, `?salon=`, `?piece=` and `from=selection` preselect the appointment form; the date cannot be today or earlier.
- [ ] Every form shows errors under invalid fields without moving the submit button, a sending state and a success panel, also inside `<iframe sandbox="allow-scripts">` and when submitted with Enter.
- [ ] Document titles change per view and per product.

## Responsiveness

- [ ] Checked at 1440, 1024, 768, 390 and 360 px.
- [ ] No horizontal scrolling at any width (check `document.documentElement.scrollWidth <= innerWidth` in a normal, non-emulated 390px window too).
- [ ] The threshold stacks; the product grid is four, three, then two across; the product pictures become a swipe row; wide films turn 4:5 on phones; the locator stacks the list over the map.
- [ ] Touch targets are at least 40px.

## Accessibility

- [ ] Landmarks: header, main, footer, navigation in the menu and footer; one `h1` per view.
- [ ] Text contrast meets WCAG 2.2 AA in both themes, words on films included.
- [ ] Focus rings are visible on the page, on white panels, on the stage and on films.
- [ ] Chips and categories use `aria-pressed`; the film control uses `aria-pressed` and a label that says what it will do.

## Performance and sandbox

- [ ] The single-file page makes no network requests and runs inside `<iframe sandbox="allow-scripts">`.
- [ ] Two variable font files with the Latin subset; pictures compressed (WebP or AVIF, under 300 KB each); no video files.
- [ ] No `alert`, `confirm`, `prompt`, `window.open` or top navigation.

## Real brief

- [ ] Every sample name and string from the Replace checklist is gone, including product names, fragrance names, salons, addresses, credits and dates.
- [ ] Prices, sizes, compositions, opening hours, show dates, addresses and delivery terms the user did not give stay as visible placeholders and are listed in your reply.
- [ ] Nothing claims heritage years, awards, celebrity clients, press, certifications or craft hours the user did not supply.
- [ ] If the user needs requests that arrive, products or films they can edit, payments, member accounts or a newsletter, you have read `references/kanorio.md`.
