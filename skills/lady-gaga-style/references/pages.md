# Pages and sections

Every view in `assets/template.html` is a `<div data-view="name">`, reached by `#/name` links. In a framework project each view becomes a real route.

## Recipes by kind of site

Pick the closest recipe and drop what the brief cannot fill. Header, footer, home and 404 always ship.

| Site | Views | Home, in order |
|---|---|---|
| Singer, band or DJ (the template) | home, story, music, release, live, show, shop, product, join, about, contact, privacy, terms, 404 | hero with the era lettering, the year as a scattered timeline, the docked strip |
| Visual or performance artist | home, story, music (as series), release (one per body of work), live (as exhibitions and performances), show, about, contact, privacy, 404 | hero with the current series, the year of works and shows |
| Theatre company, drag or comedy act | home, story, music (as productions), release, live (as the run, one city row per venue), show, shop, join, contact, privacy, terms, 404 | hero with the current production's lettering, the season from rehearsal to opening night |
| Album or campaign microsite | home, release (one era, without the music index), live, shop, product, join, privacy, 404 | hero, the campaign year, then a link to the record |
| Label or collective | home, music (as artists, each artist an era), release, live, show, shop, about, contact, privacy, 404 | hero for the newest release, moments across artists |

An era is whatever the person makes in chapters: a record, a series, a season, a production, a collection. Keep the vocabulary of the brief ("Series", "Season", "Production") and keep the components.

