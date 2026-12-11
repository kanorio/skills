# Pages

Every view is a `<section data-view="…">` behind the hash router (`#/offers`, `#/cabin?c=gallery`, `#/club?at=join`). Every inner view starts with the same head: `nav.crumbs` (home icon, links, `span.jump > select[data-jump]` for the current page) and `h1.page-title`. Header, footer, home and 404 always ship.

## Recipes

| Site | Views, in nav order |
|---|---|
| Airline, rail or ferry operator | home, offers, offer, routes, cabins, cabin, aircraft, club, baggage, news, article, about, help, contact, legal, 404 |
| Tour operator or travel agency | home (fares become departures), offers (tours), offer, routes (where we go), club, baggage (what to bring), news, about, help, contact, legal, 404 |
| Transit authority or airport | home (trip tool = journey planner, status, tickets), routes (network map), cabins (ticket types), cabin, baggage (rules), news, article, about, help, contact, legal, 404 |
| Bank, insurer or utility with many products | home (trip tool = three common tasks), offers (plans), offer (terms and rate table), cabins (product families), cabin, club (customer account and tiers), baggage (rules and fees with a calculator), news, about, help, contact, legal, 404 |

## Shared parts

- `header.site-header`: `.hd-top` (`a.logo`, `.util` with account links, `#search-open`, `#theme-toggle`, `#menu-open`), `nav.hd-nav` with five links, `#search-row` (hidden search form). The `section` map in the script marks which header link stays current for each view.
- `dialog#menu.sheet`: the phone menu, chevron rows and the account links.
- `footer.site-footer.arc`: `.ft-cols` (four columns), `.ft-note`, `.ft-base` with `.social` and the copyright.
- `.float` (fixed, `data-capture-hide`): `a.helpbot` and `button#to-top`.

## Home `#/`

1. `#hero`: `.slide` figures (first one carries `.is-on`), `.disc` with `[data-cap]`, `[data-sub]` and `.dots` (dot buttons and `#hero-pause`). Captions for every slide live in `CAPTIONS`.
2. `section.quick.arc`: `.pills` (role tablist: `#t-book`, `#t-status`, `#t-checkin`) controlling `#p-book`, `#p-status`, `#p-checkin`. `#p-book` holds `.book-tabs` (`#t-flights`, `#t-rail`) and `form[data-form=book]` (`.radios`, `.grid-form` with `#b-from`, `#swap`, `#b-to`, `#b-out`, `#ret-field`). The flight-status and booking-lookup forms show `.result[data-success]` lines.
3. `#h-fares` section: `.fares` with eight `a.fare` (picture, `.route`, `.fare-date`, `.from b`, `.go`) and `.fare-note`.
4. `#h-more` section: `.tiles` with three `a.tile`.
5. `#h-ease` section: `.ease`, two inline SVG illustrations with a link and a line each.
6. `.explore`: a framed box with a dotted globe and an outline button to the route map.
7. `#h-award` section: `a.pool`, the green members banner with a big title on the left and a short award chart (`ul.awards`, big figures with a line each) behind a white rule on the right.
8. `#h-news` section: `.newsgrid` with `a.mini` rows on the left and `.promo` (underlined tabs, two figures, `.app`) on the right.

## Offers `#/offers`

Head, then `form.filter[data-form=filter]` (checkboxes named `cat`, `#filter-go`), `#offer-count` (screen readers), `#offer-note` (filled from `?to=`), `#offer-rows` with `article.row[data-cat]`, and `#offer-empty`. `?cat=` preselects one category.

## Offer `#/offer`

Head with the list name as the title, then `article.narrow.article`: green `h2.sec-title`, date, intro, numbered `.terms`, `.table-wrap > table.table`, more terms, and a solid button.

## Routes `#/routes`

Head, boxed `.tabs` whose buttons carry `data-net` (`all` shows every group, the others dim the rest), `svg#map.map` with `.land` shapes and route groups `.reg`, `.long`, `.seas` (each with `.line`, `.dot` and labels) plus the `.hub`, `.legend`, one short tab panel per network, then `.band.band-grey.arc` with `.acc` details and `.chips`.

## Cabins `#/cabins` and cabin `#/cabin?c=…`

Cabins: head, then `.stack` of `a.tile.big`. Cabin: head (`[data-c=name]`), `.feature` (picture `[data-c=img]` and `.over` card), `.strip`, a second `.feature` with `.over.right`, and `.duo`. The three variants are in `CABINS`; `#cabin-jump` lists them.

## Aircraft `#/aircraft`

Head, `.frame` with the side-view SVG and an outline button, `.facts`, then `.band.arc` with `.seat-tabs` (`data-zone` = `all`, `a`, `g`, `e`) and `#seatmap`, which the script fills with an SVG drawn from row and seat positions (the text summary stays for readers without JavaScript).

## Club `#/club`

Head, three `.tile`s, `#tiers` with the tier table, then `#join.band.arc` with `form[data-form=join]` and its `[data-success=join]` panel.

## Baggage `#/baggage`

Head, boxed `.tabs` (`#tb-1` to `#tb-4`) and panels `#bg-1` to `#bg-4`. The first panel holds the calculator (`#calc-zone`, `#calc-cabin`, `#calc-tier`, `#calc-out`, values in `ALLOWANCE` and `EXTRA`) above the allowance table; the others are `.dense` lists.

## News `#/news` and article `#/article`

News: head, `#news-rows` with `article.row[data-page]`, `#news-pager`. Rows without a picture use `.ph`. Article: head (the list name as title), `article.narrow.article` with the green title, date, paragraphs and a 600px `figure`.

## About `#/about`

Head, `.split` (picture and intro), then `.band.band-grey.arc` with a short centred statement, green section headings, a `.split` with a button, and a second `.split`.

## Help `#/help` and contact `#/contact`

Help: head, centred `h2.sec-title`, `#q-note` (search result line), `ol#asked` of details with numbered circles, then `.band.arc` with `.cats` of white `.card`s with `.links`. `?q=` filters and opens matching questions. Contact: head, `.split` with `form[data-form=contact]` and its success panel, and an `aside.card` with a table of phone lines.

## Legal `#/legal` and 404

Legal: head and an `article.narrow.article` with green section headings. 404: a centred title, one line and two buttons.
