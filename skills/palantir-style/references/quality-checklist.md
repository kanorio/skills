# Pre-delivery checklist

Walk this list after `node scripts/validate.mjs` prints `ok`.

## Look and feel

- [ ] The front page opens on a full-bleed photograph with the giant name cropped by the bottom edge, and a stack of mono captions beside it.
- [ ] At least one charcoal panel with white line drawings, leader-line labels, a caption strip and a giant cropped pair of words.
- [ ] The product or service index is numbered, set in the light weight, and divided by hairlines.
- [ ] At least one whole page is dark, and the header and footer follow it.
- [ ] Headlines are 400 or lighter in Title Case; captions and field labels are mono capitals at 10px; nothing else is bold.
- [ ] The palette is charcoal, white and grey; colour appears only in posters and the violet signal.
- [ ] Buttons and fields are square; only chips and arrow circles are round; quote cards keep their cut corner.
- [ ] Grey bar buttons appear at most once per page, at its end.
- [ ] Content is separated by hairlines, not boxes or shadows.

## Pictures and drawings

- [ ] Photographs show real places in natural light; no glowing dashboards, holograms or stock people at screens.
- [ ] Line drawings are 1px strokes without fills, with labels in HTML.
- [ ] Items without a photograph use a poster, not an invented picture.
- [ ] Nothing shows weapons, military vehicles, targets or surveillance.

## Motion

- [ ] The statement inks in on scroll and is fully readable with reduced motion or without JavaScript.
- [ ] Views, dialogs and panel swaps fade in at 280ms; nothing loops except the careers caret.
- [ ] With `prefers-reduced-motion`, nothing slides, types or fades.

## Completeness and interaction

- [ ] Every view in the subnav, menu, search index and footer exists; removed views are gone from all of them.
- [ ] The header subnav lists only the current section's pages and marks the current one; the front page has none.
- [ ] Poster titles and meta lines inside cards keep the poster's own text colour and size.
- [ ] At 390px every poster title and meta line stays inside its poster, and no motif runs through a title.
- [ ] Detail pages open from their list and from a direct address; an unknown slug shows the 404.
- [ ] `?to=` scrolls to the section and `?topic=` preselects the contact topic.
- [ ] The strip closes and stays closed; the theme toggle remembers its choice.
- [ ] Panel tabs work with clicks, arrows and arrow keys; platform tabs, role tabs and spotlight chips switch their content.
- [ ] Story, post and job filters work and the job count updates.
- [ ] Every form shows errors in reserved space, keeps the layout still, and shows a success panel that takes focus.
- [ ] The copy-link button gives feedback; the accordion opens and closes.
- [ ] No link points to `#` or to a missing view.

## Responsive

- [ ] At 1440, 1024 and 768 the header stays on one row.
- [ ] At 390 nothing scrolls sideways; the giant words crop at the frame without widening the page.
- [ ] On phones the action bar sits at the bottom of the screen and does not cover the footer.
- [ ] Rows stack to one column, the story grid to two then one, and the console drops its side columns.

## Accessibility

- [ ] Each view has one `h1`; the giant word has a visually hidden description.
- [ ] Focus rings are visible on white, grey and charcoal.
- [ ] Muted text, captions and labels meet 4.5:1 in both themes and on charcoal.
- [ ] Tabs use `role="tab"` with `aria-selected`; filter chips use `aria-pressed`; dialogs close with Escape.
- [ ] Words laid over photographs are `aria-hidden`; every image has meaningful alt text.

## Performance

- [ ] Two font files, preloaded once; no remote requests.
- [ ] Pictures are sized with `width` and `height`; no layout shift as fonts load.
- [ ] The inlined single file stays well under a few megabytes.

## Real brief

- [ ] Every drafted fact (customer, result, quote, office, date, person) is listed in the reply.
- [ ] No sample names from the Replace checklist remain.
- [ ] Results and quotes for real organisations come from the brief, not from imagination.
