# Style guide: Notion style

The look in one sentence: a pure white page, short bold black headlines, blue buttons, warm gray cards, product views framed in saturated pastel panels, and chunky ink drawings with a dot of red, blue or yellow.

## Tokens

All values live as CSS custom properties on `:root` in `assets/template.html`, and as data in `tokens.json`. Change them there, never inline.

| Token | Light | Dark | Use |
|---|---|---|---|
| `--bg` / `--surface` | pure white | near-black / a step lighter | page, app windows, white cards |
| `--surface-2` | warm light gray | warm dark gray | gray cards, tabs, tiles, the closing band |
| `--surface-3` | barely gray | barely lifted | big library panels, the second plan group, the sign-up backdrop |
| `--text` / `--text-muted` | near-black / mid gray | off-white / light gray | words; muted for leads under small headings, metadata, captions |
| `--border` / `--border-strong` | hairline / control outline | the same roles | white cards, tables, inputs |
| `--accent` / `--accent-hover` | clear medium blue | the same blue | primary buttons, "Learn more" links, checked boxes |
| `--accent-soft` / `--accent-soft-text` | pale blue / deep blue | deep blue / pale blue | the secondary button |
| `--ink` / `--ink-text` | near-black / white | off-white / near-black | the "take it" button on detail pages, badges, pressed pills |
| `--tone-*` | peach, coral, blue, teal, yellow, lilac, cream, rose | deep versions | frames behind product views, covers on cards and posts |
| `--tint-blue`, `--tint-lilac` | almost white tints | deep tints | the featured story, the letter panel, the story hero |
| `--spot-red`, `--spot-blue`, `--spot-yellow` | flat primaries | the same | fills inside illustrations only |
| `--tag-*` | pale database-tag colors | deep | small tags inside product views |

Blue is the action color. Big areas of color come only from the `--tone-*` panels and covers; the page itself stays white.

## Typography

- **Inter** for everything on screen (variable weight, `cv11` and `ss01`). Headlines are **700**, tight and short:
  - Display 64px, letter-spacing -0.033em, line-height 1.0 (page heroes).
  - H1 54px, -0.035em, 1.04 (article titles, list titles like "Stories").
  - H2 42px, -0.036em, 1.14 (section titles, detail page titles).
  - H3 22px, -0.011em; a 26px variant (`.h3-lg`) for panel and group titles.
  - Card titles 15 to 18px at 600.
- Lead paragraphs are 20px with line-height 1.4. Body is 16px with line-height 1.5. Metadata is 12px.
- **Newsreader** (a serif) for quotes and long reading: pull quotes at 32px, quote cards at 18px, the footer line at 16px, article and story body text at 20px with line-height 1.55 in a 700px column. Headings inside articles stay in the sans.
- Eyebrows are small and sentence case: 14px at 600 in the text color, or a 22px muted line above an about page title. Tiny all-caps labels are only for utility text such as "Share this post".
- Headlines are statements, often with a period: "Write clearly. One page at a time." No exclamation marks.

## Spacing, layout and radius

- Two page widths: 1040px for product-style pages (home, teams, about, changelog) and 1252px for list pages (library, journal, pricing, stories) and the footer. The header spans up to 1376px. Long text sits in a 700px column.
- Sections are far apart: about 144px at desktop. White space separates them; the only full-width color is the gray closing band.
- Radius: 8px for buttons, inputs, tabs inside cards; 12px for cards and plan groups; 16px for frames and big panels; 6px for cover images and previews; pills are fully round.
- Grids: four tabs or tiles, three cards, two posts per row on desktop; two then one on smaller screens.

## Surfaces and depth

- Gray cards (`--surface-2`) have no border and no shadow. White cards have a 1px hairline and no shadow.
- Only app windows (a soft drop shadow), the dropdown and the sign-up card (the overlay shadow) float.
- Pastel tones are flat color with a fine grain on product frames (an original SVG noise at low opacity). No gradients, no glass, no blur.

