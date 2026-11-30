# Pre-delivery checklist

Walk this list after `node scripts/validate.mjs` prints `ok` and you have looked at the site in a browser, in dark and light.

## Look and feel

- [ ] The site opens in dark; the light theme is complete behind the toggle, and art plates stay dark in it.
- [ ] At least five signature elements are on the home page: product window on a lit floor, left-aligned two-line headlines, hairline columns, pill buttons, line-art figures, two-column section heads with vignettes, the changelog timeline, tinted quote cards.
- [ ] Headlines of 40px and up are weight 540 with -0.03em tracking, smaller titles 510, all in plain color; the hero is left-aligned; only the call to action and story or article heads are centered.
- [ ] No colored glows, gradient text or colored section backgrounds; color appears only in small interface details, the "now" dot, quote cards and customer tiles.
- [ ] Every button is a pill: light-gray primary, translucent secondary.
- [ ] Monospace appears only in figure labels, dates, tags, numbered lists and IDs.
- [ ] Copy is short and concrete, without hype, lorem ipsum or em dashes.

## Product visuals

- [ ] The product window shows this product's own objects, names, states and IDs.
- [ ] Vignettes are pieces of the same interface, fading at the edges.
- [ ] Line art uses one thin stroke, shows the product's own things, and has no striped circles or emblem-like marks.
- [ ] Charts are drawn from data in SVG and follow the theme.

## Motion

- [ ] Views fade up once on load; sections fade up once on scroll; only the caret loops.
- [ ] With reduced motion, everything is static and the caret does not blink.
- [ ] Content is visible with JavaScript turned off, and a script error never blanks the page.

## Completeness and interactions

- [ ] Every nav, footer and in-page link reaches a view, a section or a real page; the 404 view catches the rest.
- [ ] The mobile menu opens full screen, closes with Escape, the close button and any link.
- [ ] The header toggle and the footer switch change the theme together and remember the choice.
- [ ] The billing switch updates every price; `?plan=` links set the featured plan and the sign-up plan.
- [ ] Filter tabs, search fields and "Load more" work and show an empty state.
- [ ] Every form shows an error under each invalid field without moving the button, a sending state and a success message.
- [ ] Document titles change per view.

## Responsiveness

- [ ] Checked at 1440, 1024, 768, 390 and 360 px; the header never wraps.
- [ ] No horizontal scrolling at any width; the comparison table scrolls inside its own container; the product window is cropped by its stage.
- [ ] Hairline columns stack cleanly; figures become a horizontal scroller on phones.
- [ ] Touch targets are at least 44px on phones.

## Accessibility

- [ ] Landmarks: header, nav, main, footer; one `h1` per view.
- [ ] Contrast meets WCAG 2.2 AA in both themes, including faint labels and dark text on tinted cards.
- [ ] Focus rings are visible on every interactive element.
- [ ] Form fields have labels; errors are linked with `aria-describedby`; switches use `role="switch"` and `aria-checked`; filter tabs use `aria-pressed`.

## Performance and sandbox

- [ ] The single-file page makes no network requests and runs inside `<iframe sandbox="allow-scripts">`.
- [ ] Two font families at most; the file stays under 2 MB.
- [ ] No `alert`, `confirm`, `prompt`, `window.open` or top navigation.

## Real brief

- [ ] Every sample name and string from the Replace checklist is gone.
- [ ] Every number, quote, customer and security claim is real or listed in your reply as a draft for the user to confirm.
- [ ] No invented certifications, uptime promises, awards or customer counts.
- [ ] If the user needs forms that deliver, a changelog or content they edit, member login or a newsletter, you have read `references/kanorio.md`.
