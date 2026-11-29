# Pages and sections

Every view in `assets/template.html` is a `<section data-view="name">`, reached by `#/name` links. In a framework project each view becomes a real route.

## Recipes by kind of site

Pick the closest recipe. Keep the order; drop rows the brief cannot fill. Every list and content page opens with the photo hero and the page name.

| Site | Views | Home sections, in order |
|---|---|---|
| Architecture practice (the template) | home, projects, project (one per project), expertise, practice, people, news, article, careers, contact, legal, 404 | hero, opening split, Video band, news carousel, expertise grid, practice band with a watch thumbnail, research panel, sustainability band |
| Interior design studio | home, projects (as interiors; types: homes, hotels, workplaces, retail), project, expertise (as services), practice (as studio), people, news (as journal), contact, legal, 404 | hero, opening split, Video band (a walk through one room), journal carousel, services grid, studio band |
| Landscape or urban design office | home, projects (types: parks, streets, waterfronts, masterplans), project, expertise, practice, news, contact, legal, 404 | hero (an aerial), opening split, carousel, expertise grid, approach band |
| Builder, engineer or fabricator | home, projects (stages: on site, completed), project (key facts: client, value band, duration), expertise (as capabilities), practice (as company, with safety and accreditations the user supplies), careers, contact, legal, 404 | hero, opening split, Video band (the site from first pile to topping out), news, capabilities grid, careers band |
| Furniture, lighting or object studio | home, projects (as objects; types by family), project (key facts: material, dimensions, edition), practice, news, contact (as trade enquiries and stockists), legal, 404 | hero (one object in a dark room), opening split, Video band, new pieces carousel, families grid |
| Exhibition, set or spatial design studio | home, projects (types: museums, festivals, brands, stages), project, expertise, people, news, careers, contact, legal, 404 | hero, opening split, Video band, carousel, expertise grid, practice band |

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Header | `.site-header`, `.bar`, `.mark`, `.nav`, `.tools`, `.rule`, `#search-open`, `#theme-toggle`, `#menu-open` | Up to seven short links. `fitNav()` adds `.compact` when they do not fit. The router adds `.over` on views listed in `overHero`; `.solid` once the page scrolls 24px; `.tuck` while scrolling down past 400px. |
| Menu | `dialog#menu.menu`, `.menu-links` (numbered `<small>`), `.menu-foot` | Same links as the header. |
| Search | `dialog#search.search`, `#q`, `#results` | `buildIndex()` reads `#pcards`, `#disciplines` and the news cards. Enter opens the first result. |
| Home hero | `.hero.drift#hero`, `.hero-foot`, `.giant > span`, `#hero-pause.frost` | One short phrase that wraps naturally into one or two wide lines (one `span` per word only staggers the rise). The drift stops with the pause button and with reduced motion. |
| Page hero | `.hero.hero-sub`, `.giant` | Every list and content page: one picture, the page name in one or two words. |
| Split | `.split` with `.label` or `h2.h2s` on the left; `.statement.patina`, or `h2` + `.lede`, on the right | Opens every section. Inside `.section`, the element after a split gets the top margin. |
| Video band | `figure.film.ambient[data-ambient]`, `.frame` (first has `.on`), `.film-tag`, `.amb-pause` | Two to four stills, changing every 7 seconds while on screen. Wrap it in `.vband` and add a `.thumb[data-watch]` to inset a watch thumbnail at its bottom left. |
| Watch thumbnail | `a.thumb[data-watch]` (`.wide` for a 21:9 picture with the disc at the right), `.watch.frost` | Opens `#player`. Its `href` is the fallback without JavaScript. |
| Player | `dialog#player`, `figure.film[data-film]`, `.frame` with `data-cap`, `.film-ui`, `.film-play`, `.seg`, `.film-cap`, `#player-close` | One film for the site; chapter lines fill and advance, the film stops at the end. |
| News carousel | `.news [data-carousel][data-align="center"]`, `.news-track`, `.slide`, `.slide-meta`, `.tag`, `.carousel-nav`, `.round.prev`, `.round.next`, `.count b` | Three to eight slides, each with its own `NN / NN`. |
| Expertise grid | `ul.xgrid#disciplines` in the expertise view; home has `ul.xgrid[data-clone="disciplines"]` | Write the cells once; home copies them. Four, eight or twelve cells. Pictures are decorative (`alt=""`). |
| Photo band | `.photo-band.on-photo`, `img.bg`, `.band-grid` (`.flip-cols` swaps sides), `.thumb` | Label high, heading low, one or two buttons, a thumbnail. |
| Panel | `.panel` (`.flip-cols`), `.panel-copy`, `.media` | Label at the top, heading and text low, one button. |
| Filters | `.filters[data-filters="key"]`, `.select > select[data-key]`, `.dsearch > input[data-key="q"]`, `.filter-meta`, `.clear[data-reset]`, `.count[data-count]`, `.empty[data-empty]`, `.show-more[data-more]` | Each `data-key` matches a `data-*` on the items (`q` searches their text). The list is `[data-list="key"]` with `data-limit` for "Show more" and `data-items` when items are nested. |
| Cards | `ul.cards[data-list]`, `li.card` (`.big`, `.wide`) with `data-*`, `.pic`, `.ctitle`, `.cdesc`, `.tags > .pill` | Projects: `data-id`, `data-type`, `data-stage`, `data-place`. News: `data-cat`. Keep `.big` first; one `.wide` further down. |
| Project | `.dhero`, `#p-img`, `#p-panel` (`--t1`, `--t2` hues), `#p-name`, `#p-summary`, `#p-place`, `#p-years`, `#p-client`, `[data-share]`, `.slider` (`#p-s1`–`#p-s3`), `#p-h2`, `#p-text`, `.pair` (`#p-g1`, `#p-g2`), `.quote`, `.thumb.wide`, `.fpanels` (`#fp-facts`, `#fp-team`, `#fp-credits`), `.factbar[data-capture-hide]` | `#/project?p=<id>` fills the view from the card and `PROJECTS[id]`; pictures are copied from cards, so no picture path lives in the script. |
| Factbar | `.factbar` buttons with `aria-controls` → `.fpanel` | Fixed at the bottom of the project view only; one panel open at a time; Escape or a click elsewhere closes it. Without JavaScript the panels show as normal sections. |
| Slider | `.slider[data-carousel][data-align="start"]`, `.track`, `figure.slide`, `.credit`, `.round.next.frost`, `.dots button` | Two to eight pictures. |
| Quote | `figure.quote`, `blockquote`, `figcaption` | The user's own words or a press quote they supply, with the source. |
| Pair | `.pair`, `.small`, `.big` (`.on-photo` with `.over-card`) | A small upright picture offset low, a large one to its right. |
| Expertise | `.hero-sub`, split, `#disciplines`, `.quote`, typologies split + `.xgrid` | Typology cells link to `#/projects?type=…`. |
| Practice | `.hero-sub`, opening split, `.vband`, `.pair` with `.over-card`, `.quote#research`, `.text-col#approach` with `.cols3`, `.panel#story` with `.timeline`, careers `.photo-band` | |
| People | `.hero-sub`, `.filters[data-filters="people"]` (search, titles, office), `[data-list="people"][data-items=".person"]`, `.pgroup > h2 + ul.people > li.person[data-role][data-studio]`, `.portrait`, `.who` | Groups with no visible person hide. Put the user's black-and-white portraits inside `.portrait` as `<img>`; the silhouette is a placeholder. |
| News | `.hero-sub`, split, `.filters[data-filters="news"]`, `ul.cards[data-list="news"]` | The first card is `.big`. `?cat=` preselects. |
| Article | `.dhero` (no tint), `.dmeta`, `[data-share]`, `.text-col > .prose`, `.pair`, `.slider`, related `.pair` with `.over-card` | Text always starts at the left third; no patina statement. |
| Careers | `.hero-sub`, opening split, `.filters[data-filters="roles"]`, `.roles[data-list="roles"] > details.role[data-studio]`, `#apply`, `form[data-form="application"]` | Each role's button links to `#/careers?role=<value>&at=apply`, which preselects `#a-role`. |
| Contact | `.hero-sub`, split with `form[data-form="enquiry"]`, `#studios` (`.studios > .studio`), `.contacts` | `?topic=` and `?studio=` preselect. |
| Crumbs | `nav#crumbs` | Filled by the router from `titles` and `section`; hidden on home and 404. |
| Footer | `.site-footer.on-photo`, `.foot-card` (picture in its CSS background), `.foot-top`, `.foot-links`, `.foot-note`, `.foot-base` | |
| Legal, 404 | `data-view="legal"`, `data-view="404"`, `.lost` | |

