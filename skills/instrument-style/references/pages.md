# Pages

The template is one HTML file with a hash router. Each view is a `[data-view]` element with a `data-ground`; the views that show the giant wordmark carry `data-mark="big"`. Without JavaScript every view shows in order.

| Route | View | Ground | Notes |
| --- | --- | --- | --- |
| `#/` | `home` | ink, then paper, lime, paper, ink | Big wordmark, showreel, recent work, roster, services, purpose, journal |
| `#/work` | `work` | paper | Big wordmark; `?c=<category>` preselects a filter |
| `#/work/<slug>` | `case` | from `WORK[].g` | Data-driven from `WORK` and `CASES` |
| `#/services` | `services` | plum | Picture scroller and the offers |
| `#/services/<id>` | `service` | paper | Data-driven from `SERVICES` |
| `#/studio` | `studio` | ink, then mist | Stat list, leadership at `#leadership` |
| `#/journal` | `journal` | ink | Big wordmark; type filter |
| `#/journal/<slug>` | `post` | ink | Data-driven from `POSTS` |
| `#/careers` | `careers` | ink | Job board at `#open-roles` |
| `#/careers/<slug>` | `job` | butter | Data-driven from `JOBS` and `ROLE` |
| `#/contact` | `contact` | tangerine | Contact pills and studio clocks |
| `#/contact/brief` | `brief` | paper | Project brief form |
| `#/legal` | `legal` | paper | Terms and privacy |
| anything else | `404` | lime | |

A hash without a leading slash (`#leadership`, `#open-roles`, `#newsletter`) opens the view that holds that ID and scrolls to it.

## Recipes

