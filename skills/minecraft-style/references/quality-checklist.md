# Pre-delivery checklist

Walk this list after `node scripts/validate.mjs` prints `ok` and you have looked at the site in a browser.

## Look and feel

- [ ] The dark theme is a warm near-black, not blue-black or pure black; the header is translucent with a light blur and the footer is the darkest surface.
- [ ] Every display headline is Pixelify Sans 700 in capitals, with section headlines about 40px tall in capitals at 1440; news card titles, small pixel titles, tags and prices use Pixelify Sans at lighter weights; body, nav, labels and buttons use Nunito Sans.
- [ ] Nothing is rounded: buttons, cards, fields, chips, pictures and panels are square, and the hero caption and menu button use the stepped notch.
- [ ] Every main action is a bevelled green button with the pixel chevron; no section uses more than two button colours.
- [ ] Bright bands (paper, green, brown, blue, mauve, night, black) interrupt the dark page, and each one that follows a different colour starts with pixel steps in the colour above.
- [ ] Home keeps at least five signatures: the carousel hero with the notched caption, game cards, dark news cards with coloured tags, the market strip or shelves, a colour band with steps, the back-to-top square.
- [ ] Copy is short and concrete, headlines are short images, buttons start with a verb, and there is no lorem ipsum.

## Pictures

- [ ] Every picture is pixel art scaled with hard edges; none is blurry, smoothed, photographic or painted.
- [ ] The subject of each hero picture stays visible beside the caption panel at 1440 and above it at 390.
- [ ] Every image has `alt`, `width` and `height`; decorative thumbnails use `alt=""`.
- [ ] Every image file the page references exists; no picture work was left to a background job.
- [ ] No characters, creatures, blocks, items, worlds, logos or screenshots from existing games; every remaining placeholder is listed in your reply.

## Motion

- [ ] The carousel advances every 7 seconds, stops with the pause button, and does not autoplay with reduced motion.
- [ ] Buttons press down one pixel; cards change their frame on hover; nothing zooms or floats.
- [ ] With `prefers-reduced-motion: reduce`, nothing animates and the shelves jump instead of scrolling smoothly.

## Interaction

- [ ] Theme toggle works in the header and the slide-in menu, and both themes are complete (bands, cards, fields, toast, success panels).
- [ ] Dropdowns close on Escape and when a link is chosen; the slide-in menu moves focus to its close button and closes on Escape, the close button and a click outside.
- [ ] Market search, category chips and sort update the count and the grid, with an empty state; item thumbnails and "Show more" work.
- [ ] News filters, sort and pager work; the monthly and yearly switch changes every plan price; tutorial tabs and year buttons swap their panels.
- [ ] Every form shows errors under its fields without moving the button, shows "Sending…", then a focused success panel; it runs from the button's click and from Enter.
- [ ] Every link reaches a view, a section ID or a real page; the 404 view catches unknown routes.

## Layout and access

- [ ] At 1440, 1024, 768 and 390 px wide the header stays on one line (the menu button replaces the nav below 1180px) and nothing scrolls sideways.
- [ ] Text on pictures sits on the caption panel, never directly on the art; gold text on light paper uses `--tint-gold`.
- [ ] Focus rings are visible on every control; tap targets are at least 44px.
- [ ] Without JavaScript every view shows one after another with the first hero slide and the static cards.
- [ ] The page title, description and Open Graph tags describe the user's brand.
