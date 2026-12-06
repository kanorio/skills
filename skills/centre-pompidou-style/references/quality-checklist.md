# Quality checklist

Walk this list before delivering.

## Visual
- [ ] One family everywhere: titles at 72% width, text at 78%; no second typeface, no capitals except the plan blocks.
- [ ] The header has no bar: transparent and white on photographs, on the page colour elsewhere, links in two right-aligned rows beside the theme toggle.
- [ ] Hero and page-head titles are centred on their photograph; list pages have left-aligned titles.
- [ ] Buttons are square: blue with white text, or white with blue text on photographs and dark bands.
- [ ] Tall cards and event pictures round only the bottom-right corner; every other corner on the page is square (pills excepted).
- [ ] Every card on a picture carries a white location pill; chips are outline boxes that fill black when pressed.
- [ ] Section titles have the black square between two words and a rule only as wide as the words.
- [ ] Detail pages end in bands (grey, blue, yellow, black or charcoal) and the black footer.

## Images
- [ ] Every picture is a photograph or a flat artwork reproduction; no illustrations in picture slots.
- [ ] People only from behind, in silhouette or far away; no faces, logos, readable signage, real buildings or real artworks unless supplied with permission.
- [ ] The hero and the article head use only pictures that hold up at full width (1600 to 2400px source, a checked 1:1 crop); weaker ones stay as cards.
- [ ] Neighbouring cards do not share a tone.
- [ ] Each picture has `src` once; repeats use its `data-img` key, script-only pictures sit in `IMAGES`, and the single file stays around 0.6 MB.
- [ ] Every image has `alt`, `width` and `height`; no `loading="lazy"`.
- [ ] Every `images/` path the page references exists on disk, and no picture work is left running in the background.

## Motion
- [ ] The venue ticker steps, never slides, and stops on its first line with reduced motion.
- [ ] Hover zooms stay at 3 percent and only on pictures.
- [ ] With reduced motion nothing animates and in-page scrolling is instant.

## Completeness and interaction
- [ ] Every link goes to a view, a section ID or a real page; no `href="#"`.
- [ ] Dropdowns close on a second click, a click outside and Escape; the phone menu closes on Escape and returns focus.
- [ ] Venue chips, calendar filters, collection tabs, filters, sort, the grid or list switch and journal topics all work; empty results say so and offer Reset.
- [ ] Every route opens correctly as a fresh deep link, including `#/exhibition?id=…`, `#/calendar?type=…` and `#/venues?at=…`.
- [ ] Every exhibition and event shows dates, venue, hours and price before its description.
- [ ] Forms show errors under each field without moving the button, and show the success state with focus on it.
- [ ] Both themes are complete; the toggle is remembered.

## Responsive
- [ ] At 1440 and 1024 the header links stay on two rows; below 860 they move into the menu.
- [ ] At 390: tall cards stack, rails scroll sideways inside their row, the mosaic becomes one row that scrolls sideways, detail pages stack text, side box and then the left picture, and nothing scrolls the page sideways.
- [ ] Titles fit on phones: check the longest word of the longest title at 38px.
- [ ] The section bar scrolls sideways on phones instead of wrapping.

## Accessibility
- [ ] One `h1` per view; headings in order.
- [ ] Visible focus on every control.
- [ ] Touch targets at least 44px: icon buttons are 44px square; chips, tags and small buttons keep their size but extend their hit area with `::after`.
- [ ] White text on photographs keeps its veil or gradient; muted grey passes contrast on both themes.

## Performance
- [ ] One font file; images as compressed WebP or SVG.
- [ ] The single file runs offline in a sandboxed iframe.

## Real needs
- [ ] Only facts the user gave: dates, prices, hours, artists and works are real or clearly marked placeholders listed in the reply.
- [ ] Artworks are shown with the rights holder's permission.
