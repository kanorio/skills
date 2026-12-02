# Pages and sections

Every view in `assets/template.html` is a `<div data-view="name">`, reached by `#/name` links. In a framework project each view becomes a real route.

## Recipes by kind of site

Pick the closest recipe. Keep the order; drop rows the brief cannot fill.

| Site | Views | Home sections, in order |
|---|---|---|
| AI or software product (the template) | home, product, pricing, journal, article, customers, story, about, waitlist, privacy, terms, 404 | hero with the sign-in card and a cropped window on a tile, three steps, tabbed showcase, plans (copied from pricing), serif quote, latest journal cards, then the near-black closing band |
| Writing tool or editor | home, product, pricing, journal, article, about, waitlist (as sign-up), privacy, terms, 404 | hero with a draft window and margin comments, steps (Draft, Revise, Publish), showcase, plans, quote, journal |
| Research studio or consultancy | home, product (as services), customers, story, journal, article, about, waitlist (as contact), privacy, 404 | hero with a sample deliverable window, steps (as how an engagement runs), showcase of three deliverables, quote, journal |
| Online course or school | home, product (as the curriculum), pricing (as enrollment), journal (as lessons and essays), article, customers (as student stories), about, waitlist (as enrollment interest), privacy, terms, 404 | hero with a lesson outline and progress, steps, showcase of a lesson, an exercise and feedback, plans, quote, journal |
| Waitlist launch | home, waitlist, privacy, 404 | hero with the email field in the sign-in card, steps, one tile with a window, closing band |

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Header | `.site-header`, `.head-in`, `.brand`, `.mark`, `.nav`, `details.dd[data-for]`, `.dd-panel`, `#theme-toggle`, `.head-line`, `.head-cta`, `#menu-btn`, `#menu` | Paper and blurred, `.is-scrolled` after 8px. Five items at most, the ones with sub-pages as drop-downs with a chevron (one open at a time; a click outside, a link or Escape closes them), a hairline button and an ink button at 36px. Under 1120px the hairline button hides; under 960px the links move into `#menu`, a panel inside the header (no overlay, no fixed position); under 520px the ink button moves there too. |
| Breadcrumb bar | `.subnav`, `.crumbs`, `.dd.dd-right` | First element of every inner view. Crumbs on the left, an "Explore here" drop-down with two to four in-page or sibling links on the right. Sticky under the header. |
| Section head | `.sec-head`, `.sec-icon` (`<svg class="sk sec-icon">`), `.h2`, `.lead` | Centered by default: a 92px sketch object (a different one per section, see `images.md`), the H2, an optional lead. `.sec-head.left` for a left-aligned head. |
| Side heading row | `.side-row`, `.head-row` | `.side-row`: a heading and short text in a narrow left column, cards or a form on the right. `.head-row`: H2 on the left, one line of text on the right, above a grid. |
| Home hero | `.hero`, `.hero-grid`, `.hero-copy`, `.display`, `.tagline`, `.signin`, `[data-form="start"]`, `.tile.crop.hero-tile`, `.ink`, `.tr`, `.note` | Centered stack: headline, serif tagline, sign-in card (hairline SSO button, "or", email field and ink button, fine print with legal links), then a small outline button. The tile has `role="img"` with a description; the window is cropped by the tile and `.note` floats over its empty lower area. |
| Steps | `#how`, `.steps`, `.ill` | Section head, three items with a rule, a small number, a drawing, an H4 and two lines. |
| Showcase | `#showcase`, `.band`, `.seg-wrap`, `.seg[data-tabs]`, `[role=tab]`, `.tabpanel.show`, `.tile` | Centered segmented tabs; each panel is copy with a `.more` link on the left and a tile with a window on the right. Arrow keys move between tabs. |
| Plans on home | `#home-plans` | Filled by the script with a copy of `#plans`, so prices live in one place. |
| Quote | `.quote`, `blockquote`, `figcaption` | One quote the user supplies, centered serif at weight 400. |
| Journal on home | `#notes`, `#home-posts` | Filled by the script with copies of the first three cards in `#post-list`. |
| Product hero | `.prod-hero`, `.ink.paper`, `.ws.two`, `.ways`, `.logos` | H1, lead, a column of ink and soft buttons, a fine line; a paper window with two panes. Below: "ways in" tiles and customers' names as type (never fake logos). |
| Trio | `#p-work`, `.trio`, `.tile.t-clay` / `.t-peach` / `.t-sky`, `.formats` | Three tiles in different colors, each with a cropped window (dark or paper), then an H4, one line and format chips. |
| Customer voices | `.voices`, `.org` | Two to four rows: the organization's name in serif on the left, the quote, the role and a small soft Read button on the right. Names are type, never fake logos. |
| Product details | `.feat`, `#export`, `.split`, `#privacy-promise`, `.tile.art`, `.ticks` | A six-cell feature grid under rules, an export split with a code window, a promise split with a drawing tile. |
| Floating news card | `.toast`, `[data-dismiss]` | One per page at most, inside the view it belongs to; hidden below 900px; closing it is remembered. |
| Pricing | `[data-billing]`, `#plans`, `.plan.featured`, `.price`, `.per`, `.nocommit`, `li.inc`, `.new`, `[data-monthly]`, `[data-yearly]`, `#compare`, `.table-wrap`, `.grp`, `.yes`, `.no`, `#faq`, `.faq details` | The billing switch swaps every `data-monthly` and `data-yearly` text. Every plan button is ink and links to `#/waitlist?plan=…`, which fills a hidden field. Table header cells hold the plan name and a 28px button; group rows split the features. The table scrolls inside its own frame on phones. |
| Journal | `.with-side`, `.side`, `.side-list [data-filter]`, `.mini-card`, `[data-form="digest"]`, `.feature-post`, `.toolbar`, `#post-q`, `#post-count`, `#post-list [data-cat]`, `.post`, `.meta`, `.tags`, `#post-empty` | Left column with kind filters and a small newsletter card (hidden on phones; the filters become pills). Main column: display H1, lead, the featured card, search and count, the card grid. `?kind=` preselects a kind. |
| Article | `.art-head`, `.app-tile`, `.art-meta`, `[data-copy-link]`, `.art-body`, `.toc`, `.prose`, `.callout`, `.fig`, `.loop`, `#related-posts` | App tile, H1, lead and an ink button beside a meta list; a hairline; a sticky table of contents (links to the H2 IDs) beside the sans body with a callout, H2s, a figure and an ordered list; an oat band with four related cards copied from the journal. |
| Customers | `.hero-band`, `#browse`, `.head-row`, `.filters details`, `input[name="sector"]`, `input[name="plan"]`, `#story-q`, `[data-layout]`, `#story-count`, `#story-list`, `.case`, `.cover`, `.strip`, `#story-empty` | A full-bleed deep clay band with a large serif statement and two buttons (paper and dark); then the head row, folding filter groups on the left, search, a grid or list switch, and the cover cards. `?sector=` preselects a sector. |
| Case study | `.story-head`, `.chip-tag`, `.story-art`, `.facts-row`, `.stat`, `.story-grid`, `.mini`, `.story-body`, `.inline-quote`, `#related-stories` | Centered tag, H1 and button; a wide sand tile with the name; a facts row; a sticky mini card beside the story with serif H2s, one tile with a window and an inline quote; a centered quote on an oat band; three related cover cards copied from the list. |
| About | `.page-head.left`, `.split`, `.tile.art`, `.principles`, `.team`, `.av` | Origin story beside a drawing tile, three numbered principles on an oat band, team cards with initials, a contact line. |
| Waitlist | `.page-head`, `.side-row`, `.waitlist-steps`, `.form-card`, `[data-form="signup"]`, `.row2`, `.radios`, `.check`, `.count`, `[data-success="signup"]`, `[data-echo]` | Centered page head; a left column with a heading and three numbered steps; the form card on the right with name, email, role, team size chips, optional study with a character count, a hidden plan field and a consent box. Success echoes the email. |
| Closing band and footer | `.site-footer`, `.dark-band`, `.band-card.on-dark`, `[data-form="newsletter"]`, `.foot-grid`, `.ask`, `[data-form="ask"]`, `.send`, `.foot-bottom`, `.parent`, `.soc`, `.lang` | Near-black in both themes: a serif line with a paper and a dark button beside a raised newsletter card; then the wordmark with the ask field and its terracotta send button, four link columns, and a bottom row with the parent company's wordmark over the legal line, small original icon links and an outline language picker. |
| 404 | `data-view="404"`, `.notfound` | Drawing, "404", H1, lead, two buttons. |

## Routing and state

- Links that start with `#/` change the view; `?key=value` after the view name is passed to it (`#/journal?kind=methods`, `#/customers?sector=civic`, `#/waitlist?plan=studio`).
- Plain `#id` links (for example `#export` in the footer, or the table of contents) open the view that contains the section, then scroll to it.
- The `titles` map in the script sets the document title per view; update it when you add or rename views. Article and story pages mark their parent link (Journal, Customers) as current.
- In a framework project, replace the router with real routes and keep the same URLs where possible.