## Signature elements

These make the style recognizable. Keep at least four on every page.

1. **The three-part header.** Text links on the left, the brand mark alone in the middle, Pricing, a quiet link, the theme toggle and one small blue button on the right. A white dropdown panel with three link columns opens from "Resources". On phones it becomes a full-screen menu with big bold links and the buttons stacked at the bottom.
2. **Blue buttons in three tiers.** Solid blue primary, pale blue secondary with deep blue text, white with a hairline for the third choice. 48px in heroes, 36px in cards and the header, 8px radius. An ink button is the "take it" action on detail pages (Start the course, Get started on a team plan).
3. **Framed product views.** A white app window (three dots, a breadcrumb, a sidebar, a page with an icon, a bold title, properties with colored tags, a callout, a checklist) set inside a saturated pastel panel with 16px corners, cropped at the bottom edge.
4. **Chunky ink drawings.** Thick black outlines, solid black hair and shadows, paper-white fills, and one or two flat spot colors (red, blue, yellow). People are simple figures with dot eyes. See `images.md`.
5. **Serif quotes.** Customer and reader words are always in the serif: a big centered pull quote with the organisation as bold type above the name, or gray quote cards.
6. **Warm gray cards.** Feature cards, stat cards with big bold numbers, quote cards, tabs and topic tiles all share the same gray fill and 12px corners.
7. **Cover cards.** On list pages the cover sits on top with its own 6px corners and the words sit underneath with no box around them. Library items show a small white page preview (title, tags, a checklist) on a pale tone; journal and story covers show a drawing that fills about two thirds of the cover height on a saturated tone.
8. **Bold type logo row.** Customer names set as black type in different weights and styles. Never draw fake logos.

## Components

- **Header:** see signature 1. A hairline appears under it after scrolling.
- **Center hero (home, stories):** display headline centered, a 20px lead, a blue and a pale blue button, a small note, then a framed product view.
- **Split hero (teams):** eyebrow, display headline, lead and buttons on the left; a large drawing on the right.
- **Tabs:** four gray cards with a blue icon, a bold label and a short line. The selected one turns white with a hairline, and the framed view below changes.
- **Section heads:** on product-style pages, H2 and one muted line on the left, an optional blue "Learn more" link, a small drawing on the right. On list sections (cards, more like this), the H2 sits left and a small bold ink "see all" link with a filled circle arrow sits on the right (`.link-all`).
- **Questions and answers:** a left-aligned H2 "Questions & answers", rows divided by hairlines, a plus that turns into a cross when open.
- **Closing band:** full-width gray, centered H1 or H2, one or two buttons.
- **Footer:** the mark and wordmark with a serif line under it, four columns with small gray headings, a copyright line and a round "Back to top" pill.
- **Forms:** small gray labels above 44px inputs, a blue focus ring, the error under the field with its space reserved, a full-width blue submit on contact and sign-up forms, and a green success message that replaces the form.

## Do and don't

- Do use blue for the main action and keep one primary button per group. Don't make every button ink black.
- On pricing, only the recommended plan gets a solid button, in ink; the other plans use gray or white buttons. Never two solid colors in one row.
- Do put product views inside a pastel panel. Don't float them on the white page with a big shadow.
- Do set quotes in the serif. Don't set headlines in it.
- Do let white space separate sections. Don't add dividers between every block; hairlines belong to tables, lists and questions.
- Do keep icons at 16 to 20px with round caps, colored blue (sometimes red) in cards. Don't use emoji, icon fonts or filled icon sets.
- Don't add gradients, neon accents, glassmorphism or heavy shadows; they belong to other styles.

## Voice

Plain, warm and specific. Write to one reader. Lead with what the reader gets, then how. Use numbers that sound real ("ten minutes a day", "seven lessons"). No em dashes, no hype words ("revolutionary", "supercharge"), no lorem ipsum, no "Your Company".
