# Pages and sections

Every view in `assets/template.html` is a `<section class="view" data-view="name">`, reached by `#/name` links. Child routes open detail views: `#/work/<slug>` the case, `#/capabilities/<slug>` a capability, `#/ideas/<slug>` an article, `#/careers/<slug>` a job, `#/offices/<slug>` an office, and `#/contact/enquiry` or `#/contact/subscribe` a form. Views with the `layer` class (article, enquiry, subscribe) open over their parent view, which stays visible and inert under the veil. In a framework project each view becomes a real route.

## Recipes by kind of site

Pick the closest recipe. Keep the order; drop rows the brief cannot fill. Header, footer, home, work, case and 404 always ship.

| Site | Views | Home, in order |
|---|---|---|
| Advertising or marketing network (the template) | home, work, case, about, capability, team, ideas, article, careers, job, contact, enquiry, subscribe, office, privacy, 404 | red reel with the wordmark, manifesto on red, fade, mosaic of all work |
| Independent creative agency, one office | home, work, case, about (with the chooser), team, ideas, careers, job, contact, enquiry, privacy, 404 | reel, manifesto, fade, mosaic |
| PR or communications firm | home, work, case, about, capability, ideas (News first), article, contact, enquiry, subscribe, privacy, 404 | reel of campaign moments, manifesto, fade, mosaic; ideas lean to News and Listen |
| Design or branding studio | home, work, case, about, team, ideas, careers, contact, privacy, 404 | reel of identity stills, manifesto, fade, mosaic |
| Strategy or marketing consultancy | home, work (as case summaries), case, about, capability, ideas, article, careers, job, contact, enquiry, privacy, 404 | reel of chart and workshop pictures, manifesto, fade, mosaic |
| Production company or film studio | home, work, case, about, team, careers, contact, enquiry, privacy, 404 | reel of film stills, manifesto, fade, mosaic of 16 by 9 stills |

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Header | `.hdr#hdr`, `.nav`, `.mark`, `.hdr-end`, `#menu-btn`, `#theme-toggle`, `#menu`, `#menu-close` | Links left, wordmark centred, Contact and the toggle right; `data-mode` follows the `[data-hdr]` band beneath (red, dark, fade, light). Up to five links plus Contact. |
| Reel | `.reel[data-hdr=red]`, `.reel-grid` (20 `li`), `.big-mark` | Five columns by four rows of 3 by 2 pictures spread to the corners; the wordmark centred. Wide screens only; phones start at the mosaic. |
| Manifesto | `.manifesto[data-hdr=red]` | One to three sentences in large serif, centred, on red. |
| Fade | `.fade[data-hdr=fade]` | Decorative; red to white over 44vh. |
| Mosaic | `#mosaic`, `a.tile[style="--a:…"][data-cap][data-office]`, `.tcap` | Every piece of work, newest first. `--a` is the picture's width divided by its height. |
| Work | `#work-h`, `#search-btn`, `#work-q`, `#cap-note`, `#work-grid`, `#work-empty`, `#work-clear` | Ruled label, the search toggle, the capability note when filtered, the grid cloned from the mosaic, an empty state. |
| Case | `.case-bar`, `#case-h`, `#info-btn`, `#case-info`, `#case-img` | Title and client, Info drawer (overview, what happened, capability link, office link, year), then the picture at full width (a thumbnail-only picture sits at its own size on a pale band). |
| About | `.intro[data-hdr=dark]`, `#about-cap` (chooser), `#ab-cap`, `#about-people`, `#about-ideas`, `.band-red` | Charcoal statement, capabilities chosen in place, the first five portraits, the latest five ideas, a red careers band with the outlined word, then the latest four roles under an outlined "Work with us" (`#about-roles`, copied from `#roles`). |
| Capability | `#cap-view`, `#cap-title`, `#cap-name` | Statement on charcoal, the services as accordion rows in three columns, related work tiles. |
| Team | `#people`, `.person[data-i]`, `.p-card`, `.p-hover`, `.p-panel` | Portraits in five columns; hover shows the red overlay; a click opens the charcoal biography panel in the same row, beside the person. |
| Ideas | `.filters`, `#cards`, `a.idea[data-kind]`, `.blk`, `#ideas-more`, `#ideas-empty` | Kind filters, ten cards then Show older ideas. Kinds: read, watch, listen, news. |
| Article | `.layer`, `.veil`, `.sheet`, `#post-kind`, `#post-date`, `#post-h`, `#post-by`, `#post-cover`, `#post-body` | Panel over the ideas list; cover block in the story colour; prose in a 40em column. |
| Careers | `.careers-hero[data-hdr=red]`, `.outline`, `.split`, `.pull`, `#f-region`, `#f-city`, `#f-disc`, `#f-agency`, `#roles`, `#roles-more`, `#roles-empty`, `#roles-clear` | Outlined word on red, a statement, picture rows, a pull quote, the second outlined word, four selects, the roles list (ten, then More). |
| Job | `.job-title#job-h`, `#job-ag`, `#job-cy`, `#job-date`, `#job-about`, `#job-do`, `#apply` | Uppercase title, agency, city and date, about the team, what you will do (from `DUTIES`), the application form. |
| Contact | `.ct` (two large links), `#regions` (chooser), `#offices` | New business and press links that open the forms, then offices by region as accordions with address, email and a link to the office page. |
| Forms | `[data-form=contact|newsletter|apply]`, `[data-success=…]`, `.send` | Labelled fields with errors under them; success panels echo the name and email. |
| Office | `.reel.office`, `#o-reel`, `.office-name#office-h`, `#o-welcome`, `#o-addr`, `#o-mail`, `#o-year`, `#o-work` | The same opening as home: twenty pictures (that office's work first) around the big wordmark, which docks into the header; then the office name as a ruled label, a welcome on red with the facts, the fade and the office's mosaic. Phones skip the reel and start at the red welcome. |
| Privacy | `.legal`, `#cookies` | Plain prose with serif subheads; `?s=cookies` scrolls to the cookie section. |
| 404 | `#nf-h` | One serif sentence and a red link home. |
| Footer | `.ftr` | Legal links left; subscribe, contact, offices and the copyright right. |

## Routing and state

- `#/work?cap=social` filters the work by capability and shows the note; unknown values fall back to all. The search query is kept while you stay on the page.
- `#/ideas?kind=listen` presses a filter; the article keeps the list's filter underneath.
- `#/contact?region=europe` picks a region; the forms open over the contact view with the region kept.
- `#/team?p=3` opens a portrait panel; the about page's portraits link there.
- `#/privacy?s=cookies` scrolls to the cookie section.
- A slug that is not in its data object shows the 404 view.
- `TITLES` sets the document title per view (cases, capabilities, articles, jobs and offices set their own), and `SECTION` keeps the right header link chosen on child views. Update both when you add or rename views.
- In a framework project, give each case, article, job and office a real URL, render the mosaic on the server, keep `?cap=`, `?kind=` and `?region=` as query parameters, and render the article and form panels as intercepting routes over their parent.
