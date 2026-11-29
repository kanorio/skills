# Pre-delivery checklist

Walk this list after `node scripts/validate.mjs` prints `ok` and you have looked at the site in a browser.

## Look and feel

- [ ] The first screen is one photograph edge to edge, 80% of the screen high, with the wordmark, the serif links and the icons on it in white; inner photo heads are the same height with one small title.
- [ ] The header is not sticky and has no rule; it is ink on views that open without a picture.
- [ ] The wordmark is thin, lowercase and the same size in the header, the menu and the footer.
- [ ] No type is larger than 36px, including titles on pictures; row labels are 18px.
- [ ] Link-buttons are the outlined box with serif words and an arrow; form submits are the filled moss button.
- [ ] The pale cream strip sits directly under the hero as one line and opens in place.
- [ ] The menu sheet is paper with one column of 30px serif links on the header's link line and a tall photograph.
- [ ] Inner pages use labelled rows: a small label on the left, a narrow text column, and pictures running to the right edge.
- [ ] Corners are square everywhere; there are no shadows, gradients (apart from the picture veil) or accent colours.
- [ ] Copy is plain and specific: ingredients, places, days and times; no hype words or exclamation marks.

## Pictures

- [ ] All pictures share one light and one grade (daylight, muted natural colours).
- [ ] The hero crop keeps the subject at 1440, 768 and 390 px wide (`--pos`), and white type stays readable on it.
- [ ] Every `<img>` has `alt`, `width` and `height`; decorative card pictures inside a named link have empty `alt`.
- [ ] Placeholder pictures are listed in your reply.

## Motion

- [ ] The hero settles once; reveals fade in once; nothing loops or moves on its own.
- [ ] With reduced motion, everything appears complete and still.
- [ ] Content is visible with JavaScript turned off, including every menu season and every card.

## Completeness and interactions

- [ ] Every link in the header, the sheet, the cards, the rows and the footer reaches a view, a section or a real page; the 404 view catches the rest.
- [ ] Header links stay on one line at 1440, 1024 and 768 px; below 900px only the wordmark, the toggle and the menu button remain.
- [ ] The menu sheet opens, closes with Escape, the close button and any link.
- [ ] The slider's arrows move one picture, disable at the ends, and only the current caption shows; it never moves by itself.
- [ ] The strip opens from its line (and from Subscribe on phones), and `#/?at=signup` opens it.
- [ ] The theme toggle works and remembers the choice; the system setting is the default.
- [ ] Months switch the panel; menu tabs work with clicks and arrow keys; `?season=` opens the right one; the plant switch swaps the course names.
- [ ] Filters update the list, the count and the empty message; `?cat=`, `?kind=` and `?topic=` preselect.
- [ ] Product links fill the product page; the stepper stays between 1 and 12.
- [ ] The booking form rejects closed days and past dates, disables sittings that do not exist that day, and preselects the table from `?table=`.
- [ ] Every form shows an error under each invalid field without moving the submit button, a sending state and a success panel that repeats the details, also inside `<iframe sandbox="allow-scripts">` and when submitted with Enter.
- [ ] Document titles change per view.

## Responsiveness

- [ ] Checked at 1440, 1024, 768, 390 and 360 px.
- [ ] No horizontal scrolling at any width (check `document.documentElement.scrollWidth <= innerWidth` in a normal, non-emulated 390px window too).
- [ ] On phones the hero still fills most of the screen, the strip stacks its fields, the tiles stack, and the letter picture leans left.
- [ ] Touch targets are at least 44px, small links included.

## Accessibility

- [ ] Landmarks: header, nav, main, footer; one `h1` per view.
- [ ] Text contrast meets WCAG 2.2 AA in both themes, including white type on every picture and the small sans on the cream strip.
- [ ] Focus rings are visible on paper, cream, forest and pictures.
- [ ] Chips and months use `aria-pressed`; tabs use `role="tablist"`, `aria-selected` and `aria-controls`; radio picks sit in a `fieldset` with a `legend`; the map has a title.

## Performance and sandbox

- [ ] The single-file page makes no network requests and runs inside `<iframe sandbox="allow-scripts">`.
- [ ] Two font families with Latin subsets; photographs compressed (WebP or AVIF, under 300 KB each).
- [ ] No `alert`, `confirm`, `prompt`, `window.open` or top navigation.

## Real brief

- [ ] Every sample name and string from the Replace checklist is gone, including dishes, products, prices, people, dates and the place.
- [ ] Every fact you drafted (opening days, sittings, prices, release dates, policies) is listed in your reply for the user to confirm.
- [ ] Nothing claims awards, stars, guide listings, reviews, certifications or press the user did not supply.
- [ ] If the user needs bookings or orders that arrive, a menu they can edit, payments, member accounts or a newsletter, you have read `references/kanorio.md`.
