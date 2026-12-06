# Pages and sections

Every view in `assets/template.html` is a `<div data-view="name">`, reached by `#/name` links. `#/work/<slug>` opens the project view and `#/journal/<slug>` the post view. In a framework project each view becomes a real route.

## Recipes by kind of site

Pick the closest recipe. Keep the order; drop rows the brief cannot fill. The two blanks of the sentence change with the trade.

| Site | Views | The sentence | Home sections, in order |
|---|---|---|---|
| Design or branding studio (the template) | home, work, project, studio, people, journal, post, contact, privacy, terms, 404 | We make [anything] for [anyone] | hero slideshow with the sentence pill, band (a feature with cards), latest work, band (a retrospective with a quote), journal |
| Architecture or interiors practice | home, work (as projects), project, studio (as practice), people, journal, contact, 404 | We design [buildings] for [living] / in [the city] | hero of buildings, band (one recent building with drawings as cards), latest projects, journal or awards the user names |
| Photographer or film director | home, work (as series), project (as a series with more pictures), studio (as about), journal, contact, 404 | I photograph [anything] for [anyone] | hero of single frames, band (a commission or a book), latest series |
| Brand or strategy consultancy | home, work (as cases), project (as a case study), studio, people, journal (as thinking), contact, 404 | We help [companies] with [naming] | hero, band (one case with results the user supplies), latest cases, thinking |
| Illustrator, type foundry or print studio | home, work, project, studio, journal, contact, 404 | We draw [anything] for [publishers] | hero of pieces, band (a type family or a print run), latest work |
| Gallery, festival or museum shop wanting a quiet portfolio | home, work (as exhibitions), project (as one exhibition), studio (as visit), journal, contact, 404 | Showing [everything] by [everyone] | hero, band (now on), past exhibitions |

