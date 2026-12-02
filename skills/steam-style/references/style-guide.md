# Style guide

The look in one sentence: a deep blue storefront lit from the top, where wide cover art fills every slot, a lime percentage and a struck-through price sit in a dark box beside every title, hub pages open on huge heavy capitals over dimmed art, and long tabbed lists of slim rows do the browsing.

## Tokens

All values live as CSS custom properties on `:root` (dark) and `:root[data-theme="light"]` in `assets/template.html`, and as data in `tokens.json`. Change them there, never inline.

| Token | Dark | Light | Use |
|---|---|---|---|
| `--page` / `--glow` | deep navy / brighter blue | pale blue-gray / soft blue | the page, and the radial light that falls from the top of every page |
| `--bar` | near-black blue | deep navy | the top bar and the footer; stays dark in both themes |
| `--sub` / `--sub-text` | mid blue / near white | pale blue / navy | the store bar under the top bar (categories, quick links, search) |
| `--panel` / `--raise` | blue slate / one step lighter | white / pale blue | rows, cards and boxes / their hover state and the preview panel |
| `--well` | darkest blue | light gray-blue | the price box, the gallery frame, side columns, empty image slots |
| `--hub-ink` | near-black navy | the same | the ground under the dimmed art of hub banners; banners stay dark in both themes |
| `--text` / `--strong` / `--muted` | pale blue-gray / near white / gray-blue | slate / ink / gray | body copy / titles and prices / tags, dates, counts |
| `--link` | sky blue | strong blue | every text link, the active tab underline, positive review words, the rule under in-page headings |
| `--chip` / `--chip-text` | translucent blue / light blue | pale blue / blue | tags and filter chips |
| `--btn` / `--btn-hover` | dark blue / bright blue | pale blue / blue | secondary buttons: arrows, "Add to Wishlist", "News & Updates", "See More" |
| `--blue` / `--blue-hover` | bright blue / lighter | the same | the primary button that does not spend money ("See All Specials", "Sign Me Up", "Get in Touch") and the "New" badge |
| `--cta-a` / `--cta-b` | cyan to deep blue | the same | the one large capitals button on a page (about hero) |
| `--search` | bright blue | blue | the square search button |
| `--sale` / `--sale-text` | lime / dark green | the same | the discount percentage box |
| `--buy` / `--buy-2` | bright grass-green gradient | the same | "Add to Cart", "Place Order", "Sign In", the cart button: the one action that spends or commits |
| `--pos` / `--mix` / `--neg` | blue / amber / coral | darker versions | review summary words ("Very positive", "Mixed") and the review meter |
| `--ok` / `--err` | light green / coral | green / red | a chart rising, a second stat dot, success boxes and the toast edge / form errors and a chart falling |
| `--band-a` / `--band-b` | plum / blue | lilac / pale blue | the one promotional band (newsletter) |

Color has jobs. The lime box is the discount percentage; the same green family appears only as small status marks (a chart moving up, a stat dot), never as a fill for anything else. The green gradient is only for buying and committing. Blue is everything interactive that is not buying: links, tabs, the bright blue primary button, the dark blue secondary buttons, search. The cover art carries all the other color; the interface stays blue-gray so twelve covers in a row never fight it.

## Typography

