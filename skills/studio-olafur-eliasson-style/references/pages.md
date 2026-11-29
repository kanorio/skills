# Pages

Every recipe uses the same views from `assets/template.html`. Keep the order inside a view; drop a view the brief cannot fill, together with its links in the drawer. Header, drawer, home, artworks, the detail view and 404 always ship.

## Routes

Hash routes, handled by `parse()` and `show()`; they work inside a sandboxed frame that refuses URL changes, and every one can be opened directly.

| Route | View | Notes |
|---|---|---|
| `#/` | `home` | the feed of posts |
| `#/artworks?medium=&view=list` | `artworks` | `medium` preselects a filter, `view=list` opens the list |
| `#/artwork/<slug>` | `item` | an artwork's detail page; an unknown slug shows 404 |
| `#/exhibitions?when=` | `exhibitions` | `current`, `upcoming` or `past` |
| `#/exhibition/<slug>` | `item` | an exhibition's detail page, the same four bands |
| `#/read?kind=&view=list` | `read` | the texts |
| `#/read/<slug>` | `text` | one text; an unknown slug shows 404 |
| `#/studio?at=jobs` | `studio` | `at=` scrolls to a section ID |
| `#/contact?topic=` | `contact` | preselects the topic (`press` shows the publication field) |
| `#/search?q=` | `search` | searches the artworks, exhibitions and texts already on the page |
| `#/legal` | `legal` | privacy and imprint |
| anything else | `404` | |

## Recipes

### Artist or artist studio (the template)
Home feed of 6 to 10 posts (a work on view, a work installed, a talk, a studio note, a job), the rest behind "Older" → Artworks (newest first) → a detail page per work with six to twelve pictures → Exhibitions (newest first, upcoming at the top) → a detail page per exhibition → Read (essays, conversations, notes, each with a picture of the page or book) → Studio (cover, paragraph, picture stack, names) → Contact (cover, addresses, form).

### Photographer
Works become series; each detail page holds the series' pictures (eight to twenty `pics`) and the thumbnails band is the overview. The filter becomes the genre or the place. Books can be a third kind of detail page with the same bands.

### Architect or designer
Works become projects; the details table holds client, location, size, status and collaborators. Exhibitions becomes "Lectures and exhibitions" or is dropped. The feed mixes site photographs with drawings and models.

### Illustrator, ceramicist, maker
Works become pieces or series; the details table holds medium, dimensions, edition and availability. Add an "Editions" topic to the contact form instead of a shop. Read can hold process notes.

## Section anatomy

### Header and drawer
- `.site-header`: `a.brand` (wordmark), `.hd-mid` with `#hd-search`, `#hd-count` and `nav#hd-tabs` (one shows per view), `.hd-right` with `nav.trail` (`#here`, `#sec`), `#menu-open` and `#theme-toggle`.
- `dialog.drawer#menu`: `.d-top` (search field `#m-q` and the close button), `nav` with `h2` group labels and links, `.d-more` with `#theme-switch`, and the studio letter `form[data-form="newsletter"]`.

### Home (`data-view="home"`)
- `h1.sr`; `.feed` → `img.object` and `article.drift` posts with `style="--x:NN"` (left edge, 0 to 47, percent). `.drift.later` posts wait behind the "Older" button.
- Each post: `a.pic > img[data-img]`, then `.cap` with paragraphs and `p.when > time[datetime]`.
- Vary `--x` widely from post to post (for example 44, 8, 34, 14, 42, 4). Keep every picture in its own band.

### Artworks, exhibitions and texts (indexes)
- `.ihead`: `h1.sr`, one line of `[data-filter]` text buttons, the count (`.count` with `data-one`/`data-many`) and, on artworks and texts, the Images/List switch (`[data-layout]`).
- `.index` → `p.yearmark > span` and `ul.tiles` (`#tiles`, `#shows`, `#texts`) → `li.tile` with `data-slug`, the filter key (`data-media`, `data-when` or `data-kind`), `data-year`, then `a.ph > img[data-img]` (tabindex -1) and `a.tt > span.t + span.v` (the grey line: venue, or "2026 — Essay"). Artwork tiles also have `span.m` (material and year) for the list.
- Text tiles carry `data-meta` (kind, date, minutes) and `data-more` (one sentence for search and fallbacks).
- The tiles are the lists: detail pages, next links and search all read them.

### Detail (`data-view="item"`, artworks and exhibitions)
- `section.cover#w-cover > h1.cover-title#w-title` ("Title, year").
- `section.thumbs-sec#w-thumbs` → `p.ghost > span[data-ghost]` and `.thumbs#w-thumb-list` (buttons built by script; each scrolls to its picture).
- `section.room#w-images` → `p.ghost` and `#w-frames` with `figure.frame[data-word]` per picture: `img`, `figcaption` with the title link, place and year, photographer, and "1 of n".
- `section.tint#w-info` (`--tint-h`) → `#w-text`, `ul.keys#w-keys`, `.details` with `dl#w-facts` and `dl#w-related`, and `nav.pager` with `#w-back` and `#w-next`.
- `spy()` underlines the header word of the band in view and sets `in-room` on `<html>` over the charcoal band.
- The markup holds the first artwork, all its pictures included, so it shows without JavaScript. `WORKS[slug]` and `SHOWS[slug]` hold the rest: `pics` as `[picture key, place and year, photographer]`, `facts`, `text`, `keys`, `tint` (a hue, 0 to 360), and `shows` or `works` for the Related table; exhibitions also have `years`.

### Text, studio, contact, search, legal, 404
- Text: `section.cover.short > h1#p-title`, then `article.post` with `p.meta#p-meta`, `#p-body`, `ol.notes#p-notes`, `nav.pager`. The first text is written out; `POSTS[slug]` holds the others.
- Studio: `section.cover`, `p.lead`, `.stack` (images, and `.two` for a pair), `section.team` with an underlined `h2` and `ul` lists in three columns, `#jobs`.
- Contact: `section.cover`, `.addr` (centred `address` blocks, blue email links), `.contact-form` with `form[data-form="contact"]` and `[data-success="contact"]`.
- Search, legal and 404 open with a cover too.

## Pictures in scripts

Every picture file appears in the markup at least once with `data-img="<key>"`. At start-up the script reads them all into `PICS` (src, size, alt), and `imgTag(key)` builds every other picture from there: frames, thumbnails, text figures. Scripts never hold a path, so `scripts/inline.mjs` embeds each file once per appearance in the markup and never again for scripted copies. Pictures that appear nowhere in the markup (the extra views of the second, third… work) go into the `IMAGES` map with their path written out in full (`"loom-2": ["images/loom-2.webp", 1200, 800, "alt text"]`), never assembled from variables, so `inline.mjs` can embed them. Each file is embedded once per place it is written.
