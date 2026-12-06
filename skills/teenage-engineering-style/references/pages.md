# Pages

The template is one HTML file with hash routes. Each view is a `section[data-view]` with a `data-ground`; the router shows one view at a time, copies its ground to `<html>` so the header and footer follow it, sets the title and marks the current header link.

| Route | View | Ground | Kind |
|---|---|---|---|
| `#/` | the parts cabinet, countdown, two full-bleed renders, the range | black | home |
| `#/store` (`?cat=radios`) | category filter, countdown bar, delivery note, product grid | white, black header | products |
| `#/buy?id=<id>` | gallery, facts, quantity, add to cart, accessories, related | white, black header | product |
| `#/story` | one product told in renders, a line drawing, callouts, figures and specs | black | features |
| `#/cart` | cart lines, totals, checkout form, featured products | white, black header | cart |
| `#/guides` | language filter and colour-striped guide rows | mid | docs |
| `#/guide?id=<id>` | one guide: line drawing, index, sections, box contents, notices | ink | guide |
| `#/downloads` | software release with notes and older versions | mid | download |
| `#/now` | the journal with tag filter | pale | blog |
| `#/stores` | store locator with search and product filters | pale, orange header | locations |
| `#/contact` (`?topic=repair`) | contact and repair form | pale | contact |
| `#/newsletter` | sign-up form | white | signup |
| anything else | 404 | black | 404 |

## Recipes

- **Hardware or object maker** (the sample): home, store, product, story, cart, guides, guide, downloads, journal, store locator, contact, newsletter, 404.
- **Furniture, lighting or homeware brand**: the store as the catalogue, stories for collections, guides become assembly and care sheets, downloads become CAD and spec files, the locator lists showrooms. Drop the countdown if there is no drop.
- **Software or app maker with a device**: story for the device, downloads for releases, guides for documentation, the journal for release notes. The store can shrink to accessories.
- **Design studio with its own products**: home as a project cabinet (each drawer a project), the store for editions, the journal for studio news, contact for commissions.
- **Small instrument or audio shop**: the store and product pages carry the site; stories are optional; the locator becomes "where to try it".

## Section anatomy

