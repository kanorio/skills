# Pre-delivery checklist

Walk this list after `node scripts/validate.mjs` prints `ok` and you have looked at the site in a browser.

## Look and feel

- [ ] The home page is one full screen of aurora through fluted glass: one glowing, widely spaced white title, one frosted white pill, one short line, a row of quick links and the footer.
- [ ] Inner headings are solid weight 600 and never glow.
- [ ] Colour comes from the glass only; buttons on white and pale glass are the azure, the button on the night aurora is the white pill.
- [ ] The home page is one screen with nothing below it, and the footer sits on the glass on every one-screen view (home, download, sign-up, 404).
- [ ] The glow and the night aurora appear only on the home hero and the 404; inner heads use pale ice or dawn glass with dark text.
- [ ] Form submits are full-width 12px buttons; the footer is one centred line of links and the copyright.
- [ ] Copy is calm and short, with no hype, lorem ipsum, exclamation marks or em dashes.

## Pictures

- [ ] Frosted shapes are simple silhouettes from the user's world, not logos, mascots or characters.
- [ ] Platforms appear as names beside generic device icons; no store badges or platform logos.
- [ ] Decorative layers (`.flutes`, `.frost`) are `aria-hidden`; every `<img>` has `alt`, `width` and `height` and no `loading="lazy"`.
- [ ] The mark and the share image are redrawn for the user's brand.

## Motion and performance

- [ ] Only the home hero drifts; everything else is still, and the drift pauses off screen.
- [ ] No `backdrop-filter` on the glass layers; only `transform`, `opacity` and the dropdown blur animate.
- [ ] With reduced motion the glass is still and everything appears at once.
- [ ] Content is visible with JavaScript turned off.

## Completeness and interactions

- [ ] Every header link, dropdown item, card, row, footer link and pill reaches a view, a section or a real page; the 404 view catches the rest.
- [ ] The current header link is blue on every view, including views that borrow one (`navOf`).
- [ ] The theme toggle works and remembers the choice; the system setting is the default.
- [ ] `?p=` opens each platform's download screen; the hero pill names the visitor's platform; download and build buttons point at real files or store listings; the scan cards encode real links or are removed.
- [ ] The release list, story and event filters, billing switch, help search and copy buttons all respond, with an empty message when nothing matches.
- [ ] Every form shows an error under each invalid field without moving the button, a sending state, and a success panel.
- [ ] Document titles change per view.

## Responsiveness

- [ ] Checked at 1440, 1024, 768, 390 and 360 px, light and dark.
- [ ] The header never wraps; below 1100px the links fold into the sheet.
- [ ] One-screen views stay one screen; the title stacks into two lines below 820px; the platform row stays one row of six with labels under the icons on phones; the footer line fits without covering the platforms.
- [ ] No horizontal page scrolling at any width (`document.documentElement.scrollWidth <= innerWidth`); tables and the help topics scroll inside themselves.
- [ ] Touch targets are at least 44px (footer links at least 24px).

## Accessibility

- [ ] Landmarks: header, nav, main, footer; one `h1` per view.
- [ ] Text contrast meets WCAG 2.2 AA in both themes, including dark text on pale glass and azure links on `--surface`.
- [ ] Focus rings are visible on every interactive element, white on the night aurora.
- [ ] Form fields have labels; errors are announced and linked with `aria-describedby`.

## Sandbox

- [ ] The single-file page makes no network requests and runs inside `<iframe sandbox="allow-scripts">`.
- [ ] One font family; the file stays under 2 MB.
- [ ] No `alert`, `confirm`, `prompt`, `window.open` or top navigation.

## Real brief

- [ ] Every sample name and string from the Replace checklist is gone.
- [ ] Every fact you drafted (versions, sizes, dates, prices, venues) is listed in your reply for the user to confirm.
- [ ] Nothing claims awards, certifications, user numbers or press the user did not supply.
- [ ] If the user needs forms that deliver, editable content, checkout or member login, you have read `references/kanorio.md`.
