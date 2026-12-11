# Pre-delivery checklist

Walk this list after `node scripts/validate.mjs` prints `ok` and you have looked at the site in a browser at 1440, 768 and 390 wide, light and dark.

## Look and feel

- [ ] Every content view opens with a full-bleed picture whose bottom edge bows downward over a thin grey rim, with a white title of one to three words in widely spaced capitals at its centre (pale blue on technology, product and event pages).
- [ ] The header is white and thin, not sticky: the spaced serif wordmark on the left, four tracked capital groups on the right with small dropdowns.
- [ ] Headlines and paragraphs are Figtree weight 300, large and in ink; no bold headlines. Brygada 1918 appears only in the wordmark.
- [ ] The interface is white, pale warm grey and ink. The only colour comes from pictures, the blue links and the pale blue technology titles.
- [ ] Sections alternate white and grey bands; the footer is the grey band with four columns and a white legal strip below.
- [ ] Buttons are few (one per section at most), small, square, in tracked capitals. Only the large hero button has soft corners.
- [ ] Posters, banners, tiles and trailer frames are square-cornered; pictures beside text are rounded 20px; place pictures are circles.

## Pictures

- [ ] Every referenced picture file exists, and each file is embedded once (`src` on first use, `data-img` afterwards).
- [ ] All pictures share one language: soft 3D-animation stills, warm key light, gentle haze and grain. No characters, mascots, faces, logos or readable text inside pictures.
- [ ] Titles over pictures stay readable: the radial shade behind hero, tile and strip titles, the left shade behind banners and the careers composite, the bottom shade on posters. Check bright pictures (white walls, snow, sky) at 1440 and 390.
- [ ] A film page uses several camera positions and sketches, not one still cropped over and over.
- [ ] Remaining stand-ins and clay portraits are listed in your reply, slot by slot.

## Motion

- [ ] The hero picture fades in and its title rises on every view change, once; nothing else enters.
- [ ] Picture links lean in slightly on hover; dropdowns fade; nothing moves on scroll.
- [ ] With reduced motion, nothing animates and smooth scrolling is off.

## Completeness and interactions

- [ ] Every link goes somewhere: header groups and dropdown items, banners, tiles, posters, footer columns, legal links. Unknown routes show the 404.
- [ ] Film tabs filter the posters, update the count and the URL (`?kind=`); the back button restores them.
- [ ] Every film and short page fills its title, date, tagline, synopsis, clips, pictures, places and sketches from the data.
- [ ] Play buttons open the trailer dialog; Escape, the close button and a click on the backdrop close it, and focus returns.
- [ ] Position tabs filter the list and the count; each position opens and closes.
- [ ] Both forms validate on submit, show errors under the fields, move focus to the first error, then replace themselves with a success panel that echoes the name and can be reset.
- [ ] The theme toggle switches light and dark and remembers the choice; without a stored choice the page follows the system.

## Responsiveness

- [ ] At 390 wide: no sideways scroll, the hero arc is deeper and the title wraps to at most two lines, banners turn 16:9, tiles stack, posters go two across, split rows stack picture first, the footer columns become two.
- [ ] Below 900 wide the menu button opens a panel with every group and link; the header stays one line at every width.
- [ ] Touch targets (menu button, tabs, play buttons, accordion rows, form controls) are at least 44px tall.

## Accessibility

- [ ] One `h1` per view (the hero title, or a visually hidden one on home); headings follow in order.
- [ ] Text meets 4.5:1 contrast on its band in both themes; white titles on pictures carry their shadow or scrim.
- [ ] Focus is visible on every link, button, summary and field; the dropdowns open on keyboard focus.
- [ ] Tabs use `aria-pressed`; the counts are in a polite live region; form errors are tied to their fields with `aria-describedby` and `aria-invalid`.
- [ ] Pictures have `alt`, or `alt=""` when the link text already names them; clay portraits say whom they stand in for.

## Performance and sandbox

- [ ] The single file stays around 0.6 MB with fonts and pictures inlined; each source picture is under 300 KB.
- [ ] No external requests: fonts and pictures are local files, no analytics, no hotlinked media.
- [ ] A script error does not leave the page blank: every view stays readable without JavaScript.

## Real brief

- [ ] Every name in the replace checklist of `SKILL.md` is gone, including the theme storage key.
- [ ] Films, dates, people, places and numbers come from the user; nothing invented is presented as fact.
- [ ] Copy is plain and specific, in sentence case; hero titles are short labels.
