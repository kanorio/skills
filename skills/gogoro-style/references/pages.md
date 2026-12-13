# Pages and sections

Every view in `assets/template.html` is a `<section data-view="name">`, reached by `#/name` links (the spec sheet also reads `#/specs?m=halcy` and the booking form `#/ride?m=halcy`). In a framework project each view becomes a real route.

## Recipes by kind of site

Pick the closest recipe. Keep the order inside each view; drop sections the brief cannot fill.

| Site | Views | Home sections, in order |
|---|---|---|
| Electric scooter maker with a swap network (the template) | home, scooters, a model page per flagship (halcy), network, plans, offers, find, news, article, about, help, specs, ride, legal, 404 | pastel hero, two promo tiles, model line-up, scene banner, rail, scene banner, distance counter, latest news |
| E-bike or e-moped maker without its own network | home, scooters (as bikes), model page, find (stores and service only), offers, news, article, about, help, specs, ride, legal, 404 | pastel hero, promo tiles, line-up, scene banner, rail of uses, latest news |
| Charging or battery-swap network | home, network, plans, find, offers, news, about, help, legal, 404; drop the model views | network scene as the first banner under a hero that shows the station instead of a vehicle, rail of ways to use it, distance counter, latest news |
| Connected home hardware (a home battery, a wall charger) | home, scooters (as products), a product page, plans (as subscriptions), find (as installers), news, about, help, specs, ride (as a home survey), legal, 404 | pastel hero with the product, promo tiles, line-up, scene banner, rail, latest news |
| Sharing or rental service | home, network (as service area), plans (as passes), find (as parking and hubs), offers, help, legal, 404 | pastel hero with the vehicle, promo tiles, scene banner of the app, rail of ways to ride, counter of trips |

Keep one handwritten name per hero, and one blue pill per scene.

## The page heads

- Home opens with the pastel hero under a transparent header.
- Model pages (`.mhero`) repeat the pastel sky with the handwritten name, the vehicle and a small headline, then the sticky price bar at the end of the view.
- The swap network opens on a drawn street map with green pins (`.nhero`); the help centre on the cyan-to-mint gradient with a search field (`.hhero`); the about page on a full-bleed photograph (`.ahero`).
- Other inner pages open with a centred title and lead on a pale grey band (`.phead`, `.band`), optionally under a sub-tab bar (`.subnav`, news, article and about) or the four-block tab bar (`.tabbar`, plans and offers).

## Section anatomy

- **Header** (`header.head#head`): `.logo` (lowercase wordmark with `i` as the cyan dot), `nav.nav` with four group links whose `data-nav` lists the views each one marks as current (Ride, Swap, Own, Company, the same groups as the footer), `.util` with the Help link, the map-pin link to `#/find`, `#theme-toggle` and `#menu-btn`. On home it is fixed and transparent until the page scrolls (`.is-solid`). The drawer (`dialog#drawer`) repeats every link.
- **Hero** (`.hero`): `h1`, `.more` link, `.script` handwritten name, `.halo`, `.stage` holding the vehicle (`svg.sc.ride`) and `.hero-tag` (tracked capitals, placed from the stage so it always sits left of the tail), and `.hero-note` (small print, left). Both side notes hide below 1180px; on phones the tag returns under the vehicle.
- **Promo tiles** (`.duo` with `.tile.stripes` and `.tile.spots`): two half-width scenes 520px tall, each with a title, one sentence, a link and the vehicle cropped at the bottom.
- **Line-up** (`.lineup`): the models as small drawn vehicles with name and an optional "New", written in the markup in the same order as `MODELS`.
- **Scene banner** (`.banner`): a full-bleed picture (`data-key`) behind a top scrim, an eyebrow, a title and one `.more` link.
- **Rail** (`.rail#rail-home` with `.rail-ctl[data-rail]`): `a.rcard` picture cards with a caption, circle arrows (`.circ`) and dots (`.dots`).
- **Counter** (`.odo` with `#odo`): a dark picture, a caption, the figure in display size and one line under it.
- **News** (`.grid3` of `a.ncard`): picture, date, title, two-line summary.
- **Line-up page** (`scooters`): `.lineup`, a close-up banner, `.mgrid` model cells (`.mcell`, written in the markup), and a "Before you buy" rail.
- **Model page** (`halcy`): `.mhero`, a `.split` story, the colour picker (`#swatches` changing `#colour-sc` and `#colour-name`), a rail of details, `.feat4` features with icons, the `.wmark` watermark band, `.kv` key figures, numbered notes (`.notes`), `.buybar`.
- **Network** (`network`): `.nhero` with `.grad-text` title and `#npins`, the kiosk drawing, `.skyband` with line art, `.steps` (numbered), a dark band, a closing banner.
- **Plans** (`plans`): `.tabbar`, `.phead`, `.seg#seg` (payment type), `.utabs#utabs` (rider type, everyday riding first and selected), `#plans` (cards from `PLANS`), `#estimator` (`#km`, `#days`, `#est-swaps`, `#est-plan`, `#est-price`), FAQ (`details`).
- **Offers** (`offers`): `.tabbar`, `.phead`, `.ofilter` with `.chips.dark#offer-chips` and the `#past-btn` switch for ended offers, `#offers` of `article.offer[data-k]`, `#offers-empty`, ended offers with `hidden` and `#past-btn`.
- **Find** (`find`): `.mapview#mapview` with the island SVG `#map`, `#pins` from `POINTS`, `.msearch#msearch` with `#mlist`, `.mpop#mpop`, `.mstat`, `.mfilter#mfilter`, zoom `#zin` and `#zout`.
- **Newsroom** (`news`): `.subnav`, `.nsplit` featured story, `.chips#news-chips`, `#news-big` (two across), `#news-grid` (three across, extra cards `data-more` hidden), `#news-empty`, `#news-more`.
- **Article** (`article`): `.subnav`, picture, `.meta` with date, category and `.share`, the title, `.prose`, `.notes`, related stories.
- **About** (`about`): `.subnav`, `.ahero`, `.mission`, `.lavband` with the `.iso` drawing, `.icards`, `#milestones` (`.timeline`).
- **Help** (`help`): `.hhero` with `#hq`, `#qtiles` (`a.qtile` with coloured icons), `#help-empty`, `#topics`, `.hcard` guides, contact icons, `form#contact-form[data-form="contact"]` with `#c-name`, `#c-email`, `#c-topic`, `#c-vin`, `#c-msg`.
- **Specs** (`specs`): `.phead`, `#spec-go` (the cyan pill, disabled until a card is picked), `#scards` (written in the markup, `.ribbon` for new ones; the script swaps the sheet's body and colour from `MODELS`), `#sheet` with `#spec-sel`, `#sheet-sc`, `#sheet-sw`, `#sheet-body` (`dl` groups) and `#sheet-ride`.
- **Test ride** (`ride`): `form[data-form="booking"]` with `#ride-pick` (model cards as radios, written in the markup), `#r-store`, `#r-date`, time `.slots`, `#r-name`, `#r-phone`, `#r-email`, `#r-lic`, then a success panel.
- **Legal** and **404** (`legal`, `404`): prose, and the handwritten "oops" with one pill home.
- **Footer** (`footer.foot`): wordmark, `.social` icon links, `.fcols` (`details.fcol` that fold under 821px), the base row with copyright, legal links and region.
