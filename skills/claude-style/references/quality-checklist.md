# Pre-delivery checklist

Walk this list after `node scripts/validate.mjs` prints `ok` and you have looked at the site in a browser.

## Look and feel

- [ ] The page is warm paper with near-black ink in light, and warm charcoal with paper text in dark; the page is never pure white, cards may be.
- [ ] Display, H1 to H4, plan names and quotes are the serif at weight 500 with normal letter-spacing (about 72, 64, 52, 32 and 20px at 1440); body, leads, prices, labels and articles are the sans.
- [ ] Section heads are centered under a 92px hand-drawn sketch object, a different one for each section; inner pages start with the breadcrumb bar and its Explore drop-down.
- [ ] Buttons are compact (40px, 8px radius): ink primary, soft gray or hairline secondary; terracotta fills only the small send button; links, list markers and quote marks are ink or gray.
- [ ] The product appears in light and dark windows on muted contour tiles, at least once on home and three times on the product page.
- [ ] Tile illustrations share one hand (1.7 ink line, flat peach fill, one terracotta detail at most); section and plan icons are sketch objects (`.sk`, wavering 1.8 line, oat-gray fill), never UI glyphs, and the plan set grows from plan to plan.
- [ ] Labels and meta are small sans in sentence case; monospace appears only inside windows and format chips.
- [ ] No emoji, starbursts, sparkles, chat bubbles, robots, gradients, glass effects, hot-linked stock photos or laptop mockups.
- [ ] The near-black closing band and footer close every page, with the ask field and its send button.
- [ ] Copy is warm and specific, free of hype words, exclamation marks, em dashes and lorem ipsum.

## Product windows and illustrations

- [ ] Every window uses the brief's own objects, names and states, in four rows or fewer.
- [ ] Each tile with a card has `role="img"` and an `aria-label` that describes it.
- [ ] Text inside every window keeps its own colors in both themes (check each tab, not only the first): page rules that mute paragraphs are scoped to the page copy (`.show > div > p`), never `.section p`.
- [ ] In the hero and the trio the tile crops the window on the right and bottom, and the note never covers the window's text at 1440, 1024 or 390 px.
- [ ] Tile colors vary side by side, and no body text sits directly on a tile (a large name or the statement band is fine).
- [ ] New illustrations follow the recipe in `images.md` and live in the sprite as symbols.
- [ ] Every raster image has `alt`, `width` and `height`.

## Motion

- [ ] The hero entrance plays once on load; reveals rise once as sections enter; theme bars grow once.
- [ ] The caret is the only loop, and it stops with reduced motion; the floating news card pops in once.
- [ ] With reduced motion, everything appears in place and still.
- [ ] Content is visible with JavaScript turned off.

## Completeness and interactions

- [ ] Every nav, footer, card and arrow link reaches a view, a section or a real page; the 404 view catches the rest.
- [ ] The menu opens inside the header, closes with Escape, the button and a link, and its button label changes.
- [ ] The theme toggle works and remembers the choice; the system setting is the default.
- [ ] Showcase tabs work with clicks and arrow keys.
- [ ] The billing switch updates prices and billing lines; plan buttons carry `?plan=` into the form.
- [ ] Journal kind filters and search filter the cards, the count updates, the empty message appears, and `?kind=` preselects a kind; home and the article show copies of the journal cards, home shows a copy of the plans.
- [ ] Sector and plan filters and search narrow the stories, the count updates, the grid or list switch works, and `?sector=` preselects a sector; the case study shows copies of other stories.
- [ ] The floating news card closes and stays closed.
- [ ] Copy link reports success, or says the frame blocked it.
- [ ] Every form (sign-in, digest, newsletter, ask, waitlist) shows an error under each invalid field without moving the submit button and a success panel, also inside `<iframe sandbox="allow-scripts">` and with Enter.
- [ ] Document titles change per view.

## Responsiveness

- [ ] Checked at 1440, 1024, 768, 390 and 360 px; the header stays on one line at every width.
- [ ] No horizontal scrolling at any width (`scrollWidth <= innerWidth` in a normal 390px window); the comparison table and code scroll inside their own frame.
- [ ] Side columns (filters, table of contents, mini card) move above or below the content under 900px; the workspace window drops its side panes on phones; the floating news card hides under 900px.
- [ ] Touch targets are at least 44px.

## Accessibility

- [ ] Landmarks: header, nav, main, footer; one `h1` per view.
- [ ] Text contrast meets WCAG 2.2 AA in both themes, including muted text on the oat band, fine meta text, and muted text inside windows.
- [ ] Focus rings are visible on every interactive element, on paper, on tiles and in the ink footer.
- [ ] Tabs use `role="tablist"`, `aria-selected` and `aria-controls`; chips and the billing switch use `aria-pressed`; counts use `aria-live`; the menu button uses `aria-expanded`.

## Performance and sandbox

- [ ] The single-file page makes no network requests and runs inside `<iframe sandbox="allow-scripts">`.
- [ ] Two font families with Latin subsets and the system monospace; the file stays under 2 MB.
- [ ] No `alert`, `confirm`, `prompt`, `window.open`, top navigation, fixed bars (the one dismissible news card excepted) or lazy-loaded images.

## Real brief

- [ ] Every sample string from the Replace checklist is gone, including names inside windows, comments, cover cards and the case study.
- [ ] Every fact you drafted (prices, customers, quotes, results, team, storage and privacy promises) is listed in your reply for the user to confirm.
- [ ] Nothing claims certifications, audits, awards, research findings or customers the user did not supply.
- [ ] If the user needs forms that deliver, editable content, payments, member login, courses or a newsletter, you have read `references/kanorio.md`.
