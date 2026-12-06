# Pages

## Recipes

Pick the closest recipe, keep the order inside each view, and drop views the brief cannot fill. Header, menu, stream, project, footer and 404 always ship.

| Practice | Views |
|---|---|
| Architecture practice with several studios (the sample) | home (stream), project, method, studios, journal, post, ledger, jobs, legal, 404 |
| Small studio of one to ten people | home, project, method (with the people as a roster below), journal, legal, 404 |
| Landscape or urban design office | home (sorted by setting: shore, street, park, plan), project, method, ledger (as ecology), studios, jobs, legal, 404 |
| Furniture, lighting or object studio | home (sorted by material; the place line becomes the maker or the year), project (details and drawings in the reel), journal, method, legal, 404 |
| Research or planning group | home (sorted by stage: study, proposal, built), project (diagram first), journal (talks and publications), method, studios, legal, 404 |

Routes are hash routes: `#/` (the stream), `#/work/<material>` and `#/work/<material>/<stage>`, `#/search/<words>`, `#/project/<slug>`, `#/journal`, `#/journal/<year>` or `#/journal/<slug>`, `#/method`, `#/studios` and `#/studios/<discipline>`, `#/ledger`, `#/jobs`, `#/legal`. Unknown routes show the 404 view. Each view has an entry in `TITLES`; projects and journal entries take their own name. Every route works as a deep link and with the back button.

## How the work is sorted

The sample sorts the stream two ways at once: by the main material across the top (Timber, Masonry, Concrete, Reuse) and by stage in the hover row (Finished, On site, In design). Sort the user's work by whatever a visitor would actually ask about it, and keep the axes small: three to five top words, two to four second-row words. Material and stage, setting and scale, client type and decade all work. Do not copy another practice's discipline list.

## Shared parts

- **Header** `header.top#top`: `button.mark#menu-btn` (the `svg.wordmark` outline and `.bars`; `aria-expanded` and `aria-controls="side-nav"`), `nav.cats` (each `.cat[data-material]` holds a top link and a `.subs` row whose first link is "View all", then only the stages that have work in them), `.top-end` with `form.search` (`#q` as a combobox, `ul.suggest#suggest`), `#theme-toggle` and the phone `#filter-btn`. Categories and search only show on project views (`body[data-section="projects"]`).
- **Menu** `nav.side-nav#side-nav`: six links (Work, Method, Studios, Journal, Ledger, Jobs); the current one gets `aria-current="page"`. Contact details live in the footer accordions, not in a menu entry.
- **Filter sheet** `dialog.sheet#filters`: phones only; the script copies the search form (`#q2`, `#suggest2`) and each material with its stages into `#sheet-body`.
- **Footer** `footer.foot#footer`: `details.acc` for Email (`#acc-email`), Office (`#acc-office`, one nested `details` per studio), Social and Legal; then `a.back-top`.
- **Sprite**: the hidden `<svg>` that opens the body holds `ic-mark` (the practice mark), one `<symbol id="ic-<name>" viewBox="0 0 38 38">` per project, and the stroke icons (`i-search`, `i-filter`, `i-close`, `i-mail`, `i-link`, `i-arrow`).

## Home: the stream (`#/`, `#/work/…`, `#/search/…`)

1. `h1#stream-title.sr-only`: "Work by …", rewritten for a material, a stage or a search. There is no visible count or Clear row: the filtered column is the answer, and the current category carries the dot.
2. `ol.stream#stream`: one `li` per project with `data-slug`, `data-material`, `data-stage` and `data-tags` (words search should find: settings, programmes, timber species). Inside, `a.work-link` to `#/project/<slug>` with `.work-cap` (`svg.ic > use[href="#ic-<name>"]`, `.work-name`, `.work-place`) and the picture (`img[data-pic="<key>"]`, the only place its file is named). Objects leave out the place.
3. `p#stream-empty`: "Nothing here yet" with a button back to all the work.

