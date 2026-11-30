# Pages and sections

Every view in `assets/template.html` is a `<div data-view="name">`, reached by `#/name` links. In a framework project each view becomes a real route.

## Recipes by kind of site

Pick the closest recipe. Keep the order and the alternation of black and paper; drop rows the brief cannot fill.

| Site | Views | Home sections, in order |
|---|---|---|
| Band, artist or DJ (the template) | home, tour, show, store, shop, product, news, post, music, album, band, join, help, privacy, terms, 404 | slides (stage), two framed promo cards (paper), latest updates (paper), tour date rail (paper), album picture band (stage), store rail (paper), video and photo tabs (stage), fan club family (paper), photo wall (stage), club band, footer |
| Festival or event series | home, tour (as the programme), show (as one day), news, post, store, shop, product (passes), help, privacy, 404 | slides with the dates and the city, day cards as date cards, lineup as releases, news, passes in a rail, questions in help |
| Venue or club | home, tour (as the calendar), show (one night), news, band (the room), help, privacy, 404 | slides with tonight's show, the next ten date cards, a picture band about the room, news, how to get there in help |
| Sports team or racing series | home, tour (fixtures), show (match day), store, shop, product, news, post, band (squad), join (membership), help, privacy, 404 | slides with the next fixture, fixtures as date cards, news, store rail, squad, membership |
| Streetwear or merch label | home, store, shop, product, news (drops), post, band (about), help, privacy, terms, 404 | slides with the current drop, store rail, a picture band for the story, drops as news cards |

