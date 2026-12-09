---
# Values below are generated from references/tokens (W3C DTCG 2025.10): edit the tokens, then run the generator. name and description are written by hand.
version: alpha
name: "Driftwire"
description: "A black frame holding rounded near-black panels, square cover art in rails and grids, one green that only means \"play\" or \"go\", pill and round controls, heavy page titles that shrink as they get longer, and pages tinted by their artwork."
colors:
  primary: "{colors.dark.accent}"
  on-primary: "{colors.dark.accent-text}"
  surface: "{colors.dark.surface}"
  on-surface: "{colors.dark.text}"
  palette:
    green-500: "oklch(50% 0.15 150)"
    green-740: "oklch(74% 0.21 148)"
    green-780: "oklch(78% 0.21 148)"
    green-840: "oklch(84% 0.2 148)"
    indigo-520: "oklch(52% 0.19 258)"
    indigo-660: "oklch(66% 0.14 255)"
    indigo-660-2: "oklch(66% 0.16 255)"
    neutral-0: "oklch(0% 0 0)"
    neutral-0-a16: "oklch(0% 0 0 / 0.16)"
    neutral-0-a22: "oklch(0% 0 0 / 0.22)"
    neutral-0-a30: "oklch(0% 0 0 / 0.3)"
    neutral-0-a35: "oklch(0% 0 0 / 0.35)"
    neutral-0-a40: "oklch(0% 0 0 / 0.4)"
    neutral-0-a50: "oklch(0% 0 0 / 0.5)"
    neutral-0-a55: "oklch(0% 0 0 / 0.55)"
    neutral-0-a60: "oklch(0% 0 0 / 0.6)"
    neutral-0-a72: "oklch(0% 0 0 / 0.72)"
    neutral-185: "oklch(18.5% 0 0)"
    neutral-200: "oklch(20% 0 0)"
    neutral-240: "oklch(24% 0 0)"
    neutral-290: "oklch(29% 0 0)"
    neutral-310: "oklch(31% 0 0)"
    neutral-360: "oklch(36% 0 0)"
    neutral-450: "oklch(45% 0 0)"
    neutral-580: "oklch(58% 0 0)"
    neutral-600: "oklch(60% 0 0)"
    neutral-770: "oklch(77% 0 0)"
    neutral-870: "oklch(87% 0 0)"
    neutral-900: "oklch(90% 0 0)"
    neutral-925: "oklch(92.5% 0 0)"
    neutral-940: "oklch(94% 0 0)"
    neutral-965: "oklch(96.5% 0 0)"
    neutral-1000: "oklch(100% 0 0)"
    orange-520: "oklch(52% 0.19 20)"
    pink-520: "oklch(52% 0.2 340)"
    red-730: "oklch(73% 0.14 15)"
  light:
    bg: "{colors.palette.neutral-940}"
    surface: "{colors.palette.neutral-1000}"
    surface-2: "{colors.palette.neutral-965}"
    surface-3: "{colors.palette.neutral-925}"
    surface-4: "{colors.palette.neutral-870}"
    text: "{colors.palette.neutral-185}"
    text-muted: "{colors.palette.neutral-450}"
    border: "{colors.palette.neutral-900}"
    border-strong: "{colors.palette.neutral-600}"
    accent-hover: "{colors.palette.green-740}"
    link: "{colors.palette.green-500}"
    danger: "{colors.palette.orange-520}"
    invert: "{colors.palette.neutral-185}"
    invert-text: "{colors.palette.neutral-1000}"
    new: "{colors.palette.indigo-520}"
    accent: "{colors.palette.green-780}"
    accent-text: "{colors.palette.neutral-0}"
  dark:
    bg: "{colors.palette.neutral-0}"
    surface: "{colors.palette.neutral-185}"
    surface-2: "{colors.palette.neutral-240}"
    surface-3: "{colors.palette.neutral-290}"
    surface-4: "{colors.palette.neutral-360}"
    text: "{colors.palette.neutral-1000}"
    text-muted: "{colors.palette.neutral-770}"
    border: "{colors.palette.neutral-310}"
    border-strong: "{colors.palette.neutral-580}"
    accent-hover: "{colors.palette.green-840}"
    link: "{colors.palette.green-780}"
    danger: "{colors.palette.red-730}"
    invert: "{colors.palette.neutral-1000}"
    invert-text: "{colors.palette.neutral-0}"
    new: "{colors.palette.indigo-660-2}"
    accent: "{colors.palette.green-780}"
    accent-text: "{colors.palette.neutral-0}"
