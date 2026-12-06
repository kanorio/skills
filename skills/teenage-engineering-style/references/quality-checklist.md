# Pre-delivery checklist

Walk this list in a browser at 1440, 1024, 768 and 390 px wide, in light and dark, with the console open.

## Look and feel

- [ ] Every view sets one `data-ground`, and the header and footer take that ground when the view opens (the store, product and cart headers are a black band).
- [ ] Copy is lowercase; sentence headings end with a full stop; product names and labels do not.
- [ ] One family (Albert Sans) in light weights; nothing above 400.
- [ ] The desktop header keeps its scale: 80 px pictograms, 26 px name and titles, 13 px sub-links and a mark about 150 × 80 at 1440. It stays on one line at 1440, 1024 and 901; below 1420 px the paragraph hides, below 1190 px the sub-links hide; below 900 px the phone bar takes over.
- [ ] Pictograms are outlines on black, ink and mid grounds and solid on white and pale ones.
- [ ] Red appears only in notices and errors. Countdowns and figures are plain thin digits.
- [ ] Nothing is set below 13 px; every size comes from 13, 16, 19, 26, 40 and 53.
- [ ] Corners are square except media (18 px), the cabinet panel (12 px), phone tiles (10 px), pills and the phone's grey buttons.
- [ ] No box or button has a shadow, except the pulled-out drawer.

## Pictures

- [ ] Every product, scene and journal picture is a render or photograph of a physical object on a clean ground with a soft shadow; nothing is a flat illustration.
- [ ] No picture shows a logo, a person's face or readable text.
- [ ] Each picture is embedded once (`src` plus `data-img`); repeats carry only the key.
- [ ] Product renders sit on the exact `--tile` grey: no visible edge, no white halo, no hard shadow, and the object takes about a third of the tile.
- [ ] `--clay` matches the cabinet picture's edge colour, and the drawer buttons sit exactly on the drawers in the picture.
- [ ] Seen at full size, no picture shows banding, jagged edges, moiré on grilles or a blurred surface.
- [ ] Every `<img>` has `alt`, `width` and `height`.

## Motion

- [ ] Views fade in; drawers, slides, the cart tab and the menu use `--base`; nothing bounces.
- [ ] Countdowns tick once a second without shifting their width.
- [ ] With reduced motion, nothing fades, scales or slides.

## Completeness and interactions

- [ ] Every header link, sub-link, menu row and footer link reaches a view or a section.
- [ ] Every view opens from a deep link (`#/buy?id=…`, `#/guide?id=…`, `#/store?cat=…`, `#/contact?topic=…`).
- [ ] Store filters change the grid, the title and the live count; an empty category shows the empty note.
- [ ] Plus buttons and "add to cart" update the cart count in the header, the phone bar and the menu; sold-out products cannot be added.
- [ ] The cart changes quantities, removes lines, recalculates shipping and totals, and shows the empty state.
- [ ] Checkout, contact and newsletter forms show inline errors on the submit button's click and a success panel; checkout also shows an order reference.
- [ ] Guide rows filter by language; each row opens its guide with the right name, version and line drawing.
- [ ] The journal tag filter and the store locator search and product filters work, with empty states.
- [ ] The theme toggle switches and remembers the theme; the system setting applies when nothing is saved.
- [ ] With JavaScript off, every view, drawer note and product is readable in order.

## Responsive

- [ ] Nothing scrolls sideways at 390 px.
- [ ] On phones the store grid has two columns and only wide tiles span the full width; the cabinet sits above its text and its labels show only numbers.
- [ ] Every control is at least 44 px tall on touch screens.

## Accessibility

- [ ] One `h1` per view; headings in order.
- [ ] Focus is visible on every link, button, drawer and field.
- [ ] The menu is a `<dialog>` that closes with Escape and returns focus to its button.
- [ ] Text contrast holds on every ground, including white text on the orange locator header and on dark guide rows.
- [ ] The store count, the quantity and the "added" message use `aria-live` or `role="status"`.

## Performance

- [ ] The single file stays under about 0.6 MB with the font and pictures embedded.
- [ ] Every picture is about twice its shown width (products 960 px, full-bleed and cabinet 2880 px, range and journal 1720 px); WebP at quality about 70; at most two or three full-bleed pictures.
- [ ] No `loading="lazy"` (it breaks inside sandboxed frames), no remote requests.

## Real requirements

- [ ] Prices, delivery promises, stock notes, warranty and spare-part terms come from the user, or are marked as placeholders and listed in the reply.
- [ ] Shops in the locator, release notes and journal posts are real or clearly marked.
- [ ] No sample names, references (`FH-`) or storage keys remain (see the replace checklist in `SKILL.md`).
