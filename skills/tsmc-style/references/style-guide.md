# Style guide: foundry red on render blue

The look in one sentence: a white bar with a small red mark over a full-width carousel of dark technical renders, a white product headline over an outlined pill, red pill slide markers, a slate band of news in three ruled columns, then neutral grey pages: grey body copy, outlined cards with round pictures, red uppercase "Learn more" links, and every inner page closed by a band of related tiles, a grey portal band and a pale mega footer.

## Tokens

Every colour is one custom property on `:root` in `assets/template.html`, written as `light-dark(<light>, <dark>)`. The page follows the system setting; the theme toggle pins `data-theme="light"` or `"dark"` on `<html>`, which only switches `color-scheme`. The same values are in `tokens.json`.

| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--bg` | white | charcoal | the page, the header, cards |
| `--surface` | `#f2f2f2` | charcoal one step up | title bands, the footer, node detail panels, the spec card, tinted sections |
| `--band` | `#e5e5e5` | two steps up | the related band, news tiles, the selected node's thick border |
| `--tile-bar` | `#fafafa` | a step below the band | the label bar under a tile picture |
| `--surface-2` | one step darker | lighter | hover |
| `--text` / `--text-2` | near-black / `#666` | near-white / light grey | headings / body copy, captions, dates, labels. Body copy is grey on purpose |
| `--nav` | dark grey | light grey | header links, tabs, rail icons; the current one turns `--text` |
| `--border` / `--border-strong` | light grey / mid grey | | card outlines, rules / fields, chips, small pills |
| `--accent` / `--accent-hover` / `--accent-text` | red / deeper red / white | | the mark, filled buttons, the active slide pill, the bar under the current nav link and tab, rings round thumbnails, bullet squares, the latest chart bar |
| `--link` | red | light red | "Learn more", news and article titles, secondary pill outlines |
| `--crumb` / `--crumb-over` | mid grey / translucent dark grey | | the breadcrumb strip; the strip laid over a banner render |
| `--portal` | mid grey | dark grey | the portal band |
| `--slate` / `--slate-disc` | blue grey / lighter blue grey | | the home news band, the investor rings band and its discs |
| `--night`, `--on-night`, `--on-night-2`, `--panel` | the same in both themes | | behind renders, text on renders and bands, the phone hero panel |
| `--ok` / `--danger` | green / red | lighter | the success panel edge / form errors |

The greys are neutral, not blue, and come in distinct steps: white page, `#f2f2f2` for title bands and the footer, `#e5e5e5` for the related band and news tiles, `#fafafa` for tile label bars, mid grey for crumbs and portals. Blue grey (slate) appears only in the home news band and the investor rings. The blues, teals and violets of the renders live only inside pictures.

## Typography

- **Archivo** (variable weight and width) for everything, set at `font-stretch: 93%` so it runs slightly narrow like a technical grotesque.
- Hero headline (`.hl`): 700, 34 to 50px, letter-spacing -0.005em, line-height 1.1, a soft dark text shadow. Headlines over pictures are smaller than they look: do not push them past 50px. Two lines: the product name, then a plain descriptor (`.sub`). An event can sit above in red (`.kick`).
- Banner H1: 600, 32 to 50px, white with the same shadow. **Title band H1: 400, about 28px, black**, on `#f2f2f2`.
- Section H2 (`.h2`): 500, 28 to 38px. The "Related information" heading is 700 and centred.
- Card and node titles: 400 to 500 at 22px. Body 16 to 17px at 400, line-height 1.6, in `--text-2`.
- Header links and tabs: 500 in `--nav` grey; the current one black with a 5px red bar.
- Uppercase is for small things only: "Learn more" links and buttons, band headings ("Latest news"), kind labels, panel titles ("Investor resources").
- Dates are numeric with slashes, `2026/11/18`, often in parentheses after a headline.

## Layout, spacing and shape

- Page width 1320px with 16 to 45px gutters. Sections pad 56 to 88px; white and grey sections alternate.
- **Two kinds of page head.** Section landing pages (technology, services, sustainability, investors, careers, about) open with a 260 to 350px render banner and a translucent dark breadcrumb strip laid over the top of it. Lists, detail pages and utility pages (a platform, the fab directory, the newsroom, an article, contact, legal) open with a solid mid-grey breadcrumb strip over a plain 80px `#f2f2f2` title band with the H1 in black regular weight and a hairline under it.
- **Every inner page closes the same way**: the related band (centred bold heading, three tiles), the grey portal band, the footer.
- Ruled columns: three or four columns split by 1px vertical rules (news band, stats, portals, investor rings, "why" columns), stacking with horizontal rules on phones.
- Zigzag rows: a render on one half, text on the other, swapping sides each row.
- **Shape rules.** Banners, tiles, zigzag pictures, highlight cards and render bands are square-cornered. **Products, process nodes and sites are shown as circles** (110px in cards, 90px in the directory, 52px with a red ring on the generations curve). List cards (process nodes, contact boxes) have a **1px grey outline** and square corners. Buttons, chips, radio choices and small "View map" pills are pills; fields have 2px corners.

## Surfaces and depth

