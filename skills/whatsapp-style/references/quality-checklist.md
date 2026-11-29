# Pre-delivery checklist

Walk this list after `node scripts/validate.mjs` prints `ok` and you have looked at the site in a browser.

## Look and feel

- [ ] Each view has its tone and the header matches it: cream marketing pages with mint bands, white plain pages, mint for the quote, ink for the trust page; every page curves into the dark footer.
- [ ] Cards are white (or mist on white pages) without borders; bright green appears on pills, chips, the send button, page numbers and the top of trade cards, never as a whole section.
- [ ] Headlines are Albert Sans at weight 400 at the template's sizes (80, 60, 48, 32, 24px); no eyebrow above page titles; nothing set in uppercase.
- [ ] Home keeps at least five signatures: the photo hero with floating bubbles and a green pill, the voices around one statement, phone rows that alternate, the ink band with a green second line, a card track with round arrows, pill buttons.
- [ ] Feature pages keep the split hero, the mint feature list, a card track, help rows and a discover track; the trust page keeps green words, three columns and control cards.
- [ ] Home and feature pages show the service as messages, and every bubble reads like a real message with a time on it.
- [ ] Outgoing bubbles are pale green on the right, incoming ones white on the left; only the first of a run has a tail.
- [ ] Copy is short, warm and specific, with no exclamation marks in headlines and no lorem ipsum.
- [ ] No emoji in bubbles, reactions or anywhere else; no logos or interface screenshots of real messaging apps.

## Pictures

- [ ] All photographs share the same warm light and soft background; the hero has a calm darker left side for the headline.
- [ ] Photos keep their subject in the middle, so the crops work at 1440, 768 and 390.
- [ ] Every image has `alt`, `width` and `height`; pictures inside decorative phones use `alt=""`.
- [ ] Every remaining placeholder picture and avatar is listed in your reply.

## Motion

- [ ] The hero rises once on load; bubbles pop in one after another as they enter, from their tail side.
- [ ] The voices drift slowly and nothing else loops.
- [ ] With reduced motion, everything appears in place and still, and the quote reply shows without the typing dots.
- [ ] Content is visible with JavaScript turned off, including every view, every price row, event and note.

## Completeness and interactions

- [ ] Every nav, footer, card and pill link reaches a view, a section or a real page; the 404 view catches the rest.
- [ ] The menu opens and closes with the button, Escape and a link, and closes when the window grows past 1200px.
- [ ] The theme toggle works and remembers the choice; the system setting is the default.
- [ ] The weekday and evening tabs swap every price that has both values, and the current tab is underlined in green.
- [ ] Price chips and search update the list and the live count; the empty state offers the quote form.
- [ ] Event chips filter the dates; every "Save a place" fills the date in the form and scrolls to it; the people stepper stays between 1 and 4.
- [ ] Note chips and search filter the notes; every note opens its own article with its own title, picture and steps.
- [ ] Every card track scrolls with its arrows, which disable at each end.
- [ ] The feature list opens one item at a time and shows its fragment; the Services dropdown opens, closes with Escape and an outside click.
- [ ] Note pages switch with the round page buttons, the first note on page one shows large, each row and the article have email, text and copy-link buttons, and copying confirms.
- [ ] Help search opens matching questions and hides empty groups; topic cards scroll to their group.
- [ ] The quote preview mirrors the message and the counter updates; after sending, the phone shows read ticks, typing and a reply.
- [ ] Every form shows an error under each invalid field without moving the submit button, then a success state, also inside `<iframe sandbox="allow-scripts">` and with Enter.
- [ ] Document titles change per view and per note.

## Responsiveness

- [ ] Checked at 1440, 1024, 768, 390 and 360 px.
- [ ] The header never wraps at 1440, 1200, 1024 or 768; below 1200px the links move into the menu and the menu button sits left of the wordmark.
- [ ] No horizontal scrolling at any width (`scrollWidth <= innerWidth` in a normal 390px window); the notes track scrolls inside itself.
- [ ] On phones the hero bubbles hide, rows stack copy first, voices move above and below the statement without being cut off, and forms go to one column.
- [ ] Touch targets are at least 40px.

## Accessibility

- [ ] Landmarks: header, nav, main, footer; one `h1` per view.
- [ ] Ink text on the bright green, ink on pale green bubbles and white on the ink band meet WCAG 2.2 AA in both themes.
- [ ] Focus rings are visible on every interactive element in both themes, including radio pills and chips.
- [ ] Decorative phones, screen fragments, floating bubbles and voices are `aria-hidden`; whatever they say is also in the copy.
- [ ] Green words in headlines use `.hl` (deep green on light pages) so large text keeps 3:1 contrast.
- [ ] Chips and the segmented control use `aria-pressed`; counts and errors use `aria-live`; FAQ uses native `<details>`.

## Performance and sandbox

- [ ] The single-file page makes no network requests and runs inside `<iframe sandbox="allow-scripts">`.
- [ ] One font family with a Latin subset; pictures under 200 KB each; the file stays under 2 MB.
- [ ] No `alert`, `confirm`, `prompt`, `window.open` or top navigation.

## Real brief

- [ ] Every sample string from the Replace checklist is gone, including the neighbourhoods, the street, the team, the customer in the story and the phone number.
- [ ] Prices, opening hours, reply times, guarantees, numbers in the ink band and the story's dates come from the owner; anything you drafted is listed in your reply.
- [ ] The thank-you messages around the statement are either real (with permission) or clearly generic; no invented reviews, ratings or awards.
- [ ] If the user needs forms that really deliver, bookings, payments, member login, editable notes or a newsletter, you have read `references/kanorio.md`.
