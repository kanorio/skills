# Pages and sections

The template is one HTML page with views behind a hash router: `#/` (home), `#/platform`, `#/industries`, `#/industries/<slug>`, `#/impact`, `#/impact/<slug>`, `#/newsroom`, `#/newsroom/<slug>`, `#/careers`, `#/about`, `#/contact`, `#/explained`, `#/legal` and a 404 for anything else. `?to=<id>` scrolls to a section after the view opens (`#/legal?to=privacy`, `#/careers?to=roles`), and `#/contact?topic=<value>` preselects the contact topic.

## Recipes by kind of site

Keep the order inside each recipe. Home, one platform or product view, the industries index with one detail page, contact, legal and the 404 always ship.

| Kind of site | Views | Notes |
|---|---|---|
| Operations or data software company | all views | The sample. Products in the index, industries as customer groups, stories as results. |
| Engineering or infrastructure consultancy | home, platform (as services), industries (as sectors), impact (as projects), careers, about, contact, legal, 404 | Line drawings of the structures they design; the product console becomes a drawing set or a site plan. |
| Energy or utility operator | home, platform (as how the network works), industries (as regions), impact, newsroom, careers, contact, legal, 404 | Turbines, substations and pipelines in the drawings; the statement says what the network supplies. |
| Logistics or freight company | home, platform (as services), industries (as lanes or modes), impact, newsroom, contact, legal, 404 | The sample's freight panel fits as it is. |
| Health data or hospital systems | home, platform, industries (as care settings), impact, explained (privacy and access questions), careers, contact, legal, 404 | Isometric ward drawings; keep patient-facing copy plain. |
| Research lab or institute | home, platform (as programmes), newsroom (as papers and notes), careers, about, explained, contact, legal, 404 | Posters stand in for photographs. |

## Section anatomy

**Home** (`data-view="home"`, header over the photograph)

1. Hero (`.hero`): full-bleed photograph, the giant name (`h1.word`, with a visually hidden description) on the bottom edge, and a caption stack (`.capstack`) of two to four mono captions on the right.
2. Featured panel (`.feat` in a grey band, `[data-panel]`): text tabs (`[data-ftabs]`), the charcoal panel with label, title link, drawing (`[data-f="art"]`), arrows, caption strip and giant pair. Built from `FEATURES`; each feature picks one drawing from the `ART` map (`freight`, `grid`, `ward`, `switch`).
3. Statement (`[data-say]`): one paragraph of 25 to 45 words, centred; words ink in on scroll.
4. Product index (`.index`): a heading and three to seven rows of name, sentence and number.
5. Photo and card (`.duo` in a grey band): a photograph beside a white card with a centred heading, sentence and button.
6. Quotes (`.qhead`, `[data-qrow]`): a heading with round arrows, then the cut-corner cards.
7. Bar buttons (`.bars`): one grey bar to the contact form and one charcoal bar to the platform.

**Platform** (`data-view="platform"`, dark, header over the hero)

1. Product hero (`.phero`): the tilted console, the giant product name and a caption stack.
2. Big claim (`.huge`): one sentence at up to 96px.
3. Boxed tabs (`#bt`): heading, three tabs and a panel, built from `PLATFORM_TABS` (title, text, list, drawing).
4. Capabilities (`#caps`, `.feats`): three columns of icon, heading and sentence.
5. Product screens (`#screens`, `.paper`): a light band with a heading and three items, each a sentence, a Video and Details switch and a large screen still or a list. Replace the stills with real `<video>` elements when the user has recordings.
6. Numbered list (`.split`, `[data-nlist]`): a heading and button on the left, five capital phrases that light up on the right.
7. Two outlined cards (`#begin`, `.cards2`) and the mark.

**Industries** (`data-view="industries"`, dark): page head, then one `.rows` row per item in `INDUSTRIES` (name, sentence, line link), then bar buttons.

