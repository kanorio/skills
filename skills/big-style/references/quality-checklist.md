# Quality checklist

Walk this list after `node scripts/validate.mjs` prints `ok`.

## Visual

- [ ] The page is white (near-black in dark), every interface word is black or grey, and the only colour comes from the pictures and the blue site diagram.
- [ ] One face at regular weight everywhere, loaded as one 400 Latin file; only the outlined wordmark is heavier. No bold, no italic.
- [ ] The header is one row at 1440, 1024, 768 and 390: wordmark left, categories centred, search and theme right (filter icon on phones).
- [ ] The stream is one picture per row on the centre line, all the same width, with the caption hanging left: square, name, place.
- [ ] Every project has its own line mark in the black square: fine anti-aliased strokes and at most two solid planes, no pixel grid; none repeats or copies a real building's icon, a letter, a star, an ellipse or an arrow.
- [ ] Inner pages open on a huge uppercase title with plenty of white around it; the side index shows a small square on the current entry.
- [ ] No shadows, rounded corners, cards, frames or coloured buttons anywhere.
- [ ] The dark theme is complete: page, header, menu, filter sheet, squares (inverted), fields, tables, the diagram and the footer.

## Pictures

- [ ] The pictures share one light and one grade; finished work is photographed, unbuilt work is shown as model photographs; the big slots carry no people and any person elsewhere is under a fifteenth of the frame, far away or from behind; no faces, readable signs or logos.
- [ ] The reel hero is the best picture of the set, 1440 px wide, and holds up at full size (clean edges, no moiré, no smeared figures).
- [ ] Each file is named once (`data-pic` or a single reel `src`); every `data-img` key matches a `data-pic`, so the single file embeds each picture once.
- [ ] Every referenced image file exists in `images/`, and every placeholder is listed in the reply.
- [ ] Pictures total about 340 KB and the single file stays around 0.57 MB, never over 0.6 MB; the font is not preloaded.
- [ ] Every image has a specific `alt`, `width` and `height`.

## Motion

- [ ] Stream pictures fade in once with keyframes; accordions drop in; the plus turns into a cross.
- [ ] The wordmark becomes three bars on scroll, hover and focus, and the push menu slides the page aside and back.
- [ ] With reduced motion, everything appears at once and smooth scrolling is off.

## Completeness and interaction

- [ ] Every menu link opens its view, and the current one carries the dot.
- [ ] Every sorting word and second-row word filters the stream without a count line, the current one carries the dot, and the empty state appears when nothing matches.
- [ ] Search suggests words as you type, works with the arrow keys, Enter and Escape, ignores keys during IME composition, and opens `#/search/<words>`.
- [ ] Every project opens its own page with its facts, its pictures and a next link; Copy link confirms or falls back to a message.
- [ ] The journal side index filters by year, Read more opens in place with `aria-expanded`, and every journal title opens its entry.
- [ ] The studios filter shows one discipline across every studio and every bio opens; the roles filters show an empty state with a reset.
- [ ] A role link fills the form's role and moves to it; an empty send shows inline errors, never moves the button, and a valid send shows the success panel with the person's first name.
- [ ] Every deep link and the back button land on the right view.
- [ ] All sample names, addresses, emails, the phone number and the storage key are replaced (the validator lists them).

## Responsive

- [ ] At 390 px nothing scrolls sideways; stream pictures come first with the caption below; the reel stacks; titles fit.
- [ ] The filter sheet opens from the funnel icon, holds search and every sorting word, and closes on a choice.
- [ ] At 768 and 1024 the sorting words still fit on one row, or move into the sheet below 900 px.
- [ ] Touch targets are at least 44 px: the mark, the theme and filter buttons, Read more, accordions and form controls.

## Accessibility

- [ ] One `h1` per view (the stream's is visually hidden but rewritten for filters); headings follow in order.
- [ ] The mark has `aria-expanded` and `aria-controls`; the current menu, category and side links carry `aria-current`.
- [ ] Search is a combobox with `aria-expanded`, `aria-controls` and `aria-activedescendant`; the suggestions are a listbox.
- [ ] Errors are linked with `aria-describedby` and fields get `aria-invalid`; the success panel receives focus.
- [ ] Grey text (`--muted`) on white and on near-black meets 4.5:1; the reel is focusable and scrolls with the arrow keys.
- [ ] The filter sheet is a `<dialog>` that traps focus and closes with Escape.

## Performance

- [ ] The single file embeds one font file and only the pictures used.
- [ ] No `loading="lazy"`, no `background-attachment: fixed`, no remote requests.
- [ ] The console shows no errors in any view.

## Real brief

- [ ] Every drafted fact (clients, years, sizes, statuses, names) is marked and listed in the reply.
- [ ] No invented awards, press quotes, certifications or carbon figures.
- [ ] The wordmark, the favicon and every project mark are the practice's own, not the sample's.
