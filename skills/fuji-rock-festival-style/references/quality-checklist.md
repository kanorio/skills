# Pre-delivery checklist

Walk this list after `node scripts/validate.mjs` prints `ok` and you have looked at the site in a browser.

## Look and feel

- [ ] The vermilion bar runs across the top with the wordmark, the dates and the hanging menu tab, and it does not wrap at 1440, 1024 or 768px.
- [ ] Home opens on the full-width carousel with nothing on top of it; the dots sit at the bottom center; the icon bar follows right under it, on phones too.
- [ ] The ticket tab is fixed to the right edge on every page, phones included.
- [ ] The icon bar sits under the carousel on home and under the header elsewhere, sticks while scrolling, and marks the current page.
- [ ] Home section titles are centered, uppercase and tracked, alternating cobalt and vermilion.
- [ ] Shapes follow their roles: pills for "more" links (with the vermilion circled arrow), chips and the header button; 14px rounded rectangles for solid and wide buttons; square joined blocks for the day links under each stage.
- [ ] Inner pages have no big headline: the side card title is the page title.
- [ ] Inner pages open with the illustrated band and the white sheet with rounded top corners, with the greige side card.
- [ ] Colors come only from the tokens: vermilion, cobalt, navy, greige, white and the seven inks.
- [ ] No emoji, icon fonts, outlines on the art, smooth gradients on UI, glass effects or neon.
- [ ] Copy is plain and specific, with no hype words, exclamation marks, em dashes or lorem ipsum.

## Illustration and images

- [ ] Art uses the shape vocabulary and the seven inks; new drawings were added as symbols, not pasted as images.
- [ ] Grain appears only on fading shapes, one to three per composition.
- [ ] No tile in the greige news block uses the greige palette `.p4`.
- [ ] Scenes read in both themes; the night slide and dark mode stay legible.
- [ ] Decorative SVG is `aria-hidden`; every raster image has `alt`, `width` and `height`.

## Motion

- [ ] Sections rise once on entry; the sheet rises when a view opens.
- [ ] The scene carousel advances only on home, has a pause button, and stops with reduced motion.
- [ ] With reduced motion, nothing moves.
- [ ] Content is visible with JavaScript turned off, and a script error at start-up leaves every section readable.

## Completeness and interactions

- [ ] Opening any route directly (for example `#/lineup`) shows only that view.
- [ ] Every icon bar, menu, footer, card and pill link reaches a view, a section or a real page; the 404 view catches the rest.
- [ ] The menu tab opens the floating panel and turns into CLOSE; Escape, a click outside and a link all close it.
- [ ] The theme toggle works and remembers the choice; the system setting is the default.
- [ ] The line-up shows one stage-colored block per stage with a column per day and three joined day blocks; search fades names and hides empty stages, with a count and an empty state.
- [ ] Timetable day badges, stars, "My plan only" and the plan list work and survive a reload; `?day=` opens the right day.
- [ ] Map pins and the list rows highlight each other; pins do not overlap at 390px.
- [ ] Ticket steppers update the summary and total; the form shows inline errors and a success panel.
- [ ] Route tabs work with clicks and arrow keys; the stay filter works.
- [ ] Every form shows its errors under the field without moving the submit button, and a success panel, also inside `<iframe sandbox="allow-scripts">`.
- [ ] Document titles change per view.

## Responsive

- [ ] At 390px: the carousel comes first, the icon bar follows with about seven icons in view and arrow caps, the side card is a pill with a circled plus, the line-up table keeps three columns, the timetable scrolls inside its frame.
- [ ] At 768px and 1024px: the header does not wrap, the news block switches columns cleanly.
- [ ] `document.documentElement.scrollWidth <= innerWidth` at 390px without mobile emulation.
- [ ] Touch targets are at least 44 by 44px, including dots, steppers, stars and pins.

## Accessibility

- [ ] One H1 per view; headings step down one level at a time.
- [ ] Body text meets 4.5:1 in both themes; vermilion text uses `--verm-ink`, not `--verm`.
- [ ] Every control has a visible focus ring; chips and toggles expose `aria-pressed`, tabs `aria-selected`.
- [ ] Errors are linked with `aria-describedby`; live counts use `aria-live`.

## Performance

- [ ] One file, no network requests; fonts and images embedded by `scripts/inline.mjs`.
- [ ] Images embedded as data URIs skip `loading="lazy"` (it saves nothing there and blanks full-page screenshots); a deployed site with separate image files lazy-loads below the first screen.
- [ ] Two font families at most.

## Real brief

- [ ] Every sample string from the Replace checklist in `SKILL.md` is gone.
- [ ] Facts the brief did not give (names, dates, prices, capacities, partners, policies) are clearly marked placeholders and listed in your reply.
- [ ] No invented performers, partners, sell-outs, attendance figures, awards or safety promises.
