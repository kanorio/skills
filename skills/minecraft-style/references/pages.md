# Pages and sections

Every view in `assets/template.html` is a `<div data-view="name">` inside `<main>`, reached by `#/name` links with optional parameters (`#/game?g=undertow`, `#/item?id=lighthouse-kit`, `#/market?k=Island`, `#/news?k=Event`, `#/search?q=lantern`, and `?section=<id>` to scroll to a section). The header, the slide-in menu and the footer sit outside the views and stay on every page. In a framework project each view becomes a real route and each repeated card a component.

## Recipes by kind of site

Pick the closest recipe, keep the section order and drop what the brief cannot fill.

| Site | Views | Home sections, in order |
|---|---|---|
| Game with add-ons (the template) | home, game, buy, market, item, news, article, download, moorings, makers, updates, guide, search, 404 | carousel hero, game cards, promo, free item band, market strip, trailers, newest news, a launcher strip |
| Single indie game | home, game, buy, news, article, download, updates, guide, search, 404 | carousel hero (key art, trailer, update), the game's features from the game view, trailers, news, newsletter from the updates view |
| Game server or private world host | home, game (as the world and its modes), buy (as ranks or passes), market (as the cosmetic shop), news, article, download (server address and launchers), moorings (as hosting plans), guide (rules and how to join), search, 404 | hero with the server address button, modes, ranks, news, plans |
| Mod, map or asset marketplace | home, market, item, makers (the creator portal), news, article, guide (install help), search, 404 | hero of featured items, market strip, shelves by kind, free item band, maker spotlight, news |
| Gaming community, club or esports team | home, news, article, makers (as members and the join form), updates (as season history), guide (rules and FAQ), moorings (as membership tiers), search, 404 | hero of the next event, news, membership band, season timeline, join form |
| Studio site | home, game (one view per game), news, article, makers (as careers or partners), updates (as the studio's history), search, 404 | hero of the latest launch, game cards, news, history band |

Header, footer, home and 404 always ship. A game, an item and an article are each one view filled from data in the template; in a project, one page per item with the same anatomy.

## Section anatomy

- **Carousel hero (`.hero`):** slides (`.slide`, one `.is-on`) with a full-bleed `.art` picture and the notched `.cap` panel (an `.h3` pixel title, one sentence, one coloured button); thumbnails in `.hero-thumbs` (buttons with `aria-selected`) and the pause button `[data-motion]`. The first slide is static HTML; without JavaScript only it shows.
- **Card grid (`.sec` + `.sec-head` + `.grid`):** a pixel `.h1` headline and an optional `.more` link on the right, then four `.gcard` or `.ncard` tiles.
- **Promo (`.promo`) and free band (`.freebie`):** a wide picture beside a pixel headline and one button; the free band sits on a coloured background with one market card and a big "Free" headline.
- **Market strip (`.market-strip`):** a strip on the page colour, closed by a thick gold rule, with a gold pixel headline, one sentence and a gold button, then a shelf of market cards.
- **Trailers (`.trailers`):** a list of trailer buttons (`.t-list`) beside a framed stage (`.t-frame`) with a play button and a progress bar; the copy column changes with the chosen trailer.
- **Band (`.band.band-paper|green|brown|blue|mauve|night|black`):** full width, optional `svg.steps` at the top left and `svg.steps.r` at the top right in the colour of the section above, then a normal `.wrap` inside.
- **Game view:** `.game-hero` (full-bleed picture with a centred display headline and the buy button), platform tabs (`.tabs`, `role="tablist"`) over the device list (`.devices`), a paper band of four "how it works" items (`.how` with 64px block icons shown at 160px, two columns on phones), a gallery (`.gallery`, a main picture and thumbnail buttons with a caption), modes (`.modes`), and a green call-to-action band (`.cta-band`).
- **Buy view:** the sticky buy bar (`.prodbar`), the box picture (`.box`) beside the edition radio cards (`.editions` > `.ed`) and the buy buttons (`.buy-actions`), other devices, screenshots and details panels (`.panel`), and the FAQ.
- **Market view:** breadcrumbs (`.crumbs`) and the wallet chip (`.wallet`), the feature block (`.feature`: a large card and three side links), the gold search band (`.searchband`) with category chips (`[data-cats]` > `.cat`), the toolbar with sort and a result count, then either shelves (`.shelves`) or a filtered grid (`.mgrid`) with an empty state (`.empty`).
- **Item view:** breadcrumbs, the media column (`.i-media` with thumbnails `.i-thumbs`), the buy card (`.i-card`: kind, title, maker, rating, price, the get button `[data-get]`), details with a clamp and "Show more" (`.clamp`, `.link-btn`), tags, and two shelves (same maker, similar items).
- **News view:** a mosaic of the five newest (`.mosaic`, one `.big`), then "All stories" with a filter toggle, topic checkboxes (`[data-news-filters]`), a sort select, a grid (`.ngrid`) and a pager (`.pager`).
- **Article view:** `.a-hero` (full-bleed picture with a pixel title), `.a-title` (tag, title, dek), `.a-body` with a byline, prose with figures and captions, share links, then "More stories".
- **Download view:** `.dl-top` (two boxes: start the trial, or get the launcher with a button that names the detected system), launcher features in two columns (`.feat-icons`), games to buy, and the build list (`.plat-list`).
- **Subscription view (moorings):** `.m-hero` (picture with a caption panel), a night band with four features (`.m-feats`), the monthly and yearly switch (`.billing`), three sizes of plan (`.plans` > `.plan`, one `.hot`, chips for crew size and islands), tutorial tabs (`.tut`), FAQ and the group strip (`.still`).
- **Creator view (makers):** `.mk-hero`, an intro on paper, "Things makers sell" on mauve (`.make-cards`), news, FAQ in columns (`.faq-cols`), quotes on mauve (`.quotes`), and the partner form (`data-form="signup"`) with its success panel.
- **Updates view:** a green hero (`.up-hero`), the latest update (`.latest`), the timeline with year buttons (`.years`) filled by `renderYear`, the newsletter box (`.news-box`, `data-form="newsletter"`) and the FAQ.
- **Guide view:** a headline with one sentence, a paper band with three topics, a black band ("Two keepers, one island"), then green, paper, brown and blue bands that each hold a row of videos or articles, and the FAQ on paper.
- **Search view:** a search field, type tabs with counts (`[data-s-tabs]`: everything, games, market, news, guides) and a result grid.
- **404:** a 64px pixel icon, a pixel headline, one sentence and two buttons (home and search).

## Data

The script holds the repeated content: `GAMES` (one object per game: id, title, kind, mode, picture, button colour, price, hero headline, trailer copy), `MARKET` (id, title, kind, maker, rating, review count, price in the small currency, picture, focus, date), `ITEM_TEXT` (long descriptions by id), `NEWS` (title, tag, date, dek, picture, focus), `UPDATES` (name, year, month, picture, text, three highlights), `VIDEOS` (rows for the guide), `ARTICLES`, `TUT` (tutorial tabs) and `IMG` (every picture path written out once). `TITLES` holds the tab title of each view. Cards in the HTML for the first screen are static; everything else is rendered from these arrays.

## Forms

The partner form and the newsletter form use `wire(name)`: required fields (`data-req`) are checked on blur and on submit, errors appear under the field in `.err` without moving anything, the button shows "Sending…" for a moment, then the form hides and the success panel (`[data-ok="name"]`) takes focus. Nothing is sent. Add a form by copying one, giving it a new `data-form` name and calling `wire()` with it.
