# Pages and sections

Every view in `assets/template.html` is a `<div data-view="name">`, reached by `#/name` links. In a framework project each view becomes a real route.

## Recipes by kind of site

Pick the closest recipe. Keep the order; drop rows the brief cannot fill.

| Site | Views | Home canvas, in order |
|---|---|---|
| Food or drink brand with a shop (the template) | home, shop, product, cart, kitchen, post, story, article, faq, contact, privacy, terms, 404 | hero tile (newest product), mission statement, tiles for stories, a type tile, recipes, products, planet notes, the letter tile, dot fillers, Show more |
| Shop for any physical product | home, shop, product, cart, story, faq, contact, privacy, terms, 404 | hero tile (new product), mission statement, product tiles, one type tile, one story, the letter tile |
| Magazine, blog or newsletter | home, kitchen (as the journal), post, article, story, contact, privacy, 404 | hero tile (lead story), mission statement, article tiles by category, the letter tile |
| Restaurant, cafe or bakery | home, shop (as the menu, no basket), story, faq, contact, privacy, 404 | hero tile (dish of the season), mission statement, dish and news tiles, opening hours as a type tile |
| Campaign, report or cause | home, article (the plan or report), kitchen (as news), story, faq, contact, privacy, 404 | hero tile with the date, mission statement, program tiles, type tiles with slogans |

Category tags map one category to one color across the whole site. In the template: products gray, recipes pink, stories orange, planet lilac, other blue.

## Global parts