typography:
  display:
    fontFamily: "Archivo Expanded"
    fontSize: 8rem
  h1:
    fontFamily: "Archivo Expanded"
    fontSize: 6rem
  h2:
    fontFamily: "Archivo Expanded"
    fontSize: 1.5rem
  h3:
    fontFamily: "Archivo Expanded"
    fontSize: 1rem
  body:
    fontFamily: "Figtree"
    fontSize: 1rem
  small:
    fontFamily: "Figtree"
    fontSize: 0.875rem
rounded:
  block: 24px
  card: 8px
  control: 999px
  media: 6px
  panel: 8px
spacing:
  "1": 4px
  "2": 8px
  "3": 12px
  "4": 16px
  "5": 24px
  "6": 32px
  "7": 48px
  "8": 72px
---

## Overview

The look in one sentence: a black frame holding rounded near-black panels, square cover art in rails and grids, one green that only means "play" or "go", pill and round controls, heavy page titles that shrink as they get longer, and pages tinted by their artwork.

## Colors

All values live as CSS custom properties on `:root` (dark, the default) and `:root[data-theme="light"]` in `assets/template.html`, and as W3C design tokens in `references/tokens/`. Change them there, never inline.

<!-- generated:colors:start -->
| Token | Dark (default) | Light | Use |
|---|---|---|---|
| `--bg` | `oklch(0% 0 0)` | `oklch(94% 0 0)` | the frame around the panels, the header, the player bar, the menu sheet |
| `--surface` | `oklch(18.5% 0 0)` | `oklch(100% 0 0)` | the rounded panels: library sidebar and main |
| `--surface-2` | `oklch(24% 0 0)` | `oklch(96.5% 0 0)` | hover on cards and rows, boxes, plan cards, the search field |
| `--surface-3` | `oklch(29% 0 0)` | `oklch(92.5% 0 0)` | chips, round buttons, date blocks / chip hover, the empty part of progress bars |
| `--surface-4` | `oklch(36% 0 0)` | `oklch(87% 0 0)` | chips, round buttons, date blocks / chip hover, the empty part of progress bars |
| `--text` | `oklch(100% 0 0)` | `oklch(18.5% 0 0)` | titles and body / meta lines, captions, inactive nav |
| `--text-muted` | `oklch(77% 0 0)` | `oklch(45% 0 0)` | titles and body / meta lines, captions, inactive nav |
| `--border` | `oklch(31% 0 0)` | `oklch(90% 0 0)` | row dividers / outlined pills and form fields |
| `--border-strong` | `oklch(58% 0 0)` | `oklch(60% 0 0)` | row dividers / outlined pills and form fields |
| `--link` | `oklch(78% 0.21 148)` | `oklch(50% 0.15 150)` | green used as text: "New episode", the current track, links in desks, perk icons |
| `--danger` | `oklch(73% 0.14 15)` | `oklch(52% 0.19 20)` | form errors only |
| `--invert` | `oklch(100% 0 0)` | `oklch(18.5% 0 0)` | secondary pills (`.btn.light`), the small play buttons on rows, toasts |
| `--invert-text` | `oklch(0% 0 0)` | `oklch(100% 0 0)` | secondary pills (`.btn.light`), the small play buttons on rows, toasts |
| `--new` | `oklch(66% 0.16 255)` | `oklch(52% 0.19 258)` | the dot before a new episode, nothing else |
| `--accent` | `oklch(78% 0.21 148)` | `oklch(78% 0.21 148)` | play buttons, primary pills, checked choices |
| `--accent-text` | `oklch(0% 0 0)` | `oklch(0% 0 0)` | play buttons, primary pills, checked choices |
<!-- generated:colors:end -->

These are not single color tokens, so they are described by hand:

| Token | Dark | Light | Use |
|---|---|---|---|
| `--tint-mix`, `--tint-mix-2`, `--tint-mix-3` | 80 / 42 / 26% | 34 / 16 / 10% | how much artwork color tinted page tops and washes take |

