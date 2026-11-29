# Pre-delivery checklist

Walk this list after `node scripts/validate.mjs` prints `ok` and you have looked at the site in a browser.

## Look and feel

- [ ] The home hero has the ribbon at the top right, running behind the header; other views have at most one ribbon, and none sits behind a paragraph or a form field.
- [ ] Display, H1 and H2 use the light weight at 48, 44 and 32px on desktop; two-tone headlines split at a sentence boundary.
- [ ] The hairline rails run down the frame edges on desktop, sections are separated by hairlines and dividers inside them are dashed.
- [ ] Every inner page starts with the sub-navigation row; stats, dates and categories carry the indigo accent bar.
- [ ] Buttons are 4px with a 48px height (40px in the header); secondary buttons are transparent with a lavender border.
- [ ] Tiles have the square expand button; accordions and FAQs end in the square plus.
- [ ] The home page has the numbers band and the developer band, both navy in light and dark.
- [ ] Every call to action that leads somewhere has the hover arrow.
- [ ] No emoji, card-network or bank logos, security seals, stock photos, 3D coins or neon effects.
- [ ] Copy is calm and specific, free of hype words, exclamation marks, em dashes and lorem ipsum.

## Interface cards, gradients and images

- [ ] The bento art, the browser frame and the product rows use the brief's own objects, amounts and states.
- [ ] Every amount has a currency and uses tabular figures; columns of numbers line up.
- [ ] Each card composition has a description (`role="img"` and `aria-label`) or is hidden from assistive technology because its title says it.
- [ ] Story tiles side by side use different gradients; customer names on them are real text.
- [ ] Every raster image has `alt`, `width` and `height`.

## Motion

- [ ] The first screen rises once on load; reveals rise once as sections enter.
- [ ] The ribbon drift is the only loop, and it stops with reduced motion, together with the ticker count.
- [ ] With reduced motion, everything appears in place and still.
- [ ] Content is visible with JavaScript turned off, and a script error does not blank the page.

## Completeness and interactions

- [ ] Every nav, sub-navigation, footer, tile, card and arrow link reaches a view, a section or a real page; the 404 view catches the rest.
- [ ] The Products menu opens on hover and click and closes with Escape, a click outside and a link.
- [ ] The full-screen menu opens, closes with Escape, the close button and a link, and keeps focus inside.
- [ ] The theme toggle works and remembers the choice; the system setting is the default.
- [ ] Code tabs work with clicks and arrow keys; copy reports when the frame blocks the clipboard.
- [ ] The pricing section links scroll to their sections, and the product list follows the rate card in view; `?plan=` preselects the sign-up form.
- [ ] Industry and category pills filter stories and posts, the counts update, and `?industry=` and `?cat=` preselect a pill.
- [ ] The docs search filters quick starts and guides and shows the empty message when nothing matches.
- [ ] Contact sales moves through its three steps with Continue, Back and Enter, checking only the current step; `?topic=` preselects the interest.
- [ ] Every form shows an error under each invalid field without moving the buttons, a sending state and a success panel, also inside `<iframe sandbox="allow-scripts">` and with Enter.
- [ ] Document titles change per view.

## Responsiveness

- [ ] Checked at 1440, 1024, 768, 390 and 360 px; the header never wraps.
- [ ] No horizontal scrolling at any width (`scrollWidth <= innerWidth` in a normal 390px window); code, tables, the logo row and the sub-navigation scroll inside their own frame.
- [ ] On phones the ribbon stays in the top right corner, the hero shows the first sentence and full-width buttons, and tiles drop to one column.
- [ ] Touch targets are at least 44px.

## Accessibility

- [ ] Landmarks: header, nav, main, footer; one `h1` per view.
- [ ] Text contrast meets WCAG 2.2 AA in both themes, including slate headline tones, muted captions and text on the navy bands and story tiles.
- [ ] Focus rings are visible on every interactive element, including on the navy bands and the ribbon.
- [ ] Tabs use `role="tablist"`, `aria-selected` and `aria-controls`; filters use `aria-pressed`; the Products button uses `aria-expanded`; live counts use `aria-live`; the current step has `aria-current="step"`.

## Performance and sandbox

- [ ] The single-file page makes no network requests and runs inside `<iframe sandbox="allow-scripts">`.
- [ ] Two font families with Latin subsets; the file stays under 2 MB.
