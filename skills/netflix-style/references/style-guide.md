# Style guide: Netflix style

The look in one sentence: a near-black stage where the artwork does the talking, a tilted wall of posters behind one centered promise and an email field beside a red button, a glowing red arc and curved-screen panels whose lower edge bows upward, rows of posters with outlined rank numbers, red pills that say "Join Now", and white paper pages for signing up, help and the journal.

## Tokens

All values live as CSS custom properties on `:root` (dark, the default) and on `:root[data-theme="light"]` in `assets/template.html`, and as data in `tokens.json`. The light values are also the **paper** palette: views marked `class="paper"` (plans, join, help, journal, article, privacy) use them in both themes. Change tokens there, never inline.

| Token | Dark | Light and paper | Use |
|---|---|---|---|
| `--bg` | neutral near-black | white | the page, the fill of rank numbers |
| `--surface` | one step up | light grey | dialog, menu, poster placeholder, note boxes, the grey band, paper footer |
| `--surface-2` / `--surface-3` | `#2d2d2d`-like / `#414141`-like greys | light greys | FAQ bars / an open FAQ bar and hovers |
| `--glass` / `--glass-line` | white at 8% / 12% | black at 4% / 10% | translucent cards on a title page (info card, episode cards, details) |
| `--chrome` | near-black at 88% | white at 90% | the floating section nav |
| `--text` / `--text-muted` | white / light grey | near-black / mid grey | titles and body / meta, captions, footer |
| `--border` / `--border-strong` | dark hairline / grey | light hairline / grey | dividers / field and box outlines, pill selects, chips |
| `--accent` / `--accent-hover` / `--accent-text` | the red / deeper red / white | the same | every start action, badges, check marks, the arc rim, step rings |
| `--accent-ink` | lighter red | deeper red | red as text: kickers, legal links |
| `--rim-mid`, `--haze` | pink / indigo | pink / pale indigo | the bright middle of the arc and the indigo haze under it |
| `--feat-a`, `--feat-b` | navy to plum | pale lilac to blush | the gradient of the reason cards |
| `--invert` / `--invert-text` | white / black | near-black / white | the Sign In pill, white buttons, the help "Contact Us" button |
| `--field-bg`, `--veil`, `--fade` | black at 72%, 62%, 88% | white at 90%, 74%, 90% | fields over pictures, the wall veil, side fades |
| `--white`, `--black` | fixed | fixed | type on artwork, the journal masthead |
| `--danger`, `--ok` | coral / green | deep red / deep green | errors / success |

The page stays neutral grey; the artwork brings the color. Catalog and title pages carry a soft ambient glow taken from the featured artwork (`.ambient`: the picture blurred about 90px at 36% opacity) that runs down the page and fades out before the footer; translucent cards sit on it. Cards and banners may carry deep gradients (navy to plum reason cards, blue to purple plan cards, a red-to-black banner, a maroon fade behind sign-in). There is one red. White text on it is about 4.6:1.

## Typography

- **DM Sans** runs the interface on a variable weight axis (300 to 900). The interface's middle weight is **600**: DM Sans at 500 reads lighter than the semibold look this style needs, so buttons, Sign in, the section nav, soft section titles, card titles, episode titles and plan names are 600 (about the only 500 left is the giant About type). **League Gothic** is the condensed face for the wordmark, title treatments over artwork and journal headlines. Never use the condensed face for body copy, buttons, nav or labels.
- Landing headline (`.display`): 32 to 56px, weight 800, line height 1.2, tracking -0.01em, centered, two lines.
- Landing section titles (`.h2.soft`): 20 to 24px at 600. Inner-page row and section titles (`.h2`): 24 to 32px at 700. Catalog page titles (`.h1`): 32 to 48px at 900. Form page titles (`.h1.form`): 32px at 700. Help titles (`.h1.help`): 32 to 40px at 800.
- Title treatments (`.tt`): uppercase League Gothic, 0.02em tracking, 0.92 line height: 22 to 30px on posters, 44 to 68px on a title page.
- Rank numbers (`.rank`): DM Sans 700 at 64 to 100px, tracking -0.05em, filled with the page color and outlined in light grey, laid over the left edge of the poster. Not condensed.
- Journal headlines (`.headline`, `.jcard h3`, `.a-body h2`): League Gothic in title case, 30 to 68px with a slight stroke for weight; title names inside headlines are italic. Journal section titles (`.jsec-h`): DM Sans 900, 32 to 48px, tracking -0.02em.
- Kickers and extras labels (`.eyebrow`, `.kicker`): 12 to 13px, 700, tracked 0.12 to 0.16em, uppercase; kickers are red.
- Card and info-card titles (`.h3`, `.feature h3`, `.pc h3`) 24px at 600; episode titles and buttons 600; body 16px at 400; FAQ questions 18 to 24px at 400; captions under posters 14px; the About page uses DM Sans 500 at up to 136px with -0.025em tracking and 300-weight paragraphs.