For a one-person practice, change "we" to "I", drop the people view, and let the studio page carry a portrait.

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Header | `.site-header`, `.brand`, `.nav`, `.header-end`, `#theme-toggle`, `#menu-open`, `#menu` (`<dialog class="sheet">`), `.sheet-links`, `.sheet-foot` | The serif wordmark (live text, lowercased by CSS), up to six short 16px links (the current one in text colour, the others grey), the toggle; the sheet's close button is a plain ×. `fitNav()` adds `.compact` when the links would wrap; under 720px the links always move into the black sheet. |
| Hero (home) | `.hero`, `#slides`, `.slide` (`.on` for the shown one), `.cap`, `#dots` | Three to six slides, each a link to its project with the picture and a two-line white caption. The dots are built by the script; the first slide shows without JavaScript. A visually hidden `h1` names the studio. |
| Sentence | `.pill.sentence-wrap[data-sentence]`, `.dock`, `.sentence`, `.word[data-pick="make" or "for"]`, `.w`, `.options[role=listbox]` | Two copies share one state: the pill in the hero and the docked pill after `</main>` (`hidden` until the script shows it on the work view and on home once the hero has left the window). Opening a word adds `.is-open` to its wrapper, which becomes a large panel fixed at the bottom centre, and shows `#fog`, the frosted layer over the whole page. The listbox sits above the sentence and lists every value of `VOCAB` as a tag, without numbers (values with no work for the other word are grey); choosing navigates to `#/work?make=&for=`. A click on the fog, Escape or Tab closes it. |
| Cue | `.cue` | A centred grey line with a down arrow that introduces a row of work or writing after a band. |
| Cue sentence | `section[data-latest]`, `.cue-line`, `.sentence-wrap[data-sentence="row"]`, `[data-latest-n]`, `[data-latest-noun]`, `[data-latest-tiles]` | "3 latest [print] projects" above up to three tiles. `data-latest` is the starting kind of work; `renderLatest()` clones the newest matching work tiles into the row, writes the number and "project" or "projects", and takes the word from the third `VOCAB.make` entry. The word opens the same panel, listing only the kinds with work; choosing swaps the row in place. Put one between each band and row of work on the home page. |
| Band | `.band`, `.band-head`, `.band-title`, `.inset`, `.cards`, `.years`, `.quote`, `.principles` | A 52px title, a grey paragraph, then four cards in an inset panel, a retrospective (title with a count, a strip of tall pictures under their years, Show more, a quote with its speaker), three numbered principles, or a hiring note. Alternate with white sections; never two in a row. |
| Tiles | `.tiles`, `.tile`, `.s6`, `.s8`, `.tall`, `.drop`, `.ph`, `.t`, `.d` | Default span 4. The work grid's classes are rewritten by `PATTERN` after every filter, so the rhythm survives any selection; the home grid keeps the classes you write. |
| Work bar | `.work-bar`, `#work-count`, `[data-reset-work]`, `.seg button[data-mode]`, `#work-index`, `#work-empty`, `#work-more` | H1 "Work", the count, a "Show everything" link when filtered, Tiles and Index; nine tiles, then Load more (`.btn.bar`, a centred bar six columns wide). `?view=index` opens the index. |
| Project | `[data-p="…"]` slots, `#facts-toggle`, `#p-facts`, `.gallery`, `.full`, `.g-note`, `.g-pair`, `.crop`, `.p-cta`, `.next` | Filled from the tile with that slug (name, line, picture, tags, year) and the `cases` entry (partner, scope, brief, idea, quote). Facts hold the brief and the idea and open from "About the project". The static HTML shows the first project, so it reads without JavaScript. On phones `#facts-toggle` is fixed at the bottom centre of the window. |
| Studio | `.split`, `.copy`, `.wide`, `.rows` with `[data-count-make]`, `.clients` | Two-column head, a 21:9 picture, the disciplines as rows linking to the filtered work with live counts, the band with principles, a client list in columns. |
| People | `.chips[data-filter="studio"]`, `.people`, `li[data-studio]`, `[data-count="studio"]`, `[data-empty="studio"]`, `.names` | Black and white portraits at 4:5 in fours, name and "discipline · city" under each, then associates as a list of names in four columns, then the hiring band. `?studio=` preselects. |
| Journal and post | `.radios[data-filter="kind"]`, `.radio`, `.events`, `.posts`, `.card[data-kind][data-slug][data-author]`, `.meta` (`.tag` and `time`), `.title`, `.posts.two`, `.card.row`, `.post`, `.post-head`, `.post-main`, `[data-a="…"]`, `.prose`, `.pull`, `.byline` | The radios sit beside the H1; "Coming up" holds four dates. The post view takes its head from the card and its body from `posts` (the first post's body is written in the page); `.post-head` on the left holds only the title, the date and the lead; `.post-main` on the right holds the pictures, the byline and the text. The list is two columns; `applyFilter` marks the visible cards in pairs, two `.row` cards (a small square picture beside the words) and then two big ones. `?kind=` preselects. |
| Contact | `.offices`, `[data-tz]`, `[data-form="contact"]`, `.fields`, `.field`, `.input`, `.select`, `.error`, `.check`, `#c-make-field`, `[data-success="contact"]`, `[data-echo]`, `[data-again]` | One card per studio with a building picture, the city and its live local time (IANA zone in `data-tz`, written fallback in the markup), address, email and a line about the place. Then the form: name, email, organisation, topic (`?topic=`), what to make (`?make=`, shown only for new projects), message (20 characters at least), letter tick. |
| Footer | `.site-footer`, `.frow`, `.flabel`, `.fnews`, `.ftable`, `[data-form="newsletter"]`, `.fabout`, `.giant`, `.foot-bottom` | Black in both themes. Rows: latest writing, new-project emails per city, open positions, the studio letter, about. Then the name across the full width (`.giant`, in the serif and lowercased; its size is the content width divided by the name's width at 1em, 5.22 for "quoin studio": re-measure for a new name), then one line of links. |
| Legal and 404 | `data-view="privacy"`, `"terms"`, `"404"`, `.legal`, `.notfound` | Plain text at 44em; the 404 is one H1 and two buttons. |

## Routing and state

- `#/work?make=identities&for=culture&view=index` sets both words and the layout; the sentence, the count, the tiles and the index all follow. Unknown values fall back to `all`.
- `#/work/<slug>` must match a tile's `data-slug` and a key in `cases`; anything else shows the 404 view. `#/journal/<slug>` works the same with the journal cards and `posts`.
- `#/contact?topic=project&make=type` preselects both selects (the project page's button does this).
- `titles` sets the document title per view (project and post titles are set when they render), and `section` keeps the right header link dark on child views. Update both when you add or rename views.
- In a framework project, give each project and post a real URL, render the work grid on the server, keep `?make=` and `?for=` as query parameters, and keep the sentence as a client component.