- **Red Hat Display** (variable weight), a round geometric sans from the same family as the body face, for display: hub titles (36 to 56px, weight 800, capitals, the largest type on the site), the charts title (28 to 36px, weight 600, capitals), section titles (21px, weight 600, Title Case; a featured tag's name in capitals with "Featured tag" under it at 18px muted), the top navigation (16px, weight 500, capitals, 0.02em tracking), tab labels (20px, weight 500), slide and preview titles (24 and 20px, weight 500), in-page headings on the game page (15px, weight 500, Title Case, with a blue rule fading out under them), the news hub title (28px, weight 700, capitals, 0.08em tracking) and the lettering over cover art (weight 800, capitals, sized from the cover with `cqi`).
- **Red Hat Text** (variable weight) for everything you read: body at 16px with a 1.55 line height, row titles 16px weight 500, meta lines 13px muted, prices 15px weight 500, the discount labels and the small tracked capitals of side columns and table heads (11 to 13px).
- `.display` (30 to 45px, weight 700, Title Case) is the headline size of the about page's feature rows, its "How We Sell" grid and the 404 page. `.hub-t` is only for hub banners (browse, a category, specials).
- Page titles (`.h1`) on product, cart and library pages are 24 to 28px at weight 400, plain, like a game's name above its media.
- Title Case for section titles, in-page headings, tab labels and buttons ("Add to Cart", "See All Specials"); sentence case for body copy, meta lines and form labels. Capitals for the top navigation, hub and chart titles, featured tag names, discount labels, tile labels, side-column labels and cover lettering.

## Spacing, layout and radius

- One centered column of 1200px with a 16px gutter on each side; hub banners and the top bars run full width. Blocks on the home page are 28px apart; rows in a list 4 to 5px apart; cards 10 to 16px apart.
- Corners are nearly square: 3px for controls and labels, 2px for chips and small buttons, 4px for cards and panels, 2px for cover art, 10px only for the category tiles and the about page's promise cards.
- The featured carousel is a wide cover (about 1.75 parts) beside an info panel (1 part); the arrows sit outside the column on wide screens. The discounts mosaic is three columns: two tall cards and a column of two wide cards. Featured tags sit two to a row, each a 2 by 2 grid in a tinted box.
- The game page is a 16:9 media stage with a thumbnail strip beside a 340px column, over a blurred, dimmed copy of the game's art; below it the main column and a 320px side column.
- Lists are dense: a row is a 184px cover, the title and a meta line, and the price block on the right, about 70 to 86px tall. Browse rows add a date column and a review column. Charts rows are 64px: rank, cover, title, price, change, weeks.
- The specials page: hub banner, three tall featured deals, tabs (Highlights, By Genre, Under $10), then shelves of up to four cards per list or tag. A category hub (browse with one tag): hub banner, popular titles (one big card and up to four small), list tabs, then the filters on the left of big cards (cover, blurb, tags, two screenshots, a footer bar with platforms and price). Plain browse and search keep slim rows with the filters on the right.
- Side columns (charts, news hub) are 220 to 240px of darker well; the charts column runs flush with the left edge of the window and the chart title sits over the dimmed art of the top seller with small tracked capitals labels and full-width items; the current item gets a lighter fill and a blue edge.
- Below 900px the side columns stack, the hover preview disappears, and rails show about two and a half cards. Below 760px the mosaic becomes two columns. Below 560px rows put the price under the title and charts drop the cover and weeks columns.

## Surfaces and depth

- The page is one gradient: a radial blue light at the top that fades into the navy (or pale blue) page. Never `background-attachment: fixed`.
- Panels are flat blue slate on the page; hover lifts them one step lighter instead of adding a shadow.
- Dimmed art goes behind large titles only: the hub banner (cover art at about half opacity, blurred, under a dark vignette) and the top of the game page (the game's art at about 30 percent, blurred, fading out by 640px). Never behind body text.
- Shadows only for things that float or must read as one object: the featured carousel, price blocks laid over art, the price-and-button group on the game page, the about page's stacked covers, dropdowns, the toast.
- Cover art brightens by 12 percent under the pointer; nothing else moves on hover except category tiles (3px up).

## Signature elements

Keep the first four on every page that sells; the home page uses most of the rest.

1. **The price block.** A lime box with the percentage ("-40%") welded to a dark box with the old price small and struck through beside the new price. In browse rows, cart lines and the buy panel the old price sits over the new one. Without a discount only the dark box shows. "Free" and "Coming soon" use the dark box alone. It is the same block in every slot.
2. **Cover art in every slot.** One wide drawing (460 by 215) per title, cropped for the wide capsule, the tall discount and library capsules and four "screenshots". With real images, the cover already carries the title lettering; without them the template letters the title over the art in Red Hat Display capitals.
3. **The dark bar and the store bar.** Logo and capitals navigation (the current page in blue with an underline) on the near-black bar with the green cart button at the right; under it a blue strip with a categories dropdown, quick links and a long search field ending in a square blue button. On phones the menu button moves to the far left, the search field moves up into the dark bar, and the store bar keeps the categories and two quick links.
4. **Green buy button attached to the price.** On the game page the price block and "Add to Cart" form one group that hangs over the bottom edge of the "Buy …" panel.
5. **Hub banners.** Browse, a category and specials open on a full-width banner: the name in 36 to 56px weight 800 capitals with a one-line subtitle, centered over dimmed, blurred cover art.
6. **The featured carousel.** Wide cover on the left, the title, four screenshots, why it is featured with the review summary, two tags and the price block on the right; bare chevrons outside the column; short bar-shaped dots under it.
7. **The discounts mosaic.** "Discounts & Events": two tall cards and two wide cards, each with a dark capitals label in a thin colored frame ("Midweek deal", "First-time discount") at the top left and the price block laid over the bottom right of the art.
8. **The tabbed list with a preview.** Four tabs (new, top sellers, specials, a price cap) over slim rows; hovering or focusing a row shows its title, review summary, tags and three screenshots in the panel beside the list.
9. **Ranked charts.** A big capitals title, a light subtitle, and a table of 64px rows: a heavy rank number, the cover, the title, the price block, the change (a green or coral triangle with the places moved, or a blue "New" badge) and weeks on the chart, beside a side column of other charts.

## Components

- **Row:** cover, title (ellipsis), platform badges (`WIN`, `MAC`, `LINUX`, or formats like `MP3`) and tags, price block. Variants: browse (`brow`, adds date and review), compact (side columns).
- **Discount card:** a tall (crop of the cover) or wide cover, a label, the price block over the art. **Featured tag card:** cover with the price block hanging under its bottom right. **Mini card:** cover, title, price block.
- **Category tile:** a 16:9 two-color gradient with a soft light in the top left and a white label chip in spaced capitals.
- **Buttons, in order of weight:** green gradient (buy or commit), bright blue (`.btn-blue`, the main action that spends nothing), dark blue (`.btn`, secondary), outlined (`.btn-line`, 1px light frame, small: "Browse All (1)", "View All"), and the large capitals gradient (`.btn-cta`, once per page at most). `.btn-sm` and `.btn-xs` set 32px and 26px heights.
- **Game page:** breadcrumb, title with a secondary button on the right, the media stage with thumbnails (overlays suggest a game's interface), the side column (cover, blurb, review summary, release date, developer, publisher, tags), the wishlist bar, the "Buy …" panel with platform badges and the hanging price group, "Content for This Game" (add-ons, with an outlined "Browse All" button), "About This Game" that folds at 300px behind "Read More", system requirements as a definition list, player reviews (summary meter, cards with a thumb verdict bar, hours played and "Helpful"), features with icons, more like this.
- **Browse:** hub banner, result bar (count, sort, filters button on small screens), rows, and a filter column of framed blocks, each with a lighter title bar: search, price slider, "Specials only", "Hide coming soon", tag checkboxes with counts.
- **Specials:** hub banner, "Top Picks" (three tall cards with labels and the price over the art), tabs, shelves (capitals title, "See All", up to four cards in a tinted box), and a link to the full filtered list in browse.
- **Category hub:** "Popular Titles" grid, list tabs as links (All, New & Trending, Top Rated, Specials), and big cards: wide cover, title, a three-line blurb, tags, release date and review, two screenshots, and a footer bar with platform badges and the price block.
- **Charts:** side column (live charts, store links), title and subtitle over dimmed art, the ranked table. Rows are static markup; the script adds the cover and price block.
- **News hub:** a side column with the hub title, the kind filters as full-width buttons with a one-line description, and links elsewhere; the main column groups posts under a thin tracked capitals date heading with a rule, each post a card with the cover crop on the left.
- **About:** a hero (mark and wordmark, a one-line promise, two real numbers with dot labels, the capitals gradient button, the platforms) beside stacked covers; two feature rows that alternate art and text under 45px headlines; a grid of six promise cards with 10px corners and a round icon badge sitting on each card's top edge; the studios.
- **Footer:** the mark and wordmark, the legal line, a row of generic icon links (news feed, email, help; never social network or platform logos) and three columns of links under small capitals headings.
- **Cart:** lines with cover, platforms, price block and "Remove"; an order summary with the estimated total, the email for the receipt, the terms checkbox and a full-width green button.
- **Library:** tabs for owned games and wishlist, tall capsules in a grid, a key button for owned games, price block and "Add to Cart" for wishlisted ones.
- **Forms:** 14px labels above 42px fields with a 3px radius; errors float in a reserved 22px line under the field, so nothing moves; a green submit button when it commits (sign in, order), a blue one otherwise (newsletter); a success box with a green left edge.
- **Toast:** slides in at the top right after adding to the cart, with "View Cart"; leaves after five seconds.

## Do and don't

- Do let the covers carry the color. Don't tint panels or decorate between sections; dimmed art belongs only behind hub titles and the top of the game page.
- Do keep the lime box for the percentage and green for buying. Don't fill anything else with either, and don't show a discount without the old price.
- Do show real review summaries with their counts and real chart positions. Don't invent review words, ratings, "Top seller" labels, chart moves or player counts; leave them out until there is data.
- Do keep rows slim and lists long. Don't add excerpts to rows.
- Do use the outlined button only for small "Browse All" and "View All" links next to a heading.
- Don't round corners past 4px (category tiles and promise cards excepted), use emoji or icon fonts, or copy another store's logo, typeface, wording or artwork.

## Voice

Short, concrete and a little warm, like a shop run by people who play the games. Titles and prices first, then facts: release date, platforms, how long it is, what you do in it. Buttons are verbs in Title Case ("Add to Cart", "Add to Wishlist", "Place Order"). Descriptions say what you do in the game in one or two sentences, no "epic", "ultimate" or exclamation marks. Sale copy states the rule ("Specials run Thursday to Thursday") instead of shouting.
