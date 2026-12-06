# Style guide

The look in one sentence: a white trading floor under a red promotion bar, where centered text tabs sit over one wide search box with an orange gradient rim, and below it a light gray band holds white cards: a category list, three highlight tiles, and a dense six-across grid of product cards with tags, a price range, the minimum order, the maker and a blue "Verified" tick.

It is built for buying in quantity. Every product says how many you must order and how the unit price falls as the quantity rises; every page offers a way to ask for a quote.

## Tokens

All colours live as CSS custom properties on `:root` in `assets/template.html`, each written once as `light-dark(<light>, <dark>)`. The page follows the system setting; the toggle sets `data-theme` on `<html>`, which sets `color-scheme` and flips every token. `references/tokens.json` holds the same values as data. Change them there and in the template, never inline.

| Token | Light | Dark | Use |
|---|---|---|---|
| `--page` / `--surface` | white / white | near black brown / one step up | the page, the header / cards and workshop rows on the gray band, form cards, menus, the order box |
| `--tile` / `--tile-2` | light neutral gray / one step darker | darker than the page / lighter | the bands behind the white cards and workshop rows, picture tiles, attribute panels / hover |
| `--text` / `--muted` | near-black ink / mid gray | near white / light gray | names, prices, outlined button borders / counts, notes, maker names |
| `--border` / `--border-strong` | hairline / mid gray | dark hairline / mid | dividers, chips, workshop rows / fields |
| `--accent` | orange | the same | flat solid actions: "Create account", "Request a quote", form submits |
| `--accent-2` | red-orange | the same | the order step: "Send inquiry", "Order this sample", "Previous page" |
| `--accent-bright` | bright orange | the same | the search rims, the active tab underline |
| `--accent-ink` | deep orange | light orange | orange text: the wordmark, the active tab, links that lead somewhere new |
| `--accent-soft`, `--wash`, `--wash-2` | pale peach, peach, blush | dark rust and embers | the hero glow, the new-season panel, the freight and shipping bands |
| `--promo` → `--promo-2` | deep red to red | the same | the promotion bar above the header |
| `--trust` / `--trust-soft` | blue / pale blue | light blue / dark blue | the "Verified" tick and the tint of the supplier card on the product page |
| `--rfq` → `--rfq-2` | indigo to violet | darker | the request-for-quotation band and page header |
| `--deal` | red | lighter red | the "Bulk deal" tag |
| `--custom-bg` / `--custom-ink` | pale violet / violet | dark violet / light violet | the "Custom logo" tag |
| `--ok`, `--error` | green, red | lighter | "Ready to ship", the order protections, success states / field errors |

Orange leads every action, but it is not alone: blue means verified, indigo means quotes, red means a deal or a promotion, violet means customization, green means ready or protected. Each secondary colour has exactly one job; never use them as decoration.

## Typography

- **Lexend** (variable weight) for everything: wide, open letterforms that stay readable in dense cards and make prices easy to scan. Letter-spacing stays normal everywhere.
- Headings are small and bold. `.tab` (the home search tabs) 20 to 24px weight 700; `.h1` page titles 20 to 24px weight 700; `.h2` section titles 20px weight 700; `.h3` 16px weight 700. The product title is the same size as a page title.
- The home page has no visible slogan: its `h1` is visually hidden and the tabs are the biggest type above the fold.
- The about page is the one place for large type: a 34 to 56px, weight 800 headline on the photo, 28 to 44px section titles and 36 to 52px weight 800 figures.
- Body 15px with a 1.55 line height; small print 13px; card titles 14px clamped to two lines; footer headings 16px weight 700.
- Prices are bold: 19px in cards, 20 to 24px in the price ladder. A range always reads low to high: `$3.90–$5.40`.

## Spacing, layout and radius

- One centered column up to 1360px with a 16 to 40px gutter. Sections are 28 to 56px apart; cards in grids 12px apart.
- Radii: cards, picture tiles and fields 8px (`--r-card`, `--r-media`); panels, form cards and empty states 12px (`--r-panel`); the big search 18px; option thumbnails, gallery thumbnails, workshop logos and the floating rail 6px (`--r-opt`); tags 3px; every button and chip a full pill.
- Grids: on the home band six white product cards across at 1440 (three at tablets, two on phones); in results four frameless cards across beside a filter column; workshops are full-width rows.

## Surfaces and depth

- The page is white. The home page puts its content on one light gray band (`--tile`) so the white cards read without borders or shadows.
- In results and on the product page cards have no frame: a gray picture tile and text below it. Boxes that hold the order, the supplier, the product facts and the protections take a 1px hairline and an 8px radius.
- Panels that float (form cards, the mega menu, the toast) take one soft shadow. The big search carries a coloured glow under its rim.

## Signature elements

Keep the first four on every page and at least seven on the home page.

