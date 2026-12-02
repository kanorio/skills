# Pages and sections

Every view in `assets/template.html` is a `<div data-view="name">`, reached by `#/name` links. Views marked `data-over` start with a photo or ink band, and the header turns transparent over them. In a framework project each view becomes a real route.

## Recipes by kind of site

Pick the closest recipe. Keep the order of bands and their alternation (photo, white, ink, photo, grey, white, then the charcoal footer); drop bands the brief cannot fill. Header, footer, home, legal and 404 always ship.

| Site | Views (template name → what it becomes) | Home bands, in order |
|---|---|---|
| Membership or pass app (the template: gyms, pools, coworking, museums, car or bike sharing) | home, plans, how, sessions, journal, post, help, join, company, contact, legal, 404 | photo hero with the frame, trust row, ink band with the card fan and Card/Phone tabs, photo band with activity tabs, grey band with the phone, tiles, closing line with a pill |
| App or startup launch | plans → pricing, how → product tour, sessions → changelog or roadmap list, journal → blog, join → sign-up or waitlist, company → about and careers | hero frame showing the product's key number, trust row, ink band with phone and device tabs, photo band with use-case tabs, grey band with settings, tiles, closing line with a pill |
| Events, tickets or a venue | sessions → events with chips by night or genre, plans → ticket types, join → tickets or guest list, how → entry and refunds | night photo hero with the frame showing the next date and tickets left, trust row (capacity, years, artists), ink band with a ticket fan, photo band with tabs per room or stage, grey band with the phone ticket, tiles, closing line with a pill |
| Club, studio or class schedule | sessions → timetable, plans → memberships and packs, how → first visit, company → teachers | hero with the frame showing today's next class, trust row, ink band with the member card, photo band with tabs per class type, grey band with booking settings, tiles, closing line with a pill |
| Travel, rentals or experiences | sessions → departures or stays, plans → packages, journal → guides, join → enquiry or booking | landscape hero with the frame showing nights and price from, trust row, ink band with a boarding-pass style card, photo band with tabs per destination, grey band with the trip in a phone, tiles, closing line with a pill |
| Product or service with plans | plans → pricing, how → features, help → support | hero with the frame showing the result the product gives, trust row, ink band with the product mockup, grey band with the phone, tiles, closing line |

