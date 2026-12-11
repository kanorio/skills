# Pages

Every view is a `<section data-view="…" data-surface="night|paper">` routed by `#/<view>?<query>`. The router sets the title, marks the header (`on-paper` grey bar for paper views, `strip` night values for paper views and for views with `class="strip"`), hides the navigation on views with `data-minimal`, and swaps the navigation for a pill on views with `data-compact` once scrolled. `?at=<id>` scrolls to an element after the view opens (`#/about?at=newsroom`).

| Route | Surface | Kind | Purpose |
|---|---|---|---|
| `#/` | night | home | Product front door |
| `#/features` | night, compact header | features | One section per feature |
| `#/apps` | night | download | Platforms, devices and install questions |
| `#/join` | night | signup | Free trial form, reads `?plan=` |
| `#/plans` | paper, minimal header | pricing | Plan groups, billing FAQ, fixed offer bar |
| `#/magazine` | paper | blog | Stories with chips and search, reads `?q=` |
| `#/story` | paper | post | One long article |
| `#/playlist` | paper | listing | A curated list of tracks with previews |
| `#/charts` | night strip | scores | Ranked list with period and genre filters |
| `#/about` | paper | about | Company, values, milestones, newsroom, brand kit |
| `#/partners` | paper | services, contact | Sponsorship formats and an enquiry form |
| `#/404` | night | 404 | Lost page |

## Recipes

- **Music or audio service** (the template): all views. Home, features, plans and join always ship.
- **Record label**: home hero with the label's motto; features become "Roster", "Catalogue", "Pressings"; magazine becomes news; crate becomes a release page (cover, tracklist, credits tab); chart becomes "Best sellers this month"; drop plans and join or turn plans into a subscription club.
- **Radio station or podcast network**: home hero with the station line; features become programme blocks; crate becomes an episode page (tracks become segments); chart becomes "Most played this week"; plans become membership tiers.
- **Festival or venue**: home hero with dates in the lead line; plans become ticket groups (keep the plan card structure: tag, note, price); magazine becomes line-up news; chart becomes the timetable ranked by stage; partners stays as sponsorship.
- **Audio hardware or software**: home and features carry the product; apps becomes downloads and drivers; plans become editions; magazine becomes the journal.

Keep the order of sections inside each view. Paper views keep the grey header bar and the night footer; never give a reading page the orange shape.

## Section anatomy

### Home (`#/`)
1. `.hero`: `.hero-art` (`.glow.g1`–`.g3`, `svg.blob` with five `use` rings), `.hero-copy` (`h1.display` with one `<br>`, `p.lead`, `a.pill`), `p.edge` (same words as the h1, `aria-hidden`), `a.cue` to `#home-crates`.
2. `#home-crates`: `.cards-3` of `.fcard` (title, sentence, `.more`, `.vis` picture: `.stamps`, `.lyr`, `.diary`).
3. Plans teaser: centred `.head`, `.plan-row` of three `.plan-card.cat-*`, `.more` to `#/plans`.
4. `.panel-wide`: `.phone.cut` mock on the left, `.copy` (eyebrow, h2, sub, `.more`).
5. FAQ: centred `.head`, `.faq` of `details`, `.to-top`.
6. `.cta-app`: `.app-tile`, h2, `.pill`.

### Features (`#/features`)
1. `.feat-hero`: eyebrow, `h1.big-title`, `.pill`, `.cover-rail` (`.cover-track` repeated twice for a seamless loop, an opaque `.phone` player on top with cover, title, progress and controls, dark in both themes).
2. Feature bands, each `.band` (optionally `.tint-teal`, `.tint-warm`, `.tint-violet`) with `.feat`: eyebrow, `.head.bold` h2, `.sub`, then one picture: `.mock`, `.pod-grid` with `.chips` filter, `.seg` switch with `.q-compare`, `.rail` with `.rail-btns`, `.lyr-big`.
3. Closing band: h2 and `.pill`.

### Get the app (`#/apps`)
Centred h1 and sub; `.dl-two` (two `.dl-card` with `.badge` and line drawing); one wide `.dl-card` with a pale pill and a small text link; "Also plays on" `.ways` of four icon tiles; "Before you install" `.faq` of four questions.

### Join (`#/join`)
`svg.mini-blob` bottom-left; `.join` grid: eyebrow, h1, `.ticks`; `.form-card` with `form[data-form="signup"]` (email, password, plan select, birth year with `pattern`, terms checkbox) and `[data-success="signup"]`.

### Plans (`#/plans`)
1. `.plans-hero`: `svg.fluid.left` (purple) and `svg.fluid.right` (cyan) clipped to the edges, h1, sub, `.pill.orange` to the first group. Below 1100 px the shapes crop to corners: purple above the title at top left, cyan under the button at bottom right, so the copy never touches them.
2. Perks: muted line and `.perks` of five solid purple icons on pale grey circles.
3. `.plans-body`: `svg.loops` behind, `nav.anchors` (sticky, highlights the group in view), then `.plan-sec.cat-*` groups (h2 in the group colour, `.ticks`, `.stack` of `.plan-card`), then `#plans-faq`.
4. `aside.promo#promo`: fixed bottom offer bar (a referral offer in the sample), closable, remembered.

### Magazine (`#/magazine`)
1. `.mag-top`: `.lead-story` (photo, `.lead-copy` with `.chip-tag`s and `h2.black-title`) and `.side-stories` (two `.card-s`).
2. `.mag-bar`: `h2.mega`, category `.chips` (`data-cat`), search input `#mag-q`.
3. `#latest.latest`: `.card-s.wide` ×2 then `.card-s` (each `data-cat` lists its categories), `#latest-empty`.
4. `.feat-row`: `h2.mega` with a `.pair` of cards, and `aside.rising.strip` ranked list.
5. `.fresh-out.strip`: `h2.mega`, `.hits` of four `.hit` (cover with `.genre.g-*` corner tag, title, three-line `ol`, `.arrow` link).

### Story (`#/story`)
`.story` grid: sticky `.share` buttons with `#copy-out`, the article (`.tags`, h1, `.meta`, `.hero-img`, `.prose` with highlighted h2s, blockquote, list and figure, `.author` with `.avatar`); `.more-stories` with `.pair-big`.

### Crate (`#/playlist`)
`.pl-hero` grey band: `.pl-cover` (genre corner tag, cyan rule), `.pl-info` (meta, h1, `.curator`, `.pl-actions`: solid preview pill, outline pill, round share). `.pl-body`: `.pl-aside` (date, note), `.tabs` with two tab panels; `#tracks` is rendered from `TRACKS`.

### Chart (`#/charts`, `class="strip"`)
`.chart-hero` photo fading to black with h1 and the update line; `.chart-grid`: `.filters` (`.blocks` for period and genre), `.rank-head` and `#ranks` rendered from `POOL`, then `h2.striped` and `.climb` covers.

### About (`#/about`)
`.page-head`, `.photo`, `.cols-2`; milestones (`.tl-head` with year select, `ol.timeline`); values (`.values` of three `.value` with pale panels and flat drawings); `#newsroom` (`.news` of `.news-card`, three marked `.later`, and the `#news-more` toggle); brand kit (`.kit`).

### Partner studio (`#/partners`)
`.page-head.upper`, `.photo`, `.formats` (two `.format` with phone mock and `.result` bar), `.stats` (four `.stat` with a rule above), `.contact` with `form[data-form="contact"]`.

### 404 (`#/404`)
`.lost`: the layered shape, `h1.display`, a sentence, a pill home, `.edge`.
