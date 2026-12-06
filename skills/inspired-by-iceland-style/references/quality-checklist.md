# Pre-delivery checklist

Walk this list after `node scripts/validate.mjs` prints `ok` and you have looked at the site in a browser at 1440, 1024, 768 and 390 px, in light and dark.

## Look and feel

- [ ] The page is pale cool grey with thin vertical column lines and triple horizontal rules visible in every light section.
- [ ] Each part of the site has one tone pair; its hero, its footer and its menu share the field, and headings on the page use the second colour.
- [ ] Hub headlines are giant, bold, in the pop colour and run over the photo below; the overlap never hides a face or the subject.
- [ ] Label columns are narrow and right-aligned on wide screens and sit above the content on phones.
- [ ] Story rails sit between two huge headings, and the cards half cover the second one.
- [ ] Stat rows pair thick line icons with huge numbers and small superscript units.
- [ ] Feature cards are flat red, dark or photo cards with one long thin arrow; corners are 4px, the sector card and map 12px; no pills, no gradients on buttons.
- [ ] Every footer is the giant two-line wordmark on the tone field with two link columns, one fact and the operator line.
- [ ] Sentence case everywhere; no uppercase labels, no letter-spaced captions, no emoji, no flags or seals.

## Images

- [ ] Every picture has calm space where the headline lands and its subject in the lower two thirds.
- [ ] Every `<img>` has `alt`, `width` and `height`; card photos next to a title use `alt=""`.
- [ ] Drawn sample pictures that remain are listed as placeholders in the reply.
- [ ] No stock photos of real landmarks presented as the client's place, no other organisation's campaign pictures.

## Motion

- [ ] Giant headlines rise in once when a view opens; nothing loops except the journal line.
- [ ] Hover effects are small: photos scale a few percent, arrows move a few pixels.
- [ ] With reduced motion, nothing animates, the journal line stands still and scrolling is instant.

## Completeness and interaction

- [ ] Every link in the header, the menu, the footer, cards, rows and bands reaches a view, a section ID or a real page; no `href="#"`.
- [ ] The current hub is underlined in the header on its child views too (`SECTION_OF`).
- [ ] Rails scroll with buttons, swipe and keys and stop cleanly at both ends.
- [ ] Seasons, map pins, sector tabs (with arrow keys) and testimonial dots all change their content.
- [ ] The directory and story filters reach their empty states and come back.
- [ ] The timeline steps with its arrows and scrolls with the wheel and keys.
- [ ] Sticky indexes on the opportunities and event pages mark the current section.
- [ ] Every form shows inline errors in reserved space, a sending state, then a success box that takes focus and can be reset.
- [ ] Deep links such as `#/story?id=...`, `#/event?id=...&section=faq` and `#/opportunities?section=...` open the right view and scroll to the section; unknown routes show the 404 view.
- [ ] The document title changes with each view.

## Responsive

- [ ] The header never wraps; below 760px it shows the wordmark, the toggle and the menu button.
- [ ] Nothing scrolls sideways at 390px except rails and the timeline.
- [ ] The home hero stacks: photo, headline, then the column links with their notes visible.
- [ ] Giant headlines stay inside the screen at 390px; long words break between lines, not mid-word.
- [ ] Touch targets are at least 44px.

## Accessibility

- [ ] One `h1` per view; headings follow in order.
- [ ] The pop colour on its field and the second colour on the page pass contrast at their sizes in both themes; small text on fields uses `--on`.
- [ ] Focus is visible on every control, including on tone fields.
- [ ] The menu is a `<dialog>` with a labelled close button; the sector tabs use `role="tablist"` with arrow keys; filters use `aria-pressed`.
- [ ] The vertical hero line is decorative (`aria-hidden`); the same words exist as a link.

## Performance

- [ ] One font file; images under about 200 KB each; the single file stays near the template's size plus the photos.
- [ ] Each picture path is written once (every other use is `data-pic` only), so the single file embeds each photo once.
- [ ] No remote requests; the page works from disk and inside `<iframe sandbox="allow-scripts">`.

## Real brief

- [ ] Every number, rate, ranking, incentive, date, venue and price is real or listed as a placeholder in the reply.
- [ ] Every name in the replace checklist is gone.
- [ ] People, quotes and partners are real and agreed, or clearly marked as samples.
