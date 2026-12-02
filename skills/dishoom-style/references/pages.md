# Pages and sections

Every view in `assets/template.html` is a `<div data-view="name">`, reached by `#/name` links. Views that open on a dark photograph carry `data-head="over"`, so the header sits over them. In a framework project each view becomes a real route.

## Recipes by kind of site

Pick the closest recipe. Keep the order; drop rows the brief cannot fill.

| Site | Views | Home sections, in order |
|---|---|---|
| Restaurant or café group with several locations (the template) | home, menu, cafes, cafe (one per location), book, order, gatherings, shop, product, gift, journal, story, about, careers, faq, contact, privacy, terms, 404 | black quote band, locations band, staggered introduction, three day cards, "something good at every hour" split, the special, the recipe carousel, the shop plate, three journal posts, the letter |
| Single restaurant, bistro or café | home, menu, cafe (as visit), book, order, gift, about, faq, contact, privacy, 404 | quote band, introduction, day cards (menu, book, visit), split, the special, letter; the locations band becomes hours and the address |
| Bakery, patisserie or coffee roaster | home, menu (as the counter), cafes, shop, product, gatherings (as orders for the office or a party), journal, story, about, contact, privacy, 404 | quote band, introduction, day cards, split, the special as this week's bake or roast, shop plate, journal, letter |
| Bar, wine bar or supper club | home, menu (drinks first), book, gatherings (evenings first), gift, about, faq, contact, privacy, 404 | quote band, introduction, day cards, split, the special as a seasonal drink or menu, evenings, letter |
| Caterer or private chef | home, gatherings (as the main page), menu (as sample menus), journal, story, about, contact, privacy, 404 | quote band, introduction, feasts, split, journal, letter |
| Food brand with stockists | home, shop, product, menu (as the range), cafes (as stockists), journal, story, about, contact, privacy, 404 | quote band, introduction, day cards, shop plate, locations band as stockists, journal, letter |

## Page heads by kind of page

