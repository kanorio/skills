# Pages and sections

Every view in `assets/template.html` is a `<div data-view="name">`, reached by `#/name` links. In a framework project each view becomes a real route.

## Recipes by kind of site

Pick the closest recipe. Keep the order; drop rows the brief cannot fill.

| Site | Views | Home sections, in order |
|---|---|---|
| Game studio or publisher (the template) | home, games, game, news, post, events, plans, signup, about, support, contact, privacy, 404 | spotlight, featured rail, two or three promo blocks, news, worlds grid, best-sellers rail |
| Toy or collectibles brand | home, games (as the shop, filtered by range or age), game (as product), news, post, events (as store events and drops), plans (as a collectors' club), about, support, contact, privacy, 404 | spotlight with the new range, featured rail, promo blocks for the range and the club, news, worlds as product lines, most loved |
| Entertainment brand or franchise (shows, characters, an app) | home, games (as titles or episodes), game (as title page), news, post, events (as a premiere or showcase), plans (as a subscription), about, support, contact, privacy, 404 | spotlight, featured rail, promo blocks, news, worlds as characters or series, rail of titles |
| Single game or app | home, game, news, post, events, signup, support, contact, privacy, 404 | spotlight with trailer stills, featured as feature cards, promo for the demo or beta, news as patch notes, worlds as modes or characters |
| Membership or subscription | home, plans, games (as the library), news, post, support, contact, privacy, 404 | spotlight, plan promo, featured rail of what is included, news, rail of the library |

Header, dock, footer, home and 404 always ship. A product page per title can be one view filled from data, or one view per title; keep the same anatomy.

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Header | `.site-header`, `.header-inner`, `.brand`, `.brand-mark`, `.nav`, `.header-actions`, `.search-pill`, `.saved-link`, `[data-saved-count]`, `#theme-toggle`, `.join-pill` | Brand tab flush left, three to five nav links with red glyphs, the search pill, saved, the theme toggle and the outlined sign-up pill. Below 960px the header turns red and only the brand and the toggle stay. |
| Phone dock | `.dock`, `#menu-open`, `.dock-main` | Five icon-only destinations with `aria-label`s; the middle one is the main list. Hidden above 960px. `body` gets bottom padding so the dock never covers the footer. |
| Menu sheet | `<dialog class="sheet" id="menu">`, `.sheet-links`, `#menu-close` | Every page as a row with a red chevron. Closes on a link, the close button, Escape or a click on the backdrop. |
| Promo strip | `.strip` | One or two short lines with red glyphs under the header on shop and product pages. |
| Section title | `.h2.title-row`, or `.title-row` holding the `h2` and a red "See them all" link | Left-aligned, 600, no rule under it. Home sections are split by `<hr class="rule">`. |
| Spotlight | `.spotlight`, `#spot-track`, `.spot-slide`, `.spot-media`, `.spot-cap`, `.spot-title`, `.age`, `.spot-controls`, `#spot-pause`, `.spot-tile[data-slide]` | Three to five full-width slides. Each slide: one picture link and a caption link with an age box. Tiles reuse the slide pictures. Without JavaScript the track still scrolls sideways. |
| Rail | `.rail-wrap`, `.rail`, `.rail-prev`, `.rail-next`, `[data-rail-clone]`, `.rail-fallback` | Featured cards are written in place; product rails list ids in `data-rail-clone` and clone the cards from the shop list, with a fallback link when scripts are off. |
| Featured card | `.feature-card`, `.fc-body`, `.tag`, `.fc-cat` | One tag per card; the category line carries the red bar. |
| Promo block | `.promo-banner` (`.split` with `.promo-flag`, `.tall`), `.promo-row`, `.fine`, `.letter-form` | A title, a wide banner link, one line and a red button (or the newsletter form), fine print. |
| News cards | `.news-grid`, `.news-card` (`.big`), `.nc-date`, `.nc-title`, `.nc-text`, `.more` | Two big cards span two columns each; small cards hide the excerpt above 560px. Use `alt=""` on card pictures; the title says it all. |
| Worlds | `.worlds`, `.world` | Four or eight square pictures with names, each linking to a filtered list or a page. |
| Product cards | `.game-grid`, `.game-card[data-platform][data-id][data-date][data-price]`, `.plat-tab`, `.gc-link`, `.gc-body`, `.gc-title`, `.gc-date`, `.gc-tags`, `.gc-price`, `.gc-foot`, `.gc-genre`, `.heart[data-save]` | `data-platform` is a space-separated list matching the platform checkboxes; `data-price` is a plain number (empty when there is no price); `data-date` sorts. |
| Bands | `.band.red`, `.band.ink`, `.band.event`, `.duo`, `.duo-card`, `.mini-row`, `.mini` | Full-width colour bands with white text; buttons on them are `.btn.white`. |
| Shop list | `.shop`, `details.filters[data-filters]`, `.filter-group`, `#g-search`, `input[name=platform]`, `input[name=price]`, `#f-saved`, `[data-clear-filters]`, `[data-game-count]`, `#g-sort`, `[data-game-list]`, `[data-empty="games"]`, `[data-more-games]` | `#/games?platform=pc` ticks a platform, `?saved=1` shows the hearts, `?at=g-search` focuses the search. Eight cards, then "Load more" adds four. The panel folds into a "Filters" row on phones. |
| Art row | `.art-row` | Four rounded square pictures between the breadcrumbs and the list title; decorative, so the row is `aria-hidden`. |
| Type band | `.type-band.scallop-t.scallop-b`, `.types` | A light grey scalloped band with six red line icons that link to filtered lists or pages. |
| Shortcut cards | `.shortcuts`, `.shortcut` | Four white cards with a red glyph and a label, under shop lists and on the 404 band. |
| Page head | `.page-head`, `.crumbs`, `.h1.title-icon`, `.lead`, `.list-head` | Breadcrumbs centred in 12px grey with `>`, the title with a glyph, one line, and shortcut chips at the right on list pages. |
| Product page | `.buy-band`, `.buy-card`, `.gallery-main`, `#gallery-main`, `.thumbs button[data-src][data-alt]`, `.buy`, `.cat-line`, `.buy-meta`, `#g-edition` (options with `data-price`), `[data-price-now]`, `.save-btn[data-save]`, `.link-icon`, `.spec`, `#where-to-buy` | Gallery and buy box inside one raised card, then the description, the spec table and a related-titles rail. Store rows link to the user's real store pages. |
| News list | `[data-news-filter]`, `[data-news-list] > [data-cat]`, `[data-more]`, `[data-empty="news"]` | Six cards, then "Load more" adds four. `#/news?cat=events` preselects. |
| Article | `.post-bar`, `.post-top`, `.article`, `.article-figure`, `.post-meta`, `.prose` (`h2`, `.bullets`), `.product-row` | Picture first, then the date row with a button, the title and prose; product rows for anything the article sells. |
| Showcase and events | `.band.event`, `.event-head`, `.video`, `.play`, `[data-event-filter]`, `[data-event-list] > .ev-card[data-mode]`, `.ev-meta`, `[data-empty="events"]` | `#/events?mode=online` preselects. Each card links to a sign-up with `?event=` or to details. |
| Plans | `.subbar`, `.plans-hero`, `.trial`, `.centered-title`, `[data-billing]`, `.plan`, `.plan-head` (`.deep`), `.plan-body`, `.plan-art`, `.prices` with `[data-month][data-year]`, `.perks`, `.perk`, `#plans-list`, `#family` | The billing chips swap every price between monthly and yearly. |
| Play-test sign-up | `.form-grid`, `[data-form="signup"]`, `fieldset[data-group-required]`, `.checks`, `.check`, `.consent`, `.aside`, `.steps` | Form on the left, how it works on the right. `#/signup?event=workshop` preselects. |
| About | `.two-col`, `.values`, `.perk`, `.team`, `.person`, `.initials` | Story and studio picture, three values, people as initials. |
| Support | `.help-hero.scallop-b`, `#faq-q`, `[data-faq-topic]`, `.topic-cards`, `.topic-card`, `.faq`, `.faq-group[data-faq-group]`, `details`, `[data-empty="faq"]`, `.help-cards`, `.quick` | Groups of questions with a live filter. `#/support?at=parents` scrolls to a group. |
| Contact | `.form-grid`, `[data-form="contact"]`, `#c-topic`, `.desks` | Form and desks. `#/contact?topic=press` preselects the desk. |
| Legal | `.legal`, `.prose` | Privacy and terms in one view; `#/privacy?at=terms` scrolls to the terms. |
| Footer | `.site-footer`, `.footer-band`, `.footer-brand`, `.footer-cols`, `.footer-social`, `.footer-base`, `.lang` | Red band with the brand, four to six link columns, social icons, the graphite base bar. |
| 404 | `data-view="404"`, `.notfound`, `.nf-mark`, `.explore-band.scallop-t`, `.shortcuts` | The floating mark, a short friendly title, one sentence, a red button, then a grey scalloped band with shortcut cards. |

## Routing and state

- Links that start with `#/` change the view; `?key=value` after the view name is passed to it (`#/games?platform=pc`, `#/signup?event=gardenbot`), and `?at=<id>` scrolls to an element inside the view.
- Plain `#id` links scroll inside the current view; when the id lives in another view, the router opens that view first (`#family` in the footer opens the plans).
- The `titles` map in the script sets the document title per view; update it when you add or rename views. Detail views light up their parent in the nav (`game` → games, `post` and `events` → news).
- Saved games and the theme live in the template's `store` wrapper under two keys; a real account would replace the saved list.
- In a framework project, replace the router with real routes and keep the same URLs where possible.
