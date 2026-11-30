# Pages and sections

Every view in `assets/template.html` is a `<div data-view="name">`, reached by `#/name` links. In a framework project each view becomes a real route.

## Recipes by kind of site

Pick the closest recipe. Keep the order; drop rows the brief cannot fill. Every view except home and 404 opens with a page panel.

| Site | Views | Home sections, in order |
|---|---|---|
| Festival or outdoor event (the template) | home, lineup, passes, plan, news, post, faq, about, contact, privacy, terms, 404 | hero with the poster, beads over three landscape cards, stage rows, night band |
| Concert series, tour or club season | home, lineup (as dates), passes (as tickets per show), news, post, faq, privacy, 404 | hero with the poster listing dates and venues instead of days, landscape cards (getting there, doors, accessibility), night band |
| Conference, fair or market weekend | home, lineup (as program), passes, plan, faq, about, contact, privacy, terms, 404 | hero with the poster listing speakers or makers, landscape cards, stage rows as rooms or halls, night band |
| Venue, campsite or retreat | home, plan (as visit), passes (as stays or rates), news, faq, about, contact, privacy, 404 | hero with the poster as this season's calendar, landscape cards (arrive, stay, eat), stage rows as spaces, night band |
| Wine, food or garden brand with seasonal events | home, news, post, lineup (as events), about, contact, privacy, 404 | hero with the poster as the season's events, landscape cards (visit, shop, join), night band |

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Header | `.site-header`, `.brand`, `.brand-dates`, `.nav`, `.nav-item`, `.nav-link[data-views]`, `.drop`, `#theme-toggle`, `.find-btn`, `#menu-open` | Brand, dates, three to five menu items that each link to a view and open a dropdown of tiles on hover and focus, a small theme toggle, one primary button and the search button. `data-views` sets `aria-current` (no color). Below 1040px the menu button opens `#menu`, a full-screen `<dialog class="sheet">` whose groups the script builds from the header (`[data-sheet-nav]`), plus a Search row. |
| Search | `#find` (`<dialog class="find">`), `#find-input`, `#find-close`, `[data-find-results]`, `[data-find-open]` | Blurred backdrop, a white rounded bar and a round close button. It lists dropdown pages and artists; Enter opens the first result, or the lineup filtered by the words (`#/lineup?q=`). |
| Hero | `.hero`, `.hero-grid`, `.hero-copy`, `.display`, `.stem.grow`, `.btn-row`, `.link-row`, `.hero-cut` | One status headline, the stem rule, two primary buttons, two arrow links, one illustration. The poster sits in the right column; the copy stays in view while it scrolls. |
| Poster | `.poster`, `.poster-top`, `.poster-title`, `.poster-day`, `.poster-day-head`, `.poster-date`, `.poster-head`, `.poster-row.r1`–`.r3`, `.poster-horizon`, `.poster-foot` | One block per day or date: a ribbon and a headliner on one line (sides alternate), then rows of about five, six and seven names. The script sizes each row to the full width. It is a `<figure>` of real text. |
| Landscape cards | `.scene-sec`, `.beads`, `.scene-cards`, `.scene-card`, `.card` | A string of beads above three tall slices of the `#valley` drawing (left, middle and right through `preserveAspectRatio`), each with a white card: cut-out, centered uppercase title over a rule, text, arrow link. |
| Page panel | `.page-top`, `.panel` (+ `.teal`, `.rose`, `.sun`, `.short`), `.panel-copy`, `.spectrum-rule.grow`, `.panel-lead`, `.jump`, `.panel-media`, `.fringe`, `.panel-bloom` | Cream h1, the segmented rule, one lead, an optional `<details class="jump" open>` list of section links, an optional framed `#scene` drawing or photo. The script adds the grass line and the corner flower (by panel color). `.short` drops the frame for contact and legal pages. |
| Two-column section | `.duo`, `.duo-side`, `.note`, `.acc`, `.stack` | Left: serif h2, an info note, one illustration. Right: accordion rows (`.acc`, or `.acc.questions` for FAQ), above which the script adds the "Expand all sections" button (`.duo-tools`), or a `.stack` of white cards. Consecutive `.duo` blocks space themselves. |
| Accordion rows | `.acc details`, `summary`, `.acc-body` | Wide uppercase summary with a plus drawn in CSS that turns to a cross; olive hairline between rows. On the teal band, wrap the rows in a `.card`. |
| Teal band | `.band-teal` | Full-width vertical gradient from teal to deep teal with cream titles; white cards keep their own colors. Alternate it with cream sections. |
| Stage rows | `.stage-list`, `.stage-dot`, `.stage-name`, `.stage-note` | Three to six rows linking to `#/lineup?tab=schedule&stage=<id>`. |
| Night band | `.night`, `.stars`, `.spectrum`, `.night-tiles`, `.night-tile` | Centered h2, the segmented rule, three tiles with a cut-out, a title, one line and an arrow link. |
| Artist index | `.promo`, `.text-tabs[role=tablist]`, `[data-tab]`, `[data-tabpanel]`, `.finder`, `#artist-search`, `[data-order]`, `[data-day-pick]`, `[data-letters]`, `.artists[data-artists] li[data-day]`, `[data-artists-empty]` | Promo card, Artists and Schedule tabs, a search box, A–Z or By day, boxed letters built by the script, then the alphabetical list of names. Each `li` draws its tile in CSS; colors rotate every four. `?tab=schedule` opens the schedule. |
| Set times | `.schedule-bar`, `.day-tabs`, `[data-day]`, `[data-day-panel]`, `[data-stage-filter]`, `.stage-col.card[data-stage]` (the stage dot color comes from `data-stage`), `.set`, `.set.headline`, `.save`, `[data-plan-count]`, `[data-only-picks]`, `[data-plan-clear]`, `[data-day-empty]` | Day tabs with arrow-key support, stage chips, a personal plan stored through the `store` wrapper. `?day=` and `?stage=` preselect. Without JavaScript all days show. |
| Pass card | `.card.pass[data-pass]`, `.opts`, `.opt`, `.opt-body`, `.prices`, `.btn-soldout`, `.more` | Title, description, one or two options (h4, ruled block with a note and price columns, button), an "Additional information" row. `?pass=` outlines the card and preselects the presale form. |
| Camping card | `.card.stay`, `.stay-art`, `.stay-head` | Cover square with a cut-out, title with an outline or sold-out button, text, a price, a "What to expect" row. |
| Add-on card | `.card.addon`, `.price` | Cut-out, title, one line, a price, a primary button. |
| Presale | `#presale`, `.overview`, `.steps`, `[data-form="presale"]` | Olive overview, numbered steps, the form in a white card, all on the teal band. |
| Field notes | `.feature`, `.filters`, `[data-topic-select]`, `.cards`, `.news-card[data-topic]`, `.cover` (+ `.marigold`, `.berry`, `.sky`), `.meta`, `[data-empty]` | A feature row, a topic select, white cards. One cut-out per cover. |
| Article | `.panel.sun.short` with `.tag` and `.byline`, `.article`, `.float-cut`, `.table-scroll` | The panel holds tag, h1, lead and byline; prose in the 700px column with serif h2s, a ticked list, a serif pull quote, a table and a floated cut-out. |
| FAQ | `.duo[id]` groups, `.acc.questions`, `.blue-cards`, `.blue-card` | One group per topic with its own cut-out; the panel's jump list links to the group IDs. `?at=<group id>` scrolls to a group. |
| Past posters | `#archive`, `.archive`, `.mini` (`--m1`–`--m3`), `.year` | Small posters as CSS gradients with the name, three names and `#mini-horizon`; the year and one line below. |
| Contact | `.duo` with `.acc` topics, `#write` with `[data-form="contact"]`, `#newsletter` with `[data-form="newsletter"]` | Topic rows with addresses, then the message form, then the newsletter form. `?topic=` preselects the topic. |
| Footer | `.site-footer`, `.horizon` (`.hz1`–`.hz4`), `.footer-body`, `.footer-grid`, `.footer-bottom` | The landscape fade, the brand and one line, three plain link lists, the legal line. |
| 404 | `data-view="404"`, `.notfound` | The tumbleweed cut-out, one h1, the stem rule, one sentence, two buttons. |

## Routing and state

- Links that start with `#/` change the view; `?key=value` after the view name is passed to it (`#/passes?pass=garden&at=presale`).
- `at=<id>` scrolls to that section of the view after it opens (and opens it when it is a `<details>`); plain `#id` links scroll inside the current view.
- The `titles` map in the script sets the document title per view; update it when you add or rename views, and update `data-views` on the menu items.
- In a framework project, replace the router with real routes, keep the same URLs where possible, and turn `at` into ordinary fragment links.
