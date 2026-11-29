# Pre-delivery checklist

Walk this list after `node scripts/validate.mjs` prints `ok` and you have looked at the site in a browser.

## Look and feel

- [ ] The page is black with white type by default; the white theme is complete and appears only after the toggle.
- [ ] Home and every list and content page open on one full-bleed photograph with the title in white at the bottom left (about 120px at 1440 wide), under a clear header with the wordmark.
- [ ] Project and article pages open on a picture band with the title, meta line and "Share" below it; projects on a tinted panel.
- [ ] Every section opens with the split: label (or the 36px opening title) on the left, statement or heading and grey lede on the right.
- [ ] At most one patina statement per page (none on articles and projects); nothing else is coloured at rest.
- [ ] Lists are hairline grids edge to edge, with square pictures, titles with arrows, grey descriptions and outline tag pills.
- [ ] Filters are outlined dropdown boxes with "Clear all", a count and "Show more"; no pill chips.
- [ ] Every film thumbnail has the frosted watch disc; Video bands carry a "Video" tag and a pause button.
- [ ] Buttons are 4px rectangles in small capitals with an arrow, solid or outlined, with the colour sweep on hover.
- [ ] One typeface, regular weight, slightly tight tracking everywhere; no bold, no positive letter-spacing.
- [ ] Crumbs sit above the rounded photo footer on every page except home.
- [ ] Copy is calm and spatial: present tense, physical verbs, no superlatives or exclamation marks.

## Pictures

- [ ] All pictures share one light and palette: dusk or blue hour outside, soft daylight inside, one lamp for models and objects.
- [ ] Words on pictures sit on a dark area with the scrim and stay readable in both themes.
- [ ] The big and wide cards still read well at their crops; the hero crop works on a phone.
- [ ] Every `<img>` has `alt`, `width` and `height`; decorative ones (expertise cells, band backgrounds) have `alt=""`.
- [ ] Placeholder pictures and silhouettes are listed in your reply and are not presented as real buildings or people.

## Motion

- [ ] The title rises once; the hero drift and Video bands can be paused; the player stops at the end of its last chapter.
- [ ] Video bands stop when they leave the screen or the view changes.
- [ ] With reduced motion, everything appears complete and still, and the player changes still only from the chapter lines.
- [ ] Content is visible with JavaScript turned off: every view, every project, person, story, role and the key facts.

## Completeness and interactions

- [ ] Every nav, card, cell, slide, footer and button link reaches a view, a section or a real page; the 404 view catches the rest. Every view opens correctly from a deep link.
- [ ] Header links stay on one line at 1440, 1024 and 768 px; when they do not fit, the menu button appears. The header tucks away while scrolling down and returns when scrolling up.
- [ ] The menu, search and player dialogs open, keep focus inside, and close with Escape, the close button and a link; Enter in search opens the first result.
- [ ] The theme toggle works and remembers the choice; black is the default.
- [ ] The carousel and sliders move with arrows, dots, arrow keys and swipes; counters and dots follow.
- [ ] Every filter box (and the directory search) updates its list, count and empty message; "Clear all" and "Show more" work; `?type=`, `?stage=`, `?place=`, `?studio=`, `?role=`, `?cat=` and `?topic=` preselect.
- [ ] `#/project?p=<id>` fills the name, summary, meta line, tint, pictures, text, key facts and crumbs for every card; the factbar opens one panel at a time and closes with Escape or a click elsewhere.
- [ ] Every form shows an error under each invalid field without moving the submit button, a sending state and a success panel, also inside `<iframe sandbox="allow-scripts">` and when submitted with Enter; counters count.
- [ ] Document titles and crumbs change per view and per project.

## Responsiveness

- [ ] Checked at 1440, 1024, 768, 390 and 360 px.
- [ ] No horizontal scrolling at any width (check `document.documentElement.scrollWidth <= innerWidth` in a normal, non-emulated 390px window too); carousels scroll inside their tracks.
- [ ] Giant titles keep whole words at 360px; shorten the size, not the words.
- [ ] On phones: filter boxes go full width, people show three across, the factbar spans the width.
- [ ] Touch targets are at least 44px: icon buttons, chapter lines, dots, round arrows, factbar buttons.

## Accessibility

- [ ] Landmarks: header, nav, main, footer; one `h1` per view; the skip link reaches `#main`; the crumbs are a labelled `nav`.
- [ ] Text contrast meets WCAG 2.2 AA in both themes, including the patina statement, grey descriptions and text on the tinted panel.
- [ ] Focus rings are visible on black, white and photographs; fields show a thicker underline on focus.
- [ ] Factbar buttons report `aria-expanded`; pause buttons report their state; film captions are announced politely.

## Performance and sandbox

- [ ] The single-file page makes no network requests and runs inside `<iframe sandbox="allow-scripts">`.
- [ ] One variable font file with the Latin subset; photographs compressed (WebP or AVIF, under 300 KB each).
- [ ] No `alert`, `confirm`, `prompt`, `window.open` or top navigation.

## Real brief

- [ ] Every sample name and string from the Replace checklist is gone, including project names, places, studios and people.
- [ ] Areas, clients, years, stages, staff numbers and quotes the user did not give stay as visible placeholders and are listed in your reply.
- [ ] Nothing claims awards, rankings, certifications, press quotes or clients the user did not supply.
- [ ] If the user needs enquiries that arrive, projects or news they can edit, a newsletter, or image and video hosting, you have read `references/kanorio.md`.
