# Pre-delivery checklist

Walk this list after `node scripts/validate.mjs` prints `ok` and you have looked at the site in a browser, in dark and light.

## Look and feel

- [ ] Dark by default on a neutral near-black; the light theme is complete behind the toggle (wall veil, arc haze, reason cards, curved screens, FAQ and footer all switch).
- [ ] Sign-up steps, help, journal and legal pages are white paper in both themes, with the white header and, for the flow and help, the light grey footer.
- [ ] The home page keeps the poster wall, the centered headline with the email start, the arc with its indigo haze, the numbered posters, the reason cards and the flat FAQ bars; its header has no nav, only the wordmark, the Browse box, the theme toggle and a small red Sign In.
- [ ] Catalog and title pages open with a curved screen whose lower edge bows upward, with a pill email field and a red Join Now pill, over an ambient glow from the artwork; a docked Join Now pill appears only after the screen's form has scrolled away.
- [ ] Rank numbers are heavy outlined digits, not condensed; posters carry captions under them; badges are red.
- [ ] The condensed face is used only for the wordmark, title treatments and journal headlines.
- [ ] Red appears on start actions, badges, check marks, step rings, kickers and the arc rim; pages stay neutral, color lives in cards, banners and artwork.
- [ ] Rectangular 4px buttons on the landing, forms and flow; pills for Join Now, inner-page Sign In, selects, chips and the section nav.
- [ ] One H1 per view; landing section titles at 24px/600, inner rows at 32px/700, form titles at 32px/700; buttons and card titles at 600.
- [ ] Buttons, nav and section titles in Title Case; headlines, form titles, FAQ questions and body in sentence case.
- [ ] Copy is short and plain, with no hype words, exclamation marks, emoji or lorem ipsum.

## Images

- [ ] Each title has one picture used consistently in every slot (wall, poster, screen, dialog, thumbnails, player, journal).
- [ ] Subjects sit in the central third; nothing important is cropped away in 2:3 posters or zoomed thumbnails.
- [ ] No posters, stills, logos or lettering from real films, studios or services the user does not own.
- [ ] Every image has `alt`, `width` and `height`; decorative copies have `alt=""`.

## Motion

- [ ] Posters and thumbnails zoom slightly on hover and focus; row arrows appear only when there is more to scroll.
- [ ] The wall drifts slowly and the title artwork pushes in with a working pause button; with reduced motion nothing moves.
- [ ] Content is readable with JavaScript turned off, and a script error does not blank the page.

## Completeness and interactions

- [ ] Every header, menu, row title, poster, footer and button link reaches a view, a section or a real page; unknown routes show the 404 view.
- [ ] Every email start validates and carries the email to the join step.
- [ ] Numbered posters open the preview dialog; Escape, the X and a click outside close it; its link opens the title page.
- [ ] The title page fills from the catalog: section nav, info card, extras, episodes with the season picker (hidden for films and single seasons), details, More like this; episode and extra cards open the player.
- [ ] The player plays, pauses, seeks 10 seconds, scrubs, and links to the next episode and back to the title.
- [ ] Catalog chips, topic, search, sort, the count and the empty state work and follow their URL parameters; header search opens the catalog filtered.
- [ ] Plan cards select, Next carries the plan to join, and join preselects it.
- [ ] Sign in asks for the email first, then the password.
- [ ] Help search filters the questions; topic links open their answers; the contact form preselects its topic from the URL.
- [ ] Every form shows an error under each invalid field, a busy state and a success state, works with the button and with Enter inside a sandboxed frame, and errors never move the submit button.
- [ ] The theme toggle works and is remembered; the Browse menu closes on a link, a click outside and Escape; the Up next card closes.

## Responsive

- [ ] At 1440, 1024 and 768 the header stays on one line.
- [ ] At 390 nothing scrolls sideways (`document.documentElement.scrollWidth <= innerWidth`), email starts stack, catalog screens run edge to edge with centered content, a title's preview sits in a 16:9 rounded frame above its centered title and form, rows show a partial third poster, the catalog is two columns and only the chosen plan shows its rows.
- [ ] Row arrows appear only on devices that hover; rows still scroll by touch.

## Accessibility

- [ ] Focus is visible on every control, including posters and pills.
- [ ] The dialog is a real `<dialog>` opened with `showModal()` and labelled by the title.
- [ ] Icon-only buttons have labels ("Pause the preview", "Turn sound on", "Close").
- [ ] Text on the red, on pills and on artwork gradients meets 4.5:1 (3:1 for the large title treatments).

## Performance

- [ ] The page makes no network requests; fonts and images are embedded by `scripts/inline.mjs` for single-file delivery.
- [ ] No `loading="lazy"` on images a full-page screenshot or print needs; key art files stay small (SVG under 3 KB, photos as WebP under 200 KB).

## Real brief

- [ ] Titles, episode names, lengths, ratings, prices and credits come from the user; everything drafted is listed in your reply as a placeholder.
- [ ] Rank numbers, "Trending" and "New" labels appear only with real data; otherwise the numbered row becomes an ordered path ("Start here") or a plain poster row.
- [ ] Every sample string from the Replace checklist is gone.
