# Pre-delivery checklist

Walk this list after `node scripts/validate.mjs` prints `ok` and you have looked at the site in a browser.

## Look and feel

- [ ] Pages are peach-cream in light and deep olive in dark; text and every border are olive ink (cream in dark), never black.
- [ ] Every headline is the condensed serif, tight and balanced; everything else is the typewriter face; labels and tags are small uppercase bold.
- [ ] Every filled pill has the 1px ink outline and the checkered shadow offset to the lower right; outline pills have no shadow; nothing has a blurred shadow.
- [ ] Sections are divided by dotted rules; tab bars, tiles and FAQ rows use solid 1px rules.
- [ ] Lime, sunflower and green blocks keep dark ink and a cream surface in both themes.
- [ ] The giant lowercase wordmark spans the footer width on every view without being cut off at the sides.
- [ ] Mascots are solid-ink drawings in the text colour with details cut out in the ground colour, and never cover copy, prices or buttons.
- [ ] The header stays on one line at 1440, 1024 and 768, and is transparent over the home photo until the page scrolls.

## Content

- [ ] The sample identity in the SKILL.md replace checklist is gone, along with every other sample product, recipe, review, stockist, fact, verb and the legal text.
- [ ] Prices, sizes, set contents and discounts agree between cards, the product view, the bag and the subscription total.
- [ ] Every drafted fact (prices, dates, origins, ratings, addresses, quotes) is listed in the final reply.
- [ ] No invented certifications, awards, health claims, press quotes or sustainability figures.
- [ ] Copy is dry, warm and specific; product names are plain nouns without quotes; buttons say what happens.

## Pictures

- [ ] One photographic language: packshots on one wall and ledge, a warm still life on wood, macro textures with depth of field; no flat illustration in a photo slot.
- [ ] Packshots in one range share scale, height, light and background.
- [ ] No real brands, packaging, logos, readable label text or faces unless the user supplied them.
- [ ] Every `<img>` has `width`, `height` and a fitting `alt`; each image file is written once and copies use `data-img` only; every referenced file exists.

## Interaction

- [ ] The Shop panel and the phone menu open and close with their buttons, Escape and any link; focus returns to the menu button.
- [ ] The bag drawer adds, counts, changes quantities and totals; it closes with Escape, the scrim and its button.
- [ ] `?c=` and the size chips filter the shop and the empty note appears when nothing matches.
- [ ] `?p=` fills the product view; size and quantity tiles update the total; thumbnails swap the main photo; folder tabs work with arrow keys.
- [ ] Subscription tabs, box counts and frequency update the price; the start pill adds the box to the bag.
- [ ] The colour swatches update the note card and its link; the verb picker swaps the how-to card's photo, text and link.
- [ ] Journal search and category pills filter the grid; `?r=` fills the recipe view; stockist search and area pills filter the list and dim the map pins.
- [ ] Every form shows inline errors without moving the submit button, focuses the first invalid field, and shows its success panel; it also works inside `<iframe sandbox="allow-scripts">`.
- [ ] The theme toggle switches both themes and remembers the choice; the system setting is followed on first visit.

## Accessibility and robustness

- [ ] One `<h1>` per view, headings in order, landmarks present, a skip link to the main content.
- [ ] Contrast holds in both themes, including small labels on lime, sunflower and green and white text over the photos.
- [ ] Touch targets are at least 44px on phones; focus rings are visible on cream, on colour blocks and in the lime menus.
- [ ] Without JavaScript all views stack, the product, recipe and FAQ content is readable, and nothing is hidden by `.reveal`.
- [ ] A script error never blanks the page; with reduced motion the ticker and marquee stop and every reveal is visible.
- [ ] Nothing scrolls sideways at 390px.
