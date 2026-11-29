# Pre-delivery checklist

Walk this list after `node scripts/validate.mjs` prints `ok` and you have looked at the site in a browser.

## Look and feel

- [ ] The home page is the desk: an empty white canvas with three to five icons, most of them unlabelled, three grey words at the top edge and one footer line. No headline, hero, grid, announcement or paragraph.
- [ ] Every section that holds many things is a folder icon; at most one document and one small picture sit on the desk.
- [ ] Folders are drawn from `#i-folder` at whole-number scales (68 x 56 or 34 x 28), crisp, raised (light top and left, black bottom and right) with the checkerboard; the yellow folder appears at least once.
- [ ] Folder pages are white (charcoal in dark); every file page is black and bare, starting with the back arrow and a 10px date, count or name, with no header words and no footer.
- [ ] One monospace family at 13px everywhere, 10px only beside the back arrow and for counts. No bold, no bigger title, no second interface family.
- [ ] Names, navigation, dates and buttons are lowercase; body sentences use normal capitals.
- [ ] Hover turns words red-orange and nothing else; desk icons do not change on hover. The accent never fills anything.
- [ ] The only framed things are the menu panel, buttons that send or add, a chosen option, the success panel (2px frame, hard shadow) and a paper document (hairline frame). Links that only go somewhere are bare words with an arrow.
- [ ] Nothing looks like an operating system beyond draggable desk icons and the menu panel: no windows, title bars, dock, menu-bar clock, trash or double-click.
- [ ] Copy is plain and quiet. No hype words, no exclamation marks.

## Pictures

- [ ] Pictures are small: 84px on the desk and in folders, 200px for a record or item, 210px in a note, 300px for a picture-only note; only a paper document is large. None is full-bleed.
- [ ] Every folder's squares share one crop and one ground; photographs inside notes are black and white.
- [ ] Every `<img>` has `alt`, `width` and `height`; folder pictures describe the picture; the desk picture's alt names what it is because it has no label.
- [ ] Placeholder pictures are listed in your reply.

## Motion

- [ ] Views change at once; nothing fades, slides or loops.
- [ ] Desk icons can be dragged with a mouse and a finger, stay where they are dropped with a dotted box until the empty desk is clicked; a press that does not move opens them.
- [ ] Content is visible with JavaScript turned off: the desk, every folder, the first record, the first note, every form; the store word shows its panel on hover or focus.
- [ ] A script error leaves every view visible (the `js` class comes off).

## Completeness and interactions

- [ ] Every desk icon, header word, menu link, grid square, row, button and footer word reaches a view, a section or a real page; unknown slugs and child routes without a slug show the 404 view.
- [ ] The three header words stay on one line at 1440, 1024, 768 and 390 px.
- [ ] The menu panel opens from its word, the word turns accent with a downward arrow, and it closes on a click outside, Escape and a choice.
- [ ] The desk picture opens the lightbox on flat opaque grey with no caption; Escape and any click close it.
- [ ] The theme toggle is in the top right of every view, works and remembers the choice; the system setting is the default.
- [ ] Each folder's filter words update the contents, the count and the empty message; counts are right; `?kind=`, `?region=` and `?view=list` preselect.
- [ ] Every record, item and note in a folder has its data entry, and its file shows its own title, date, picture or paper and text, plus the next link.
- [ ] Shows open in place to doors, prices and how to buy.
- [ ] Items need an option before "add to bag"; sold-out options are disabled; a fully sold-out item says so.
- [ ] Every form shows an error under each invalid field without moving the submit button, a sending state and a success panel that repeats what was sent, also inside `<iframe sandbox="allow-scripts">` and when submitted with Enter.
- [ ] Document titles change per view, including record, item and note names.

## Responsiveness

- [ ] Checked at 1440, 1024, 768, 390 and 360 px; desk icons never touch or overlap at any of them (adjust `--x`/`--y` and `--mx`/`--my`), and the phone desk fits one screen.
- [ ] No horizontal scrolling at any width (check `document.documentElement.scrollWidth <= innerWidth` in a normal, non-emulated 390px window too).
- [ ] On phones folders show three squares per row, show rows stack, and the notify form stacks.
- [ ] On touch screens every word link, filter word, button, option and field is at least 44px (the `pointer: coarse` block); with a mouse the words may stay at 28 to 36px.

## Accessibility

- [ ] Landmarks: header, nav, main, footer; one `h1` per view (visually hidden on the desk).
- [ ] Text contrast meets WCAG 2.2 AA in both themes, including the muted header words on white and the accent on black.
- [ ] Focus rings are visible on white, charcoal and black.
- [ ] Back arrows have an `aria-label` that names the destination; unlabelled desk icons have `aria-label`; icons are `aria-hidden`.
- [ ] Filter words and the layout switch use `aria-pressed`; the menu word uses `aria-expanded`; counts are `aria-live`; errors are announced.

## Performance and sandbox

- [ ] The single-file page makes no network requests and runs inside `<iframe sandbox="allow-scripts">`.
- [ ] One font family, Latin subset, one weight; pictures small (SVG, WebP or AVIF under 200 KB each).
- [ ] No `alert`, `confirm`, `prompt`, `window.open` or top navigation.

## Real brief

- [ ] Every sample name and string from the Replace checklist is gone, including record and note titles, venues, store items, addresses, the typed sheet and the signature line.
- [ ] Dates, venues, prices, track lengths, stock and quotes are the user's own; anything you drafted is listed in your reply.
- [ ] Nothing claims sold-out shows, sales figures, press, awards or collaborators the user did not supply.
- [ ] If the user needs messages that arrive, content they can edit without code, a real cart and checkout, a newsletter or image hosting, you have read `references/kanorio.md`.
