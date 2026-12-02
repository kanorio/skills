# Pages and sections

Every view in `assets/template.html` is a `<div data-view="name">`, reached by `#/name` links. In a framework project each view becomes a real route. The newsletter band and the footer sit after `<main>` and show on every view.

## Recipes by kind of site

Pick the closest recipe. Keep the order; drop rows the brief cannot fill.

| Site | Views | Home sections, in order |
|---|---|---|
| Performance car maker or coachbuilder (the template) | home, range, model (one per car), racing, heritage, dealers, news, article, faq, privacy, terms, 404 | hero, highlights (a second hero with dots), news feature (white), the range (three cards), four tiles |
| Motorcycle workshop or custom builder | home, range (as bikes), model (as one bike), racing (as rides and events), heritage (as the workshop), dealers (as the workshop and a booking), news, faq, 404 | hero, news feature, bikes, numbers band (power, weight, seat height, tank), tiles |
| Watchmaker or jeweller | home, range (as collections), model (as one reference), heritage, dealers (as boutiques and appointments), news, faq, 404 | hero, news feature, collection cards, numbers band (case, reserve, depth, parts), tiles (movement, strap, atelier, boutique) |
| Racing team or driving school | home, racing (first in the nav), range (as cars or programmes), model (as a car or a course), heritage (as the team), dealers (as the circuit and a booking), news, article, faq, 404 | hero, news feature, the car panels, numbers band (seasons, wins, podiums), tiles |
| Luxury hotel, yacht charter or private aviation | home, range (as suites, yachts or aircraft), model (as one of them), racing (as events), heritage, dealers (as locations and an enquiry), news, faq, 404 | hero, news feature, the fleet or suites, numbers band (length, guests, range, crew), tiles |
| Made-to-order brand (bikes, audio, furniture, knives) | home, range, model (with materials as the paint swatches), heritage (as the workshop), dealers (as stockists and a consultation), news, faq, 404 | hero, news feature, range, numbers band, tiles |

## Light and dark blocks

| Block | Class | Where |
|---|---|---|
| Always dark | `.ink` | header, `#menu`, newsletter (`.newsband`), footer, range line-up (`.ink.charcoal`), the model colour picker, the model bar, the range group bar (`.catbar`) |
| Always white | `.paper` | home news feature, news, article and related, dealers (`.paper`) and the form (`.paper.tint`), owners, privacy, terms, heritage story and principles, model overview, details and specification (`.paper.tint`) |
| Follows the theme | none | hero-less sections on home, racing and heritage, bands (`.band`), 404 |