Header, menu, club band, footer, home and 404 always ship. A site without tour dates replaces the date cards with whatever repeats on a calendar for that brand (drops, fixtures, workshops); keep the card anatomy.

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Header | `.site-header.stage`, `.header-inner`, `.h-left`, `#menu-open`, `.nav`, `.nav-links`, `.brand`, `.brand-mark`, `.h-right`, `#theme-toggle`, `[data-bag]`, `[data-bag-count]` | Absolute over the first picture. Two groups of up to four links around the mark, hidden below 1100px. The script removes `.stage` and adds `body.solid-head` on the product view. |
| Menu | `<dialog class="sheet" id="menu">`, `.sheet-top`, `.close-btn`, `[data-form="search"]`, `.menu-cols`, `.menu-group`, `.menu-row`, `.menu-h`, `.menu-more`, `.menu-sub`, `.sep`, `.menu-socials` | White sheet; each group is a heading link and slash-separated sub links; below 700px `.menu-more` folds each group open (`.menu-group.is-open`). The search jumps to the view whose keywords match (`searchIndex` in the script). |
| Picture head | `.phero.stage` (`.short` for a lower one), `.phero-art` with an `art-*` class and optionally `.tint-red` or `.tint-amber`, `.phero-copy`, `.h0`, `.label`, `.sub`, `.cut` | Top of every inner view. The art is a CSS background with a dark veil; the copy is centered. The article head has no copy. |
| Home slides | `.hero.stage`, `.slide` (`.is-on`), `.slide-copy`, `.hero-arrow`, `[data-slide-step]`, `.dots`, `[data-slide]` | The first slide is visible without JavaScript; the others are `inert` until shown. No autoplay. |
| Promos and photo wall | `.promos`, `.promo` (`.red`), `.promo-copy`, `.wall`, `.media.bg.art-*` | Two framed cards linking to a release or a page; the wall is decorative (`aria-hidden`), its first and eighth tiles double size. On the home view the club band paints black above itself (`body[data-page]`). |
| Section head | `.head-row` (`.ruled` on list pages), `.h2`, `.more`, `.sort` | Heading left, one small link or a sort menu right. |
| Watermark word | `.wm`, `--wm-top`, `--wm-size` | One faint word per section, `aria-hidden="true"`, first child of the section. The section clips it. |
| Cut | `.cut.to-paper`, `.cut.to-stage`, `.cut.to-club`, `.cut.fall` | Last child of a section with `.has-cut` (or of a `.phero`), `aria-hidden="true"`. `to-` names the color of the next section. |
| Rail | `[data-rail]`, `.rail` (`.dates`, `.videos`), `.rail-track`, `[data-clone]`, `.rail-bar`, `.rail-line`, `.rail-fill`, `[data-dir]` | A scroll-snap row. `data-clone="product:id,id"` (or `date:`, `video:`) copies cards from their source list so each card is written once; the fallback link inside shows without JavaScript. |
| Date cards | `.dgrid`, `.dcard.stage.grain`, `#date-<slug>`, `[data-region]`, `[data-status]` (`on`, `few`, `out`, `soon`), `.dcard-date`, `.dcard-city`, `.dcard-venue`, `.dcard-actions`, `.tlink` (`.out`) | One card per date. Sold-out lines are text with `.tlink.out`, never links. `data-status` drives the ticket button on the show page. |
| Region filter | `.ftabs`, `.ftab`, `[data-region-filter]`, `[data-filter-list="region"]`, `[data-empty="region"]` | Underlined words with `aria-pressed`; `#/tour?region=asia` preselects. |
| Show page | `[data-show-date]`, `[data-show-city]`, `[data-show-venue]`, `[data-show-tickets]`, `[data-show-prev]`, `[data-show-next]`, `#show-info`, `.info` | `#/show?date=<slug>` fills the head from the matching date card and links the neighbours. |
| News | `.ngrid`, `.ncard`, `.media.bg.art-*`, `.date`, `.ntitle`, `.frows`, `.frow`, `.frow-copy`, `[data-news-year]`, `[data-news-list]`, `[data-year]`, `[data-empty="news"]`, `.pager` | Card art that only decorates is a CSS background. Feature rows alternate sides on their own. |
| Products | `.pgrid`, `[data-shop-list]`, `[data-product]`, `[data-category]`, `[data-price]`, `[data-sale]`, `[data-new]`, `.pcard`, `.well`, `.quick`, `.tags`, `.tag` (`.dot`, `.club`), `.pname`, `.price` (`s`, `.now`) | The store listing is the source list for every product rail. |
| Store front | `[data-view="store"]`, `.section.stage.grain`, `.ftabs.big`, `[data-feature]`, `[data-feature-select]` (phones), `[data-feature-list]`, `.tiles`, `.tile`, `.records`, `.record`, `.price-boxes`, `.price-box`, `.helps` with `.scratch` and `.glyph` | Word tabs filter the rail; tiles and price squares link to the listing with `?category=` or `?price=`. |
| Store listing | `.crumbs`, `.toolbar`, `[data-side-toggle]`, `[data-shop-count]`, `[data-shop-sort]`, `.shop-layout[data-side]`, `.side`, `.side-list`, `[data-category-filter]`, `.checks`, `[data-price-filter]`, `[data-shop-title]`, `[data-shop-crumb]`, `[data-empty="shop"]` | `#/shop?category=sale` and `#/shop?price=25-50` preselect. The side menu starts closed on phones. |
| Product page | `.pdp-grid`, `.gallery`, `.thumbs [data-image]`, `#product-image`, `.buy`, `[data-form="add-to-bag"]`, `.sizes`, `.size`, `.stepper`, `[data-step]`, `#qty`, `[data-added]`, `.toggles`, `#size-guide` | Sold-out sizes are `disabled`. "Size chart" opens the matching toggle. |
| Releases | `.rgrid`, `[data-music-list]`, `[data-type]`, `[data-when]`, `.rcard`, `.cv` (`.cv-red`, `.cv-paper`), `[data-type-filter]`, `[data-music-sort]`, `[data-empty="music"]` | `#/music?type=video` preselects. `.cv` draws a flat type-free cover from the mark when there is no art. |
| Album page | `.album-top`, `.btn-pill`, `.lineup`, `.album-cover`, `.album-body`, `#tracklist`, `.list-label`, `.tracks`, `.tn`, `.notes` | Credits as a `dl`; tracks numbered by CSS; one icon link per track. |
| Watch | `.tabs`, `[role=tab]`, `[role=tabpanel]`, `.vcard`, `.play`, `.photos` | Panels have no `hidden` attribute in the markup, so both show without JavaScript; the script hides the inactive one. |
| Fan club page | `.fan-hero`, `.fan-strip`, `.fan-title`, `.center-head`, `.perks` with `.glyph`, `#join-form`, `.join-grid`, `[data-form="signup"]`, `[data-success="signup"]` | The red strip sits under the paper cut; the title sits in the strip at the right. |
| Help | `.help-top`, `.faq-block`, `#faq-store`, `#faq-tour`, `#faq-club`, `.faq-cols`, `.qs`, `[data-extra]`, `[data-show-more]`, `#ticket`, `.contact-grid`, `.desks`, `[data-form="contact"]`, `#c-topic` | Questions are `details`. `#/help?topic=tickets` scrolls to the tour block; `?topic=order` preselects the desk and scrolls to the form. `#/contact` opens this view. |
| Article | `.phero.short` (picture only), `.prose`, `.article-head`, `.article`, `blockquote`, `.table-scroll`, `[data-more-list]`, `[data-later]`, `[data-load-more]` | Date line, 48px title, body, a ruled pull quote, square bullets, a table, two buttons; "More..." cards with "Load more". |
| Story and members | `.story`, `.cols`, `.members`, `.member`, `.disco` | A heading and two text columns; four portrait cards (4:5); a records list. |
| Club band | `.club-wrap`, `.club-band`, `.club-inner`, `.club-copy`, `.pass`, `.cut.to-stage` | After `main` on every view. `.club-wrap` paints the color of the section above (paper; black on the 404 view through `body[data-page]`). |
| Footer | `.site-footer.stage`, `.foot-top`, `.foot-brand`, `.props`, `.socials`, `.foot-links` | Sibling links with icons, social links, the tiny link line with the legal line. |
| 404 | `data-view="404"`, `.notfound.stage`, `.wm` | A faint 404, a label, a short title, one line, two buttons. |

## Routing and state

- Links that start with `#/` change the view; `?key=value` after the view name is passed to it (`#/shop?category=music`, `#/show?date=lisbon`, `#/music?type=video`, `#/help?topic=order`).
- Plain `#id` links (for example `#show-info`, `#size-guide`) scroll inside the current view and open a `details` they point at.
- The `titles` map in the script sets the document title per view; the show page and the store listing set their own from the date and category.
- The cart count lives in the template's `store` wrapper under one key; a real store replaces it with its cart.
- In a framework project, replace the router with real routes and keep the same URLs where possible.
