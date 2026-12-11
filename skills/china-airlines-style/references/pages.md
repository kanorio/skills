# Pages and sections

Every view in `assets/template.html` is a `<section data-view="name">`, reached by `#/name` links (the departure picker also reads `#/sailings?from=MWK&to=PNM`). In a framework project each view becomes a real route.

## Recipes by kind of site

Pick the closest recipe. Keep the order inside each view; drop sections the brief cannot fill.

| Site | Views | Home sections, in order |
|---|---|---|
| Ferry or boat line (the template) | home, offers, onboard, club, join, travel, luggage, routes, fleet, news, article, story, faq, sailings, legal, 404 | notice bar, hero with booking card, carousel, fare rail with origin picker, bento of help tiles |
| Airline | the same views: routes become destinations and flight status, fleet becomes aircraft types (your own line drawings), luggage becomes baggage, onboard becomes cabins and meals, sailings becomes the flight picker | notice bar, hero with booking card (flights and a second tab for stopovers or packages), carousel, fare rail, bento |
| Rail or coach operator | home, offers (as passes and railcards), onboard (as classes and catering), club, join, travel (as station guide), luggage (bikes, prams, pets), routes (as lines and live status), fleet (as trains or coaches), news, faq, sailings (as journeys), legal, 404 | notice bar, hero with booking card (From, To, single or return, passengers, railcard), carousel, fare rail, bento |
| Tour or travel company | home, offers (as tours with filters), onboard (as what is included), club (as a travellers' club), join, travel, routes (as regions), news, article, story (as how a tour is made), faq, sailings (as dates), legal, 404 | hero with booking card (Destination, Month, Travellers), carousel of trips, fare rail of tours from a home city, bento |
| City transport, airport or port authority | home, routes (lines and status first in the header), travel (as getting here), luggage (as rules), onboard (as facilities), news, faq, legal, 404 | notice bar, hero with a journey planner instead of booking, carousel of places, bento of help tiles |

Rename the booking card fields to what the visitor chooses first (From and To, Destination and Month, Station and Time) and keep one magenta search button. Keep the swap button only when the two choices can trade places.

## The inner page head

Every view except home opens the same way (`.phead`): breadcrumbs (`nav.crumbs`, middle dots, the current page last), a left-aligned title, one lead (`.lead`) and usually one solid button (`.btn`). Sections then follow on white and pale grey bands (`.sec`, `.sec.band`), each with a `.sec-head` (title and lead on the left, an action on the right).

## Section anatomy

- **Notice bar** (`.notice`): bell, `#notice-date`, `#notice-text`, `#notice-pause`, `#notice-more` opening `#notice-all`. Filled from `NOTICES` (date, text, route).
- **Header** (`header.site-head#top`): utility row (`.util` with `form.qsearch#qsearch`, the language `<details>`, sign-in link), main row (`.mainbar`: `.logo` with the `mark` symbol, `nav.quick` shortcut links, `.menus` with three `.trig` buttons controlling `#m-plan`, `#m-prep`, `#m-club`, `#theme-toggle`, `#menu-btn`). The drawer (`dialog#drawer`) repeats every link as folding groups, with quick tiles (`nav.qtiles`).
- **Hero** (`.hero#book`): a full-width photograph (`data-key="hero"`) and `.book-card` with tabs (`role="tablist"`, "Ticket type"), the booking form (`form.bform#p-cross`: from, swap, to, trip, out, back, veh, pax, code, `.bsubmit` with the magenta button) and the pass panel (`#p-pass`).
- **Carousel** (`.track#season`): `figure.slide` items with a picture, a `.tag` and a caption; arrows in `.arrows` driven by `rail("season")`.
- **Fare rail** (`.fares#fares`): `a.fare` cards built from `FARES` for the origin in the `.inline-pick` select; each card has `.bg` (the same picture, blurred, filling the card), `.rt` (codes around a line), `.nm` (names), `.arch` (the arched picture) and `.from` (price). `.fares-foot` holds the "All fares and dates" button.
- **Bento** (`.bento`): one `.big` picture tile and `.tile` items with an icon, title and sentence.
- **Offers** (`#/offers`): tabs `#op-offers`, `#op-passes`, `#op-groups`, `#op-partners`; picks in `.g3`; chips (`.chips`, `aria-pressed`) filter `#offer-list` by `data-kind`, with `#offer-count`, `#offer-empty` and `nav.pager#offer-pager` (six per page).
- **Onboard** (`#/onboard`): a full-width photograph under the page head, `#food` with two picture cards (`.dcard`), a `.split.flip` for sleeper cabins, and two more `.dcard` items for the ship's spaces.
- **Club** (`#/club`): a `.split` with the join button, benefit cards (`.wcard` on a band), the levels table in `#levels` (`.tbl`), and more-for-members cards.
- **Join** (`#/join`): `form.form` with first, last, email, home port, password, phone, terms and alerts, and a `.done` success panel that repeats the name and email.
- **Travel** (`#/travel`): a grid of picture link cards (`.pcard`, three across) that deep-link into luggage tabs, live departures and the other help pages.
- **Luggage** (`#/luggage`): `.lug-intro`, tabs `#lp-bags`, `#lp-bikes`, `#lp-vehicles`, `#lp-pets`, each with a `.tbl` table and a `.note`, then "Read next" cards.
- **Routes** (`#/routes`): a banded page head, a line map (`.map` with `.route` lines, `.hub` and `.pin` markers and a `.legend`), `#status` (today's departures with `.state.ok`, `.state.late`, `.state.gone`), `#timetable` (a table from `TIMES` with a destination select), `#ports` (terminal cards, `.wcard.boxed`).
- **Fleet** (`#/fleet`): `#ships`, three across, each `article.ship` with a line drawing (`<use href="#ship-a">` or `#ship-b`), name, class, a sentence and a `<details>` "Ship details" list of figures.
- **News** (`#/news`): a year select (`#n-year`) filters `#news-list` (`.nitem` rows with a picture, date, title and sentence) by `data-year`, with `#news-count`, `#news-empty` and `#news-pager`.
- **Article** (`#/article`): a `.read.article` column with breadcrumbs, the title, the date line (`.pub`), `.prose` with a subheading, a gallery rail (`.track#gal` with round arrows) and a text link back to the press room.
- **Story** (`#/story`): the photo variant of the page head (`.phead.photo` with the breadcrumbs on a `.crumbbar` over the picture), a sticky tab bar (`.tabbar`) and four chapters `#sp-hull`, `#sp-saloon`, `#sp-cabins`, `#sp-colour` in a `.read.prose` column.
- **FAQ** (`#/faq`): a search field (`#faq-q`) with `#faq-count`, the popular list (`.qa#faq-list` of `<details>`) with the "Show all answers" `.switch`, `#faq-empty`, topic tiles (`#topics`) and the contact form in `#contact` (name, email, booking reference, topic, message).
- **Sailings** (`#/sailings`): a summary line, the seven-day strip (`.days#days`, the lowest fare under each day) and the results list (`.results`) with time, duration, ship, a state dot and seat or cabin choices, all generated from `LEGS`, `TIMES` and `SHIPS`.
- **Legal** (`#/legal`): a ruled page head (`.phead.rule`) and one `.read.prose` column with `#privacy` and `#terms`.
- **404**: breadcrumbs, a title, one sentence and two buttons.
- **Footer** (`footer.site-foot`): `.ftop` (wordmark and `#totop`), `.fcols` (six `<details class="fcol">`, open and fixed on wide screens, folding on phones, then `.social`), `.fapps`, then `.fbar` with the copyright and legal links. The help button (`.fab`) follows it.

## Routing and state

- `go(hash)` shows the matching `[data-view]` (unknown routes show the 404 view), sets the title from the `titles` map, closes menus and the drawer, and scrolls to the top. In a sandboxed frame that refuses URL changes, routing still works from state.
- `renderers` run when a view opens: `home` resets the carousel and fare rail, `article` resets the gallery rail, `sailings` reads `from` and `to` and builds the day strip and results, `faq` reads `q` into the search. Any view reads `tab` (selects a tab by its `data-tab`) and `at` (scrolls to a section).
- The theme is stored under the store key and applied before first paint; without a stored choice it follows the system setting.
- Without JavaScript every view shows in document order and every footer column is open.
