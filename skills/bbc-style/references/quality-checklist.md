# Pre-delivery checklist

Walk this list after `node scripts/validate.mjs` prints `ok` and you have looked at the site in a browser.

## Look and feel

- [ ] The header is a white bar with the wordmark plate in the middle, menu-and-search on the left, and the theme switch, one filled button and one text link on the right.
- [ ] The section row sits under it on one line, centred, with the current section bold and underlined in ink; "Watch" and "Live" are plain words after a divider; it never wraps, and phones hide it in favour of the menu.
- [ ] The front page opens with the three columns: picture cards, the lead in the middle with bulleted related links, text-only stories on the right.
- [ ] Headlines are the serif at 550 (the sans at 700 on the sport desk and in the live feed); every story has a gray "time | section" line split by a thin vertical rule.
- [ ] Every block opens with a 2px ink rule and a small capital label; there are no boxed cards or shadows, and the only round things are people, the live ring, the play button, switches and follow buttons.
- [ ] Red appears only for live coverage (the ring, time tabs, the live strip, the live page's desk band and button) and the news hub title; most-read numbers are gray.
- [ ] Desk colors (sport yellow, weather blue) stay on their desk pages.
- [ ] Section, topic and search pages end with the dated list (time left, picture right) and numbered pages; articles are one centred column with no rail.
- [ ] Video and audio carry a black badge with the duration; credited pictures carry the dark credit box.
- [ ] Video and audio sit on dark bands with arrow buttons; the footer is white under a hairline.
- [ ] Copy is plain, specific and dated; no teasers, no exclamation marks, no lorem ipsum.

## Pictures

- [ ] One documentary language across every picture, 16:9, subjects in the middle third.
- [ ] Lead, hero, live and inline pictures have real alt text and a credit; card pictures beside their headline are `alt=""`.
- [ ] No generated picture stands in for a real event without saying it is an illustration.
- [ ] Every new picture is in `<template id="pics">` if the script uses it, and placeholder pictures are listed in your reply.

## Motion

- [ ] Only the live ring moves on its own; with reduced motion it is still.
- [ ] New live posts wait behind the "New updates" button and never shift the text the reader is on.
- [ ] Views fade in once; the menu slides in; nothing zooms or auto-scrolls.

## Completeness and interaction

- [ ] Every link reaches a view, a section ID, a `mailto:` address or a real page; no `href="#"`.
- [ ] Section pages: the route sets the title, the sub-row filters, the numbered pages move through the dated list, the empty message appears when nothing matches.
- [ ] Topic and search pages: `?t=` and `?q=` fill the list; the menu search opens the search page; Clear empties it.
- [ ] Scores: dates, team search, Show scorers and the table tab all work. Weather: day tabs, town search (with its error) and Add to your places work.
- [ ] Live page: "Key posts only", "Show earlier updates" and "New updates" all work.
- [ ] Watch page: the format filter and arrows work, Explore more and cards load into the player, play and Listen toggle.
- [ ] Newsletters: the switches update the count in the bar, and the bar never covers the last newsletter once the list is scrolled to its end.
- [ ] Menu search finds stories by headline, section and town, and says so when nothing matches.
- [ ] Every form validates inline, keeps the submit button still while errors appear, and shows a success state. Submit runs from the button's click, so it works in a sandboxed frame.
- [ ] Each view has exactly one `h1`; the front page's is visually hidden.
- [ ] The sample brand, people, towns and email addresses are all replaced (the validator checks the list in SKILL.md).

## Responsive

- [ ] 1440, 1024, 768 and 390 px wide in light and dark: the header never wraps, nothing scrolls sideways (`document.documentElement.scrollWidth <= innerWidth`), headlines wrap cleanly.
- [ ] Under 700px the lead picture runs edge to edge and side cards become thumbnail rows.
- [ ] Touch targets are at least 44 x 44 px.

## Accessibility

- [ ] Body and muted text meet 4.5:1 in both themes, including gray text on the dark band and red on white.
- [ ] Focus rings are visible on every control, on white and on the dark band.
- [ ] The menu is a `<dialog>` with a labelled search field; filters use `aria-pressed`; the current section uses `aria-current="page"`.
- [ ] Live time tabs, badges, match edges, form squares and the live tag are not the only way to tell something: the words "Live", "Key post", "Full time", W, D, L and the duration are there in text.

## Performance

- [ ] Two font families, preloaded, `font-display: swap`; nothing loads from another host.
- [ ] Pictures are sized to their slot; a built site lazy-loads pictures below the first screen.

## Real brief

- [ ] Every headline, quote, person, figure, time and address is from the user or marked as a placeholder and listed in your reply.
- [ ] No invented quotes from real people, no real events presented as reported, no readership or award claims.
- [ ] The live page is only used for coverage that is actually live, or clearly labelled as an example.
