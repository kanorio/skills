# Pages

Every view lives in `assets/template.html` as a `[data-view]` block behind a small hash router (`#/`, `#/section?s=…&sub=…`, `#/topic?t=…`, `#/article?id=…`, `#/video?v=…`, `#/magazine`, `#/subscribe`, `#/search?q=…`, `#/help?topic=…`, `#/about`, `#/privacy`, anything else is the 404). Each view's first screen is written in the HTML; rows, streams and lists are filled from the data at the top of the script.

## Recipes by kind of site

| Site | Views, in order of importance | Notes |
|---|---|---|
| Daily or weekly newspaper | front page, section fronts, article, topic pages, search, subscribe, reader services, about, privacy, 404; video and magazine if the paper has them | The full template. |
| Local or community news site | front page, section front filtered by town, article, search, reader services (tips and corrections), about, privacy, 404 | Sub-row filters by town or neighbourhood; the gauge shows a river, tide or weather reading. |
| Campus paper | front page, sections (news, sport, arts, opinion), article, search, about, privacy, 404 | The volume line becomes the issue; subscribe becomes "Get the weekly email". |
| Trade or policy publication | front page, beats as sections, topic pages for running stories, article, magazine view as the quarterly, subscribe with team plans, search, about, privacy, 404 | Video becomes briefings; most read becomes "Most cited". |
| Newsletter with an archive | front page (lead package and stream), article, topic pages, subscribe, about, privacy, 404 | Drop video and the magazine; put the newsletter box under the lead package. |

## Shared parts

- **Header `.top`** (every view). `.tools` left: menu (`[data-open-menu]`), search link, `#bar-sec` (inner pages only). Middle: `.editions` on the front page, the small nameplate (`.inner-only`) elsewhere; `#bar-sub` adds the magazine's word. Right: `#theme-toggle`, Subscribe, Log in (`[data-open-login]`).
- **Masthead `.mast-main`** (front page only): `.mast-date` (date, then volume and number), the nameplate, `.gauge` (one local reading, the second line muted).
- **Section row `.nav`** (front page only): `<li>` of a link and a `.chev` button with `data-dd="<section key>"`; the dropdown `#dd` is filled from `SECTIONS` and the three newest stories. Links without a dropdown (Video, Magazine) have no chevron.
- **Footer `.site-footer`**: `.foot-top` (nameplate, a link to this week's corrections), `.foot-grid` with five `<div>`s of an `<h2>` and links, then `.desk` (the newsroom's address, front desk and hours, then small links for tips, the email briefing, notices and advertising), `.foot-base`.
- **Overlays**: `#menu` drawer (search form `#m-form`, `#menu-list` built from `SECTIONS`), `#login` dialog (form `data-form="login"`), `#promo` bar (shown on section, topic, article and search; `#promo-x` dismisses it for good), `.toast` for Share and Save.

## Front page `[data-view="home"]`

1. Visually hidden `<h1>` with the paper and date.
2. `.front.cols`: `.col-l` holds two `.pkg` (a `<div>` of one or two `.story` beside a `<figure>` with `.cap` credit), `.strip` (bold label, three to five links), `.trio.cols` (three text stories). `.col-r` holds `.story.feature` (picture, `.h-light` headline, summary, read time) and `.op` (label, `.opgrid.cols` of two `<div>` of name-plus-headline links).
3. `.blockhead.heavy` and `.index.cols` `data-list="index"`: five sections, each a label, picture and three headlines, from `STORIES`.

## Section front `[data-view="section"]`

`.sechead` (`#sec-title` slab, `#sec-subs` sub-row of `[data-sub]` buttons, rebuilt from `SECTIONS[key].subs`), `.lead3.cols` `data-list="sec-lead"` (large picture story, smaller picture story, text story with `.inset`), `.row5.cols` `data-list="sec-row"`, `.adslot` (house advertisement), `.blockhead` and `.row5` `data-list="sec-group"`, then `.stream.cols`: `.tabs` (Latest tab, `#sec-q` search), `.feed` `data-list="sec-feed"` (five at a time, `#sec-more`), `.rail` with `.mostread` `data-list="most"`. Picking a sub-row filter re-renders the stream only; typing in the tab searches all stories.

## Topic page `[data-view="topic"]`

