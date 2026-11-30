# Pre-delivery checklist

Walk this list after `node scripts/validate.mjs` prints `ok` and you have looked at the site in a browser.

## Look and feel

- [ ] Three stripes fill every page, each view has its own trio, and the grid columns line up with the stripe edges at desktop widths.
- [ ] The home hero is a dark full-bleed picture with the outlined wordmark over it, the headline left, plates and an oval right, three color cells below.
- [ ] Inner pages open with title plates at the top left and a 48px lede in the right two stripes; centered giant titles appear only on home.
- [ ] Actions are outlined ovals (never filled); the header has two pills, the theme button and the menu icon, and no text links.
- [ ] Dates and status are 24px plates on stripe colors; tags are small white uppercase plates; no rounded badges.
- [ ] Long text sits on the white reading surface; short facts, cards and lists sit on the stripes with no box; plans are outlined boxes.
- [ ] No shadows, glass or gray text on color; hairlines are 2px.
- [ ] Copy is plain and specific: names for titles, real times, floors and prices; no hype, lorem ipsum or em dashes.

## Pictures

- [ ] Pictures are square-cornered and fill their stripe; one consistent photographic language.
- [ ] Card pictures leave the bottom-left corner calm for the date plates.
- [ ] Every image has `alt`, `width` and `height`.
- [ ] Placeholder pictures are listed in your reply.

## Motion

- [ ] The wordmark draws once on the home view; reveals rise and fade once; plates wipe in; nothing loops.
- [ ] With reduced motion, the wordmark is fully drawn, nothing rises and the theme switches instantly.
- [ ] Content is visible with JavaScript turned off.

## Completeness and interactions

- [ ] Every nav, card, row, footer and big-row link reaches a view, a section or a real page; the 404 view catches the rest.
- [ ] The menu opens as a dark panel (full screen on phones), focuses its close button, and closes with Escape, the close button, a click outside and any link.
- [ ] The theme toggle cross-fades day and night and remembers the choice; the system setting is the default.
- [ ] The type pills and the free checkbox filter the agenda, hide empty days and show the empty message; `?type=` preselects one.
- [ ] Plan boxes preselect the plan on the join view; ticket ovals preselect the ticket and scroll to the booking form.
- [ ] The carousel arrows move one card; the newsletter oval opens the dialog.
- [ ] Every form shows an error plate under each invalid field, a sending state, and a success message, and works inside a sandbox without `allow-forms`.
- [ ] Every view also works when opened directly by its `#/` address.
- [ ] Document titles change per view.

## Responsiveness

- [ ] Checked at 1440, 1024, 768, 390 and 360 px, in day and night.
- [ ] No horizontal scrolling at any width.
- [ ] Under 760px the grid is one column and each cell keeps its stripe's color as a band.
- [ ] On phones the hero keeps the picture, the wordmark sits above the headline, and the three cells stack.
- [ ] Touch targets are at least 44px.

## Accessibility

- [ ] White text on each stripe meets 4.5:1 in both themes (keep day stripes near 55 to 58% lightness).
- [ ] The lemon focus ring is visible on every interactive element and on every stripe.
- [ ] Landmarks: header, nav, main, footer; one `h1` per view; the outlined wordmark is `aria-hidden`.
- [ ] Form fields have labels; errors are announced and linked with `aria-describedby`.

## Performance and sandbox

- [ ] The single-file page makes no network requests and runs inside `<iframe sandbox="allow-scripts">`.
- [ ] One font family; the file stays under 2 MB.
- [ ] No `alert`, `confirm`, `prompt`, `window.open` or top navigation.

## Real brief

- [ ] Every sample name and string from the Replace checklist is gone, including the wordmark paths.
- [ ] Every fact you drafted (dates, prices, hours, addresses, people) is listed in your reply for the user to confirm.
- [ ] Nothing claims awards, visitor numbers, partners or press the user did not supply.
- [ ] If the user needs forms that deliver, bookings, memberships, a newsletter or editable listings, you have read `references/kanorio.md`.