## Forms

- Every field with a rule has `aria-describedby` pointing at its `.err` span; custom messages live in `data-value-missing`, `data-type-mismatch` and `data-too-short`. A `.counter[data-counter="<id>"]` follows a field with `maxlength`.
- The submit button's `click` runs validation (a sandbox without `allow-forms` never fires `submit`); Enter clicks it too.
- `[data-echo="name"]` in a success panel repeats that field (a select repeats its visible text).

## Routing and state

- Links that start with `#/` change the view; `?key=value` after the view name is passed to it (`#/project?p=kelso-arena`, `#/projects?type=cultural&stage=built`, `#/people?studio=halvik`, `#/contact?topic=press&studio=avenmoor`).
- `at=<id>` scrolls to that section after the view opens; plain `#id` links scroll inside the current view.
- The `titles` map sets the document title and the last crumb per view (the project view uses the project name), `section` keeps the right header link marked and adds the parent crumb on child views (`project` under `projects`, `article` under `news`), and `overHero` lists the views whose header sits clear on a picture. Update all three when you add or rename views.
- `PROJECTS` holds what a card does not show: `client`, `area`, `years`, `tint` (two hues for the panel), `gallery` (two other project ids), `heading` and `text`.
- In a framework project, replace the router with real routes (one per project and article), keep the same URLs where possible, and turn `at` into ordinary fragment links.
