# Pre-delivery checklist

Walk this list after `node scripts/validate.mjs` prints `ok` and you have looked at the site in a browser, in light and dark.

## Look and feel

- [ ] Soft white page by default (following the system until the visitor chooses); the dark theme is complete: panels, cards, form, table, footer and the band all switch.
- [ ] The home page keeps the eyebrow-and-headline hero, the rounded video stage with its player bar, cyan arrow buttons and at least two of: the grey panels, the dark band of player cards, the audience list with the quote, the curated grid.
- [ ] One cyan button leads each area; secondary actions are grey, ink or a bold text link on light, white or glass on dark, all solid and ending in the arrow. No outline buttons.
- [ ] Cyan is never used for body text, borders or large fills; inline links use `--link`. Violet appears only on the recommended plan (and at most one feature card).
- [ ] The comparison is neutral: plan panels on top, a darker recommended column, thin ink checks and faint grey crosses, groups that open and close. No green or red cells.
- [ ] Pictures sit in rounded frames (stage 20px, panels 24px, thumbnails 14px); nothing bleeds to the page edge.
- [ ] Eyebrows are monospace, uppercase and short; headlines are tight and in sentence case.
- [ ] At most one dark band per page, and it is neutral charcoal, not navy.
- [ ] Headlines at weight 500 with about -0.025em tracking; eyebrows in monospace at 16 to 20px.
- [ ] From 980px down the dock floats at the bottom with Menu and the cyan tile, the menu sheet opens above it, and nothing on the page hides behind it.
- [ ] Each film opens in the dark theater with the player edge to edge.
- [ ] One H1 per view.
- [ ] Copy is plain and calm, with no hype words, exclamation marks, emoji or lorem ipsum.

## Images

- [ ] Every still shares one grade and keeps its subject clear of the player bar and the title chip.
- [ ] Each project uses its own still on the card, the stage and the project page.
- [ ] No frames, posters or logos from films, platforms or brands the user does not own.
- [ ] Every image has `alt`, `width` and `height`; decorative copies have `alt=""`.

## Motion

- [ ] The hero rises once; sections reveal once and are never left hidden.
- [ ] The player plays, pauses, seeks by click and by arrow keys, shows chapter cues, captions and speed.
- [ ] With reduced motion nothing slides or fades; content is readable with JavaScript turned off.

## Completeness and interactions

- [ ] Every link reaches a view, a section ID or a real page; no `href="#"`.
- [ ] Theme toggle, the header menus and the dock's menu sheet (open, close on a click outside, Escape and route changes), header hairline on scroll, Like, Watch later and Share on films.
- [ ] Work chips, search, the count, the empty state and Clear; `#/work?type=` and `?q=` work from links.
- [ ] Project pages render for every card id: title, client, brief, stage, chapters, facts, results, quote (or none), more work.
- [ ] Billing switch updates every price and carries the choice to the form; the comparison table renders.
- [ ] Quote form: errors float under the fields without moving the button, Enter submits, a busy state, then a success summary and "Send another brief". The newsletter form works the same way.
- [ ] Journal chips filter; each post renders its own body; FAQ search hides empty groups and shows the empty message.
- [ ] Unknown routes show the 404 view.

## Responsive

- [ ] 1440, 1024, 768 and 390 px wide: the header stays on one line, the dock appears from 980px down, the stage switches to 4:3 on phones, grids fall to one column, the chip row scrolls inside itself, the comparison table scrolls inside its frame.
- [ ] `document.documentElement.scrollWidth <= innerWidth` at 390 px in both themes.

## Accessibility

- [ ] Text contrast meets WCAG AA in both themes, including leads and footer links.
- [ ] Focus rings are visible on every control, including the white ring on the stage.
- [ ] The seek track is a slider with a value text; chips and toggles expose `aria-pressed` or `aria-checked`; the current chapter and nav link expose `aria-current`.
- [ ] Touch targets are at least 44 by 44 px.

## Performance

- [ ] One self-contained file with embedded fonts and images when there is no project; no network requests.
- [ ] Two font files at most (Radio Canada Big, Red Hat Mono); stills are small vectors or compressed WebP.

## Real brief

- [ ] Only the user's facts: projects, clients, quotes, prices, numbers and team. Everything drafted is a clear placeholder listed in your reply.
- [ ] Every sample string from the Replace checklist is gone; `node scripts/validate.mjs` passes without `--template`.
- [ ] Forms say honestly that nothing is sent until a real endpoint is connected.
