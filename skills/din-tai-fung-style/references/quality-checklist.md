# Pre-delivery checklist

Walk this list after `node scripts/validate.mjs` prints `ok` and you have looked at the site in a browser.

## Look and feel

- [ ] The page is rice paper with ink text; ink night is deep blue-black with paper-coloured words, never pure black.
- [ ] Every section and page title is a split title (two to four words between fine rules) with one gloss line underneath; no wrapped line starts with a rule.
- [ ] The home hero is full bleed and carries only media (the brand's film or photographs, or the ink slides as stand-ins) with the pause button, the dots and the round scroll-down button; the words, buttons and any inscription sit in the welcome section under it.
- [ ] Inner views open with a centred split title and one tracked line; the story's tab bar sits right under it; an article opens with the category title, a dark rule, the date row and a second rule.
- [ ] Ink sits at the edges: one crag, plum branch, birds or lotus per section, never behind a word, and the full-width band appears once on home at most.
- [ ] The red tag is flush with the left edge, about 104 by 245px; the footer is white and low (two boxes, one rule, back to top, one small legal line).
- [ ] Gold appears only on buttons, text links, prices, dates and chosen chips; cinnabar only on the seal, pins, house numbers and "hot" tags.
- [ ] Titles are regular weight, never bold or uppercase; buttons and links are uppercase tracked serif.
- [ ] Copy is quiet and exact: numbers instead of adjectives, no exclamation marks, no "authentic" or "best".

## Pictures

- [ ] Dishes float on the paper with a soft shadow (`.fan`); people sit in a circle (`.fan.photo`); rooms and storefronts are plain rectangles (`.shot`).
- [ ] All pictures share one manner: all photographs in the same light, or all drawings.
- [ ] The ink paintings (mountains, crags, plum, birds, lotus, clouds) are the template's own (or redrawn the same way), never stock art.
- [ ] Every `<img>` has `alt`, `width` and `height`; decorative washes have `alt=""` inside `aria-hidden` wrappers.
- [ ] Placeholder pictures are listed in your reply.

## Motion

- [ ] The loader plays once per visit and leaves within about 2.5 seconds; it never appears without JavaScript or with reduced motion.
- [ ] The hero cross-fades or plays until paused and never moves with reduced motion; the inscription writes down its columns when reached; sections fade up once; nothing else loops.
- [ ] With reduced motion everything appears complete and still.
- [ ] Content is visible with JavaScript turned off, including every dish panel and every course.

## Completeness and interactions

- [ ] Every nav, card, pin, footer and text link reaches a view, a section or a real page; the 404 view catches the rest.
- [ ] The red tag hangs top left and never covers text at 1440, 1024, 768 and 390 px; the gold tag and the menu button sit top right; every page is reachable from the menu sheet.
- [ ] The menu sheet opens, traps focus, and closes with Escape, the close button and a link.
- [ ] The theme toggle works and remembers the choice; the system setting is the default.
- [ ] Dish tabs work with clicks and arrow keys.
- [ ] Course chips and the vegetarian toggle combine; town and news chips filter; each updates its count and empty message; `?course=`, `?town=` and `?kind=` preselect.
- [ ] House status reads "open now" or "closed" from each card's hours, including the closed day.
- [ ] `?house=`, `?gift=` and `?topic=` preselect their selects; dates cannot be in the past (gift collection two days ahead).
- [ ] Every form shows an error under each invalid field without moving the submit button, a sending state and a success panel that repeats what was sent, also inside `<iframe sandbox="allow-scripts">` and when submitted with Enter.
- [ ] Document titles change per view.

## Responsiveness

- [ ] Checked at 1440, 1024, 768, 390 and 360 px.
- [ ] No horizontal scrolling at any width (check `document.documentElement.scrollWidth <= innerWidth` in a normal, non-emulated 390px window too); the lotus is clipped by its section.
- [ ] On phones the white header bar sits above a 5:4 hero, the inscription comes first in the welcome section and stays two columns, the side ink is hidden, the reel shows about three dishes, the dish tabs scroll sideways, the diamond steps stack down one line, menus and houses stack.
- [ ] Touch targets are at least 44px, text links and time slots included.

## Accessibility

- [ ] Landmarks: header, nav, main, footer; one `h1` per view (the inscription on home, the article title on a post).
- [ ] Text contrast meets WCAG 2.2 AA in both themes, including glosses, tags, gold links and placeholder text.
- [ ] Focus rings are visible on paper, cards and ink night.
- [ ] Chips use `aria-pressed`; tabs use `role="tablist"`, `aria-selected` and `aria-controls`; the map image has alt text and every pin a hidden name.

## Performance and sandbox

- [ ] The single-file page makes no network requests and runs inside `<iframe sandbox="allow-scripts">`.
- [ ] Two font families with Latin subsets; photographs compressed (WebP or AVIF, under 250 KB each); a CJK font, if added, is subset or hosted by the user's site.
- [ ] No `alert`, `confirm`, `prompt`, `window.open` or top navigation.

## Real brief

- [ ] Every sample name and string from the Replace checklist is gone, including dishes, prices, houses, hours, gifts, years and people.
- [ ] Every fact you drafted (prices, hours, addresses, years, weights, policies) is listed in your reply for the user to confirm.
- [ ] Nothing claims awards, ratings, reviews, guide mentions, certifications or press the user did not supply; no dietary or health promise the owner did not give.
- [ ] If the user needs bookings or orders that arrive, menus they can edit, payments, member accounts or a newsletter, you have read `references/kanorio.md`.
