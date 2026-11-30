# Style guide: Linear style

The look in one sentence: a near-black canvas, medium-weight headlines set left in two short lines, pill buttons, hairline columns, and the product's own interface resting on a softly lit floor.

## Tokens

All values live as CSS custom properties on `:root` (dark, the default) and `:root[data-theme="light"]` in `assets/template.html`, and as data in `tokens.json`.

| Token | Dark (default) | Light | Use |
|---|---|---|---|
| `--bg` | near-black, almost neutral | white | page background |
| `--surface` / `--surface-2` / `--surface-3` | three small steps lighter | near-white and two soft grays | panels, inputs and the search pill, hover and chips |
| `--text` / `--text-2` / `--text-muted` / `--text-faint` | near-white / light gray / mid gray / dim gray | ink / dark gray / gray / light gray | headings / article and lead text / descriptions and nav / dates, captions and figure labels |
| `--border` / `--border-soft` / `--border-strong` | white at 8% / 5% / 12% | ink at 8% / 5% / 13% | hairlines between columns and rows / fields / floating panels |
| `--accent` / `--accent-text` | light gray / near-black | ink / white | the primary pill button |
| `--ghost` | white at 5% | ink at 5% | the secondary pill button |
| `--brand` / `--brand-strong` | periwinkle / indigo | deeper versions | text links in tables, switches, mentions, chart fills, the app's sign-in button |
| `--signal` | warm orange | deeper orange | the newest dot on a timeline, the 404 label |
| `--lit-1` / `--lit-2` | white at 5% / 30% | ink at 2% / 9% | the lit floor under the product window and at the top of feature panels |
| `--art-bg` / `--art-ink` | near-black / white at 50% | the same (art plates stay dark) | line-art plates on cards, changelog entries and articles |
| `--tint-*` | lilac gradient, lime, paper, ember, cobalt, sky | the same | quote cards and customer tiles only |

Color is rare and placed. The page is grayscale; indigo appears in small interface details, orange marks "now", and full color shows up only as tinted quote cards and customer tiles.

## Typography

- **Inter** for everything readable, with `cv01` and `ss03`. **JetBrains Mono** only for small uppercase labels (`FIG 0.1`, dates, feature tags, numbered lists) and IDs inside the product window.
- Headlines of 40px and up are weight 540 with letter-spacing -0.03em; smaller titles are 510 at -0.022em. Line-height 1.0 to 1.05, and almost always broken by hand into two short lines ("Triage<br>and routing"). Never bold, never light, never gradient.
- Scale at 1440px, measured: home display 64px; feature-page hero and closing call to action 72px; page heads (pricing, customers, changelog, contact) 48px; section titles 48px; card titles 20px; feature-cell titles 15px at 510. On phones: display 38px, section titles 24px, page heads 32 to 48px.
- Articles and stories: centered title 48px at 590, subheads 24px at 590, entry titles in the changelog 32px at 590, body 17px with line-height 1.6 in `--text-2`.
- Body 15px, line-height 1.6, letter-spacing -0.011em. Section leads 24px in `--text-2`. Small text and nav 13px.
- Statements: one H2-size paragraph in two tones, the first sentence in `--text` and the rest in `--text-muted` ("A new kind of support tool. Purpose-built for…").
- Uppercase monospace labels are 12px with normal tracking. They mark figures, dates and tags; they are not eyebrows above section titles. The feature-page eyebrow is plain 15px muted text.

## Spacing, layout and radius

- Page width 1280px; the product window stage widens to 1344px; articles, stories and changelog entries sit in a 624px column. Gutters scale from 20px to 80px.
- Sections are tall (88 to 176px of vertical padding) and separated by full-width hairlines.
- The hero is left-aligned. Section heads are two columns: the title on the left, a 24px lead and a "Learn more" link on the right. Story and article heads are centered. The closing call to action is centered.
- Columns are split by vertical hairlines instead of boxes: the three figures, pricing plans, customer and journal grids, stats, the "more features" row, the section footer link groups.
- Radius: pills (999px) for every button, switch and the search field; 12px for panels, windows and the feature-cell grid; 8px for quote cards, art plates in entries and fields; 4px for card thumbnails and customer tiles.