- **Digital design or product studio** (the template): home, work, case, services, service, studio, journal, post, careers, job, contact, brief, legal, 404.
- **Brand consultancy**: drop the job pages if hiring is rare (keep the board with an email line), lead services with identity, and use more `tile:` cards (wordmarks on colour) on the wall.
- **Creative technology or production company**: make every case picture a loop, add a fourth service, and turn the case stats into running times or audience numbers.
- **Small studio (under ten people)**: one studio clock, no leadership row (put two portraits in the studio page's two-column block), the journal as three posts on the home page only.
- **Architecture or interiors practice**: categories become residential, cultural and workplace; the spec tile shows materials instead of type and colour; the job board becomes internships.

## Section anatomy

### Header (`.hd`, on every view)

`nav.hd-l` with three `.pill` links (`data-nav` names the view they mark as current), `.hd-c` with the small wordmark (`.mark`, an SVG `<use href="#wm">`) and the `.ticker` line, `.hd-r` with three more pills, `#theme-toggle` and `.menu-btn`. `#menu` is the phone menu: the wordmark, a close button, six serif links and an email label. `.bigmark` holds the giant wordmark under the header.

### Home

1. `.hero` (ink): a looping showreel picture (`.media.loop`, 1356 by 720, 4:5 on phones) and a `.state` block with a `.d3` statement and one button.
2. Recent work (paper): a `.rowhead` with a label and category pills linking to `#/work?c=`, four square work cards in a `.grid4.spot`, then the roster: six names in `.logo` cells, each holding two names in different lettering that crossfade every few seconds.
3. Services (lime): `.svc-row` with a sans statement, a grey line and a button, beside two stepped pictures.
4. Purpose (paper): two short paragraphs beside `.stagger`, a three-line serif phrase set centre, left, then right.
5. Journal (ink): a centred `.d3` head with a button, four journal cards, and a `.closer` sans sentence with a button.

### Work

`.rowhead` with `[data-filter="cat"][data-for="#wall"]` pills (data-v `all` and each category) and `[data-display="#wall"]` (Collage or Grid); both groups carry `.foldable`, and on phones two `.fold-btn` pills (Filter and View, `data-fold` naming the group ID) open one group at a time. `.intro` statement, then `#wall.wall.stack.spot` with every work card (`data-cat`, `data-p`), `[data-empty]` and a `.closer`.

### Case study

`.case-hd` with the `.d1` client name and a grey sub-line; `.crow` with breadcrumbs and the category tag; a `.lede` paragraph; the full-bleed `.case-hero` with the play button; `.split` "Where it started"; `.pair` with a zoomed crop of the case picture and the spec tile; `.split` "What changed"; `.stats` (three numbers with notes); `.band` marquee of the case title; `.quote`; `.roles` (a definition list of disciplines and tasks); a button; four related cards. Data keys (`data-k`): `client`, `sub`, `tag`, `lede`, `hero`, `ch`, `pair`, `mk`, `stats`, `band`, `q`, `qa`, `roles`, `related`. `CASES[slug]` holds `sub`, `lede`, `ch`, `mk`, `res` (three number and note pairs), `q`, `qa`, `roles` (lists headed by a discipline) and `band`.

### Services and service

Services: `.state` head and button, `.scroller` of six pictures that scrolls sideways, three `.offer` rows (serif name, one line, an "Inside" link, two stepped pictures), a `.quote`, `.awards` (six small cells with a big serif number), a `.closer`. Service: breadcrumbs, `.state` with the service line (`data-k="line"`), `.caps` with an `.acc` accordion of capabilities (`data-k="caps"`) beside two work cards of that category (`data-k="work"`), a quote, four related posts, a `.closer`. `SERVICES[id]` holds `name`, `line` and `caps` (pairs of capability and description).

### Studio

Ink section: a `.d2` head and button, a sans paragraph, a looping 16:9 picture, the `.stat-list` (four rows naming things the studio has made, each linking to its case, with client and year as the note), a `.rowhead` label, and `.leads` (`#leadership`, four 4:5 portraits with name and title; a sideways scroller on phones). Mist section: two `.duo` blocks (heading, text and picture, mirrored) and a closing `.state`.

### Journal and article

Journal: `.intro` statement, `[data-filter="type"][data-for="#posts"]` pills, `#posts.grid4.spot` with every post card (`data-type`), `[data-empty]`, a `.closer` that links to the newsletter. Article: `.case-hd` with the `.d2` title and dek, `.crow` with breadcrumbs, type and reading time, a 16:9 figure, the byline, `.prose` body and four related cards. Keys: `title`, `type`, `time`, `dek`, `by`, `figure`, `body`, `more`. `POSTS[]` holds `slug`, `type`, `time`, `title`, `m`, `dek`, `by` and `body` (an array: an entry starting `## ` is a subhead, `> ` a large pull quote, anything else a paragraph; give every post at least one of each); the figure spans the content width; the first post's full body is the static markup.

### Careers and job

Careers: `.state` head with a jump button, a wide picture, `.why` (three short items), a centred sans line, `.voices` (four pastel quotes), `.caps` with a benefits accordion beside a picture, `#open-roles` with a `.d2` head, `.jobs-f` with `[data-filter="disc"]` and `[data-filter="type"]` pill groups (both `data-for="#jobs"`), `#jobs` rows (`data-disc`, `data-type`), `[data-empty]`, and a `.duo` on how applications are handled. Job: `.case-hd` with the title and discipline, type and location; breadcrumbs; `.prose` with an intro, "What you will do" (`data-k="do"`), "What you will bring" (`data-k="bring"`) and pay (`data-k="pay"`); the application form `[data-form="apply"]` with a hidden `role` field and its `[data-ok="apply"]` panel. `JOBS[]` holds `slug`, `title`, `disc`, `type`, `loc`, `pay`; `ROLE[disc]` holds `do` and `bring`.

### Contact and brief

Contact: `.case-hd` with the `.d1` title, breadcrumbs, `.cpills` (three capital pills), a looping 16:9 picture, `.studios` with a clock per studio (`[data-tz]`). Brief: the `.d1` title, breadcrumbs, a sans paragraph with an email link, `[data-form="project"]` (name, email, organisation, the brief, budget, start, attachment) and `[data-ok="project"]`.

### Footer (`.ft`)

`.ft-top`: the newsletter heading and `[data-form="newsletter"]` with `[data-ok="newsletter"]`, then three link columns under tracked labels. `.ft-bot`: the legal link and the copyright line. The script sets the footer's `data-ground` to the last section's ground; the footer CSS swaps background and ink.