The interface is achromatic. Color comes from the artwork: every cover owns one tint (`--tint` on the view or card, an `oklch()` value close to the cover's main color), and tinted page tops, the release card, the home wash and the browse tiles use it. The green never decorates: it marks what plays or what you should press next. Green text on light backgrounds uses `--link`, never `--accent`.

## Typography

- **Figtree** for everything in the app: a geometric sans with a variable weight axis from 300 to 900. Round, friendly letters that stay crisp at 12px and hold together at 96px.
- **Archivo at its widest** (`--font-display`, width 125, weight 900 only) for display lines only: the membership hero and the 404. The extra-wide letters are what make the marketing headline read differently from the page titles; never use it for `.h1`, section titles or body text.
- Body 16px at 400, line height 1.5. Meta lines and captions 13 to 14px in `--text-muted`.
- Buttons, nav links and shortcut titles 700, sentence case, no letter-spacing. Card titles, track titles, library rows and chips are 400: the covers do the shouting, the words under them stay light. No uppercase except the month in date blocks.
- Display (`.display`) up to 128px in the wide face, always 900, letter-spacing -0.045em so the wide letters nearly touch, line height 0.95. Only on the membership hero and the 404; the home hero uses `.h1.m` so the shortcuts and the first rail stay in the first screen.
- Page titles (`.h1`) 800, -0.02em, line height 1, and they step down with their length: up to 14 characters 96px, 15 to 24 characters `.h1.m` (72px), 25 to 40 `.h1.s` (48px), longer `.h1.xs` (32px). A short title is enormous, a long episode title is not. One per view.
- Section titles (`.h2`) are small for such a loud style: 24px at 700. The jump from a 96px title to 24px section heads is part of the look. The line under an episode title (the show name, `.sub-title`) uses the same 24px at 700.
- Durations, times and track numbers use tabular figures.

## Layout

- **Three shells.** `html[data-shell]` is set by the router. `app` (browse, show, episode, release, artist, live, home) is the listening app below. `site` (members, about, contact, legal) is the marketing site: a plain black 72px header with the wordmark, white bold links (the current one underlined, never green), a divider and a green pill; no library panel, search or bottom band; content full width on a centered 1180px measure, section titles centered, light bands (`.band-light`) alternating with dark ones, and a black footer with small capital headings. `bare` (join) has no header, panel or footer at all, only the mark and a centered column. On phones the `site` header is the mark, the theme toggle, the green pill and the menu button, with no tab bar.
- **The app shell.** The header sits on the black frame. Below it, at 1100px and wider, a 292px library panel and the main panel sit side by side with an 8px gap and 8px frame around them. The library panel ends with small grey links and an outlined pill. Below 1100px the library panel is gone; below 768px the frame disappears and the main panel runs edge to edge, like an app.
- Inside the panel, content uses a fluid 16 to 32px gutter (`.wrap`) and no max width: rails and grids fill the panel.
- Sections are tight: 20px of padding top and bottom and a section head (title left, "Show all" right). Density is the point; the dark panel gives the eye its rest. The membership page is the one place that reads like a marketing page, with a bigger display title and more air between blocks.
- Rails show five cards on desktop, four on laptops, three on tablets and a little over two on phones, and scroll sideways inside themselves. Grids use `auto-fill` columns of at least 176px.
- Radius: 999px for buttons, chips, search and pills; 50% for round buttons, play buttons and people; 8px for panels, cards, tiles, boxes and the player bar; 6px for covers; 4px for form fields, track rows, plan tags and the bottom band; 24px for the big color blocks.
- Shadows are heavy because they sit on black: covers carry `--shadow-card`, big covers, the disc, the player and menus carry `--shadow-overlay`. Cards themselves have no shadow, only a hover fill.

## Signature elements

Keep at least six on the home page, and the shell, the green play button and the footer band on every page.

1. **The app shell.** Black frame, rounded near-black panels, a library sidebar with filter chips and a list of covers, and a header with the mark, a round home button and a pill search field ("What do you want to hear?").
2. **Cover cards with the rising play button.** A square cover with a heavy shadow, a bold title, a muted line under it. On hover the card fills with `--surface-2` and a round green play button rises into the cover's bottom-right corner. People get the same card with a round portrait.
3. **Tinted page tops.** Show, episode and release pages open with a band in the artwork's tint fading into the panel: a big cover with a heavy shadow, a small kind label ("Podcast", "Album"), a heavy title sized by its length and a meta line with a round avatar and bullet separators (an episode shows its show's name in 24px instead, and its date and length sit above the action row). The action row holds a big green play button, round icon buttons (save is a plus in a circle that turns into a green check) and a small outlined pill ("Follow"). The browse page opens with a tall tinted band and its title at the foot; the artist page opens with a full-bleed picture and the name over it.
4. **The shortcut grid and the wash.** Under the home hero, six compact cards with the cover flush left. Hovering one recolors the gradient wash at the top of the home page to that item's tint.
5. **Browse tiles.** Saturated color blocks with a bold title at the top left and a small cover tilted 25 degrees and cut off at the bottom-right corner.
6. **Lists that play.** Track rows (number, title and artist, duration; on the artist page a small cover after the number) where the number turns into a play triangle on hover and into green equalizer bars when the track plays; episode rows with a cover, a blue dot on the newest, title, two-line description, date and length (or a progress bar for episodes already started), then a save button at the left and a white round play button at the right.
7. **The player bar.** It appears the first time something plays: cover and title at the left, back 15, play or pause and forward 15 above a thin progress bar in the middle, speed and close at the right. On phones it becomes a compact bar above the tab bar with a hairline of progress.
8. **One green.** Green fills only play buttons and the main action; the rest of the buttons are white pills (`.btn.light`) or outlined pills, and plan buttons take their plan's color.
9. **Color blocks and the gradient band.** Membership extras are big saturated blocks (blue, orange) with tilted covers and white text. A magenta-to-blue band with a bold label, one line and a white pill is fixed to the bottom of the window on every page that is not about membership (at 960px and wider; on phones it sits above the footer), and the player bar takes its place once something plays.

