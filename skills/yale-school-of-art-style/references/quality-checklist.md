# Pre-delivery checklist

Walk this list in a browser after `node scripts/validate.mjs` prints `ok`.

## Look and feel

- [ ] The page is white (or near-black in dark mode) with one centred serif column; no second column of text anywhere.
- [ ] Page titles are small tracked serif capitals, section headings are serif italic, group labels are red serif.
- [ ] The interface (menu, notices, lists of titles, calendar, forms) is Work Sans at one weight, 470.
- [ ] Blue only for links, dates, categories and the chosen option; red only for Menu, Close, labels, counts, years and errors. 24px red (Menu, Close, the counters at full size) and the red fills use the bright `--red-ui`/`--red-fill`; red at 18px and under uses the deeper `--red`.
- [ ] Corners are square everywhere except the calendar and browser notices.
- [ ] No shadows, no bold, no icons beside links.
- [ ] Both themes are complete: the notices, the black boxes, the tint and the news sheet all read well in dark mode.
- [ ] The event card and the news sheet are about 800px wide, start about 80px below the top of the window and run past its bottom; the news list stays visible under the dark layer behind an opened post.

## Pictures

- [ ] Every picture is the school's own or a clearly temporary stand-in, with a descriptive `alt`.
- [ ] Slideshow pictures are contained, not cropped, and every slide has a caption.
- [ ] No student work is shown without the artist's permission, and none is generated.
- [ ] `mark.svg` and `og.svg` carry the real name.

## Motion

- [ ] The menu slides in, the news sheet rises, the event card rises over the blue page; nothing else animates on its own except the ticker.
- [ ] With reduced motion, the ticker is still and every entrance is instant.

## Completeness and interactions

- [ ] Menu opens and closes (button, Close, Esc), traps Tab, and its search finds names and pages.
- [ ] The badge count matches the notices, toggles the column on wide screens and opens the sheet on phones.
- [ ] Slideshows step both ways and the count reads "n of N".
- [ ] Leader rows open and their label changes from View to Hide.
- [ ] Calendar: Prev and Next change months, today has the blue disc, busy days cycle with the red counter, Grid and List switch, every filter facet works, the empty state offers Show everything, and every event opens the card at `#/calendar/<id>`.
- [ ] Exhibitions sort and filter, and the year groups rebuild; news sorts, filters, preselects from `?cat=` and loads more.
- [ ] Every program, post, exhibition and person slug in the lists opens its detail; an unknown slug shows the 404 view.
- [ ] Jump lines, footer links and menu links to sections land on the right section from any page.
- [ ] Both forms show errors under the right field without moving the button, and show the success panel with the echoed values; "again" resets the form.
- [ ] Every link reaches a view, a section ID or a real page. No `href="#"`.

## Responsiveness

- [ ] At 1440, 1024, 768 and 390 px the header stays on one line.
- [ ] With the notice column open, the reading column stays centred in the remaining space and nothing hides under the column.
- [ ] The calendar keeps seven columns from 768px up, titles wrap inside their day, and below 768px the list replaces the grid.
- [ ] On phones the Menu is a black box, the menu panel's Close is black and its links are 24px, the breadcrumb sits below the footer, and the ticker never covers the last links.
- [ ] On phones the order and filter lines wrap between choices: no line starts with a comma, and the lines keep their normal height.
- [ ] Nothing scrolls sideways at 390px in a normal (non-emulated) window.

## Accessibility

- [ ] One H1 per view (the home H1 may be visually hidden); headings follow in order.
- [ ] Focus is visible on every control; the menu, filter panel, notice sheet and event card return focus when closed.
- [ ] Pressed choices use `aria-pressed`; toggles use `aria-expanded`; the month label is `aria-live`.
- [ ] Blue link text and red text at 18px and under meet 4.5:1 on their background in both themes (`--red` is 5.3:1 on white); red text at 24px meets 3:1 (`--red-ui` is 3.9:1 on white); the calendar notice head is black on the red fill (5.4:1), the badge figure is white 24px on it (3.9:1), and white text on the blue fill meets 4.5:1.
- [ ] All tap targets are at least 44px high.

## Performance and sandbox

- [ ] The single file runs from disk and inside `<iframe sandbox="allow-scripts">` with no network requests.
- [ ] Fonts and pictures are embedded; no `loading="lazy"`.
- [ ] A script error leaves every view visible (the `js` class is removed).

## Real brief

- [ ] Every name, date, deadline, fee and number comes from the brief or is a marked placeholder listed in the reply.
- [ ] No invented rankings, awards, accreditations, alumni or quotes.
- [ ] The Replace checklist strings are all gone, the theme store key is the school's own, and `TODAY` is `new Date()`.
