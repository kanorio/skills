# Quality checklist

Walk this before delivering. Every item is a yes or no.

## Visual

- [ ] Every title is Spline Sans Mono at 400 (release titles in sans 500 are the exception); nothing is bold.
- [ ] Index pages have the bracketed index on the left and no horizontal menu.
- [ ] Buttons on index pages are square and 36px; dark sub-site buttons are 4px mono caps.
- [ ] The page is neutral near-white in light mode; colour appears only in screens and charts.
- [ ] Livery-like views are dark in both themes, with the faint grid behind the centred title.
- [ ] Index pages end with the second index, the status line and theme buttons, the copyright and the blueprint wordmark of the new name; dark sub-site pages use the three-column `.c-foot` instead.

## Images

- [ ] Product pictures are drawn screens on near-black squares with the user's own commands and names.
- [ ] No photographs, renders or stock art stand in for the product.
- [ ] Every `images/` path in the page exists; every `<img>` has `alt`, `width` and `height`.

## Motion

- [ ] Views fade in with keyframes; the cursor is the only loop.
- [ ] With reduced motion on, nothing animates.

## Completeness and interaction

- [ ] Every link reaches a view, a section ID or a real page; no `href="#"`.
- [ ] Theme toggle, menu, copy buttons, installer tabs, chips (changelog areas, ledger tasks), period and plan switches, model switches, model filter, Subscribe popover, Ask box, accordions and forms all work.
- [ ] Forms show errors on blur and on the button's click, the error never moves the button, and the success state names what the user typed.
- [ ] Deep links work when opened in a new tab: `#/changelog?area=kit`, `#/changelog/<slug>`, `#/enterprise?plan=team`, `#config`.
- [ ] Every sample string from the Replace checklist is gone.

## Responsive

- [ ] 1440, 1024, 768 and 390 wide: the header stays on one row.
- [ ] Below 900px the index opens from the menu button and the home features become a `+` accordion.
- [ ] Wide tables and the tile row scroll inside their own box; the page never scrolls sideways.
- [ ] The footer wordmark breaks into two lines on phones.

## Accessibility

- [ ] One `<h1>` per view; headings in order.
- [ ] Drawn screens have `role="img"` and an `aria-label` that says what they show.
- [ ] Focus is visible everywhere; switches use `role="switch"` and `aria-checked`; chips and segments use `aria-pressed`.
- [ ] Muted text on the near-white page is at least `oklch(52% 0 0)`.

## Performance

- [ ] Two font files, both `woff2`, `font-display: swap`; no other downloads.
- [ ] No `loading="lazy"` and no `background-attachment: fixed` in the single file.

## Real needs

- [ ] Stars, contributors, session counts, team names, prices, benchmark numbers and release notes are the user's real facts or clearly marked placeholders listed in the reply.
- [ ] Forms, the subscribe box and downloads are wired to something real, or the reply says they are not.
