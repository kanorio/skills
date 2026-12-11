# Pages

## Routes

| Route | View | House | Notes |
|---|---|---|---|
| `#/` | `home` | umbrella | The entrance: full-screen stage slideshow and the vertical house words. |
| `#/company` | `company` | company | Poster slideshow, date rail, founding story, noticeboard, members' photograph band. |
| `#/whats-on` | `whats-on` | company | The season: a poster head, place and month filters, a grid of date cards. |
| `#/works` | `works` | company | The repertoire: a poster slideshow, then tabs by choreographer over full-bleed posters. |
| `#/work?id=<key>` | `work` | company | Rendered from `WORKS[key]`; unknown keys fall back to the first work. |
| `#/about` | `about` | company | Cropped photograph head, three lines, history, programme covers. |
| `#/person?id=<key>` | `person` | company | Rendered from `PEOPLE[key]`, with a link to the other person. |
| `#/theatre` | `theatre` | theatre | Banner carousel, the building, the programme (list or month), split cards, quote band. `?at=mill` scrolls to the building. |
| `#/event?id=<key>` | `event` | theatre | Rendered from `EVENTS[key]`; events with `perfs` show the seat-hold form, others show their `cta`. |
| `#/visit` | `visit` | theatre | Guided walks, the booking form, technical notes. `?at=tech` scrolls to the notes. |
| `#/news` | `news` | foundation | The noticeboard with topic tabs and Earlier notices. |
| `#/article` | `article` | foundation | One notice. |
| `#/friends` | `friends` | foundation | Membership by what a gift pays for: quotes, school visits, new work, levels, the join form and where the money went. `?at=fr-school`, `?at=fr-work` and `?at=fr-join` scroll to their sections. |
| `#/shop` | `shop` | foundation | Films and books with where-to-buy lists. |
| `#/contact` | `contact` | foundation | Desks and email addresses, address and hours. |
| anything else | `404` | foundation | |

Every route opens directly in a new tab. `?at=<id>` scrolls to a section after the view renders. Views with `data-head="over"` start with a photograph under the transparent header.

## Houses

A house is a part of the organisation with its own name and colour. Each `<section class="view">` carries `data-house`; the router copies it to `<html data-house>` and toggles `body.over` from `data-head`. What changes per house:

| | umbrella | company | theatre | foundation |
|---|---|---|---|---|
| Wordmark second line | none | `.b-co` | `.b-th`, wordmark in `--theatre-text`, weight 300 | `.b-fd`, wordmark in `--muted` |
| Header links | none | none | `.hd-th`, a centred row under the wordmark | `.hd-fd`, a row at the right |
| Drawer | `--company` | `--company` | `--theatre-deep`, white text | `--company` |
| Solid button | ink | ink | `--theatre-deep` | `--theatre-deep` |
| Drawer menu | `MENUS.umbrella` | `MENUS.company` | `MENUS.theatre` | `MENUS.foundation` |

`HOUSES` lists every house's name and home route; the drawer shows all except the current one under "Other houses", then the box office. Add a house by adding a token, a `:root[data-house="…"]` rule that sets `--house`, `--house-ink` and `--solid`, a wordmark line, a `MENUS` entry and a `HOUSES` row.

## Page recipes

### Dance company with its own theatre and a foundation (the template)

Entrance, company home, season, repertoire, work, about, people, theatre home, event, walks, noticeboard, article, membership, shop, contact, 404. Keep this order of houses: the company first, the theatre second, the foundation in the footer and drawer.

### Touring company without a venue

One house. Delete the entrance, the theatre, event and walks views, and the theatre header row; the company home becomes `#/`. Keep the season, repertoire, work, about, people, noticeboard, membership, shop and contact.

### Theatre or arts centre without a resident company

Start at the theatre home (make it `#/`); the programme, event and walk views carry the site. Use posters for the season's highlights on the theatre home in place of the banner carousel if the pictures are strong. Membership and the noticeboard stay in the foundation house or merge into the theatre.

### Orchestra, choir or opera company

Works become programmes, choreographers become conductors or directors, the rehearsal notebook becomes programme notes. The poster's brush stroke can stay or be replaced by a single drawn line that suits the music. A hall the company owns is the second house.

### Festival

Houses become venues, the season becomes days (filter by day and venue), posters announce the headline works, the theatre's month grid becomes a day-by-day timetable.

## Section anatomy

### Header (`.hd`) and drawer (`#menu`)

