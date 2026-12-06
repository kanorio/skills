# Pages and sections

Every view shares the header, the bag drawer and the footer with its giant wordmark. Views are `[data-view]` blocks switched by a small hash router (`#/shop?c=sets`, `#/product?p=hot`, `#/recipe?r=cake`); each works when opened directly by its deep link, and each has exactly one `<h1>`.

## Recipes by kind of site

- **Pantry or specialty food brand:** home, shop, product, subscription, journal and recipe, origin story, stockists, gifting, FAQ, legal, 404. This is the template as it stands.
- **Sauce, spread or condiment maker:** home with heat or texture flags on the cards, shop, product with a pairing table of dishes, recipes, stockists, wholesale as the gifting form, FAQ, legal, 404.
- **Coffee or tea roaster:** home, shop with bag weights, product with grind or size tiles, the subscription view as the main page, journal for brew guides, origin story as the farms, FAQ, legal, 404.
- **Bakery or deli:** home, shop as the menu with sets as boxes, recipes as "at home" ideas, stockists as shops and hours, gifting as catering orders, FAQ, legal, 404.
- **Single-product brand:** home with formats of the one product, product as the core page, the pairing table showing which format suits which dish, recipes, stockists, FAQ, legal, 404. Drop the shop grid or keep it for formats and sets.

## Shared chrome

- **Header** (`.site-header`): sticky, 64px. Wordmark (`.brand`, Fraunces 900 lowercase) left; `.nav` with the Shop button (`#mega-open`) and typewriter links; `.tools` with a round search link, the theme toggle and the `Bag (n)` pill. On home it is transparent over the hero until the page scrolls (`body.over`, `.scrolled`). Below 900px the links hide, a menu button appears on the left and the wordmark centres.
- **Shop panel** (`#mega`): full-width lime panel under the header with two link columns and four featured product cards. Escape, outside clicks and any link close it.
- **Phone menu** (`#sheet`): full-screen lime sheet with the wordmark, a Shop `<details>` holding two cards, a cream wide pill and links, then dotted-rule rows.
- **Bag drawer** (`#bag`): right panel over a scrim; rows built from the `PRODUCTS` map; the add-on offer; subtotal and a wide pill. Stored through the `store` wrapper.
- **Footer** (`.site-footer`): a photo strip (`.strip`, a scrolling row of rounded `.ph` photo frames, each cropped differently, with a caption line and a follow link), then a two-part block between dotted rules (newsletter on the left, three link columns on the right with legal links and copyright), then the giant wordmark (`.giant`).

## Section anatomy

- **Hero** (`.hero`): full-bleed photo under the transparent header, objects on the right, a dark gradient bottom-left, the `<h1>` and one lime pill. Followed by the `.ticker` between dotted rules.
- **Product cards** (`.home-shop`, `.pcard.rich` in `.grid.g3`): a centred h2, then photo with `.flag` and `.price`, `.meta`, the name with an underlined second line, `.sub`. End with a `.btn.big.wide` link.
- **Uses block** (`.block.lime.uses`): the `.marquee`, the `.verbs` toggles (each with `--r` and `--x`) and the `.howto` card (jar photo, small-caps title, serif line, text and link, from `USES`).
- **Promo block** (`.block.sun.promo`): centred label, serif headline, one sentence and a cream pill on the left; a bordered rounded photo on the right.
- **Statement** (`.statement`): a mascot and a two-line serif statement, the second line indented.
- **Mascot notes** (`.chars`): three columns, each a mascot and a small-caps title with a short note, staggered vertically.
- **Colour guide** (`.scale`): label, serif headline and a line of text, the `.swatches` row (`.sw` buttons with `--c`), and the `.scale-note` card with a mascot, filled from `SWATCH`.
- **Photo band** (`.photoband`): wide photo, a serif line and a pill at the bottom left, a solid `.infocard` (here the ingredients list) on the right.
- **Collection** (shop): centred `<h1>`, `.tabbar` (`?c=`), `.filters` with `.chip` size toggles, `#shop-grid` cards with `data-cats` and `data-size`, an empty note.
- **Product** (`.pdp`): `.gallery` (flush left, first-screen height) with `.gallery-main` and `.thumbs` over it; `.buy` with name, price, `.stars`, the `.card` with `.opts` (size, `data-delta`) and `.qtiles` (quantity), two pills, a `.mini` cross-sell card and `.ftabs` folder tabs. Then the `.pair` table, a `.boxpromo` and `.reviews`.
- **Subscription** (`.so`): `.so-tabs` choose the box; the sunflower panel holds the photo with `.sticker` and the body with a quantity card, a frequency select and the start pill; `.lineup` explains what goes in the box.
- **Journal** (`.larder-head`): olive masthead with the wordmark-style title, `.search` and `.cats` pills; a `.split` lead story; `.feat` editors' shelf with arrows; `#larder-grid` of `.rcard`; `.pager`; `.tagcloud`.
- **Recipe**: `.split` with a head photo set per recipe (the finished dish on a real site; the template frames a stand-in differently for each recipe) and the lime title panel, `.recipe-body` with a sticky checklist of ingredients and numbered `.steps`, a print pill and three more `.rcard`.
- **Origin** (`.about-grid`): a `.toc`, a two-photo `.collage` and an opening paragraph; `.botanical` with the labelled line drawing; `.timeline`; a `.boxpromo`.
- **Stockists** (`.finder`): the drawn map with pins built from `PINS`, a search field, `.regions` pills and the `.shops` list.
- **Gifting**: `.gift-hero`, a lime `.ways` block with three options, a FAQ grid, and the green `.contact` block with the quote form and its success panel.
- **FAQ** (`.faq-grid`): topic buttons on the left (`data-faq`), groups of `.qa` rows on the right.
- **Legal:** centred `<h1>`, narrow text with h2 sections.
- **404:** the napping mascot, a serif line, one sentence and a pill home.

## Navigation rules

- Every menu and footer link reaches a view, a view with a query (`#/shop?c=gifts`) or a section ID.
- Deleting a view means deleting its `titles` entry, its header, phone menu and footer links and any card that points to it.
- The router scrolls to the top on a view change and to a section when the hash names one; it sets the document title from `titles` and marks the current header link.
