# Style guide

The look in one sentence: a white page under a centred block wordmark and one row of section links, a three-column grid of photo-led stories with sturdy serif headlines, short summaries and small time-and-section lines, a ringed red "Live" for what is happening now, dark bands for video, and a few desks (sport, weather, the live news desk) that wear their own colored band.

## Tokens

All values live as CSS custom properties on `:root` in `assets/template.html`, and as data in `tokens.json`. Change them there, never inline. Light is the default and follows the system setting; dark is a complete night edition with the same structure.

| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--bg` (`background`) | pure white | near-black | the page and the footer |
| `--surface` | very light gray | dark gray | live posts, the live summary, the newsletter promo, the scores page, picture wells |
| `--surface-2` | light cool gray | mid gray | gray buttons, topic tags, the format filter, the newsletter bar |
| `--text` | ink | off-white | headlines, body copy, icons |
| `--soft` | dark gray | light gray | summaries (standfirsts) under headlines |
| `--text-muted` | mid gray | light gray | times, captions, roles, most-read numbers |
| `--border` | light gray | dark gray | 1px hairlines under stories, around the section row, above the footer |
| `--rule` | ink | off-white | 2px section rules, the wordmark plate, filled buttons, the current tab underline |
| `--accent` | news red | light red | the live tag, the "News" hub title |
| `--accent-fill` / `--accent-text` | news red / white | deeper red / white | time tabs on live posts, the new-updates button, the live strip line, the live page's "Get in touch" button, the dot after the wordmark |
| `--danger`, `--ok` | red, green | light red, light green | form errors, the success line |
| `--band`, `--band-text`, `--band-muted`, `--band-border`, `--band-accent` | near-black and grays | darker | the watch page, the watch strip, the live header, dark promos, the author head: dark in both themes |
| `--live-on-dark` | bright aqua | same | the live tag on the dark live header |
| `--desk-news`, `--desk-sport`, `--desk-weather` | deep red, sunflower yellow, sky blue | same | the desk bands on the live page, the sport pages and the weather page |
| `--sport-label`, `--sport-live` | green, teal | lighter | section labels and the live tag inside the sport desk |

Red means "now": the live tag, the time tabs and timeline of live coverage, and the live page's own desk band and contact button. The "News" hub title is the one heading in red. Headlines, ordinary buttons and most-read numbers are never red.

Desk colors stay on their desk. Sport pages wear the yellow band with green labels and a teal live tag; the weather page wears the blue band; the live page wears the red band. Everywhere else the page is white, ink and gray, and the pictures bring the color.

Inside `.band` the tokens are redefined (`--bg` becomes the band, `--text` the band text, `--accent` the band red), so every component works on the dark band without extra classes.

## Typography

Two families:

- **Literata** (display), variable weight. Every headline at weight 550 with a slight negative tracking (-0.015em), line-height 1.15 to 1.24, `text-wrap: balance`. It also sets summaries, article text, captions, quotes and the most-read numbers at 400. Article body is 18px with line-height 1.45 at a 640px measure in a 720px column; the first paragraph of an article is bold.
- **Source Sans 3** (body in `tokens.json`), variable weight. Everything that is interface: the section row, meta lines, section heads, labels, buttons, forms, bylines, desk names, scores and tables. Section heads are 15px weight 800 capitals with 0.05em tracking; meta lines are 13px; the section row is 14px at 500 (700 when current). The wordmark plate is 800 with 0.14em tracking.
- **The sport desk and the live feed set headlines in the sans at 700**, as a desk would; the rest of the site keeps the serif.

Scale (measured against the original's proportions): card headlines 18px; the lead story 24 to 28px; dated-list and search headlines 24px; article and live titles 30 to 38px; section page titles 32px in the serif, centred, in ink; summaries 14px on cards and 15px under the lead; small 13px. Headlines are sentence case, plain and specific, without a final period. Summaries are one sentence, at most two.

## Layout, spacing and radius

- **Container:** 1248px with a 16 to 48px gutter; columns separated by a 16px gap.
- **The front grid:** three columns at 1 : 2.05 : 1. Left: two picture cards. Centre: the lead story, a 16:9 picture over a large serif headline, a summary and two or three bulleted related links. Right: four text-only stories between hairlines, live ones first. Under 1100px the lead goes full width (picture beside its text); under 700px it is one column, the lead picture runs edge to edge and side cards turn into thumbnail rows.
- **Rows:** four cards across; two big feature cards across; a picture-and-dark-box promo; a dark strip of video cards that scrolls sideways with the last card cut; most read as five columns of two; four desk columns (a picture story, then three headlines).
- **Section, topic and search pages:** a centred serif title, a filter row, the three-part lead (text, big picture, side card), four cards, then the dated list: time on the left, headline and summary, picture on the right, 1040px wide, under numbered pages.
- **Articles:** one centred column, no rail. The frame is 936px; the headline, byline and text sit in a 720px column inside it and the hero picture takes the full frame.
- **Rhythm:** 48px between blocks, 16px under a section head, 16 to 22px between stacked items. The page is dense; space comes from hairlines and the section rules, not from boxes.
- **Radius:** square everywhere. The only round things are people (initials), the live ring, the play button over a video, toggle switches and the round follow buttons.
- **Pictures:** 16:9 everywhere, cropped with `object-fit: cover`, never framed or rounded.

## Surfaces and depth

- No cards with borders and no shadows on content. Structure comes from 2px rules on top of sections and 1px hairlines under stories.
- Filled surfaces: the wordmark plate, filled buttons, gray buttons and topic tags, the light gray live summary, live posts, newsletter promo and scores page, the dark bands, and the desk bands.
- No decorative gradients. The only gradients are a dark fade where text sits on a picture (the newsletter band, the weather head).
- The menu and the new-updates button are the only things with a shadow (`--shadow-overlay`).

## Signature elements

Keep the first four on every page; the front page shows most of them.

1. **The centred block wordmark.** The name in heavy spaced capitals, reversed out of one solid ink plate, with a small red square at its foot, in the middle of a white bar: menu-and-search on the left; on the right the theme switch, one filled ink button and one plain text link (a primary and a secondary action).
2. **The section row with an underline.** One line of links under the bar, centred, never wrapping; on phones (600px and under) it is hidden and the sections live in the menu. The current section is bold with a 4px ink underline; a hairline divides the sections from "Watch" and "Live", which are plain words.
3. **Serif headlines over a time-and-section line.** Every story: picture (optional), serif headline, a short summary, then "2 hrs ago | Transport" in small gray sans, split by a thin vertical line.
4. **Section heads.** A 2px ink rule across the full width, a small bold capital label under it, a chevron when it links somewhere, and arrow buttons when the row scrolls.
5. **The ringed live tag.** A red ring with a dot and the word "Live" in bold capitals, at the full size of the headline it opens, so its capitals line up with the headline's. On the live page: the red news desk band, a dark header, a gray summary box, and posts that each open with a red time tab on a red rule.
6. **Media badges.** A black square with a white play triangle (video) or bars (audio) and the duration on the bottom-left of the picture; the small picture cards beside the lead use a plain white square with a black triangle instead. The player itself has a round, translucent play button in the middle. Picture credits sit in a small dark box on the bottom-right.
7. **Dark bands.** Video lives on near-black: a full-width strip on the front page and the whole watch page. Dark promos pair a big picture with a dark box of text and an outlined "See more" button.
8. **The dated list with numbered pages.** Time on the left, picture on the right, hairlines between, square numbered page buttons under it.
9. **Desk bands.** A colored band under the section row with the desk's name in heavy capitals, an outlined "Menu" button on its right, and its own row of links split by thin rules; the sport desk adds a black row of sub-links underlined in yellow.

## Components

- **Header (`.site-header`, `.hdr`):** sticky white bar with the menu-and-search button, the wordmark plate, the theme switch, a filled "Newsletters" button and a plain "Send a tip" link (`.hdr-link`). The section row (`.nav`) sits below it and scrolls away with the page; phones hide it.
- **Menu (`<dialog class="menu">`):** slides in from the left: a search field joined to a black square button (Enter or the button opens the search page), the latest matches as you type, every section as a bold row with a chevron (the current one marked by an ink bar on its left), secondary links.
- **Card (`.card`):** 16:9 picture, serif h3, summary, meta line. The whole card is one link (the headline link stretches over it); links in the meta line and bullets stay clickable on top.
- **Lead (`.lead`):** card with a credit on its picture, an h2-size headline and `.bullets` of related links.
- **Text stack (`.stack`), live strip (`.ticker`), most read (`.most`), desk columns (`.desks`):** headline-only variants divided by hairlines or a red timeline line.
- **Scrolling row (`.scroller` with `.arrows`):** four and a half cards across, snap scrolling, arrow buttons that disable at either end.
- **Promo (`.pfeat`):** a 2 : 1 split of picture and a dark `.band` box with headline, summary and an outlined button.
- **Dated list (`.tlist`) and pages (`.pager`):** see Layout. Search results (`.hits`) put the picture on the left with a small section label over the headline.
- **Article:** headline, meta line with Share and Save, byline with an initials circle, a wide 16:9 hero with credit and caption, the serif column with bold underlined inline links, round-bulleted lists, a quote with an ink bar, a related box, an inline video figure, gray topic tags, then "Related" headlines and "More from" as a dated list.
- **Live page:** red desk band, dark header (aqua live tag, headline, updated time, picture), summary box, feed with a "Key posts only" switch, time-tabbed posts, a "New updates" button that waits for the reader, "Show earlier updates", a gray "Send us your pictures" box with a red button, and a useful-links rail.
- **Watch page:** the whole page on the dark band: a centred title, the player (round play button, time, red progress bar) with "Explore more" beside it, title, summary and tags under the player, a scrolling row with a format filter, and podcast rows with square typographic covers and a Listen toggle.
- **Sport desk:** yellow band, black sub-row, a lead with two columns of smaller stories, today's scores, more sport, and a dark newsletter band with a white button and a picture fading in from the right.
- **Scores (`.match`) and table (`.league`):** a gray page, a team search, a row of dates with the chosen day underlined in green, competitions as centred bold headings, white match rows with a colored left edge (yellow finished, teal live, gray to come), home team right-aligned, crest, score split by a hairline, crest, away team, the status under the score; the table with a gray head, bold team names, a big points column, a rule under the play-off places and colored W, D, L form squares.
- **Weather:** blue band with the town search, the town over a darkened picture, a white "Today" card with a yellow top bar, a row of day tabs each with a colored foot by temperature, an hour-by-hour strip (time, icon, temperature, chance of rain, wind in a circle), diamond UV and pollution badges, sunrise and sunset, a map of town labels (black name, white temperature with a yellow foot) and the forecast in words.
- **Author:** a dark head with a colored square plate of initials that overlaps its lower edge, round Follow and Email buttons under the plate, and the person's stories as rows.
- **Newsletters:** a serif title over an ink rule, one row per newsletter (picture, name, schedule with a calendar icon, description, round switch on the right), and a gray bar stuck to the foot of the screen that counts what is switched on and holds the email field and Sign up.
- **Buttons:** square, 44px tall, sans 600. Filled ink for the main action, outlined for "See more" and secondary actions, gray for quiet ones, red only on the live page; hover swaps fill and outline.
- **Forms:** sans labels above square fields with a 1px gray border that turns ink on hover. Errors are red lines that float in reserved space under the field; a red bar marks the invalid field. Success replaces the form with a gray block under a green line.
- **Footer:** white under a hairline: the wordmark, a row of section links, a gray button, a "Follow" row of icon links above a hairline, a row of house links and one line of fine print.

## Do and don't

- Do keep the page white, ink and gray; let pictures bring color, keep red for live, and keep each desk's color on that desk.
- Do write headlines like news: plain, specific, past or present tense. Don't write teasers, puns or questions you then don't answer.
- Do show time on everything (`2 hrs ago`, `14:32`). Don't hide when a story was published.
- Do keep the three-column front with the lead in the middle, and the dated list with numbered pages on section pages. Don't replace them with a hero banner or an endless feed.
- Do keep articles to one centred column; put related stories after the text, not in a rail.
- Don't use condensed headline faces or monospace labels: headlines are a sturdy serif (a bold sans on the sport desk) and labels are plain sans capitals under a rule.
- Don't round corners beyond the few round things listed above, add shadows to cards, or animate pictures.

## Voice

Calm, factual and local. Say what happened, where, when, and what it means for the reader ("what the new timetable means for your commute"). Attribute claims ("the operator said"). Labels are short and literal: "Live", "Most read", "Explore more", "See more", "Key post", "Show earlier updates", "Scores and fixtures". British or American spelling follows the user; the template uses British dates ("23 November") and the 24-hour clock in live posts and fixtures.
