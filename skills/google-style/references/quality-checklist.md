# Pre-delivery checklist

Walk this list after `node scripts/validate.mjs` prints `ok` and you have looked at the site in a browser, in light and dark.

## Look and feel

- [ ] The home page's first screen holds only the wordmark, the pill search box, two quiet grey buttons, one line of small links, the corner utility links and the footer bar. No pictures, cards or marketing copy.
- [ ] On home the header has no logo; inner pages show the mark, wordmark and section word on the left and a tab row where the current tab is blue over a blue indicator.
- [ ] At most one filled blue pill per section (the header action, a section's main action or a form's submit); next to it only tonal or outlined pills and text links.
- [ ] Color is the blue, the pale tonal blue, the four tints on feature cards (text in the matching ink) and the small category dots; no gradients, no colored headings on white, the post band is the only tinted full-width area.
- [ ] Headlines and card titles are Gantari 400, never bold; index intros are centered, the post headline is left-aligned.
- [ ] Listing and note cards are grey 24px boxes with the picture on top; panels are pale with white icon wells; no card has a shadow at rest.
- [ ] Fields are 56px with 4px corners and floating labels that never cover typed text.
- [ ] Inner pages end in the link-column footer (folded on phones); home keeps the grey bar.
- [ ] Copy is plain and brief, leads with the answer, and has no exclamation marks, emoji or lorem ipsum.

## Images

- [ ] Every listing and note has its own picture in one consistent daylight language, cropped to 16:10 on cards and 4:3 on detail pages.
- [ ] Pictures always have rounded corners and never sit behind text.
- [ ] The home view has no pictures.
- [ ] No other company's photos, logos or products; every image has `alt`, `width` and `height`.

## Motion

- [ ] Views and the home column rise in once; nothing loops, bounces or follows the scroll.
- [ ] The search box lifts with a shadow on hover and focus; the suggestion list fades in.
- [ ] With reduced motion everything is visible at once.
- [ ] Content is visible with JavaScript turned off.

## Completeness and interactions

- [ ] Every header, menu, card, chip, footer and button link reaches a view, a section or a real page; the 404 view catches the rest.
- [ ] The theme toggle works and remembers the choice; the system setting is the default.
- [ ] The home box suggests real content as you type, the arrow keys and Enter work, Escape closes the list, and the clear button empties it. "Search" and the second button both do something.
- [ ] Index-page search boxes filter as you type; chips follow `?cat=`; counts, "Show more" and empty states are right.
- [ ] Detail pages follow `?id=`, and save, share and nearby work.
- [ ] Every form shows an error under each invalid field without moving the button, a sending state and a success panel, and works with the button and with Enter, also inside a sandboxed frame.
- [ ] Document titles change per view.

## Responsiveness

- [ ] Checked at 1440, 1024, 768, 390 and 360 px.
- [ ] No horizontal scrolling at any width.
- [ ] The header never wraps; below 900px it is the menu button at the far left, the wordmark and the filled pill, and the links move into the left drawer.
- [ ] The two home buttons stay side by side or wrap neatly; button labels never break inside.

## Accessibility

- [ ] Landmarks: header, nav, main, footer; one `h1` per view (the wordmark on home).
- [ ] Text contrast meets WCAG 2.2 AA in both themes, including muted text on the pale panels, white on blue and navy on light blue in dark mode.
- [ ] Focus is visible on every link, button, chip and field; the search box shows its shadow on focus.
- [ ] The home box is a combobox: `aria-expanded`, `aria-controls`, `aria-activedescendant` and options with `aria-selected`.
- [ ] Icons are `aria-hidden`; icon-only buttons have an `aria-label`; chips and toggles use `aria-pressed`.
- [ ] Form fields have labels; errors are linked with `aria-describedby`; option groups are fieldsets with a legend.

## Performance and sandbox

- [ ] The single-file page makes no network requests and runs inside `<iframe sandbox="allow-scripts">`.
- [ ] One font file; the whole file stays under 1 MB with the pictures embedded.
- [ ] No `alert`, `confirm`, `prompt`, `window.open` or top navigation.

## Real brief

- [ ] Every sample name and string from the Replace checklist is gone, including place names, areas, hours, events, notes, people and the email address.
- [ ] Every fact you drafted (hours, addresses, dates, prices, timetables, policies) is listed in your reply for the user to confirm.
- [ ] Nothing claims awards, ratings, reviews, certifications or numbers the user did not supply.
- [ ] If the user needs forms that deliver, content they edit themselves, accounts, a newsletter, payments or hosted media, you have read `references/kanorio.md`.
