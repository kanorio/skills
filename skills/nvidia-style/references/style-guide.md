# Style guide

The look in one sentence: a white page with pale grey bands under a black section bar, bold sans headlines, one acid green on small square buttons, arrows and chevrons, rows of rounded cards that run off the right edge of the screen, product pages that go black, an acid-green event band, a black sub-navigation strip on long pages and a black footer with green links over a light bottom bar.

## Tokens

Every color is one custom property on `:root` written as `light-dark(<light>, <dark>)` in `assets/template.html`. The page follows the system setting; the toggle pins a theme by setting `data-theme="light"` or `"dark"` on `<html>`, which only changes `color-scheme`. The black band (`.black`), the dark product view (`.dark`), the section bar, the strip, the footer and toasts set `color-scheme: dark` on themselves, so every token inside them resolves to its dark value in both themes; the event band (`.lime`) and the footer's bottom bar set `color-scheme: light`. The same values are in `tokens.json`.

| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--bg` | white | black | the page; inside `.black` always black |
| `--band` | pale grey | near-black | the hero, page heads, alternate sections |
| `--surface` | white | dark grey | cards, panels, configurator options |
| `--hover` | light grey | grey | icon buttons, steppers |
| `--text` / `--text-2` | near-black / mid grey | near-white / light grey | headings and body / captions, crumbs, dates, counts |
| `--border` / `--border-strong` | hairline grey / mid grey | dark grey / mid grey | rules, tab baselines / fields, chips, the base bar in charts |
| `--card-edge` | 10% black | 20% white | the 2px edge of cards and panels |
| `--accent` / `--accent-hover` / `--accent-text` | acid green / lighter green / near-black | the same | primary buttons, the 2px outline of secondary buttons, carousel arrows, link chevrons, underlines, progress bars, bars in charts, pills, the cart badge, the event band |
| `--accent-ink` | deep green | light green | green that has to be read: big numbers on black, check marks, years |
| `--focus` | deep green | light green | focus rings |
| `--strip` | dark grey | dark grey | the sub-navigation strip and toasts |
| `--danger` | red | lighter red | form errors |

There is one hue. Acid green carries every action and every highlight, and once per event page it becomes the background of the hero, with near-black text, a black button and a white triangle mesh behind the picture; everything else is black, white and greys. Green is never used for paragraph text on white (it fails contrast): on white it fills buttons and draws chevrons, rules and bars; on black it can be text (footer links, big numbers).

## Typography

- **Encode Sans** (variable, 100 to 900) for everything. No second family.
- Display: weight 700, 36 to 50px, line-height 1.25, no tracking, used for the hero headline of the home page and the heroes of product and event pages.
- H1 700 at 32 to 50px; H2 700 at 28 to 36px; H3 700 at 20px (card titles; 24px on timeline cards). An article's H1 uses the H2 size (36px). Every headline is bold, never light, and set in sentence or title case; capitals are left to the wordmark.
- Eyebrows (`.eyebrow`) sit above headlines in bold 17px text colour, sentence case, never green and never tracked.
- Card labels (`.label`) are bold 15px with ` | ` between category and type: "Workstation | New".
- Leads and section intros are 18 to 22px at weight 400 with a loose line-height of 1.75: the roomy intro next to a bold headline is part of the look.
- Body 16px, line-height 1.6. Long reading (`.prose`) is 17px at 1.75 on a 46rem measure.
- Prices and figures use tabular numbers; big numbers on black are green.

## Grid, spacing and radius

- Page width 1290px with gutters that grow from 16px on phones to 75px at 1440px.
- Section padding 56 to 96px. Spacing steps: 4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 75, 96px.
- **Full-bleed rows**: carousel rows and the hero start at the page's left edge and run off the right edge of the screen (`--inset` is the left edge of the page column).
- **Radius**: 4px on buttons, fields, chips, tags and arrows (they read as square); 12px on content cards (carousel rows, catalog, stories, people, timeline) and configurator options; 16px on panels (forms, summaries, downloads) and feature tiles; 8px on pictures outside cards (covers, cart lines). Event format tags (`.pill`) are the only pills.

## Surfaces and depth

- White sections alternate with pale grey bands (`.band`); a black band (`.black`) appears once or twice per page for a product on black or for numbers.
- **Product pages are dark** (`.dark` on the view): hero, strip, feature tiles, chart, configurator and specs all sit on black and near-black in both themes, and the header turns black with them.
- There are two kinds of card, both with a 2px translucent edge and one soft shadow (0 4px 6px): content cards (12px corners, picture on top, label, title, line) in rows and grids, and panels (16px corners, no picture) that hold forms, summaries, finders and feature tiles. Content cards are white; on hover the shadow grows and the picture zooms by 3 percent. In dark, cards are dark grey on black with a 2px edge of 20% white.
- Flagship product pictures sit on black, inside cards and heroes, in both themes.

## Signature elements

Keep at least four on the home page.


1. **Carousel rows** (`.crow`): the H2 at the top left and two square green arrow buttons at the top right; below, a left column with a roomy intro and a "Quick links" disclosure, and a row of cards that runs off the right edge of the screen and scrolls sideways with snap.
2. **Cards with a picture on black** (`.card`): 12px corners, hairline, soft shadow, 16:9 picture on black, a bold `Category | Type` label, a bold title, one or two lines, and a bold "Learn more" link with a green chevron. The whole card is the link.
3. **The hero ticker**: a pale grey hero with the copy on the left and a picture bleeding off the right edge; under it, one ticker item per slide with a 4px bar that fills with green while the slide shows.
4. **The black sub-navigation strip** (`.strip`): on product and event pages, a dark bar under the hero with section links, a 4px green underline on the section in view, and a green action on the right. It sticks to the top while you scroll; on phones it becomes a disclosure button.
5. **Square acid-green buttons** with near-black bold labels, and bold text links with a green chevron (`.more`) or a 2px green underline (`.u`, links in prose).
6. **Products on black**: the black band with a product shot, green figures over hairlines and two actions.
7. **The black footer**: white bold column heads over a hairline, green links, a sign-up row with an envelope icon and a green button, and a light bottom bar with the brand and legal links split by bars.
8. **The acid-green event band**: the event hero in solid green with a white low-poly triangle mesh behind the picture (the copy side stays clear), near-black text, a black button and a picture cut on a slant; session tags are green pills.

## Components

- **Header**: white (black in dark and on the dark product view), 56px, hairline below. Brand mark and an uppercase bold wordmark, grey text links that turn black with a 3px green underline on the current page, then, on the right, plain text links (Support, Talk to sales) and the theme and cart icon buttons. No green button in the header: the page's green action sits in the section bar below. Under 1024px the links move into a left `<dialog>` and the brand centres between the menu button and the icons. Never wraps.
- **Section bar**: `.secbar > .wrap.secbar-in` with `p.secbar-t`, a `nav` of up to five links (hidden under 768px) and the page's green `.btn-sm` action on the right.
- **Hero**: `.hero.band` with `.slides`, each `.slide > .hero-in` (copy and `.hero-img`), and `.ticker` with `.tick` buttons. The first slide holds the page's H1; the others use H2 in the same style.
- **Carousel row**: `.crow > .crow-head` (H2 and `.arrows[data-for]`) and `.crow-body` (`.crow-intro` and `ul.track`). The script draws the arrows and disables them at either end.
- **Cards**: drawn by one `card()` function in the script; catalog cards add a spec list with green checks, a price and an "Add to cart" button.
- **Feature cards** (`.card.feat`): a 44px line pictogram in deep green, a bold H3 and one line, in rows of three or four.
- **Black band** (`.black .showcase`): copy, a two-by-two `dl.stats` with green figures over hairlines, two actions, and the product picture.
- **Strip**: `nav.strip > .strip-in` with `.strip-toggle`, `.strip-links` and a primary button.
- **Buttons**: primary green with near-black 14px bold labels, 40px high, 4px corners; `.btn-sm` 12px and 30px for section bars, strips and cards; `.btn-lg` 16px and 44px only for full-width actions; `.btn-secondary` a 2px green outline; `.btn-dark` black, used on the green band. Hero buttons use the default size. On touch screens every button grows to 44px.
- **Tabs and filters**: bold text tabs on a 2px rule with a 4px green underline (`.tab`); chips are square outlined buttons that fill with the text colour when pressed; a live count on the right; a dashed empty state with a reset button.
- **Pills**: `.pill` green with a near-black label for event formats, `.pill.o` the outlined variant.
- **Chart**: vertical green bars against grey base bars, a value above each bar, labels under the axis, a legend with square swatches and a footnote about how it was measured.
- **Configurator**: radio cards (`.opt`) in groups with a green edge on the selected one; a sticky summary panel with the total and a full-width green button.
- **Spec table**: bold row heads, hairlines, a 2px rule under the column heads.
- **Accordion**: native `<details>` with hairlines and a green chevron that turns.
- **Forms**: bold labels above square fields with a mid-grey border; focus is a 2px deep-green ring; errors sit in a reserved line under the field; a success notice with a green left edge replaces the form.
- **Newsroom**: a featured story (`.card-wide`) next to a "Recent news" list (`ul.recent`: a grey kicker, a bold title, a date), then tabs, search and the grid.
- **Article**: left-aligned with a 300px sticky sidebar (a promo card and the recent list): label, H1 at 36px, a grey deck, byline, 16:9 picture, prose.
- **Cart**: lines with a picture on black, configuration, a square stepper and a remove link; a summary panel with the checkout form.
- **People**: white content cards with a 4:3 flat silhouette portrait on the pale band colour (grey head and shoulders, one green line on the collar), name and role below.
- **Footer**: black; three link columns, a sign-up row (envelope icon, one line, email field and green button), then a light bottom bar in both themes with the brand, legal links split by bars and the copyright.

## Do and don't

- Do keep one acid green and let black, white and greys do the rest. Don't add a second accent or use green for paragraph text on white.
- Do put flagship products on black, lit from above with one green light. Don't put products on coloured gradients.
- Do keep buttons small, square-cornered and bold, with the green outline for the second action. Don't round buttons into pills or make an outline button the main action.
- Do let card rows bleed off the right edge. Don't box them inside the page column or add dots under them.
- Do write headlines bold and short. Don't use light weights or tracking.

## Voice

Confident and specific, like an engineer who ships hardware: numbers with units ("38 dB under full load", "48 hours of burn-in"), product names with model numbers, short declarative headlines ("Up to four accelerators. One quiet tower."). Claims are measured and stated plainly; no exclamation marks, no superlatives without a figure, no em dashes.