| Head | Classes | Use it for |
|---|---|---|
| Black home band | `.hero.ink`, `.hero-inner`, `.hero-pic`, `.hero-copy`, `.kicker`, `.hero-quote`, `.hero-aside` | home only |
| Photograph head | `.photo-head`, `.kicker`, `.head-title` | journal, our story, gatherings, delivery, careers: a full-bleed picture, the kicker and the title in huge tracked capitals at the bottom left |
| Split head | `.page-head`, `.head-split`, `.head-box`, `.head-pic` | menus, locations, FAQ, contact: kicker, H1 and a lead between two thin double rules, an unframed picture beside them |
| Form over a photograph | `.over-photo`, `.form-shell` | booking and gift cards: a cream card centered on a darkened picture, with the kicker, H1 and the form |
| Recipe head | `.recipe-head`, `.recipe-head-copy`, `.serves` | articles and recipes: the picture on the left, the brick panel on the right |
| Location hero | `.cafe-hero`, `.cafe-title`, `.deco`, `.cafe-place`, `.cafe-motto` | one location: the tall name on a darkened photograph |
| Shop hero | `.shop-hero`, `.plate-panel` | the shop and the shop plate on home: a ruled cream plate on a photograph |

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Header | `.site-header`, `.header-start`, `#explore`, `.nav`, `.brand`, `.brand-name`, `.brand-sub`, `.header-end`, `#theme-toggle`, `[data-open-menu]`, `.hide-sm`, `.btn.pill`, `#menu-open` | Explore with a divider, four short tracked links, the centered wordmark, the toggle, search (opens the sheet), account, basket and the pill booking link; search and account hide on phones. Links stay on one line; below 1180px, or when `fitNav()` adds `.compact`, they move into `#menu`, a `<dialog class="sheet">` with `.sheet-links`. `.long` and `.short` swap the button label on phones. Over photographs the header is transparent until the page scrolls (`:root.over`, `.scrolled`). |
| Locations band | `.band.ink`, `.band-bg`, `.band-inner`, `.band-line`, `.places` | A darkened picture, a tracked sentence and an arrow link, then names grouped under town eyebrows. Names link to the location page or the filtered list. |
| Introduction | `.lede` (two `span`s), `.stagger`, `.st-a`, `.st-b`, `.st-c`, `.side` | The lede, then a tall frame, a justified paragraph with an arrow link, and a smaller frame with a vertical caption. On phones the frames shift right and left by width instead. |
| Day cards | `.diamonds`, `.kicker`, `.caps`, `.cards3`, `.dcard`, `.plate` | Three linked pictures, each with a caption plate: tracked title and one italic line. |
| Split | `.split`, `.eyebrow.ruled`, `.h2`, `.lead`, `.prose`, `.photos`, `.photos .big`, `.photos .low` | Copy and two buttons on the left; one wide frame and two smaller frames, the second dropped lower, on the right. |
| The special | `.feature`, `.frame.dbl`, `.feature-copy`, `.flourish`, `.note` | One framed picture, kicker, uppercase title, the flourish, a justified paragraph with bold dish names, an italic availability line, one button. |
| Carousel | `[data-carousel]`, `.car-btn[data-step]`, `.car-track`, `.slide` | Seven cards, four and a half visible; the arrows move one card and switch off at the ends; the track scrolls by touch and without JavaScript. |
| Journal and letter | `.head-row`, `.posts`, `.post`, `.tag`, `.meta`, `#letter`, `.letter`, `.inline-form`, `[data-form="newsletter"]` | Three posts with a tag over the frame; the letter is a double-bordered card with an email field. |
| Menu | `.tabbar`, `.tabs` (`role="tablist"`), `.tab[data-tab]`, `.diet .chip[data-diet]`, `.menu-panel[role="tabpanel"]`, `.menu-intro`, `.menu-cols`, `.course`, `.dish[data-diet]`, `.dish.chain`, `[data-empty]`, `#diet-chips`, `.diet-open` | `?tab=` opens a panel; on phones the chips open from the fixed `.diet-open` button; arrow keys move between tabs; the dietary chips hide dishes and empty courses on every panel. Without JavaScript every panel shows. |
| Location list | `.toolbar`, `[data-filter="city"]`, `.chip[data-value]`, `[data-count="city"]`, `.sand`, `.cafes`, `.cafe[data-city]`, `.addr`, `.cafe-pic`, `[data-empty="city"]` | `?city=` preselects a town. Each card: tag, name, one sentence, address and hours rows, "View" and "Book" (passes `?cafe=`), an unframed picture. |
| Location page | `.subnav`, `.rail-story`, `.rail`, `.story-pic`, `.story-copy`, `.flag`, `.deco-box`, `.deco-link.l` / `.r`, `.house-art`, `.box-split`, `#c-food`, `#c-visit`, `.visit`, `.hours`, `.map`, `#c-book`, `#c-faq` | Hero, sand sub-navigation (fixed to the bottom on phones), the story beside the rail, ruled boxes joined by striped links, a booking letter, two questions. Set `--house` per location. |
| Booking | `.over-photo`, `.form-shell`, `[data-form="booking"]`, `.slots`, `.slot`, `[data-success="booking"]`, `[data-echo]`, `[data-again]`, `.facts-row` | Location, guests, date (minimum today), time slots, name, email, notes, a newsletter tick; three rules in a row under the photograph. |
| Delivery | `.photo-head`, `.lede`, `.split`, `.photos`, `.steps` | How delivery works with two framed dishes, then collection in three numbered steps. |
| Gatherings | `.feasts`, `.feast`, `.feast.star`, `.price`, `#evenings`, `.evenings`, `.evening`, `.date-plate`, `#enquire`, `[data-form="enquiry"]` | Three feasts with a price per guest; evenings as rows with a date plate; an enquiry form whose feast is preselected by `?feast=` and whose guest count has range messages. |
| Shop | `.shop-hero`, `.plate-panel`, `.shelf`, `#all-goods`, `.rulebar[data-filter="goods"]`, `[data-count="goods"]`, `.goods`, `.good[data-goods]`, `.cost`, `[data-empty="goods"]` | `?kind=` preselects a shelf; the ruled bar filters the grid and updates the count. |
| Product | `.pdp`, `.pdp-pic`, `.pdp-copy`, `.crumbs`, `.pdp-title`, `[data-price]`, `.rowfold`, `.buy-bar`, `.qty`, `#qty`, `[data-qty]`, `[data-add]`, `[data-total]`, `[data-added]` | The stepper keeps 1 to 9 and updates the total; "Add to basket" shows a status line. Connect a real checkout before selling. |
| Gift cards | `.over-photo`, `.form-shell`, `[data-form="gift"]`, `.slots` (amounts) | Amount, their name and email, your name, the day to send, an optional note; the success panel repeats the card. |
| Journal | `.photo-head`, `.rulebar[data-filter="kind"]`, `.feature-post`, `.posts`, `.post[data-kind]`, `[data-empty="kind"]`, `.navy` | One feature post and a grid; the ruled bar filters by kind; one navy archive band. |
| Article | `.recipe-head`, `.article`, `.dropcap`, `.pull`, `.recipe`, `.recipe-grid` | Recipe head, justified prose with framed figures, tracked H2s, a pull quote and a recipe card. |
| About | `.photo-head`, `.lede`, `.stagger`, `.timeline`, `.year`, `.keeps` | The staggered story again, a ruled timeline of years, three things the place keeps. |
| Careers | `.photo-head`, `.lede`, `.cards3`, `#roles`, `.roles`, `.pull` | Three kinds of work as caption-plate cards, open roles with an "Apply" link to the contact form. |
| FAQ | `.faq-layout`, `.faq-side`, `.faq-nav`, `.faq-group[id]`, `details`, `summary` | "Skip to" links on the left; groups under eyebrows; `?at=<group id>` scrolls to a group. |
| Contact | `.book-grid`, `.facts`, `[data-form="contact"]` | Addresses on the left, a form on the right. `?topic=` preselects the topic. |
| Sign-off and footer | `.sendoff`, `.site-footer`, `.footer-grid`, `.f-big`, `.f-group`, `.footer-bottom` | One line in serif small capitals on a photograph; then big serif links in two columns, two smaller lists, a follow row and the legal line. |
| 404 | `data-view="404"`, `.notfound` | Diamonds, a kicker, one H1, one sentence, two buttons. |

## Routing and state

- Links that start with `#/` change the view; `?key=value` after the view name is passed to it (`#/book?cafe=quayside`, `#/menu?tab=sweets`, `#/shop?kind=tea`, `#/gatherings?feast=long-night&at=enquire`).
- `at=<id>` scrolls to that section of the view after it opens; plain `#id` links scroll inside the current view.
- The `titles` map in the script sets the document title per view, and the `section` map keeps the right header link underlined on child views. Update both when you add or rename views.
- In a framework project, replace the router with real routes (one per location, product and article), keep the same URLs where possible, and turn `at` into ordinary fragment links.
