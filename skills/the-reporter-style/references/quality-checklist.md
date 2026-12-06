# Quality checklist

Walk this list before handing over. `node scripts/validate.mjs <file>` must print `ok` first.

## Visual

- The page ground is light grey, cards and bands white, headlines dark grey serif; red appears only as marks (logo, pills, labels, chips, rules, chart bars).
- Every headline has a small red section label above it.
- Links inside articles and "More" links are bronze, never blue.
- The series page has the dark full-bleed hero, centred title with the short rule, folded-corner card, credits under a red rule and the brown chapters band.
- The story has the meta box with corner brackets and grey tags, the bold serif lede in a lighter grey than the dark sans body, the squiggle, a break-out figure with a side caption and the method box. Article body text is never serif.
- Radius 0 except pills and avatars; no shadows.
- The photo essay and the photography front are navy from header to footer; the carousel title card is translucent white.
- Dark theme: navy grounds, light text, lighter red for text, bronze still readable.

## Images

- Every picture is a documentary-style photograph or a stand-in from the template; charts are SVG symbols.
- No faces, logos or readable text in stand-ins; no picture refers to a real event.
- Heroes use the strongest pictures, at least 1600px wide.
- Every `images/` path exists, each path is written once, and every `<img>` has `width`, `height` and `alt`.
- Neighbouring cards do not share a picture or a tone.

## Motion

- Views rise in once; nothing moves inside the article column.
- No autoplay, parallax or scroll-linked effects.
- With reduced motion, nothing animates.

## Completeness and interaction

- Every link reaches a view, a band ID or a real page; every view opens from a deep link (`template.html#/author?id=…`) with nothing left over from another view.
- Category row, tab bar, menu drawer (Escape closes it), theme toggle, editor's pick arrows, photography carousel arrows, section tabs and pages, Load more, search tabs and live filter, journalist filter, text size, save, copy link, newsletter toggles.
- Support form: errors under each field for an empty or invalid submit, the button label follows Monthly / One-off and the amount, success state replaces the form.
- Newsletter form: invalid email shows an error, success replaces the form.
- The 404 view appears for unknown routes.

## Responsive

- 1440, 1024, 768 and 390 px: the header and category row never wrap (the row scrolls sideways), nothing scrolls sideways on the page.
- Under 760px the tab bar shows (the reading toolbar replaces it on stories), the support form comes before the explanations, the strip and the front-page bands scroll sideways, and the footer clears the bottom bar.
- Article titles fit on phones without breaking words; the article text stays at 18px on phones.

## Accessibility

- One `h1` per view; headings in order.
- Text contrast at least 4.5:1 in both themes, including red labels on navy in the photo essay.
- Every control is at least 44px tall, has a visible focus ring and a label; toggles use `aria-pressed`, the current page `aria-current`.
- Form errors are linked to their fields and focus moves to the first invalid field.

## Performance

- Single file around 0.6 MB with the fonts and pictures embedded.
- Two font files only (serif and sans); CJK fonts subset when used.
- No network requests, no `loading="lazy"`, no `background-attachment: fixed`.

## Real needs

- Every fact, number, name, award and quote comes from the brief or is a clearly marked placeholder listed in the reply.
- The ask names what a gift pays for; tax and payment wording is checked with the user.
- Newsletter and donation forms need a real backend before launch; say so.
