# Pre-delivery checklist

Walk this list after `node scripts/validate.mjs` prints `ok` and you have looked at the site in a browser.

## Look and feel

- [ ] The canvas is black in dark and white in light, with no coloured section backgrounds.
- [ ] Every heading, label, button, tag, date and city is in condensed capitals; every description is in normal-width reading text at 13px.
- [ ] The live bar is on every page, framed by full-contrast hairlines, with both channels, their cities and the red "on air" dot.
- [ ] Cards have a 1px frame, an inset picture, date left and city right, a bold title and boxed tags lined up at the bottom.
- [ ] Every sentence on a picture sits in a solid box; only tile labels sit directly on a darkened picture.
- [ ] Episode and rotation pages have the inverted reading panel.
- [ ] All corners are square except the follow pill and "back to now".

## Pictures

- [ ] One picture language across the site, saturated and edge to edge.
- [ ] Every show has its own picture, reused on its cards, its head and its episodes.
- [ ] Product shots share one ground and scale.
- [ ] No real artists, records, logos or people in sample pictures.

## Motion

- [ ] The carousel advances, pauses on hover and focus, and the progress line matches it.
- [ ] With reduced motion nothing animates and the carousel stays put.

## Completeness and interactions

- [ ] Channel play buttons, episode and rotation play buttons and the mini player stay in sync; pause and close work.
- [ ] The up-next drawer, the slanted tab on phones and the more menu open, close with Escape, and close on navigation.
- [ ] Header search opens explore with the query; explore filters, the switch, tiles, kind chips and clear all change the results and the address.
- [ ] Schedule tabs, slot markers, saved-only and "back to now" work.
- [ ] The picks arrows page the row and grey out at either end; the row still scrolls without JavaScript.
- [ ] Each tracklist menu opens, closes with Escape or a click outside, and its links open explore with that artist or record.
- [ ] The mute square toggles its icon and `aria-pressed`.
- [ ] Follow and save buttons remember their state.
- [ ] The plan form, the pitch form and the newsletter form show errors on blur and on submit, and a success state that repeats what was sent.
- [ ] Every show, episode, rotation and product opens correctly from its deep link; unknown routes show the 404 view.

## Responsiveness

- [ ] The header stays on one line at 1440, 1024 and 768.
- [ ] At 390 the channels stack, the slanted tab shows, home rows scroll sideways, and nothing scrolls the page sideways.
- [ ] Card grids go from four to three to one column (two for residents and products).

## Accessibility

- [ ] One `h1` per view; channel buttons, icons and toggles have labels; pressed states use `aria-pressed`.
- [ ] Focus is visible on every control, including on pictures.
- [ ] Muted text still meets contrast in both themes.

## Performance and sandbox

- [ ] One font file, no remote requests, no `loading="lazy"`.
- [ ] Forms work inside `<iframe sandbox="allow-scripts">`; storage falls back to memory.
- [ ] A script error before the first view shows every view instead of a blank page.

## Real brief

- [ ] Every sample string in the replace checklist is gone.
- [ ] Every drafted fact (hosts, dates, prices, perks, splits) is listed in the reply.
- [ ] Audio, payments and form delivery that need a backend are named in the reply.