Order the stream by what the practice wants seen first, not strictly by date. Lead with the best picture.

## Project (`#/project/<slug>`)

- `aside.proj-side#proj-side`: the project mark, `h1`, `.proj-place`, `dl.facts` (Stage, Material, Size, Commissioned by) and `.share` (a mailto link and `#copy-link` with `#share-msg`).
- `div.reel#reel` (tabindex 0, scrolls sideways on wide screens; the mouse wheel moves it): `figure.r-hero` (the stream picture again, `data-img`), `.r-text` (two short paragraphs), a second picture, `blockquote.r-quote` (one sentence, a named speaker and role), `figure.r-diagram` (an inline SVG site plan on `--diagram`: ground, water, the building and two or three labels), more `.r-text`, a third picture, `.r-credits` (Drawn by, Engineers, Lighting, Commissioned by; reels built from `PROJECTS` list Drawn by and Commissioned by), `a.r-next` and `.reel-hint`.
- The first project is written out in full. Every other project is built from `PROJECTS` (size, client, text, quote, team) with the stream picture as the hero; stage and material come from the stream entry. Give the best projects full reels in markup; the rest can stay short.

## Journal (`#/journal`, `#/journal/<year>`) and entry (`#/journal/<slug>`)

- Journal: `.page-head > h1.title#journal-title`, then `.with-side`: `nav.side` (All years and one link per year, `data-year`) and `#news-list` of `article.news-item[data-year][data-slug]`: `time` (`28.11.2026`), `a.news-pic` (a large picture, `data-img`), `h2` linking to the entry, `.news-text.clamp#nt-n` (two to four paragraphs, faded after about eight lines) and `button.more` ("Read more +", `aria-controls` the text).
- Entry: the same side index, then `article.post`: `h1#post-title` (uppercase), `time#post-date`, `.post-cols#post-body` (newspaper columns), `figure.post-pic` (a small picture), `a.back`. The script fills it from the journal row with the same slug, so every entry needs only its list row.

## Method (`#/method`)

`.page-head` with the title, `.cols` of two short columns (what the practice is, how it works, where the name comes from) with a signature line, `figure.about-pic` (one wide picture), then one block per working habit: an uppercase `h2`, a two-column paragraph and a `.strip` of three pictures with `figcaption.sq` captions linking to projects.

## Ledger (`#/ledger`)

`.page-head`, then three to five `.commit` blocks: a picture, a small uppercase label ("Timber first"), a paragraph with one measurable promise, and "Read more +" if it runs long. Use this view for any commitment page: carbon, ecology, community, education.

## Studios (`#/studios`, `#/studios/<discipline>`)

`.people-head` with the title, `.with-side` (Everyone and one link per discipline, `data-field`), then `#people`: one `h2.roster-label` and `ul.roster` per studio. Each `li[data-field]` is a `details` whose `summary` holds `.plus`, the name and the grey `.role`, and whose `p.bio` says what the person leads and one fact about them. People whose field is not in the index (operations, for example) show under Everyone only. No portraits by default.

## Jobs (`#/jobs`)

`.page-head`, `.cols` (how many people, where, what the practice looks for), a `.strip` of studio pictures captioned with the studio name, `h2` Open roles, two `select` filters (`#job-studio`, `#job-level`), `table.jobs#jobs` (`tr[data-studio][data-level]`: role link with `data-role`, level, studio), `#jobs-empty` with `#jobs-reset`, then `h2#apply` and `form#apply-form[data-form]` (name, email, role select including "Open application", a portfolio link, an optional note) with `.error` spans and `div.done#apply-done` (the practice mark, a thank-you with the first name, "Send another"). A role link fills the role and moves to the form.

## Legal, 404

- Legal: `.page-head`, then short sections (Privacy, Speaking up, Company) in one narrow column with the registered name and address.
- 404: `.nf-code` "4", the practice mark, "4"; a small "Not found" label and a link back to the work.
