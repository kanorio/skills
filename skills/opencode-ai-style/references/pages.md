# Pages

The template is one HTML file with hash routes. Each view is a `[data-view]` element with exactly one `<h1>`. `TONES` in the script decides which chrome a view gets: `index` (left index, light page), `console` (dark sub-site bar), `data` (light page with a top bar) or `docs` (docs bar and three columns).

| Route | View | Tone | Page kind |
|---|---|---|---|
| `#/` | `home` | index | Home |
| `#/products` | `products` | index | Product overview |
| `#/terminal` | `terminal` | index | Product page with install table |
| `#/desk` | `desk` | index | Product page with download table |
| `#/livery` | `livery` | console | Hosted product landing with model table |
| `#/pricing` | `pricing` | console | Plans |
| `#/enterprise` | `enterprise` | console | Contact form for teams (`?plan=` preselects the plan) |
| `#/ledger` | `ledger` | data | Data and rankings |
| `#/changelog` | `changelog` | index | Release list (`?area=terminal` filters) |
| `#/changelog/<slug>` | `release` | index | One release, copied from the list by `data-slug` |
| `#/docs` | `docs` | docs | Documentation page |
| `#/brand` | `brand` | index | Brand and press kit |
| anything else | `404` | index | Not found |

In-page links (`#install`, `#config`, `#most-used`) open the view that holds the ID and scroll to it. `#/livery#teams` opens a view and scrolls to a section.

## Recipes

- **Developer tool or CLI** (the template): home, products, two product pages, plans, contact, changelog, docs, brand. Add the data view only when you have real numbers to publish.
- **API or SDK company:** home with the code tile first, one product page per SDK, the dark sub-site for keys, usage and plans, docs as the main destination, changelog.
- **Open-source project with a hosted tier:** home, docs, changelog, brand, then the dark sub-site for the paid service only. Keep the stats and contributor grid on the home page.
- **Internal platform or design system site:** drop plans and enterprise; keep the index, docs, changelog and brand; product pages become one page per component family.
- **Benchmark or status site:** the data view becomes the home page; keep the top bar, the `# Title. Description.` section heads and the ranked tables.

Keep the order of sections inside a view. Drop sections the brief cannot fill rather than padding them.

## Section anatomy

### Header (`#site-head`, every view)
The mark (`#mark` symbol) links home; `[data-tag]` shows the sub-site name (Livery, Ledger, Docs) on those tones. Right side: a source link, `#theme-toggle`, and `#menu-btn` below 900px. `.sub-console`, `.sub-data` and `.sub-docs` are the bars of each tone; `.cta-console` and `.cta-data` hold their buttons.

### Index (`#site-index`)
Seven links with `[n]` numbers. The current section gets `aria-current="page"` from the router (`SECTION` maps child pages to their parent). On phones it drops down under the header from the menu button.

### Home
`.hero` (title and lead) → `.tiles` (four product tiles, one per surface) → `.used` (teams, text only) → `.row` sections: how it works (with `.feats`), a first session in three steps (`.steps`), where requests go (`.glyphs`), source and contributors (`.stats`, `[data-avatars]`, two buttons) → `.promo` (a dark band for the hosted product, with `.dots`).

### Products
Title and lead, the same tiles (cloned from the home page by `data-clone="tiles"`), a list of smaller products (`.more`), a question list (`.faq`).

### Product page (terminal, desk)
`.crumbs` with previous and next arrows → `.scr.scr-xl` (a large drawn screen; `data-clone-art="0"` reuses a tile drawing) → `.prod-head` (32px title, lead, install or download button) → `.thumbs` (four small screens) → `.grid4` features → install `.cmds` or download `.dl` table → `.cards3` related products → a changelog excerpt filled from the release list by `data-excerpt="<area>"`.

### Dark sub-site (livery, pricing, enterprise)
`.c-hero.grid-bg` (centred title, text, one white button) → `.c-sec` blocks with an `.eyebrow`, a `.c-h2` and content: `.c-table` of models with switches, `.split2` with a `.c-card`, `.faq-c` questions. Pricing adds `.seg` (individuals or teams), `.plans` (two `.plan` cards per group), `.incl` (models and allowances built from the model table, with a filter) and `.c-cta`. Enterprise is `.ent` (title left, form right), `.topics`, `.inc-grid` and `.c-cta`.

### Data (ledger)
`.l-head` (stamp, big title, right-aligned blurb) → `.l-sec` blocks, each with a `.d-h2` (`<b>` lead phrase, grey rest): `[data-chart]` stacked columns with a period switch and legend, `[data-speed]` ranked table re-sorted by task chips, `.costs` bars, `.method` definitions.

### Changelog and release
`.cl-hero` → `.cl-tools` (area chips and the Subscribe popover with an email form) → `.timeline` of `.rel` entries. Each entry: `data-area` (space-separated), `data-slug`, `.rel-meta`, `.rel-body` with a linked `.rel-title`, paragraphs, optional `h3` sub-items, `.more-list` details for Improvements and Fixes, `.rel-foot`. The release view copies one entry and adds older and newer links.

### Docs
`.docs-side` (`[-]` current, `[ ]` others, caps group labels) → `.docs-main` (32px title, paragraphs, `h2` with IDs, `.code` blocks with tabs and Copy, `.ref` table, `.note`, `.pager`) → `.docs-toc` (search with ⌘K, contents with the current line marked).

### Brand
Title, lead and two buttons → sections for naming, mark (`.panels` light and dark), wordmark, colours (`.swatch` buttons copy their value), and don'ts (`.donts`, each crossed out) → a sticky contents list.

### Footer
`.foot-index` with `[ ]` links, `.foot-meta` (the `.status` line and `.theme-set`, two small square light and dark buttons that mirror `#theme-toggle`), the copyright, then two `[data-word]` SVGs: one line on wide screens, two lines on phones, where the wordmark comes last, after the index, status and copyright. Letters come from `LETTERS` in the script; change `data-word` to the new name and add any missing letters to `LETTERS` as rectangles on a 4 by 7 grid. Keep `#theme-toggle` in the header as well: it is the control in the first screen.

The dark sub-site swaps all of that for `.c-foot`: a small wordmark (the mark, the product name in grey and the sub-site name in white) with one sentence under it, three link columns with tracked mono caps headings, and a bottom row with the copyright on the left and a green status dot on the right. Only `body[data-tone="console"]` shows it.

### Ask button
`.ask` (fixed, bottom right, index tone only) opens `#ask-pop`, a small question box. Replace the canned answer logic with links to real pages.
