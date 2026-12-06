# Pages

Every view is a `<section class="view" data-view="…">` (the story and the photo essay are `<article>`) inside `<main>`, shown by the hash router. The router sets `body[data-view]`, the document title and `aria-current` on the category row and tab bar. Routes:

| Route | View | Built from |
|---|---|---|
| `#/` | `home` | static bands, lists from `STORIES` and `SERIES` |
| `#/section?c=environment` | `section` | `SECTIONS` (sub-topic tabs), `STORIES`, four per page |
| `#/latest` | `latest` | `STORIES` sorted by date, section tabs, Load more |
| `#/topics` | `topics` | `SERIES`: the newest series featured, the rest as rows |
| `#/topic` | `topic` | static series page; chapters from `SERIES.intake` |
| `#/story` | `story` | static long-form article |
| `#/photo` | `photo` | static photo essay on navy |
| `#/photos` | `photos` | photography front on navy: carousel of `PHOTO_FEATURE`, two-column list |
| `#/people` | `people` | `PEOPLE`, filtered by the search field |
| `#/author?id=mira` | `author` | `PEOPLE[id]` and that person's `STORIES` |
| `#/search?q=water` | `search` | `STORIES` and `SERIES`, tabs All / Stories / Series |
| `#/about` | `about` | static markup inside the red frame |
| `#/support` | `support` | static markup, form card |
| `#/newsletter` | `newsletter` | static letters, signup form |
| anything else | `404` | static markup |

Without JavaScript every view shows in order with its static content (the first strip cards, the editor's pick, the series page, the full story, the photo essay, about, support and newsletters); lists built from data stay empty.

## Recipes

**Nonprofit newsroom or investigative outlet (the template).** Home, section, latest, series index, series, story, photo essay, journalists, author, search, about, support, newsletters, 404.

**Magazine or long-form journal.** Sections become departments, series become issues (the series page lists an issue's pieces as chapters), the support view becomes subscriptions with the three tiers as print, digital and patron.

**Research institute or think tank.** Stories become reports and briefs, the data desk becomes the data library, authors become fellows, the photo essay becomes a field-notes feature; keep the method box on every report.

**Documentary photographer or photo agency.** Lead with the photography front and the photo essay view, use the series index as the project list, drop opinion and data bands from the home page.

**Local news site.** Sections become towns and beats, the right-edge index becomes Today / Council / Schools / Courts, and the ask names the reporters it pays for.

## Section anatomy

### Header (`.site-head`, on every view)
`.head-top`: `.brand` (mark symbol `#mark`, wordmark, two-line tagline hidden under 420px), `.motto` (hidden under 1200px), `.head-actions` with the outlined Newsletters pill, the red Donate pill, search, saved (`#saved-count` shows saved stories), `#theme-toggle`. `.head-nav`: the menu button (`[data-open-menu]`) and `.cats`, the category row between hairlines, scrolling sideways when it does not fit. Under 760px `.head-nav` hides and `.tabbar` (Home, Latest, Series, Search, Menu) is fixed at the bottom. On `#/photo` and `#/photos` the header turns navy. On phone story pages `.readbar` (text size, share, save, related, series) replaces the tab bar. `#menu` is the full-screen drawer with a search field and three link columns; Escape closes it.

### Home
1. `#strip`: six recent stories (`FRONT`), picture or chart, label, title; one of them is a data story. Sideways scroller on phones.
2. `#picks`: chip label, the featured story centred (label, title, dek, 16:9 picture); `.feature-side` links name the previous and next picks and step through `FEATURED`.
3. `#series`: the current series, centred title and intro, three chapter cards (`data-list="intake"`), "More from …" link.
4. `.support-band`: bronze band with one sentence and a white pill.
5. `#opinion`: four opinion cards.
6. `#desks`: grey band, one story per section with the section name above and "More …" below (`data-list="desks"`); each desk skips stories already shown higher on the page, so a picture appears at most twice on the front page.
7. Series pairs (`data-list="pairs"`): two series side by side, title above the picture.
8. `.listen`: podcast strip with a drawn waveform (`[data-wave]`) and a bronze pill.
9. `#photos`: full-width mosaic (`data-list="mosaic"`), one wide picture over two (`tunnels`, then `block7` and `op-wind`), titles appear on hover and stay on phones; a "More photography" link opens `#/photos`.
10. `#data`: three data stories with chart symbols (`#c-bars`, `#c-dots`, `#c-line`).
On phones the series, opinion, desks, pairs and data bands become sideways scrollers, which keeps the front page close to the reference's length.
`.v-index` is the vertical red index on the right edge at 1300px and wider; its links scroll to the band IDs.

### Section, latest, search, author
`.page-title`, `.tabs` (buttons with `aria-pressed`), then cards (section) or `.row` items (latest, search, author). Section pages paginate (`#sec-pager`); latest shows six and loads four more per click (`#latest-more`, a dark pill); search reads `q` from the hash and filters as you type; the author page shows `.author-card` and the person's stories.

### Series index and series
Series index: `.s-feature` for the newest series with three mini stories (`data-list="intake-mini"`), then `.s-row` items with pagination. Series page: `.hero` full-bleed picture close to one screen tall (up to 900px) with gradient, date, centred title and white rule; `.intro` centred serif text; `.folded` card "How we reported it"; `.credits` under a red rule; `#chapters` brown band with numbered chapter cards.

### Story
`.story-head`: gold outlined series tag, title, dek; 16:9 hero figure with caption. `.story-body`: `.story-meta` (corner brackets; category, published, words, photos, editor, tags in grey outline) with `.tool-rail` (text size `[data-size]`, save `[data-save]`, copy link `[data-share]`), and `#prose`: serif `.lede` paragraphs, bold and lighter than the sans body, `#squiggle` divider, paragraphs and `h2`s, `.break` figure (pulls out on wide screens, caption at the side), `.datafig` bar chart (`.bars`), `blockquote` with `cite`, `.method` box. Then `.ask` and `#related` (`data-list="related"`), the target of the reading toolbar's Related button.

### Photo essay
`.photo-hero` full-height picture with title and chip, `.photo-body` meta and short text, `.plate` figures (picture and side caption) alternating with short text, `.ask` in white, related photography, `.blackbar` "More stories".

### Photography front
`.photos-view` on navy: `.photos-title`, `.carousel` (picture `[data-c-img]`, translucent white `.c-card` with label, title and dek, arrow buttons `[data-c]`, dots), `.photo-list` (`data-list="photo-list"`, picture beside date and title, two columns, one on phones), and a black `.blackbar` "More" link. The carousel steps through `PHOTO_FEATURE` only when an arrow is pressed.

### People and about
People: title, search field (`#people-q`), avatar grid (`#people-list`, links to author pages). About: `.about-frame` (12px red border), `.about-intro` with the stacked title and a highlighted sentence, numbered `.a-sec` sections (What we do, Newsroom with `#staff`, Recognition, Milestones) with bronze bars under the headings, and contact lines.

### Support and newsletters
Support: `.give-hero` (picture, eyebrow, title), `.beliefs` (numbered red squares), `.tiers`, `.uses` (icons and percentages), `.faq` (`<details>`), and the sticky `.form-card` (`#give-body`, `#give-done` success state), then `.manifesto`, a full-bleed dark photograph with one white serif sentence. Newsletters: `.letters` cards with Subscribe toggles (`[data-letter]`), `#nl-form` email signup, `#nl-done` success.

### Footer
`.site-foot`: brand, one sentence and an outlined Support pill; three link columns; copyright line and four social icons.
