# Pre-delivery checklist

Walk this list after `node scripts/validate.mjs` prints `ok` and you have looked at the site in a browser at 1440, 1024, 768 and 390 px, in light and dark.

## Look and feel

- [ ] Every page starts with the red promotion bar and the white header with its orange wordmark; the home page has no visible slogan, only centered bold tabs over the giant search with its orange gradient rim.
- [ ] Below the hero the home page sits on one light gray band of white cards: the category list with "Popular picks" first, three highlight tiles with different reasons, the new-season panel, the freight strip and six product cards across at 1440.
- [ ] Headings are small and bold (20 to 24px, weight 700) everywhere except the about page; letter-spacing is normal.
- [ ] Orange leads the actions; blue appears only on "Verified", indigo only on the quote band and page, red only on the promotion bar and "Bulk deal", violet only on "Custom logo", green only on "Ready to ship" and the order protections.
- [ ] Product cards carry the tag line, a two-line title, the price range, "Min. order" with the sold count, the maker underlined and the trust line with the blue tick; results cards add two outlined ink pills.
- [ ] Main actions are flat orange pills, the order step red-orange, secondary actions outlined with a 1px ink border; the gradient appears only on search buttons.
- [ ] Cards, picture tiles and fields are 8px rounded, panels 12px, the big search 18px, options and thumbnails 6px; buttons and chips are full pills.
- [ ] Workshop rows sit white and borderless on a gray band, each with three products and a wide studio photo.
- [ ] Copy is practical and specific: numbers first, no exclamation marks, no "world-class", no lorem ipsum.

## Images

- [ ] Every product picture is a photograph with the same treatment: centered, on a light even ground, same light and scale per family; each colour option has its own photo.
- [ ] No photos of people, factories or places that are not the user's own; no other company's logos or packaging.
- [ ] Every image has `alt` (empty when a title next to it already names the product), `width` and `height`; every picture the user must supply is listed in your reply.

## Motion

- [ ] The tab underline grows under the chosen tab; the chosen price tier sets its range in bold as the quantity changes, and every tier price stays ink.
- [ ] The new-season panel rotates, pauses on hover and focus, and stays still with reduced motion; the dots always work.
- [ ] Entrances use keyframes; nothing depends on a transition from a class added at load.

## Completeness and interaction

- [ ] Every link goes to a view, a section or a real page; no `href="#"`.
- [ ] The theme toggle works and remembers the choice; the default follows the system.
- [ ] Each hero tab changes the search's placeholder and button, and lands in the right place (results, workshops, the quote request with the words filled in).
- [ ] Category fly-outs open on hover and keyboard focus at 1024px and up; "Categories" opens the mega menu with "Popular picks" filled in, and Escape closes it.
- [ ] Results: quick filter chips, category and maker filters, sort, the Workshops tab with its own filters, the empty state with its sourcing form, and `?q=`, `?cat=`, `?ws=`, `?ready=1` all work.
- [ ] Product page: thumbnails change the stage, colour options swap the photos, "Bulk order" and "Sample first" switch the panel, the stepper and the field respect the minimum order, the estimate and the chosen tier follow the quantity, "Send inquiry" and "Order a sample" land in the inquiry list.
- [ ] Inquiry list: quantities below the minimum are refused with a message, line estimates and the total update, lines can be removed, the empty state shows when the list is empty.
- [ ] Every form validates inline, shows a sending state and a success state, and runs from the submit button and the Enter key (sandboxed frames block native submission).
- [ ] Error messages appear in their reserved line: the submit button does not move when they show or clear.
- [ ] Content is readable with JavaScript off, and a script error removes the `js` class instead of blanking the page.
- [ ] Every view opens correctly from a fresh tab at its own address (`#/product?id=cup`, `#/about?section=workshops`), and "Previous page" on the 404 returns to the previous view.

## Responsive

- [ ] The header never wraps at 1440, 1024 and 768 px.
- [ ] At 390px the header link row runs to the screen edges and fades on the right; scrolled to the end, the last link sits fully clear of the fade, while a link in the row has keyboard focus the fade is off and the link scrolls fully into view, ring included; on touch sizes the row's links are 44px tall.
- [ ] Nothing scrolls sideways at 390px in a normal (not device-emulated) window: `document.documentElement.scrollWidth <= innerWidth` on every view.
- [ ] Product grids go to two columns on phones, the trade desk stacks into a two-column category list, three small tiles and the new-season panel, the promotion bar stays on one line, the product page stacks with the supplier card under the gallery, and the floating rail hides below 900px.

## Accessibility

- [ ] One `<h1>` per view; headings in order.
- [ ] Visible focus on every control: an orange-ink outline, white on the red promo bar and the orange band, the same ink on fields (never the bright orange); the big search shows a ring around the whole box.
- [ ] Icon buttons have labels; the inquiry list link says how many items it holds.
- [ ] Pressed and current states use `aria-pressed`, `aria-current` or real inputs.
- [ ] Text contrast is at least 4.5:1: white on flat orange and on the search gradient behind its label, muted gray, orange and blue text in both themes, text on the colour blocks of the about page.

## Performance

- [ ] One font file, preloaded; product photos as WebP at sensible sizes; the single-file delivery stays under a few megabytes.
- [ ] No outside requests: no CDNs, remote fonts, trackers or hotlinked product images.

## Real brief

- [ ] Every sample brand string is gone (`validate.mjs` checks the list in SKILL.md).
- [ ] Prices and tiers, minimum orders, lead times, sample prices, ratings, years in business, reply times, on-time shares, "Verified" ticks, freight rules and payment terms come from the user; anything drafted is listed in your reply as a placeholder to confirm.
- [ ] No invented certifications, audits, reviews, buyer counts or factory figures presented as real.