- Flat. No card shadows. Outlined cards sit on white; tiles sit on the `#e5e5e5` band with a `#fafafa` label bar; news tiles are `#e5e5e5` blocks.
- Hover: renders zoom 4 percent inside their frame, chevrons step 4px right, outlined cards darken their outline, news tiles gain a thick light inner border. The open node card gets a 6px light grey inner border.
- The only shadows are on overlays: the search panel and the careers search bar over its banner.

## Signature elements

Keep at least five on the home page, and 5, 6 and 7 on every inner page they apply to.

1. **The render carousel.** Full-width dark technical renders, 460 to 620px tall, a left-to-right scrim, a white two-line headline on the left, one outlined white pill, centred white dots with one long red pill for the current slide, and a pause button. On phones the render sits on top and the copy is centred on a dark grey panel below it.
2. **The white bar with the red mark.** 80px, a small red square mark and a bold name, grey text links, a grey pill on the right holding search and the theme toggle; the current page is black with a 5px red bar on the header's bottom edge.
3. **The slate news band.** Under the hero: "Latest news", "Upcoming events", "From the blog" in uppercase with a chevron, two headlines each with the date in parentheses, columns split by rules.
4. **Red uppercase "Learn more" with a chevron**, drawn in CSS (`.more::after`).
5. **The two page heads**: a render banner with the crumbs laid over it, or a grey crumb strip over a plain title band.
6. **Outlined node cards with round pictures** in two columns; a click opens a `#f2f2f2` panel under the card's row with a white notch pointing up at the card. A **generations curve** above them: a pale red area under a red line with small ringed dots, and round red-ringed thumbnails floating above the newer points (dashed for planned).
7. **The closing sequence**: "Related information" tiles on the `#e5e5e5` band, the mid-grey portal band of three line icons, the pale footer with link columns (folding into rows on phones) and underlined legal links split by bars.
8. **Render bands mid-page**: a full-width render with a big white title and an outlined white pill (careers on the home page, the long view on about), and on investors a version with a white "Investor resources" panel and a dark grey "Investor relations" panel, each marked by a short red bar on the left.
9. **The share rail**: white squares with thin borders on the right edge (copy link, email, print, back to top).

## Components

- **Header and drawer:** sticky, white or charcoal, hairline below. Under 1240px the links move into a right-hand drawer (`<dialog>`); never let the bar wrap.
- **Search panel:** a `<dialog>` near the top with one field and results across pages, platforms, news and roles; Enter opens the first result.
- **Buttons:** filled red pill for the main action on white ("Send message"); **red outline, red text pill** for secondary actions on white ("Read more +", "Show more", "Clear filters"); white outline pill on renders ("Learn more", "View more"); a small grey-outlined pill for minor links ("View map").
- **Read more:** long text fades out under a gradient and a centred red outline pill "Read more +" opens it.
- **Stats:** big 500-weight numbers with a grey caption, split by vertical rules.
- **Node card:** 1px outline, title, grey text, round render on the right (centred above the text on phones); the whole card is the button.
- **Site directory:** group headings in grey ("300 mm fabs"), two columns of entries: round photo, bold name, grey address lines, a small grey pill.
- **Contact:** an HQ block between two hairlines (address, small pill, a square render), then a three-column grid of outlined boxes (title and a grey line or address).
- **Platform page:** a round render beside the sub-line, an overview with red square bullets and outlined application pills, and a `#f2f2f2` spec card with a 3px red top edge.
- **Tabs:** grey text tabs on a hairline with a 5px red bar under the selected one; arrow keys move between them.
- **Overlay tiles:** a dark render with a white title, one line and a red "Learn more" laid on top; two side by side and one full width.
- **Investor rings:** four filled lighter-slate discs with white line icons on a slate band, labels with chevrons below, columns split by rules. A `#f2f2f2` band follows with "Latest news" and "Recent financial events" in two ruled columns.
- **Charts and tables:** slate bars with the latest red; right-aligned tabular figures with a 2px rule under the head.
- **News tiles:** `#e5e5e5` blocks three across with the date in grey, the title in red, the kind in small grey capitals.
- **Article:** a title band naming the section, the title in red at 500 weight, an "Issued by / Issued on" line and a PDF link split by a vertical rule between two hairlines, the body, and three contact columns.
- **Forms:** labels above in 600, 48px fields with 2px corners, pill radio choices, a red error line reserved under each field, a success panel with a green left edge.
- **Leadership:** square initials blocks in slate, grey and night.

## Do and don't

- Do keep the greys neutral and stepped. Don't tint them blue or use one grey everywhere.
- Do keep one red. Don't add a second accent; render colours stay inside pictures.
- Do use round pictures for products, nodes and sites, and square pictures for banners, tiles and bands. Don't round card corners.
- Do outline list cards with 1px grey. Don't add shadows to cards.
- Do keep headlines plain and white over renders with the scrim; keep title band headings black and regular.
- Do use dark renders for products and processes and bright natural-light photographs for the company (people, buildings under a blue sky); both can share a page.
- Don't use stock photos, emoji, icon fonts, or logos of real companies (the share rail uses generic line icons, not social network marks).

## Voice

Corporate, factual and quietly confident, like an engineering company's annual report: product names first, then what they do in numbers ("650 V power on 200 mm wafers"), short headlines without full stops, and sentences that state facts and targets plainly ("62% today, 100% by 2030"). No exclamation marks, no superlatives, no hype words, no em dashes.
