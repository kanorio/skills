# Pre-delivery checklist

Walk this list after `node scripts/validate.mjs` prints `ok` and you have looked at the site in a browser.

## Look and feel

- [ ] The home page opens on a full coral-red screen with twenty small pictures of the work spread to its corners and the wordmark in large white serif across the middle; the header above it is red too.
- [ ] A serif statement on red follows, then the red fades to white before the mosaic; no other section sits between them.
- [ ] Red appears in large flat fields (reel, careers top, red bands) and in small type (chosen items, action words, the header wordmark in coral), and nowhere in between: no red borders, icons or filled buttons.
- [ ] Every chosen item (current menu link, pressed filter, chosen capability, open accordion row) is red italic serif; nothing else marks selection.
- [ ] Every section label is 24px sans, flush left, with a one-pixel rule in the text colour beneath it. Every divider is that same black rule.
- [ ] No radius and no shadows anywhere; panels have a one-pixel rule and sit over a pale veil.
- [ ] Idea cards use the four story colours by kind, white type, kind and date at the top, serif title at the bottom.
- [ ] The careers page opens with the outlined word on red and has the second outlined word before the roles.
- [ ] Copy is short and confident: beliefs in statements, outcomes in plain numbers, two- or three-word labels. No hype words or exclamation marks.

## Pictures

- [ ] Mosaic tiles keep their own proportions; `--a` matches each picture, and justified rows hold three to five pictures with no gaps.
- [ ] The reel pictures read at 100px wide: one subject, strong colour.
- [ ] Every `<img>` has `alt`, `width` and `height`; mosaic `alt` describes the picture.
- [ ] No picture, logo, campaign or portrait from a real agency or client unless the user supplied it with permission.

## Motion

- [ ] At 1440 and 1024, scrolling the home page and every office page docks the reel wordmark exactly onto the header wordmark with no jump, and the header turns from red to transparent to white.
- [ ] The reel pictures drift out of step; nothing else moves on its own.
- [ ] With reduced motion, nothing animates, the wordmark stays in the reel and the header shows its own wordmark.

## Completeness and interactions

- [ ] Every link reaches a view, a section ID or a real page; no `href="#"`.
- [ ] Work search filters as you type and offers Clear search; `?cap=` filters work and shows the note.
- [ ] Info opens and closes the case details; the capability and office links inside it work.
- [ ] Accordion rows open and close independently, with the plus turning into a cross; the capability chooser links to each capability.
- [ ] Portraits show the red overlay on hover and focus; a click opens the charcoal panel in the same row beside the person (below on narrow grids), and its close button or Escape closes it.
- [ ] The idea filters work, the archive button shows the rest, and an article opens over the list; Escape and the close button return to the list.
- [ ] The four role filters combine, the empty state offers a reset, and Show more roles shows the rest.
- [ ] The region chooser shows that region's offices; each office opens its own page with its work.
- [ ] The enquiry, newsletter and application forms show errors under the fields, never move the send word, and show a success panel that echoes the name.
- [ ] The theme toggle switches every view, the red bands included, and remembers the choice.

## Responsiveness

- [ ] Checked at 1440, 1024, 768, 390 and 360 px.
- [ ] No horizontal scrolling at any width (check `document.documentElement.scrollWidth <= innerWidth` in a normal, non-emulated 390px window too).
- [ ] The header never wraps; below 900px the links move into the Menu sheet.
- [ ] On phones the home page starts at the mosaic in one column, panels become plain pages, role rows stack, and grids drop to one or two columns.
- [ ] Touch targets are at least 44px, the filter words and the region chooser included.

## Accessibility

- [ ] Landmarks: header, nav, main, footer; one `h1` per view (visually hidden on home, work, about and contact).
- [ ] Text contrast meets WCAG 2.2 AA in both themes: dark text on red at small sizes, white on red only at 24px and above, `--red-ink` on white and on dark, the story colours under white type.
- [ ] Focus rings are visible on white, red, charcoal and over pictures.
- [ ] Accordions, Info and portraits use `aria-expanded` and `aria-controls`; filters use `aria-pressed`; the region chooser uses `aria-pressed`; layers make the view beneath `inert`.

## Performance and sandbox

- [ ] The single-file page makes no network requests and runs inside `<iframe sandbox="allow-scripts">`.
- [ ] Two open families with Latin subsets (Newsreader upright and italic, Archivo); pictures compressed (WebP or AVIF, under 300 KB each), each embedded once in a single-file build.
- [ ] Large slots (the case picture, the about and careers rows) only use pictures at least 1600px wide that stay sharp at full size; anything softer is in `THUMB_ONLY`.
- [ ] No `alert`, `confirm`, `prompt`, `window.open` or top navigation.

## Real brief

- [ ] Every sample name and string from the Replace checklist is gone, including clients, people, offices, addresses and campaign titles.
- [ ] Every client, campaign, result, year, number and quote is the user's own; anything you drafted is listed in your reply for the user to confirm.
- [ ] Nothing claims awards, rankings, press, client lists or testimonials the user did not supply. Showing a client's work needs the client's permission: remind the user.
- [ ] If the user needs enquiries that arrive, applications that reach a recruiter, a newsletter, work they can edit without code or image hosting, you have read `references/kanorio.md`.