- **Header** (`#top`): `.wm` two-line name, `nav.groups` with four `.grp` (each `svg.picto`, `a.grp-h` and a `ul` of three links), `p.micro`, `#theme-toggle`, `a.mark`; on phones `.cartbox` (with `[data-cart-count]`) and `#menu-btn`. On desktop, `a#fcart.fcart` is the cart tab that appears on the right edge once `#top` scrolls out of view.
- **Menu** (`dialog#menu`): `.m-bar` (mark and `#menu-close`), `.m-search` with `#m-q`, product groups, `.btn-grey`, `.rows` of links with chevrons.
- **Parts cabinet** (`#cab.cab`): `.cab-txt` (h1, a paragraph and `ol#cab-notes`, one `li#dn-N` per drawer with a `b` title; the open one has `.on`) and `.cab-face` (the cabinet `img` and `ol#drawers`). Each drawer `li` sets `--x`, `--y`, `--w`, `--h` (percent of the picture) and `--lx`, `--ly`, `--lw`, `--lh` (the label slot, percent of the drawer), and holds `button.dr[aria-pressed][aria-controls]` with `span.lb` (`i` number and name). Locked drawers carry `aria-disabled="true"`. Then `p.next` with a `span.cd[data-countdown]`.
- **Full-bleed render** (`a.bleed-link > figure.bleed`): one picture as wide as the screen with a small caption. Two per site at most.
- **Range** (`figure.home-range`): a picture up to 860 px wide with rounded corners and a caption row with a link.
- **Store tools** (`.store-tools`): h1 `#h-store`, `#cats` filter buttons with `data-cat`, `#count`, `.bar-black` with a countdown, `.bar-grey` with an icon and a note.
- **Product grid** (`ul#shop.shop`): six columns; `li.item` spans two, `li.item.w` three. Each `li` holds `data-id`, `data-cat`, `data-name`, `data-price`, optional `data-desc` and `.soldout`; inside, `a.pic > img[data-img]` plus an optional `span.badge`, then `.ttl` with the name link, `.price` and `button.add[data-add]`.
- **Product page** (`.buy-top`): `.gallery` (`#slides` with the studio `.slide`, the `.slide.scene` and `#b-draw.slide.draw`, `.g-prev`, `.g-next`, `#dots`) and `.buy-info` (`#b-name`, `#b-note`, `#b-desc`, `#b-specs`, `#b-price`, quantity `#b-minus`, `#b-qty`, `#b-plus`, `#b-add`, `#b-added`, `#b-story`, `#b-guide`); then `#b-acc` and `#b-rel` grids of four.
- **Story** (`.v-story`): `.st-hero` with `.st-code` and the headline; `figure.bleed`; `.st-block` sections with `h2` and a paragraph; `.drawing` (a `g-*` line drawing with `ol.callouts`); `ul.numbers` of `b` figures with captions; `ul.caps-list`; `dl.specs`; `.st-end` with the call to action.
- **Cart** (`.v-cart`): `.cart-h` (`#h-cart`, `#cart-visit`), `#cart-full` with `#cart-left` (`ul#cart-lines`, `.sum` with `#c-sub`, `#c-ship`, `#c-tot`) and `.checkout` (`form[data-form="checkout"]`), then `#featured`.
- **Guide rows** (`ul#g-rows`): each `li` has a product colour class (`.c-green`, `.c-orange` …, plus `.lt` when the colour is light), `data-id`, `data-name`, `data-kind`, `data-sym` (the `g-*` line drawing to show), `data-lang` and `data-v`. The guide page reads only these.
- **Guide** (`.v-guide`): `.gd-head` (`#gd-name`, `#gd-kind`, `#gd-v`), `.gd-draw` with `svg#gd-draw`, `.gd-dl` (`#gd-v2`), `ol.index`, `.gd-sec` blocks with `.cols`, `ul.box` (what is in the box, with `svg#gd-box`), `.reg` notices.
- **Downloads** (`.v-downloads`): `.tabs` with the h1 (26 px), `.dl-intro` (19 px), `.rel` rows (version and date at 26 px, `a.get`, release notes at 16 px), `details.older`.
- **Journal post** (`article.post[data-tag]`): `p.date`, h2, `figure.media`, `.col` with paragraphs, small `h3` questions, an optional `figure.media.small` and a file link.
- **Store locator** (`.v-stores`): `.loc-h`, `.loc-tools` (`#loc-q`, round `button.rc[data-carry]` filters), `.loc-region` blocks with `p.loc-c` country names and `ul.dir` of `li[data-carry]` shops, `#loc-empty`.
- **Forms**: `form[data-form]` with `label.field` (a `span` label, the control, `small.err`), a `.btn` submit and a hidden `.ok` panel.
- **Footer** (`.foot`): `.f-more` (phones only) and `.f-row` with `#region`, links and copyright.

## IDs and data the script uses

`#top`, `#menu`, `#menu-btn`, `#menu-close`, `#m-q`, `#theme-toggle`, `#fcart`, `#cab`, `#drawers`, `#cab-notes`, `#shop`, `#cats`, `#count`, `#h-store`, `#shop-empty`, `#featured`, `#slides`, `#dots`, `#b-name`, `#b-note`, `#b-desc`, `#b-specs`, `#b-price`, `#b-minus`, `#b-qty`, `#b-plus`, `#b-add`, `#b-added`, `#b-story`, `#b-guide`, `#b-draw`, `#b-acc`, `#b-rel`, `#cart-full`, `#cart-left`, `#cart-lines`, `#cart-visit`, `#h-cart`, `#c-sub`, `#c-ship`, `#c-tot`, `#langs`, `#g-rows`, `#gd-name`, `#gd-kind`, `#gd-v`, `#gd-v2`, `#gd-draw`, `#gd-box`, `#tags`, `#now-empty`, `#loc-q`, `#loc-empty`, `#c-topic`, `#region`.

Data attributes: `data-view`, `data-ground`, `data-nav`, `data-cart-count`, `data-cartlink`, `data-countdown`, `data-img`, `data-add`, `data-cat`, `data-id`, `data-name`, `data-price`, `data-desc`, `data-lang`, `data-v`, `data-sym`, `data-kind`, `data-tag`, `data-carry`, `data-form`, `data-echo`, `data-ref`.

Script maps to edit: `DETAIL` (notes, specs, accessories and related products for the main products), `SYM` (which product has a line drawing for its third slide), `titles` (page titles), and the scene picked for each product's second slide in `fillBuy`.