Keep the alternation when you add or remove sections: a white block after a dark one, a photo between two of the same.

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Header | `.site-header.ink`, `.bar`, `#menu-open`, `.brand`, `.nav`, `.end`, `#theme-toggle`, `.link` | Five short links at most, right after the wordmark. `fitNav()` adds `.compact` when they do not fit: "Menu" on the left, the wordmark centred. Below 520px the "Test drive" link hides. |
| Menu | `dialog#menu.sheet.ink`, `.sheet-grid`, `.sheet-rail` (`.mark`, `#menu-close.ring`), `.sheet-col.sheet-main`, `.sheet-col.sheet-sub`, `.sheet-feature`, `.split-links` | Sections in sentence case with chevrons, then the cars, then one featured car with an outline button and two text links. Below 900px only the rail and the sections show. Any `[data-open-menu]` opens it. |
| Section bar | `.subbar`, `.sub-title`, `.icon-btn[data-open-menu]`, `nav .link`, `.go` (ring only, with `aria-label`) | First child of a photo page hero. Two text links at most; they hide below 700px. |
| Hero | `.hero.on-photo`, `.hero > img`, `.hero-copy`, `.kicker`, `.display`, `.actions.center` | One picture, `fetchpriority="high"` on home; kicker, title and two outline buttons centred low. |
| Page hero | `.page-hero.on-photo`, `.page-hero-copy`, `.cue` | Fills the first screen below the header like the hero: only the kicker, the title and a double chevron (and the section bar). Used by range, racing and heritage; the first section starts below the fold. |
| Highlights | `.hero[data-slides]`, `[data-s]`, `.dots` | A second full-screen hero on home, filled from `SLIDES`; the dots step it, never a timer. |
| Page head | `.page-head` | For white reading pages without a picture: a centred `.h1.title`. |
| Index line | `.index` with `<b>NN</b>` | Opens a section at the top left; numbering restarts on each view. On white, a centred `.h2` follows. |
| Meta line | `.meta` with date, `<i></i>`, subject | On every story card and article head. |
| Section head | `.head-row` | An H2 on the left, a circled link, a count or the countdown on the right. |
| News feature | `[data-feature]`, `.feature`, `.feature-body`, `[data-f]`, `[data-step]`, `.dots` | Filled from `STORIES`. Ring buttons step, dots jump; it never advances on its own. Picture paths in `STORIES` are written out in full. |
| Cards | `.cards`, `.card`, `.ph` | Three across, wrapping. Picture 16:9 (or `.ph.sq` for 4:3), a meta line or kicker, H3 with the link, one muted line. |
| Numbers | `.specs`, `.spec` (`b` with a `span` unit, `small` label), `.note` | Four, centred; two by two below 1024px. Placeholders are zeros, and the note says so. |
| Tiles | `.tiles.on-photo`, `.tile`, `.tile-copy` | Two by two, or one row of two; one column below 820px, words on the left below 600px. Each tile is one link; the arrow inside is a `span.go`. |
| Car panels | `.duo`, `.duo-card`, `.duo-num` | Two red panels, each one link; the number is decoration (`aria-hidden`). |
| Range | `.ink.charcoal`, `.toolbar`, `.chips[data-filter="body"]`, `.count[data-count="body"]`, `.models`, `.model-row[data-body]`, `.cut`, `.mini`, `.stack`, `.go.pre`, `.empty[data-empty="body"]`, `[data-reset]`, `#coming .teaser`, `.catbar` | Rows swap sides; `?body=` preselects. The teaser for a car still under cover sits in a white block. Below 820px `.catbar` links `#lineup` and `#coming` from the bottom of the screen and marks the group in view. |
| Model | `.hero` with `#m-hero`, `[data-m="kind"]`, `[data-m="name"]`; `.overview.paper.tint` with `.facts-row`, `.statement.ink-model`, `.specs`; `.photo-band`; `#details .collage` (`.flip`); `#colours.ink` with `.stage`, `#m-img`, `#paint-name`, `#swatches`; `#specification` with `.spec-table`; `.dock` with `[data-share]` and `[data-share-status]` | `#/model?m=<key>` fills the view from `MODELS` and sets `--model-ink` from its `tint`. Paint swatches swap `#m-img` with a picture found by `img[data-scene]`, so every paint picture must exist once in the markup (the hidden block before the script keeps the ones not shown elsewhere). Every `[data-m-link]` points at the test drive for that car. `.dock` is the first child of the view: sticky under the header on desktop (it overlaps the hero top), fixed to the bottom below 820px. |
| Racing | `.subbar`, `.duo`, `.countdown`, `.clock[data-countdown]`, `.chips[data-filter="type"]`, `.events`, `.event[data-type]`, `.date`, `.status` (`.live` for red), `#results .table-wrap`, `table`, `tr.us` | `?type=` preselects. The countdown reads the first event's `datetime`. Each event links to the form with `?topic=`. |
| Heritage | `.subbar`, `.statement-text`, `#timeline .timeline`, `.year`, `#principles .cards` | Five to eight years; three principles with pictures. |
| Dealers | `.paper`, `.chips[data-filter="region"]`, `.locator`, `.dealer[data-region]`, `.map`, `.pin[data-pin]` | Pins use the same region values and are filtered with the list. Place pins with `left` and `top` percentages. Each showroom links to `#/dealers?showroom=<value>&at=drive`. |
| Test-drive form | `#drive.paper.tint`, `.form-grid`, `form[data-form="drive"]`, `.field`, `.field.full`, `.err`, `.check`, `[data-success="drive"]`, `[data-echo]`, `[data-again]` | Topic (`?topic=`), car (`?model=`), showroom (`?showroom=`), day (from tomorrow), time, name, email, phone, licence, note, consent. The success panel repeats the car, showroom, day and time. |
| News | `.paper`, `.page-head`, `.chips[data-filter="cat"]`, `.news-grid`, `.card[data-cat]` | The first card is featured (two columns, two rows). `?cat=` preselects. |
| Article | `article.paper`, `.article-head`, `.go.pre.back`, `.article-col`, `.article-hero`, `.prose`, `blockquote`, `figure`, `.rows`, `.tags` | A back link, the meta line and title in an 800px column, a wide picture, then a 720px column of text. |
| FAQ | `.paper`, `.faq-group`, `details`, `summary` | Group names on the left; two to five groups. |
| Newsletter | `.ink.newsband`, `form.newsletter[data-form="newsletter"]`, `[data-success="newsletter"]` | A sentence-case title, one line, one field, one red button. |
| Footer | `.site-footer.ink`, `.foot-cols`, `details.fcol`, `.social`, `.foot-mid`, `[data-calm]`, `.foot-base`, `.legal-links`, `details.lang` | Four centred columns, the follow row, the wordmark, the calmer-motion toggle (adds `.calm` to `<html>`, remembered), the legal links and the language menu. Below 600px the columns fold into plus rows. |
| 404 | `data-view="404"`, `.notfound`, `.statement` | "404" in red, one H1, one sentence, one button. |

## Routing and state

- Links that start with `#/` change the view; `?key=value` after the view name is passed to it (`#/model?m=tessera`, `#/range?body=spider`, `#/racing?type=track`, `#/dealers?model=vertice&at=drive`).
- `at=<id>` scrolls to that section after the view opens (`#/model?m=arcana&at=colours`, `#/range?at=coming`); plain `#id` links (the section bar, the dock) scroll inside the current view.
- The `titles` map sets the document title per view (the model view uses the car's name), and the `section` map keeps the right header and menu link marked on child views (`model` under `range`, `article` under `news`). Update both when you add or rename views.
- `MODELS` holds one entry per car: `name`, `kind`, `body`, `engine`, `gearbox`, `tint`, the figures (`power`, `accel`, `top`, `weight`, `cc`, `powerAt`, `torqueAt`, `accel200`, `brake`, `dims`, `wheelbase`, `split`), `headline`, `intro` and `paints` as `[scene, name, hex]`. Every `[data-m="…"]` in the model view takes the field of the same name.
- `STORIES` holds the home news feature (`date`, `cat`, `title`, `text`, `img`, `alt`) and `SLIDES` the highlights (`kicker`, `title`, `label`, `link`, `img`, `alt`); one `carousel()` drives both.
- In a framework project, replace the router with real routes (one per car and per article), keep the same URLs where possible, and turn `at` into ordinary fragment links.