| Part | Classes and IDs | Rules |
|---|---|---|
| Window bar | `.site-header`, `.rail`, `.cell`, `.home-cell`, `.crumbs` with `[data-crumbs]`, `.rail-fill`, `#theme-toggle`, `[data-count]`, `#nav-toggle`, `#menu-open` | Floats over open pages with a 2px hard shadow; sits inside the frame on the home view (`.is-canvas` on `<html>`). The breadcrumb is rendered from the `crumbs` map in the script. |
| Menu row | `.nav`, `#main-nav`, links with `style="--tint:var(--tag-…)"` | Five links, evenly spaced. The current section (`aria-current="page"`, from the `sections` map) sits on a tinted block. `#nav-toggle` hides and shows it. Hidden under 860px. |
| Menu sheet | `<dialog class="sheet" id="menu">`, `.sheet-links`, `.group`, `.sub`, `.sheet-foot` | Full window, small uppercase rows, sub-links (with `?cat=`) indented, icon cells at the bottom. Closes on a link, the close cell and Escape. |
| Footer | `.site-footer`, `.foot-grid`, `.foot-top`, `.up`, `.half`, `.quarter`, `.foot-social`, `.foot-small` | Ruled link cells: back to top plus two links, two halves, four quarters; then icon cells and one line of small print. No wordmark. |
| Textures | `.grid-paper`, `.paper`, `.ink`, `.pink`, `.grain` | Grid paper only on the home canvas and team zones; paper grain on FAQ, contact and long reads; ink for the about head; pink for promo bands; `.grain` darkens a deep panel. |

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Hero tile | `.hero`, `.hero-media.grain`, `.hero-title.display`, `.hero-stamp`, `.hero-link`, `.cap` | Fills the first screen inside the frame. Deep panel, a big drawing (or the user's photo), white display headline bottom left, a small brand stamp, a caption strip linking to the newest thing with its tag. |
| Bento | `.canvas` (container), `.bento`, `.w2`, `.h2r`, `.h3r`, `.m-full` | Four square columns (two on phones). `.w2` spans two columns, `.h2r` two rows. `grid-auto-flow: dense` fills holes; check that the last row is full, and put `.dots` fillers where it is not. |
| Tile | `.tile`, `.tile-media.panel-*`, `.cap`, `.tile-title`, `.tile-link`, `.tag` | 1px frame, 2px hard shadow, one picture, a caption strip with one link (stretched over the tile) and one tag. On phones the tag shrinks to a color square. |
| Type tile | `.tile-type` with `<span>` lines | Black panel, two or three words in white label boxes. |
| Mission statement | `.statement` | Two to three uppercase sentences and one outlined button, no frame. One per canvas. |
| Letter tile | `.tile` with `.tile-media.letter.panel-*`, `[data-form="newsletter"]`, `[data-success="newsletter"]` | Display title, one sentence, email field, black button, a small drawing. |
| Dot filler | `.dots` | Decorative, `aria-hidden`. |
| Show more | `[data-more]` on items, `[data-more-button="<scope id>"]` | Items stay hidden until the button is pressed; without JavaScript all items show and the button stays hidden. Home uses the black pill, the journal a black square button. |
| Tabs | `.tabs[data-filter-for="<list id>"]`, `.tab[data-filter]` with `aria-pressed`, items with `[data-cat]`, `[data-empty]` | Centered under the bar. `?cat=` in a link presses a tab. Items without `data-cat` (promo cards) always show. |
| Shop grid | `.shop-grid`, `.cutout`, `.cutout-art`, `.price`, `.add[data-add]`, `.shout`, `.notice`, `.promo` | Four columns, three on tablets, two on phones. Cut-outs have no frame. One hand-lettered shout cell first (`#w-sour` in the sprite: single-stroke marker capitals; redraw the words for the user's brand), then products, with at most one notice card and one promo tile mixed in. |
| Pink band | `.band.pink`, `.band-art` | A black ink drawing, a display question, two sentences, one outlined button. Shop and product pages. |
| Product | `.pdp`, `.pdp-info`, `.h1.mixed`, `form.buy[data-buy]`, `.sizes`, `.size`, `.versions`, `.version`, `.stepper`, `[data-price-now]`, `.pdp-art`, `.sticker` | Info left, drawing right with a black sticker. Pack options are radio squares; versions are links to sibling products. |
| Product copy | `.pdp-copy`, `.note-box`, `.narrow`, `.rows`, `.related` | Mixed-case subheads with text, a dashed note box with a small drawing, a 760px accordion, four related cut-outs. |
| Basket | `.basket`, `[data-lines]`, `.line`, `[data-basket-empty]`, `.upsell`, `.summary`, `.sums`, `[data-form="checkout"]` | Lines rendered from the basket state, three cut-outs to add, a summary box with a hard shadow and the delivery form. |
| Journal | `.journal`, `.lead-story`, `.story-grid`, `.story`, `.story.big`, `.story-art`, `.meta` | A lead story, then a four-column grid with one big story. Every story: picture, display title, two lines, "Category · date". |
| Recipe | `.recipe-head`, `.recipe-intro`, `.mono-title`, `.facts`, `.recipe-photo`, `.recipe-body`, `.share [data-share]`, `.amounts`, `.todo`, `.highlight`, `.mark-ink`, `.more-from`, `.mini-grid`, `.mini` | Split head, ingredients with amounts and checkboxes, numbered steps with circled numbers and optional subheads, one highlighted tip, six "More from" thumbnails and an outlined "View all" button. |
| About | `[data-view="story"].ink`, `.about-head`, `.tossed.a/.b/.c`, `.about-copy`, `.drop`, `.connector`, `.about-ink`, `.collage`, `.shot.a`–`.f` (`.wide`), `.timeline`, `.big-links` | One black grain page: a centered white display line with three tossed white-line drawings; two drop-cap paragraphs with the numbers written into them; connector lines leading to one big white ink drawing; a scattered collage of pictures and team portraits with small captions; a four-step timeline in ruled columns; two giant links. |
| Long read | `[data-view="article"].paper`, `.article-head`, `.serif`, `.stamp`, `.goal-block`, `.goals` (`--start` to continue numbering), `.hollow`, `.interrupt`, `.bubble` | Serif title stacked one word per line with a pink ring stamp, serif section heads, numbered promises with big serif numerals (one hollow pink), a black sticker, one closing serif sentence with an outlined pink word, and one outlined button. |
| FAQ | `[data-view="faq"].paper`, `.faq-head`, `.jumps`, `.hand`, `.faq-group` (`.flip` swaps sides), `.faq-reads`, `.faq-read` (`.small`), `.rows`, `.still` | A display line that ends in an ellipsis, three black jump blocks to the groups, a pointing hand, then groups of "...Topic" heads with related reads beside the questions, ending with a display question and a black button. |
| Contact | `[data-view="contact"].paper`, `.contact`, `.topics#c-topics`, `.topic`, `.hand.yellow`, `[data-form="contact"]`, `.address` | Display title, a short friendly paragraph, four black topic blocks (radio buttons, `?topic=` preselects one), the form, then the address lines. |
| Legal | `[data-view="privacy"]`, `[data-view="terms"]`, `.page-head`, `.prose` | Display title and lead, short sections in a 68-character column. |
| 404 | `[data-view="404"]`, `.notfound`, `.nf-art`, `.nf-copy`, `.big` | A drawing on the studio backdrop, a giant 404, one H1, one sentence, two big links. |

## Routing and state

- Links that start with `#/` change the view; `?key=value` after the view name is passed to it (`#/shop?cat=pickles`, `#/contact?topic=wholesale`).
- `#top` scrolls to the top; other `#id` links scroll to that element, switching to its view first if needed (`#letter`, `#faq-orders`).
- The `titles`, `crumbs` and `sections` maps in the script set the document title, the breadcrumb and the current menu-row link per view; update all three when you add or rename views.
- The home view adds `is-canvas` to `<html>`, which turns on the grid paper and the window frame. Without JavaScript every view shows, unframed.
- The basket lives in the `basket` array and the `products` catalogue in the script, saved through the sandbox-safe `store`. In a real shop, replace both with the commerce backend.
- In a framework project, replace the router with real routes and keep the same URLs where possible.