## Layout, spacing and radius

- **Widths.** Content runs in a centered 1144px column (`.wrap`). Curved-screen panels and the landing hero run nearly full width with a 16 to 48px gutter. Paper pages use narrow columns: 440px for forms, 600px for help, 710px for article text, 1000 to 1200px for the plan cards and the journal.
- **The header** scrolls away with the page; it is never fixed. Its look follows the view through `data-head` on `<html>`: `landing` (wordmark, an outlined Browse box, a small red Sign In, no nav), `inner` (wordmark, search, an outlined Browse menu box, a white Sign In pill), `flow` and `paper` (white bar with a hairline, Sign In as plain text; flow hides the menu), `auth` (wordmark and a hairline only), `masthead` (black bar above the journal masthead), `compact` (an article: no site bar, only the monogram and the controls laid over a small centered journal masthead). Only the section nav on a title page is sticky.
- **Rows** of posters scroll sideways inside the column, 12px apart, about six visible at 1440px, a partial last poster hinting at more; a pill arrow sits just outside the right edge.
- **Rhythm.** Sections are 20 to 40px apart on catalog pages, 40 to 72px on the journal.
- **Radius.** 4px for rectangular buttons, fields, the Browse box and badges; 8px for landing posters and the dialog; 12px for posters on inner pages and thumbnails; 16px for reason cards, plan cards, info and episode cards and banners; 24px for curved-screen panels; pills for Join Now, Sign In on inner pages, selects, chips, search fields on catalog pages and the section nav. Journal pictures are square-cornered.
- **Shadows** only on things that float: the dialog, the menu, the section nav and the docked Join button.

## Signature elements

Keep the poster wall, the arc, the red and the curved screen; keep at least five of the rest.

1. **The poster wall.** A grid of 2:3 posters tilted in 3D (`perspective`, `rotateX`, `rotateY`, `rotateZ`), bled past every edge under a dark veil. It fills the landing hero and the curved screen of a catalog page, and runs faintly behind banners.
2. **One centered promise with an email start.** A two-line headline, one bold price line, a one-line prompt, then an email field with a floating label and a 56px red button with a chevron, side by side on wide screens. The same form returns after the FAQ.
3. **The glowing arc.** Under the landing hero, a wide ellipse whose top edge is a 4px rim from transparent through red and pink and back, over an indigo haze.
4. **The curved screen.** A 24px-rounded panel whose lower edge bows upward in the middle (`.screen`, a radial mask), holding a poster wall or a title's artwork, a left-aligned title, a pill email field and a red **Join Now** pill. On phones a title's screen becomes a 16:9 rounded frame with pause and sound at its lower left and full screen at its lower right, and the wordmark, title, email pill and Join Now center below it. The journal hero and feature band repeat the curve as a white rise.
5. **Outlined rank numbers.** Huge DM Sans digits outlined in grey, laid over the left edge of each poster in the landing row.
6. **Posters with captions and badges.** 2:3 posters with the title treatment, a red monogram in the corner for originals, a red "NEW" corner tag, a red "New episodes" or "Recently added" tab on the lower edge, and the plain title under the poster.
7. **The title page.** A sticky pill section nav, the curved screen with round preview controls, a translucent info card (year, count, rating, format, synopsis beside credits), an Extras row with play circles and duration chips, episode cards with a season pill select, three More Details cards, More Like This, plan cards, a banner, the ambient glow behind it all, and a Join Now pill that docks at the bottom once the screen's own form has scrolled away.
8. **Reason cards and flat FAQ bars.** Four navy-to-plum cards with a glossy pink orb icon in the corner; FAQ questions as flat grey bars with a thin plus that turns into a cross.
9. **Paper pages.** White sign-up steps ("Step 1 of 3", red check list, a 64px full-width red Next), a white help center with a red-to-purple search outline and accordion topic cards, and the journal with a black masthead, condensed headlines, a full-width dark feature band (big picture, title treatment, round Watch and Explore buttons with labels) and red-underlined links.
10. **The sign-in page.** A maroon-to-black fade, a hairline header, one question at a time (email, then password) and a Get help disclosure.

