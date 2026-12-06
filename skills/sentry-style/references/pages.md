# Pages and sections

The template is one HTML file with a hash router. Each view is a `<section class="view" data-view="…">` with its own H1, a `data-foot` value (`violet` or `paper`) that colours the footer, and an optional `data-cta="off"` that hides the shared closing CTA.

## Recipes by kind of site

- **Developer tool or API product:** home, a product page per capability (`product`), pricing, docs home, changelog, blog and post, customers and a story, careers, contact, 404.
- **SaaS for teams:** home, product, pricing, customers and story, blog and post, about, contact.
- **Open-source project:** home, docs, changelog, blog and post, events (meetups, calls), about (maintainers, sponsors), contact.
- **Developer event or conference:** home (hero, schedule highlights as lime panels, quotes), events, a post per talk, pricing as ticket tiers, contact, 404.
- **Agency or studio for technical clients:** home, product as a service page, customers and story, about, careers, contact.

Keep the order of sections inside each view. Header, footer, home and 404 always ship.

## Section anatomy

### Home (`#/`)
1. `.hero.vi`: `.hype` switch card (top right), `.pill` announcement, `h1.dsp.h-hero` with one `.tilt` word, `.lead-l`, two buttons, `.stage` (four `.mini` panels, the mascot art, the `.cause` panel), `.logos` wordmarks.
2. Clue rows: `.shead` two-line title, `.clues` with `.clue` buttons (`data-clue`) and a `.screen` holding `#ring`.
3. `.install`: two-line title, `.sel` stack picker (`data-cmd`), `.code` with a copy button (`data-copy`), two mascots in the corners.
4. `.doodle` band: two-line title, `.lcards` (four `article`s, each a `.lframe` panel, H3 and paragraph).
5. Promise band: two-line title, `.promise` icon list, two small outline buttons.
6. Quotes: two-line title, `.quotes` with three `figure.qt`.
7. Newsletter: `.letter` with a two-line title, `.mail` form (`data-form="newsletter"`) and the art.

### Product (`#/product`)
`.phero` (H1, text, buttons, `.video` screen with `.tip` and `.play`) → paper: `.tabs` (three `role=tab`) and panels `#tp-0`…`#tp-2`, then `.squig` and a `.flip` `.row2` row → violet: `.fcards` features and use cases → paper: `.sdk` with `.glyphs`, picker and code → violet: `.faq` with `<details>`.

### Pricing (`#/pricing`)
Violet: H1, `#billing` switch, `.plans-wrap` (scribble art, four `.plan`, `.addon`, `.strip`) → paper: `.cmp` table in `.table-wrap` → violet: `.calc` with `[data-tier]` buttons, three ranges and the `.calc-out` summary.

### Customers (`#/customers`) and story (`#/story`)
Customers: violet hero with `.carousel` (`[data-slide]`, `[data-go]` dots) → violet logo `.tiles` filtered by `.chip` (`data-filterable="industry"`) → paper `.side` layout: search, `.fgroup` checkboxes, `.cards3` of `.wcard` stories, count and empty state → violet demo section with `.formcard` (`data-form="demo"`).
Story: violet hero with centred H1, `.shero` (quote, logo tile, `.stats` in pink), `.tagline` → paper `.prose` article with `.dropcap`, lists, blockquote, figure.

### Blog (`#/blog`) and post (`#/post`)
Blog: `.bhead` (H1, search, links), category chips, `.posts.feat` (two), `.posts[data-pages]` grid with `data-page`, `.pager`, then the `.promo` strip. Post: paper `.prose` with back link, H1, `.meta` with copy link, figure, code, `.flow` diagram; then `.cards3` related posts on tinted paper.

### Docs (`#/docs`), changelog (`#/changelog`)
Docs: centred H1, `.docbox` with a command, `.docbox` with a platform filter (`data-filterable="platform"`) and `.plats`, then `.ints` and a `.cards4` row of links. Changelog: chips, `.clog` with `.entry` cards and the sticky `.months` index.

### About (`#/about`), careers (`#/careers`), contact (`#/contact`), events (`#/events`), 404
About: `.chero` with a display title and art → paper `.nums` sentence with `.hl` highlights → tinted `.row2` team → `.polas` offices → `.press`. Careers: `.chero` → `#roles` with `.filters` selects (`data-select`), grouped `.job` rows → `#values` card → `.perks`. Contact (`data-cta="off"`): a short violet `.slant` band with the H1 whose lower edge cuts diagonally into white → paper `.row2` with the help list and `.formcard` (`data-form="contact"`). Events: centred display H1, `.ev-feat` card → `.side` with a `.fside` checkbox sidebar (format, city) beside the count and `.evtable`. 404: mascot, two-line title, two buttons.

## Routing and state

- Routes are `#/` plus `#/<view>`; unknown routes show `404`. A plain `#id` link scrolls to that section, opening its view first.
- The router works from state when the frame refuses URL changes, sets the page title, `data-foot` and `data-cta` on `<html>`, and marks the current nav link.
- Every filter block is a `[data-filterable]` element with items carrying space-separated `data-cat` tags; chips, checkboxes, selects and search inside it combine. Rename the tags, not the machinery.
- Theme choice is stored under `peckwell-theme`; rename the key with the brand.