Stage views (black by default): home, story, music, release, live, show, about, 404. Paper views (white in every theme): shop, product, join, contact, privacy, terms. The list lives in `PAPER` in the script.

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Header | `.site-header`, `.bar`, `.bar-l`, `#menu-open`, `.nav.nav-l`, `.brand`, `.nav.nav-r`, `[data-bag-open]`, `[data-bag-count]`, `#theme-toggle` | Four links left, the wordmark centered, two links, the bag and the toggle right. Transparent over the home hero (`[data-route="home"]`), solid elsewhere. Links collapse into `#menu` below 960px. |
| Menu | `dialog#menu.menu.stage`, `#menu-close` | Full-screen black, the wordmark and large serif capitals. |
| Hero | `.hero.stage`, `.hero-art`, `.hero-copy`, `.kicker`, `.lettering.hero-word`, `.down` | The art is an `<img>` with `object-position` keeping its light away from the lettering. One kicker, one lettering H1, a round arrow to `#timeline`. |
| Lettering | `svg.lettering` with `<text class="f-rough">`, `--lh` for height | One word per lettering. Treatments: `f-rough`, `f-melt`, `f-scan`, `f-rough-sm`, or class `it` for italic. Give it `role="img"` and `aria-label` when it is the heading. |
| Timeline | `#timeline`, `.t-stage`, `#moments.moments`, `.t-item`, `.h-on`, `--hy`, `--hw`, `--hx`, `.up`, `--x`, `--w`, `--up` | One list for the whole year, oldest first. From 1024px up (with motion allowed) the script adds `.h-on`: the section becomes as tall as the row is wide, `.t-stage` sticks to the screen and the row slides left as you scroll; each item sets its height in the stage (`--hy`), its width (`--hw`) and an optional overlap (`--hx`). Otherwise items stack with `--x`, `--w` and `.up`/`--up` (check that two pulled items never share the same columns). `#/latest` opens home at the timeline and `#/latest?m=<moment id>` scrolls to a moment in either layout. |
| Moment | `article.moment`, `.wide`, `.feature`, `.m-art`, `.m-play`, `.m-title`, `.m-title.cap`, `.m-meta`, `data-kind` | Square art by default, `.wide` for 16:9, `.feature` for a big 16:9 picture whose title is the caption over it. The kind icon is `#i-disc` (release), `#i-film` (video), `#i-mic` (live), `#i-spark` (news). |
| Stamp | `.stamp`, `.stamp-frame` (`#o-arch`), `.stamp-title`, `.stamp-note` | A milestone: mono date, serif title in capitals, tracked mono note. The frame stretches to the box. |
| Figure | `.stat.corners`, `.stat-num`, `.stat-note` | One big number in italic serif and one or two tracked mono lines. |
| Fan note | `.note`, `figure`, `figcaption`, `blockquote`, `cite` | The fan's photo (14px corners) and name, then the reply in an accent box with the signature. |
| Sticker | `svg.t-item.doodle` with `<use href="#d-…">`, `#sticker` filter, `figure.t-item.cutout` | Solid shaded accent motifs of the era with a paper die-cut edge, decorative (`aria-hidden`); a cut-out photo with tape and a handwritten caption. |
| Strip | `.strip[data-strip]`, `.strip-label`, `.strip-thumbs`, `.wire`, `.strip-marker`, `.is-min` | Built from the moments; sticky at the bottom of the screen on home, shrinks to the wire after the hero. Hidden without JavaScript. |
| Story | `.story`, `.story-head`, `.title`, `.story-art`, `.prose`, `.lead`, `blockquote`, `.story-nav` | Kicker linking back to the year, serif capitals title, mono date and byline, a 16:9 image, a 680px column, a pull quote with an accent rule, credits as a list. |
| Music top | `.music-top`, `.era-index`, `[data-era-link]`, `.feature-stage`, `[data-feature]`, `[data-feature-next]`, `[data-feature-link]`, `.feature-bar` | `#/music?era=<id>` features an era; the cover and the pill open its release page. |
| Collection | `.collection`, `.coll-side`, `[data-format-filter]`, `#releases.releases`, `a.rel[data-format]`, `.coll-tools`, `button[data-layout]`, `[data-load]`, `[data-more]` | Vertical format filters, a three-column grid or a list (remembered), nine items before "Load more". Formats: album, single, ep, live, remix. Each card links to its release page. |
| Release | `.release#r-top`, `.rel-index`, `article.era[data-era]`, `--era-a`, `--era-b`, `.era-head`, `.era-cover`, `.era-video`, `.vid`, `.vid-thumbs`, `[data-vid-cap]`, `#r-listen.listen`, `.era-intro`, `.intro`, `.tracks` | `#/release?era=<id>`. Only the selected era shows; all show without JavaScript. The listen box moves under the selected era's video; an era without a video hides the "Videos" link. |
| Tour | `.live`, `.live-list.corners`, `.live-head`, `.cities`, `details.city[data-region][data-nights][data-xy]`, `.city-name`, `.city-venue`, `.city-dates`, `.status` (`.hot`, `.out`, `.soon`), `.city-shots`, `.nights`, `.city-more`, `#tickets` | `data-nights="2027-02-12 18:30, …"` builds one row per night; `.out` shows "Sold out" on every night, `.soon` shows "Presale details". `#/live?region=asia` filters, `#/live?city=c-tokyo` opens a city. On phones the tour head docks to the bottom of the screen. |
| Route map | `.live-map.stage`, `svg.map`, `#dots`, `#land`, `[data-route]`, `.node`, `.ring` | `data-xy="x,y"` on each city places it in the 600 by 800 map; the script joins them in order and lights the open or hovered city. Redraw the `#land` path for the real tour. |
| Night | `.show`, `.show-top`, `.back-it`, `#sh-city`, `#sh-line`, `#sh-nights`, `#sh-tickets`, `.btn.serif`, `.gallery`, `.quotes`, `.quote.corners`, `.merch.corners` | `#/show?city=<id>` fills the title, venue, dates and nights from the city row. |
| Shop | `#products.products`, `a.product[data-id][data-category][data-price][data-art][data-sizes][data-note][data-status]`, `.p-well`, `.p-art` (`--g`), `.p-flag`, `.p-name`, `.p-price`, `.tile[data-tile]`, `.tile-word`, `[data-filters-toggle]`, `[data-density]`, `#filters`, `[data-category-filter]`, `[data-sort]` | Cards carry everything the product page needs. `data-sizes` is a comma list or "One size"; `data-status="sold-out"` disables the button. Tiles show only in the featured order with no category. The density slider sets `--cols` from two to five (hidden on phones). `#/shop?category=music` opens the filters preselected. |
| Product | `.pd`, `.pd-side`, `[data-pd-back]`, `.views [data-box]` (thumbnails), `.pd-well`, `#pd-art`, `[data-form="add-to-bag"]`, `#pd-sizes`, `#size-error`, `.stepper`, `#qty`, `[data-add]`, `[data-added]`, `.details`, `[data-also]` | Filled from the card for `#/product?id=<id>`. The view buttons zoom the drawing through its `viewBox`; with photos, swap them for thumbnails. Five other products fill "You may also like". |
| Bag | `dialog#bag.drawer`, `[data-bag-list]`, `[data-bag-empty]`, `[data-bag-foot]`, `[data-bag-total]`, `[data-checkout]`, `[data-checkout-note]` | Kept in the `store` wrapper under `velour-bag`. Checkout says it is not connected; a real shop replaces the drawer with its cart and checkout. |
| Join | `.two`, `.perks`, `[data-form="signup"]`, `[data-fields]`, `[data-success="signup"]` | Email, first name, region, topics, a required consent box. |
| Help | `.help`, `.help-nav.side-list`, `.faq`, `details`, `.help-write`, `.desks`, `[data-form="contact"]`, `#c-topic` | Questions grouped by topic, then the desks and the form. `#/contact?topic=press` preselects. Privacy and terms share the left column. |
| About | `.title`, `.about-lede`, `.about-art`, `.cols-2`, `.facts` | The name in serif capitals, one serif sentence, a wide image, two text columns, three facts. |
| Legal | `.help`, `.legal` | Privacy and terms, grotesk headings, gray body. |
| 404 | `.lost.stage` | `LOST` in `f-melt` lettering, a serif capitals H1, one sentence, two buttons. |
| Footer | `.site-footer`, `.foot`, `.foot-end`, `.foot-icons`, `.foot-copy` | Two columns of small links, an icon row and the legal line in an inset panel. |

## Routing and state

- Links that start with `#/` change the view; `?key=value` after the view name is passed to it.
- Plain `#id` links (for example `#tickets`, `#r-listen`) scroll inside the current view and never change the route.
- The `titles` map in the script sets the document title per view; update it when you add or rename views.
- The theme (`velour-theme`), collection layout (`velour-layout`) and bag (`velour-bag`) are kept in the `store` wrapper, which falls back to memory inside sandboxed frames. Rename the keys for the real brand.
- In a framework project, replace the router with real routes and keep the same URLs where possible.