## Components

- **Header:** mark and wordmark, round home button, search pill with a browse icon at its right end, nav links in bold grey that turn white when current, a thin divider, the theme toggle (`#theme-toggle`, round) and a white "Join free" pill. Below 960px the nav moves to a bottom tab bar and a full-screen menu sheet; below 768px the search field becomes a round search button.
- **Action-row icons:** shuffle (`[data-shuffle]`, green with a dot when on), save, and a "more" button (`[data-more]`, three dots) that opens a small grey menu with "Copy link" and one related page. Every detail page has one.
- **Membership hero:** black, the display line on the left, a large original picture cut to a circle that bleeds off the right edge behind the headline, a green and an outlined pill and a line of fine print. On phones the circle sits on top and the copy is centered.
- **Artist top:** a small badge line (a blue round mark and the label), the name, and one line of counts taken from the catalog itself (releases, songs), never invented listener numbers.
- **Buttons:** green pill (`.btn`, 48px, 32px side padding); white pill (`.btn.light`); outlined pill (`.btn.outline`); `.small` is 44px; `.xs` is a 32px pill for Follow and sidebar prompts, its hit area still 44px. Pills grow to 104% on hover and press to 97%. Round buttons (`.round`, 48px) and ghost round buttons for icons; green play buttons (`.fab`, 48 or 56px) with the triangle drawn in CSS so it can turn into pause bars; white round play buttons on rows (`.play-sm`).
- **Chips:** 32px grey pills with 14px regular text that turn white with dark text when pressed (`aria-pressed`); the hit area reaches 44px. Used for kind filters, order, library and discography filters and tags.
- **Pills:** small status labels on events: grey for prices, green-tinted for free or RSVP.
- **Date blocks:** a rounded grey square with the month in small capitals and the day in 800 weight.
- **Plan cards:** a dark card (`--surface-2`) with an optional tag in the plan's color flush in the top-left corner, a small brand line with the mark, the plan name at 32px/700 in the plan's color, the price in bold with a grey line under it, a hairline, a dotted list, a full-width pill in the plan's color with black text, and centered fine print. Plan colors are light and saturated so black text works on the button; in the light theme the name uses a darker mix of the same color.
- **Sign-up:** one centered column about 480px wide: the mark, a centered 48px title, full-width fields and choices, a full-width green pill, a muted "Already a member?" line and a small box with the next steps.
- **Forms:** bold 14px labels above 48px fields with a 1px grey inset outline and 4px radius; hover turns the outline to the text color, focus makes it 3px. Errors float under the field in `--danger` with a small round "!" and never move the layout. Choice cards and check pills get a 2px green outline when selected. The success state is a box with a green round check.
- **Toasts:** an inverted rounded box at the bottom center for "Following", "Saved" and "Feed link copied".

## Do's and Don'ts

- Do let the covers bring the color, and tint pages with their artwork. Don't color the interface itself: no colored section backgrounds except the tinted tops, tiles, color blocks, plan accents and the gradient band.
- Do keep green for play and the next action. Don't use green for page or section titles, nav, borders or decoration; a plan's name may be green when green is that plan's color, and perk icons use `--link`.
- Do make every button and chip a pill or a circle. Form fields, rows and tags keep small 4px corners; nothing is fully square.
- Do write titles heavy and let long ones step down a size. Don't add positive letter-spacing or uppercase to titles, and don't use more than one display or H1 per view.
- Do keep rows and rails dense in the listening views. Don't spread them apart with big empty bands; only the membership page breathes like a marketing page.
- Don't add gradients to buttons, glassmorphism on panels, emoji, icon fonts or a light-by-default theme.

## Voice

Warm, plain and close to the listener: short sentences, second person, verbs first ("Start listening", "Show all", "Become a member"). Say what something is, when it comes out and how long it lasts. Titles of shows and episodes carry the personality; the interface around them stays quiet. No hype words, no exclamation marks, no fake urgency.