1. **The promotion bar.** A red gradient strip above the header with one sentence, a yellow highlighted phrase, and a pale pink link cut on a slant at the right edge. On phones it stays one line: a shorter sentence and a short link.
2. **The white header.** An orange wordmark beside a square monogram, a compact search with an orange rim, a spec-sheet icon and a gradient Search pill (inner pages, or the home page once the big search scrolls away), "Ship to", theme toggle, inquiry list, "Sign in" and an orange "Create account" pill; a second row with "Categories" first and service links on the right. "Categories" opens a mega menu: a category list on the left, round picture bubbles of products and subcategory chips on the right, "Popular picks" first.
3. **Trade product cards.** A square picture tile with a round "add to list" button in its corner, a tag line (violet "Custom logo", red "Bulk deal", green "Ready to ship" tick), a two-line title, the price range in bold, "Min. order: 50 pieces · 4,200 sold", the maker's name underlined, and a trust line (blue "Verified", years, country, rating). In results they add two outlined ink pills: "Add to list" and "Inquire".
4. **The blue "Verified" tick.** Beside every maker name, in cards, workshop rows, the supplier card and the company profile.
5. **The tabbed giant search.** Centered text tabs ("Products", "Workshops", a thin rule, "Quotes") above one wide box with a 2px orange-to-red gradient rim, a big input, a row of small tools and the gradient Search pill. The tab changes what the box searches and what the button says.
6. **The trade desk band.** On the gray band: a heading with service links on the right, a white category list with icons and chevrons, three white highlight tiles that each give a different reason to look (a low minimum, fast shipping, a recycled material), a peach "New this season" panel that rotates, a freight strip, then the six-across product grid and a white sign-in strip.
7. **The indigo quote band.** A deep indigo-to-violet band with an orange icon tag, a short pitch, three numbered steps and a white form card; the request-for-quotation page opens with the same band and lays the form card over its lower edge.
8. **Workshop rows.** A white, borderless row per maker on a gray band: a square monogram, the name underlined, the verified line, "Request a quote" and "View products" on the right; below, the track record, what they make, three product pictures with prices and one wide studio photo of their work.
9. **The price ladder.** On the product page, the unit price above each quantity range, every price in bold ink; the tier that matches the chosen quantity sets its range in bold, and the estimate in the order box updates.
10. **The floating rail.** Small square buttons fixed at the right edge on desktop: inquiry list, request a quote, back to top.

## Components

- **Buttons:** all pills. Flat orange (`.btn-solid`) for the main action; red-orange (`.btn-order`) for the order step; the orange gradient (`.btn-grad`) only on search buttons; outlined with a 1px ink border (`.btn-line`) for every secondary action; solid ink (`.btn-ink`) on orange or for small utility forms; white outline (`.btn-ghost`) on photos.
- **Chips and options:** filter chips are pills with a 1px hairline; colour options are 6px photo thumbnails of the same product in each colour, the chosen one with a 2px ink ring.
- **Results:** breadcrumb, text tabs (Products, Workshops) with an ink underline, the result title with a one-line note, "Quick filters:" chips, a "Filters" heading over radio lists, a count and a sort select, then the grid or an empty state: a gray panel with a box-and-magnifier drawing, three tips, "Clear filters" and a short white sourcing form (item, quantity, email). The Workshops tab sits on a gray band with its own white filter column (what they make, country).
- **Product page:** breadcrumb; a thumbnail column beside a square stage (front, close-up, packed); the supplier card under the gallery on a pale blue tint; in the middle a hairline box with "Bulk order" and "Sample first" tabs (the second shows the sample price, how it ships and how it is credited), a free-shipping strip, the title, rating, the price ladder, sample price and maker, colour options and an attribute panel, then lead times by tier; on the right a sticky order box (quantity stepper, estimate, "Send inquiry", "Order a sample", "Add to list") and a list of what every order includes with green icons; below, section tabs and the customization and packing tables, then related cards.
- **About page:** a full-bleed photo header with a dark overlay, white headline and two buttons; a dark sticky section bar with an orange underline; the company profile; a row of big figures; colour blocks (tan, ink, sun yellow) that each pair a short promise with a photo; workshop rows; a full-width orange band to open a trade account.
- **404:** a small drawing beside a short title, "Previous page", "Browse the catalog" and a quote link, then a grid of popular products.
- **Footer:** five columns with 16px bold headings, payment chips and freight coverage, a gray bottom bar.
- **Forms:** 14px labels above 46px fields with an 8px radius, a reserved 1.4em error line under each required field, check chips for options, a solid orange pill to submit, a success state with a green check and a reference number.

## Do and don't

- Do lead with the search and show quantities, tiers, lead times and samples plainly. Don't hide the minimum order or the unit.
- Do keep each secondary colour to its one job (blue verified, indigo quotes, red deals, violet custom, green ready). Don't paint sections in them or add new brand colours.
- Do keep headings small and bold; the products and prices carry the page. Don't add big hero slogans to the home page or the catalog.
- Do use outlined ink pills for secondary actions and flat orange for the main one. Don't put the gradient on anything but search.
- Do use real product photos on a light, even ground. Don't put flat illustrations or lifestyle scenes into the product grid.
- Do let buyers ask for a quote from every dead end (empty results, 404, workshop rows, the inquiry list).
- Don't invent certifications, audit results, ratings, "Verified" status or factory figures for a real business; those come from the brief or are removed.

## Voice

Practical and specific, like a good trade desk. Numbers first ("Min. order: 40 packs", "Lead time from 6 days", "Replies within 6 h"). Labels are short verbs ("Send inquiry", "Order a sample", "Request a quote"). Promises are concrete and checkable ("We visit every partner once a year"), never "world-class" or "best prices". No exclamation marks.
