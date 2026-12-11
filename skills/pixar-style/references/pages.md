# Pages and sections

Every view in `assets/template.html` is a `<section data-view="name">`, reached by `#/name` links. `#/film/<slug>` opens the feature film view and `#/short/<slug>` the short film view; both are filled from the `FILMS` and `SHORTS` objects in the script. In a framework project each view becomes a real route.

## Recipes by kind of site

Pick the closest recipe. Keep the order; drop rows the brief cannot fill. Every content view starts with the arched hero; legal and 404 are plain text.

| Site | Views | Home sections, in order |
|---|---|---|
| Animation or film studio (the template) | home, films (features and shorts), film, short, technology, tamarack (a tool or product), careers, internships, leadership, story, events, faq, legal, 404 | hero (next release), two banners (a re-release, a home release), three tiles (earlier films), careers composite, "Also from the studio" tiles |
| Game studio | home, films (as games), film (as one game, places as its worlds), short (as a small game or expansion), technology (as engine), tamarack (as the engine licence), careers, internships, leadership, story, events, faq, legal, 404 | hero (next game), banners (a launch, an update), tiles (earlier games), careers composite, tiles (smaller titles, the engine) |
| Visual effects or post-production house | home, films (as projects), film (as a case: the shots, the sets), technology (as pipeline), tamarack (as a tool the house licenses or a service), careers, internships, leadership, story, faq, legal, 404 | hero (a recent project), banners (two projects), tiles (three more), careers composite, tiles (the pipeline, a tool) |
| Theatre, opera or dance company | home, films (as productions, tabs for this season and past), film (as one production: scenes as places, trailers), events (as performances), story, leadership, careers, faq, legal, 404 | hero (the next opening), banners (two productions this season), tiles (past productions), composite (the company and how to join), tiles (education, touring) |
| Children's book or picture-book publisher | home, films (as books, tabs for picture books and novels), film (as one book: spreads as places), short (as a story to read aloud with a video), events (as readings), careers, story, faq, legal, 404 | hero (the next book), banners (two new books), tiles (backlist), composite (illustrators and submissions), tiles (readings, teaching notes) |
| Toy-free entertainment brand: a park, an attraction, a museum of moving image | home, films (as exhibits or rides), film (as one exhibit: rooms as places), events, story, careers, faq, legal, 404 | hero (the new exhibit), banners (two shows), tiles (permanent rooms), composite (visit and work with us) |

