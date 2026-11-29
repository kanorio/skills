# Pre-delivery checklist

Walk this list after `node scripts/validate.mjs` prints `ok` and you have looked at the site in a browser.

## Look and feel

- [ ] White, sand, coral and ink bands alternate at full width; one coral band per page at most.
- [ ] The header has the stacked mono wordmark, mono capital navigation, the mint account pill and the outlined tickets pill.
- [ ] Section headings are sentence-case grotesque at about 56px on the left, carousel titles about 36px; every label, date, button and chip is mono capitals; reading text, answers, schedule names, times and stages are the serif.
- [ ] Posters are dot grids (or the user's real artwork) with lowercase poster words; the typeset lineup keeps names whole and separated by middle dots.
- [ ] Mint is used only for the account, BUY and "On sale"; coral only for the news band and scarcity.
- [ ] Copy is plain and specific: names, dates, places. No exclamation marks or superlatives.

## Pictures

- [ ] Live photographs in the carousel share one way of seeing (inside the crowd, backlit); portraits share one crop.
- [ ] White copy on the carousel reads over the gradient; `--x` keeps the subject in frame on phones.
- [ ] Every `<img>` has `alt`, `width` and `height`; no `loading="lazy"` in a single file.
- [ ] Placeholder pictures are listed in your reply.

## Motion

- [ ] The carousel advances only on home, pauses on hover and focus, and never advances by itself with reduced motion.
- [ ] Content is visible with JavaScript turned off: every view, the first slide, the poster dots, the full event list.

## Completeness and interactions

- [ ] Every nav, poster, tile, card, footer and text link reaches a view, a section or a real page; the 404 view catches the rest.
- [ ] Header links stay on one line at 1440, 1024 and 768 px; when they do not fit, the menu button shows them.
- [ ] The menu dialog opens, closes with Escape, the close button, a link and the backdrop; the mega menu opens from the chevron (and on hover with a mouse), switches festivals by tab, and closes with Escape and on navigation.
- [ ] The footer is two greys side by side with the wordmark and festival marks on the left and the newsletter, languages, icon strip and links on the right.
- [ ] The theme toggle works and remembers the choice.
- [ ] Carousel arrows, dots and swipe work; the pager marks the current slide.
- [ ] The agenda filters change the dots and the list; picking a day, the month arrows and the day arrows all update both panels.
- [ ] Tours filter by artist, city and month together, with a count and an empty state; BUY TICKETS and the name open the artist page with that tour's picture, story and dates, and BUY there adds the date to the basket.
- [ ] Ticket tabs switch with clicks and arrow keys; the plus opens details; BUY adds to the basket; the stepper, totals and the header count update; sold-out rows and dates cannot be bought.
- [ ] The schedule lists every name of the typeset lineup in time order per day; stars save artists across visits and the "Saved" filter shows only them.
- [ ] Lineup, news, radio and FAQ filters update their list, count and empty message; `?day=`, `?tag=`, `?topic=`, `?tab=` preselect.
- [ ] Only one radio show plays at a time; pressing it again pauses it.
- [ ] Every form shows errors under invalid fields without moving the submit button, a sending state and a success panel, also inside `<iframe sandbox="allow-scripts">` and when submitted with Enter.
- [ ] Document titles change per view.

## Responsiveness

- [ ] Checked at 1440, 1024, 768, 390 and 360 px.
- [ ] No horizontal scrolling at any width (check `document.documentElement.scrollWidth <= innerWidth` in a normal, non-emulated 390px window too); the news rail scrolls inside itself.
- [ ] The calendar keeps seven columns on a phone with day cells at least 44px wide.
- [ ] Ticket rows fold to name, then price and BUY on one line.
- [ ] Touch targets are at least 44px.

## Accessibility

- [ ] Landmarks: header, nav, main, footer; one `h1` per view.
- [ ] Text contrast meets WCAG 2.2 AA in both themes: on the bright coral, white is only for headings and titles of 19px bold or more, small text there is ink; coral as small text uses `--coral-ink`.
- [ ] Programme colours always come with a text label (tags, filter names); the calendar days have labels that count the events.
- [ ] Filter buttons use `aria-pressed`; tabs use `role="tab"` and `aria-selected`; the plus uses `aria-expanded`; carousel slides are labelled.

## Performance and sandbox

- [ ] The single-file page makes no network requests and runs inside `<iframe sandbox="allow-scripts">`.
- [ ] Three variable font files with the Latin subset; pictures compressed (WebP or AVIF, under 300 KB each).
- [ ] No `alert`, `confirm`, `prompt`, `window.open` or top navigation.

## Real brief

- [ ] Every sample name and string from the Replace checklist is gone, including artists, venues, cities, shows and dates.
- [ ] Lineups, prices, dates, venues, transport times and policies the user did not give stay as visible placeholders and are listed in your reply.
- [ ] Nothing claims sell-outs, attendance, awards, sponsors, press quotes or sustainability figures the user did not supply.
- [ ] If the user needs requests that arrive, content they can edit, ticket payments, member accounts or a newsletter, you have read `references/kanorio.md`.
