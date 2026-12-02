# Pages and sections

Every view in `assets/template.html` is a `<div data-view="name">`, reached by `#/name` links. In a framework project each view becomes a real route. The router writes the view name to `<html data-page>`: `home` keeps the sky, every other view gets a blurple sky fading into black space, `post` and `patch-notes` get lavender paper (`html.paper`, or `html.night-read` when the reader picks night), `404` is white, and `join` hides the nav, the header tools and the footer.

## Recipes by kind of site

Pick the closest recipe. Keep the order; drop rows the brief cannot fill. Header, footer, home and 404 always ship.

| Site | Views | Home sections, in order |
|---|---|---|
| Indie game studio (the template) | home, games, game, events, blog, post, patch-notes, support, join, faq, about, contact, legal, 404 | hero, five frames (games, playtests, club, patch notes, platforms), marquee, devlog cards, coming up, finale |
| Community, fan club or online club | home, games (as a directory of groups or channels), events, blog, post, support (as membership), join, faq (with rules), about (as organisers), contact, legal, 404 | hero (club photo or art in the screen, next meetup card), frames for what members do, marquee, coming up, devlog as news, finale |
| Event, meetup series or tournament | home, events (as schedule), game (as one event page with tickets in the actions), support (as ticket tiers), join (as registration), faq, about, contact, legal, 404 | hero (date and venue card), frames for programme, venue, prizes and travel, marquee, coming up, finale |
| App, bot or tool for a community | home, games (as features or plugins), game (as one feature), patch-notes, support (as plans), join (as sign-up), faq, contact, legal, 404 | hero (product screenshot in the screen), frames with product cards, marquee, patch notes, finale |
| Creator, streamer or podcast | home, blog (as episodes or videos), post, events (as live dates), support (as supporter tiers), about, contact, legal, 404 | hero, frames for shows and community, marquee, latest episodes, coming up, finale |

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Header | `.site-header`, `.bar`, `.brand`, `.nav`, `.tools`, `#theme-toggle`, `#menu-open` | Mark and wordmark, up to six links, the toggle, one small button. After 40px of scroll `.is-scrolled` hides the links and turns brand and tools into white pills; below 1200px the links live in `#menu`. |
| Menu sheet | `dialog.sheet#menu`, `.sheet-head`, `#menu-close` | Solid blurple, full height (a side panel from 700px), hairline rows with chevrons, one white button at the bottom. Closes on a link, the close button, the backdrop and Escape. |
| Hero | `.hero`, `.hero-grid`, `.hero-copy`, `.hero-art`, `.screen`, `.hero-card.ui`, `.toy`, `.tw`, `.hero-actions` | H1 and lead left; tilted screen with key art right, one product card on its lower left corner, three or four toys around; two `.btn.lg` buttons centred under both columns. Phones: art first, everything centred, buttons stacked. |
| Frame rows | `.rows`, `.frame`, `.frame.flip`, `.frame.solo`, `.toy.peek`, `.media` + `.g-*`, `.media.pad`, `.frame-copy`, `.text-link` | Two to six frames, alternating `.flip`. Media holds an image (`.media.pad > img`, or `img.art` to fill) or a product card (`.ui`) or `.platforms`. One toy may peek over each frame. |
| Product card | `.ui`, `.ui-head`, `.live`, `.meter > i` (`--v`), `.stack .av`, `.cursor` | Head row, two to five list rows, an optional meter and avatar stack, an optional button that is a real link. Content is real site data: an event, a score board, a changelog, opening hours, a ticket. |
| Marquee | `.marquee`, `.marquee-track`, `.mq`, `.mark` | Three to five single words separated by the mark. The script clones `.mq` once for a seamless loop; `aria-hidden`. |
| Page head | `.clip > .wrap.page-head`, `.h1`, `.lead`, `.toy`, optional `.search` or `.switch` | Centred uppercase H1 (max 15ch), lead, then a search field or a switch when the page has one; one toy at each side (hidden below 700px). |
| Section head | `.sec-head`, `.h2`, `.text-link` | Uppercase title left, "All …" link right. |
| Directory | `.cards.srv-grid`, `.card.srv`, `.thumb`, `.ico` + `.g-*`, `.h3 a`, `.meta` with `.out`/`.early`/`.dev`/`.jam` | Tiles of 268px minimum, 16px apart. Banner, icon tile with a toy, title link covering the tile, one muted line, dotted facts with a coloured status dot. |
| Tabs and search | `.toolbar`, `.chips` with `button.chip[data-<attr>]`, `#g-q`, `[data-count]`, `[data-list]`, `[data-empty]`, `[data-reset]` | Tabs with `aria-pressed`, a live count, an empty state with a reset button. `makeFilter(name, attr, noun, searchInput)` wires any list; URL parameters `?status=`, `?type=`, `?topic=` preselect; the search narrows by the tile text. |
| Posts | `.cards.posts`, `.card.bare`, `.thumb`, `.cat`, `.h3 a`, `.meta` | Two columns of bare cards: a big rounded picture, a category, the title, the date. The devlog page opens with one featured post: `.media.wide-art` and a centred category, uppercase title, lead and button. |
| Home and related copies | `[data-clone="posts"]`, `[data-clone="events"]` | Empty containers the script fills with the first three cards or rows of `[data-list="posts"]` and `[data-list="events"]`, so each item is written once. Hidden without JavaScript (`.needs-js`); the full lists stay visible on their own pages. |
| Event rows | `.events`, `.event` (`data-type`), `.date` + `.g-*`, `.event-side`, `.seats .meter` | Date tile, title and meta, seats and one small button linking to `#/join?event=<id>`. |
| Closing panel | `.cta`, `.h2`, `.btn`, `.toy` | Gradient slab at the end of an inner page: uppercase title, one line, one white button, two toys on the corners (hidden on phones). |
| Finale | `.finale`, `.display`, `.lineup` | Two short uppercase sentences, one large button, five to seven toys standing on the footer. Home only. |
| Footer | `.site-footer`, `.footer-grid`, `.f-brand`, `.f-lang`, `.f-label`, `.socials`, `details.f-col`, `.footer-bottom`, `.giant` | Brand, a short line, a language select, "Follow along" with three icon links, four link columns with small muted heads (each a `details` the script opens on wide screens and folds on phones), legal line, the giant wordmark in pale lavender as wide as the page. The footer keeps its own night colours in both themes. |
| Game page | `[data-view="game"]`, `[data-gd]`, `[data-gd-status]`, `[data-gd-glow]`, `[data-gd-art]`, `[data-gd-shot]`, `[data-gd-about]`, `[data-gd-join]`, `[data-wish]`, `.specs`, `.shots` | Shows `?id=` from the `GAMES` map in the script; the static markup is the first game. Wishlist toggles are stored. |
| Article (paper) | `.media.wide-art`, `.read-head`, `.back`, `.cat`, `.byline`, `.prose`, `blockquote`, `figure`, `.byline.end`, `[data-copy]` | A wide rounded art panel, then a centred head: back link, category, sentence-case title, author, date. Prose with a lead, H2s, a list, a quote and a framed figure; an author row with a copy-link button; three related posts. |
| Reading pill | `#readbar`, `.seg [data-read]`, `#read-jump` | Fixed near the bottom on reading views only: paper or night (stored as `glowmoth-read`, the header toggle does the same there), and a select that jumps to each H2 of the view. |
| Patch notes (paper) | `.media.wide-art`, `.read-head`, `.byline`, `.prose`, `#p-game`, `.patches`, `.patch` (`data-game`), `.changes`, `.tag.new`, `.tag.fix`, `.tag.bal` | The article skeleton: art, centred head with author, a lead, a game select with a count, then one H2 per update newest first with its date and list; `?game=` preselects. |
| Plans | `.switch` (`data-billing`), `.plans`, `.plan`, `.plan.star`, `.plan-name`, `.price [data-price]`, `[data-per]`, `.plus`, `.perks .hl`, `.compare-wrap`, `.compare`, `.band`, `.col-name`, `.badge`, `td.y`, `td.n` | Two plan cards (the richer one starred), a line about the free option, then the comparison table: three plan columns, group bands, check marks and crosses (the words Yes and No stay for screen readers). Prices swap from `data-month` to `data-year`. Buttons link to `#/join?plan=<id>`. |
| Join (sign-up) | `.auth` (no nav, no footer), `.auth-card`, `.auth-head`, `[data-form="join"]`, `[data-join-note]`, `.req`, `fieldset[data-group-required]`, `.picks .pick`, `.check`, `[data-success="join"]`, `[data-echo]` | One card over the illustrated sky: name, email, a required group of choice pills, two selects, a consent checkbox, a full-width button. `?game=`, `?event=` and `?plan=` prefill; the event shows in the note above the form. |
| FAQ | `.faq-group[id]`, `details.q` | Groups with uppercase H2s, hairline rows with a plus; `?at=<group id>` scrolls to one. |
| About | `.frame`, `.timeline`, `.when`, `.stats`, `.team .person`, `#jobs .jobs .job` | Story frame, a timeline alternating on a centre line, three number tiles, team as initials tiles, open roles as large solid cards linking to contact. |
| Contact | `[data-form="contact"]`, `.side-list .panel` | Name, email, topic (`?topic=` preselects), message; side panels. |
| Legal and 404 | `[data-view="legal"]`, `.toc`, `#privacy`, `#terms`; `[data-view="404"]`, `.notfound`, `.nf-links` | Plain sections. The 404 is white: a blurple uppercase title on the left, a line, three text links, the mascot on the right. |

## Routing and state

- Links that start with `#/` change the view; `?key=value` after the name is passed to it (`#/game?id=snailpost`, `#/join?event=diner-3`).
- `at=<id>` scrolls to that section after the view opens; plain `#id` links scroll inside the current view.
- The document title is the view's H1 plus the brand; the home keeps the page title.
- In a framework project, replace the router with real routes, keep the URLs where possible, set the canvas (sky, space or paper) per route, turn `GAMES` into typed data with one route per item, and render the home and related copies from the same data instead of cloning nodes.
