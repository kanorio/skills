# Style guide

The look in one sentence: a white page with one centred column of old-style serif text, page titles in small tracked capitals, a red Menu link in the top left, and a column of phone-sized notices down the right side that feel pinned up by the students.

The page is a school notice board kept tidy. The reading column is quiet and literary; everything around it (the menu, the notices, the calendar) speaks in a plain grotesque at one size, and colour is kept for meaning: blue is a link or a date, red is a count, a label or a call to open something.

## Tokens

All values live as CSS custom properties on `:root` in `assets/template.html`, and as data in `tokens.json`. Change them there, never inline. Both themes are complete; light is the default and follows the system setting until the toggle is used.

| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--bg` (`background`) | white | near-black, 15.5% | the page, the news sheet, the event card |
| `--surface` | 95.5% grey | 23.5% grey | the menu panel, notice cards, fields, grey buttons, the ticker |
| `--surface-2` | 91% grey | 29% grey | hover on grey buttons |
| `--text` | black | 95% | reading text, names, titles in lists |
| `--text-muted` (`textMuted`) | 45% grey | 72% grey | roles under names, the out-of-month days |
| `--border` | 85% grey | 33% grey | the hairline around black boxes in dark mode |
| `--blue` (`accent`) | strong blue, oklch 50% 0.24 262 | lighter blue, 72% | links, dates, categories, the chosen sort or filter |
| `--blue-fill` | the same blue | 52% blue | today's disc, the ink-drop notice, the tint behind an event card, checkbox fill |
| `--red` | deep signal red, oklch 55.5% 0.225 29 | 70% red | red text at 18px and under: group labels, years, field errors, the day counters below 1387px |
| `--red-ui` | bright red, oklch 63.5% 0.25 29 | 70% red | red text at 24px: Menu, Close, the day counters once they reach 24px |
| `--red-fill` | the same bright red | the same bright red | the calendar notice head (black text), the notice badge (white 24px figure) |
| `--yellow` | bright yellow | slightly softer | the choices on the black filter bar only |
| `--ink`, `--ink-text` | black, white | 6%, 96% | the sign-in box, the filter bar and its panel |
| `--dim` | black at 55% | black at 60% | the layer over the news list behind an opened post |
| `--sheet` | white | 23.5% grey | the opened news post, a step lighter than the page in dark mode so the torn sheet still stands out |

The two colours never swap roles: blue means "go there" or "this one", red means "count", "group" or "open this". Red comes in two strengths so it stays bright where it is big: small red text (labels, years, errors) uses the deeper `--red`, 5.3:1 on white, while the 24px Menu, Close and counters and the two red fills use the brighter red, 3.9:1 on white (AA for large text). The calendar notice head is black on that red, 5.4:1. The interface has no other hues; the weather notice has its own soft sky gradient and the browser notice its three window dots, and those are pictures, not tokens.

## Typography

- Reading: **Cardo**, an open old-style serif, 18px (`--fs-body`) on 1.334, regular and italic only. All prose, the wordmark, page titles, section headings, labels, addresses, field labels and error messages.
- Interface: **Work Sans**, variable, set at one weight, 470 (`font-variation-settings: "wght" 470` on `body`), 22 to 24px (`--fs-ui`) with a little extra word spacing (0.06 to 0.1em). The menu, the header, notices, the calendar, titles in lists (news, exhibitions, events), fields and buttons.
- Page titles, `.title`: Cardo at 13px (`--fs-caps`), uppercase, tracked 0.2em, centred, about 100px below the wordmark. They are deliberately small; the page is announced by its content, not its heading.
- Section headings, `.ital`: Cardo italic at 18px, centred, with about 90px above.
- Group labels, `.label`: Cardo 18px in red, centred ("Head of Department", "Class of 2028", "Visiting This Year").
- Big sentences, `.big`: Work Sans 30 to 40px (`--fs-big`), centred, in text colour turning blue on hover. Used for calls to act ("Start an Application", "Every Show") and for the about page's list of anchors. Never more than two on a screen.
- The wordmark: Cardo 17px, uppercase, tracked 0.18em, centred on the page under the header.
- No bold anywhere. Emphasis is italic serif, blue, or red. Capitals are always tracked when they are serif; sans capitals (news titles, notice heads, categories) are not tracked.

## Layout and spacing

- **One column.** Reading text sits in a 600px column (`--col`) centred on the page; pictures, leader rows and name grids widen to 700px (`--col-wide`). Nothing else on the page is wider, except the calendar grid, which uses the whole stage.
- **The stage moves.** When the notice column is open on wide screens (1024px and up), the stage gets right padding equal to the notice column (`--feed-w`, up to 512px or 36% of the window), so the column re-centres in the space that is left. When the menu panel is open, the stage gets left padding instead.
- **Centred, mostly.** Titles, labels, headings, captions, dates and sentences are centred; paragraphs are left aligned inside the centred column.
- **Generous vertical rhythm.** 100px from the wordmark to the title, about 90px above each section heading, 56px between items in news and event lists, 72px between exhibitions.
- **Gutters:** 16 to 30px (`--gutter`).
- **Radius:** zero, except the calendar and browser notices, which have 18px corners (`--r-notice`) because they imitate phone widgets. Fields, buttons, menu panel, notices, sheets and pictures are square.
- Under 1024px the notice column folds behind the red badge and a grey ticker of the same notices runs along the bottom of the window. Under 768px the Menu turns into a black box with white text, the breadcrumb drops below the footer, and the calendar shows its list only.

## Surfaces and depth

- No shadows on anything. Depth comes from colour: grey panels and cards on white, black boxes, the blue tint.
- Grey (`--surface`) marks things that belong to the interface rather than the content: the menu panel, notice cards, fields, buttons, the ticker.
- Two surfaces cover the page, both about 800px wide (`50rem`), starting about 80px below the top of the window and running past its bottom, in 24px sans: the event card, which turns everything behind it blue (a full-window tint with `mix-blend-mode: multiply`, `screen` in dark mode), and the news post, a white sheet with a torn top edge laid over the news list, which stays in place under a black layer (`--dim`). The layer is the sheet's own wide spread shadow (`box-shadow: 0 0 0 400rem var(--dim)`), so it covers the whole page however long the list is; a transparent fixed layer under the sheet catches the click that closes it.
- Black boxes are rare and small: the sign-in notice, the calendar filter bar, and the Menu button on phones.

## Signature elements

1. **The notice column.** On wide screens, a column of phone-sized cards along the right edge, scrolling on its own: a calendar notice (bright red head with the month name in black capitals, then the days of the month in seven columns, today in blue), a weather notice on a soft sky, a blue ink-drop shape with a short white sentence, an event note (blue category, indented title, place, blue date), a browser window with three coloured dots and a faculty website inside, and a small black box for the student portal. Grey Close and View All buttons end it. The red badge in the header counts the notices and toggles the column; on phones it opens them as a full sheet. Notices appear on the home page, news and person pages; other pages give the column back to the content.
2. **The red Menu.** The only navigation in the header is the word "Menu" in red Work Sans. It opens a grey panel on the left, with Close in red, Search, and sections whose names are centred capitals over plain comma-separated links ("Painting & Drawing MFA, Print & Book Arts MFA, …"). On phones the panel fills the window, Close turns black and the links grow to 24px. The breadcrumb next to it starts with the school's mark.
3. **Small tracked capitals and the italic.** Every page starts with its title in 13px tracked serif capitals, then sections under italic headings and red labels. The contrast between these tiny serif signals and the 24px sans of the interface is the voice of the style.
4. **The calendar.** A month of 24px sans: weekday names, day numbers, and under each day a centred event (blue category, title, place). A busy day shows one event at a time and a red "1 of 3" counter that cycles; today is a blue disc; days of the next month fade. A black bar at the bottom offers "Narrow by: Type, Department, Audience" in yellow. Opening an event turns the whole page blue and shows a white card.
5. **The torn sheet.** A news post opens as an 800px white sheet over the news list it came from, which stays behind a black layer; a click on that layer or Esc closes it. The top edge is torn into eleven peaks about 72px high (48px on phones). Inside: date in blue and Close at the top, the title in sans capitals, a picture, serif text, and "Filed under" a category.
6. **Leader rows.** "Term by Term ........ View": a label, a dotted leader and View, which opens a `<details>` below and turns into Hide.

## Components

- **Header:** absolutely positioned, not sticky. Menu (red; a black box on phones), the theme toggle (a half-filled disc), the breadcrumb (mark, then "/ People / Teachers & Staff / Name"), and the red badge with the notice count on the far right. The wordmark sits below, centred on the page.
- **Slideshow** (`.slides`): "Previous", "1 of 3", "Next" in a row above a contained 3:2 picture; a click on the picture also moves on; the caption sits centred below. Without JavaScript the pictures stack.
- **Jump line** (`.jump`): italic serif links centred under the page title, each scrolling to a section of the same page.
- **Sort and filter line** (`.sortline`): "ORDER:" and "FILTER:" in tracked serif capitals, then comma-separated choices; the chosen one is blue. Each comma is drawn after its button (`::after`), so a line never starts with a comma, and the buttons carry no padding: their 44px hit area is a transparent `::before`, so the lines keep their normal height.
- **News list** (`.entries`): category flush left, the title in sans capitals centred, the date centred, 56px apart.
- **Exhibition list** (`.shows`): an optional picture full width, then title, subtitle and dates in three sans lines; years in red between groups.
- **Name grid** (`.names`): four columns (two on phones) of names in text colour with their roles in grey italics below.
- **Roster** (`.roster`): student names in two columns of 20px sans.
- **Notice cards** (`.nc`): three grey cards at the foot of the people pages, each a coming event, ending in a band that fades from grey to blue with the title in large white capitals.
- **Event block** (`.evb`): one event centred in four sans lines, the date and audience in blue.
- **Forms:** labels in tracked serif capitals, grey square fields with 20px sans text, a red underline and a red italic message below an invalid field, a grey button. The success panel replaces the form with a big sentence and a blue echo of the address.
- **Footer:** the name in small tracked capitals, the address, and one line of comma-separated links, all centred.

## Do and don't

- Do keep one column. Don't put two columns of text side by side, ever; even the about page lists its anchors as a sentence.
- Do write links as words in blue. Don't add arrows, underlines at rest, pills or icons to links.
- Do use red for counts and labels. Don't use red for errors only, and don't use it for buttons.
- Do keep page titles small. Don't add a hero headline; the home page has no visible heading at all, only the intro paragraph.
- Do let the notices be playful (a weather card, an ink drop). Don't let them carry essential information that exists nowhere else.
- Don't round corners other than the two widget notices. Don't add shadows, gradients behind text, or bold weights.

## Voice

Plain, factual, a little dry, in full sentences. The school talks about studios, crits and work, not about excellence. Titles are nouns in title case ("Key Dates", "Where to Stay"); list titles are sentences in sentence case ("One table, forty chairs: the harvest supper"). Dates are written out with a short month ("Tue, Dec 1, 12 – 1 PM") with spaced en dashes. Buttons are short and literal: "Subscribe", "Send", "More News". Small humour is allowed in notices ("Open Studios next weekend!") and nowhere else.
