# Style guide: SAP style

The look in one sentence: a cool white enterprise site with a light grey header, a periwinkle-to-violet home band with a centered headline and a wide product window, inner pages that open on solid color bands (blue, deep blue, teal, mango, night or pale cyan) with a framed photo, grey cards with big medium-weight titles, underlined tabs, hairline FAQs, accent-colored figures and blue chevron links.

## Tokens

Every color is one custom property on `:root` written as `light-dark(<light>, <dark>)` in `assets/template.html`. The page follows the system setting; the toggle pins a theme by setting `data-theme="light"` or `"dark"` on `<html>`, which only changes `color-scheme`. The same values are in `tokens.json`.

| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--bg` | white | blue-grey black | the page, fields |
| `--layer` / `--layer-2` | cool grey / one step deeper | one and two steps above the page | header bar, function cards, feedback strip / news cards, footer |
| `--card` | white | a step above the page | outlined cards, product windows, panels |
| `--ink` / `--text` / `--text-2` | near-black / dark slate / muted slate | near-white / light grey / muted grey | headings / body / captions and meta |
| `--border` / `--border-2` / `--line` | pale grey / mid grey / slate | dark slate / mid slate / light grey | hairlines and card outlines / field outlines / the outline of secondary buttons |
| `--accent` / `--accent-hover` | blue / deeper blue | brighter blue / lighter | primary buttons, active tab rules, the floating button, feedback buttons |
| `--link` / `--link-2` | blue / deep blue | light blue | chevron links and highlighted words / secondary button labels, chips |
| `--tint` / `--tint-2` | pale cyan / pale blue | dark blue-grey | pale bands, callouts / chips, icon tiles, tab panels |
| `--lav` and `--violet` | lavender and violet | dim lavender and light violet | the assistant only: the ask band, prompt buttons, the assistant's icons |
| `--b-blue`, `--b-deep`, `--b-teal`, `--b-mango`, `--b-night`, `--b-slate`, `--b-mint` | solid hues | slightly darker | inner page bands, banners, next-step cards |
| `--f-mango`, `--f-violet`, `--f-magenta` | strong hues | light versions | big figures, one hue per page |
| `--grad` | periwinkle, violet, lilac | the same, darker | the home band only |
| `--soft` | pale blue into pale lavender | dim | panels behind product interfaces, the soft banner |

Blue is for action and for links. Each inner page takes one band color and repeats it in its figures and banner (the platform page is mango: mango band, mango banner, mango figures). Violet belongs to the assistant. Green, amber and red appear only in status chips and form states.

## Typography

- **Radio Canada** (variable, 300 to 700), a humanist sans, for everything. No second family.
- Headings are near-black in the light theme while body text stays dark slate. They use weight 560 (the measured weight is a medium; Radio Canada at 500 reads lighter, so headings sit slightly heavier), normal letter-spacing, line-height 1.1.
- Home headline (`.display`): 28 to 56px, centered, white on the band. Once per site. On phones the home band turns light lavender with dark type, and a question field with one prompt button replaces the button.
- Section headlines on the home page (`.hx`): 30 to 40px, left-aligned, often with one or two words in blue (`.hl`).
- Inner page H1 on a band: 24 to 36px. It is small on purpose; the band, not the type, carries the weight.
- H2: 26 to 32px. Card titles (`.h-card`): 24 to 32px on grey cards, 17px bold on tiles and outlined cards. H3: 20px.
- Story section labels (`.hxx`): 40 to 64px, the largest type after the home headline.
- Body 16px at line-height 1.5; leads 18 to 20px. Eyebrows are 12px, weight 500, uppercase, 3% tracking; the story eyebrow is 14px bold with 2px tracking.
- Sentence case everywhere; headlines are plain promises without a full stop.

## Layout and spacing

- Page width 1280px with 16 to 40px gutters; 16 to 32px gaps.
- The header is a 60px grey bar that scrolls away. On inner views a white sub-navigation sticks to the top instead: a small breadcrumb above the bold page name, a divider, underlined in-page links, and one blue button on the right. On phones it shrinks to the page name with the current section under it and a chevron that opens the links as a list.
- Sections are separated by 56 to 104px of white space. Home sections open with a big left-aligned headline and one line; inner sections with an H2.
- Grids: four grey function cards, two outlined feature boxes stacked, three tiles, a news grid of three with one tall dark card, four story cards, two featured cards, three figures.
- Radius: 4px fields, chips and prompt buttons, 8px buttons and the floating button, 12px cards, media and banners, 16px product panels and the ask band, full round only for the search field and avatars. Bands, the header and the footer are square and full width.

## Surfaces and depth

- Most surfaces are flat: grey cards without borders, tiles without any card, plans and FAQs separated by hairlines.
- Outlined white cards with a whisper of shadow are for lists people scan: story cards, event cards.
- Only product windows and the small interface panels on frames have a deep shadow.
- Saturated color comes in blocks: the home band, inner page bands, banners, the dark news card and the next-step cards.

## Signature elements

Keep at least four on the home page and the band, sub-navigation and tabs on every inner page.

1. **The home band.** Periwinkle on the left, violet in the middle, lilac on the right; a centered headline, one line, one white button, and a wide product window in a frosted bezel (an icon rail, the request and the assistant's answer, a result, a side panel with the shortlist and its approval steps), with one note and one avatar overlapping its edges.
2. **Color bands on inner pages.** One solid hue per page, a white 36px headline, a white and a white-outline button, a framed photo with two pale cards stacked behind it. The product page carries a wide product screen instead, running off the right and bottom edges of the band. Contact and sign-up pages use the pale cyan band with dark text and no photo.
3. **The sticky sub-navigation.** Breadcrumb, page name, underlined links to the page's sections, a blue button.
4. **Underlined tabs.** Tabs, filters and the billing switch are text with a 3px blue rule under the chosen one, never pills.
5. **Grey function cards.** Big medium-weight title, one line, a chevron link, and a framed scene with an interface panel at the foot.
6. **The story carousel.** A big photo card with a dark fade on the left, a white logo chip, a 40px white headline, a blue button and a figure panel, driven by a row of logo tabs with a rule that fills while the story plays.
7. **Accent figures.** Big numbers without a tile in the page's accent color, captions under them; on customer stories they run from violet into blue.
8. **The assistant band.** Lavender, a question field, and three prompt buttons outlined in violet.
9. **Page feedback and the grey footer.** "Was this page useful?" with two square blue buttons above a grey footer with contact lines, four link columns and a back-to-top arrow; a blue "Contact us" button fixed at the bottom right.

## Components

- **Header:** grey, 60px, not sticky. Brand, a Platform button that opens the four-column menu, five plain text links (the current one has a blue underline), then a text link, a search icon and the theme button. No button in the bar. Under 1080px the links move into a full-width `<dialog>` opened from a menu button at the right end of the bar: a search field, one row per link with a chevron, and a blue full-width bar for the main action at the foot. Under 560px the text link and the search icon hide.
- **Mega menu:** a white panel under the bar with four columns; column titles bold with a chevron, links at 14px, small uppercase group labels.
- **Buttons:** 44px, 8px corners, 16px at weight 500. Primary blue; secondary white with a slate outline and a deep blue label; on bands white with a blue label, or a white outline. Small 36px buttons on cards.
- **Chevron links:** blue, weight 500, a CSS chevron that nudges right on hover.
- **Feature boxes:** an outline, a blue eyebrow, a big title, a line and chevron links on the left; a pale blue-to-lavender panel holding a product table or panel on the right.
- **Tiles:** a framed scene, a bold 17px title, a line and a link, with no card around them.
- **News:** grey cards with an eyebrow, a 22 to 28px title, a line and a small secondary button pinned to the foot; one tall dark card with a white button and a frame at its foot.
- **Banners:** a 12px colored strip with an eyebrow, a title, a line and one button: mango or deep blue with a white or white-outline button, mint with a secondary button, soft gradient with a frame.
- **Plans:** three columns divided by hairlines; eyebrow, 28px name, pricing model, price, a full-width blue button, a terms link, then "How to buy" and "Included" check lists.
- **FAQ:** hairline rows, a chevron on the left that turns down when open.
- **Story cards:** outlined, a logo area on top, bold name, a line, "Read more". Featured stories: a big frame with a large logo chip, then the title and a link.
- **Story page:** a full-bleed photo head with a centered eyebrow and headline, a three-photo collage, a facts row (industry, company size, region), a centered intro paragraph, three violet figures over a faint star, a video frame, and editorial rows with a 64px label on the left and subheads with text on the right; a lavender next-step band with a slate card and a deep blue card.
- **Events:** a series block (name in 24px bold, dates in bold, a line, a link) beside outlined event cards; small outlined cards with calendar and pin lines and a "Register" chevron button. The single event page is a night zone in both themes and swaps the site header for a slim bar: the brand, the event name and one Register button.
- **Forms:** labels above; 42px fields with 4px corners and a mid-grey outline; a blue focus ring; errors in a reserved line under the field; square-cornered option buttons; a green panel replaces the form.
- **Footer:** grey, brand with contact lines (assistant, two phone lines, contact), four link columns with bold 14px heads, a bottom line with the copyright and, optionally, a row of small outlined line icons for the brand's channels.

## Do and don't

- Do give every inner page its own band hue and reuse it in that page's figures and banner. Keep the saturated gradient for the home band.
- Do let product panels tell one task with real-sounding numbers. Don't paste dense dashboards.
- Do keep cards flat and grey, and outline only the cards in scannable lists.
- Do use underlined tabs and select menus for filters.
- Do keep stars rare and pale: one behind a set of figures or half off the edge of a section.
- Don't use emoji, icon fonts, stock handshake photos or logos of real companies.

## Voice

Confident and practical, like a good product marketer who has used the software: outcome first, then how ("Quotes in days, not weeks"). Short sentences, the buyer's own words, numbers with units, verbs in the present tense. The assistant is helpful and bounded: it drafts, compares and reminds, and asks before acting. No exclamation marks, no "revolutionary", "seamless" or "next-generation", no em dashes.
