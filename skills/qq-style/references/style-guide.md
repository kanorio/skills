# Style guide: QQ style

The look in one sentence: a home page that is exactly one screen of night aurora seen through vertical fluted glass, with one glowing, widely spaced white title, a big frosted white pill, a row of platforms and the footer resting on the glass; inner pages that switch to pale ice and dawn glass with dark text and bright blue pills, grey sidebars and grey rounded panels, and one centred footer line everywhere.

## Tokens

All values live as CSS custom properties on `:root` in `assets/template.html` and as data in `tokens.json`. Change them there, never inline.

| Token | Light | Dark | Use |
|---|---|---|---|
| `--bg` | white | deep night blue | page background, header bar, dropdown, the story page |
| `--surface` | very light grey | a step above the page | sidebars, grey panels, filled inputs, chips, plan cards |
| `--surface-2` | light grey | lifted night blue | the selected version in a sidebar, hover |
| `--text` / `--text-muted` | near-black / cool grey | soft white / light grey | headings and body / captions, dates, descriptions |
| `--border` / `--border-strong` | hairline / outline | the same roles in dark | header rule, list rows, sidebar edge / focus outlines |
| `--accent-bright` | the one bright azure | the same, a little deeper | every filled button: download, story, build, form and row buttons |
| `--accent` / `--accent-hover` | the same azure, darker | a light azure | small text only: links, the current header item, tags and badges |
| `--accent-text` | white | night blue | text on `--accent` |

**One blue, readable.** The bright azure is about 3.4:1 against white, which passes only as WCAG large text. So every filled button label is at least 19px bold (or 24px and up), and small blue text (16px links, the current menu item, 13px tags) uses the darker `--accent` (about 4.7:1). Keep that split when you resize anything: a 16px label on the bright azure fails.
| `--ink` | near-black | the same | text on the white pill and on pale glass |
| `--pill` | white at 82% | the same | the frosted pill on the night aurora; it stays white in both themes |
| `--flute` | 36px (22px on phones) | the same | the width of one glass flute; larger surfaces set 40 to 52px |

**Glass palettes** are separate from the page colours. Each is seven stops (`--a0` top, `--a1` upper body, `--a2` and `--a3` two colour fields, `--a6` the middle, `--a5` and `--a4` the foot), set by one class:

| Class | Where | Mood | Text on it |
|---|---|---|---|
| `.au-night` | the home hero and the 404 only | indigo top, teal and violet fields, sky middle, peach and pink foot | white, glowing |
| `.au-ice` | download, sign-up, help and events heads, the featured plan | white top, sky fields, saturated sky foot | `--ink`; white in dark mode (deep blue glass) |
| `.au-dawn` | the stories banner, the about head, the story page backdrop | sky top, lilac and pink, a near-white foot | `--ink`; white in dark mode (dusk) |
| `.au-tide`, `.au-ember`, `.au-lilac` | story covers, figures, the phone frame | sea, plum and coral, violet | none (pictures) |

Add `.fade` to a pale band that ends in the page: its last 110px dissolve into the background.

## Typography

- One family: **Sora**, variable weight, for everything. Code uses the system monospace stack.
- **The glowing title** (`.glow`): weight 400, letter-spacing 0.16em, pure white, a three-layer white and pale blue halo. Only on the night aurora (home hero, 404). Home title 44 to 78px; it stacks into two lines below 820px. Centred tracked titles carry `margin-right: -0.16em`.
- **The download title** (`.dl-title`): the same wide tracking (0.16em) at weight 500 in `--ink`, 36 to 64px, centred on pale glass. No glow.
- **Inner headings** are solid and plain: H1 32 to 40px, H2 26 to 40px, H3 18px, all weight 600 with normal letter-spacing. Section titles on lists are two lines at H2 size: a category, then a short line (`.sec-title` with two spans).
- Body 16px, line-height 1.7. Story panels 17px, line-height 1.8. Card titles 18px at 500 with the date right-aligned in 14px grey; card lines 14px grey.
- Header items 16px with 0.02em tracking. Footer 14px: links at 600, copyright in grey.

## Spacing, layout and radius

- **One-screen views**: home, download, sign-up and 404 fill exactly one screen (`.screen`, 100svh minus the header). Nothing sits below them; the footer is laid on the glass at the bottom (`body.solo`).
- Content sits in a 1200px column (`.wrap`); the stories list uses a narrower 992px column (`.slim`), legal text 720px (`.narrow`), the story page 720px. Sections are separated by 56 to 96px.
- Pale heads (`.pagehead`) run full-bleed, text on the left, one or two frosted shapes on the right, and fade into the page.
- Release notes are a 320px grey sidebar beside one document; help is a 260px topic column beside the question list.
- Radius: 12px inputs, form buttons, cards, covers and the search field; 16px the sign-up card; 28px grey panels, plan cards and the story page; pills for header-free actions (download pills, story pill, chips, small row buttons).

## Surfaces and depth

