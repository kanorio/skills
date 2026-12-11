# Pages

The template is a professional network for hospitality work (roles, venues, people, notes, classes, plans and a hiring service). The same views serve any two-sided platform or membership service: a talent marketplace, a course platform, a trade association, a freelance directory, a volunteer network or a B2B service with a product side and a marketing side. Change the nouns (roles, venues, classes) and keep the components.

Every view is a `<section data-view="…">` behind the hash router. Product views (`roles`, `role`, `venue`, `profile`, `topics`, `article`, `help`) use the icon-tab header; marketing views (`classes`, `plans`, `hire`, `contact`, `about`) use the sub-brand header with text links (`SURFACE` in the script); `join` and `signin` use a bare header.

## Recipes

| Site | Views, in order of importance |
|---|---|
| Talent or job marketplace | home, roles (search results), role, venue (organisation page), profile, plans, hire, help, join, signin |
| Course or learning platform | classes (landing), home, topics, article, profile (instructor), plans, join, help |
| Professional community or association | home, topics, article, profile, venue (member organisation), about, plans, join |
| B2B service with a self-serve product | hire (solution page), plans, contact, help, about, home |
| Directory of people or businesses | roles (as the list), venue, profile, topics, help |

Header, footer, home, join, signin, legal and 404 always ship.

## Section anatomy

### Header (`.top`)
Logo mark and lowercase wordmark; `#subbrand` after a divider on marketing views; `#top-search` with two fields (what, where); `.tabs` of five icon links with 12px labels; `.mnav` text links and a small outlined pill on marketing views; `.top-actions` with `#theme-toggle`, "Join now" (text button) and "Sign in" (outlined pill); `#menu-btn` opens the `#sheet` dialog under 820px. `#utility` is the dark bar shown on `hire` and `contact`.

### Home (`home`)
1. `.home-hero`: light 48px headline, a full-width primary pill and a quiet pill (400px max), the fine print; a flat illustration on the right.
2. `.home-row` ×3: a 30px headline (with an optional muted line) on the left and outlined topic pills on the right that deep-link into the list view.
3. `.band-sand.center`: a brick-coloured one-line pitch with one outlined pill.
4. `.who`: brick headline, three white `.who-card`s with a spot illustration, and a circle-cropped photograph.
5. `.strip`: a light headline, one primary pill, then a full-width illustration on the sky band.

### Search results (`roles`)
`.filters`: outlined filter pills (`#f-date`, `#f-type` selects; `[data-toggle]` buttons that fill green when on; `[data-clear]`), plus a help link. `.roles-grid` is one card split in two: `.roles-list` (alert switch, `#count` as a small H1, `#role-list` of `.ri` rows, `#role-empty`) and the sticky `#detail` panel. On wide screens a row click fills the panel; on phones the row opens the `role` view. Each row carries `data-id`, `data-type`, `data-days`, `data-apps`, `data-profile`, `data-trial` for the filters; details live in `ROLES`.

### Detail (`role`)
`.two` grid: main stack of cards (header card with logo, title, meta, faces, Apply and Save, the `.reserve` membership card and a `.facts` grid; a prose card; an "About the venue" card) and the `.rail` (similar items rendered into `#similar`, plus a static list). `#subhead` slides in under the header when `#role-title` leaves the screen.

### Organisation page (`venue`) and person page (`profile`)
`.page-card`: `.cover` (photo, or `.cover-art` lines for people), an overlapping square logo (`.logo-l`) or circle portrait (`.av-xl`), name, headline, meta, `.faces`, actions, and for organisations `.ptabs` controlling `#vt-over`, `#vt-roles`, `#vt-life`. Then About with a `.dl` facts list, locations, people, posts (`.post`); for people: About, Experience (`.exp`), Skills pills, certificates. The rail lists related pages with small Follow pills.

### Topic hub (`topics`) and topic page (`article`)
Hub: centred H1 and outlined pills, a `.grid4` of picked tiles, a `.grid5` of topic tiles. Topic page: breadcrumb, title card with `.summary`, member `.post` cards, and a rail of `.link-list` and pills.

### Learning landing (`classes`)
`.hero-sand` with `.hero-split` and `.bleed-circle`; `.feature` with a `.mock`; `.figures` band (four numbers); `.ctabs` filtering `#courses` (a scroll-snap carousel with `[data-scroll]` arrows); a navy band of `.pill-band`s; a second `.feature` on sand with an illustration; `#quotes` story slides with `[data-slide]` arrows; `.logos`; `.cols3` link lists.

### Plans (`plans`)
`.plans-hero` (display title, two pills, fine print, `.photo-r`); `.big-h2` and `.compare` (two columns: `.screen` mock, H3 with a bold word, a gold `.rule`, check list, `.price`, outlined pill); `.faq` of `<details>`; `.band-umber` closing call to action. Mini footer.

### Solution page (`hire`) and sales contact (`contact`)
`.hire-hero` (rounded photo left, eyebrow, display title, one pill); `.jump` links to `#shift-board` and `#team-finder`; sand band with `.product` blocks (`.frame` with a dark `.label` around a `.mock`); `.stat` card on the sky band; `.say` quote with a photo; `.res` resource cards; navy `.navy-cards`; the floating `#chat` panel. `contact` pairs numbered next steps with the `data-form="contact"` card.

### Help (`help`), about (`about`), join, sign in, legal, 404
Help: navy `.help-head` with `#help-search` (select plus field, filters `#articles` live), shortcuts, `.topics6`, suggested articles (each `li` may carry an `id` for `?at=` deep links), and a rail with a sign-in card. About: `.about-hero` with the line network, `.vm` statements, `.about-cards` with spot illustrations. Join and sign in: `.auth` card forms with show-password buttons and success panels. Legal: plain headings with `#privacy` and `#cookies`. 404: one line and a pill home.

## Deep links

`#/roles?q=&where=` sets the search, `#/role?id=<key in ROLES>`, `#/contact?topic=hire|post|classes|other`, `#/plans?at=compare` jumps to the comparison, `#/join?plan=cooks|venues` changes the heading, `#/help?q=` searches, and any view accepts `?at=<id>` to scroll to a section.
