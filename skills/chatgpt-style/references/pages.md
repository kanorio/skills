# Pages

The template is one file with two layouts. Views listed in `APP_VIEWS` use the **product shell** (sidebar, no header or footer); every other view uses the **marketing site** (sticky header, footer). The router sets `data-layout` and `data-view` on `<html>`; without JavaScript every view renders in order.

| Route | View | Layout | Page kind |
|---|---|---|---|
| `#/` | `home` | shell | Product home: the ask bar |
| `#/library` | `library` | shell | Swatch or template wall |
| `#/overview` | `overview` | site | Product overview |
| `#/pricing` | `pricing` | site | Plans and comparison |
| `#/business` | `business` | site | Teams or business offer, demo form |
| `#/photo-quote` | `photo-quote` | site | One feature in depth |
| `#/ideas` | `ideas` | site, mint | Example requests with filters |
| `#/download` | `download` | site | Desktop and phone apps |
| `#/safety` | `safety` | site | Trust and safety |
| `#/signup` | `signup` | site | Open your repair log |
| `#/404` | `404` | site | Not found |

`#/?ask=<text>` opens the home and sends the text as the first request; the ideas cards and the library use it.

## Recipes

- **Assistant or chat product**: home, overview, pricing, business, one feature page per headline capability, ideas, download, safety, sign-in.
- **Booking or request service** (the sample): home asks what is needed and answers with a quote card; library holds finishes, rooms or packages; business is for landlords, clinics or fleets.
- **Support or help centre with a bot in front**: home asks the question, replies link to articles; drop pricing and download, turn ideas into "popular questions", keep safety as the privacy page.
- **Developer tool with a prompt**: home takes a task in plain words, replies show a short plan; the product window shows the tool's own screen; library becomes a template gallery.
- **Single product launch**: overview as the only marketing page, pricing, sign-in; the home stays the product.

## Section anatomy

### Product shell
- `.side`: `.side-top` (wordmark, `#side-close`), `.side-nav` (icon rows; `.ext` marks pages that open the marketing site), `.side-promo` (title, one sentence, full-width quiet pill).
- `.app-bar`: shows the open button and wordmark when the sidebar is closed or on phones.
- `#chat` (`home`): `.chat-hero` with the H1 question, `#thread`, `#ask` (plus, textarea, mic, `.send`), `.starters`, `.app-fine` (one line of fine print with a link).
- `library`: H1, an ask bar (`#lib-ask`), `.lib-h`, `#tiles` of `.tile` buttons (`data-finish`), `.veil` with blurred tiles and a log-in pill.

### Overview
1. `.hero-x`: three doodles, the display H1 with one `.rainbow` word, two pills.
2. `.show` (`data-tabs`): tab list left (title plus a sentence that shows when selected), product window right per tab.
3. Rail: centred H2, arrow buttons, `#ov-rail` of `.rail-card` with a `.glow` and a `.card-ui`.
4. `.panel`: plans call to action.
5. Two `.card`s about trust, each with a quiet pill.
6. Three `.glow.wide` link tiles with a `.chip-ui`.

### Pricing
1. Eyebrow, H1, lead, `.seg` switch (`data-set`).
2. `.plans[data-plans]` per set: `.plan` columns (name, `.plan-tag`, `.plan-from`, `.price`, primary pill, `.ticks`, `.note`).
3. Logo row of sample customers (text wordmarks).
4. `#compare`, generated from `COMPARE` for the active set.
5. `.faq` of `<details class="qa">`.

### Business
1. `#subnav`: capsule that appears after `#bz-hero` scrolls away.
2. `#bz-hero`: H1, lead, two pills, the job board window (`.win.board`).
3. Rail of `.big-card` (mock rows, H4, sentence).
4. Department tabs (`.tabs-pill`) with a picture and text per panel.
5. `.apps`: abstract app icons around a centred block.
6. `#demo`: text and ticks left, `.form-card` with `data-form="contact"` right.

### Feature (photo-quote)
The section carries `.deep` (pure black canvas, `surface-deep` cards); download and safety do the same.
1. `.feat-hero`: H1, sentence, pill; square `.glow.g-sky` with one large `.chip-ui.chip-xl` centred.
2. How it works: `.glow.g-sky` with the `#pq-card` four-row menu (`.card-ui.steps`, cursor on the highlighted row) left, accordion `#pq-acc` right (`data-step` links accordion rows to menu rows).
3. Four `.card`s.
4. `.quote-big`: testimonial on a gradient band.
5. "Explore more": three linked columns.
6. Closing `.panel`.

### Ideas
`.mint` canvas: `.ideas-hero` (two line sketches, H1, sentence), sticky `.filters` capsule (`data-room`), `#idea-grid` columns of `.idea` cards rendered from `IDEAS`, each linking to `#/?ask=`.

### Download
Two `.grid-2.dl` blocks: picture left with a window mock, then text left with two `.qr` codes and pills, picture right with a `.phone`.

### Safety
Centred H1, two pills, `.collage` of gradient squares with `.toggle-chip`s; three outlined cards; `#protections` with four cards; closing `.panel`.

### Sign-in and 404
`.auth` centred column: mark, H1, sentence, `data-form="signup"` with one pill input and a full-width pill, `.or`, two quiet pills, a status line. The 404 reuses the column with a muted display "404".

### Footer
Mark left; three link columns; bottom row with the copyright, four icon links and a language pill.
