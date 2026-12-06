# Pages and sections

Every view in `assets/template.html` is a `<div data-view="name">`, reached by `#/name` links (`#/shop?cat=pantry` presets a filter, `#/contact?topic=join` presets the topic). In a framework project each view becomes a real route.

## Recipes by kind of site

Pick the closest recipe. Keep red as the main color and the band order; drop bands the brief cannot fill.

| Site | Views | Home bands, in order |
|---|---|---|
| Producer or fair-trade brand with a shop (the template) | home, shop, product, cart, promise, farms, journal, post, faq, contact, account, legal, 404 | red hero, white product rail, green split, blue card row, red speech bubbles, gray journal cards, red footer |
| Small shop for any product (bakery, maker, refill store) | home, shop, product, cart, promise (as "how we make it"), faq, contact, legal, 404 | red hero, white product rail, split (what is in it, or where the money goes), card row (makers or workshop), footer |
| Social enterprise or cause with a few products | home, promise, farms (as "who we work with" or "our team"), journal (as news), post, shop, contact, legal, 404 | red hero with the mission, arrow numbers (impact, real figures only), split (where donations go), card row (programs), journal cards, footer with a sign-up |
| Cafe, bakery or market stall without delivery | home, shop (as the menu: no add buttons, no basket), promise, faq, contact (address and hours), legal, 404 | hero, menu rail, card row (what's on this week), contact band, footer |
| Campaign or petition | home, promise (the demands), journal (updates), post, contact (as "sign"), legal, 404 | hero with the ask, split (the numbers behind the problem), card row of demands with `.num`, journal, footer |

## Band order rules

- Red is the house color. The home hero, the promise page, the FAQ and the footer are red, and a content page may stay red from head to footer (the second red band drops its top padding so it reads as one sheet).
- Break the red with one idea per band: white for products and numbers, green, blue or orange for a single message, gray for the journal. Never put two of those non-red colors next to each other.
- One shout per band, at the top. Page heads (`.band.tight`) hold the view's H1 as a shout and a centered lead; the band under the head uses the same color, so the head and its content read as one block.
- The header takes the color of the view's first band, so pick the first band on purpose: red for story pages, white for the shop and the basket, the product's color for a product page, gray for the journal, blue for contact.

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Header | `.site-header#top-of-page`, `.bar`, `#menu-open`, `.brand`, `.nav`, `.tools`, `#theme-toggle`, `#search-open`, `.tool-account`, `[data-count]`, `form.search#search` | No color of its own: the router copies the first band's `on-*` class onto it. Menu button first (under 1100px), brand mark and name, six lowercase links at most, then theme, search, account (moves into the menu under 480px) and basket. Search opens a strip under the bar and goes to `#/shop?q=`. |
| Menu sheet | `<dialog class="menu" id="menu">`, `#menu-close` | Full-screen red, giant display links. Closes on a link, the close button and Escape. |
| Band | `.band` plus `.on-red`, `.on-green`, `.on-blue`, `.on-orange`, `.on-grey`; `.tight` for page heads | Full width; content in `.wrap`. |
| Shout headline | `h1`/`h2.shout[data-fit]`, `.band-title`, `.start` (left aligned, used on gray journal bands) | Plain text, or one `<span>` per line. Two to five words. The script adds the letters, the screen-reader text and the size. |
| Hero | `.band.on-red.hero`, `.hero-grid` (`.flip` puts the photo right), `.hero-media` (photo plus an optional `.doodle`), `.snap`, `.hero-copy`, `.lead`, `.actions`, `.bit` | Framed photo with a caption link, stacked shout, one lead sentence, a yellow and a blue button, up to four scattered `.bit` decorations positioned with `--x`, `--y`, `--r`. |
| Framed photo | `figure.snap` (`--tilt`), `img`, `figcaption` | 4:3 photo in a white frame; the caption is short and may link. |
| Product grid | `.tiles#shop-grid`, `article.tile[data-product][data-price][data-cat]`, `--tile`, `.tile-media`, `.tile-name`, `.tile-meta`, `.tile-price`, `.add[data-add]`; `data-home` marks the tiles copied to the home rail | **The catalogue.** The basket, the home rail and "goes well with" read names, sizes, prices, colors and art from these tiles, so a product is written once. An `aside.promo[data-cat]` with a heading, a sentence, a button and an `.art` square can sit between tiles and takes two cells. |
| Filters and sort | `.chips[data-filter-for="<list id>"]`, `.chip[data-filter]`, items with `data-cat`, `[data-empty]`, `select[data-sort-for]`, `[data-search-note]` | Chips with `aria-pressed`; `?cat=` in a link preselects one; on the shop `?q=` keeps only products whose name or size contains the words and shows them in the search note; the empty message shows when nothing matches. |
| Hand note | `p.doodle` with a `span` and `svg > use #d-curl`; `--fx: -1` mirrors the arrow, `--turn` rotates it | One lowercase line under 40 characters, pointing at a photo or product (under the hero photo, in a shop promo). One per screen at most. |
| Rail | `.rail-head`, `.btn.sq[data-rail-step][aria-controls]`, `.rail[data-clone-tiles="home"]` or `="related"` | Six tiles, four visible on desktop. |
| Split | `ol.split`, `li` with `--w` (percent) and `--c` (bar color), `strong`, `span`, `.fill` | Three to five rows; amounts must add up and must be real. Beside it one `.paper` card explains it. |
| Card row | `.cards` / `.cards.four`, `.paper`, `.cut-img`, `.num`, `.year`, `.on-sun-card` (a yellow card) | Three or four cards; same structure in each. The heading is stamped in red. |
| Speech bubbles | `.bubbles`, `article.paper.bubble`, `h3.bubble-q`, `p` | Two to six; a question in quotes and a plain answer. Customer quotes only when the user supplies them. |
| Arrow numbers | `ol.arrows`, `li` with `strong` and `span` | Four blue chevrons on a white band; real figures only. |
| Timeline | `ol.timeline`, `li.paper`, `.year` | Three to nine cards set out of step in three columns; the year in blue. |
| Journal list | `.posts.four#post-list` on a gray band, `article.post-card[data-cat]`, `.post-media` (square photo, unframed, or art on `--tile`), `.post-meta`, `.tag`, `time`, `.post-title`; `[data-clone-posts="4"]` copies the first cards to the home page, `data-skip` skips the current article | Eight or twelve cards; the head is a left-aligned blue shout with filter chips under it. |
| Product page | `.band.on-<product color>`, `.product-grid`, `.product-art .art`, `.buy-panel`, `.panel`, `.crumbs`, `.title`, `.price [data-price-now]`, `form[data-buy]` with radio `.chip`s (`data-price`), `.stepper [data-qty]`, `.ticks`, `.facts.rows details` | One product per page. The art sits large and unframed on the band color; everything to buy sits in the white panel; facts are separate white bars. The options change the price. |
| Basket | `[data-basket-full]`, `ul.lines[data-lines]`, `fieldset` of delivery days, `aside.paper` with `dl.sums`, `[data-free-note]`, `form[data-form="checkout"]`, `[data-basket-empty]`, `[data-success="checkout"]` | Lines are drawn by the script from the catalogue. |
| Route | `ol.route`, `li` with `svg.stop-art` (fills `.f-r`, `.f-b`, `.f-y`, `.f-k`, `.f-p`), `p > strong`, `svg.hop` after each stop but the last | Three to five stops on a white band under a shout: a time or step name in the display face and one plain line. Draw your own stops. |
| Farms (people, makers, partners) | `.farms#farm-list`, `article.paper.farm[data-cat]`, `.art` | A small colored art square, a name and one line of facts. For people, use initials on the color square, never invented faces. |
| Article | `.post-head`, `.byline`, `.title`, `.snap`, `.prose`, `.paper.on-sun-card.pull` | Lead, short sections with H2s, one pull quote, two buttons at the end. |
| FAQ | red `.band.tight` head, then `.band.on-red` with `.faq-list.rows`, centered lowercase `h2` group titles in `--red-deep`, `details` bars about 1100px wide, `summary` with a small chevron | Two to four groups of two to four questions. |
| Contact | blue bands; `.cart-grid`, `.paper.letter` with `.clip`, `form.form.two[data-form="contact"]`, `.salute`, topic radios as `.chip`s (`?topic=` preselects one), `[data-success="contact"]`; `.help` with `ul.info.paper`, two `.facts.rows` questions and a link to the FAQ | A note: a greeting line to the team, what it's about, the message, then name and email as the sign-off. |
| Account | `.band.tight.on-red` head, `.sign-in`, `.paper`, `form.form[data-form="signin"]`, `[data-success="signin"]` | One email field and a wide yellow button that sends a sign-in link, and a line for new customers. A real sign-in needs a service behind it. |
| Legal | `.prose` with `#privacy` and `#terms` | Plain words; the user must supply the real text. |
| Footer | `.site-footer.band.on-red`, `.foot-grid`, `form.big-mail[data-form="newsletter"]`, `.foot-wrap`, `.foot-links`, `.paper.tip`, `.foot-base` | Shout, one sentence in ink, a big white email field with a yellow button, four link columns, a small paper card (a tip or a fact), small print and back to top. |
| Toast | `[data-toast]` | Appears when something is added to the basket. |

## Forms

Every form has `data-form="<kind>"` and `novalidate`, a matching `[data-success="<kind>"]` block, and each required field points at its error with `aria-describedby`. The script validates on blur and on the submit button's click, shows "sending…", then the success block. Nothing is sent: connect a real endpoint when the site goes live.