`.sechead.tophead` (`#tp-kick`, `#tp-title`, a round `[data-share]`), `.lead3` `data-list="tp-lead"` with an `.h-light` text column, `.row5` `data-list="tp-row"`, `.stream` with `.feed` `data-list="tp-feed"` (four per page) and `#tp-pager` ("Page n of m" and numbered buttons). Topics are `TOPICS[key] = { kick, name, ids }`.

## Article `[data-view="article"]`

`.art-sub` (related links), `.art-head` (`#art-kick`, `#art-h1`, `#art-deck`, `.acts` with `#listen`, a Share pill and `#save`), `.art-fig` (`#art-img`, `.cap.long` with caption and credit), `.byline` (`#art-av` initials, `#art-by`, `#art-time`), `.prose` `#art-body` (paragraphs, `<h2>`, `<blockquote>`, `<figure>`), `.related` `data-list="related"`, `.nlbox` (newsletter form), `.blockhead` "Read next" and `.row5` `data-list="art-more"`. The sample keeps one full story body; other ids show their summary and a sample note until real text is added.

## Video `[data-view="video"]`

`.vhead` (kicker, serif `<h1>`), `.chips` of `[data-vf]` filters, `.player-wrap` (`#player` with `#pl-img`, `#pl-btn`, `.progress`; `.player-text` with `#pl-kick`, `#pl-title`, `#pl-desc`, `#pl-dur`), label, `.vrow` `data-list="videos"` of `.vcard` (portrait picture, `.playbtn`, headline, `.dur`), `#v-more`, `.vfoot`. A card opens `#/video?v=<id>` and loads it into the player. The page is dark in both themes.

## Magazine feature `[data-view="magazine"]`

`.giant` `<h1>` (one `<span>` per line, capitals, gradient; `fitGiant()` scales the type so the widest line fills the container, on show, on resize and when the fonts load), `.mag-hero` full-bleed picture with credit, `.mag-col` (`.mag-dek`, byline, `.prose` intro), then `.entry` sections (`.wide` capital head, serif `<h3>`, text, picture). Dark in both themes.

## Subscribe `[data-view="subscribe"]`

`.sub`: small nameplate, light `<h1>`, `.flagpill`, `.terms` tabs (`[data-term="m"|"y"]`, prices from `PRICES`), `.plans` of `.plan` told apart by format, not by number of readers (radio, name, `[data-price]`, a `.fine` line that says what the plan covers, a `.tag` that names its content), `#sub-go` Continue (opens `#checkout` with form `data-form="subscribe"`), outlined gift link. Then `.ledger` (light heading, one line of source, and rows of spending item, ink bar and cents under a 2px rule) and `.ednote` (a credited picture beside a note from the editors and a link to how the paper is owned).

## Search `[data-view="search"]`

Slab `<h1>`, `.sform` (`#s-q`), `.filters` (`#s-sec` from `SECTIONS`, `#s-op` include opinion, `#s-sort`), `#s-count`, `.feed` `data-list="results"`. Every word must match the headline, summary, sub-section or author.

## Reader services `[data-view="help"]`

`.svc` on warm paper: `.svc-head` (light `<h1>`, line, `#h-form` filtering the answers as you type), `.cards.faq` of `.card` with `<details>` answers, `#faq-none`, `.contact` (text and form `data-form="contact"`; `?topic=` preselects `#c-topic`).

## About `[data-view="about"]`

`.manifesto` (kicker, a light `<h1>` set low on a tall white field), `.owners` (full-bleed picture, scrim, a light serif heading in white, text and `.roundgo`), `.stats` (four light numbers with lines), `.standards` (light heading, ruled list), `.darkband` (three newsroom notes in ruled columns).

## Privacy and 404

Privacy: slab `<h1>`, date, `<h2>` sections of reading text. 404: nameplate, light `<h1>`, line with a link home, search form `#l-form`.

## Data

`SECTIONS` (key → name, filter label, sub-sections), `AUTHORS`, `STORIES` (id, section, sub-section, kicker, headline, summary, author key, ISO date, minutes, picture key or empty), `TOPICS`, `VIDEOS`, `MOST`, `PRICES`, `ALT` (picture key → alt text), `SIZE` (picture key → width and height when not 960 × 640). Each picture file is written once: on its first visible `<img>` in the markup, or in `<template id="pics">` when no view shows it statically. Everything else refers to it by `data-pic`, and `fillPics()` copies the `src`.
