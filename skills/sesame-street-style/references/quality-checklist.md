# Pre-delivery checklist

Walk this list after `node scripts/validate.mjs` prints `ok` and you have looked at the site in a browser.

## Look and feel

- [ ] The header is white with a soft shadow, one saturated pill per kids' section (solid white icon and label; section icons are never outlines), and the uppercase links (shortcut │ GROWN-UPS ≡) with the theme toggle; the current pill has its downward tail.
- [ ] Each kids' section has its own colour, and that colour is its pill, its saturated canvas, its deeper band, its badges and its player strip. No two sections share a colour.
- [ ] Canvases are full-bleed with faint, still, sparse confetti; the home page is yellow; no body text sits straight on a canvas.
- [ ] Every kids' tile is a 4px white frame with 4px corners, a small grey one-line name and a 44px round badge on the picture's bottom-right corner; new items have the blue "New!" flag; the first tile of each list is the big one.
- [ ] Titles are Figtree 300, names are small Andika 700, and bold is kept for pills and buttons; uppercase appears only in the header links and footer heads.
- [ ] Games and stories open in the player, which covers the site header: section strip with a light white title, heart and round ✕ that returns to the previous page, the framed stage centred with big white chevrons either side.
- [ ] In dark mode every canvas keeps its own saturated hue (home a dark mustard), so each section is still its colour.
- [ ] Grown-ups pages are grey with white panels, light green titles, green pills and green outline pills; GROWN-UPS ≡ opens the drawer; the footer is green under the white "made at" strip.
- [ ] Labels on fills are white; readable text sits in white frames or panels.
- [ ] No gradients, glass, blur, emoji, icon fonts or stock photos of children.

## Characters and images

- [ ] One cast, built from simple shapes with the shared face and legs, in the fixed palette.
- [ ] No existing character, puppet, mascot or lookalike; the user's own characters only with permission.
- [ ] Every scene leaves the middle for the friends; props have no text.
- [ ] Children's photos only on grown-ups pages, only with the owner's confirmation of consent.
- [ ] Every image has `alt` (empty for decoration), `width` and `height`.

## Motion

- [ ] Tiles lift and tilt, badges turn, pills and buttons lift, the drawer slides in; nothing loops or plays on its own, and the shelves move only when asked.
- [ ] With reduced motion everything appears complete and still.
- [ ] Content is visible with JavaScript turned off, including the first tiles of every list and the first story.

## Completeness and interactions

- [ ] Every pill, tile, portrait, drawer row, shelf card and footer link reaches a view, a section or a real page; the 404 view catches the rest.
- [ ] The drawer opens from GROWN-UPS ≡, keeps focus inside, closes with Esc, the shade or ✕, and its search pill opens the search view.
- [ ] The theme toggle works and remembers the choice; the system setting is the default.
- [ ] The portrait bands (games and stories) and the day select filter, update the count, move the big tile to the first match and show an empty state.
- [ ] The heart in the player saves to Favourites (kept through the `store` wrapper); the empty favourites page shows the ringed heart.
- [ ] Search matches titles and friends' names, counts each kind and shows an empty state.
- [ ] Tapping a friend in the street picks their card; `?at=` does the same.
- [ ] The game plays to the end (wrong answers shake and say "Not that one", right ones pop and fill a star) and Play again resets it.
- [ ] The colour-in fills each part with the chosen colour and Start over clears it.
- [ ] The story reader turns pages with the side arrows, a tap and the arrow keys; dots and the page label follow. The play arrows step to the previous and next activity.
- [ ] Book buttons preselect the class and day; the booking and contact forms show errors under each field without moving the submit button, a sending state and a success panel, also inside `<iframe sandbox="allow-scripts">`.
- [ ] Document titles change per view, including the name of the game or story.

## Responsiveness

- [ ] Checked at 1440, 1024, 768, 390 and 360 px; the header never wraps at 1440, 1024 and 768.
- [ ] Below 1320px the pills are round icons; below 640px they form their own evenly spaced row, and the brand, GROWN-UPS ≡ and the toggle fit on the first row.
- [ ] No horizontal scrolling at any width (`document.documentElement.scrollWidth <= innerWidth` in a normal 390px window); the band and the friends street scroll inside themselves.
- [ ] Touch targets are at least 44px; answer buttons, arrows and age buttons are bigger.

## Accessibility

- [ ] Landmarks: header, nav (pills, drawer list, footer columns), main, footer; one `h1` per view (visually hidden on kids' canvases).
- [ ] Contrast meets WCAG 2.2 AA in both themes: white on every fill, ink on every canvas, inputs and radios outlined at 3:1.
- [ ] Focus rings are visible on every interactive element, on every canvas, in both themes.
- [ ] Filters use `aria-pressed`; the count, the game prompt and the story pages are live regions; badges carry a hidden type; swatches and age buttons are labelled radios.

## Children's safety and the kids' pages

- [ ] No ads, outside links, pop-ups, purchase buttons, streaks or timers on the kids' pages.
- [ ] Children are never asked for personal details; forms are for grown-ups and say so.
- [ ] Safety, group size, staff ratio and data claims come from the owner, word for word, or are removed.

## Performance and sandbox

- [ ] The single-file page makes no network requests and runs inside `<iframe sandbox="allow-scripts">`.
- [ ] Two font families with Latin subsets; SVG drawings only; the file stays under 2 MB.
- [ ] No `alert`, `confirm`, `prompt`, `window.open` or top navigation.

## Real brief

- [ ] Every sample name and string from the Replace checklist is gone, including the friends, the teachers, the address and the email.
- [ ] Activities, stories and their texts are about the real subject; ages and times are real.
- [ ] Every fact you drafted (prices, ages, times, rooms, policies) is listed in your reply for the user to confirm.
- [ ] Nothing claims awards, accreditations, safety certifications, learning outcomes or numbers the user did not supply.
- [ ] If the user needs forms that deliver, editable content, payments, member login, courses or a newsletter, you have read `references/kanorio.md`.
