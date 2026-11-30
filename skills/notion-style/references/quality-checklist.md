# Pre-delivery checklist

Walk this list after `node scripts/validate.mjs` prints `ok` and you have looked at the site in a browser.

## Look and feel

- [ ] The page is pure white; headlines are bold (700), tight and short, at 64, 54, 42 or 22px.
- [ ] The header has links on the left, the mark alone in the middle and one small blue button on the right.
- [ ] Primary buttons are blue, secondary pale blue, third choices white with a hairline; the ink button appears only as the "take it" action on detail pages.
- [ ] Product views sit in a saturated pastel frame with a fine grain; gray cards have no border and no shadow.
- [ ] Pricing has one solid (ink) button per row, on the recommended plan; list sections use the bold "see all" link, product sections the blue "Learn more".
- [ ] Quotes and long reading text are in the serif; headlines are not.
- [ ] At least four signature elements appear on the home page: the three-part header, blue buttons, framed product views, ink drawings, serif quotes, gray cards, cover cards, the type logo row.
- [ ] No gradients, glass effects, heavy shadows, emoji or stock photos of people.
- [ ] Copy is short, specific and free of hype, lorem ipsum and em dashes.

## Illustrations and images

- [ ] Drawings use thick ink outlines, solid ink fills and at most three colors, and look right in both themes.
- [ ] Each drawing has one idea; people are simple figures, never a recognizable character.
- [ ] Meaningful drawings have `role="img"` and an `aria-label`; decorative ones and framed product views are `aria-hidden`.
- [ ] Every raster image has `alt`, `width` and `height`.

## Motion

- [ ] Reveals rise 10px and fade once; tab panels fade in; nothing loops.
- [ ] With reduced motion, everything appears instantly.
- [ ] Content is visible with JavaScript turned off, and a script error does not blank the page.

## Completeness and interactions

- [ ] Every nav, footer and card link reaches a view, a section or a real page; the 404 view catches the rest.
- [ ] The Resources dropdown opens, closes with Escape and an outside click.
- [ ] The mobile menu opens full screen, traps focus in the dialog, and closes with Escape, the close button and a link.
- [ ] The theme toggle works and remembers the choice; the system setting is the default.
- [ ] Tabs switch the framed view and work with the arrow keys.
- [ ] Topic tiles, search, journal topics, pages and story filters show an empty message when nothing matches.
- [ ] The pricing switch updates every price, including the comparison table.
- [ ] Every form shows an error under each invalid field without moving the button, a sending state, and a success message.
- [ ] Document titles change per view.

## Responsiveness

- [ ] Checked at 1440, 1024, 768, 390 and 360 px; the header never wraps.
- [ ] No horizontal scrolling at any width; the comparison table scrolls inside its own box.
- [ ] Grids collapse to two columns, then one; split heroes stack with the drawing below the text.
- [ ] Touch targets are at least 44px.

## Accessibility

- [ ] Landmarks: header, nav, main, footer; one `h1` per view.
- [ ] Text contrast meets WCAG 2.2 AA in both themes, including muted text on gray cards and white text on blue.
- [ ] Focus rings are visible on every interactive element.
- [ ] Form fields have labels; errors are announced and linked with `aria-describedby`.

## Performance and sandbox

- [ ] The single-file page makes no network requests and runs inside `<iframe sandbox="allow-scripts">`.
- [ ] Two font files (the sans and the serif); the file stays under 2 MB.
- [ ] No `alert`, `confirm`, `prompt`, `window.open` or top navigation.

## Real brief

- [ ] Every sample name and string from the Replace checklist is gone.
- [ ] Every fact you drafted is listed in your reply for the user to confirm.
- [ ] Nothing claims awards, certifications, user numbers or press the user did not supply.
- [ ] If the user needs forms that deliver, editable content, checkout or member login, you have read `references/kanorio.md`.