Use this style for organisations with a catalogue of picture-led work. It suits brands whose own pictures are rich enough to carry the colour; for a text-heavy product or a shop of many small items, choose another style.

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Header | `.site-header`, `.wordmark`, `.nav-list`, `.nav-item`, `.nav-top` (`aria-current="page"` on the active group), `.drop`, `.drop-h`, `#theme-toggle`, `#menu-open`, `#menu`, `.menu-group` | White, not sticky. The serif wordmark (live text, uppercase by CSS) on the left; four groups (Films, Craft, Studio, Join us) on the right, each with a small dropdown of three or four links under a grey label. Below 900px the groups move into `#menu`. |
| Hero | `.hero`, `.hero-media`, `.hero-in`, `.hero-title`, `.hero-note`, `.cta`, `.play`, `.is-tech` | Every content view. A full-bleed picture with the arched bottom and its grey rim; a title of one to three words; on home a link with the film's name and date; on careers a soft `.cta`; on film pages a round play button. |
| Banner | `.banner`, `.banner-in` | A 4:1 picture link; a white tracked title and one line at its left. Two in a row with a 6px gap. |
| Tiles | `.tiles`, `.tile` | Three 4:3 picture links with a centred white title and an optional small year or kind. |
| Careers composite | `.promo`, `.promo-side`, `.promo-main`, `.in` | Two stacked tiles beside one large picture link carrying a heading, two lines and an underlined link. |
| Filter tabs | `.tabs` with `button[data-kind]` or `button[data-team]` (`aria-pressed`), `#film-count`, `#job-count` | Tracked capitals; the active one in ink with a hairline under it. The count below says how many are shown ("8 films", "1 position"). |
| Posters | `#posters`, `.posters`, `.poster[data-kind]`, `.poster-art`, `figcaption` | 2:3, five across, the title printed in white capitals in the lower third over a bottom shade; caption "Title • Year". Shorts and features share one grid, filtered by `?kind=`. |
| Film page | `[data-film="title" / "when" / "img" / "tagline" / "synopsis"]`, `img[data-shot]`, `img[data-sketch]`, `.intro`, `.band .videos`, `.video`, `[data-play]`, `.strip`, `#places`, `.place`, `.circle`, `.thumbs`, `.thumb` | Hero, the tagline and synopsis centred, a grey band of three clips, a title strip ("From the sketchbook"), then three places on alternating bands: a circle picture, an h3, a paragraph, four pencil sketches. A film in `FILMS` may list `views` (other camera positions, used by the clips, the strip and the place circles) and `sketches` (used by the small crops); without them every slot falls back to the film's one still, zoomed. |
| Short page | `[data-short="title" / "img" / "meta" / "synopsis" / "clip"]`, `.meta`, `.video.is-center` | Hero, a centred trailer with a large play ring, a meta row in tracked capitals between two hairlines, the synopsis. |
| Technology | `.lead-split`, `.split`, `.media`, `.r-wide`, `#quire`, `#research`, `.acc.is-chevron`, `.photo-card.is-dark` | A headline and two paragraphs; split rows on alternating bands; a wide 12:5 picture; a compact accordion of papers; a picture with a short block on its darkened left. `?at=quire` and `?at=research` scroll to those sections. |
| Product and licence | `data-view="tamarack"`, `.split.is-flip`, `.tiles`, `[data-form="licence"]` | Hero in pale blue, what it does in two split rows, three tiles of features, then the licence request form on a grey band. |
| Careers | `.narrow.center`, `.eyebrow`, `.photo-card`, `.glass`, `#positions`, `.jobs`, `details.job`, `.tag`, `.acc.is-quiet` | A centred statement, a grey band about the teams, a glass card on a wide picture, positions filtered by team, then two quiet accordions (benefits, how hiring works). `?at=positions` scrolls to the list. |
| Early careers | `data-view="internships"`, `.split.row`, `.is-flip`, `[data-form="interest"]` | Programmes as split rows with quiet accordions inside, a centred headline, one more split row, then the interest form. |
| Leadership | `.lead-grid`, `.leader`, `.portrait` | Two leaders large side by side, a hairline, then six across with name and title. Portraits are faceless clay stand-ins (`portrait-1` to `portrait-4`) until the user supplies photographs. |
| History and events | `.years`, `.sec` rows of `.split`, `.collage` | One row per year or event on alternating bands; a picture (or a collage of four) and a large heading with a paragraph and, for events, the date, place and one link. |
| FAQ | `.narrow`, `.acc`, `details`, `summary`, `.answer` | One column of questions with plus icons and stronger hairlines. |
| Form | `.form`, `.field`, `.input`, `.err`, `.check`, `[data-success]`, `[data-echo]`, `[data-again]` | Square 48px fields with labels above, errors in reserved space below, one black submit; on success the panel replaces the form and echoes the name. |
| Player | `#player` (`<dialog class="player">`), `[data-player]`, `[data-close]`, `.bar` | The trailer still at 16:9 on a dark veil with a caption and a 12-second progress bar. Swap in a real `<video>` when the user has one. |
| Footer | `.site-footer`, `.foot-band`, `.foot-grid`, `.social`, `.foot-h`, `.foot-legal` | Pale grey band: a follow row of round icons, then four columns of small muted links with bold tracked headings; below it a white strip of legal links and the copyright. |
| Legal and 404 | `data-view="legal"`, `data-view="404"` | Plain text in the narrow column with no hero; the 404 is one heading, one line and a button home. |

## Routing and state

- Routes: `#/`, `#/films`, `#/films?kind=feature|short`, `#/film/<slug>`, `#/short/<slug>`, `#/technology`, `#/technology?at=quire|research`, `#/tamarack`, `#/careers`, `#/careers?at=positions`, `#/internships`, `#/leadership`, `#/story`, `#/events`, `#/faq`, `#/legal`. Anything else shows the 404 view.
- The film filter lives in the URL (`?kind=`), so a filtered list can be shared and the back button restores it. The positions filter is local to the page.
- `GROUP` maps each view to its header group for `aria-current`; `TITLES` sets the document title ("Filmography | Fennmoor").
- Opening a route scrolls to the top; `?at=` scrolls to its section after the view renders.
- The theme choice is stored under `fennmoor-theme`; with nothing stored the page follows the system.
