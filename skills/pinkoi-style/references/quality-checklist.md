# Quality checklist

Walk this before handing over. Every line is a yes or a fix.

## Visual

- [ ] Product photos, cards, tags and grid panels have square corners; buttons and inputs are 4 px.
- [ ] Tags sit flush in the photo's top-left corner, side by side, with no gap and no radius.
- [ ] Prices are bold blue; old prices are struck in faint grey beside them.
- [ ] Coral appears only on buying actions, the discount tag, stars, selected pills and the first category with its dot.
- [ ] Follow, Read the story, Apply and Subscribe are filled blue; secondary actions are grey-outlined.
- [ ] Section heads are 20 px over 14 px card titles; no oversized headings on shopping pages.
- [ ] The header row and the centred category row match the template at 1440, 1024 and 768 (no wrapping above 640 px).

## Images

- [ ] Every product has one square daylight photo; no text baked into pictures.
- [ ] Every `<img>` has `alt`, `width` and `height`; decorative duplicates use `alt=""`.
- [ ] Every `images/` path in the page and in `IMAGES` exists; each path is written once.
- [ ] Stand-in pictures are listed in the reply for the business to replace.

## Motion

- [ ] Nothing animates on its own; hover zoom, switch slides and view fades only.
- [ ] `prefers-reduced-motion` removes every transition and animation.

## Completeness and interaction

- [ ] Every view opens directly from its deep link (`template.html#/product?id=…`) with nothing from another view showing.
- [ ] Search, filters, sort, page numbers, empty state and Clear filters work together.
- [ ] Add to cart updates the badge and the cart; quantities, removal, shipping per seller and the discount code add up.
- [ ] Saves, follow, tabs, pagers, pills, gift ideas and the FAQ search respond; on phones the filters close with Show N pieces.
- [ ] Every form shows inline errors without moving the button, a sending state and a success state.
- [ ] Every link reaches a view, a section ID or a real page; no `href="#"`.

## Responsive

- [ ] 1440, 1024, 768 and 390 px: no sideways scrolling (`document.documentElement.scrollWidth <= innerWidth`).
- [ ] Grids step 6 → 4 → 3 → 2; the filter rail folds behind a Filters button under 768 px.
- [ ] The product page shows the fixed buy bar under 768 px and the footer clears it.

## Accessibility

- [ ] One `<h1>` per view; headings in order.
- [ ] Visible focus on every control; touch targets at least 36 px, 44 px where space allows.
- [ ] Icon-only buttons have labels; toggles expose `aria-pressed` or `aria-selected`.
- [ ] Text contrast holds in both themes; white text on coral stays at 14 px or larger and weight 500.

## Performance

- [ ] One font file, loaded with `font-display: swap`; no external requests.
- [ ] Pictures are WebP at the sizes in `images.md`; the single file stays near 0.6 MB.

## Real needs

- [ ] Ratings, review counts, cart counts, sold counts, reply rates, shipping times and discounts are real or listed as placeholders.
- [ ] Seller names and photos are the user's own, used with permission.
- [ ] Cart, saves, accounts and forms say plainly what still needs a backend.
