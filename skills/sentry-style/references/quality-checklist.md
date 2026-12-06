# Pre-delivery checklist

## Look and feel
- [ ] The canvas is violet with grain and sparse sparkles; white paper bands carry tabs, tables, articles and story lists.
- [ ] Every big title on the canvas has a white first line and a pink second line; paper titles are one colour.
- [ ] The home headline has exactly one tilted pink word.
- [ ] Controls are small uppercase bold; only display headlines are big.
- [ ] Primary buttons are white solid on violet and plum solid on paper; secondary buttons are gradient or plum outlines.
- [ ] Product panels have the lime frame (one or two with the pink-to-lime gradient) and a screen inside that is bigger than the frame and cropped by its edge; screens use mono rows.
- [ ] Dry-brush strokes spill past the plan cards on both sides, and lavender scrubs sit on two corners of the product hero screen.
- [ ] A squiggle divides the white feature rows, and the footer has the wave above its bottom row.
- [ ] Footer colour follows the page (`data-foot`).

## Images
- [ ] Mascots are shape-built, without outlines, in the lavender, pink, lime, orange and cream palette.
- [ ] No sample art, wordmarks or covers remain unless they suit the user's brand.
- [ ] Every image has alt text, width and height; decorative ones use `alt=""`.

## Motion
- [ ] Reveals use keyframes with the timed fallback; reduced motion stops the bob, caret and reveals.
- [ ] Nothing autoplays in reading views.

## Completeness and interactions
- [ ] Theme toggle, hype switch, dropdown, full-screen menu, tabs, clue rows, stack picker and copy buttons work.
- [ ] Billing switch and the estimate update prices; the carousel dots move.
- [ ] Every filter shows a count or result, combines with search, and has an empty state with a reset.
- [ ] Every form validates inline, keeps the submit button still, and ends in a success state.
- [ ] Every link reaches a view, a section ID or a real page; no `href="#"`.
- [ ] Every view opens correctly from a fresh tab at `#/<view>`.

## Responsiveness
- [ ] The header never wraps at 1440, 1024 and 768; below 1180 the MENU button takes over.
- [ ] At 390 nothing scrolls sideways (check `scrollWidth` without mobile emulation), grids stack, buttons are 44px high.
- [ ] Tables scroll inside their wrapper.

## Accessibility
- [ ] One H1 per view; headings in order.
- [ ] Focus rings are visible on violet and on paper.
- [ ] Switches use `role="switch"` and `aria-checked`; tabs use roles and arrow keys; chips use `aria-pressed`.
- [ ] Pink text on white is the deeper pink; body text contrast is at least 4.5:1 in both themes.

## Performance and sandbox
- [ ] One file after `scripts/inline.mjs`, no network requests, runs in `sandbox="allow-scripts"`.
- [ ] A script error before the first render removes the `js` class so every view shows.
- [ ] No `loading="lazy"`, no `background-attachment: fixed`.

## Real brief
- [ ] Every number, customer, quote, price, date and certification comes from the user or is a marked placeholder listed in the reply.
- [ ] The Replace checklist strings are gone and `node scripts/validate.mjs` prints `ok`.
