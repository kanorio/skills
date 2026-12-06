# Pages and sections

Every view in `assets/template.html` is a `<div data-view="name">`, reached by `#/name` links. In a framework project each view becomes a real route. Query parameters preselect things: `#/menu?course=tea`, `#/locations?town=<town>`, `#/news?kind=seasonal`, `#/reserve?house=<house>`, `#/gifts?gift=<gift>&at=order`, `#/contact?topic=rooms`; `at=<id>` scrolls to a section of the view.

## Recipes by kind of site

Pick the closest recipe. Keep the order; drop rows the brief cannot fill.

| Site | Views | Home sections, in order |
|---|---|---|
| Restaurant group or dumpling house with several locations (the template) | home, menu, dish, locations, reserve, gifts, story, news, post, contact, faq, legal, 404 | hero media, welcome with inscription, belief block, signature-dish selector, latest news, far band, houses row, gift cards |
| Single restaurant or noodle bar | home, menu, dish, reserve, story, news, contact, faq, legal, 404 (locations becomes a visit section on reserve) | hero media, welcome, craft statement, band, dish selector, visit cells (address, hours, phone) in place of the houses row, news |
| Tea house or tea shop | home, menu (teas by origin), dish (one tea, with brewing cells), reserve (tastings), gifts (tins and sets), story, news, contact, faq, legal, 404 | hero media, welcome, statement about the leaves, band, tea selector, tasting times, gift cards, news |
| Bakery, dim sum counter or souvenir brand | home, gifts (as the shop), dish (as a product), locations (as shops and stockists), story, news, contact, faq, legal, 404 | hero media, welcome, statement, band, gift cards first, product selector, shops row, news |
| Calligraphy, tea-ceremony or craft studio | home, menu (as classes), dish (one class), reserve (class enquiry), story, news, contact, faq, legal, 404 | hero media, welcome, statement about the practice, band, class selector, steps cells, teacher in the story, news |
| Traditional-medicine or wellness clinic | home, menu (as services), reserve (appointments), story (practitioners), locations, contact, faq, legal, 404 | hero media, welcome, statement, band, services selector, houses row as clinics, FAQ teaser; no health claims the user cannot support |

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Loader | `.loader`, `.drop`, `.enso`, `#ink-bleed` | Shown once per visit with JavaScript and without reduced motion; hidden by `.done` after 2.6s. Holds the wordmark. Never put content in it. |
| Header | `.site-header`, `.header-inner`, `.brand` (the hanging red tag, about 104 by 245px, flush with the left edge; seal and wordmark on phones), `.nav` (hidden; keeps the current-page state), `.header-end`, `.tagline` (one gold action), `.header-tools`, `#theme-toggle`, `#menu-open` | No bar on desktop: the tag hangs top left, the gold tag and the two buttons sit top right, every link lives in the menu sheet. On phones a white bar with seal and wordmark. Between 760 and 1400px the content keeps 124px clear of the tag. |
| Menu sheet | `dialog#menu.sheet`, `.sheet-top`, `.sheet-links`, `#menu-close` | Large serif links, one button, a far wash band at the foot. |
| Home hero | `.hero`, `figure.slide` (one per picture, `.is-on` on the first; a `video` or `img` fills it), `.slide.ink` (the stand-in paintings: `.land`, `.crag`, `.birds`, `.lotus-big`, `.plum`, `.moon`), `.hero-ctrl` (`.hero-pause`, `.hero-dots`), `a.hero-down` | Full bleed, the full window height on desktop and 5:4 on phones. Only the controls sit on it. Cross-fades every eight seconds; pause stops it and any film; never auto-advances with reduced motion. |
| Welcome | `.welcome`, `.welcome-grid`, `.welcome-copy` (gloss, lead, actions), `.inscription` (`h1.vtitle` with two spans, `.vgloss`, `.seal`), a crag and birds at the sides | The section the scroll-down button reaches. Copy left, inscription right; on phones the inscription first. The H1 is the inscription (or a split title if the brand drops it). |
| Belief block | `.belief`, `.belief-copy` (`.title`, `.ornament`, `.statement`, `.btn`), `.belief-art` (`img` in greyscale, `p` on the soft gold band) | Words left, picture right; one sentence on the band. |
| Ink at the edges | `img.ink-side.crag`, `.ink-side.plum`, `.ink-side.birds` with `.l` or `.r` (and `.wash` on the ink ones), inside a section with `.clip-x` | One per section, behind the content, hidden on phones. Decorative: `alt=""`. |
| Wash band | `.band.wash` with `ridge.svg`, `.band.far.wash` with `far-peaks.svg` | Once on home (between news and houses), in the menu sheet and on 404. Never under every section. |
| Split title | `.title` (add `.start` to align left), `h1.split` or `h2.split` with one `<span>` per word, `.gloss` | Every section and page title. Two to four words. |
| Dish selector | `.stage-tabs[role=tablist]`, `.dish-tab[role=tab][data-tab]`, `.stage-panel[role=tabpanel]` | Three to five dishes, a `.carousel-count` (`[data-tab-count]`) under the arc, the `img.lotus` leaning in from the right. Each panel: the dish, gloss, `.h3` name, sentence, `.price`, a link. Without JavaScript all panels show in order. |
| News rows | `.news-list`, `li[data-kind]`, `.news-row`, `.date`, `.fan`, `.kind`, `.h3`, `.link` | The newest row is in the HTML; the rest come from `NEWS` in the script. Home copies the first three. |
| Houses row | `.house-row` | Up to four cells: name and one line. |
| Cards | `.cards`, `.card`, `.fan`, `.gloss`, `.h3`, `.price`, `.btn.sm` | Gifts and "goes well with". Price and button line up across a row. Home copies the first three gift cards from the gifts view. |
| Page head | `.page-head`, `.wrap.title` (`h1.split` and a short gloss), optional `nav.tabbar` and one `.ink-side` | The top of every inner view: the centred split title, one tracked line under it, nothing else. |
| Dish reel | `.reel[data-reel]`, `.reel-track`, `li.reel-item[data-text][data-href][data-label]` with a cut-out `img` (its `alt` is the dish name), `.reel-bar` (`[data-reel-prev]`, `.reel-count` with `[data-reel-count]`, `[data-reel-next]`), `.reel-caption` | Top of the menu. Five to fifteen dishes; the middle one is the largest and highest. Without JavaScript the dishes show in a row. |
| Menu | `.filters`, `.chips[data-filter=course]`, `#veg-only`, `.count[data-count=menu]`, `.course[data-course]`, `.course-side` (`.course-h`, `.gloss`), `.dishes`, `.dish[data-veg]`, `.dish-line` (name, `<i>` leader, `.price`), `.tag`, `.tag.hot`, `[data-empty=menu]` | Chips and the toggle combine; empty courses hide; the count and empty message update. |
| Dish page | `.dish-stage` (`h1.split`, `.gloss`, the dish in `.fan`, `.back-box`), `nav.siblings` (small dishes, the current one `aria-current`), `.dish-hero` (`.crumb`, `.dish-name`, `.price`; `.lead`, `dl.cells`, `.actions`), `ol.cells.list` (steps), `.cards` | Facts are three to five cells; steps four or five; siblings three to six. |
| Locations | `.map-box` (`img.wash` map, `.place` labels, `a.pin` at `--x`/`--y`), `.chips[data-filter=town]`, `h2.region`, `.house-cards`, `.house[data-town][data-open][data-close][data-closed-day]` with a `.shot` photo first, `.num`, `.status`, `.hours` | Pins link to the cards (`#h-…`). Status reads the visitor's clock. |
| Booking | `.split-grid`, `.form-card`, `form[data-form=reserve]`, `#r-house`, `#r-size`, `#r-date` (min today, max 60 days), `.slots` (radio `name=time`, `.slots-sep` between lunch and dinner), `.aside`, `[data-success=reserve]` with `[data-echo]` | Success repeats the house, guests, date and time. |
| Gifts | `#gift-list` cards, `#order`, `form[data-form=order]`, `#o-gift`, `#o-qty`, `#o-date` (min two days), `#o-house` | "Order this" links pass `?gift=` and `at=order`. |
| Story | `.page-head` with `nav.tabbar` (links to `#s-…` sections, `aria-current` on the followed one), `.begin` (`.subhead`, text, a `.shot.contain` picture), `.film` (`button.diamond[data-play]`, `.brandmark`, `.gloss`), `ol.flow` (`.node` diamonds, `--i` per step), `.quote-block` (fan and `blockquote`), `.timeline` (`.year`) | The tab bar sits right under the title. The film band is the only red band; its diamond lights the steps in turn, or opens the brand's film when there is one. |
| Article | `.page-head` with the category as `p.split.h1`, `article.post`, `.post-head` (`.date`, `h1.post-title` and `.dek`, `.post-kind`), `.article-fan`, `.prose` | The category title is split; the article title is not. The date row sits between two dark rules. |
| Contact | `form[data-form=contact]`, `#c-topic`, `.check` (consent), `.aside` | `?topic=` presets the topic. |
| FAQ | `.faq`, `.faq-nav`, `.faq-group`, `details`, `summary` with `#i-plus` | Two to five groups of two to four questions. |
| Footer | `.site-footer`, `.foot-inner`, `.foot-boxes` (two `a.foot-box` with a gold `b` label and a line icon, over one dark rule), `a.to-top`, `.foot-legal` | White and low: two quick actions, back to top, one small line with the copyright and legal links. |
| 404 | `.notfound` | A split title, two actions and a ridge band. |

## Building a new view

Copy a page head (split title and gloss, no band), a `.sec.wrap` section, and at most one `.ink-side`; the footer stays as it is. Add the view's name to `titles` in the script, a link in the nav or the menu sheet, and nothing else: the router, reveals, filters and forms pick it up from the markup.