**Industry** (`data-view="industry"`, `#/industries/<slug>`): page head, wide photograph, one `.pair` row per segment with its three points from `SEG_POINTS`, three related stories (`.grid3`), a quote (`.bq`) and the inquiry form (`#talk`, `data-form="inquiry"`) with the industry preselected.

**Impact** (`data-view="impact"`): page head, a wide photograph, a spotlight whose chips (`[data-spots]`) switch a quote, a results list and a story card between four featured stories, story filter chips by industry (`[data-sfilter]`), the story grid (`.grid4`), and a rail of wider cut-corner quotes with arrows (`[data-rail]`, `.qrow.wide`). Built from `STORIES`.

**Story** (`data-view="story"`, `#/impact/<slug>`): page head, a photograph with the overlaid word (`.overword`), numbered sections (`01 /`, `02 /`) of a heading beside text, the quote and links to more stories.

**Newsroom** (`data-view="newsroom"`): page head, category chips, a wide featured poster, a grid of post cards (poster, title, dek) and the newsletter form (`#press`, `data-form="newsletter"`). Built from `POSTS`.

**Post** (`data-view="post"`, `#/newsroom/<slug>`): category and date, title, a wide poster, prose (`.prose`), a copy-link button and three related posts.

**Careers** (`data-view="careers"`): the typed headline, a call to the open roles, the teams as role tabs (`.rtabs`, from `ROLES`) beside their text, three programmes, four value cards in two columns (`.vcards`), and open roles (`#roles`) with team and city selects and a live count. Built from `JOBS`.

**About** (`data-view="about"`): page head, a photograph, then a dated history in `.pair` rows (a year and a heading beside the story and a line link), and a numbered closing section about where the company is going. Use the company's own milestones, not principles.

**Contact** (`data-view="contact"`): page head, a photograph, four ways to reach the company (`.ways`, line links), the contact form (`#form`, `data-form="contact"`, topic from `?topic=`), offices by region (`#offices`, `.reg`, `.cities`), and a line drawing of two globes with a dot on each office (`.globe`, `images/globe.svg`).

**Explained** (`data-view="explained"`): page head, `.series` rows (title, poster, text and line link), then common questions in an accordion (`.acc`).

**Legal** (`data-view="legal"`): page head with a lead, then `#terms`, `#privacy` and `#cookies` sections of prose. The footer's cookie link opens `#/legal?to=cookies`.

**404** (`data-view="404"`): a mono caption, a page title and two line links.

The header, menu, search dialog and footer are shared. When you remove a view, remove its links from the `SUB` map that fills the header subnav, the menu, the `INDEX` array used by search, the `CRUMB`, `NAV` and `titles` maps and the footer.

## Data and the script

All sample content that repeats lives in arrays near the top of the script. Each array has a comment that names its fields.

- `IMG` and `ALT`: picture keys to file paths and their alt text. Keep paths as full quoted strings so `inline.mjs` can embed them.
- `COLOR`: poster colour names to background and text colours.
- `INDUSTRIES`: slug, name, sentence, three segment names, picture key. `SEG_POINTS` holds three points per segment position.
- `STORIES`: slug, organisation, industry filter, summary, picture key or poster colour, quote, who, results.
- `POSTS`: slug, category, date, title, dek, colour, motif (`dots`, `ring` or `bars`).
- `JOBS`, `ROLES`, `PLATFORM_TABS` and `FEATURES`: as their comments describe.

Detail views are rendered from the slug: `renderIndustry`, `renderStory` and `renderPost` fill the view's `data-*` slots and return false for an unknown slug, which shows the 404. The first item of each list is also written into the HTML so the page reads without JavaScript; keep the two in step. The `CHILD` map ties a list view to its detail view.

## Real content

Write the copy from the brief's own facts: numbers, places, dates and names. Do not borrow headings or sentences from another company's site, and do not keep the sample's order of sentences when the brief has a better one.

Write every list from the brief. When an item has no photograph, give it a poster colour and motif instead of inventing a picture. Results in stories must come from the brief; if there are none, write what changed in words and leave the figures out. Job rows link to the contact form until the user has a real application page.
