# Pre-delivery checklist

Walk this list after `node scripts/validate.mjs` prints `ok` and you have looked at the site in a browser, in light and dark.

## Look and feel

- [ ] The page is white (or neutral near-black in dark) and red does the pointing; indigo and violet appear only in small tags and the "Load more" button.
- [ ] At least five signature elements are on the home page: the red brand tab, the full-width spotlight with tiles, red 8px buttons, featured cards with tags, product cards under a red platform strip, news cards with "Read more", the red footer band, the phone dock.
- [ ] Titles are 600 and body text 300 in Lexend; no 800 or 900 weights, no capitals, no letter-spacing, no pure black text.
- [ ] Home sections are split by hairlines; shop pages use the red and graphite bands; section titles are left-aligned (the plans title is the only centred one).
- [ ] Links in cards are red underlined "Read more"; lists end in chevrons; there are no dots or circles after links.
- [ ] Dates use the `03/14/27` form in cards, rows and article meta.
- [ ] Cards, pictures, buttons and fields are rounded; full-bleed heroes and bands are square; only raised panels carry a shadow at rest.
- [ ] Copy is warm and concrete, with no hype words, emoji or lorem ipsum.

## Images

- [ ] Every picture follows one language: flat, saturated, rounded shapes, one subject in the middle, no text.
- [ ] Each title keeps the same art everywhere it appears (spotlight, cards, rails, product page).
- [ ] Pictures still read when cropped to 16:5, 16:9, wide banners and square.
- [ ] No real game characters, mascots, logos, rating marks or other studios' art.
- [ ] Every image has `alt`, `width` and `height`; card pictures that repeat the title have `alt=""`; no `loading="lazy"`.

## Motion

- [ ] Reveals rise once; nothing loops except the 404 mark.
- [ ] The spotlight pauses on hover, focus, tile clicks and the pause button, and starts paused with reduced motion.
- [ ] With reduced motion everything is visible at once.
- [ ] Content is visible with JavaScript turned off, and the spotlight and rails still scroll sideways.

## Completeness and interactions

- [ ] Every nav, dock, footer, card and button link reaches a view, a section or a real page; the 404 view catches the rest.
- [ ] The theme toggle works and remembers the choice; the system setting is the default.
- [ ] Shop filters (platform, price, saved, search), sorting and "Load more" work, show an empty message with "Clear all", and follow `?platform=`, `?saved=1` and `?at=g-search`.
- [ ] Hearts save and unsave on every copy of a card, the count in the header and dock follows, and the saved filter lists them.
- [ ] The product gallery swaps pictures, the edition select changes the price, and "Where to buy" points to the user's real stores.
- [ ] News filters and "Load more", event filters and the plan billing switch work.
- [ ] Rail arrows appear only when there is more to scroll.
- [ ] Every form shows an error under each invalid field (including "choose at least one" groups), a sending state and a success card, and works with the button and with Enter, also inside a sandboxed frame.
- [ ] The phone menu sheet opens from the dock, closes on Escape, the close button, a link or the backdrop.
- [ ] Document titles change per view.

## Responsiveness

- [ ] Checked at 1440, 1024, 768, 390 and 360 px.
- [ ] The header stays on one line at 1440, 1024 and 961 px; below 960px it turns red and the dock appears.
- [ ] No horizontal scrolling at any width; the spotlight and rails scroll inside themselves.
- [ ] Nothing hides behind the dock at the bottom of the page.
- [ ] Product cards stay two across on phones; promo buttons go full width; button labels never wrap.
- [ ] Touch targets are at least 40px, and 44px for icon-only buttons.

## Accessibility

- [ ] Landmarks: header, nav, main, footer; one `h1` per view.
- [ ] Text contrast meets WCAG 2.2 AA in both themes, including red links on white and grey, white on red, muted captions and indigo help links.
- [ ] Focus rings are visible on white, on grey and on red.
- [ ] Icons are `aria-hidden`; icon-only buttons have an `aria-label`; hearts, filter chips and billing chips use `aria-pressed`.
- [ ] Form fields have labels; errors are linked with `aria-describedby`; required groups are fieldsets with a legend.

## Performance and sandbox

- [ ] The single-file page makes no network requests and runs inside `<iframe sandbox="allow-scripts">`.
- [ ] One font family; the whole file stays under 1 MB with the art embedded.
- [ ] No `alert`, `confirm`, `prompt`, `window.open` or top navigation.

## Real brief

- [ ] Every sample name and string from the Replace checklist is gone, including titles, prices, plan prices, dates, places and people.
- [ ] Every fact you drafted (release dates, prices, platforms, ages, plan prices, event times, team names) is listed in your reply for the user to confirm.
- [ ] Nothing claims sales, awards, review scores, official ratings or player numbers the user did not supply.
- [ ] If the user needs forms that deliver, news or titles they edit themselves, a real store, member login, memberships, a newsletter or hosted media, you have read `references/kanorio.md`.
