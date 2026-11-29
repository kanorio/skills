# Pre-delivery checklist

Walk this list after `node scripts/validate.mjs` prints `ok` and you have looked at the site in a browser.

## Look and feel

- [ ] The canvas is white (near-black in dark), every grey is neutral, and colour comes only from the pictures, the information tint and the menu glow.
- [ ] One geometric sans at 400 and 16px on the home page and the lists; 600 only on cover titles; the serif only in the wordmark.
- [ ] The home page opens with a picture, not a headline. Every post is one picture at the same width, its left edge moving from post to post, with wide gaps; no two pictures side by side, none overlapping. The cut-out object sits in the white space beside the first post.
- [ ] Captions are long and specific: what the work is, where it is, until when, who took the photograph, and a date in black.
- [ ] The header has no bar: wordmark, then Search / the count / the three section words in the middle, then "Item ● Section ● Menu".
- [ ] Detail pages open on the bold title alone, then near-white thumbnails, then one picture per screen on charcoal (caption bottom-left, "1 of n" bottom-right, a faint keyword above, the title's ghost behind), then the information on the item's pale tint. Each holds six to twelve pictures.
- [ ] Index pictures keep their own proportions, bottoms aligned per row; the year in view is held mid-screen.
- [ ] Radius is 0 everywhere; no cards, borders around pictures, shadows or big footer.
- [ ] Copy is calm and concrete. No hype words or exclamation marks.

## Pictures

- [ ] Every picture is the user's own work (or a listed stand-in), with the photographer credited where the user gave one.
- [ ] Every `<img>` has `alt`, `width` and `height`.
- [ ] Every picture file appears in the markup with `data-img`, or in the `IMAGES` map with its path written out; `WORKS`, `SHOWS` and `POSTS` only name keys.
- [ ] Placeholder pictures are listed in your reply.

## Motion

- [ ] Posts rise in once; the object drifts slowly; the drawer slides in while the page moves aside under the glow. Nothing else moves.
- [ ] With reduced motion, everything appears complete and still.
- [ ] Content is visible with JavaScript turned off: every view in order, the first artwork and the first text included.

## Completeness and interactions

- [ ] Every view opens correctly from its deep address in a fresh tab; unknown artwork, exhibition and text slugs show the 404 view.
- [ ] Every picture, caption link, tile and drawer link reaches a view, a section or a real page.
- [ ] The header stays on one line at 1440, 1024 and 768 px; the item title folds away first.
- [ ] Menu opens the drawer; it closes with Escape, the close button, a click on the glow and any link; its search field sends Enter to the search view; the theme switch works there and in the header, and remembers the choice.
- [ ] "Older" shows the remaining posts.
- [ ] Artwork, exhibition and text filters update the grid, the count and the empty state; Images and List switch; `?medium=`, `?when=`, `?kind=` and `?view=list` preselect.
- [ ] Every artwork tile has a `WORKS` entry and every exhibition tile a `SHOWS` entry; the header words jump to the bands and the one in view is underlined; a thumbnail scrolls to its picture; Related links and Back work.
- [ ] Every text in the reading list opens (`POSTS` has an entry for each one after the first).
- [ ] Search finds artworks, exhibitions and texts by words in their titles and lines, shows a count, and says so when nothing matches.
- [ ] Every form shows an error under each invalid field without moving the submit button, a sending state and a success sentence, also inside `<iframe sandbox="allow-scripts">` and when submitted with Enter.

## Responsive

- [ ] At 390 nothing scrolls sideways (check `document.documentElement.scrollWidth <= innerWidth` without phone emulation); home posts and index pictures run full width.
- [ ] Detail-page pictures fit the screen height on desktop and the width on phones; the drawer takes about 60% of a phone screen.

## Accessibility

- [ ] One H1 per view (visually hidden on the home page and indexes; the cover title elsewhere).
- [ ] Every control is at least 44 by 44px; focus rings are visible in both themes, on the charcoal band, on the tint and in the drawer.
- [ ] Body text meets 4.5:1 in both themes, in the drawer and on the tint; grey lines too.
- [ ] Counts and search results are announced (`role="status"`); the drawer is a modal `<dialog>` with a label and a close button.

## Performance

- [ ] One file, no network requests; two font files; pictures under 300 KB each.
- [ ] Scroll handlers only read positions (the header band and the held year), throttled to one frame.

## Real brief

- [ ] Every sample name, venue, date and photographer from the Replace checklist is gone.
- [ ] Facts the brief did not give (venues, dates, prices, collections, photographers) are marked as placeholders and listed in your reply.
- [ ] Your reply says that the forms send nothing until a real endpoint is connected, if the user has not connected one.
