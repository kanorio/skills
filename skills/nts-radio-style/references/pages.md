# Pages and sections

Every page shares the header, the live bar and the footer. Views are `[data-view]` sections switched by a small hash router; each one works when opened directly by its deep link.

## Recipes by kind of site

- **Community or internet radio station:** home (carousel, rail of streams, coming up, picks, members banner, residents, shop), schedule, explore, residents, show, episode, rotations, members, shop, about with a pitch form, legal, 404. This is the template as it stands.
- **Podcast network:** keep the live bar for the newest episode of each feed (or remove it and keep the mini player), home with picks and shows, explore, show and episode pages (chapters instead of a tracklist), members for paid feeds, about.
- **Record label:** home (carousel of releases, rail of catalogue playlists), artists as residents, a release as an episode (tracklist with durations), playlists as rotations, shop with releases and merch, about with a demo form.
- **DJ collective or club night:** schedule as nights and rooms, residents as the collective, episodes as recorded sets, members as a season pass, shop, about with a booking form.
- **Music archive or library:** explore and search lead, show and episode pages, rotations as curated paths; the live bar can show what was added last.

## Section anatomy

| Section | ID or hook | Contents |
|---|---|---|
| Header | `.hd` | `.bar1` (wordmark, `.nav` with `.cta`, `.hsearch`, `#theme-toggle`, `[data-more]`), `.live` (`.onair`, two `.ch` with `[data-play]`, `[data-now]`, `[data-city]`, `.sq` buttons), `.tab` (phones), `#upnext`, `#more` |
| Mini player | `[data-mini]` | Thumbnail, title, sub line, pause and close |
| Home hero | `#h-home`, `[data-stage]` | `.slide` items (first in the page), `.cap` with `.playbox` and `.capbox`, `.hero-ctrl` with `[data-prog]`, `[data-count]`, arrows; `.rail` with `.rt-tile` links |
| Coming up | `#h-next` | Two columns from `SLOTS`, three rows each |
| Picks | `#h-picks` | One sideways-scrolling `.cards.row` (newest eight, written in the page and rebuilt from `EPISODES`), `[data-rowctl]` arrows |
| Members banner | `#h-band` | Picture, 42px statement, filled button |
| Residents strip, shop strip | `#h-res`, `#h-shop` | Four `.res` tiles, four `.prod` tiles |
| Schedule | `#h-sched` | Channel tabs, saved-only toggle, `.day` groups of `.slot` rows with `[data-mark]`, `[data-tonow]` |
| Explore | `#h-explore` | Mood and genre selects, a switch, `.qbox`, `.tiles`, `[data-results]` with kind chips and `.rl` rows |
| Residents | `#h-residents` | City chips, `.res` grid |
| Show | `#sh-name` | `.big-hero` with `.box-l` (meta, name, blurb, follow pill, latest episode), episode cards |
| Episode | `#ep-title` | `.big-hero` with play button and inverted `.box-l` (date, city, save, title, tags, description, host row), `.tl` tracklist with a `.tl-menu` per row and `.unlock`, `.aside-note`, related cards |
| Rotations / rotation | `#h-rotations`, `#rt-name` | Centred two-column wide tiles; picture with a big play button beside an inverted side panel |
| Members | `#h-members`, `#join` | Picture wall with a centred 62px headline, `.perks` and the `join` form in a box over the wall's lower edge, `.fund` tiles sized by share with `.legend`, `.faq` |
| Shop / product | `#h-shop-v`, `#pd-name` | Category chips, `.prods` grid; picture, name, price, member price, size select, "add to bag", details |
| About | `#h-about`, `#pitch` | Full-width picture blocks with solid boxes, the pitch form beside contact lines |
| Legal, 404 | `#h-legal`, `#h-404` | Prose column; a 62px line with a way back |

## Data shapes

- `SHOWS`: `[slug, name, host, city, how often, artwork key, one-line description]`.
- `EPISODES`: `[slug, show slug, ISO date, title, "genre, genre", mood, minutes, description]`. A generator adds five older episodes per show; remove it when the real archive is in the data.
- `CRATE` and `TIMES`: the sample builds each tracklist from this list; replace with a `tracks` array per episode (`[artist, title, start time]`).
- `ROTATIONS`: `[slug, name, artwork key, tagline, description, selected by]`.
- `SLOTS`: per channel, `[start, end, show slug or "r:rotation slug"]`; `DAYS` labels the days and `NOW` says which slot is live.
- `PRODUCTS`: `[slug, name, category, price, picture key, "sizes", description, alt]`.
- `IMAGES` and `ALT`: one full quoted path and one description per picture key.

## Routing and state

- Routes: `#/`, `#/schedule?ch=2`, `#/explore?q=&genre=&mood=&long=1`, `#/residents?city=`, `#/shows/<slug>`, `#/episodes/<slug>`, `#/rotations`, `#/rotations/<slug>`, `#/members`, `#/shop?cat=`, `#/shop/<slug>`, `#/about?to=pitch`, `#/legal`; anything else shows the 404 view.
- In-page links (`#join`, `#pitch`, `#newsletter`) scroll without changing the view.
- Theme, follows, saved episodes, saved slots and the bag count are kept in `localStorage` under the `hw-` keys, with a memory fallback inside sandboxes.
