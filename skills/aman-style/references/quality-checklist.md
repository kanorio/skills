# Pre-delivery checklist

Walk this list after `node scripts/validate.mjs` prints `ok` and you have looked at the site in a browser.

## Look and feel

- [ ] The page is limewash with warm charcoal text, the footer is white, and the evening theme is warm near-black, never pure black.
- [ ] The header has two rows on desktop: Menu, the spaced sans wordmark, Reserve; then the property name in tracked serif capitals and its pages, the current one underlined.
- [ ] Page titles and section titles are one small size (about 38px), weight 500, centred; only the feature article uses the display size.
- [ ] Eyebrows sit on cards and feature blocks, in the text colour; page titles have none.
- [ ] Buttons are square: solid charcoal for Reserve, Sign up and the booking step; outlined for Check availability, Make an enquiry and Contact us; underlined words for Discover more.
- [ ] Inner pages follow the skeleton: centred title, sub-tabs where there are sections, a wide picture, a centred introduction, picture modules that swap sides, a hairline list, a rail, an action row.
- [ ] Rails show a centred progress line and run off the right edge, with cards outside the visible part faded; the strip is scrolled to its middle.
- [ ] There is no accent colour, gradient, shadow, badge or text over a picture.
- [ ] Copy is calm and specific: exact times and distances, few adjectives, no hype words or exclamation marks.

## Pictures

- [ ] All pictures share one light and one grade (natural light, warm natural colour, empty space).
- [ ] The strip and the gallery mix landscape, portrait and square frames.
- [ ] Crops keep the subject in both the desktop and the phone hero.
- [ ] Every `<img>` has `alt`, `width` and `height`; decorative card pictures inside a named link have empty `alt`.
- [ ] Placeholder pictures are listed in your reply.

## Motion

- [ ] Reveals rise and fade once; pictures settle once; the hero drifts once; nothing loops or advances on its own.
- [ ] With reduced motion, everything appears complete and still, and a hero video shows its poster.
- [ ] Content is visible with JavaScript turned off, including both dining panels, every pavilion and every booking step.

## Completeness and interactions

- [ ] Every property-row link, menu link, card, rail, footer and text link reaches a view, a section or a real page; the 404 view catches the rest.
- [ ] The property row stays on one line at 1440 and 1280 px and hides itself when its links do not fit; the menu carries every page.
- [ ] The menu opens from the left, traps focus, opens its second column from the arrow items, and closes with Escape, the close button, a click outside and a link.
- [ ] The phone's Reserve bar shows below 860px and never covers the footer's last line.
- [ ] The theme toggle works, its word changes (Evening, Daylight) and it remembers the choice; the system setting is the default.
- [ ] Rails and the strip scroll by touch, trackpad and mouse drag, and the progress line follows.
- [ ] Sliders move by one picture with the arrows, and the count and caption follow a swipe.
- [ ] Sub-tab filters update the list and the empty message; `?outlook=`, `?season=` and `?kind=` preselect.
- [ ] Dining tabs work with clicks and arrow keys; `?tab=` opens the right one. Fold rows open and close.
- [ ] The gallery switches between Grid and Single.
- [ ] Booking: arrival cannot be in the past, departure must be after arrival, the summary shows the chosen dates, `?room=` and `?topic=` preselect, Back returns a step, Enter moves forward, and the confirmation repeats the details.
- [ ] Every form shows an error under each invalid field without moving the submit button, a sending state and a success panel, also inside `<iframe sandbox="allow-scripts">`.
- [ ] Document titles change per view.

## Responsiveness

- [ ] Checked at 1440, 1280, 1024, 768, 390 and 360 px.
- [ ] No horizontal scrolling at any width (check `document.documentElement.scrollWidth <= innerWidth` in a normal, non-emulated 390px window too).
- [ ] On phones the hero is edge to edge, the two-picture modules keep their pictures side by side above the text, and rails show part of the next card.
- [ ] Touch targets are at least 44px, text links and outlined buttons included.

## Accessibility

- [ ] Landmarks: header, nav, main, footer; one `h1` per view.
- [ ] Text contrast meets WCAG 2.2 AA in both themes, including eyebrows, captions and placeholder text.
- [ ] Focus rings are visible on limewash, paper, stone, white and warm black.
- [ ] Sub-tab filters and the layout switch use `aria-pressed`; tabs use `role="tablist"`, `aria-selected` and `aria-controls`; menu arrows use `aria-expanded`; booking steps mark the current one with `aria-current="step"`; the map has a title and a description.

## Performance and sandbox

- [ ] The single-file page makes no network requests and runs inside `<iframe sandbox="allow-scripts">`.
- [ ] Two font families with Latin subsets; photographs compressed (WebP or AVIF, under 300 KB each).
- [ ] No `alert`, `confirm`, `prompt`, `window.open` or top navigation.

## Real brief

- [ ] Every sample name and string from the Replace checklist is gone, including room names, sizes, treatments, menus and people.
- [ ] Every fact you drafted (rates, sizes, times, distances, policies, treatments) is listed in your reply for the user to confirm.
- [ ] Nothing claims awards, ratings, reviews, certifications, star classifications or press the user did not supply.
- [ ] If the user needs enquiries that arrive, rooms or menus they can edit, payments, member accounts or a newsletter, you have read `references/kanorio.md`.
