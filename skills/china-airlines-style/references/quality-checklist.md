# Pre-delivery checklist

Walk this list after `node scripts/validate.mjs` prints `ok` and after looking at the page at 1440, 768 and 390 px in both themes.

## Look and feel

- [ ] Pages are white with pale grey bands; the footer is the only coloured slab.
- [ ] Cobalt marks every link, shortcut link, selected tab, table head, chip press and ordinary button.
- [ ] Magenta appears only on the booking action and on prices; there is never a second magenta button on one screen.
- [ ] Titles are medium weight, never bold; inner page titles sit left at 32 to 48px.
- [ ] Every inner page opens with dot breadcrumbs, the title, one lead and (usually) one solid cobalt button.
- [ ] Buttons are 56px tall with 8px corners (48px or 40px for the smaller sizes); fields are 52px.
- [ ] Photographs in the content column have 28px corners (full-bleed bands stay square), cards and panels 16 to 20px, the footer 48px on its top edge.
- [ ] Fare cards are tall (9:16), filled with a blurred copy of their photograph, with the arch filling the card, the route in large type and the price over the fade.
- [ ] Section heads put the action on the right, aligned to the bottom of the title.
- [ ] No arcs, waves or curved dividers between sections; the arch is only on fare cards.

## Pictures

- [ ] Every picture shares one bright daylight grade.
- [ ] No faces, livery, logos, registration numbers, flags or readable signs.
- [ ] The tops of arched and captioned pictures are calm.
- [ ] Each image is embedded once (`data-key` and `data-img`) with real width, height and alt text.
- [ ] Every referenced file exists; missing pictures are neutral grey blocks with a caption, never broken images.

## Motion

- [ ] Views rise in, mega panels drop, the drawer slides; nothing else moves on its own except the notice bar.
- [ ] The notice bar can be paused, and starts paused under reduced motion.
- [ ] Under reduced motion there are no animations, transitions or smooth scrolls.

## Completeness and interactions

- [ ] Header, home, footer and 404 ship; every other view kept has real content.
- [ ] Every link reaches a view, a section ID or a real page; no `href="#"`.
- [ ] Mega panels open on click, close on Escape and outside clicks; the drawer holds every link.
- [ ] The booking card validates (different from and to, return after outbound, code format), swaps, and opens the departure picker for the chosen route.
- [ ] Carousel and fare rail arrows work and dim at the ends; the origin picker rebuilds the fare cards.
- [ ] Every filter updates its count and shows its empty state; pagers move between pages.
- [ ] Every tab list works with the arrow keys; `?tab=` links open the right tab.
- [ ] The "Show all answers" switch opens and closes every question; FAQ search filters and counts.
- [ ] Every form shows inline errors without moving the submit button, and a success panel that repeats what was sent.
- [ ] The departure picker works for every route in `LEGS`, with seven days and their lowest fares.
- [ ] The theme toggle switches both themes completely and remembers the choice.

## Responsiveness

- [ ] The header never wraps at 1440, 1280, 1024 or 768 px; at 760 px and below it is one row with the menu button.
- [ ] At 390 px nothing scrolls sideways (`document.documentElement.scrollWidth <= innerWidth`).
- [ ] The booking card stacks; the carousel peeks on both sides; the fare rail and tables scroll inside themselves.
- [ ] Footer columns fold into rows on phones and stay open on wide screens.
- [ ] The help button never covers the booking button or a form's submit button.

## Accessibility

- [ ] One `h1` per view, headings in order, landmarks for header, main, nav and footer, a skip link.
- [ ] Text and cobalt meet 4.5:1 in both themes; white on magenta and on the footer meets 4.5:1.
- [ ] Every interactive element is at least 44px tall and has a visible focus ring.
- [ ] Tabs use `role="tablist"`, `aria-selected` and `aria-controls`; chips use `aria-pressed`; the current breadcrumb has `aria-current`.
- [ ] Errors are linked to their fields and announced; focus moves to the first invalid field.

## Performance and sandbox

- [ ] One file after `scripts/inline.mjs`, no network requests, no `loading="lazy"`.
- [ ] Forms are handled on the submit button's click; nothing uses `fetch`, `alert` or `window.open`.
- [ ] A script error removes the `js` class and the page stays complete.
- [ ] Content is readable with JavaScript off.

## Real brief

- [ ] Every sample name from the Replace checklist is gone, including the store key and the email.
- [ ] Fares, times, durations, luggage limits and membership benefits are the user's, or clearly marked placeholders listed in the reply.
- [ ] No invented awards, punctuality or safety figures, reviews, partners or certifications.
- [ ] `DESIGN.md` is copied next to the page and rewritten for the user's brand.
