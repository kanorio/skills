# Pre-delivery checklist

Walk this list after `node scripts/validate.mjs` prints `ok` and you have looked at the site in a browser.

## Look and feel

- [ ] The page is white (black in dark), every grey is neutral, and the only colour in the interface is the petrol teal of kickers and outline buttons. No red outside field errors; pale tints only on the Learn cards.
- [ ] The black square wordmark sits at the top left of every page (paper white in dark), with the name inside it.
- [ ] The home page opens with one photograph in the page column (edge to edge on phones), with nothing on top of it; the kicker, light title with a hairline underline and name sit centred underneath.
- [ ] Card thumbnails keep their own proportions (one height in strips, the column's width in the archive); nothing is cropped to a uniform ratio.
- [ ] Stories read as essays: single credited pictures at their own proportions between paragraphs.
- [ ] Type is light: 300 for links, titles, card titles and buttons. Page titles 34px serif capitals at 0.05em; story titles 40px light sans; section titles 24px grey serif capitals between hairlines; quotes 34px serif, centred.
- [ ] Buttons are teal hairline outlines in small spaced capitals; solid black only for Add to cart, Checkout, Apply and the Learn pages.
- [ ] The black letter bar is fixed to the bottom of the window with a close button, never hides the footer, and is hidden for full-page screenshots.
- [ ] The photographer page follows the reference order: name row with arrows, two outline buttons, share icons, tabs, the reel, the quote, facts beside the biography, selected works.
- [ ] Fields are hairlines.
- [ ] Copy is factual and specific: who, where, when. No hype words or exclamation marks.

## Pictures

- [ ] Every photograph is the user's own or clearly marked as a placeholder, and every placeholder is listed in your reply.
- [ ] Every photograph has a credit: the name under a card, or `Place, year. © Name / Agency` under a large picture.
- [ ] The opening photograph's subject survives the wide desktop crop and the 4:5 phone crop (`--pos`).
- [ ] Portraits share one treatment (round, black and white, head and shoulders).
- [ ] Every `<img>` has `alt`, `width` and `height`; alt text describes what is in the picture.

## Motion

- [ ] The opening photograph develops once on load; sections arrive once; nothing loops or zooms.
- [ ] With reduced motion, everything appears complete and still.
- [ ] Content is visible with JavaScript turned off: the opening photograph, the story list, the index, the prints, the timetable and every form.

## Completeness and interactions

- [ ] Every card, title, name, strip, tab, letter and footer link reaches a view, a section or a real page; unknown ids show the 404 view.
- [ ] Header links stay on one line at 1440, 1024 and 768 px; when they do not fit, the menu button appears.
- [ ] The menu sheet and the picture viewer open, close with Escape and the close button, and the viewer moves with the arrow keys.
- [ ] The theme toggle works and remembers the choice; the system setting is the default.
- [ ] Strips scroll with the chevrons, which disable at the ends.
- [ ] The archive's selects and load more, the photographers' status select, the print tabs, photographer select and sort, and the workshop tabs update the list, the count and the empty message; query parameters preselect them.
- [ ] Each photographer page shows the right portrait, bio, pictures and stories; each print page the right picture, sizes and prices; each workshop the right facts and days.
- [ ] Add to cart updates the header count; the cart changes quantities, removes lines, totals and remembers its contents.
- [ ] Every form (application, licensing, the letter bar) shows an error under each invalid field without moving the submit button, a short sending state and a success message that repeats what was sent, also inside `<iframe sandbox="allow-scripts">` and when submitted with Enter.
- [ ] Document titles change per view, including story, photographer, print and workshop names.

## Responsiveness

- [ ] Checked at 1440, 1024, 768, 390 and 360 px.
- [ ] No horizontal scrolling at any width (check `document.documentElement.scrollWidth <= innerWidth` in a normal, non-emulated 390px window too).
- [ ] On phones the header is the menu button and the name in bold, the opening photograph runs edge to edge at 3:2, strips show one card and a quarter, the letter bar shows only its title and close button until tapped, and the footer becomes two columns.
- [ ] Touch targets are at least 44px, including tabs, letters and chevrons.

## Accessibility

- [ ] Landmarks: header, nav, main, footer; one `h1` per view (visually hidden on the home page, where the photograph speaks first).
- [ ] Text contrast meets WCAG 2.2 AA in both themes, including the red kickers, the faint names and the letter bar.
- [ ] Focus rings are visible on white, on black and over pictures.
- [ ] Tabs use `aria-pressed`; counts and form errors are `aria-live`; the viewer and the menu are `<dialog>` elements with labels.

## Performance and sandbox

- [ ] The single-file page makes no network requests and runs inside `<iframe sandbox="allow-scripts">`.
- [ ] Two families with Latin subsets; photographs compressed (WebP or AVIF, under 300 KB each).
- [ ] No `alert`, `confirm`, `prompt`, `window.open` or top navigation.

## Real brief

- [ ] Every sample name and string from the Replace checklist is gone, including photographers, stories, prints, workshops, offices and contact details.
- [ ] Every photographer, story, place, date, price, edition size and quote is the user's own; anything you drafted is listed in your reply for the user to confirm.
- [ ] Nothing claims awards, exhibitions, clients, press or memberships the user did not supply.
- [ ] If the user needs forms that arrive, content they can edit without code, a real checkout, a newsletter or image hosting, you have read `references/kanorio.md`.
