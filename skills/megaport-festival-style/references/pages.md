# Pages and sections

Every view in `assets/template.html` is a `<div data-view="name">`, reached by `#/name` links (`#/artist?id=…`, `#/post?p=…`, `#/info?at=faq`). In a framework project each view becomes a real route.

## Recipes by kind of site

Pick the closest recipe. Keep the order; drop rows the brief cannot fill. Header, footer, home and 404 always ship.

| Site | Views | Home sections, in order |
|---|---|---|
| Music festival (the template) | home, lineup, artist, timetable, tickets, news, post, media, info, about (crew), contact, legal, 404 | poster hero, countdown, date band, line-up (posters and bracket), news, media strip |
| Club night or concert series | home, lineup (as upcoming nights), artist (as one night), tickets (one tier per night), news, media, info, contact, legal, 404 | poster hero for the next night, countdown to it, date band with the month, line-up as nights, media strip |
| Venue or arts space | home, lineup (as the programme), artist (as one show), info (visiting, site map), about (membership or jobs), news, contact, legal, 404 | poster hero for the season, date band, programme posters and bracket, news, media strip |
| Band, artist or tour | home, lineup (as tour dates), tickets, media (releases and videos), news, about, contact, legal, 404 | poster hero for the tour, countdown to the next show, date band, dates in the bracket, media strip |
| Conference, fair or exhibition | home, lineup (as speakers or exhibitors), timetable (rooms as stages), tickets, info, news, contact, legal, 404 | poster hero, countdown, date band, speaker posters and bracket, news |

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Header | `.hdr.night`, `.bar`, `.brand`, `.mk`, `.brand-name`, `.nav`, `.cells`, `.cell`, `#theme-toggle`, `#menu-btn`, `#menu` | Mark and two-line name, five to eight uppercase links divided by hairlines, then full-height cells for the toggle and the menu button. Below 1240px the links fold into `#menu` (in the flow, not fixed). Never let it wrap at 1440, 1024 or 768. |
| Poster hero | `.hero`, `.hero-bg`, `.poster`, `.grain`, `.ghost.l`, `.ghost.r`, `.poster-in`, `.p-type` (the H1), `.p-name`, `.p-date`, `.p-place` | One stage photograph behind, one framed poster. The H1 holds the three poster lines; the visual date is `aria-hidden` with a written date in `.sr-only`. Ghost words are two short words, `aria-hidden`; the left one hides on phones. To use a real poster image, put an `<img>` inside `.poster` in place of `.poster-in` and keep a text H1 in `.sr-only`. |
| Countdown | `.count`, `.ruled`, `.count-row`, `.boxes[data-countdown="YYYY-MM-DDTHH:MM:SS+HH:MM"]`, `.box`, `[data-unit]`, `.count-end`, `.count-line`, `.count-note` | Four boxes, then the line and one ticket button. `.count-note` writes the date for no-JS and screen readers. Remove the section when there is no single date. |
| Date band | `.dateband`, `.db-month`, `.db-tags`, `.db-photos` | Month and year on orange, two to four hashtags, exactly six photographs (three per row on phones). |
| Label tag | `.tag`, `.tag-word`, `.tag-sub` | The H2 on home, the H1 of each view. `.tag-sub` is decorative (`aria-hidden`) and holds two short lines with a `<br>`. Center it on home (`.center`). |
| Banner | `.banner.night` (`.b2` for the second photograph) | First block of every inner view, up to 385px tall: the H1 tag centered on a dimmed crowd with raised hands (a CSS background, so it needs no alt), the seven-block stage stripe along the bottom. The artist and post views use a breadcrumb instead. |
| Sub-nav band | `.subnav`, `.sn`, `small` | Right after the banner when the view has filters or sections: day buttons (line-up), day tabs (timetable), topics (news), years (media), jump links (info). Two to five items. Views without it start with `.lead.intro`. |
| Line-up on home | `.posters`, `.pc`, `.pc-day`, `.pc-cap`, `.bracket`, `.bracket-box`, `.rl`, `.bracket-end` | Four (or eight) announcement posters, then three ruled columns of names inside the bracket and "View all" at the end of its line. |
| News | `.cards`, `.nc`, `#home-news`, `#news-list`, `#news-chips`, `#news-empty` | `#news-list` is the source: one `<li data-topic>` per post with an `a.nc[data-post]`. Home copies the first three. Bodies live in `POSTS`; the first post's body is in the markup of the post view. |
| Media strip | `.media.night`, `.media-bg`, `.media-grid`, `.film`, `.play`, `.film-cap`, `.thumbs`, `#home-thumbs` | One film still and eight thumbnails that open the lightbox, two buttons below. Replace the film button with a real embed only on a deployed site. |
| Footer | `.ftr.night`, `.ftr-grid`, `.ftr-brand`, `.inline-form[data-form=newsletter]`, `.rl`, `.social`, `.fine` | Mark and name, place, a one-field signup, three ruled link columns, round orange icon buttons, one fine line. |
| Line-up view | `#sort-tabs` (in the band: by day, all acts, by stage), `.strip` (`#genre-tabs`, `#posters-mode` as its last item), `#lineup-out`, `#lineup-list`, `#lineup-empty` | Grey name plates by default (`.plates`, three columns), grouped under ruled headings when sorted by day or stage; posters are the other mode. `#lineup-list` is the single source of the acts: each `<li>` has `data-id`, `data-day`, `data-stage`, `data-time` (HH:MM), `data-len` (minutes), `data-genre`, `data-img` (a key of `IMAGES`) and `data-from`. Without JavaScript it shows as name plates. `#/lineup?by=day` or `?by=stage` opens a sort. |
| Artist view | `[data-a=…]`, `.framed`, `.a-name`, `.facts`, `.save-artist`, `#more-grid` | Filled from the act's row and `BIOS`; "Same day" shows four other acts. |
| Timetable | `.subnav [role=tablist]`, `.sn.tab[data-tt-day]`, `#picks-only`, `#picks-tally`, `#stages`, `.stage`, `.slot`, `.save[data-save]`, `#picks-empty` | One column per key of `STAGES`, slots sorted by time. Arrow keys switch days. Picks are stored under `loudharbour-picks` and shared with the artist page. |
| Tickets | `#tiers`, `.tier[data-tier][data-price]`, `.stepper`, `.order`, `#order-lines`, `#order-total`, `form[data-form=tickets]`, `#t-qty-err`, `#order-ref` | Steppers cap the order at `MAX_TICKETS`. The form needs at least one ticket, a name, an email and the terms box. |
| Media view | `#year-chips` (in the band), `.concrete`, `.ol`, `#gallery` (five columns), `#photo-tally`, `#lightbox`, `#lb-img`, `#lb-cap`, `#lb-prev`, `#lb-next`, `#lb-close` | Photographs in a box with the offset bracket, then the film in a dark strip. Photographs come from `PHOTOS` (picture key, year, caption). The lightbox is a `<dialog>` opened with `showModal()`. |
| Info | `.subnav` jump links, `#glance` (on concrete), `#getting-there`, `.ways`, `.way`, `#site`, `.sitemap`, `#faq`, `#faq-q`, `.faq-group`, `.qa`, `#faq-empty` | Facts as ruled rows, three ways to arrive, an SVG site map with a `<title>` (stages in their stage colors), FAQ groups of Q and A panels (question in a black panel, answer in orange on grey) with a search that hides the rest. |
| About and crew | `.concrete`, `.kicker`, `.shout`, `.story` (full-bleed: the boxed story left, the photograph flush to the right edge at the same height), `.ol`, `.pair`, `.years` (stacked), `#join`, `form[data-form=crew]`, `#c-days-err` | A slogan on concrete, a story box with the offset bracket beside a framed photograph, year cards, and a sign-up under a shout headline with a team select and day checkboxes (at least one). |
| Contact | `.split`, `.rl`, `form[data-form=contact]`, `#m-count` | Addresses as ruled rows; the form has a topic select and a counted message. |
| Legal and 404 | `.legal`, `.nf` | Privacy and ticket terms; the 404 reuses the countdown boxes for its three digits. |

## Routing and state

- The router reads `location.hash`, shows one view, sets `document.title` from `titles` (the artist and post views build theirs), marks the current nav link with `aria-current`, and scrolls to `?at=<id>` when given. In a sandboxed frame that refuses URL changes, it still works from state.
- Stored keys: `loudharbour-theme` and `loudharbour-picks`, through the `store` wrapper that falls back to memory. Rename them with the brand.
- Forms are handled on the submit button's click and on `submit`; nothing is sent until you connect a real endpoint.
