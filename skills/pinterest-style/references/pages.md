# Pages and sections

Every view in `assets/template.html` is a `<div data-view="name">`, reached by `#/name` links. In a framework project each view becomes a real route. The walls, board cards, the close-up, boards and profiles are rendered by the script from the data at the top of the script (`IDEAS`, `BOARDS`, `PEOPLE`, `CATS`, `CAT_LEADS`, `TOPICS`, `COMMENTS`, `POPULAR`); change the data, not the markup.

## Recipes by kind of site

Pick the closest recipe. Keep the order; drop rows the brief cannot fill.

| Site | Views | Home sections, in order |
|---|---|---|
| Idea library or inspiration collection (the template) | home, explore (hub, topic, sub-topic, search), idea, boards, board, curator, saved, about, letter, contact, faq, privacy, terms, 404 | intro with collage, the band with the cropped wall, boards row, one feature row, the sign-up stage |
| Photographer's portfolio | home, explore (subjects as topics, places as sub-topics), idea (one photograph with its story and gear), boards (series), board (one series), curator (the photographer), about, contact (bookings), faq, 404 | intro, band with the cropped wall, series row, feature row, booking stage |
| Interior designer or stylist | home, explore (rooms as topics, materials as sub-topics), idea (one room with sources), boards (projects), board, about, contact (an enquiry with budget and room), faq, 404 | intro, band, projects row, enquiry band |
| Recipe or baking site | home, explore (courses as topics, ingredients as sub-topics), idea (a recipe: the notes become ingredients, steps below; the white label is the total time), boards (collections), board, about, letter, faq, 404 | intro, band, collections row, letter band |
| Craft, pottery or textile maker | home, explore (techniques), idea (a make with materials and steps), boards (techniques or workshops), board, about, contact (commissions), letter, 404 | intro, band, techniques row, commissions or letter band |
| Shop of curated finds | home, explore (kinds of object), idea (one object with a price and where to buy as the source link), boards (edits), board, about, contact, faq, 404 | intro, band, edits row, letter band |
| Mood board for an event, a wedding or a brand | home, explore, idea, board (one per theme), about, contact, 404 | intro, band, themes row |

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Header | `.site-header`, `.header-inner`, `.brand`, `.nav`, `.search`, `#q`, `.search-clear`, `#suggest`, `.header-end`, `#saved-link`, `#saved-count`, `#theme-toggle`, `#menu-open`, `.wide-only`, `.cta` | Three or four nav links at most. `fitNav()` adds `.compact` when the row does not fit, and the media query does the same below 900px; links and Subscribe then live in `#menu`, a `<dialog class="sheet">`. Below 600px the search hides, Subscribe (`.cta`) stays, and `.searching` shows the search as a second row. |
| Phone tab bar | `.tabnav`, `#tab-search`, `#tab-menu`, `[data-saved-count]` | Below 600px only: Home, Search (opens the search row), Boards, Saved with the count, More (the menu sheet). `aria-current` marks the open view. |
| Search suggestions | `#suggest`, `#popular` (chips), `#cat-tiles` (`.cat-tile`) | Filled from `POPULAR` and four categories. Opens on focus, closes on Escape, outside click and navigation. Enter goes to `#/explore?q=`. |
| Category tabs | `#catbar-wrap`, `#catbar`, `.tabbar` | One word per category plus "All"; `aria-current` underlines the open one. Shown on the explore hub and topic pages only. |
| Intro (home, explore hub, about) | `.intro`, `.display`, `.lead`, `.actions`, `.collage`, `.collage-panel` | Headline in six words or fewer per line, one lead, a red and a grey button (home). The collage takes exactly five pictures placed by `nth-child`; on the explore hub it sits in an off-white 32px panel under a `.tag`. |
| Home band | `.band-full`, `.wall-crop`, `#wall-home` | Centred `.h2.heavy`, one lead, the first `HOME_COUNT` ideas cropped by a 32px frame, a grey "See more ideas" to the explore hub. Keep a static copy of the first tiles in the HTML for pages without JavaScript. |
| Wall | `.wall`, `.wall-col`, `.tile`, `.tile-media[data-tone]`, `.photo-tag`, `.save[data-save]`, `.tile-title`, `.by`, `.av[data-u]` | `renderWall(el, list)` writes tiles; `layout(el)` deals them into columns by each picture's ratio and always makes every column, so a short wall starts at the left. Tiles are pictures only (the picture link carries the title as its label); `.wall--titled` adds the title and the person under each, for a person's own ideas. `data-lead` crops the first row to one height. `data-reserve="#id"` keeps the top of all but the last column for that element (the close-up card). |
| Boards row and grid | `.board-grid`, `.board`, `.cover` | Covers use the board's first three ideas. Count, sections (the categories inside it) and the update time come from the data. Two columns on phones. |
| Page head | `.page-head`, `.h1`, `.lead`, `.meta`, `.head-row` | Start-aligned title and one lead; counts in small muted type. |
| Explore hub | `#x-hub`, `#x-boards`, `#x-board-grid`, `#x-wall-sec`, `#wall-explore` | `#/explore`: the intro with the collage panel, four featured boards with See more, then "What's new" and every idea. |
| Topic | `#x-topic`, `#x-panel[data-tone]`, `#x-panel-img`, `#x-ctitle`, `#x-clead`, `#x-related`, `#x-topics` | `?c=<category>`: the photo banner (the category's first idea under a 30% scrim, its tone behind it while loading), boards that hold the category, interest tiles (sub-topics that match it first), "Ideas like this". |
| Sub-topic | `#x-sub`, `#x-stitle`, `.more-menu` | `?t=<word>` from `TOPICS`: start-aligned H1 with a "⋯" menu (copy link, back), "+" chips, the wall with a cropped first row. |
| "+" chips | `#x-plus .chip[aria-current]` | `?w=<word,word>` adds words to the sub-topic; only words that still find something are offered; a chosen chip turns ink and its plus turns into a cross. Every word must match. |
| Search | `#x-search`, `#x-qtitle` (visually hidden H1), `#x-filter`, `#x-refine .rchip`, `#x-board-results`, `#x-count`, `#x-empty`, `#x-suggest` | `?q=<words>` searches title, description, category, person and the boards an idea is on (every word must match). Refinement chips: the categories in the results (`&c=`), then sub-topic words that narrow them, each with the first matching picture and its tint. The filter menu switches to `&type=boards` (board cards). No results shows chips of popular searches. |
| Close-up | `.closeup-area`, `#closeup`, `#d-media[data-tone]`, `#back`, `#d-img`, `#d-tag`, `#d-like`, `[data-share]`, `.more-menu`, `#d-board`, `#d-save`, `#d-source`, `#d-title`, `#d-desc`, `#d-notes`, `.person`, `[data-follow]`, `#d-ccount`, `#d-comments`, `#d-comment`, `#d-send`, `#wall-related` | `?id=` picks the idea. The board picker decides where Save puts it. Comments come from `COMMENTS` (name, text, optional picture id of the reader's version); a new comment stays on the page until it reloads. Related ideas: same category first, then the same person. With four or more columns the card is placed over all but the last column and the wall flows around it. |
| Board | `.page-hero`, `#b-title`, `#b-meta`, `#b-desc`, `#b-who`, `#b-follow`, `#b-cover[data-tone]`, `#b-img`, `#b-sections`, `#wall-board` | `?b=` picks the board. Section chips are the categories inside the board, shown when there are two or more. |
| Boards list | `[data-filter="curator"]`, `#all-boards [data-curator]`, `#boards-count`, `[data-empty]`, `[data-reset]` | Filter chips by person, a live count and an empty state. |
| Profile | `.page-hero.is-profile`, `#p-av`, `#p-name`, `#p-handle`, `#p-stats`, `#p-bio`, `#p-follow`, `#p-cover`, `#p-img`, `[role=tab]`, `#pane-boards`, `#pane-ideas`, `#wall-curator.wall--titled` | `?u=` picks the person; their `cover` idea fills the cover. Boards is the first tab; `?tab=ideas` opens the ideas. Arrow keys move between tabs. |
| Saved | `#wall-saved`, `#s-count`, `#s-clear`, `#s-empty` | Newest first, from the `fernwick-saved` store key. |
| About | `.split`, `.collage`, `.features`, `.feature`, `.feature-panel`, `.people` | Story beside a collage, three feature rows (panel with two pictures, H2, a line, a red button), the people. |
| Home sign-up stage | `.stage` (last on home), `[data-form="join"]`, `#h-email`, `[data-success="join"]` | Email only, a full-width red button and a link to the letter page for subjects; it sits right on the footer. |
| Signup (the letter) | `.stage`, `.stage-wall`, `.stage-inner`, `.mark-tile`, `[data-form="signup"]`, `.group[data-min]`, `.opt` | The display H1 in white over a dimmed wall of eighteen pictures; the card holds email (required), name, at least one subject, how often, a full-width red button; the success panel repeats the email, frequency and subjects. |
| Contact | `[data-form="contact"]`, `#c-topic`, `#c-link`, `#c-message[data-min]`, `#c-own[data-needed-for]` | `?topic=` preselects. The link must be a full URL; the message needs 20 characters; sharing work requires the permission tick. |
| FAQ | `.faq`, `details`, `summary` | Hairline rows, a plus that turns 45 degrees. `?at=<id>` opens at a question's position. |
| Footer | `.site-footer` (`.light` for a light one), `.footer-grid`, `[data-form="newsletter"]`, `.inline-form`, `.footer-bottom` | Wordmark and one line, two lists, the letter signup, the legal line. |
| Toast | `#toast-slot`, `.toast` | Written by `toast(html)`; disappears after a few seconds. |
| 404 | `data-view="404"`, `.notfound` | One display line, one sentence, two buttons. |

## Routing and state

- Links that start with `#/` change the view; `?key=value` after the view name is passed to it (`#/idea?id=loaf`, `#/explore?c=clay`, `#/explore?t=linen&w=oak`, `#/explore?q=lamp`, `#/explore?q=bread&type=boards`, `#/board?b=weekend-bakes`, `#/curator?u=juno&tab=ideas`, `#/contact?topic=share`).
- The `titles` map sets the document title per view (ideas, boards, people, topics and searches set their own), and the `section` map keeps the right header link highlighted on child views (`idea` under Explore, `board` under Boards, `curator` under About). Update both when you add or rename views.
- Saves, follows, likes and the theme are kept with the sandbox-safe `store` wrapper. On a real site with accounts, keep the same buttons and swap the storage for the user's saved list.
- In a framework project, replace the router with real routes (one per idea, board, person, topic and search), render the wall on the server with the same CSS columns, and run `layout()` after hydration.
