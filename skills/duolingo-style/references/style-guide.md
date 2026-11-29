# Style guide: Duolingo style

The look in one sentence: a white page, chunky lowercase green headlines, buttons and tiles with a thick bottom edge that sink when pressed, flat cartoon characters that take turns on the left and the right, and bright full-width bands of green and navy.

## Tokens

All values live as CSS custom properties on `:root` in `assets/template.html`, written as `light-dark(light, dark)` so one line holds both themes; `tokens.json` has the same values as data. Change them there, never inline. The theme follows `color-scheme`: `:root` uses `light dark` (the system setting), and `data-theme="light"` or `"dark"` on `<html>` pins one.

| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--bg` / `--surface` | white / white | deep blue-gray / one step lighter | page, cards and inputs |
| `--surface-2` | cool off-white | lifted blue-gray | input fill, hovers, soft panels |
| `--text` / `--text-muted` | soft charcoal / slate | near white / blue-gray | body and sentence-case titles / leads, captions, labels |
| `--border` / `--border-strong` | light gray / gray | the same roles in dark | every 2px border, rule and 4px edge / locked stops |
| `--heading` | leaf green (3.4:1, headline sizes only) | bright leaf green | lowercase headlines |
| `--accent` / `--accent-edge` / `--accent-text` | bright green / darker green / deep green | the same roles | primary buttons, done stops, unit banners, progress |
| `--accent-soft` / `--accent-ink` | pale green / green ink | dark green / light green | correct answers, kickers |
| `--sky`, `--sun`, `--tangerine`, `--berry`, `--grape` (+ `-edge`, `-soft`, `-ink`) | five toy colors | the same, softer washes | word bubbles, blog covers, selections, the wrong-answer bar, avatars |
| `--link` | clear blue | light blue | secondary button labels, text links, FAQ group titles, breadcrumbs |
| `--band` | mid leaf green | forest green | the full-width green band (white headline passes 3:1 at headline size) |
| `--navy` / `--navy-2` / `--navy-text` / `--navy-muted` | very deep navy / one step lighter | the same, a touch lighter | the family band and the whole pricing page; white buttons on navy carry a sky label |
| `--hill` / `--hill-text` | bright green / deep green | forest green / near white | the hill and the home footer |
| `--edge` | 4px | 4px | the 3D bottom edge everywhere |

Green carries the brand: headlines, primary buttons, progress, the green band, the hill. Sky blue means "selected" and "secondary" (chips, choices, the current nav link, outline button labels, the phone frame). Berry means "wrong" and hearts. Sun means rewards and XP. Tangerine is the streak. Navy means "paid": the family band and the pricing page.

**Labels on bright fills are a deep shade of the same hue** (`--accent-text`, `--sky-text`), not white. White on bright green or sky fails WCAG AA at label sizes; the deep shade keeps the cheerful fill and passes in both themes. White is fine on navy and on `--band` at headline size.

## Typography

- Two families, two kinds of heading.
  - **Fredoka 700, lowercase**: section headlines (`.title`), page headlines (`.h1`), the finale and results (`.display`), the wordmark, prices and big numbers. Short, no period: "streaks that stick", "how your free trial works". A period only when the line is a run of short sentences: "no commitment. cancel anytime."
  - **Nunito 800, sentence case** (`.ui-title`, `.h3`, `h3`): the home hero line, product and course names, card and plan titles, article subheads, FAQ titles, the help-centre and about headlines, lesson prompts.
- Write lowercase headlines lowercase in the markup (no `text-transform`), so names keep their capitals in body text.
- Sizes: display up to 4rem (64px) at -0.02em; section headline up to 3rem (48px); page headline up to 3.25rem; blog and article headlines 2.5rem; hero line 2rem; article subhead 1.5rem; card title 1.1875rem.
- Body: 17px, line-height 1.5, weight 500. Leads are a size up and muted.
- Labels: Nunito 850, 12 to 15px, uppercase, about 0.06em tracking. Used on buttons, navigation, chips, kickers, meta lines, section labels and the strip. This is the only uppercase in the style.

## Spacing, layout and radius

- Page width 1120px with a fluid gutter; the course list sits in 940px, articles and the FAQ in 680 to 760px, the lesson in 760px.
- Sections are tall: 64 to 120px. Between two white sections use white space or a 2px rule in `--border` (`.rule`); colored bands (green, navy, navy-2) run full width.
- Home feature rows are a two-column grid, text and drawing, and every second row is flipped. On phones they stack and center.
- Radius: 12px for buttons and inputs, 16px for cards, tiles, covers and banners, 24px for soft gray panels, 38px for the phone frame, 50% for path stops and avatars, 10px for word bubbles. Nothing is square, nothing is a full pill except the progress bar.

## Surfaces and depth (the 3D edge)

There are no soft shadows. Depth is one solid edge under the object:

- **Buttons:** `box-shadow: 0 4px 0 <darker shade>`. On `:active` the button moves down 4px and the edge disappears, so it sinks.
- **Cards, tiles, chips:** `border: 2px solid var(--border); border-bottom-width: 6px` (2px plus the 4px edge).
- **Path stops:** an 8px edge, sinking 6px when pressed.
- **Word bubbles and unit banners:** a 3 to 5px edge in the darker shade of their fill.
- **Flat surfaces** have no edge: FAQ boxes (2px border all round), soft gray panels, quote cards on the green band, blog covers.
- Only the mobile sheet gets a real shadow (`--shadow-overlay`).

## Signature elements

These make the style recognizable. The home page uses the first six; every other page keeps at least three.

1. **The pressable button.** A solid, rounded rectangle with a darker 4px edge, an uppercase label in a deep shade of its own color, and a sink on press. The secondary button is white with a 2px gray border, a gray edge and a blue label; feature rows and blog posts use it as their call to action.
2. **Lowercase headlines.** Fredoka 700, short, no period, green on white and white on the green band and on navy. Sentence-case titles in Nunito 800 sit beside them.
3. **Characters that take turns.** A mascot and a small cast of kids drawn flat with big eyes, set beside the text and alternating sides down the page, with floating rewards (gems, coins, flames, hearts, stars) around the hero.
4. **The path.** Round 3D stops zig-zagging down a column under bright unit banners: done stops in green with a check, the current stop in a progress ring under a bobbing "start" bubble, locked stops in gray, a chest and a trophy along the way. A tap opens a popover with the lesson and a start button.
5. **The lesson screen.** A rounded progress bar with a light highlight stripe, the mascot with a speech bubble, answer tiles with the 3D edge, and a check bar that turns green ("Nicely done!") or red ("Not quite.") with a Continue button, ending on a results screen with three colored stat boxes. On the home page it appears inside a thick sky-blue phone frame.
6. **Bands and bookends.** Under the hero, a strip of subjects as colored word bubbles with uppercase labels; further down, a full-width green band of white quote cards and a deep navy band for the family offer with one gradient word; at the very end of the home page, a lowercase display line, one big button and a drawing sitting in the dip of a green hill that becomes the footer.
7. **The navy plan page.** Pricing is entirely navy: a white lowercase headline, a billing switch, three plan columns side by side with colored header blocks and tick or cross lists, the featured column raised with a green-to-blue gradient head, a white body and a round check badge, then a stats band and a free-trial timeline.

## Components

- **Header:** white, sticky, a 2px rule under it on every view except home (home gets it once you scroll). The mark and the lowercase wordmark in green, five uppercase links in muted gray (the current one in sky blue with a 3px underline along the bottom of the header), the theme toggle and one small primary button. Below 1000px, or whenever they no longer fit on one line, the links move into a right-side `<dialog>` sheet of 3D cards; header labels never wrap. On the pricing page the header turns navy.
- **Hero:** the character drawing on the left, on the right a centered Nunito 800 line in `--text`, a full-width primary button, a full-width secondary button and one short note.
- **Strip:** a full-width band between 2px rules with arrow buttons; each item is a word bubble and an uppercase label linking to that course.
- **Feature row:** lowercase headline, one short paragraph, an optional outline button, the drawing (or the phone frame) on the other side.
- **Course tile:** a square 3D card with a big word bubble, the course name in Nunito 800 and one muted line; four across under a compact title row with filter chips on the right.
- **Unit banner:** a bright fill with an uppercase kicker, a lowercase title and a small outline button in the same color.
- **Choice tile:** 2px border plus edge, picture or number key, turns sky blue when picked, green when right, berry when wrong.
- **Stats:** flame (streak), gem and heart with a Fredoka number in the matching color.
- **Plans:** see signature 7. `?plan=` outlines a column in sky blue.
- **Signup:** a gray sentence-case question ("I want my child to learn…"), then the form starts with square language tiles, four across.
- **Forms:** 52px fields with a 2px border on `--surface-2`, a sky border on focus, the error under the field in reserved space, chips and tiles for choices, and a success panel with the mascot.
- **FAQ:** a blue uppercase breadcrumb, a centered Nunito 800 headline, then one 2px box per group: the group name in blue bold on the first row, each question a row split by 2px rules with a chevron. A centered question and a sky button close the page.
- **Blog list:** a featured post (uppercase meta, lowercase green headline, outline "Read more" button) beside a saturated cover; then a section label, topic chips and unboxed cards: a saturated cover with a white speech bubble, an uppercase meta line, a Nunito 800 title.
- **Article:** centered head (lowercase green headline, muted lead, uppercase meta), a saturated cover, sentence-case subheads, a pale-sky tip box with the mascot, one sky button inside the text. It ends on a rule with the tags and a share row, then three related notes on the blog's color covers.
- **About:** a green uppercase kicker over a large sentence-case mission line, the story beside a drawing, then promise cards: a big icon centered in a soft gray panel (24px radius), the title, one line and a sky uppercase "Learn more" under the panel; rules between sections.
- **Footer:** on home, a green hill SVG flows into a green footer with deep green text: brand, three link columns, the legal line. Every other view ends on a short footer: a 2px rule, one centered row of uppercase muted links and the legal line (navy on the pricing page).

## Do and don't

- Do keep pages white and let color come from buttons, bubbles, covers, drawings and full-width bands. Use the soft pastel washes for small things (chips, tips, selections), not for whole sections.
- Gradients only in the one gradient word of the family band and the featured plan's head.
- Do give every pressable thing the 3D edge. Don't use soft drop shadows, glass or blur.
- Do write lowercase headlines without a period, and use Nunito 800 for sentence-case titles. Don't set headlines in uppercase.
- Do put labels on bright fills in a deep shade of the fill.
- Do alternate the drawings left and right. Don't stack two rows with the drawing on the same side.
- Do end inner pages on the short footer; keep the hill for the home page.
- Don't use emoji, icon fonts, stock photos of children, real mascots or sharp corners.

## Voice

Cheerful, short and encouraging, written for the grown-up who decides and the child who plays. Say what happens and how long it takes ("about three minutes", "ten minutes a day"). Celebrate only in feedback moments ("Nicely done!", "lesson complete!"); everywhere else, no exclamation marks. No em dashes, no hype ("revolutionary", "the best way ever"), no invented statistics, no lorem ipsum. Be kind about mistakes: "Not quite." rather than "Wrong."
