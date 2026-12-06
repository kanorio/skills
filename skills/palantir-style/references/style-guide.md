# Style guide

The look in one sentence: charcoal and white pages where the company name is set so large in a plain grotesk that the frame crops it, dark panels carry thin white line drawings of aircraft, ships, trains and buildings with leader lines to small labels, captions are tiny monospace capitals behind a hairline, products stand in a numbered hairline index in a light weight, and calls to action are wide grey bars with an arrow.

## Tokens

All values live as CSS custom properties on `:root` in `assets/template.html`, and as data in `tokens.json`. Change them there, never inline. Light is the default and follows the system setting; dark has the same structure.

| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--bg` (`background`) | white | charcoal | the page, form fields, the selected panel tab |
| `--band` (`surface`) | very light grey | a step lighter than the page | grey bands behind the featured panel and the photo-and-card row, quote cards, value cards |
| `--bar` (`bar`) | light grey | mid charcoal | the grey bar button, nothing else |
| `--text` | charcoal | near-white | headlines, body text, outlines of buttons and chips |
| `--muted` (`textMuted`) | mid grey | light grey | leads, meta lines, captions, field labels |
| `--faint` | pale grey | dark grey | statement words before they ink in, unlit list rows, chip outlines |
| `--line` (`border`) | hairline grey | dark hairline | every divider: rows, index, footer, panel caption strip |
| `--accent`, `--accent-text` | charcoal on white | near-white on charcoal | filled buttons, the skip link |
| `--ink`, `--ink-2`, `--ink-text`, `--ink-muted`, `--ink-line` | charcoal, a lighter charcoal, near-white, grey, dark hairline | a deeper charcoal | the strip, menu, search, dark pages, dark panels, the dark bar button: dark in both themes |
| `--signal` (`signal`, `inkSignal`) | deep violet | light violet | focus rings, the live dot and the action in the product console, the second label of the switchover panel. It is darker on white and lighter on charcoal so it always meets 3:1. |
| `--danger` | deep red | light red | form errors only |

Any element with `class="ink"` becomes a dark surface: it redefines the same tokens, so everything inside it (buttons, chips, lines, fields) follows without extra rules. The posters are the only other colour: blue, red, green, orange and slate fields in the `COLOR` map in the script.

## Typography

Two families:

- **Geist** (headlines and reading text), variable 100 to 900. Headlines are 400 with tight tracking and Title Case, never bold. The giant words are 500 or 560, up to 208px, line-height 0.8, tracking −0.05em, and are cropped by the frame. Page titles (`.t-page`) run up to 100px, section heads (`.t-sec`) up to 50px, sub heads (`.t-sub`) up to 34px, mid heads (`.t-mid`) up to 26px. Product names in the numbered index are 300 at up to 80px. Reading text is 16 to 18px at line-height 1.45 to 1.55; leads are 18px.
- **Martian Mono** (captions), variable weight and width. Every caption, field label, poster meta line and footer column head is 10px, 500, in capitals with 0.04em tracking (`.cap`). The caption strip under the dark panel is 9px, 700, widened to 112.5% and tracked 0.12em. Never set a sentence of reading text in the monospace.

Headlines use Title Case ("Where to Start", "Notes From Five Control Rooms"), captions use capitals through CSS, buttons use sentence case or Title Case and never capitals, except the footer's pill chips.

## Layout, spacing and radius

- **Container:** 1600px wide with a 16 to 30px gutter (`.wrap`, `--gut`). Photographs, the hero and dark pages run edge to edge.
- **Section rhythm:** 64 to 100px between sections (`--sec`). Page heads (`.phead`) put the title on the left and the lead in a 440px column on the right, aligned to the top.
- **Rows, not cards:** most content sits in full-width rows divided by hairlines (`.rows`, `.pair`, `.index`, `.series`, `.jobs`, `.acc`). Two columns inside a row: a title on the left, text and a line link on the right.
- **Grids:** stories in four columns, posts and segments in three, value cards and contact ways in two. Under 1024px four becomes two; under 768px everything stacks.
- **Radius:** buttons, fields, square icon buttons and photographs are square. The featured panel and posters have 2px corners, grey bar buttons and outlined cards 4px, the product console 6px. Only chips (60px) and the arrow circles are round. Quote cards have one corner cut off on a diagonal.

## Surfaces and depth

There are no shadows except one under the tilted product console. Depth comes from three flat surfaces: white, the light grey band, and charcoal. A front page alternates them: photo, grey band holding the dark panel, white statement and index, grey band with photo and card, white quotes. Whole views can be dark: the platform and the industries index carry `class="ink"`, the footer and the header follow them. In the dark theme white becomes charcoal, the band a step lighter, and charcoal surfaces a step deeper.

## Signature elements

1. **The cropped giant word.** The company or product name at up to 208px in Geist 500 sits on the bottom edge of a full-bleed photograph or a dark page, so the frame cuts its descenders. A second giant pair (`Harbor × Hours`) sits at the foot of the dark panel, cropped by its bottom edge, joined by a thin cross icon.
2. **Monospace caption stacks.** Next to the giant word, two to four captions in mono capitals, each behind a 1px hairline on its left (`.capstack`). Under the dark panel, a three-column strip of tiny wide mono capitals (`.capstrip`).
3. **Line drawings with leader labels.** Thin 1px white drawings of the customer's machines on a dark panel: side elevations of an aircraft, a ship and a train with a label underlined on the left; a trio of turbines; an isometric building with a labelled legend. Never filled, never shaded.
4. **The numbered hairline index.** Product names in Geist 300 at up to 80px, one per row behind a hairline, a one-line description below, and a small `/0.1`, `/0.2` number on the right. The name slides right on hover.
5. **The ink-in statement.** One centred paragraph at section-head size whose words turn from pale grey to charcoal as the reader scrolls. On the platform page, a numbered list of capital phrases lights up row by row the same way.
6. **Grey bar buttons.** Wide 188px-tall bars, one grey and one charcoal, a large label top left and an arrow top right; on phones they shrink to 60px. Used once per page at most, at the end of the front page and the platform page.
7. **Cut-corner quote cards.** Grey cards in a scroll rail with the organisation in capitals, the quote, and the person below; the top right corner is cut on a diagonal. Round outlined arrow buttons above the rail. The front page and the impact index each carry a rail; each arrow pair scrolls the rail in its own `[data-rail]` block. The impact rail uses wider cards (`.qrow.wide`, about 450px) with a 17px quote and a rule under the organisation.
8. **Typographic posters.** Where there is no photograph (posts, explainer parts, some stories), a coloured field with a mono meta line under a hairline, a short title in Geist and one geometric motif: dots, rings or bars. The title sits on a knock-out of the poster colour (`.pt span`), so a motif stops at the words instead of running through them. On phones the poster grids drop to one column, so the title stays at its normal size beside the motif.
9. **The four-column footer.** A left column of copyright, cookie link, region codes and pill chips in capitals; four columns of links under mono capital heads.

## Components

- **Announcement strip** (`[data-strip]`): a 40px charcoal line with one sentence and a link, a close button, remembered in storage.
- **Header** (`.top`): the mark and name, a breadcrumb in grey, a wide outlined "Get Started" button (205px), square outlined search and menu buttons and a square theme button; on inner pages a second row of small links to the pages of the current section (`.subnav`, filled from the `SUB` map: the products' parts on the platform page, every industry, every story, the post categories, the careers sections), with the current one in the text colour. The front page and the 404 have no second row, and the row never repeats the whole site. Over a photograph it turns transparent with white text and a white button; on dark views it turns charcoal. On phones the actions move to a bar fixed at the bottom of the screen: menu and search on the left, the button on the right.
- **Menu and search** (`dialog.sheet.ink`): full-screen charcoal sheets. The menu keeps the header's Get Started button and search square beside its close button, sets the views at about 34px, and has three columns: the views with each product indented under the platform, the latest posts, and a short industries note with quick links; the search filters an index of every view, industry, story and post as you type.
- **Featured panel** (`.feat`, `[data-panel]`): text tabs above a charcoal panel; the selected tab sits on white. Inside: a capital label, a title with a diagonal arrow icon, the drawing area, previous and next square buttons, the caption strip and the giant pair. Arrow keys move between tabs.
- **Line link** (`.ln`): small text with an arrow at the right end of a 1px underline across the column. The arrow moves right on hover. The standard "read more" in rows.
- **Buttons:** `.btn` outlined, 40px tall, square, fills with the text colour on hover; `.btn.fill` filled charcoal; `.btn.lg` 52px; `.sq` 44px square icon button; `.tag` small capital outlined label with 4px corners; `.chip` pill filter with a pressed state filled charcoal.
- **Product screens** (`.paper`, `[data-shot]`): a light band inside a dark page so the platform alternates dark and light. A sticky heading on the left; on the right, stacked items, spaced wide apart, of a sentence, a segmented capsule switch (Video, Details) in the 14px body face and either a large still of a light product screen (title bar, timestamp, a play mark, a scrubber line) or a short list of facts.
- **Product console** (`.console`): a dark mock screen tilted back in perspective with a tab bar, a side list, a map of lines, a pop-over card with one violet action and a feed. Pure HTML and SVG, no screenshot.
- **Boxed tabs** (`.btabs`, `.btpanel`): square outlined tabs with a number and a mono label above a bordered panel of title, text, a list and a drawing.
- **Outlined cards** (`.c2`): 4px corners, a title with a circled arrow, a short sentence; used in pairs at the end of the platform page.
- **Forms** (`.form`, `.fld`): mono capital labels above fields that are only an underline, a boxed textarea, a custom select arrow, a checkbox, a submit `.btn` and a small privacy note on the right. Errors appear in reserved space under the field in red; success replaces the form with a short panel under a charcoal rule that takes focus.
- **Accordion** (`.acc`): questions at mid-head size between hairlines with a plus that turns into a cross.
- **Typed headline** (`.typed`): two short lines that type themselves once, with a blinking caret on the second; used on the careers page only.
- **Role tabs and job filter** (`.rtabs`, `.jfilter`, `.jobs`): underlined text tabs with a small count, two selects with a live count, and job rows of title, team and city.

## Do and don't

- Do let the giant words crop at the frame; don't shrink them to fit or wrap them onto two lines.
- Do keep captions in mono capitals at 10px; don't use the mono for headlines or body text.
- Do keep headlines at 400 or lighter; don't use bold anywhere except the panel caption strip.
- Do draw machines and buildings as 1px line drawings; don't use stock illustrations, icons as pictures, gradients or 3D renders.
- Do separate content with hairlines; don't box every block in a card or add shadows.
- Do keep the palette charcoal, white and grey; don't add an accent colour to buttons or links.
- Do use the grey bar buttons once at the end of a page; don't use them inline in body text.
- Don't depict weapons, soldiers, targets or surveillance, even if the brief is about security; show the systems and the people who operate them.

## Voice

Plain, confident and specific, written by engineers for operators. Headlines are short and concrete in Title Case ("Results, Site by Site", "Ten Days on Site, Then Everything Else"); sentences carry the sample's own numbers, places and dates (63 sites, nine countries, a 1996 system switched off in 41 nights) and name the thing and the result ("Crane plans are drafted by agents and approved before the vessel is alongside"). No exclamation marks, no superlatives, no buzzwords. Numbers carry their unit. Customer quotes describe a before and an after in one or two sentences.
