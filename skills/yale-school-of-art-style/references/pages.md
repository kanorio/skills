# Pages and sections

Every view is a `<section data-view="…">` inside `<main>`, shown one at a time by the hash router. Without JavaScript they all show in order, so each view must make sense on its own.

## Recipes by kind of site

- **Graduate art or design school** (the template): home, program (one per degree), calendar, exhibitions, one exhibition, news, one post, teachers and staff, one person, students, applying, visit, about, newsletter, 404.
- **Undergraduate art department inside a university:** home, program (one per major or track), calendar, exhibitions, news, people, applying (renamed "Majoring in Art"), about with a link to the parent institution, 404. Drop the students roster unless the department publishes it.
- **Conservatory or music school:** home, program (instruments or degrees), calendar (concerts, juries, masterclasses), exhibitions renamed "Concerts" with recordings as pictures, news, people, apply (auditions), visit, newsletter, 404.
- **Artist-run space or residency:** home, calendar, exhibitions, one exhibition, news, residents (the students view), apply (the open call), visit, about, newsletter, 404. Drop the program view.
- **Small academy or school of craft:** home, program (courses), calendar (classes and workshops), news, people, apply, visit, about, 404.

Header, menu, footer, home, calendar and 404 always ship. Notices ship whenever there are at least three things worth pinning up.

## Section anatomy

| View | Route | Sections, in order | Key classes and IDs |
|---|---|---|---|
| Home | `#/` | sr-only H1; a paragraph about the building and the programs, with the programs as links; a slideshow of the building; two or three paragraphs (the weekly crits, the length of the degree, the founding) | `.col.prose.lead-in`, `[data-slides]` |
| Program | `#/program/<slug>` | small-caps title; jump line; slideshow; intro and two paragraphs; leader rows (credits, term by term, who can apply); "Start an Application"; Faculty (copied from the people view by department); Exhibitions (copied from the exhibitions view by `data-disc`); Students (copied from the students view); Facilities | `#p-faculty`, `#p-shows`, `#p-students`, `#p-facilities`, `[data-prog-intro]`, `PROGRAMS` |
| Calendar | `#/calendar`, `#/calendar/list`, `#/calendar/<id>` | bar with Prev, month, Next, Grid or List View and Close; the month grid drawn from the list; the list itself (always in the markup); the black filter bar and its panel | `#cal-list`, `#cal-grid`, `#cal-mode`, `#filterbar`, `#fpanel`, `#ev-dialog` |
| Exhibitions | `#/exhibitions` | title; two or three paragraphs and the thesis shows as a short list; Coming Up (with a red count); Earlier Shows with order and filter lines; groups by year | `[data-upcoming]`, `#past`, `[data-disc]`, `[data-show-sort]` |
| One exhibition | `#/exhibitions/<slug>` | the title and subtitle in blue sans, the dates, a lead sentence, the opening, the weekly walk-round, the artists, the place, the poster, a link to Visit; side pictures in the notice column's place on wide screens | `.show`, `.show-side`, `SHOW_NOTES` |
| News | `#/news`, `#/news?cat=<category>` | title; order and filter lines; the list; More News | `#news-list`, `[data-cat]`, `#news-more` |
| One post | `#/news/<slug>` | the torn sheet over the news list, which stays visible (and inert) under `--dim`: date and Close, title, picture, text, "Filed under" | `.sheet`, `POSTS` |
| Teachers and staff | `#/people` | title; jump line; one paragraph; one `.dept` per department with an italic heading, red labels and name grids; notice cards | `.dept[data-dept]`, `li[data-p]`, `[data-notices]` |
| One person | `#/people/<slug>` | name as the small-caps title; department, role, email and a calendar link; bio | `[data-p-bio]`, `BIOS` |
| Students | `#/students` | title; jump line; one `.dept` per department with a roster for each class ("Class of 2028", "Class of 2027"); notice cards | `.roster` |
| Applying | `#/apply` | title; jump line; one paragraph; four numbered steps; key dates, what to send and portfolio requirements as leader rows; the Ask Admissions form | `#steps`, `#deadlines`, `#materials`, `#portfolio`, `#ask`, `form[data-form="inquiry"]` |
| Visit | `#/visit` | title; jump line; slideshow; Seeing the Studios with an event block; Open Studios; Getting Here with addresses; Where to Stay with drawn asterisks | `#tours`, `#open-studios-visit`, `#directions`, `#stay` |
| About | `#/about` | title; a big sentence of anchors; what the school does; a short history as leader rows by year; Write to Us; Giving with "Get the Letter"; Access | `#mission`, `#history`, `#contact`, `#support`, `#access` |
| Newsletter | `#/newsletter` | title; one paragraph and the parts of the letter in a starred list; a big sentence; the form with a checkbox per part | `form[data-form="newsletter"]` |
| 404 | any unknown route or slug | small-caps title; a big sentence; three links | `[data-view="404"]` |

Outside the views: `header.top`, `.wordmark`, `footer.foot`, `.crumbs-foot` (phones), `aside#feed` (notices), `.ticker` (phones and tablets), `#menu`, `.tint` and `dialog#ev-dialog`.

## The notices

Each notice is an `.w` inside `#feed`. Keep the calendar notice first: its head is the month, its days are plain spans, and `.today` is blue. The other kinds are `.w-weather` (a heading and one line with the reading on the right), `.w-shape` (the ink-drop symbol `#i-drop` with a sentence of up to five words), `.w-note` (category, indented title, place, address, indented blue date), `.w-browser` (a bar of three dots and a host name, then a picture) and `.w-dark` (a sentence and one blue link in capitals). The badge counts `.w` elements on load. `FEED_VIEWS` lists the views that open the column on wide screens; the ticker repeats two to four notices as single lines and is duplicated by script for a seamless loop.

## Routing and state

- `#/view` shows a view, `#/view/slug` a detail (`CHILD` maps news to post, exhibitions to exhibition and people to person), and `#/news?cat=…` preselects a filter. A plain `#id` shows the view that contains that ID and scrolls to it, so jump lines, footer links and menu links to sections work from any page.
- Unknown views and unknown slugs show the 404 view; each detail renderer returns `false` for a slug it cannot find.
- `TITLES` gives each view its document title and `CRUMBS` its breadcrumb trail; detail views add their own name.
- The router updates the address with `pushState` inside `try`, so a sandboxed frame that refuses still changes the view. Back and forward work through `popstate`.
- State that should survive a reload (the theme) goes through `store`, which falls back to memory when storage is blocked.
