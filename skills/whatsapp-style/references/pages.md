# Pages and sections

Every view in `assets/template.html` is a `<div data-view="name">`, reached by `#/name` links. In a framework project each view becomes a real route.

## Page tones

Each view has a tone (the `tones` map in the script, set as `data-tone` on `<html>`) that colours the header and the page, so the header always matches the first band:

| Tone | Views | Why |
|---|---|---|
| cream (default) | home, how, services, workshops, team | marketing and listing pages; bands alternate cream and mint |
| white | notes, note, faq, about, legal | plain reading pages: text, lists, help |
| mint | quote, 404 | a first step: a white card or a large flat illustration on mint |
| ink | promise | the trust page, dark in both themes with green words |

Every view ends in a 40px curve over the dark footer; a mint band, a white page or the ink band can be the last thing on the page.

## Recipes by kind of site

Pick the closest recipe. Keep the order; drop rows the brief cannot fill. Header, footer, home, legal and 404 always ship.

| Site | Views (template name → what it becomes) | Home sections, in order |
|---|---|---|
| Local service that quotes by message (the template: home repair, cleaning, gardening, removals) | home, how, promise, services, workshops, team, notes, note, faq, quote, about, legal, 404 | photo hero, voices, photo-to-price row, workshop row, booking row, ink band on pricing, closing strip, notes track |
| Tutor, coach or music teacher | how → how lessons work, promise → safeguarding, services → lessons and packages, workshops → group classes, team → teachers, quote → "Book a trial lesson" | hero with a lesson-booking exchange, voices from students, a row per format, ink band on progress, notes track |
| Clinic, salon, studio or practice | how → your first visit, promise → hygiene and privacy, services → treatments and prices, workshops → classes, faq → before your visit, quote → booking request | hero with an appointment reminder, voices, rows for booking, reminders and aftercare, ink band on prices, notes track |
| Bakery, florist or kitchen taking orders by message | how → how ordering works, services → the menu as a price list, quote → order request with a pickup time, workshops → tastings or classes | hero with an order exchange (photo bubble of the cake), voices, rows for ordering, pickup and custom requests, ink band on "made to order", recipes track |
| Club, choir, sports team or neighbourhood group | how → how to join, promise → code of conduct, services → membership, workshops → meetups and matches, team → organisers, notes → news, quote → "Join us" | hero with a group chat card (chip card with "Join"), voices, rows for meeting, joining and helping, ink band on what members get, news track |
| Tour guide or small travel host | how → how a trip works, promise → safety, services → tours and prices, workshops → departure dates, team → guides, quote → enquiry | hero with a trip-planning exchange, voices in many languages, rows per tour type, ink band on what is included, travel notes track |
| App or digital product | how → one page per feature, promise → privacy and security, services → pricing, notes → updates, quote → contact or waitlist | hero with the product's own UI as bubbles, voices, three phone rows showing real screens, ink band on privacy, updates track |

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Header | `.site-header`, `.hdr`, `.logo`, `.nav`, `#drop-btn`, `#drop`, `.hdr-end`, `#theme-toggle`, `#menu-btn`, `#menu`, `.menu-base` | Wordmark, a dropdown button and up to four links, the theme toggle, one outline pill and one green pill. Below 1200px the links collapse into `#menu` (menu button left of the wordmark), which opens below the bar in the flow with a dark strip and a wide green pill. |
| Photo hero | `.hero`, `.hero-card`, `.hero-copy`, `.floaters`, `.hero-note` | One photograph with 24px corners; `.display` H1, a lead and one `.btn-green` on the left; in `.floaters` one `.chip-card` and two bubbles. `.floaters` hides below 900px. |
| Split hero | `.split-hero` | Feature and trust pages: `.display` H1 (with an `.hl` word on dark pages), a lead, a green pill or a `.more` link; a `.phone` or a `.photo` with `.float.fa` and `.float.fb` bubbles on the right. |
| Voices | `.voices`, `.statement.h2s`, `.voice`, `.voice.r`, `.voice.xs` | One 48px sentence centred, eight or nine voices positioned with `--x`/`--y` (desktop) and `--mx`/`--my` (below 900px); `.r` puts the bubble left of the avatar; `.xs` hides on phones. |
| Feature row | `.row`, `.row.flip`, `.row-copy`, `.row-media`, `.more`, `.phone`, `.photo` | H2, lead and one `.more` link; the media is a phone with a short thread or a `.photo` with a `.chip-card`. Alternate with `.flip`. |
| Section intro | `.sec-intro` with `.h2s` | A centred 48px title and one line under it, above a feature list, three columns or control cards. |
| Feature list | `.mint-band`, `.feat`, `.feat-media > .snip[data-panel]`, `.feat-list`, `.feat-item`, `.feat-btn[data-feat]`, `.feat-body` | Three to six items. One open at a time; the open item's fragment shows beside it. The first item starts open; without JavaScript every text shows and the first fragment stays. |
| Ink band | `.band` > `.wrap.on-ink`, `.stage` | A row with `<em>` for the green second line and the phone on a `.stage` card, or `.stats` with three numbers. |
| Card track | `.bleed`, `.intro`, `.arrows[data-for="<track id>"]`, `.track#<id>`, `.track.narrow` | Intro and round arrows on the left; cards run to the right edge. Cards: `.note-card` (home notes, built from `NOTES`), `.gcard` (trade cards with a green top), `.dcard` (photo cards). |
| Help rows | `.ask-head`, `.asks`, `.asks.outline`, `.ask`, `.arr` | "Need more help?" with a "See all" `.more` on the right; three to six rows linking to the help view (`#/faq?at=<group id>`). Use `.outline` on the dark page. |
| Three columns | `.trio` | Centred icon, 24px title and one muted sentence each. |
| Control cards | `.ctl`, `.snip` | Two or four: a screen fragment, a 24px title, a sentence and an optional `.more`. |
| Closing strip | `.closing` | An H2 question and two pills. |
| Plans | `.seg [data-rate]`, `.plans`, `.plan`, `.plan.pick`, `[data-day][data-eve]` | `.seg` is a row of text tabs; the current one has a green underline. Three plans at most; one `.pick`. |
| Price list | `[data-chips="prices"]`, `#price-q`, `#price-count`, `#prices li[data-cat]`, `[data-empty="prices"]` | `data-cat` is space-separated; chips match one category, search matches any text. `#/services?cat=plumbing` preselects a chip; `?at=price-list` scrolls to it. |
| Events | `[data-chips="events"]`, `#events li.event[data-kind]`, `.date`, `.seats i[style="--fill:.6"]`, `[data-seat]`, `#register` | Each "Save a place" button sets `#s-event` and scrolls to the form. |
| Team | `.people`, `.person`, `.facts` | One quote each in their own words. |
| Notes list | `.blog-head`, `[data-chips="notes"]`, `#note-q`, `#note-count`, `#note-list li[data-topic]`, `.post`, `.post-meta`, `#note-pager`, `.signup` | Centred title, chips and an underlined search; rows link to `#/note?p=<id>`; the script adds email, text-message and copy-link buttons to each row's `.post-meta` from its title link; four per page; the first visible on page one gets `.is-lead` and shows large; the newsletter card closes the page. |
| Article | `[data-view="note"]`, `.back`, `.post-h1`, `[data-n="title|meta|body|date"]`, `#note-img`, `#note-copy`, `#note-cta` | Filled from `NOTES` (topic, icon, title, by, date, min, img, alt, ex, lead, steps, tip, end, service). The markup shows the first note without JavaScript. |
| Help | `.search.big#faq-q`, `.topics`, `.topic`, `#faq-<group>`, `.faq-group`, `details.qa`, `[data-empty="faq"]` | A topic card per group links to its id; groups of two to four questions; the first starts open; search opens matches and hides empty groups. |
| Quote form | `[data-form="quote"]`, `#q-msg`, `#q-msg-count`, `#preview`, `#preview-text`, `#preview-typing`, `#preview-reply` | On mint. The phone mirrors the message as the visitor types; after sending, ticks turn read, typing dots show, then the reply. `#/quote?service=walls` preselects the service. |
| Plain text page | `.textpage` with `.h1` and `.h4` | About and legal: a 60px H1, 32px section titles, paragraphs at most 50em; about adds the story thread, values and the stats band. |
| Story | `.story`, `.day`, `.bubble` | Four to eight moments, oldest first. Real dates and facts only. |
| Footer | `.site-footer`, `.foot`, `.foot-brand`, `.foot-base`, `.circles` | White wordmark above a green pill, four link columns, base line with round icon buttons. |
| 404 | `data-view="404"`, `.notfound`, `svg.ill` | On mint: a date chip, a short H1, an outgoing bubble with grey ticks and two pills on the left; a large flat illustration on the right. |

## Routing and state

- Links that start with `#/` change the view; `?key=value` after the view name is passed to it: `#/note?p=shelf`, `#/services?cat=electrical`, `#/workshops?kind=kids`, `#/notes?topic=seasonal`, `#/quote?service=plumbing`, `#/faq?at=faq-prices`, `#/legal?at=terms`.
- `?at=<id>` scrolls to that element inside the view; a plain `#id` link scrolls within the current view.
- The `titles` map sets the document title per view and the `tones` map its page tone; the article uses its note title. `inDrop` lists the views whose links live in the dropdown, so the dropdown button shows as current. Update all three when you add or rename views, and keep the header, dropdown, menu and footer links in sync.
- The theme choice is stored with the template's `store` wrapper (`mendery-theme`); rename the key with the brand.
- In a framework project, replace the router with real routes (`/notes/[slug]`, `/services`), set the tone per route (a layout prop or a body class), keep the same URLs where possible, and move `NOTES`, the price list, events and people into typed data.
