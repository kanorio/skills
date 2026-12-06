# Pages

Every view is a `<section data-view="…" data-tone="ink|paper">` (the case study and the article are `<article>`) inside `<main>`, shown by the hash router. Routes:

| Route | View | Tone | Built from |
|---|---|---|---|
| `#/` | `home` | ink | static markup |
| `#/work`, `#/work?service=film&industry=travel` | `work` | paper | static cards, filtered by `data-service` / `data-industry` |
| `#/work/<slug>` | `case` | paper | `CASES` |
| `#/about` | `about` | ink | static markup |
| `#/offices` | `offices` | ink | static list |
| `#/offices/<slug>` | `office` | ink | `OFFICES`, `PEOPLE`, `SVC_TEXT` |
| `#/news` | `news` | ink | static cards |
| `#/news/<slug>` | `post` | paper | `POSTS` (the first post is static markup) |
| `#/careers` | `careers` | ink | static markup |
| `#/contact` | `contact` | ink | clocks from `OFFICES`, static form |
| `#/legal`, `#privacy` | `legal` | paper | static markup |
| anything else | `404` | ink | static markup |

Without JavaScript every view shows in order with its static content, which is the first case study, Lisbon and the first article.

## Recipes

**Creative agency or studio (the template).** Home, work, case study, about, offices, office, news, article, careers, contact, legal, 404.

**Production company or film studio.** Same views. Work cards become films (director as the first caption line), case studies lead with a 16:9 still, stats become running time, festivals and views. Rooms become departments (edit, sound, colour).

**Architecture or interiors practice.** Work becomes projects, services become sectors, the case meta table gets Location, Size and Status rows. Clocks stay for studios. The about hero keeps the boat until the user supplies a model or building photograph; plans and drawings follow the workflow in `images.md`.

**Design school or residency programme.** Offices become campuses, the careers view becomes admissions (perks become what students get, openings become intakes per campus), news stays.

**Single-office studio.** Drop `offices`, keep one clock on the home page and contact, link the logo strip and people straight from about.

## Section anatomy

### Header (`.site-head`, on every view)
`.tiles` holds `.tile-mark` (logo, links home), `nav.navgrid#site-nav` (six links, three per row), `.tile-menu` (hidden on home), `.tile-word` (home only, hidden under 760px). `#theme-toggle` is a half-size tile at the top right; under 520px, while the grid is open, it and the close tile move below the row. On home the header is pushed to the middle of the hero by `margin-top: calc(var(--hero-h) / 2 - var(--tile) / 2)` and sticks at the top when it reaches it. `syncHead()` adds `.is-full` (the open grid and the wordmark tile) only while the reel's bottom edge is below the tiles; past the reel the header shows the logo and menu tiles like every other page. Keep at most six links so the grid stays three by two.

### Home
1. `.reel`: full-viewport slides (`.reel-slide`, one dark film still per campaign, reusing its case picture, caption bottom left), dots bottom right, six-second crossfade with a slow push-in, paused on focus and still with reduced motion.
2. `h1.statement`: one sentence in wide caps at about 10vw with line-height 0.8, centred, about 220px of space above and below. The only H1 of the page.
3. Work: `.sec-head` with `h2.display` and a bullet link, then `.grid2` of four `.card`s.
4. Offices: `h2.display`, then `.clocks[data-clocks]` filled from `OFFICES`.

### Work
`h1.giant` with a `[data-fit]` span (stretched to the page width by `fit()`), `.filters` (two `.filter-btn`s, a Clear button, the shared `#facet-panel`), a live count for screen readers, `.grid2[data-work-grid]` of every card, the empty state and a "View more" plus link (eight show first). Card keys: `data-service` is space-separated keys of `SERVICES`, `data-industry` one key of `INDUSTRIES`.

### Case study
`.case-hero` (16:9), `.case-intro` (client, `h1.wide.title`, `.case-text` with The brief, The turn, The result, and `dl.meta`), `.stats` (three), `.media-full` (poster on a wall), `.media-pair` (two crops), `a.next`. Every slot has a `data-c` key that `renderCase()` fills from `CASES`.

### About
`.about-hero`: an `h1` of five wide words placed left, right, left, right, centre over one large object picture (`.about-art`). `.manifesto` in the right half: a condensed paragraph and short lines. A second centred statement. "Twenty odd years": `.hits`, a six-column grid where each `figure` picks its column with `--c`, leaving gaps, with a year under each picture.

### Offices
Centred `h1`, then `nav.city-list`: city names in condensed caps, a gap, then the rooms. Hovering the list dims every name but the one under the pointer.

### Office
`.office-strip` (3:1 picture), centred city `h1` and address, `.svc` (three square pictures with captions; on phones a sideways scroller with `.svc-arrows`), "Our rooms" (`.rooms`, three `.room` tiles), the programme block with a doodle, `.people` scroller with arrows, `.logos` strip, `.acc` accordions, `.foot-info` (address, contact, careers).

### News and article
News: centred `h1`, `.grid3.tall` of 4:5 cards. Article (paper): centred wide `h1`, date, `.post-col` (640px column of small text, lists allowed, one strong line), a "More dispatches" plus link.

### Careers
Centred wide `h1` on two lines, a centred lead paragraph, a small note, a wide `h2`, `.perks` (six chalk doodles about 200px tall, each with a left-aligned heading and two lines at body size), a rule, `.openings` (four columns: lead-size name, micro note, bullet link).

### Contact
Centred `h1`, `.clocks[data-detail]` with emails and phones, a rule, then `.brief`: condensed heading and note on the left, `form[data-form="contact"]` on the right, `[data-success="contact"]` replacing it after sending.

### Footer
`.foot-row` (white logo tile, copyright, Legal, Privacy, then Careers and Contact pushed right) and `p.foot-word` with a `[data-fit]` span holding the company name on two lines (`Odd<br>Current`); a negative bottom margin lets the footer cut through the second line.
