# Pages and sections

Every view in `assets/template.html` is a `<div data-view="name">`, reached by `#/name` links (with optional parameters: `#/platform?tab=risk`, `#/demo?topic=sourcing`, `#/customers?ind=food`, `#/events?ev=summit`, `#/resources?find=1`). A link like `#/platform#pl-ed` opens the view and scrolls to a section. In a framework project each view becomes a real route and each story, resource, module and event gets its own page.

## Recipes by kind of site

Pick the closest recipe. Keep the order; drop rows the brief cannot fill.

| Site | Views | Home sections, in order |
|---|---|---|
| B2B software or SaaS (the template) | home, platform, industries, customers, story, resources, article, events, event, company, demo, trial, legal, 404 | home band with the product window, story carousel, assistant split, function cards, feature boxes, soft banner, tiles, news, ask band |
| Consultancy or system integrator | home, platform (as services: tabs per practice, "Ways to work with us" columns instead of prices), industries, customers (projects), story, resources (insights), events, company, demo (as contact), legal, 404 | band with a project-plan window (milestones, owners, status), story carousel, services as function cards, feature boxes, news, ask band |
| Enterprise or managed services | home, platform (service lines and service levels), customers, story, company, demo (as contact), legal, 404 | band with a service-status window (tickets, uptime, next visit), function cards, feature boxes with a status table, tiles |
| Product launch or single tool | home, platform (features and plans), trial, demo, legal, 404 | band, assistant split, function cards, feature boxes, ask band |
| Training or certification provider | home, platform (programmes in tabs, plans as packages), events, event, resources, company, demo, legal, 404 | band with a learning-plan window, function cards, news, tiles |
| Conference or summit by a company | home, event, events, resources (talks), company, legal, 404 | band with an agenda window, series block, event cards, registration form |

## Band colors

