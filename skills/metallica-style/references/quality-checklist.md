# Pre-delivery checklist

Walk this list after `node scripts/validate.mjs` prints `ok` and you have looked at the site in a browser, in light and dark.

## Look and feel

- [ ] Sections alternate between black and paper, and every change of surface is a tall diagonal cut with one long shard.
- [ ] At least five signature elements are on the home page: the shard cut, picture heads, faint watermark words, date cards, rails with a progress line, the red club band, square outline buttons.
- [ ] Every inner page opens on a full-bleed picture with a centered title (the article on the picture alone) and ends with the red club band and the black footer.
- [ ] Every headline is Jost 700 in uppercase through CSS at modest sizes (60px picture titles, 34px section heads); the source text is in normal case.
- [ ] Watermark words are faint, solid and widely spaced, one per section, never over content.
- [ ] Club red appears only on the club band, the fan club strip, club tags and the cart count; crimson only on sale prices, the sale category and errors; headings are never red.
- [ ] No rounded corners except the Listen pill and the play mark, no soft shadows except the tilted member pass, no gradients on controls, emoji or stock photos.
- [ ] Copy is short and concrete, with no exclamation marks, hype words, lorem ipsum or em dashes; list heads may end with an ellipsis.

## Images

- [ ] Every image follows one language: live pictures lit red or amber, portraits in black and white, record covers with at most one strong color, no text, no faces.
- [ ] Feature icons (perks, help topics, sibling links) are solid glyphs; only interface icons are lines.
- [ ] Picture-head titles read on the dark veil at every width; slide copy sits clear of the arrows and dots.
- [ ] Product images share one backdrop and ratio.
- [ ] Every image has `alt`, `width` and `height`; decorative card images have `alt=""`.
- [ ] User photos, if any, are black and white, cropped to the slot ratios, and the user owns them.

## Motion

- [ ] Reveals play once and stop hard; nothing floats, bounces, loops or advances on its own.
- [ ] Decorative card pictures use `art-*` classes, so the single file embeds each picture once.
- [ ] With reduced motion, everything is already open and the watermark words stay still.
- [ ] Content is visible with JavaScript turned off, including both media tabs and the first home slide; rails scroll by hand.

## Completeness and interactions

- [ ] Every nav, footer, card and button link reaches a view, a section or a real page; the 404 view catches the rest.
- [ ] Ticket links point to the user's real ticket sellers, or to the show page notes until those exist; sold-out lines are struck-through text, not links.
- [ ] The menu opens full screen on every width, closes with Escape, the close button and any link, and its search jumps to a view or says nothing matched.
- [ ] The theme toggle works and remembers the choice; the system setting is the default.
- [ ] Region, category, price, type and year filters work, show an empty message, and follow `?region=`, `?category=`, `?price=` and `?type=`; the sort menus reorder the lists.
- [ ] Rails scroll with the arrows and by hand, and the progress segment follows; the show page fills from `?date=` and links the neighbouring dates.
- [ ] The media tabs switch with clicks and arrow keys.
- [ ] The product page asks for a size before adding, swaps images from the thumbnails, steps the quantity between 1 and 6, and updates the cart count.
- [ ] Every form shows an error under each invalid field, a sending state and a success message, and works when the button is pressed or Enter is typed, also inside a sandboxed frame.
- [ ] Document titles change per view.

## Responsiveness

- [ ] Checked at 1440, 1024, 768, 390 and 360 px.
- [ ] No horizontal scrolling at any width: watermark words and cuts are clipped by their sections, tables scroll inside their own container.
- [ ] The header links fold into the menu below 1100px and never wrap; the slide copy moves to the left on phones.
- [ ] Date cards drop to two and then one column; product grids to two; the store side menu starts closed on phones.
- [ ] Buttons are 40px with a 44px hit area; icon buttons and fields are at least 44px; dense text rows (card links, questions, side menu, page numbers) are at least 36px.

## Accessibility

- [ ] Landmarks: header, nav, main, footer; one `h1` per view.
- [ ] Text contrast meets WCAG 2.2 AA in both themes on paper, on black, on charcoal cards and on red, including small dates and the dimmed tab.
- [ ] Focus rings are visible on black and on paper (they use the surface's text color).
- [ ] Ticket states say their meaning in words ("Tickets sold out", "Few left"); strike-through and red are never the only cue.
- [ ] Watermark words, cuts, the fan club strip and the member pass are `aria-hidden`.
- [ ] Form fields have labels; errors are linked with `aria-describedby`; tabs use `role="tab"`, `aria-selected` and `aria-controls`.

## Performance and sandbox

- [ ] The single-file page makes no network requests and runs inside `<iframe sandbox="allow-scripts">`.
- [ ] Two font families; the whole file stays under about 2 MB with the art embedded.
- [ ] No `alert`, `confirm`, `prompt`, `window.open` or top navigation.

## Real brief

- [ ] Every sample name and string from the Replace checklist is gone, including dates, venues, prices and track lists.
- [ ] Every fact you drafted (dates, venues, prices, credits, member names, record history, answers to questions) is listed in your reply for the user to confirm.
- [ ] Nothing claims sales, awards, chart positions or audience numbers the user did not supply.
- [ ] If the user needs forms that deliver, a real store and checkout, member login for the fan club, a newsletter or news they edit, you have read `references/kanorio.md`.
