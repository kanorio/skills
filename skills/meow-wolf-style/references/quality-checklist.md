# Pre-delivery checklist

Walk this list after `node scripts/validate.mjs` prints `ok` and you have looked at the site in a browser.

## Look and feel

- [ ] The header is black in both themes, with the brand, uppercase links, the theme toggle and a full-height magenta "Tickets" block flush right.
- [ ] Home opens on a photograph of a glowing room with a 900-weight headline, a magenta pill and a white pill, and the next band's wave rises over its bottom edge.
- [ ] Every band after the first starts with a liquid edge of its own color; neighboring bands never share a color; the footer starts with one too.
- [ ] Each place has its own `--tone`, used on its card, its sub-navigation strip and its page.
- [ ] Dark bands alternate with white paper sections (journal, article text, shop, enquiry and contact forms, legal, calls to make art; the ticket booking form stays on a dark band); the paper stays white in both themes.
- [ ] Ticket and pass cards are white with a photo, a colored label strip, centered text, "Starting at" over a big price and a small magenta pill, under a magenta and white segmented switch.
- [ ] Every secondary button is a white pill with magenta text and border; the menu opens full screen in black with big capitals and magenta chevrons; the footer is pure black with the places list and the newsletter card.
- [ ] List pages and about open on a photo page head; world, about and journal have the indigo sub-navigation; the notice bar and the world anchor strip are teal.
- [ ] Buttons and chips are pills; magenta is for actions, the tickets block and active chips.
- [ ] Headlines are Poppins 700 in title case with normal letter-spacing (section H2 about 2.75rem, page H1 about 3rem, nothing larger than 3.75rem); body is 400 and pure white on dark bands.
- [ ] The header, notice, heroes, portal bands, world cards and footer keep their colors in the light theme.
- [ ] No emoji, flat illustrations, mascots, glass blur or neon text-shadow on body copy.
- [ ] Copy is curious and practical; no hype words, exclamation marks, em dashes or lorem ipsum.

## Photographs

- [ ] Every photograph is light in the dark, in one language: glowing interiors, saturated color, small silhouettes.
- [ ] Headlines on photos sit over a scrim or the glass panel and pass contrast.
- [ ] Every image has `alt`, `width` and `height`; none uses `loading="lazy"` in the single file.
- [ ] Remaining placeholders are listed in your reply.

## Motion

- [ ] The waves drift slowly and the hero breathes; sections rise once.
- [ ] The photo mosaic shows only with JavaScript and its downward wave matches the bottom color of the band above.
- [ ] With reduced motion everything appears complete and still.
- [ ] Content is visible with JavaScript turned off (home in full, every view stacked), and a script error removes the `js` class instead of blanking the page.

## Completeness and interactions

- [ ] Every nav, footer, card and button link reaches a view, a section or a real page; the 404 view catches the rest.
- [ ] The menu sheet opens, closes with Escape, the close button, the backdrop and a link.
- [ ] The theme toggle works and remembers the choice; dark is the default whatever the system says.
- [ ] The notice bar closes and stays closed.
- [ ] World chips and the search narrow the cards, update the count and show an empty state with a reset.
- [ ] Every world page shows its own name, city, photo, tone, facts, events and three other worlds; a world that is not open yet offers news instead of tickets.
- [ ] Event chips and the world select filter the rows and show an empty state.
- [ ] Journal topic links in the sub-navigation and shop category chips filter the cards; the ticket switch changes panels (also with arrow keys) and `?at=passes` opens the passes.
- [ ] Ticket steppers change the count and the total; a booking with no tickets, no day, no hour or no consent shows errors.
- [ ] Every form shows an error under each invalid field without moving the submit button, a sending state and a success card, also inside `<iframe sandbox="allow-scripts">`.
- [ ] `?world=`, `?kind=`, `?cat=`, `?topic=`, `?filter=` and `?at=` preselect and scroll as documented in `pages.md`.
- [ ] Document titles change per view.

## Responsiveness

- [ ] Checked at 1440, 1024, 768, 390 and 360 px; the header never wraps at 1440, 1024 or 768.
- [ ] No horizontal scrolling at any width (check `document.documentElement.scrollWidth <= innerWidth` at 390 without phone emulation); also after scrolling the whole page; the sub-navigation and anchor strips scroll inside themselves.
- [ ] Split sections stack with the splash photo first; the featured story card overlaps the bottom of its photo on phones.
- [ ] Touch targets are at least 44px.

## Accessibility

- [ ] Landmarks: header, nav, main, footer; one `h1` per view; a skip link.
- [ ] Text contrast meets WCAG 2.2 AA in both themes, including white on magenta, white on each world tone and the kicker color on each band.
- [ ] Focus rings are visible on every interactive element: cyan on dark, plum on light, magenta on the white newsletter card.
- [ ] Chips use `aria-pressed`; counts use `aria-live`; the menu is a `<dialog>`; stepper buttons say what they change.

## Performance and sandbox

- [ ] The single-file page makes no network requests and runs inside `<iframe sandbox="allow-scripts">`.
- [ ] One font family with a Latin subset; photographs under 300 KB each.
- [ ] Storage goes through the `store` wrapper.
