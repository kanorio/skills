# Pre-delivery checklist

Walk this list after `node scripts/validate.mjs` prints `ok` and after looking at the page at 1440, 1024, 768 and 390 px in both themes.

## Look and feel

- [ ] Pages are white or pale grey; text is soft charcoal, never pure black.
- [ ] The home hero is the pastel gradient with one handwritten name behind the product, a small centred headline and one link above it.
- [ ] Home sections after the hero are full-bleed scenes and rails, each with a small centred title and one link or a blue and a white pill; no boxed sections.
- [ ] Every button is a full pill or a circle, in the one bright blue (or white on pictures); there is one blue pill per scene at most.
- [ ] Cards and photographs have 20px corners, plan and info cards 12px, question tiles and spec cards 4px.
- [ ] The current sub-tab has the short cyan underline; the cyan-to-mint gradient appears only on the help header and the swap headline.
- [ ] Green appears only on swap pins and the network plus sign.
- [ ] Plan cards show a tinted head, a white body and a darker strip of the same tint.
- [ ] The footer is charcoal; other dark surfaces are only the scrolled header, the featured news panel, night scenes and the one charcoal band on the network page.
- [ ] The handwritten face appears only in hero names and the 404.

## Pictures

- [ ] Every scene shares one soft morning or evening grade.
- [ ] The top third of each scene banner is calm under its title.
- [ ] No logos, number plates, readable signs or posed faces.
- [ ] Every product in a row shares one angle (side view or three-quarter front), each model has its own body, colours come from data, and nothing traces a real model.
- [ ] Each model page has one watermark band with the name in pale script behind a centred title.
- [ ] Each image is embedded once (`data-key` and `data-img`) with real width, height and alt text.
- [ ] Every referenced file exists; missing pictures are neutral grey blocks with a caption, never broken images.

## Motion

- [ ] Views rise in on first paint and on every route change.
- [ ] The home header is transparent over the hero and turns solid after scrolling.
- [ ] Rails snap card by card, dots stretch on the current card, arrows dim at either end.
- [ ] With reduced motion, nothing animates, the counter stays still and scrolling is instant.

## Completeness and interaction

- [ ] Every header, drawer, rail, footer and in-page link reaches a view, a section or a real page; deep links such as `#/specs?m=…` and `#/ride?m=…` open with the right model chosen.
- [ ] Colour swatches change the product colour and name on the model page and the spec sheet.
- [ ] Payment and rider tabs switch the plan cards and answer to arrow keys; the estimator updates on every input.
- [ ] Without JavaScript, the line-ups, the model grid, the spec cards and the test-ride model picker are all in the markup.
- [ ] Offer, news and help filters show an empty state when nothing matches; "more" buttons reveal the rest and then hide.
- [ ] The map search lists results, filters hide pin types, pins open the popup, zoom works, and the popup closes with Escape and its button.
- [ ] The spec pill stays disabled until a card is picked, then scrolls to the sheet.
- [ ] Forms show floating errors under each field without moving the button, then a success panel that takes focus.
- [ ] The theme toggle switches every surface and remembers the choice.

## Responsive

- [ ] The header never wraps at 1440, 1024 or 768; below 980px the group links move into the drawer.
- [ ] The hero tag never touches the vehicle, the headline or the handwritten name at window heights from 800 to 1100.
- [ ] At 390 the hero headline, handwritten name and product do not overlap; promo tiles, plans, news and spec cards stack; rails scroll inside themselves.
- [ ] Map cards stay inside the map on phones; footer columns fold into accordions.
- [ ] The price bar on the model page stops above the footer and never covers links.
- [ ] Nothing scrolls sideways at any width.

## Accessibility

- [ ] One `h1` per view; headings in order.
- [ ] Text on pictures passes 4.5:1 thanks to the scrim; blue pills pass 4.5:1 with white text in both themes.
- [ ] Every control has a visible focus ring, a label and at least a 44px target.
- [ ] Tabs use `role="tablist"`, `aria-selected` and arrow keys; chips and filters use `aria-pressed`; the current sub-tab uses `aria-current`.
- [ ] Rails are focusable and labelled as scrolling sideways.

## Performance

- [ ] One self-contained file, fonts and pictures inlined, each picture once.
- [ ] Two font files only; no remote requests; no `loading="lazy"`.

## Real brief

- [ ] Every sample name in the Replace checklist is gone, including the model names, towns and phone number.
- [ ] Prices, ranges, speeds, plan terms, opening hours and network figures are the user's or clearly marked as samples, and listed in the reply.
- [ ] No invented awards, ratings, emissions figures, reviews, partnerships or press quotes.
- [ ] `DESIGN.md` is copied, renamed to the user's brand and matches the final colours and fonts.