## Surfaces and depth

- The canvas is flat. Depth comes from small surface steps, 8 to 12% hairlines, and one soft shadow on floating panels (`0 2px 32px` at 25% black).
- The product window sits on a lit floor: a gradient from transparent to white at about 30% behind and below it, like light from below a table. Feature panels get the same light from the top. This is the only "glow" in the style, and it is neutral gray.
- Art plates (line drawings on near-black) stay dark in the light theme, like printed plates.

## Signature elements

Keep at least five on the home page.

1. **The product window on a lit floor.** The real interface in HTML: a workspace sidebar, an inset main panel with the selected item, activity and comments, and a floating agent panel. Wide, close to full width.
2. **Left-aligned medium headlines in two lines.** 540 weight, -0.03em tracking, plain color.
3. **Hairline columns.** Plans, grids, figures and stats divided by vertical 1px lines, no cards.
4. **Pill buttons.** Light-gray primary, translucent secondary, both without borders.
5. **Line-art figures.** Thin isometric drawings of the product's own things (for the sample: an inbox tray, a routing table, keycaps), envelopes and flow diagrams, labelled `FIG 0.1` in monospace.
6. **Two-column section heads with interface vignettes.** A floating thread over a fading board, a row of agent panels, a timeline with a chart.
7. **The changelog timeline.** Dots on a hairline, the newest one orange; on the changelog page, a vertical line beside the dates.
8. **Tinted quote cards.** A lilac gradient card next to a lime or paper card, dark text, the only big color on the page.

## Components

- **Header:** 72px, translucent with a 20px blur and a bottom hairline. Brand on the left; up to six 13px muted links on the right, a short vertical rule, a small theme icon, a quiet "Log in" and a small primary pill; phones keep "Log in", the pill and the menu button. Under 1000px the links move into a full-screen menu with grouped large links. A moon and sun switch also sits at the bottom left of the footer.
- **Section foot:** a muted "Features" label, then two link groups with plus icons, split by a hairline.
- **Feature cells:** a 2×2 grid with 1px gaps that show the border color, each cell a vignette, a 15px title and a muted sentence.
- **Pricing:** plan name 24px at 590, a price line, a hairline, a "Billed yearly" switch (indigo when on) or a note, a hairline, check-circle list, and pill buttons at the bottom. The featured plan is the one with the primary button. Below: a logo row and a comparison table with group titles and vertical hairlines.
- **Customer tiles:** 16:9 at 4px radius, a solid tint, an art plate or a desaturated photo, with the customer's name set as type (white on photos).
- **Changelog entry:** date with a dot in a 327px column, then a 624px column: 32px title, a dark art plate or interface snippet, text, subheads, and "Improvements" and "Fixes" disclosures.
- **Forms:** no card. Labels 13px muted above fields on `--surface-2` with an 8px radius and a 5% border; errors reserve their line; a primary pill and a short note side by side. Contact is two columns split by a hairline; sign-up stands alone without the site header and footer: a back link, the mark, a title, a stack of pills (indigo first, neutral below), then the email form.
- **Footer:** the mark alone in the first column, five columns of 13px links with white headings, legal links on a last row.

## Do and don't

- Do show the product as interface. Use line art for ideas the interface cannot show (speed, structure, limits).
- Do keep the page grayscale. Don't add colored glows, gradient text, neon outlines or colored section backgrounds.
- Do keep buttons as neutral pills. Don't make marketing buttons indigo; indigo is for the app's own controls.
- Do divide with hairlines. Don't wrap every block in a card with a shadow.
- Do use monospace for figure labels, dates, tags and IDs. Don't set paragraphs, headlines or eyebrows above section titles in monospace.
- Don't center the hero, don't use bold or light headline weights, don't use emoji, device mockups, stock photos or bouncy motion.

## Voice

Confident, short and concrete. Headlines name the job ("Triage and routing", "Answer the queue before it grows"). Leads state the outcome, then the mechanism. Numbers must be real or clearly marked as drafts. No exclamation marks, no em dashes, no "revolutionary", "next-gen" or "supercharge", no lorem ipsum.