- Pages are flat white (or night blue). Colour lives in the glass; everything else is white, grey and one azure.
- The glass is drawn, not blurred: a repeating faint highlight and shade every `--flute` pixels, and a scaled, shifted copy of the light through every other flute, so each flute reads as its own strip of colour. No `backdrop-filter` on the glass.
- Frosted shapes are large white silhouettes blurred behind the glass: one huge and very soft on download pages, five or six scattered on the stories banner, one or two on heads and covers.
- Grey panels (`--surface`, 28px) carry grouped content on white: story sections, the "how it works" box, values, plans. Cards have no shadow. Shadows are reserved for the white pill, the dropdown, the scan card and the sign-up card.

## Signature elements

Keep the first four on the home page, and the pale glass on inner pages.

1. **Night aurora through fluted glass** (`.aurora.au-night` + `<i class="flutes">`), drifting slowly on the home hero (`.live`).
2. **The glowing tracked title** (`.glow`), one per night surface.
3. **The big frosted white pill** (`.pill.lg`, 80px tall, about 32px text, a line download icon) with a version line under it.
4. **The platform row with the footer on the glass** (`.plats` above `.foot`): six icon-and-name links in muted ink; phones show a scan card on hover or focus (`.qr`); on phones the six sit in one row with the label under the icon.
5. **Pale ice glass with a dark title and the bright azure pill** (`.dl`, `.btn.xl`): one screen per platform, with a two-line update note and "More release notes", the version line and a row of text actions split by hairlines (`.bar`). Several builds sit side by side as 48px pills with a blue halo (`.btn.halo`).
6. **The stories banner**: dawn glass with scattered frosted shapes, a date, a two-line title, one grey line and a 52px azure pill, all on the left.
7. **The story page**: a white 28px-radius page over the stories list itself, blurred and dimmed together with the header (no footer below), grey panels inside, a white round close button beside it and round previous and next buttons at the screen edges.
8. **The release-notes layout**: a grey sidebar with platform groups that open one at a time and a list of versions, beside one plain document.

## Components

- **Header (`.top`):** a 64px white bar with a hairline; mark and wordmark left, then the menu right after it in equal-width items (about 120px each, text centred), the current item in azure. Two dropdowns (`.dd`): Download (platforms, a divider between phones and computers) and Support (account, help, contact, privacy), white with rounded lower corners and small line icons. While a dropdown is open the page below blurs. The theme button sits at the far right. Below 1100px the items move into a full-height sheet of 72px rows with grey text.
- **Buttons:** `.pill` / `.pill.lg` (white, on the night aurora); `.btn.xl` (80px azure, download); `.btn.md` (52px azure, story banner); `.btn.halo` (48px azure with a halo, several builds); `.btn` (azure pill, 16px); `.btn.line` (outlined); `.btn.block` (full-width, 12px radius, every form submit); `.bar` (text actions with hairline dividers).
- **Story card (`.card`):** a 5:4 cover with 12px corners (glass and a frosted shape, or a photograph), then the title with the date on the right, then one grey line. Three per row; "View more" with a chevron under it adds three more.
- **Night row (`.night`):** a large light date, a title with venue and time icons, a status badge, a small pill.
- **Chips (`.chips`):** grey filled pills (`--surface-2`); the chosen one fills with `--text`.
- **Quiet buttons (`.btn.soft`):** the same grey pill for secondary actions ("Download" on a free plan, "Join the waitlist"). There are no outlined buttons.
- **Plan card (`.plan`):** a grey 28px panel; the featured plan is ice glass with a small azure tag.
- **Forms:** labels above 48px filled grey fields with no border and 12px corners, an error line reserved under each field (`.err`, so nothing moves), option tiles that outline in azure when chosen, a full-width submit, and a grey success panel with a round check.
- **Help:** a short ice band (about 120px) with the title and one line; a filled search field above the questions; topics as bold 18px buttons in a left column (the chosen one azure) and questions as hairline rows with a chevron on the right.
- **Footer (`.foot`):** one centred line of bold links split by hairlines, then the grey copyright. No columns. On release notes it sits in the document column under a hairline while the grey sidebar runs to the bottom (`body.sided`); the story page has none.
- **Phone menu (`#sheet`):** full-height white rows; rows with children (Download, Support) carry a chevron that opens their links in place.
- **Download on a phone:** computer platforms show "Open this page on a computer" and the page address with a copy button instead of the download pills.

## Do and don't

- Do keep the home page to one screen: title, pill, version line, platform row and the footer on the glass. Don't add sections below it; put content on inner pages.
- Do use the night aurora and the glow only on the home hero and the 404. Inner pages use pale ice or dawn glass with dark text, or no glass at all (release notes, legal, contact, pricing).
- Do put the azure pill on white and on pale glass; don't put it on the night aurora (that is the white pill's place).
- Do use grey pills for secondary actions; don't use outlined buttons.
- Do make every form submit a full-width 12px button; keep pills for actions outside forms.
- Do keep cards flat: cover, title and date, one line. No shadows, no borders.
- Don't use `backdrop-filter` on the glass layers, animate background-position, or animate anything but the home hero.
- Don't use platform or store logos, mascots or characters in the frosted shapes; names, generic device icons and simple objects only.
- Don't use emoji as icons.

## Voice

Calm, short and kind. Two or three words for a title ("rest easy"), one plain line under it. Labels say what happens ("macOS download", "More release notes", "View more"). No hype, no exclamation marks, no em dashes, no lorem ipsum.