## Components

- **Header:** see Layout. The wordmark is red uppercase League Gothic; on phones inner pages swap it for the red monogram (`#mono`). `#theme-toggle` is in every header.
- **Buttons:** `.btn` red rectangle (48px), `.btn.big` (56px, landing), `.btn.xl` (64px, full width, sign-up flow), `.btn.pill` (48px red pill: Join Now), `.btn.invert` (white on dark, black on paper), `.btn.ghost` (outlined), `.btn.small`. Round buttons (`.round`, 40px) for preview controls; the dialog close is a plain thin X.
- **Fields:** 56px, 4px radius, a 1px grey outline, the label inside floating up on focus. `.field.pill` is the 48px pill version used inside curved screens. Errors float under the field with a round "!" and never move anything.
- **Selects and chips:** outlined pills (`.pick`, `.chip`); pressed chips fill with the text color. The footer language picker is a small outlined box with a globe.
- **Posters:** `article.card` > `a.cover` > `.art` (image, `.orig`, `.corner`, `.flag`, `.tt`) and `.cap`; `.card-meta` only in the catalog grid. Hover zooms the picture 5%.
- **Rows:** `.slider` > `.rail`; the script adds pill arrow buttons that appear only when there is more to scroll.
- **Plan cards (dark):** gradient cards with name, resolution, check lines, price and an optional light tag in the corner. **Plan cards (paper):** white cards with a gradient header (name, resolution, check when chosen) and label-value rows.
- **Dialog:** 680px, 8px radius, picture fading into the panel, title treatment, grey tag chips, synopsis, red Get Started and a text link to the title page.
- **Journal cards:** square picture, condensed headline, grey dek; small four-up cards use 16px bold headlines. The feature band (`.jfeature`) pairs a big picture with a title treatment and round labelled buttons, never a countdown. The Up next card is a fixed black card at the lower right of an article.

## Do and don't

- Do let the artwork carry the color and keep pages neutral. Don't tint page backgrounds with flat brand color; the only page-wide color is the ambient glow from the artwork on catalog and title pages. Put the rest in posters, cards and banners.
- Do use the red for every start action, badges, check marks, step rings and kicker text. Don't use it for headings, body links on dark pages or large fills (the red-to-black banner is the exception).
- Do use pills for Join Now, Sign In on inner pages, selects and the section nav, and 4px rectangles for the landing and form buttons. Don't mix the two inside one form.
- Do give the condensed face to the wordmark, title treatments and journal headlines. Don't set body copy, buttons or nav in it.
- Do keep sign-up, help, journal and legal pages white in both themes. Don't make the whole site dark.
- Do keep rows full (four or more posters). Don't ship emoji, icon fonts or invented rankings.

## Voice

Short, direct and inviting, in the second person. Buttons, nav and section titles are in Title Case with verbs first on buttons ("Get Started", "Join Now", "Sign In", "Trending Now", "More Reasons to Join", "More Like This"); landing headlines, form titles, FAQ questions and body copy stay in sentence case ("Watch how it's made. Then make it yourself.", "Choose the plan that's right for you"). Synopses set a scene in one or two sentences. Journal headlines are in Title Case, may be playful and name titles in italics. No hype words, exclamation marks, countdowns, fake scarcity or numbers that are not real.