One hue per inner page, repeated in that page's figures and banner (story figures use the violet-to-blue gradient): platform `b-mango`, customers `b-deep`, resources `b-teal`, events and event `b-night`, company `b` (blue), industries, article, demo, trial and legal `b-pale`. Change the hues to suit the brand, but keep one per page and keep them solid.

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Header | `.hd`, `.hd-in`, `#menu-open`, `.brand`, `.nav`, `#mega-btn`, `#mega` (`.mega-in`), `.hd-act`, `.hd-link`, `#theme-toggle`, `#menu` (`<dialog class="sheet">`) | Grey bar, not sticky. Brand, the Platform button for the mega menu, up to five links, a text link, search and theme icons. Under 1080px the menu button moves to the right end and opens the full-width dialog (`.sheet-search` with `#m-q`, chevron rows, `.sheet-cta`); never wrap. |
| Sub-navigation | `.subnav`, `.sub-in`, `.sub-id` (`.crumbs` and `<b>`), `.sub-links` (`aria-current="true"`), `.btn-primary.btn-sm` | Sticky on every inner view except the story, article, event and form pages. Links point at the view's section IDs. On phones `.sub-cur` names the current section and `.sub-toggle` opens the links as a list. |
| Home band | `.hero`, `.hero-in`, `.display`, `.lead`, `.btn-light`, `.app[role=img]` | Centered headline, one line, one button, the product window. On phones the band turns light, and `#hero-ask` with one `.hero-prompts` button replaces the button. |
| Product window | `.app`, `.app-win`, `.app-rail` (`.on`), `.app-main`, `.ui-bar`, `.ui-time`, `.bubble`, `.ui-msg`, `.ui-res`, `.ui-btn`, `.ui-input`, `.app-side`, `.sup`, `.steps-ui`, `.note`, `.av-float` | One task from request to approval. Rewrite it for the brief's own product or service. |
| Product band | `.band.has-shot`, `.shot[role=img]`, `.shot-bar`, `.kpis`, `.shot-row`, `.shot-card`, `.bars` | The product page's band: a wide screen drawn in HTML that runs off the right and bottom edges; the brief's own figures. |
| Inner band | `.band` plus `.b-deep`, `.b-teal`, `.b-mango`, `.b-night` or `.b-pale`; `.band-in`, `.h1`, `.lead`, `.btn-row`, `.deck > .scene`; `.band.short` without a photo | H1, a line, two buttons; a framed photo with cards stacked behind. |
| Story carousel | `#car`, `.car-card#car-media`, `.car-txt`, `#car-co`, `#car-title`, `#car-text`, `.car-fig`, `.car-tabs[role=tablist]`, `.car-tab[data-co][data-tone][data-fig][data-unit][data-title][data-text]`, `#car-pause` | Three to six stories; the tab data fills the card. Advances every 7 seconds with a pause button; never with reduced motion. |
| Assistant split | `.meet`, `.hl`, `.ask-panel[role=img]`, `.ask-card`, `.ask-line`, `.ask-sug`, `.ask-note` | A headline with highlighted words, two buttons, a request box with three suggestions. |
| Function cards | `ul.fgrid[data-render=cards]`, `.fcard`, `.h-card`, `.scene`, `.mini`; `.edge` with `.star.s-edge` | Drawn from the first four `MODULES`. |
| Feature boxes | `.boxes`, `.box`, `.eyebrow.blue`, `.box-art[role=img]`, `.ui-t`, `.ui-row`, `.mini` | Two or three stacked boxes, each with one interface. |
| Tiles | `ul.g.g3 > li.tile`, `.scene`, `.blocks`, `.blocks.bl` | Frame, bold title, a line, a link. |
| News | `ul.news`, `.nw`, `.nw-dark` | One dark card and four grey cards. |
| Ask band | `.askband`, `#ask-form`, `#ask-q`, `#ask-send`, `.prompts`, `.prompt[data-q]` | The question goes to the demo form's message. |
| Banners | `.banner`, `.bn-deep`, `.bn-mint`, `.bn-soft` | One title, one line, one button. |
| Underlined tabs | `.tabs[role=tablist][data-render=tabs]`, `.tab`, `[data-render=panels]`, `.tpanel`, `.tp-art`, `.checks` | Drawn from `MODULES`; IDs `tab-<id>` and `pn-<id>`; `#/platform?tab=<id>` opens one. |
| Figures | `dl.figs` (mango), `.figs.v` (violet), `.figs.m` (magenta); `.cols3` | Three or six real figures with captions, or remove. |
| Plans | `.plans`, `.plan`, `.model`, `.meta`, `.price [data-m][data-y]`, `[data-per]`, `.terms`, `[data-bill]` | Two or three columns; the billing tabs swap prices. |
| FAQ | `.acc` with `<details>` | Four to eight questions. |
| Industries | `.tile` with `svg.nodes`, `.ind-grid`, `a.ind` | Use cases, then one link per industry to `#/customers?ind=<key>`. |
| Customers | `.feat`, `#c-q`, `#c-ind`, `#c-reg`, `#c-count`, `#c-list[data-render=stories]`, `#c-empty`, `#c-pager` | Drawn from `STORIES`, eight per page; search, two selects and page buttons. |
| Story | `.s-hero-band`, `.eyebrow.wide`, `.collage`, `.facts-row`, `.intro`, `.figs.v`, `.video`, `.ed`, `.hxx`, `.bigq`, `.next`, `.ns`, `.ns.deep` | Challenge, solution and result rows; quotes are placeholders until the customer approves them. |
| Resources | `.tabs[role=group]` with `button[data-type]`, `#r-q`, `#r-count`, `#r-list[data-render=posts]`, `#r-empty`, `form[data-form=newsletter]` | Drawn from `POSTS`; the newsletter sits in a mint banner. |
| Article | `.band.b-pale.short`, `.byline`, `.art-hero`, `.doc`, `.toc`, `.prose`, `.tbl-wrap .tbl`, `.callout` | Author, date, on-this-page list, table, quote, a closing callout. |
| Events | `.series`, `.h-ev`, `.dates`, `.evc`, `.evc-s`, `.meta-lines`, `.lnk-btn[data-ev]`, `#register`, `form[data-form=event]` | Register buttons pick the event in the form; `#/events?ev=<key>` does the same. |
| Event | `.evhd` (`.evhd-name`), `.dz` (night zone), `.opt-card`, `.dots` | The slim event bar replaces the site header and the floating button on this view; a dark page in both themes, linking back to the registration form. |
| Company | `.figs.m`, `.tile`, `.itile`, `.people[data-render=team]` | Drawn from `TEAM`; avatars cycle three gradients. |
| Demo (contact) | `.split2`, `form[data-form=contact]`, `#d-msg`, `#d-topic`, `.steps`, `.lines`, `.note-sm` | The message comes first; `#/demo?topic=<module id>` preselects the topic. |
| Trial (sign-up) | `.split2`, `form[data-form=signup]`, `.opts`, `.aside` with `.checks` | Email, name, company, team size, terms. |
| Forms | `form[data-form]`, `.form`, `.fld`, `.in`, `.pick`, `.err`, `.check`, `.opts`, `.opt`, `[data-success]`, `[data-again]` | Every validated field has `aria-describedby` pointing at its `.err`. |
| Feedback and footer | `.fb`, `[data-fb]`, `#fb-ok`, `.ft`, `.ft-grid`, `.ft-lines`, `.totop`, `.ft-bot`, `.ft-social` | Grey strip and grey footer on every view. The icon row under the copyright is optional: keep it only for channels the brand really runs, each with its own label, and never with other companies' logos. |
| Floating button | `a.fab` | Links to the contact view; hidden there and on the sign-up view by `[data-route]`. |
| 404 | `[data-view="404"]` | A star, H1, a line, two buttons. |
