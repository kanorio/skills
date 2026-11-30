# Pre-delivery checklist

Walk this list after `node scripts/validate.mjs` prints `ok` and you have looked at the site in a browser.

## Look and feel

- [ ] The light theme is white with near-black text and one blue; the dark theme is near-black with near-white text and the same blue buttons.
- [ ] H1 and section heads are about 54px at weight 300; the home H1 is blue; mid headings and card titles are 400; no headline is bold, uppercase or tracked. Kickers are the only uppercase text.
- [ ] Buttons, cards and plans have 4px corners; tags are pills; fields, bars, bands and photo heroes are square.
- [ ] Cards are white with a light grey outline (or grey without one), no shadow, and each linked card has its arrow 16px from the bottom-right corner.
- [ ] Sections open with a split head (and a kicker on offering, pricing and industry pages); lists use a rule between rows.
- [ ] Blue does the actions and links; purple appears only on the featured plan, new or report tags and soft promo cards; red and green only in form states.
- [ ] The home page shows at least five signature elements: the blue light H1, arrow buttons, outlined cards with arrows, the masthead with its mega menu, link lists, the dark geometric feature, the assistant button.
- [ ] Inner pages use the right hero: dark photo for case study, about, events and contact; light hero with a picture for offering, pricing and industry; a section bar where the view belongs to a section; a grey next-step band before Stay connected.
- [ ] Copy is plain and specific, free of hype words, exclamation marks, em dashes and lorem ipsum.

## Pictures and geometric art

- [ ] Every stand-in picture in `images/` was replaced or is listed in the reply; dark heroes keep their left third dark enough for white text.
- [ ] The geometric blocks were recomposed for this brand: no two neighbours share a symbol or a colour pair, purple at most twice per block.
- [ ] Geometric blocks are `aria-hidden`; the feature card overlaps the panel's bottom-right corner without leaving slivers.
- [ ] Pictograms fit the brief's services and use the same 1.5px blue line.
- [ ] Every raster image has `alt`, `width` and `height`; photos are real and documentary, square when they bleed and 4px inside cards.
- [ ] Placeholder captions remain only where the user still owes a photo, and they are listed in the reply.

## Motion

- [ ] The hero entrance plays once on load; nothing else moves on its own, and the card pager moves only on its buttons.
- [ ] With reduced motion, everything appears in place and still.
- [ ] Content is visible with JavaScript turned off, including a summary card in each data-drawn list.

## Completeness and interaction

- [ ] Every view in the nav exists and every link reaches a view, a section ID or a real page; there is no `href="#"`.
- [ ] `?tab=` links open the right feature accordion; contained tabs and the mega menu categories switch by click and arrow keys.
- [ ] Catalog checkboxes, search and sort update the list, the live count and the empty state; Clear filters restores everything; `?ind=` and `?topic=` links preselect a filter.
- [ ] The mega menu opens from its button, closes with Escape, the scrim and any link; the assistant's questions open and close from the round button.
- [ ] Each form shows inline errors in a reserved line (the submit button does not move), focuses the first invalid field, and replaces itself with a success notice; Enter submits.
- [ ] Event Register buttons select the event in the form.
- [ ] The theme toggle works and is remembered; the menu panel opens, its chevron rows open sub-panels with a working Back row, and it closes with its button, Escape and when a link is chosen; footer groups fold into an accordion under 1056px.
- [ ] The data arrays (`CASES`, `POSTS`, `TEAM`, `ROLES`) and the filter checkboxes, counts and options use the same keys.

## Responsive

- [ ] At 1440, 1024, 768 and 390 px the header never wraps.
- [ ] Nothing scrolls sideways at 390 px; tables scroll inside their own wrapper.
- [ ] Cards in a row share one height; split heads stack under 800px; photo heroes put the text above the picture on phones; the catalog filters move above the results under 1056px.

## Accessibility

- [ ] One `<h1>` per view; headings in order; cards and rows have readable link text.
- [ ] Focus is visible on every control (2px inset ring); the skip link works.
- [ ] Tabs use `role="tablist"`, `role="tab"` and `role="tabpanel"` with `aria-selected`; filters are real checkboxes with labels; counts are `aria-live`; the mega menu button has `aria-expanded`.
- [ ] Text contrast meets WCAG AA in both themes, including grey eyebrows on grey cards and white text on photo heroes.

## Performance

- [ ] Two font files only; the variable Public Sans is preloaded.
- [ ] The finished single file is under 1 MB without photos.

## Real brief

- [ ] Every client, figure, price, quote, date and person comes from the user or is a marked placeholder listed in the reply.
- [ ] No invented testimonials, awards, certifications, partner logos or compliance badges.
- [ ] All sample strings from the Replace checklist in SKILL.md are gone.
