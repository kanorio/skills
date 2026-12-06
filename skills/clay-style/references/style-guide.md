# Style guide

The look in one line: calm white software pages in a round, tightly set grotesk, opened by a sunlit scene of matte clay toys, carried by pastel panels and bright solid cards, and closed by the same clay skyline on every page.

Everything here is already in `assets/template.html`. Change values in the `:root` and `[data-theme="dark"]` blocks, never inside components.

## Tokens

| Token | Light | Dark | Use |
| --- | --- | --- | --- |
| `--bg` | `#ffffff` | `#0e100f` | page |
| `--surface` | `#f6f4ef` | `#181b19` | footer card, plans, bento, form cards, logo tiles |
| `--surface-2` | `#ece9e2` | `#23271f` | soft buttons, pressed chips |
| `--text` / `--ink` | `#0c0d0f` | `#f2f0ea` | text, ink buttons |
| `--muted` | `#5c616c` | `#a3a89f` | secondary text, captions |
| `--line` | `#e4e1d9` | `#2d312c` | hairlines, table rules, card borders |
| `--spruce` | `#0d4a36` | `#0b3829` | announcement bar, platform band and the full-width careers band |
| `--lime` / `--lime-ink` | `#d6f25f` / `#1d2600` | same | the single bright button, the highlighted table row |
| `--accent` | spruce | lime | primary buttons (white text in light, dark text in dark) |
| `--danger` | `#c62f25` | `#ff8a7d` | form errors |

**Pastel tones** (classes `.t-sky`, `.t-peach`, `.t-butter`, `.t-blush`, `.t-mist`, `.t-mint`, `.t-violet`) set two variables: `--tb`, a pale background, and `--tc`, a deep ink of the same hue. A panel uses `--tb` as its fill and `--tc` for the second half of its headline, its pill label and its button. In dark mode the backgrounds turn into deep tinted surfaces and the inks into light tints, so the same markup works.

**Saturated card colors** (classes `.s-cobalt`, `.s-spruce`, `.s-magenta`, `.s-violet`, `.s-coral`, `.s-sun`, `.s-lime`, `.s-sky`, `.s-pink`, `.s-ink`, `.s-lilac`, `.s-teal`, `.s-mint`) set `--sb`, the fill, and `--sf`, a text color that passes 4.5:1 on it. They stay the same in both themes. Use them for quote cards, plan heads, customer tiles, blog thumbnails without a picture, event posters, integration icons, seals and team initials.

Radii: controls 8px, cards and media 16px, panels 24px, footer card and story band 32px, pills 999px. Shadows: `--shadow-card` for floating cards (logo card, table window, prompt box), `--shadow-overlay` for menus. Motion tokens are in `motion.md`.

## Typography

Hanken Grotesk for everything readable, DM Mono 500 for small capitals and numbers in tables.

| Class | Size | Weight | Tracking | Use |
| --- | --- | --- | --- | --- |
| `.d1` | 46 to 88px | 570 | -0.04em | the home hero headline only |
| `.h1` | 42 to 72px | 560 | -0.032em | page titles |
| `.h2` | 32 to 48px | 520 | -0.035em | section heads |
| `.h3` | 24 to 32px | 580 | -0.022em | panel headlines |
| `.giant` | 60 to 184px | 600 | -0.048em | the customers hero title over its scene |
| body | 15px / 1.55 | 450 | 0 | text |
| `.lead` | 17px / 1.5 | 450 | 0 | intros under titles |
| `.eyebrow` | 12px | 650 | +0.09em caps | footer column heads, small kickers |
| `.mono` | 11px | 500 | +0.04em caps | dates, labels, stat captions, table numbers |

Headlines are tight (line-height 1 to 1.1) and balanced with `text-wrap: balance`. Body text never goes below 13px except mono captions.

## Two-tone headlines (signature)

Each pastel panel's headline is two clauses; the second is wrapped in `<span class="tc">` and takes the panel's deep tone: "Stop signing data deals, <span class="tc">start spending credits</span>". Section heads on white may do the same with `.tc` inside a `.t-*` wrapper. Write the first clause as the promise and the second as the proof or the twist. Break the line between them on desktop (`<br>`), and let it wrap freely on phones.

## Layout and spacing

- Content width 1280px (`.wrap`), 32px gutters, 16px on phones.
- Sections are `.sec` with 104px top and bottom padding; centered heads (`.head`) sit 44px above their content, max 780px wide.
- Feature panels are a two-column grid (copy left, render right) with 40px padding and 48px gap; the proof line and buttons sit at the bottom of the copy column.
- Grids: four columns for plans, customer tiles and seals, three for integrations, bento and blog cards, two for platform cards and forms. Everything stacks to one column under 600px, except the logo card and the team (two columns).
- Bands (`.band`, `.sband`, `.bleed`) are the only full-color blocks inside the page width; they start 24px below the header and carry the page title. Company pages (careers, about) open on `.fband` instead: a full-width color band from edge to edge with the title centered and one tilted clay render poking out of its lower right corner.

