# Style guide

The look in one sentence: a white page where photographs do the talking, one warm coral gradient reserved for the next step, small raised illustrated icons for the big choices, and a rounded search bar you can read as a sentence (where, when, who).

## Tokens

All values live as CSS custom properties on `:root` in `assets/template.html`, and as data in `tokens.json`. Change them there, never inline. Both themes are complete; light is the default and follows the system setting.

| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--bg` (`background`) | white | warm near-black | the page |
| `--surface` | soft gray | a step lighter | gray bands (header band, ideas, footer), panels, hover fills |
| `--band` | white fading to `--surface` | the same in dark | the header band behind the search bar and the list filters, the stats band |
| `--surface-2` (`surface2`) | light gray | two steps lighter | the open search bar, date ranges |
| `--soft` / `--soft-hover` | pale gray | dark gray | soft buttons ("Show more", "Message", "Change") and the round header buttons |
| `--raised` | white | dark gray | cards that float: booking card, offers, steps, stats, popovers, fields |
| `--text` | near-black | off-white | headings and body |
| `--text-muted` (`textMuted`) | mid gray, 5.4:1 on white | light gray | second lines on cards, notes, labels |
| `--border` / `--border-strong` | hairline gray / darker gray | the same roles | dividers, chips, time slots / field outlines and steppers |
| `--accent` / `--accent-text` | coral / white | the same coral / white | the search orb, saved hearts, the saved count |
| `--accent-grad` (`accentGradientStart`, `accentGradientEnd`) | coral to rose | the same | every primary button |
| `--accent-ink` (`accentInk`) | coral | lighter coral | coral as text: the logo, the earnings figure, "3 spots left", "Free cancellation", the current phone tab |
| `--ink` / `--ink-text` | near-black / white | off-white / near-black | secondary solid buttons, selected dates, toasts, pressed segments |
| `--good-bg` (`goodSurface`) | pale green | dark green | the reassurance note under the booking summary |
| `--error` / `--error-bg` | brick red / faint tint | light brick / dark tint | field errors |

Coral is rare on purpose: the primary button on a screen (a gradient pill), the search orb, saved hearts, the logo, and small availability notes ("4 spots left", "Free cancellation"). Headings, links in text and line icons are never coral. White text on the coral passes 4.7:1; keep that ratio if you change the hue.

## Typography

- One family: **Figtree**, variable weight, round and friendly. Body 400, interface text 600, landing headlines 700.
- Page and detail titles (H1): 32px on desktop, 600, letter-spacing -0.03em, line-height 1.125. Listing titles on the stay page drop to 26px. Titles are descriptive ("Throw a bowl in the barn studio"), not slogans.
- Section titles (H2): 22px, 600, -0.02em. The guide and the stats band use 26px.
- Landing headlines (`.display`): up to 60px, 700, -0.03em, centered, only on landing pages (the host page). Help, saved and legal pages use the 32px H1. The about page's opening headline (`.mega`) goes up to 112px at 650, -0.035em, with a 22px lead and a large pill under it. Never on listing, detail or checkout pages.
- H3 (card titles, sub-sections, timeline steps): 15 to 16px, 600.
- Body 16px, line-height 1.5. Small text 14px; labels inside fields and the search bar 12px at 600.
- Card text is 15px (14px in the dense home rails) and tight (line-height 1.35): a first line in 600 with the star rating on the right, then muted lines, then the price with the number in 600 and underlined.
- Sentence case everywhere. All caps only for the 10px labels in the booking box and the small eyebrow on the guide's search card.

## Layout, spacing and radius

- Full-width layout with generous side gutters (`--gutter`, 24 to 80px) up to 1760px. Detail, checkout and text pages use a narrower 1120px column.
- Home rails: seven cards in a row from 1440, five under 1440, four under 1128, two and a peek on phones; 16px gaps. Carousel dots on rail cards appear on hover. The stay list: two columns beside the map. Grids elsewhere: four, three, two, one.
- Spacing scale 4, 8, 12, 16, 24, 32, 48, 64, 80. Sections inside a detail page are separated by a 1px divider and 32 to 40px of space.
- Radius: 999px for primary and ink buttons, the search bar, chips and filter pills; 12px for soft buttons, buttons inside forms and dialogs, and boxes; 8px for fields and small soft buttons; 20px for listing photos; 24px for floating cards, panels and large images; 32px for dialogs and search panels; 36px on the outer corners of the experience photo grid (6px inside).

## Surfaces and depth

- Most of the page is flat white. Depth is for things that float above it: the search bar (soft pill shadow), the booking card, offer cards, step cards, stat cards and host cards (a hairline ring plus a soft 24px shadow), popovers and dialogs (overlay shadow).
- Photos never have borders or shadows; their rounded corners and the white around them are enough.
- The header band (white fading to soft gray) holds the search bar on home and the filter pills on the list. Gray bands also close a page: the ideas section and the footer.

## Signature elements

These make the style recognizable. Keep the first four on every site; home, the list and one detail page show them all.

1. **The segmented search bar.** A white pill with three or four segments (Where, Check in, Check out, Who), hairline separators, 12px labels over muted values, and a round coral orb. Opening a segment turns the bar gray and lifts that segment white; the orb grows to show "Search". Panels drop below with 32px corners. On home it sits in the header band under the tabs (Stays is the current one there); on every other page, and once home scrolls, it folds into a compact pill in the header with the raised icon of the current kind.
2. **Raised illustrated icons for the big choices.** Small isometric drawings with soft gradients and a shadow underneath (a cabin, a canoe, a pot, a pine, a shield, a star, a tag): the header tabs and the phone tab pills, the guide's category row, stats cards, feature columns, the reassurance notes. Line icons stay for amenities, rules, steps and controls. See `images.md`.
3. **Photo-first cards.** A rounded photo (20:19 in rails, 4:3 in the list beside the map, 3:4 for experiences) with a white pill badge top left, a heart top right, dots and arrows on hover; under it a first line in 600 with the rating on the right, two muted lines and an underlined price, struck-through when there is a deal ("<s>$212</s> $186 night").
4. **The coral gradient pill and the soft gray button.** One primary pill per screen (Reserve, Show dates, Get started, Find a stay); every "Show more", "Show all", "Message" and "Change" is a borderless pale gray button.
5. **Detail pages that book.** The stay: a five-photo mosaic, a sticky booking card with check-in, checkout and guests and a price breakdown, the big rating between leaf sprigs. The experience: a 2×2 photo grid with big outer corners, a centered title, a timeline of what you'll do, and a booking card with a list of time slot cards. After the photos scroll away, a bar with section links (or the title) and the booking button replaces the header. On phones a rounded booking card floats at the bottom.
6. **Checkout as steps.** A round back button, a 32px title, step cards (the open one raised, the others outlined), and a summary card with "Change" buttons and a reassurance note.

## Components

- **Header:** logo (coral mark and wordmark), centered tabs (a raised icon over a label, a 3px underline under the current one), then "Host with us", and three round soft gray buttons: theme, saved (with a coral count) and menu. Landing and checkout pages strip it to the logo and one action. On phones: a full-width "Start your search" pill and the theme button, the tabs as pills with raised icons on home, and a bottom tab bar (Explore, Saved, Menu; the current one coral). Detail pages on phones replace the header: the stay and service pages open on a full-bleed photo with round translucent back, share and save buttons on it and a white sheet with 28px top corners overlapping it by 24px (the service's portrait sits on the seam); the experience page keeps a back, breadcrumb, share and save bar.
- **Search bar:** see signature 1. On phones it opens in place as a stacked card with a full-width coral button.
- **Calendar:** month titles centered, round day buttons 44px, the chosen nights joined by a gray band and capped by ink circles, booked nights struck through, round arrows at the top corners.
- **Stepper:** label and note on the left, a round outlined minus and plus around the number.
- **Card:** see signature 3. The photo opens the listing; the heart and arrows are separate buttons.
- **Rail header:** H2 with a chevron link, two 32px round outlined arrows on the right.
- **Filter pills:** 36px outlined pills on the header band, a sliders "Filters" pill first, a hairline separator, then the kinds; the pressed one gets a dark ring.
- **Filters dialog:** sections between dividers (type of place as a segmented control, price fields, bedroom pills, amenity chips with icons), "Clear all" as a text link and an ink "Show 8 stays" button that counts live.
- **Map:** a 24px rounded panel with white price pins beside the list; hovering a card turns its pin ink. Under 1128px the map hides behind an ink "Show map" pill.
- **Booking card:** a struck-through and an underlined price, a 12px-cornered box with three cells, a gradient pill, "You won't be charged yet", underlined line items and a total.
- **Time slots:** 16px rounded outlined cards, the date in 500, the time small and muted, "3 spots left" in coral on the right; sold-out slots are struck through and disabled; five show, "Show all dates" reveals the rest.
- **Timeline:** 96px rounded thumbnails joined by a hairline, a 15px title and a muted paragraph beside each.
- **Offer card (service):** a raised white card with a square photo, a title, two clamped lines and "$58 / guest · Minimum $232 to book".
- **Host card:** a raised card with a large initial circle, a coral verified badge, the name in 32px bold and three stacked stats.
- **Fields:** 58px tall, 8px radius, the label set small inside the top of the box, a 2px dark outline on focus. Errors appear under the field in brick red with a small round icon, in reserved space so nothing moves.
- **Dialogs:** 32px corners, a centered title row with a round close button, a footer row for actions. On phones they slide up as sheets.
- **Article:** breadcrumb, a muted kicker, a 32px title, "In this article" with bookmark links, 22px section titles, "Was this useful?" with two round thumbs, related articles as underlined titles, and a dark "Back to top" pill once you scroll.
- **Toast:** an ink rounded box at the bottom left with an underlined link.

## Do and don't

- Do let photos fill the card edge to edge with 20px corners. Don't add frames, borders or shadows to photos.
- Do give each screen one coral gradient pill. Don't color headings, text links or line icons coral.
- Do use soft gray buttons for secondary actions ("Show more", "Show all 18 amenities", "Message Mirela", "Change") and underlined links for links inside text ("Full policy", "Read hosting questions") and "Clear all" in a dialog footer.
- Do put a raised illustrated icon on the big choices (tabs, categories, features, stats) and line icons on everything else. Don't mix the two in one row.
- Do write prices with the number in 600 and underlined, the unit in 400 ("$186 night", "From $55 / guest"). Don't hide fees: show the breakdown before the visitor commits.
- Don't use gradients except on coral primary buttons, the header band and the raised icons, and don't use emoji, icon fonts or more than one font family.

## Voice

Warm, plain and specific, like a good host's note on the kitchen table. Name the place and what is nearby, give times and distances, and say what happens next ("You won't be charged yet"). Short card lines, no slogans, no exclamation marks, no em dashes, no "unforgettable", "hidden gem" or "luxury escape", and no lorem ipsum.
