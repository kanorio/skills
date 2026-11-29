# Pages

The template is one page with hash routes (`#/`, `#/festival`, `#/tickets`…). Each view is a `<div data-view="…">`; the router shows one at a time and every view is visible without JavaScript. Keep the section order inside a recipe and drop what the brief cannot fill. Header, footer, home and 404 always ship.

## Recipes by kind of site

**Festival or festival series (the template).** Home: carousel, festival posters, agenda, news band, tours, radio, commitment card. Festival: dot poster with the typeset lineup, dot tiles, the schedule by day, plan your days. Tickets: tabs, rows, basket and checkout. Tours and an artist page per tour. Plus radio, news and article, account, help, contact, about, legal, 404.

**Concert venue or club.** Home: carousel of this month's nights, agenda (it becomes the main programme; categories become rooms or series), news band, the next shows as tour cards, each with its own show page for tickets. Drop the festival posters or use them for recurring series, and the schedule unless there are festival-style days.

**Promoter or touring agency.** Home: carousel, tours (the feature card for the biggest show), agenda filtered by city, news band. Tours page and artist pages as built; drop the festival tickets page.

**Record label or radio station.** Home: carousel of releases, radio cards for shows or records (the cover becomes the sleeve), news band, agenda for release dates and launch nights. Keep tickets only for events; replace "Buy" with "Listen" or "Pre-order" links to the user's real shop.

**Conference, design week or fair.** The lineup poster and schedule become the programme by day (stages become rooms); tiles link to programme, workshops, venues and tickets; the agenda uses talks, workshops, parties and exhibitions as programmes. Tour cards and show pages become speaker or venue pages.

**Arts centre, museum night, food or film festival.** Posters per season or edition, agenda for the season, news band for announcements, radio cards for podcasts or video series.

## Section anatomy (IDs and classes)

### Header and menu
`header.hd` › `.hd-in` › `a.mark` (two spans, stacked), `nav.nav` (six links at most; `.nav-fest` adds the `.mega-btn` chevron), `.hd-end` (`.hd-small` capital text links, `.search`, `.hd-sep`, `#theme-toggle`, `.pill.mint.acct`, `.pill.line` with `[data-basket-count]`, `#menu-open`), then `#mega` (tabs with `data-name` and `data-date`, `.mega-lead`, `.mega-cols`). `dialog#menu` has the Tickets pill and close button at the top, `.menu-links` (capital links on hairlines) and `.menu-small`. The compact switch is measured by `fitNav()`.

