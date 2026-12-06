# Quality checklist

Walk this list before delivering.

## Visual
- [ ] Every page title is in the wide capitals, centred (the work title stretches edge to edge; case titles sit left at the smaller size).
- [ ] Section heads inside pages use the condensed capitals; nothing else uses the display face.
- [ ] Ink and paper tones follow the page type; the footer is pure black under both.
- [ ] No rounded corners, no card shadows, no accent colour in the interface.
- [ ] Captions sit under pictures in two lines, the second muted.
- [ ] The tiles are the only header; on home they float at the hero's middle, dock at the top on scroll and fold to the logo and menu tiles once the reel is gone.
- [ ] Every link cell, the menu tile and the theme tile pass a hit test (`document.elementFromPoint` at the centre and corners returns the element) at 1440 and 390, with the grid open and closed.

## Images
- [ ] Photo first: every work picture is a photograph or a photo-like still (no illustrations), each campaign with its own subject, light and colour, the subject in the centre third; no faces, logos or readable text.
- [ ] Case heroes and reel slides use only pictures that hold up at 1:1 (2400px source, or a checked crop with no blur or blocky geometry); weaker ones stay as cards.
- [ ] Each picture has `src` once; repeats use its `data-img` key, and the single file stays around 0.6 MB.
- [ ] Neighbouring cards do not share a tone (alternate warm and cool, light and dark).
- [ ] Portraits are all black and white and lit alike; office strips are greyscale.
- [ ] Every image has `alt`, `width` and `height`; no `loading="lazy"`.
- [ ] Every `images/` path the page references exists on disk (no 404s), and no picture work is left running in the background.

## Motion
- [ ] The hero crossfades slowly and pauses on focus; it does not run on other views.
- [ ] Hover zooms are small (3 to 5 percent) and only on pictures.
- [ ] With reduced motion nothing animates and the logo strip stands still.

## Completeness and interaction
- [ ] Every link goes to a view, a section ID or a real page; no `href="#"`.
- [ ] Menu opens and closes by the tile, the veil and Escape; focus moves into the grid.
- [ ] Filters combine, update the address, show "Service: Film" in the button, and the empty state offers a way back.
- [ ] Every route opens correctly as a fresh deep link, including `#/work?service=…`.
- [ ] Clocks show the right local times for the real offices.
- [ ] The form shows errors under each field without moving the button, and shows the success state with the sender's name.
- [ ] Both themes are complete; the toggle is remembered.

## Responsive
- [ ] At 1440, 1024 and 768 the tile row never wraps; at 390 the logo tile and the link grid fit, the wordmark tile is hidden, and the theme and close tiles sit below the row.
- [ ] The home statement and the office list stay inside 390 without sideways scrolling.
- [ ] Grids drop to one column (work, news, rooms) or two (clocks, perks) on phones; services become a sideways scroller with arrows.
- [ ] No sideways scrolling at 390 (long emails wrap).
- [ ] Titles fit on phones: check the longest single word at 38px.

## Accessibility
- [ ] One `h1` per view; headings in order.
- [ ] Visible focus on every control, including tiles (inset outline).
- [ ] Touch targets at least 44px: tiles, link cells, dots, arrows, plus buttons, bullet links.
- [ ] Muted grey still passes contrast on both tones.

## Performance
- [ ] Two font files only; images as SVG or compressed WebP.
- [ ] The single file runs offline in a sandboxed iframe.

## Real needs
- [ ] Only facts the user gave: clients, numbers, awards and people are real or clearly marked placeholders listed in the reply.
- [ ] Client work is shown with permission.
