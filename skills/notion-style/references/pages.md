# Pages and sections

Every view in `assets/template.html` is a `<div data-view="name">`, reached by `#/name` links. In a framework project each view becomes a real route.

## Recipes by kind of site

Pick the closest recipe. Keep the order; drop rows the brief cannot fill.

| Site | Views | Home sections, in order |
|---|---|---|
| Online school or courses (the template) | home, courses, course, teams, stories, story, journal, post, changelog, pricing, about, signup, privacy, terms, 404 | center hero, framed product view, logo row, section head with tabs and framed views, section head with three gray cards, pull quote, course covers, quote cards, letter panel, questions and answers, closing band |
| Software product or app | home, teams (as a feature page), stories, story, journal (as blog), post, changelog, pricing, signup, about, privacy, terms, 404 | center hero, framed product view, logo row, tabs with framed views, gray feature cards, pull quote, quote cards, questions and answers, closing band |
| Newsletter or writer | home, journal, post, about, signup, privacy, 404 | center hero with the letter form in place of the buttons, three post covers, pull quote, questions and answers |
| Template or resource library | home, courses (as the library), course (as one item), journal, post, pricing, signup, 404 | center hero, library panels, topic tiles, cover cards, closing band |
| Small shop | home, courses (as shop), course (as product), pricing (remove or use for bundles), about, privacy, terms, 404 | center hero, cover cards as products, gray cards (shipping, returns, care), quote cards, letter panel, questions and answers |

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Header | `.site-header`, `.header-inner`, `.nav-left`, `.brand-mark`, `.nav-right`, `.dd`, `.dd-btn`, `.dd-panel`, `#theme-toggle`, `#menu-open` | Three to four links on the left, the mark alone in the middle, Pricing, one quiet link, the toggle and one small blue button on the right. Below 960px the links move into `#menu`. |
| Mobile menu | `dialog.menu`, `.menu-links`, `.menu-actions` | Full screen. Big 28px bold links, the primary and a gray button stacked at the bottom. |
| Center hero | `.hero-center`, `.display`, `.lead`, `.btn-row`, `.hero-note` | One display headline, one lead, a blue and a pale blue button, an optional note. Follow it with a framed view. |
| Split hero | `.hero-split` | Eyebrow, display headline, lead, two buttons on the left; a large drawing on the right. |
| Framed view | `.frame` + `.tone-*`, `.app`, `.app-bar`, `.app-body`, `.app-side`, `.page`, `.page-title`, `.props`, `.dtag`, `.callout`, `.todo`, `.line`, `.peek` | A white app window in a pastel panel, cropped at the bottom (add `.pad-all` to show the whole window). Fill it with the product's own objects and words. Mark it `aria-hidden` and describe it in the text. |
| Logo row | `.logos-label`, `.logos` (`.inline` for a left-aligned small row) | Four to six names set as type. Only names the user confirms. |
| Section head | `.head-art` with `.link-more`, `.head-row` with `.link-all` | Product sections: H2, one muted line and a blue "Learn more" link on the left, a small drawing on the right. List sections: H2 on the left, a bold ink "see all" link with a filled circle arrow on the right. |
| Tabs | `.tabs`, `.tab[role=tab]`, `[role=tabpanel][data-panel]` | Four gray cards that switch the framed view below. Use `.tab-static` for the same look without switching. |
| Gray cards | `.grid-2`, `.grid-3`, `.gcard`, `.gcard .mini` | A blue or red icon, a 18px title, one muted sentence, an optional small white inset. |
| Stat cards | `.stat` | A big bold number and a 12px label. Real numbers only. |
| Quotes | `.pull` (centered serif) and `.qcard` (gray card) | Organisation as bold type, the words in the serif, the name and role small. Only quotes the user is allowed to publish. |
| Cover cards | `.ccards`, `.ccard`, `.cover` + `.tone-*` (`.doc-cover` with `.mini-page` for library items), `.ccard-row`, `.face` | Cover on top, then a drawn avatar, the title, a muted line and a price or plan on the right. No box. Library items show a white page preview on a pale tone; posts and stories show a drawing. |
| Letter panel | `.panel.blue.letter`, `[data-form="newsletter"]`, `[data-success="newsletter"]` | Pale blue panel, a short title, an email field and a button, a drawing. |
| Questions and answers | `.faq-wrap`, `.faq`, `details`, `summary` | Left aligned, three to six questions, plus icon on the right. |
| Closing band | `.band` | Full-width gray, one headline, one or two buttons. |
| Library | `.subnav`, `.search`, `.panels`, `.panel`, `.tiles`, `.tile[data-topic-filter]`, `[data-course]`, `[data-empty]` | Sub-navigation and search, big gray panels with drawings, topic tiles that filter, featured cover cards, an empty message. |
| Course or item page | `.detail-head`, `.detail-grid`, `.preview`, `.aside-notes`, `.pills`, `.curriculum`, `.lessons` | Title and author on the left with an outline and an ink button on the right; a big preview on the left and notes on the right; toggles of lessons; "More like this". |
| Stories | `.featured-story`, `.filters`, `.pill[data-story-filter]`, `.story-grid`, `.scard`, `[data-group]` | Center hero with a logo row, a split featured card, filter pills, a grid that mixes story cards, quote cards and stat cards. |
| One story | `.story-hero`, `.story-body`, `.read`, `.facts` | Pale panel with the title on the left, a drawing on a tone on the right; sans subheads with serif text; people and facts in a sticky side column; a pull quote; a framed view. |
| Journal | `.blog`, `.blog-side`, `.topics`, `[data-post-filter]`, `.posts`, `.post-card`, `[data-pager]` | A sticky side column with the title, a sentence and topics; two columns of cover cards; page buttons. |
| Article | `.post-wrap`, `.back-link`, `.post-meta`, `.post-head`, `.post-cover`, `.share`, `.article` | Back link in the margin, a "Published … in …" line, H1, drawn byline, a wide cover, serif text in 700px, share row, letter panel, two more posts. |
| What's new | `.release`, `time`, `.arrows` | Date column on the left; H2, lead, arrow list, a framed view and smaller H3 notes on the right. |
| Pricing | `.billing`, `[data-billing]`, `.groups`, `.group`, `.plans`, `.plan`, `.badge`, `[data-monthly]`, `[data-yearly]`, `.compare` | Left headline with a small logo row, the billing pill, two plan groups (white and gray) with two plans each, a quote, the comparison table with a sticky head, questions and answers. Only the recommended plan has a solid ink button; the rest are gray or white. `?plan=` highlights a plan. |
| About and contact | `.about-row`, `.ask`, `[data-form="contact"]` | Muted eyebrow and H1, drawings and text alternating, then a question headline with the form on the left and a big drawing on the right. `?topic=` preselects the topic and scrolls to the form. |
| Sign up | `.auth`, `.auth-card`, `.tip`, `[data-form="signup"]`, `?mode=login` | One centered card on a pale backdrop: mark, two-line title, email, a gray tip, a full-width blue button, small print. |
| Footer | `.site-footer`, `.footer-grid`, `.footer-brand`, `.footer-bottom` | Mark and wordmark with a serif line, four link columns, the legal line and a "Back to top" pill. |
| 404 | `data-view="404"`, `.notfound` | A drawing, one friendly H1, one sentence, two buttons. |

## Routing and state

- Links that start with `#/` change the view; `?key=value` after the view name is passed to it (`#/pricing?plan=writer`, `#/about?topic=studio`, `#/courses?q=essay`, `#/signup?mode=login`, `#/?to=letter` scrolls to a section).
- Plain `#id` links scroll inside the current view.
- The `titles` map in the script sets the document title per view; update it when you add or rename views.
- Cards on home and "More like this" are cloned from the library and the journal, so edit the cards in one place.
- In a framework project, replace the router with real routes and keep the same URLs where possible.
