# Pre-delivery checklist

Walk this list after `node scripts/validate.mjs` prints `ok` and you have looked at the site in a browser.

## Look and feel

- [ ] Pages are white with near-black light text; dark mode is complete and green-black.
- [ ] The header has the logo row, five links spread across the second row, and the 4px green rule under it.
- [ ] Every inner page opens with the breadcrumb (home icon, underlined links, boxed jump select) and a bold centred title.
- [ ] Section headings are pine green and bold; home section titles are near-black and centred.
- [ ] Tinted bands and the footer have a shallow arched top; the trip band arches into the hero with the thin green arc above it.
- [ ] The hero words sit in the round teal field at the lower left, and only the circle's bottom edge dips into the arc at every width, never the words or dots.
- [ ] Photo tiles end in a curve over a green title bar; all photographs are square-cornered.
- [ ] Main actions are solid green 3px buttons; secondary and external links are black outline buttons; task buttons under the hero are round pills.
- [ ] Tabs are boxed green outlines with the selected one filled; tables have a green head and grey zebra rows.
- [ ] Orange appears only on fare figures and the booking tab underline.

## Pictures

- [ ] Every picture shares the daylight, true-colour language; no text, logos, liveries or real characters inside pictures.
- [ ] Every `<img>` has `alt`, `width` and `height`; repeated pictures use `data-key` and `data-img`.
- [ ] Every referenced image file exists; stand-ins that remain are listed in the reply.

## Motion

- [ ] The carousel cross-fades every 6 seconds, pauses on hover and focus, and has a working pause button.
- [ ] Reduced motion removes animation and starts the carousel paused.

## Completeness and interaction

- [ ] Every view opens directly from its deep link (`template.html#/offers`) without leftovers from another view.
- [ ] The search row, menu sheet, theme toggle, task buttons, booking tabs, trip type, swap, filter bar with its empty state, pager, tabs (with arrow keys), accordions, seat-map tabs, calculator, jump selects and back-to-top all work.
- [ ] Every form shows inline errors on blur and on submit, and a success panel or result line; errors never move the button.
- [ ] Every link reaches a view, a section ID or a real page; no `href="#"`.

## Responsive

- [ ] 1440, 1024 and 768: the header never wraps.
- [ ] 390: the header is the logo with search, theme and menu; fare tiles scroll sideways inside their row; tables scroll inside their box; nothing else scrolls sideways.
- [ ] The breadcrumb keeps the home icon, the parent link and the select on phones.

## Accessibility

- [ ] One `h1` per view; headings in order.
- [ ] Tabs use `role=tablist`, `tab` and `tabpanel` with `aria-selected`; the carousel has a pause control.
- [ ] Focus is visible on every control; touch targets are at least 44px where they are primary actions.
- [ ] Contrast: white on the pine green and near-black on the tints pass 4.5:1 in both themes.

## Performance

- [ ] One font file, pictures under 300 KB, no external requests.
- [ ] No `loading="lazy"` in the single file.

## Real brief

- [ ] Every sample name in the Replace checklist is gone, from the page and from DESIGN.md.
- [ ] Fares, terms, allowances, tiers and schedules are the user's, or clearly marked placeholders listed in the reply.
- [ ] No invented awards, ratings, safety records, alliances or quotes.
