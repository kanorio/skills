# Pre-delivery checklist

Walk this list after `node scripts/validate.mjs` prints `ok` and you have looked at the site in a browser.

## Look and feel

- [ ] The canvas is white (charcoal in dark), every grey is neutral, and the only colour on the page comes from pictures.
- [ ] One sans at regular weight for every word of the interface, 500 only for small emphasis; the open serif only in the wordmark and the footer name. Page titles 52px at most. No bold headlines, no italics, no tracked capitals.
- [ ] The home page opens with one project full bleed, its caption in white at the bottom left and the dots at the bottom right.
- [ ] The sentence pill sits in the hero and docks at the bottom of the window after the hero and on the work page; its words read naturally for this trade. Opening a word fogs the whole page, header included, and shows the large panel at the bottom centre with the tags above the sentence.
- [ ] Captions sit under pictures in two lines, name in text colour, one sentence in grey.
- [ ] Dark bands alternate with white rows of work on the home page (never two in a row); inner pages have at most one.
- [ ] Every page ends on the black footer with labelled rows and the studio name across the full width.
- [ ] Buttons, chips, tags and fields are grey rectangles with a 4px radius; one solid button per form.
- [ ] Copy is plain and specific: what was made, for whom, the problem and the idea. No hype words or exclamation marks.

## Pictures

- [ ] Every project picture shows the work itself, centred, so it survives the crops (check the wide hero, the tall tiles and the 21:9 next-project picture).
- [ ] Portraits share one treatment (black and white, same framing).
- [ ] Every `<img>` has `alt`, `width` and `height`; work-grid pictures describe the work; pictures in already-named links have empty `alt`.
- [ ] Placeholder pictures are listed in your reply.

## Motion

- [ ] The hero advances every six seconds and pauses on hover and focus; tiles rise when the selection changes; swapped words roll in.
- [ ] With reduced motion, the hero stays still and everything appears complete.
- [ ] Content is visible with JavaScript turned off: the first hero slide, every tile, the first project and the first essay.

## Completeness and interactions

- [ ] Every slide, tile, card, row, tag and footer link reaches a view, a section or a real page; unknown project and post slugs show the 404 view.
- [ ] Header links stay on one line at 1440, 1024 and 768 px; when they do not fit, the menu button appears.
- [ ] The menu sheet opens, traps focus, and closes with Escape, the close button and a link.
- [ ] The theme toggle works and remembers the choice; the system setting is the default.
- [ ] Each sentence word opens its panel of tags; tags show no numbers, and values with no work for the other word's current value are grey; arrow keys, Home, End, Enter, Space, Escape and Tab work; focus returns to the word; a click outside closes the list.
- [ ] Choosing from either pill opens the work page with both words set; the count, tiles, Load more, index, "Show everything" and the empty state all follow; `?make=`, `?for=` and `?view=index` preselect.
- [ ] Each home cue sentence opens the same panel with only the kinds that have work; choosing swaps the row beneath it, its number and "project" or "projects".
- [ ] The tile rhythm still looks deliberate after filtering down to one, two and five projects.
- [ ] Every project in the grid has a `cases` entry; the project page shows its own name, line, tags, facts with brief and idea, hero, quote, close-ups and the next project.
- [ ] People chips and journal radios update the list, the count and the empty message; studio cards show the local time.
- [ ] Every form shows an error under each invalid field without moving the submit button, a sending state and a success panel, also inside `<iframe sandbox="allow-scripts">` and when submitted with Enter.
- [ ] Document titles change per view, including project and post names.

## Responsiveness

- [ ] Checked at 1440, 1024, 768, 390 and 360 px.
- [ ] No horizontal scrolling at any width (check `document.documentElement.scrollWidth <= innerWidth` in a normal, non-emulated 390px window too; long email addresses in the footer are the usual culprit).
- [ ] On phones the hero is taller than wide, the sentence panel spans the width at the bottom and stays on screen, "About the project" docks at the bottom of a project page, the menu closes with a plain ×, band cards and the retrospective strip scroll sideways, and the footer rows stack.
- [ ] Touch targets are at least 44px, tags included.

## Accessibility

- [ ] Landmarks: header, nav, main, footer; one `h1` per view (a visually hidden one in the home hero).
- [ ] Text contrast meets WCAG 2.2 AA in both themes, including grey captions, labels on the band and placeholder text.
- [ ] Focus rings are visible on white, charcoal, the band and over pictures.
- [ ] Sentence words use `aria-haspopup="listbox"`, `aria-expanded` and `aria-controls`; options use `role="option"` and `aria-selected`; chips and the segmented control use `aria-pressed`; counts are `aria-live`.

## Performance and sandbox

- [ ] The single-file page makes no network requests and runs inside `<iframe sandbox="allow-scripts">`.
- [ ] Two open fonts with Latin subsets (the sans, and the serif for the wordmark only); pictures compressed (WebP, AVIF or small SVG, under 300 KB each).
- [ ] No `alert`, `confirm`, `prompt`, `window.open` or top navigation.

## Real brief

- [ ] Every sample name and string from the Replace checklist is gone, including clients, partners, cities, addresses and the vocabulary of the sentence.
- [ ] Every client, project, year, number and quote is the user's own; anything you drafted is listed in your reply for the user to confirm.
- [ ] Nothing claims awards, rankings, press, client lists or testimonials the user did not supply. Showing a client's work needs the client's permission: remind the user.
- [ ] If the user needs enquiries that arrive, projects they can edit without code, a newsletter or image hosting, you have read `references/kanorio.md`.
