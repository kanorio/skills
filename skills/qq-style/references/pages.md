# Pages and sections

Every view in `assets/template.html` is a `<div data-view="name">`, reached by `#/name` links. In a framework project each view becomes a real route.

## Recipes by kind of site

The home page is always one screen: the night aurora, one glowing title, one white pill, a version or date line, a row of quick links, and the footer on the glass. Nothing goes below it. Everything else lives on inner pages reached from the header.

| Site | Views | What carries the content |
|---|---|---|
| App or software product (the template) | home, download, changelog, blog, post, events, pricing, faq, about, contact, signup, privacy, terms, 404 | download (one screen per platform), release notes, stories, help |
| Music release, album or artist | home, download (listen: one screen per service), events (tour dates), blog (news), post, about, contact, signup (mailing list), 404 | the home pill says "Listen"; the quick links are listening services written as text; tracks or videos are story cards |
| Art or music event, festival, exhibition | home, events (programme), pricing (tickets), changelog (programme by day), faq, about, contact, privacy, 404 | the hero carries the name and dates, the pill goes to tickets, the quick links are days or venues |
| Club, bar or night venue | home, events (what's on), pricing (tables or memberships), about, contact (bookings), faq, privacy, 404 | the pill books a table, the quick links are rooms or opening hours, the stories are nights you hosted |
| Creator, studio or podcast | home, blog (episodes or work), post, about, contact, signup (newsletter), pricing (memberships), 404 | the pill goes to the latest work, the quick links are channels, each series is a section of story cards |

Inner pages are white. Pale glass appears as a page head (`.pagehead.au-ice` or `.au-dawn`), as a whole one-screen view (download, sign-up), or not at all (release notes, contact, pricing, legal). The night aurora appears only on the home hero and the 404.

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Header | `.top`, `.top-in`, `.brand`, `.mark`, `.nav`, `.dd`, `.dd-menu`, `.top-end`, `#theme-toggle`, `.menu-btn`, `#sheet` | Up to seven items right after the mark, equal width, the current one `aria-current="page"` in azure. Two dropdowns at most (CSS hover and focus); the page blurs while one is open. Below 1100px the items move into the full-height `#sheet`. |
| One-screen view | `.screen`, `body.solo` | Home, download, sign-up and 404 fill the screen; the router adds `solo` to `<body>` so the footer lies on the glass. List new one-screen views in `SOLO`. |
| Home hero | `.hero.screen.aurora.au-night.live`, `.flutes`, `.hero-in`, `.hero-title.glow`, `.pill.lg`, `.ver`, `.plats`, `.plat`, `.qr` | The H1 in two `<span>`s (they stack below 820px), the pill (`data-get-link`, `data-get-label`, set from the visitor's platform), the version line (`data-get-ver`), six quick links. Phone links carry a scan card (`.qr`, a placeholder code in `#qr`). |
| Download | `.dl.screen.aurora.au-ice`, `.dl-desk`, `[data-dl-url]`, `.frost.big`, `.dl-in`, `.dl-title`, `.dl-notes`, `[data-dl-notes]`, `.ink-link`, `[data-dl-get]`, `.btn.xl`, `.btn.halo`, `[data-dl-ver]`, `.dl-alt.bar`, `[data-get-note]` | Built from `PLATFORMS` (name, release group, version, date, needs, `get` labels, `alt` actions) and the newest matching `VERSIONS` entry. `?p=ios|android|mac|windows|linux|web` picks one. One `get` label makes the 80px pill; several make 48px halo pills side by side. `alt` entries with a link are links; without one they are build buttons. The mac version is written in the HTML for readers without JavaScript. On phones, computer platforms swap the buttons for "Open this page on a computer" and a copyable address (`.is-desk`). |
| Release notes | `.log`, `.log-side`, `body.sided`, `[data-log-groups]`, `.log-g`, `.log-list`, `[data-log-doc]` | Platform groups (`GROUPS`) open one at a time; each lists the `VERSIONS` that shipped on it; the chosen version is a grey block. The first version is written in the HTML. `?v=` opens a version. |
| Stories banner | `.feature.aurora.au-dawn.fade`, `.frost.f1`–`.f6`, `.feature-in`, `.feature-date`, `.feature-title`, `.btn.md` | Date, the H1 in two spans, one grey line and the 52px pill, on the left; five or six frosted shapes scattered behind the glass (fewer on phones). |
| Story sections | `.wrap.slim` (992px), `.sec-title`, `.cards[data-stories="tag tag"]`, `.card`, `.cover`, `.card-row`, `[data-more]`, `.more-btn` | A two-line H2, then cards built from `STORIES` whose `tag` is listed in `data-stories`. Three show; "View more" adds three and hides itself at the end. |
| Story page | `.reader`, `.reader-bg`, `.rb-head`, `.rb-cards`, `body.reading`, `.doc-sheet`, `.x-btn`, `[data-r-date]`, `[data-r-title]`, `.panel`, `.panel.duo`, `.phone`, `.reader-nav`, `.rn`, `[data-r-prev]`, `[data-r-next]` | A white 28px page over a blurred, dimmed sketch of the stories list (banner and three covers); the router adds `reading` to `<body>`, which dims the header and drops the footer. Inside the page: date, H1, grey panels (the first pairs text with a phone frame or a photo), a copy-link bar. The close button links back to the list; previous and next wrap around `STORIES` (`?id=`). In a real site each story is its own page with its own panels. |
| Pale page head | `.pagehead.aurora.au-ice.fade` (or `.au-dawn`), `.frost.f1`, `.frost.f2` | H1 and one line on the left, dark text, two frosted shapes on the right. Help adds the search field (`.search`). |
| Event list | `.nights`, `.night`, `.nd`, `.nb`, `.badge`, `.badge.hot`, `.chips[data-filter-bar]` | Date block, title with venue and time, status, a small azure pill (or a grey `.btn.soft` waitlist pill). `data-tags` holds the city; `data-night` the label for the reservation select (empty when full). `?city=`, `?night=`, `?to=rsvp`. |
| Reservation | `.rsvp`, `.panel`, `.form[data-form="rsvp"]` | A grey panel with three steps beside the form. |
| Pricing | `.switch`, `[data-bill]`, `.plans`, `.plan`, `.plan.hot.aurora.au-ice`, `.tag`, `.price`, `[data-price]`, `.compare` | Grey plan panels; the featured one is ice glass. The billing switch rewrites every `[data-price]` from `data-m` and `data-y`. |
| Help | `.band.aurora.au-ice`, `.search`, `#faq-q`, `.help`, `.topics[data-topics]`, `[data-topic]`, `[data-faq]`, `.qg`, `.qa`, `[data-faq-empty]`, `.help-card` | A short ice band (about 120px) with the H1 and one line. The search field sits above the questions. Topic buttons filter the groups (`data-topic` on each `.qg`); search filters every question and opens matches; `?q=` fills the search. |
| About | `.pagehead.au-dawn`, `.split`, `.fig`, `.sec-title`, `.values .panel`, `.team`, `.av` | Story with a glass figure (or a photo), three values in grey panels, initials avatars with gradient fills (`--c1`, `--c2`). |
| Forms | `.form`, `.form-head`, `.two`, `.field`, `.err`, `.opts`, `.opt`, `.check`, `.pw`, `[data-reveal]`, `.btn.block`, `.success` | `data-form` names the form; `data-err` on each checked field points at its error line; `data-msg` overrides the missing-value message; `[data-success]` replaces the form. |
| Sign-up | `.join.screen.aurora.au-ice`, `.frost` (`#g-cloud`), `.join-card` | One white card in the middle of the glass: H1, one line, the form, the full-width submit, the terms line under it. |
| Legal | `.doc` | H1, date line, H2 sections, short paragraphs and lists. |
| Footer | `.foot`, `.foot-links.bar`, `.foot-copy` | One centred line of up to four links, then the copyright. On one-screen views it sits on the glass; on release notes (`body.sided`) it moves into the document column beside the grey sidebar; the story page hides it. |
| Phone menu | `#sheet`, `.sheet-g`, `[data-sub]`, `.sheet-sub` | Full-height rows; a row with children has a chevron button that opens its links in place. |
| 404 | `.lost.screen.aurora.au-night`, `.big` | A huge glowing "404", a glowing H1, one sentence, the white pill home. |

## Routing and state

- Links that start with `#/` change the view; `?key=value` after the view name is passed to it: `?to=<id>` scrolls to a section, `?p=` picks a download platform, `?v=` a release, `?id=` a story, `?city=` and `?night=` the event filter and the reservation, `?q=` the help search, `?topic=` the contact topic, `?plan=` the sign-up plan.
- Plain `#id` links scroll to that element.
- The `titles` map sets the document title per view, `navOf` decides which header item is current for views without their own, and `SOLO` lists the one-screen views; update all three when you add or rename views.
- In a framework project, replace the router with real routes and keep the same URLs where possible.