### Home (`data-view="home"`)
1. `#hero.hero` › `.slide` × 2–5 (first has `.is-on` and the view's `h1`) › `img`, `.slide-copy` (`.label`, `.slide-title`, `.slide-text`, `.pill.white`); `.car-prev`, `.car-next`, `.car-dots` (filled by the script).
2. Festivals: `.fests` › `a.fest` × 1–4 › `.poster[data-dots]` (`--ground` inline; `svg` + `.pw` words), `.label`, `.h-2`, `.meta`.
3. `#agenda.band.sand` › `.band-head` (`h2.h-sec`, `.filters[data-filter="cat"]`), `.agenda` › `#cal-panel` (month header, `#cal`) and the list panel (`#day-head`, `ol#events` › `li[data-date][data-cat]`, `[data-empty="agenda"]`).
4. News band: `.band.coral` › heading, `.rail[data-clone="#news-list .ncard"]`, `.band-foot` with an outlined pill.
5. Tours: `#tour-spot.spot`, built from the tour cards: `.spot-lead` (picture, capital name, dates, small Buy pill) and `.spot-grid` (five pictures with names and dates, then `.spot-all`).
6. Radio: `.band.sand` › `.rcards[data-clone="#radio-list .rcard"]`.
7. Archive: `.band.ink` › heading, `.rail` of `a.ncard.vcard` (picture with a `.play-mark`, mono meta, white title), outlined See all pill.

`data-clone` copies the first `data-limit` cards from the full lists, so edit cards once, in their own view.

### Festival (`data-view="festival"`)
`.fest-hero` › `.poster` with the `h1` as poster words, and `.lu#poster-lineup[data-venue]` › `.lu-day[data-day]` › `.lu-date`, `.lu-row.t1` (headliner), `.t2`, `.t3` (one `span[data-time][data-stage]` per name). Then `.tiles` (four `a.tile` with a `.dotrow`), `#lineup` (an ink `.fpanel` with `#lu-q` and the day filter `[data-filter="day"]` including "Saved", then `#schedule`, built from the poster: one `.sday` per day with a mono heading, a header row and `.srow` rows of star, dot thumbnail, name, time and stage, sorted by time; stars are kept in the store), and `.info3` panels.

### Tickets (`data-view="tickets"`)
A dot-field head (`.page-head` › `.dotfield[data-dots]`). `.tabs[role=tablist]` › `.tab[data-tab]` × 2; `#trows` › `.trow[data-tab][data-id][data-price][data-name][data-sub]` › `.t-title` (`h3`, `.meta`, `.chip`, `.chip.vip`), `.t-price`, `.pill.mint[data-buy]`, optional `ul.t-more` (the script adds the coral plus). `aside.basket` › `#basket-lines`, `#basket-sum`, `form#checkout[data-form="checkout"]`, `[data-success="checkout"]`. The basket holds festival rows and tour dates (bought on show pages). Links: `#/tickets?tab=premium`.

### Tours (`data-view="tours"`)
A dot-field head, `.toolbar` (`#t-q`, `#t-city`, `#t-month`, reset), `#tour-list` › `article.tour[data-show][data-bio][data-artist][data-city][data-month]` › `figure`, `.tour-body` › `h3` (linked to the show page), `ul.dates` › `li[data-id][data-price]` (add `data-out` and `<b>Sold out</b>` when sold out), `.pill.line.block` to `#/show?id=<code>`.

### Show page (`data-view="show"`)
`.show-hero` (the tour card's picture, `.crumbs` box, `h1.show-name`), `.show-body` › `aside` (`.label.rule`, `.show-dates` of `.dcard` built from the card's dates: name, mono date line, price and a mint BUY into the basket) and `.prose` with the bio (`.drop` drop cap). Filled from the card by `fillShow()`.

### Radio (`data-view="radio"`)
A dot-field head, `.filters[data-filter="topic"]`, `#radio-list` › `article.rcard[data-topic][data-title]` › `.cover` (`--h` hue, optional `--c1` lightness, show name with `<br>`), `.rbody` (`.meta` date, `h3`, line, `.tags` chips). The play button and level bars are added by the script; one show plays at a time.

### News and article
An ink `.fpanel` with the filter `[data-filter="tag"]`, then `#news-list` › `a.ncard[data-tag]` (`figure`, `.meta` with a mint `.chip`, `h3`). On desktop the list is a mosaic: the first card is a large tile with the title over the picture, the next two are split tiles, the rest are cards. Article: `header.page-head` (`.crumbs` box, `h1`, `.lede`), wide `figure`, `.narrow.prose`.

### Account, help, contact, about, legal, 404
- Account: `form[data-form="signup"]` (name, email, password, city, terms); success echoes name, email and city.
- Help: `.help` › `nav.toc` (orange `\ ` links to each `.faq-group[id]`) and the column with `#faq-q`, `.faq-group` › `details` (the coral plus is CSS; answers in the serif), count and empty state.
- Contact: `fieldset.fpanel[data-group="topic"]` (an ink panel with white-outlined `.pick` radios; `#/contact?topic=press` preselects), name, email, message; side panel with addresses.
- About: lede, then the `.split` commitment card (picture, `.label`, uppercase teal `h2`, line, outlined pill).
- Legal: `.narrow.prose`. 404: a wave poster, `h1`, line, ink pill home.

### Footer
`footer.ft` › `.ft-a` (`.mark`, `ul.ft-brands` of small stacked festival marks) and `.ft-b` (`.ft-h`, `form.nl[data-form="newsletter"]` with `.nl-input` and the `.nl-go` triangle, `.ft-done` success, `.langs` buttons, `nav.icons`, `ul.ft-links`). Replace the language buttons with links to real translated pages and the icon links with the brand's own profiles.

## Routes and parameters

`#/?at=agenda` scrolls home to the agenda. `#/festival?at=lineup&day=wed` opens the lineup on a day. `#/tickets?tab=premium`, `#/show?id=pf`, `#/festival?at=lineup&q=` (focuses the lineup search, used by the header search icon), `#/contact?topic=press`. `#/news?tag=velamar`, `#/radio?topic=electronic`. Unknown routes show the 404 view.
