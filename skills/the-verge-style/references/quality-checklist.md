# Pre-delivery checklist

Walk this list after `node scripts/validate.mjs` prints `ok` and you have looked at the site in a browser.

## Look and feel

- [ ] Every view has one head color (violet, lime, mint, ink or white) and the header takes it; the rest of the page is white, apart from the closing band and the ink footer.
- [ ] Each page has at most one condensed poster title; every other headline is bold sans, reading text is serif, labels are monospace capitals.
- [ ] The watermark wordmark is cropped by the head's edge and drawn one tone from the head color; the front-page vertical wordmark appears only from 1400px and bleeds off the left edge; below 600px the front-page wordmark sits on its own row at about 80 percent of the screen width.
- [ ] The front page has the lead card overlapping its picture, the small stories, the stream with quick posts behind a dotted rule, most popular with numbers in lilac squares beside "More from the desks", one themed group (a large lead picture beside three rows) and four columns of the latest headlines from four desks.
- [ ] Mint and lime are used as fields, never as text on white; violet text appears only as links and accents.
- [ ] Corners are square except switches, chips, follow buttons (pills), avatars, play and social icons (circles) and plan cards; only the lead card and retailer buttons have shadows.
- [ ] Copy is specific and a little wry; no exclamation marks, clickbait or lorem ipsum.

## Pictures

- [ ] Pictures are natural-color photographs (products on real surfaces in daylight, documentary scenes); a collage appears only on long reads and reports. No flat illustrations on saturated fields, no card or thumbnail backgrounds in block colors.
- [ ] The large slots (front-page lead, article and review heads, the long-read head, the themed group lead, section leads) carry only sharp, convincing pictures at least as wide as the slot; weaker ones are listed in `THUMB_ONLY`.
- [ ] No picture appears twice in the same view, and each file is listed once in the `IMAGES` map (static tags use `data-img`).
- [ ] In dark mode every picture keeps a visible edge against the page.
- [ ] The lead picture keeps its subject above the overlapping card; the scorecard picture keeps its top right corner clear for the score.
- [ ] Every image has `alt`, `width` and `height`; decorative thumbnails have `alt=""`.
- [ ] Placeholder pictures are listed in your reply.

## Motion

- [ ] Views fade in once; nothing loops or moves on its own; the drawer slides from the right.
- [ ] With reduced motion, the drawer, minibar and views appear instantly.
- [ ] Content is visible with JavaScript turned off, and if the script fails.

## Completeness and interactions

- [ ] Every nav, headline, byline, card, band, footer and drawer link reaches a view, a section or a real page; the 404 view catches the rest.
- [ ] The drawer opens and closes with the button, Escape, the scrim and any link; its sections expand; its search opens the search view.
- [ ] The theme toggle and the drawer's light, dark and system switch agree, and the choice is remembered; the system setting is the default.
- [ ] Follow buttons on sections, writers and shows remember their state; the stream's "Following" tab lists matching stories or an empty message.
- [ ] Section chips filter the river, "More stories" reveals the rest, and an empty message appears when nothing matches; `?c=` sets the section.
- [ ] Search matches titles, deks, writers and sections, shows a count and an empty message; `?q=` and the drawer search both fill it.
- [ ] The review has a score, the good and bad lists, a price and retailer buttons that go somewhere real.
- [ ] Plan buttons preselect the plan in the sign-up form; newsletter tiles update the count on the button.
- [ ] Every form shows an error under each invalid field without moving anything, and a success message, and works inside a sandbox without `allow-forms`.
- [ ] The minibar appears only on article views after scrolling; the play button toggles; copy link confirms.
- [ ] Document titles change per view.

## Responsiveness

- [ ] Checked at 1440, 1024, 768, 390 and 360 px, in light and dark.
- [ ] No horizontal scrolling at any width (check `scrollWidth <= innerWidth` at 390 without phone emulation).
- [ ] The section links stay on one line down to 900px and move into the drawer below it.
- [ ] Under 900px the front page shows the "Top stories", "Latest" and "Following" switch and one column at a time.
- [ ] Poster titles still fit at 360px without breaking a word, and every big title stays inside the page margins at 390px.
- [ ] Below 600px the menu drawer covers the full screen and its section rows are about 24px.
- [ ] Touch targets are at least 44px.

## Accessibility

- [ ] Body text and muted text meet 4.5:1 in both themes, including white on violet and ink on mint and lime.
- [ ] The focus ring is visible on every interactive element and on every head color.
- [ ] Landmarks: header, nav, main, footer; one `h1` per view (a visually hidden one on the front page and search).
- [ ] Watermarks and vertical labels are `aria-hidden`; the real headings stay in the markup.
- [ ] Form fields have labels; errors are announced and linked with `aria-describedby`.

## Performance and sandbox

- [ ] The single-file page makes no network requests and runs inside `<iframe sandbox="allow-scripts">`.
- [ ] Four font files (display, sans, body and mono) plus the serif italic; nothing else.
- [ ] No `alert`, `confirm`, `prompt`, `window.open` or top navigation.

## Real brief

- [ ] Every sample name and string from the Replace checklist is gone, including watermarks, the favicon mark, `og.svg`, storage keys and newsletter names.
- [ ] Every fact you drafted (writers, dates, prices, scores, schedules) is listed in your reply for the user to confirm.
- [ ] Privacy text is marked as sample text until the owner supplies a real policy.
- [ ] Nothing quotes real people, reviews real products, cites studies or claims readership numbers, awards or partners the user did not supply.
- [ ] If the user needs newsletters that really send, memberships that really charge, a member login or articles they edit without code, you have read `references/kanorio.md`.
