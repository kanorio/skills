# Pre-delivery checklist

Walk this list after `node scripts/validate.mjs` prints `ok` and you have looked at the site in a browser.

## Look and feel

- [ ] The header, menu, newsletter and footer are charcoal in both themes; black and white sections take turns between them; the page theme is black by default and the white theme is complete after the toggle.
- [ ] Headings are extended uppercase and small (hero up to 40px, H1 36px, H2 28px); only a model's statement and the 404 go large; reading text is slightly wide and sentence case.
- [ ] Sections open with the index line (red number, red rule, tracked name); stories carry the red meta line.
- [ ] Buttons are square, 56px tall, at least 250px wide, with a 40% outline; solid red only for actions that commit.
- [ ] "Go somewhere" links are tracked capitals with a circled chevron; stacked lists and back links put the ring first.
- [ ] Numbers are heavy, large and centred with a tracked label; the specification also appears as a table.
- [ ] Photographs are the only decoration (the dealer map is the one drawn element): no illustrations, icons, patterns, gradients on surfaces, shadows or rounded corners.
- [ ] Copy is short and technical: three to seven words per headline, no superlatives, no exclamation marks.

## Pictures

- [ ] Every picture has one strong light and true colours, in the studio or outdoors.
- [ ] Paint pictures of one model are shot from the same angle, so a swatch changes only the colour.
- [ ] Words on pictures sit on a dark area with the scrim, and stay readable in both themes.
- [ ] Every `<img>` has `alt`, `width` and `height`.
- [ ] Placeholder pictures are listed in your reply.

## Motion

- [ ] The hero lights up once; reveals rise once; the news feature moves only when asked; nothing loops.
- [ ] With reduced motion, everything appears complete, bright and still.
- [ ] Content is visible with JavaScript turned off: every view, every model row, event, showroom and story.

## Completeness and interactions

- [ ] Every nav, card, tile, footer and circled link reaches a view, a section or a real page; the 404 view catches the rest.
- [ ] Header links stay on one line at 1440, 1024 and 768 px; when they do not fit, the menu button appears.
- [ ] The menu dialog opens from the header and every section bar, keeps focus inside, and closes with Escape, the close button and a link; below 900px only the sections show.
- [ ] Page heroes fill the first screen with only a kicker, a title and the chevron; the first section starts below the fold.
- [ ] The model bar sticks under the header on desktop and sits at the bottom on phones; neither it nor the range group bar covers the footer's last line.
- [ ] The highlights' dots, the share ring, the calmer-motion toggle and the language menu all work.
- [ ] The theme toggle works and remembers the choice; black is the default.
- [ ] `#/model?m=<key>` fills the name, kind, engine, gearbox, body, headline, intro, paints and the test-drive links for every model.
- [ ] Swatches change the picture, its alt text and the paint name, with clicks and arrow keys.
- [ ] Filters update the list, the count and the empty message (and the map pins for regions); `?body=`, `?type=`, `?region=` and `?cat=` preselect.
- [ ] `?model=`, `?showroom=` and `?topic=` preselect the form; the day cannot be today or earlier.
- [ ] Every form shows an error under each invalid field without moving the submit button, a sending state and a success panel, also inside `<iframe sandbox="allow-scripts">` and when submitted with Enter.
- [ ] Document titles change per view and per model.

## Responsiveness

- [ ] Checked at 1440, 1024, 768, 390 and 360 px.
- [ ] No horizontal scrolling at any width (check `document.documentElement.scrollWidth <= innerWidth` in a normal, non-emulated 390px window too); the results table scrolls inside its wrapper.
- [ ] The model name fits the hero at 360px, and the heavy numbers fit two across without overflowing.
- [ ] Touch targets are at least 44px, circled links included.

## Accessibility

- [ ] Landmarks: header, nav, main, footer; one `h1` per view.
- [ ] Text contrast meets WCAG 2.2 AA in both themes; red text uses `--accent-ink`, never `--accent`, on black.
- [ ] Focus rings are visible on black, charcoal, white and on photographs.
- [ ] Chips use `aria-pressed`; swatches use `role="radio"` and `aria-checked` inside a `radiogroup`; the results table has a caption.

## Performance and sandbox

- [ ] The single-file page makes no network requests and runs inside `<iframe sandbox="allow-scripts">`.
- [ ] One variable font file with the Latin subset; photographs compressed (WebP or AVIF, under 300 KB each).
- [ ] No `alert`, `confirm`, `prompt`, `window.open` or top navigation.

## Real brief

- [ ] Every sample name and string from the Replace checklist is gone, including model names, showrooms, circuits and teams.
- [ ] Performance figures, prices, dates and results the user did not give stay as visible placeholders (zeros, "Placeholder:"), and are listed in your reply.
- [ ] Nothing claims records, awards, wins, certifications or press the user did not supply.
- [ ] If the user needs requests that arrive, models or events they can edit, payments, member accounts or a newsletter, you have read `references/kanorio.md`.