## Surfaces and depth

The page is white or near-black. Depth comes from color fields, not shadows: pastel panels, saturated cards and the warm `--surface` gray. Only three things float with a shadow: the logo card that overlaps the hero, the product windows (`.win`, `.log`) and the prompt box. Product screens are drawn in HTML: white windows with a title bar, a hairline table, mono numbers, one row highlighted in lime and a small activity log beside it.

## Signature elements

1. **The clay hero.** A wide clay landscape fills the first screen with a slow drift; a dark gradient rises from the bottom left so the white headline (`.d1`) and the short side paragraph read clearly; a white button and a lime button sit side by side.
2. **The logo card.** A white rounded card overlaps the hero's lower edge by about 100px, with a centered line of social proof and a grid of gray tiles: customer wordmarks in different type treatments, with two or three stat tiles mixed in.
3. **The live table.** Centered play tabs (lime when selected) above a pastel stage holding a product window and an activity log, so the product explains itself.
4. **Pastel feature panels.** A pill label with a small diamond, a two-tone headline, a short paragraph, a proof line with customer glyphs at the bottom, and a toned button with a white one; a square studio render on the right.
5. **Saturated cards.** Quote cards in a horizontal rail, every second one opened by a big number; plan heads; customer tiles with a large stat and, on at least half of them, a small square clay render in the upper right corner (the rest keep a faint rounded shape).
6. **The closing call to action and skyline.** A centered two-line headline with ink and outline buttons, then a wide clay skyline: kites and balloons drift over the top of a cloud bank, and the footer, a warm rounded card inset about 64px from each side, floats over the clouds so the scene stays visible above it, on both sides and below.
7. **The scalloped seal.** Security and compliance claims sit inside a scalloped badge in a saturated color, lifted off the card by a soft drop shadow and a light highlight in its upper left so it reads as a pressed clay token, with a short line under each.
8. **The color stripe.** A strip of eight saturated colors closes the green platform band.

## Components

- **Buttons:** 40px high, 8px radius, 14px text with an arrow icon that nudges on hover. `.btn-ink` (primary on white), `.btn-lime` (one per screen), `.btn-white` (on dark or colored fields), `.btn-line` (secondary), `.btn-soft` (header), `.btn-tone` (in a pastel panel, uses `--tc`).
- **Pill label (`.pill`):** 24px, filled with the panel's deep tone, tiny tracked capitals and a diamond icon.
- **Tags (`.tag`):** 22px, 6px radius, toned background, for topics and categories.
- **Chips (`.chip`):** 34px outlined filters; the pressed one fills with ink (or lime in `.chips-lime`).
- **Segmented switch (`.seg`):** gray track, white pressed button; for monthly or yearly, grid or list, sign up or log in.
- **Header:** announcement bar in spruce with a bordered tag and a lime link button; sticky white header with wordmark, dropdown menus (two-column panels with icon tiles), log in, a soft demo button, an ink start button and the theme toggle. Under 1120px the menus move into a full-screen sheet.
- **Footer:** five link columns, a bottom row with the wordmark, the legal line and round social icons.
- **Forms:** labels above 42px inputs, a reserved 20px error line under each field, a success panel that replaces the form.
- **FAQ:** `details.q` rows with a plus that turns into a cross.

## Do and don't

- Do keep one clay scene per page head at most (home hero, customers hero) and the skyline under the footer; inner pages open on color bands or plain white.
- Do keep every render matte, warm and toy-like; one subject per square render, set on a plinth or a soft studio floor.
- Do draw product screens as tables, logs, toggles and charts in HTML, never as pictures.
- Do mix pastel panels and saturated cards; never put a saturated card inside a pastel panel.
- Don't use photos, people, flat vector illustrations or gradients as decoration.
- Don't use lime for text on white or for more than one button per screen.
- Don't add drop shadows to panels or cards; only floating windows have them.
- Don't set headlines in all caps or in the mono face.

## Voice

Plain, confident and specific: short sentences, real numbers, the outcome before the feature. Headlines read like a promise in two halves ("Draw the play once, run it every hour"). Buttons are verbs ("Start free", "Book a demo", "See how a relay runs"). A little warmth is welcome in small places (the 404, the careers band), never jokes about the customer's work. American English, sentence case, no exclamation marks.