Money products (savings, investing, lending, insurance, crypto) need regulated wording that this skill does not provide: if the user asks for one, keep the design, make no claims about returns, rates or safety, and leave every legal statement as a marked placeholder for the owner and their adviser.

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Header | `.site-header`, `.hdr`, `.logo`, `.nav`, `.hdr-end`, `#theme-toggle`, `.hdr-link`, `#menu-btn`, `#menu`, `.menu-lead`, `details.menu-group`, `.menu-end` | Wordmark, at most five links, the theme toggle, one text link and one solid pill. Transparent over `[data-over]` views until the page scrolls (`.is-scrolled`). Below 1080px the links collapse into `#menu`: a full-screen deep blue overlay with a "Discover" link, groups that open with a down arrow, and two pills centred at the bottom; the page behind it stops scrolling (`.menu-open`). On the 404 view (`.bare`) only the wordmark shows. |
| Photo hero (home) | `.scene.hero.under-hdr`, `.bgimg`, `.hero-grid`, `.hero-copy`, `.frame` | One `.bgimg` photograph; `.display` H1 across the top (the only display headline on the site); lead and one `.btn-ink` in `.hero-copy`; the `.frame` in the middle column with `.lab`, `.fig`, `.chip-w`, `.acts` and `.strip`. Below 1100px everything stacks and the frame is cut by the bottom edge. |
| Inner hero | `.band.band-ink.dark.under-hdr.phero` > `.phero-grid`, or `.scene.photo-hero.under-hdr` | Split: `.eyebrow`, `.h1`, lead and one pill on the left, a `.fan`, phone or product on the right, on ink or white. Photo: a darker photograph with the eyebrow, H1 and lead low on the left. Both need `data-over` on the view. |
| Trust row | `.trust-row` > `ul.trust` | Three or four short lines with a line icon each, directly under the home hero. Real facts only. |
| Ink showcase | `.band.band-ink.dark.center.showcase`, `.mock`, `.stack`, `.fan`, `.phone`, `.tabs[data-tabs]` | H2, lead, one solid pill, then a `.mock` of fixed height whose `.stack` holds the panes; the product fills 60 to 70 percent of the width and is cut by the band's bottom edge, and the tabs sit over it. `.tight` for a single card (the how hero). |
| Photo band with tabs | `.scene.scene-band.center#<id>`, `.bgimg[data-pane]`, `.frame` > `.stack` > `.body[data-pane]`, `.tabs[data-tabs="<id>"]` | Up to four photographs, one per tab; each tab also swaps the frame's label, figure and pill. Keep all photographs the same light and crop. |
| Grey band | `.band.band-mist`, `.split`, `.split-copy`, `.phone` | H2, lead, a solid pill and a `.more` link on one side; a phone with `.rows`, `.switch`es and a `.scr-btn` on the other. |
| Tiles | `.tiles`, `.tile`, `.tile-ui` | Three tiles, each with a small product UI, an H3 and one sentence. The same grid holds numbered steps in the how view. |
| Giant figure | `.band.band-glow.center.keep`, `.eyebrow.muted`, `.hl`, `.mega` > `small` | A muted eyebrow, an H2 with one accent phrase, the figure with a small line above it, and a muted footnote. One per site. |
| Phone dock | `.dock[data-capture-hide]` inside a view | Below 720px a dark bar fixed to the bottom with one white pill; the script adds `.dock-on` so the footer leaves room. Use it on the plans or booking view only. |
| Closing line | `.sec.center` | One H2 and one solid pill on white before the footer. |
| Plans | `.phero`, `.tabs[data-tabs="plan-list"]`, `#plan-list`, `.plan`, `.plan-art`, `.plan-body`, `.stack-inline [data-pane]`, `#compare`, `.cmp-wrap`, `.compare`, `.grp`, `.dock` | Ink split hero with the card fan, three equal plan cards with the card in each finish, then "Plans at a glance": one grey column per plan with name, price and pill, grouped rows with icons, ticks in the text color with `aria-label`. Every price and period that changes with the billing tabs has a `data-pane` per value. |
| How | `.eyebrow`, `#how-pass[data-tone]`, `button[data-tone]`, `ol.tiles`, `.band-glow` | Ink hero with the eyebrow, H1, the card and colour tabs; three numbered steps under a centred H2 and small pill; the giant figure band; a grey split with a booking phone. |
| Sessions | `[data-chips="sessions"]`, `#session-q`, `#session-count`, `#session-list li.session[data-kind]`, `[data-seat]`, `#book`, `#b-session` | Centred H1 and lead, then chips and search. `data-kind` is space-separated (`swim night`). Each "Book a place" sets `#b-session` to its `data-seat` and scrolls to the form. Keep the cards and the select options in sync. `#/sessions?kind=night` preselects a chip. |
| Journal | `.photo-hero`, `[data-chips="posts"]`, `#post-count`, `#post-list li.post-card[data-topic]`, `.pc-body` | Photo hero with an eyebrow, then a centred "Latest stories" H2 with chips. Grey cards, the first two wide. Every card links to `#/post?p=<id>`, and every id needs an entry in `POSTS` in the script. `#/journal?topic=guides` preselects a chip. |
| Post | `[data-view="post"]`, `.post-fig`, `#post-img`, `.post-title`, `[data-p="title|meta|body"]`, `.share`, `[data-copy]`, `#post-more`, `#post-more-list` | A wide picture first (up to 1250px, square corners), then a small 600 title, the meta line, the body in a 768px column, a share row and "More from the journal" (three cards built from `POSTS`). The markup shows the first story without JavaScript. |
| Help | `.help-head`, `#faq-q`, `.topics`, `.faq-group[id]`, `details.qa`, `[data-empty="faq"]` | Centred H1, lead and a wide grey search field, three topic cards linking to `#/help?at=<group id>`, then the groups of two to four questions. Search opens matches and hides empty groups. |
| Join | `.join`, `.join-scene`, `#join-pass`, `#join-name`, `#join-tier`, `#join-price`, `[data-form="signup"]`, `PRICES` | The card in the frame follows the name and the plan as the visitor types. `#/join?plan=unlimited` preselects the plan. |
| Company | `.scene.photo-hero.under-hdr`, `.kpis`, `.story`, `#roles`, `.roles` | Photo hero with an eyebrow and the founding line, an ink band with four figure tiles and a split statement, dated story columns, and role rows that link to `#/contact?topic=careers`. `#/company?at=roles` scrolls to the roles. |
| Contact | `.routes`, `[data-form="contact"]`, `#c-topic`, `#c-msg`, `#c-msg-count` | Three routes with icons and a form; `#/contact?topic=venue` preselects the topic. |
| Legal | `[data-view="legal"]`, `.legal-body` | Plain-language sections. Replace with the owner's real policy. |
| Footer | `.site-footer`, `.foot-plans`, `.plan-strip`, `.foot`, `.foot-bar`, `.foot-legal`, `.fine` | Charcoal in both themes: "Choose your pass" with three black plan cards (name, price, one line, arrow) linking to `#/join?plan=<id>`, four link columns, the wordmark bar with the language and currency, legal links and fine print. |
| 404 | `data-view="404"`, `.notfound`, `.nf-icon`, `.nf-title`, `.bare` | Only the wordmark in the header, a line icon, a small H1, one muted line and a solid pill home; the footer drops its plan cards. |

## Routing and state

- Links that start with `#/` change the view; `?key=value` after the view name is passed to it: `#/post?p=sea-pool`, `#/sessions?kind=climb`, `#/journal?topic=venues`, `#/join?plan=plus`, `#/contact?topic=careers`, `#/company?at=roles`.
- `?at=<id>` scrolls to that element inside the view.
- The `titles` map in the script sets the document title per view; the post uses its own title. Update both when you add or rename views, and keep every `.nav` link inside one of the `#menu` groups.
- Add `data-over` to a view only if its first section is a `.scene` or a `.dark` band with `.under-hdr` (home, plans, how, journal and company in the template).
- The theme choice is stored with the template's `store` wrapper (`tidepass-theme`); rename the key with the brand.
- In a framework project, replace the router with real routes (`/journal/[slug]`, `/plans`), keep the same URLs where possible, and move `POSTS`, `PRICES`, sessions, plans and roles into typed data.
