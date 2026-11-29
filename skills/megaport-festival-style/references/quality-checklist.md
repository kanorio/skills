# Pre-delivery checklist

Walk this list after `node scripts/validate.mjs` prints `ok` and you have looked at the site in a browser.

## Look and feel

- [ ] The page is black by default; the light theme is a pale concrete with the header, footer, media strip and lightbox still black.
- [ ] Home opens on the framed poster over a stage photograph: ghost words, the mark, the name line, the orange date numerals and the place line between heavy rules.
- [ ] The countdown has four boxes sharing orange rules, orange unit labels, and an orange line that reaches the ticket button.
- [ ] Every section title on home and every view's H1 is a label tag: orange outlined word plus slanted grey tag.
- [ ] Every inner view opens with the banner (dimmed crowd, centered tag, stage stripe); views with filters or sections have the grey sub-nav band right below it.
- [ ] Stage colors appear only in the stripe, the timetable stage headers and the site map.
- [ ] Names, facts and links sit on grey hairlines with a short orange stroke; the home line-up names sit inside the orange bracket with its line out to "View all".
- [ ] There is one orange, used for outlines, rules, numerals, prices, unit labels and filled buttons; text on orange is near-black.
- [ ] Every corner is square; only the footer's social buttons are round.
- [ ] The condensed face (Big Shoulders Display) appears only on the poster hero and the wordmark; tags, headings, numbers, plates, tabs and buttons are wide Overpass.
- [ ] No emoji, illustrations as decoration, glass, soft shadows, rounded cards, neon effects or a second accent color.

## Photographs

- [ ] Every photograph is a night stage photograph in one language: beams from a truss, haze, one dominant color, silhouettes.
- [ ] Captions on poster cards and the film still sit on a scrim and stay readable.
- [ ] Every image has `alt`, `width` and `height`; none uses `loading="lazy"` in the single file; every path is listed once in `IMAGES`.
- [ ] Remaining placeholders are listed in your reply.

## Motion

- [ ] The poster settles once and the date numerals rise once; countdown numbers tick; nothing loops.
- [ ] With reduced motion everything appears complete and still.
- [ ] Content is visible with JavaScript turned off: every view stacks, the line-up shows as name plates, and the countdown note states the date.

## Completeness and interactions

- [ ] Header links, menu, footer links and buttons all reach a view, a section or a real page; no `href="#"`.
- [ ] The theme toggle switches and remembers; the menu opens in the flow below the bar and closes on Escape and on navigation.
- [ ] The countdown counts to the real date and shows zeros after it.
- [ ] The line-up opens on grey name plates; the sort tabs (by day, all, by stage), the genre strip, its posters item and the empty state all work together; there is no toolbar of fields above the plates.
- [ ] Every act's page shows its day, stage, set time, origin and bio; "Save to my timetable" and the timetable's stars share the same picks.
- [ ] Timetable tabs switch with click and arrow keys; "My picks only" filters and shows an empty state.
- [ ] Ticket steppers stop at zero and at the maximum, the order lines and total update, and the form refuses an empty order.
- [ ] News chips filter; every card opens its article; "Copy link" works or shows the address selected.
- [ ] Gallery chips filter; the lightbox opens from the film, the home thumbnails and the gallery, with previous, next, arrow keys, close and Escape.
- [ ] The FAQ search hides panels that do not match, with an empty state.
- [ ] Sub-nav buttons show which item is selected; on phones the band scrolls sideways and its first item is reachable.
- [ ] Every form shows inline errors next to the field without moving the submit button, and a success state after sending.

## Responsiveness

- [ ] The header never wraps at 1440, 1024 or 768; the links fold into the menu below 1240px.
- [ ] The poster type fits its frame at every width; on phones the poster stacks the mark above the type.
- [ ] The countdown boxes stay on one row at 390; the line and button move below them.
- [ ] Posters go 4 columns, then 2 below 900px; the bracket's columns stack on phones and the bracket keeps its corner.
- [ ] Nothing scrolls sideways: `document.documentElement.scrollWidth <= innerWidth` at 390 without phone emulation.

## Accessibility

- [ ] One H1 per view; the poster's H1 has a written date; label tags expose only their word (`.tag-sub` is `aria-hidden`).
- [ ] Orange text passes 4.5:1 in both themes (the light theme uses `--ink`); hairlines that carry meaning pass 3:1.
- [ ] Every control is at least 44 by 44 px and shows a visible orange focus ring.
- [ ] Star buttons, steppers, icon buttons and photo buttons have labels that name what they act on.
- [ ] Day tabs use `role="tablist"`, `aria-selected` and a roving `tabindex`.

## Performance and sandbox

- [ ] Two font families, each one variable file; images WebP under 300 KB.
- [ ] The single file makes no network requests and works inside `<iframe sandbox="allow-scripts">`: storage through `store`, forms on the button's click, no `alert` or `window.open`.
- [ ] No console errors at phone and desktop widths.

## Real brief

- [ ] Every sample name, place, address, act, stage, date, price and hashtag is replaced (the validator lists leftovers).
- [ ] Drafted facts (set times, prices, travel details) are marked as placeholders and listed in your reply.
- [ ] No invented artists, sponsors, quotes, awards, attendance figures or refund terms.
