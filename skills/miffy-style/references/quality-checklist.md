# Pre-delivery checklist

Walk this list after `node scripts/validate.mjs` prints `ok` and you have looked at the site in a browser.

## Look and feel

- [ ] The home page is one blue canvas from the header to the footer line: a hero drawing, the lowercase name (about 42px) as the H1, then the wall. No sentence, no buttons.
- [ ] Wall tiles are 10px-cornered squares in flat yellow, orange, green, brown or white, one drawing, cover or still each, no visible text; five columns on desktop and three on phones, full last rows; neighbours never share a colour at either width; wide tiles are at most two.
- [ ] The header holds only the badge logo, the wordmark and small 6px buttons (bag, theme, `menu`) at every width; `menu` opens the taupe drawer.
- [ ] Every inner page opens with a full-bleed band in its section colour, a lowercase H1 of 42px at most, a short lead, a note box or one control, and one drawing standing on the band's lower edge.
- [ ] Headings, buttons, chips, labels, captions, FAQ questions and empty-state lines are lowercase in the rounded bold face; reading text is sentence case in the plain grotesque.
- [ ] On touch screens the wall shows no caption labels, only pictures and play buttons.
- [ ] Buttons, chips and fields have 6px corners; only the search field is a pill.
- [ ] Pages end with one small line at the bottom right, not a footer block.
- [ ] Cards are pale grey and flat; no shadows except the film dialog; no gradients anywhere.
- [ ] Links to other pages use grey cards with the orange circled arrow.

## Drawings and images

- [ ] Every picture uses the one-line drawing language: 3.5 black line, round caps, flat fills from the palette, simple front-facing shapes.
- [ ] No existing character, mascot or lookalike; the sample cast (the owl, the snail and the whale) is renamed or replaced.
- [ ] No drawing sits on a tile of its own main colour.
- [ ] Photos and film stills, if any, are the user's own; on the wall they fill a tile like a drawing, elsewhere they sit in 6px frames.

## Motion

- [ ] Entrances are keyframes under the `js` class; hover lifts and tilts are small; nothing loops except an open film.
- [ ] With reduced motion nothing moves and everything is visible.

## Completeness and interaction

- [ ] Every sample string from the replace checklist is gone; title, description and Open Graph tags describe the real brand.
- [ ] Every tile, card and link reaches a view, a section or a real page; no `href="#"`.
- [ ] Search, age chips and kind chips filter with live counts and an empty state.
- [ ] The reader turns pages with buttons and arrow keys; add to bag updates the count; quantities and remove work.
- [ ] The memory game deals, flips, matches and wins; "new game" reshuffles.
- [ ] Films open in the dialog, close with the button, Escape and a click outside.
- [ ] Every form shows inline errors without moving its button and a success state after the button is clicked.
- [ ] The theme toggle switches and remembers both themes; the drawer opens, traps the page behind it and closes with `close`, the scrim, Escape and its links.
- [ ] A book opens as a sheet over the shelf; the x, Escape and the veil close it and the shelf keeps its place.

## Responsive

- [ ] At 1440, 1024, 768 and 390 the header stays on one line.
- [ ] At 390 (and 360) nothing scrolls sideways: check `document.documentElement.scrollWidth <= innerWidth` without phone emulation.
- [ ] The wall is three columns on phones; band drawings centre under the text; the shelf shows one cover per row; forms stack.

## Accessibility

- [ ] One H1 per view; tiles have accessible names (their caption); drawings are `aria-hidden` unless they carry meaning (the hero has `role="img"` and a label).
- [ ] Focus rings show on the canvas, on every band colour, in the drawer and on paper, in both themes.
- [ ] Ink text on yellow, orange and white; white text on green, blue and brown; muted text passes 4.5:1.
- [ ] Touch targets are 44px or more; chips and radio pills expose `aria-pressed` or a checked state.

## Performance

- [ ] Two font files (the rounded bold and the reading grotesque), `font-display: swap`; drawings are one inline sprite.
- [ ] No `loading="lazy"` in the single-file deliverable; no external requests.

## Real brief

- [ ] Prices, ages, dates, delivery terms, opening hours and policies come from the user, or are marked placeholders listed in your reply.
- [ ] No invented reviews, awards, sales figures, safety claims or certifications.
- [ ] The bag is labelled an order request until a real checkout is connected; forms say nothing is sent until an endpoint is connected.
