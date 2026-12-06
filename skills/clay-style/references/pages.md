# Pages and sections

The template has seventeen views. Every view shares the announcement bar, the sticky header, the closing call to action (`.end`), the clay skyline (`.scape`, with the `.shore` spacer) and the footer card (`.foot`) floating over it.

## Recipes by kind of site

Pick the closest recipe, keep the order, and drop rows the brief cannot fill. The components stay the same; the words change.

| Site | Views | Home sections, in order |
|---|---|---|
| B2B software, data or sales tool (the template) | home, platform, relay (one feature), integrations, pricing, customers, story, blog, post, playbooks, events, careers, about, demo, signup, legal, 404 | clay hero, logo card, live table with play tabs, prompt box, four feature panels, quote rail, resources bento |
| AI assistant or agent product | home, platform, one page per capability (relay pattern), integrations, pricing, customers, story, blog, post, demo, signup, legal, 404 | clay hero, logo card, prompt box, live table (as the agent's work log), three feature panels, quote rail |
| Developer platform or API | home, platform, one page per product (relay pattern, with code drawn in `.win`), integrations (as SDKs and connectors), pricing, playbooks (as guides), blog, post, events (as office hours), signup, legal, 404 | clay hero, logo card, live table (as requests and responses), feature panels, bento of guides |
| Analytics or workflow tool for small teams | home, platform, integrations, pricing, customers, story, blog, post, about, signup, legal, 404 | clay hero, logo card, live table, two or three feature panels, quote rail |
| Agency or consultancy selling a method | home, platform (as the method), relay (as one service), customers, story, playbooks (as case notes), about, careers, demo (as "Talk to us"), legal, 404 | clay hero, logo card, three feature panels (services), quote rail, bento of case notes |
| Community, course or event series about a craft | home, playbooks (as lessons), events, blog, post, about, signup (as join), legal, 404 | clay hero, logo card (as partners), prompt box (as "Which skill comes next?"), feature panels (formats), bento |

For a company of one or two people, drop careers and the team grid, change "we" only where it is true, and keep the about view to the band and the timeline.

## Section anatomy

### Shared

- **Announcement bar (`#bar`):** spruce strip, a bordered tag ("Field report"), one sentence, a lime small button, and a close button that remembers its state in `store` under `kiteward-bar`.
- **Header (`.hdr`):** mark and lowercase wordmark; `.nav` with two dropdown triggers (`data-dd`, panels `#m-platform` and `#m-learn` with icon tiles, a bold label and a short line each), plain links (`data-nav`); log in, `.btn-soft` demo, `.btn-ink` start; theme toggle; `#menu-btn` opens `#sheet` under 1120px. On phones the gray demo button stays beside the menu button, at 36px high.
- **Closing call to action (`.end`):** two-line `h2`, one muted line, ink and outline buttons.
- **Skyline (`.scape`) and footer (`.foot`):** `.scape` carries the wide clay scene as its background, anchored at the top. Inside it, the empty `.shore` spacer shows the kites, balloons and the top of the cloud bank; then the rounded `--surface` card floats over the lower clouds, inset 64px on each side on desktop and 24px on phones so the scene shows on both sides and below it. The card holds five columns (`.fcols`, `.eyebrow` heads), a bottom row with the wordmark, the company line and round social buttons.

### Home

1. **Hero (`.hero`):** `.d1` headline left, `.hero-side` with a paragraph, `.btn-white` and `.btn-lime`, and `.hero-also` (a "connect from" line with three icon tiles).
2. **Logo card (`.trust > .logos`):** one centered line, twelve `.logo` tiles; vary the treatment with `.lg-i`, `.lg-c`, `.lg-l`, `.lg-m`, and mix in `.logo.stat` tiles (number plus mono caption).
3. **Live table (`.sec > .head`, `.chips.chips-lime` with `data-tab`, `.stage`):** a pastel stage holding `.win` (title bar, `.grid-t` table with one `tr.hot` row) and `.log` (what happened, step by step). Rows and log lines come from `TABS`.
4. **Prompt box (`.ask-box`):** a centered `h2`, a textarea, suggestion chips with `data-fill`, a send button; `.ask-out` shows a short drafted answer.
5. **Feature panels (`.feat.t-*`):** `.feat-copy` with `.pill`, a two-tone `h3`, a paragraph, `.proof` (glyphs plus one bold customer line) and `.acts` (`.btn-tone`, `.btn-white`); `.shot` with a square render.
6. **Quote rail (`.row-head`, `#rail`, `.qcard.s-*`):** a heading with two round arrow buttons (`data-rail`), cards with an optional `.big` number, a quote and `.who` (initials and name).
7. **Bento (`.bento > .bcard`):** a lead card with `.b-img`, then event, post, data and playbook cards on surface or saturated fills.

### Platform

Spruce `.band` with mono kicker, `h1`, buttons and the eight-color `.stripe`; a row of customer glyphs (`.lrow`); four `.pc.t-*` cards, each with a mini product screen (`.mini`, `.mini-row`, toggles or bars); `.tabs-wrap` with `data-ptab` buttons (catch, check, hand off: how a signal travels from source to owner) and the `.map` of `data-node` tiles from `PTABS` and `PNODES`; three `.fcard` controls; four `.seals` with the scalloped `#i-seal` badge.

### Single feature (relay)

`.fhead` with mono kicker, `h1`, lead and one button; `.relay` table window showing a waterfall across sources (`.chain`); alternating `.alt` rows (copy one side, `.alt-media.t-*` with a drawn screen the other; `.flip` swaps sides); `.fields` grid of field names with source counts.

### Integrations

`.int-hero` on a gridded surface with floating icon tiles and a centered `.int-card`; `.dir` layout with a sticky `.side` (search `#int-q`, category list `#int-cats`) and `#int-grid` of `.icard` (icon tile, name, line, tag) built from `INTEGRATIONS`; `#int-empty` when nothing matches.

### Pricing

`.ptop` with `h1`, customer glyphs and the `.seg` billing switch (`data-bill`, "save 15%"); `.plans` of four `.plan.s-*` with `.plan-top` (icon, name, one line, "Most chosen" badge on one), `.price` (reads `data-monthly` or `data-annual`), a credit `select` (`data-plan-sel`) where the plan has tiers, `.flist` and a button; `.usage` panel for pay-as-you-go; `.faq` with `details.q`.

### Customers and story

Customers: `.bleed` with the dunes scene, `.giant` title and a short line with a button; `.intro2.t-violet` with a two-tone `h2` and a stat; `.cband` filter bands (`data-filter="use"` and `data-filter="team"`), `.view-tog` grid or list (`data-layout`); `#tiles` built from `STORIES` (a story with `mini: true` gets a small square render, `.tmini`, in the tile's upper right; give it to at least half the tiles, the rest keep the soft corner shape); `#tiles-empty`; three `.statc.t-*`.

Story (`#/customers/<slug>`): `.sband.s-*` with `.crumbs`, `h1` (the customer), `.stop` (picture on the left, headline and `.s-stat` on the right); `.scols` with a sticky `.index` (name tile, section links with `?s=`) and `.facts` (industry, headquarters, team), then `.prose` with a pull quote and three numbered sections; "More customer stories" as tiles.

### Blog and post

Blog: `.bhero` (`h1`, lead), a "best of" `.prow` of three `.pcard`, `#blog-chips` topics, `#posts` built from `POSTS` (picture thumbs or saturated word thumbs).

Post (`#/blog/<slug>`): `.phead` with topic tags, `h1`, dek and `.byline`; `.pfig.t-*` with the post's render; `.pgrid` with a sticky `.toc` and `.prose` (sections with IDs, a `.frame` holding a `.chart` of `.hbar` rows, a `.pull` line, a list); `.author` card.

### Playbooks, events, careers, about

- **Playbooks:** `.ghead` with `h1`, search `#play-q` and `#play-chips`; `#plays` groups (`.gsec`) of `.gcard` with a `.gthumb.s-*` holding a tiny drawn window (`.gwin`, `.mbars`), all from `PLAYS`.
- **Events:** `.ehero` with `h1` and the featured `.efeat` (violet, date, title, button, square render); upcoming or replay tabs (`data-etab`); `#events` of `.ecard` with `.eposter.s-*` and a "Save a seat" toggle (`data-reg`), from `EVENTS`.
- **Careers:** full-width spruce `.fband` with the title, a line and buttons centered, and a square render tilted in the lower right corner (`.corner`); four `.values` cards; `.perks` panel; `#role-chips` and `#role-list` of `.role` rows from `ROLES`.
- **About:** full-width cobalt `.fband.blue` with `h1` and the story paragraph centered and a tilted render in the corner; three `.statc`; timeline `.tl-row` (year, title, line); `.team` of `.person` with `.ph.s-*` initials.

### Forms and the rest

- **Demo (`data-form="contact"`):** `.split` with the pitch, a checklist and glyphs on the left, `.formcard` on the right (first and last name, work email, company, team size select, optional message), `.err` lines, `.ok` success panel.
- **Sign up (`data-form="signup"`):** `.auth` with a `.seg` switch (`data-mode` new or login, also `#/signup?m=login`), fields shown or hidden with `data-only`, a terms checkbox, success panel.
- **Legal:** `.legal` with `h1`, a dated line and short sections.
- **404:** `.nf` with a square render, `h1`, a line and two buttons.

## Routing and state

- Routes are `#/<view>`; `#/customers/<slug>` must match a key in `STORIES` and `#/blog/<slug>` a key in `POSTS`. Anything else shows the 404 view.
- `?s=<id>` scrolls to a section inside the view (the story index and the post contents use it). `#/signup?m=login` opens the log-in mode. Plain `#id` links scroll within the current view.
- `titles` sets the document title per view (story and post titles are set when they render), and `navOf` keeps the right header item marked on child views. Update both when you add or rename views.
- Navigation works through `history.pushState` when the frame allows it and from state when it does not; the back button and direct links both work.
- In a framework project, give each story, post, play and event a real URL, render the lists on the server, and keep the menus, the theme toggle, the play tabs, the prompt box, the rail, the filters, the billing switch and the forms as small client components.
