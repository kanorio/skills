# Pre-delivery checklist

Walk this list after `node scripts/validate.mjs` prints `ok` and you have looked at the site in a browser.

## Look and feel

- [ ] Open pages are white and unframed under the floating window bar with its 2px hard shadow; only the home view sits in the 1px frame on grid paper.
- [ ] The bar has the home cell, the breadcrumb path cell, square icon cells and five evenly spaced links; the current section sits on its tinted block.
- [ ] Headlines are Anton uppercase (product titles and subheads may be mixed case); everything else is Chivo Mono; Instrument Serif appears only on long reads.
- [ ] Home: hero tile with white display type and a caption strip, then bento tiles with 1px frames, 2px hard shadows and caption strips with tags, dot fillers where rows would have holes.
- [ ] Products stand as cut-outs on the page color, with no card or border.
- [ ] Each content category has exactly one tag color, used the same way on tags, tabs and the menu row.
- [ ] Corners are square except the dashed note box and the one Show more pill; no soft shadows, gradients, blur, emoji or icon fonts.
- [ ] The footer is ruled link cells and icon cells, with no wordmark; there is no ticker.
- [ ] Copy is short, honest and specific, with no hype words, em dashes or lorem ipsum.

## Pictures

- [ ] Every picture slot holds the user's photo or a drawing stand-in; placeholders are listed in your reply.
- [ ] Photos follow `images.md`: flash-lit subjects on flat backdrops, cut-outs on white, one grade for the site.
- [ ] Drawings use `currentColor` lines and token fills and read in light and dark.
- [ ] Meaningful pictures have alt text or `role="img"` with `aria-label`; decorative ones are `aria-hidden`.

## Motion

- [ ] Tiles reveal once and lift with a bigger hard shadow on hover and focus; outlined buttons lift and press.
- [ ] With reduced motion everything appears in place.
- [ ] Content, including the hidden "show more" items, is visible with JavaScript turned off.

## Completeness and interactions

- [ ] Every link reaches a view, a section or a real page; the 404 view catches the rest.
- [ ] The breadcrumb, the document title and the current menu-row link change per view.
- [ ] The triangle cell hides and shows the menu row; the menu sheet opens, traps focus, and closes on a link, the close cell and Escape.
- [ ] The theme toggle works and remembers the choice; the system setting is the default.
- [ ] Tabs show an empty message when nothing matches, and `?cat=` presses a tab; `?topic=` picks a contact topic.
- [ ] Adding to the basket updates the count, shows the toast, and the basket totals, delivery note and empty state are right.
- [ ] Every form shows an error under each invalid field without moving the button, a sending state and a success message, also inside `<iframe sandbox="allow-scripts">`.

## Responsiveness

- [ ] Checked at 1440, 1024, 768, 390 and 360 px in light and dark.
- [ ] No horizontal scrolling at any width; the bar never wraps.
- [ ] The bento falls from 4 to 2 columns without holes; the menu row turns into the menu cell under 860px.
- [ ] Giant headlines wrap on whole words and never overflow; touch targets are at least 44px.

## Accessibility

- [ ] Landmarks: header, nav, main, footer; one `h1` per view.
- [ ] Text contrast meets WCAG 2.2 AA in both themes, including white type on the hero and text on tags and the pink band.
- [ ] Focus rings are visible on every control, and a focused tile link outlines the whole tile.
- [ ] Display headlines are written in normal case and uppercased with CSS.
- [ ] Form fields have labels; errors are announced and linked with `aria-describedby`; the topic blocks are real radio buttons.

## Performance and sandbox

- [ ] The single-file page makes no network requests and runs inside `<iframe sandbox="allow-scripts">`.
- [ ] Three font files at most; the file stays under 2 MB.
- [ ] No `alert`, `confirm`, `prompt`, `window.open` or top navigation.

## Real brief

- [ ] Every sample name and string from the Replace checklist is gone.
- [ ] Every fact you drafted (prices, stats, years, quotes, addresses, delivery rules) is listed in your reply for the user to confirm.
- [ ] Nothing claims awards, certifications, sales numbers or press the user did not supply.
- [ ] If the user needs forms that deliver, a real basket and checkout, editable content or member login, you have read `references/kanorio.md`.
