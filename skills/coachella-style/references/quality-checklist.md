# Pre-delivery checklist

Walk this list after `node scripts/validate.mjs` prints `ok` and you have looked at the site in a browser.

## Look and feel

- [ ] The home page opens on the poster, and the poster is the loudest thing on the screen.
- [ ] Every inner page opens with a gradient panel: cream h1, the eight-color rule, a lead, jump-to links where the page has sections, the grass edge and the corner flower. The stem rule appears only on home and 404.
- [ ] Each two-column section has one illustration beside its title; illustrations never sit inside running text.
- [ ] h1 and h2 are serif Title Case without a period; every smaller title, label, menu item and button is wide uppercase Archivo; body copy is the blue-teal ink.
- [ ] Buttons are square: espresso (cream in dark), a 2px green outline, or the grey sold-out state; nothing marigold or teal is a button.
- [ ] The page, the bands and the cards are flat color; texture appears only inside the illustrations.
- [ ] No emoji or neon; gradients only in the poster, the page panels and the artist tiles.
- [ ] Copy is plain and specific, free of hype words, exclamation marks, em dashes and lorem ipsum.

## Poster, cut-outs and images

- [ ] The poster is HTML text: one ribbon and one headliner per day on one line, rows getting smaller and running edge to edge, no name split across lines.
- [ ] At 390px wide the smallest poster row is still readable, and the full lineup is also listed as text on the lineup page.
- [ ] Every illustration is an object made of plants with shading and texture, no outline, paper edge or shadow; decorative ones are `aria-hidden`.
- [ ] The panel frames, the landscape cards and the footer fade look right in both themes.
- [ ] Every raster image has `alt`, `width` and `height`.

## Motion

- [ ] The stem and the panel rules grow once, blooms open once, cut-outs settle once, reveals rise once.
- [ ] Only the stars loop, and they stop with reduced motion.
- [ ] With reduced motion, everything appears complete and still.
- [ ] Content is visible with JavaScript turned off.

## Completeness and interactions

- [ ] Every nav, footer, card and arrow link reaches a view, a section or a real page; the 404 view catches the rest.
- [ ] Search opens from the header and the mobile menu, lists pages and artists, and Enter goes to the first result; dropdowns open on hover and keyboard focus; the full-screen mobile menu opens, its groups expand, and it closes with Escape, the close button and a link.
- [ ] The theme toggle works and remembers the choice; the system setting is the default.
- [ ] Day tabs work with clicks and arrow keys; stage chips filter; stars, the counter, "Only my plan" and Clear all work and survive a reload.
- [ ] Artist search, letters, A–Z and By day work together and show the empty message; Artists and Schedule tabs work with arrow keys; `?pass=` outlines the right pass card and preselects the form; Expand all sections opens and closes every row in its section.
- [ ] Every form shows an error under each invalid field, a sending state and a success panel, also inside `<iframe sandbox="allow-scripts">`.
- [ ] Document titles change per view.

## Responsiveness

- [ ] Checked at 1440, 1024, 768, 390 and 360 px.
- [ ] No horizontal scrolling at any width; the map and tables scroll inside their own frame.
- [ ] The hero stacks with the poster below the copy; panels drop their frame and fold the jump list into a button; cards stack to one column; day tabs fit on one line; the header never wraps.
- [ ] Touch targets are at least 44px.

## Accessibility

- [ ] Landmarks: header, nav, main, footer; one `h1` per view.
- [ ] Text contrast meets WCAG 2.2 AA in both themes, including names on the poster's lightest part and muted text on sand.
- [ ] Focus rings are visible on every interactive element, also on the night band and the footer.
- [ ] Tabs use `role="tablist"`, `aria-selected` and `aria-controls`; toggles use `aria-pressed`; the map has a title, a description and a text legend.

## Performance and sandbox

- [ ] The single-file page makes no network requests and runs inside `<iframe sandbox="allow-scripts">`.
- [ ] Two font families with Latin subsets; the file stays under 2 MB.
- [ ] No `alert`, `confirm`, `prompt`, `window.open` or top navigation.

## Real brief

- [ ] Every sample name and string from the Replace checklist is gone, including every performer on the poster and in the set times.
- [ ] Every fact you drafted (names, dates, prices, times, distances, policies) is listed in your reply for the user to confirm.
- [ ] Nothing claims sell-outs, attendance, awards, sponsors or press the user did not supply.
- [ ] If the user needs forms that deliver, editable content, ticket sales or a newsletter, you have read `references/kanorio.md`.
