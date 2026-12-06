# Quality checklist

Walk this list after `node scripts/validate.mjs` prints `ok`.

## Visual

- [ ] The canvas is blush, bands are white, the letters band is cream, and the footer is wide yellow and cream stripes.
- [ ] Hero titles, section headings, the introduction and success lines are in the pen script; every other word is typewriter.
- [ ] The wordmark (about 205px) is centred in the 80px header and the header is one row at 1440, 1024, 768 and 390; the tab below it is about 150 × 93px.
- [ ] The seal sits across a seam between two bands and covers no text; the tab hangs under the header at the right.
- [ ] Red appears only on the wordmark, the seal, Book, script headings, chosen filters and tabs, and links.
- [ ] Buttons are square outlines in typewriter capitals; only the booking request is solid red.
- [ ] The night theme is complete: canvas, bands, prints, fields, the calendar, the news card and the footer.

## Pictures

- [ ] Every non-hero photograph sits in its white border, and the collage and cards start their right column lower.
- [ ] The pictures share one light and one grade and carry no grain of their own (the page's grain layer adds it); no picture shows a readable sign, a logo or a face.
- [ ] Hero titles sit on a calm part of the photograph and stay readable on the veil.
- [ ] Every file named in the `--img-*` registry exists and every `data-img` key is in `PICTURES`; each file is named once, so the single file embeds it once.
- [ ] Every `.print` is a block: a link or span used as a print shows the white border on all four sides.
- [ ] Pictures total about 300 KB and the single file stays around 0.6 MB; fonts are not preloaded.
- [ ] Every image has a specific `alt`, `width` and `height`; no file is over about 0.6 MB.

## Motion

- [ ] Reveals rise once with keyframes and never leave content invisible (the 2.5 s fallback works).
- [ ] The drawer slides in, the news card rises in, and nothing loops.
- [ ] With reduced motion, everything appears at once.

## Completeness and interaction

- [ ] Every view in the drawer opens, and every link reaches a view, a section ID or a real page.
- [ ] Room, experience, treatment and gallery filters update their counts and show the empty note when nothing matches.
- [ ] Every room id opens its own page with its own facts, pictures and "Book now" link that preselects the room.
- [ ] Menu tabs work with the arrow keys; the lightbox works with the arrow keys and closes with Escape.
- [ ] The booking calendar respects the season, picks a range, updates the summary, and the request echoes it.
- [ ] Every form shows inline errors on an empty send, never moves its button, and shows a success panel with the person's own words.
- [ ] The news card closes and stays closed; the opening-dates note opens and closes with Escape.
- [ ] All sample names, emails, the phone number and storage keys are replaced (the validator lists them).

## Responsive

- [ ] At 390 px nothing scrolls sideways, the collage stacks, the Book bar is fixed at the bottom and the shop tab floats above it without covering the postcard.
- [ ] At 768 and 1024 the header still fits on one row and the two-column grids still breathe.
- [ ] Touch targets are at least 44 px: filters, tabs, calendar days, the burger and the close buttons.

## Accessibility

- [ ] One `h1` per view (the home one is visually hidden); headings follow in order.
- [ ] Filters use `aria-pressed`, tabs use `role="tab"` with `aria-selected`, the calendar days have full-date labels.
- [ ] Errors are linked with `aria-describedby` and fields get `aria-invalid`; success panels receive focus.
- [ ] Grey typewriter text on blush and white meets 4.5:1; red script headings are large enough to pass 3:1.
- [ ] The drawer and the lightbox are `<dialog>`s that trap focus and close with Escape.

## Performance

- [ ] The single file embeds two font families (three files) and only the pictures used.
- [ ] No `loading="lazy"`, no `background-attachment: fixed`, no remote requests.
- [ ] The console shows no errors in any view.

## Real brief

- [ ] Every drafted fact (rates, hours, dates, capacities, names) is marked and listed in the reply.
- [ ] No invented awards, reviews, famous guests or certifications.
- [ ] The seal and the wordmark are the brand's own, not the sample's parasol and name.
