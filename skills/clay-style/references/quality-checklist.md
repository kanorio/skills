# Pre-delivery checklist

Walk this list after `node scripts/validate.mjs` prints `ok`. Look at the page; do not tick items from memory.

## Look and feel

- [ ] The home page opens on one wide clay scene with a white `.d1` headline at the lower left, a short paragraph and a white and a lime button at the right, and the logo card overlapping the scene's lower edge.
- [ ] Inner pages open on a color band (spruce, cobalt, a story's card color), the dunes scene on customers, or plain white; never a second clay scene.
- [ ] Every feature panel has a pill label, a two-tone headline whose second clause takes the panel's deep tone, a short paragraph, a proof line at the bottom and a toned button.
- [ ] Pastel panels and saturated cards are both present and never nested inside each other.
- [ ] Lime appears on at most one button per screen and on the highlighted table row; never as text on white.
- [ ] Headlines are tight and balanced; nothing is set in all caps except mono labels, eyebrows and pill labels.
- [ ] Every page ends with the two-line call to action, the clay skyline and the rounded footer card floating over it: kites and the top of the cloud bank show above the card, and the scene shows on both sides of it at every width.
- [ ] Product screens are drawn in HTML (tables, logs, toggles, bars) and their rows tell the same story as the copy beside them.
- [ ] Dark mode is complete: panels become deep tints, inks become light tints, saturated cards keep their colors, and the skyline and renders stay warm.

## Pictures

- [ ] Every picture is a matte clay render: wide scenes only in the hero, the customers band and the skyline; square studio objects everywhere else.
- [ ] No photos, people, readable text, logos or flat illustrations in any picture.
- [ ] No picture appears twice in one view; the large slots (feature panels, story head, article figure) hold the strongest renders.
- [ ] Every key in `IMAGES` and every CSS `url()` points to a file that exists; placeholders are neutral blocks with a caption and are listed in your reply.
- [ ] The inlined page is under about 0.6 MB.

## Motion

- [ ] Views rise into place on change; the hero drift is slow enough to feel like light, not movement.
- [ ] Cards lift 3px on hover and button arrows nudge; nothing else moves on hover.
- [ ] With reduced motion on, nothing animates and the hero scene stands still.

## Completeness and interactions

- [ ] Every card, tile, row, menu item, footer link and social button reaches a view, a section or a real page; unknown story and post slugs show the 404 view.
- [ ] Header items stay on one line at 1440, 1280 and 1121 px; at 1120 px and below the menu button appears and the sheet opens, closes with Escape, the close button and any link.
- [ ] Dropdown menus open on click, close on Escape, a click outside and any link; only one is open at a time.
- [ ] The theme toggle works and remembers the choice; the system setting is the default. The announcement bar stays closed once closed.
- [ ] Play tabs swap the table rows, the title and the log; suggestion chips fill the prompt box and the send button shows an answer.
- [ ] The rail arrows move one card; the platform tabs swap the list and the map.
- [ ] Integration search and categories filter the grid, update the count and show the empty message.
- [ ] The billing switch changes every price; each credit select changes its plan's price.
- [ ] Customer filters combine (use case and team), the empty message appears when nothing matches, and the grid or list switch works.
- [ ] Blog chips, playbook search and chips, the event tabs, "Save a seat" and the role filter all work.
- [ ] Every story tile has a `STORIES` entry and every post card a `POSTS` entry; the story view shows its own name, color, picture, numbers, quote, facts, three sections and four other stories.
- [ ] Every form shows an error under each invalid field without moving the submit button, and a success panel; also inside `<iframe sandbox="allow-scripts">` and when submitted with Enter. Sign up and log in switch fields correctly, also from `#/signup?m=login`.
- [ ] Document titles change per view, including story and post names.

## Responsiveness

- [ ] Checked at 1440, 1024, 768, 390 and 360 px.
- [ ] No horizontal scrolling at any width (check `document.documentElement.scrollWidth <= innerWidth` in a normal, non-emulated 390px window too); wide tables scroll inside their window.
- [ ] On phones the header keeps the gray demo button beside the menu button without wrapping, the hero headline stays readable over the scene, the logo card is two columns, panels stack with the render under the copy, and plans, tiles and cards stack to one column.
- [ ] Touch targets are at least 44px, chips, tabs and round buttons included.

## Accessibility

- [ ] Landmarks: header, nav, main, footer; one `h1` per view.
- [ ] Text contrast meets WCAG 2.2 AA in both themes, on every pastel tone, on every saturated card and over the hero scene.
- [ ] Focus rings are visible on white, on near-black, on color bands and on saturated cards.
- [ ] Menus use `aria-expanded` and `aria-controls`; chips and switches use `aria-pressed` or `aria-selected`; counts and the prompt answer are announced.
- [ ] Every render has alt text that describes the object, or `alt=""` when it is decorative beside a headline that says the same.

## Performance and sandbox

- [ ] The single-file page makes no network requests and runs inside `<iframe sandbox="allow-scripts">`.
- [ ] Two font files (Hanken Grotesk variable, DM Mono 500), Latin subsets; renders in WebP.
- [ ] No `loading="lazy"`, no `background-attachment: fixed`.
- [ ] No `alert`, `confirm`, `prompt`, `window.open` or top navigation.

## Real brief

- [ ] Every sample name and string from the Replace checklist is gone, including product names, offices, people and the `.example` addresses.
- [ ] Every customer, quote, number, price, certification and logo is the user's own; anything you drafted is listed in your reply for the user to confirm.
- [ ] Nothing claims customers, audits, certifications, data-source counts or testimonials the user did not supply; without them, drop the quote, the stat or the seal instead of inventing them.
- [ ] If the user needs forms that deliver, content they can edit without code, payments, sign-ups, a newsletter or image hosting, you have read `references/kanorio.md`.