Brand link (`.brand`: `#br-mark` symbol, `WEFTLINE` and the house line), optional link rows, `#theme-toggle`, `#menu-open`. The drawer panel holds `#dr-main` (filled from `MENUS`), the "Other houses" eyebrow and `#dr-sub` (filled from `HOUSES`). Escape, the close button and the veil close it and return focus to the menu button.

### Entrance (`.entry`)

`.void[data-fade]` holds `figure.void-s` slides; `fader()` adds the dots and crossfades every 7 seconds unless motion is reduced. `.gates` holds one vertical `.gate` link per house, `.is-cur` on the first.

### Company home

`#co-hero[data-fade]` with one static poster and the rest added from `WORKS`; `#co-rail` date rail (eight from `DATES`, four static) with a `.rail-next` button; the founding story (`.ih` title, two paragraphs, one button); `[data-news="3"]` notice grid; `.band-photo` with eyebrow, title, one sentence and a light button.

### Season (`whats-on`)

`[data-poster]` head poster, `.filters` with `#f-where` (everywhere, home city, on tour) and `#f-month`, `#cal-grid` of date cards from `DATES`, `#cal-empty` message. `DATES` rows are `[work, kind, from, to, city, venue, action, picture?, title?]`.

### Repertoire (`works`)

`#wk-hero` slideshow (`data-fade`, two to five posters from `WORKS`, the first written in the markup so the page has a picture before the script runs), then `.phead` with eyebrow and title, `.ttabs` (`data-tab="all"` or a choreographer key), `#works-stack` of posters from `WORKS`. Each poster carries `data-by`.

### Work (`renderWork`)

`#w-hero` poster, `.subnav` with the title and section links, then: `#w-about` (`.lines` from `lines`, rule, `#w-more` programme note from `note` behind `#w-toggle`), `#w-tour` dates table from `DATES`, `#w-pics` picture strip from `shots`, `#w-made` accordion (`made`, `history` and a fixed Before you come list), `#w-notes` notebook band from `NOTES`, `#w-next` poster of the next work. `WORKS[key]` keys: `t`, `by`, `y`, `now`, `img`, `g` (`fall` or `sweep`), `ink` (dark type on a pale picture), `alt`, `pt` (the short line on the poster), `lines`, `note`, `made`, `history`, `shots`.

### About and person

`.crop` photograph head with `.credit`, `.phead`, `.lines`, `.prose` history, `.clips` programme covers and one button. Person: the same head from `PEOPLE[key]` (`eb`, `name`, `role`, `img`, `alt`, `body`), two buttons (the repertoire and `#p-other`).

### Theatre home

`.banners` with `#bn` slides (`.bn-s`: picture and `.bn-p` panel), round arrows and hollow dots; `#mill` offset section; `#th-events` with `.vtabs` (list or month), `#ev-list` two-column cards from `EVENTS`, `#ev-cal` month grid (set `first` to the weekday the month starts on; events list their `days`); `.splits`; `.qband` last.

### Event (`renderEvent`)

`.ev-banner` picture, `.ev-grid`: title, company line, lead, body; aside with `#ev-buy`, `#ev-facts` and share links. `#hold` seat-hold form (performance options from `perfs`), `#buybar` sticky seat bar. `EVENTS[key]` keys: `t`, `by`, `when`, `tags`, `img`, `alt`, `ex` (card text), `lead`, `body`, `facts`, `perfs` or `cta`, `days`.

### Walks (`visit`)

`.phead`, `.tours` articles (`.tour-n` number, title, subline, facts list), a picture pair, the booking form, `#tech` accordion of technical notes.

### Noticeboard and article

`.ctabs` topic buttons (`data-cat`), `#news-grid` from `NEWS` (`[topic, title, date, picture, tags]`), six at a time with `#news-more`. Article: eyebrow and back link, picture, `.ev-t` title, date and tag, body with `h3` subheads and a list, share links, a button back.

### Membership (`friends`)

`.crop` head, `.subtabs` by what a gift pays for, eyebrow and title, two quotes with a rule between, the solid join button, `#fr-school` offset with a black and white picture, `#fr-work` text, `#fr-join` form (level tiles, name, email, consent), `#fr-list` closing paragraph.

### Shop and contact

`#shop` is built from `SHOP` (`[shelf, title, description, picture, cover line, format]`): shelves with a centred heading, covers with a white label, title, two lines and a `details` button that opens where to buy. Contact: two definition lists, desks with email links and the address, phone, directions and hours.

### Footer (`.ft`)

Wordmark with the home city, four link columns (one per house and Visit), an address column with round icon links, a bottom row with the copyright and two links.
