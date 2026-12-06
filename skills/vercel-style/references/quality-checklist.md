# Pre-delivery checklist

Walk this list after `node scripts/validate.mjs` prints `ok` and you have looked at the site in a browser.

## Look and feel

- [ ] The light theme is a pale gray page with white cards, near-black text and black primary buttons; the dark theme is pure black with white primary buttons and hairline rings on cards.
- [ ] Marketing headlines are weight 400 to 450 with letter-spacing near -0.06em and no closing period; only docs and the sign-up heading use 600.
- [ ] No eyebrows above headlines; articles and stories have a gray breadcrumb instead.
- [ ] Every call-to-action in the page is a pill; header buttons are 32px with 6px corners; cards have 2px corners, windows and code 8px, docs cards 12px.
- [ ] The layout runs full width with 24px gutters; only articles and legal pages use a centered column.
- [ ] Color appears only in status dots, failed-run marks, code tokens, focus rings, the sign-up email link and the footer status line.
- [ ] No emoji, gradient text, gradient panes, glows, stock photos, 3D scenes or device mockups.
- [ ] Copy is plain and specific, free of hype words, exclamation marks, em dashes and lorem ipsum.

## Product screens and images

- [ ] The case-row windows and the bento slices use the brief's own objects, names, units and states.
- [ ] The hero mark is the user's mark, not a triangle or another company's shape.
- [ ] Every figure has a unit; columns of numbers use tabular figures.
- [ ] Each window and figure has `role="img"` with a description, and its inner markup is `aria-hidden`.
- [ ] Every raster image has `alt`, `width` and `height`.

## Motion

- [ ] The hero entrance plays once on load; nothing else animates in.
- [ ] With reduced motion, everything appears in place and still.
- [ ] Content is visible with JavaScript turned off, and a script error never leaves the page blank.

## Completeness and interactions

- [ ] Every nav, footer, card, list and arrow link reaches a view, a section or a real page; the 404 view catches the rest.
- [ ] The mobile menu opens full screen and closes with Escape, the close button and a link.
- [ ] The header toggle and the footer switch both change the theme and remember the choice; "System" clears it.
- [ ] The Products and Resources dropdowns open on click and close with Escape, a click outside, Tab past the last link and a link click.
- [ ] Code tabs and the product tour work with clicks and arrow keys; copy buttons and "Copy link" report when the frame blocks the clipboard.
- [ ] `?plan=` preselects the sign-up form and `?topic=` the contact form.
- [ ] Changelog and blog filters and the blog search update the list and the live count, and show the empty message when nothing matches.
- [ ] The pricing search filters comparison rows, hides empty groups and shows the empty message; the table head stays under the header while scrolling.
- [ ] Sign up: "Show other options" reveals the extra providers, "Continue with Email" opens the form and "Other options" returns; `?mode=login` switches the heading and the header button. The customer reel arrows and bar move together.
- [ ] The docs search filters the sidebar, `/` focuses it, and the sidebar collapses into a menu on phones.
- [ ] Every form shows an error under each invalid field without moving the submit button, a sending state and a success panel, also inside `<iframe sandbox="allow-scripts">` and with Enter.
- [ ] Document titles change per view.

## Responsiveness

- [ ] Checked at 1440, 1024, 768, 390 and 360 px.
- [ ] The header never wraps at 1440, 1024 or 768.
- [ ] No horizontal scrolling at any width (`scrollWidth <= innerWidth` in a normal 390px window); code and tables scroll inside their own frame.
- [ ] On phones the header keeps only the mark, the theme toggle and the menu button; the hero centers with the mark on top, one mono line and both pills full width, stacked; case rows put the text first, the bento and plans stack, the story table keeps the company, line and link, and the docs sidebar becomes a collapsed menu.
- [ ] Touch targets are at least 32px, and primary actions 36px or taller.

## Accessibility

- [ ] Landmarks: header, nav, main, footer; one `h1` per view.
- [ ] Text contrast meets WCAG 2.2 AA in both themes.
- [ ] Focus rings are visible on every interactive element in both themes.
- [ ] Tabs use `role="tablist"`, `aria-selected` and `aria-controls`; filters and the theme switch use `aria-pressed`; counts use `aria-live`.

## Performance and sandbox

- [ ] The single-file page makes no network requests and runs inside `<iframe sandbox="allow-scripts">`.
- [ ] Two font families with Latin subsets; the file stays under 2 MB.
- [ ] No `alert`, `confirm`, `prompt`, `window.open` or top navigation.

## Real brief

- [ ] Every sample string from the Replace checklist is gone, including names in the windows, tiles, code samples, the customers view, domains and environment variables.
- [ ] Every fact you drafted (prices, limits, stats, customer names, results, quotes, changelog entries) is listed in your reply for the user to confirm.
- [ ] Nothing claims certifications, uptime figures, customers or awards the user did not supply; the status line in the footer is removed unless a real status page exists.
- [ ] If the user needs forms that deliver, editable content, payments, member login or a newsletter, you have read `references/kanorio.md`.
