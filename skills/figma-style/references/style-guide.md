# Style guide

The look in one sentence: a stark white canvas and one grotesque at regular and light weights, headlines in two tones (a black sentence, then a grey one), small monospaced capitals for every label, pictures set inside flat colour panels and an edge-to-edge mosaic of colourful tiles, full-width pastel bands behind some sections, underlined links with an arrow, black 8px buttons beside outline pills, a full-width black slab for the last call to action, a black footer, and a journal that is a separate publication on ink.

The frame is black and white. Colour arrives in blocks: a pastel panel holding a picture, a saturated tile, a pastel band behind a whole section, product names set on coloured blocks. Text, links and buttons stay black, white or grey. The only exception is the journal, which reads like its own magazine: an ink page, condensed headlines, and each article on its own colour field.

## Tokens

All values live as CSS custom properties on `:root` in `assets/template.html`, written as `light-dark(light, dark)`, and as data in `tokens.json`. Change them there, never inline. Light is the default and follows the system setting until the toggle is used; `<html data-theme="light|dark">` pins one.

| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--bg` (`background`) | white | 14.5% near-black | the canvas, cards, chips |
| `--surface`, `--surface-2` | 96.5%, 92.5% grey | 20.5%, 27% | hover fills, badges, the tag strip, segmented tracks, tabs |
| `--text` | pure black | 98% | headlines, the first sentence of every two-tone headline, links |
| `--text-muted` (`textMuted`) | 50% grey | 72% | the second sentence, descriptions, labels, counts |
| `--border`, `--border-strong` | 90%, 80% grey | 28%, 42% | the header line, hairline rows, rules, outline buttons, tags |
| `--accent` / `--accent-text` | black / white | near-white / black | solid buttons, pressed chips, the slab |
| `--foot` | black | 9% | the footer |
| `--p-cyan`, `--p-lilac`, `--p-peach`, `--p-mint`, `--p-butter`, `--p-grey`, `--p-green` | pastels (and one mid green) | deep, muted versions | colour panels, avatars, team squares |
| `--p-sage`, `--p-lime`, `--p-pink` | quiet pastels | deep, muted versions | full-width bands (with cyan, lilac and butter) |
| `--ink` | 17.5% | the same | the journal page and its header |
| `--leaf-mustard`, `--leaf-coral`, `--leaf-sky`, `--leaf-sage`, `--leaf-lilac`, `--leaf-text` | mid-tone fields, near-black text | deep fields, near-white text | one article's page colour |
| `--c-blue`, `--c-green` | saturated blue and green | the same | small controls inside pictures, the selection frame |
| `--notice` | bright green | slightly deeper green | the badge on the small pricing notice |
| `--ok`, `--error`, `--focus` | green, red, blue | lighter versions | check marks, field errors, focus rings |

Panels and bands change with the theme (pastel in light, deep and muted in dark) so the page never glows at night; pictures inside them keep their own colours.

## Typography

Three open families, each with one job:

- **Host Grotesk** (variable) for everything. Body text is **light, 18px at weight 340**, line-height 1.45; headlines are **400**; buttons, selected states and story-card names sit at **480 to 520**. No bold headlines and no italics on the main pages.
- **Fragment Mono** for labels only: eyebrows, New and Beta badges, tags on cards, dates in the journal, the trusted-by line, footer column titles. Always uppercase, 12 to 14px, letter-spacing 0.03 to 0.05em, weight 400.
- **Archivo** at 75% width and weight 500 for the journal only: the masthead name (700, uppercase), post titles, article headings. Never on the main pages.

| Role | Token | Size at 1440 | Weight, tracking, leading | Where |
|---|---|---|---|---|
| Display | `--fs-display` | 86px | 400, -0.02em, 0.95 | the pricing headline, the slab, the 404 |
| Page title | `--fs-h1` (`.page-title`) | 72px | 400, -0.02em, 1.0 | list and company pages: stories, what's new, about |
| Big section headline | `--fs-h2` (`.tt-lg`) | 56px | 400, -0.015em, 1.1 | sections on inner pages: add-ons, compare, questions, team, bands |
| Product head | `--fs-head` (`.tt-xl`) | 44px | 400, -0.015em, 1.1 | product page head, contact, sign-up, legal |
| Section headline | `--fs-lead` (`.tt`) | 30px | 400, -0.022em, 1.2 | two-tone section heads on the home and product pages |
| H3 | `--fs-h3` | 32px | 400 | values, large feature names; 16px for notes beside panels |
| Hero prompt | in `.prompt h1` | 60px | 400, -0.03em, 1.02 | the line inside the hero card |
| Body | `--fs-body` | 18px | 340, 1.45 | text, nav links, buttons (at 480) |
| Small | `--fs-small` | 14px | 340 | meta, counts, captions |
| Label | `--fs-label` | 12px mono | 400, 0.05em, caps | badges, tags, dates, footer titles |

Headlines are never larger than these: the home page's section heads are a modest 30px, and the big sizes belong to page titles and inner-page sections.

## Two-tone headlines (signature)

One heading element, two sentences: the first states the point in `--text`, the second explains it in `--text-muted` on its own line, at the same size and weight.

```html
<h2 class="tt">Run the studio, not the inbox. <span>Members book, swap and pay on their own.</span></h2>
```

- The first sentence is short (two to six words) and ends with a full stop; the second is one sentence, two lines at most on desktop.
- The product page head uses the pattern at 44px with the product's glyph before the name (`.tt.tt-xl` with `.pname`); big inner sections use it at 56px (`.tt.tt-lg`).
- `.tt-in` indents a headline about one sixth of the page so a long page does not stack every heading on the same left edge.
- List and company pages open with a mono eyebrow, a one-tone `.page-title` and a grey `.lead` paragraph instead.

## Layout and spacing

- **A wide page.** Content spans 1360px with a 16 to 40px gutter (`--gutter`); the hero reel, the mosaic, the rail and the bands run edge to edge.
- **Sections breathe.** 72 to 160px between sections (`--sec`), 28 to 48px between a headline and its panel.
- **Home hero:** a reel of posters of different sizes runs across the page; the left edge bends away (`.fan`); a large white prompt card sits over the reel with the H1 (it types itself once behind a blue caret), a grey line and a black button; round previous, pause and next buttons sit under it on the right; the row of names follows immediately.
- **Product page head:** the two-tone 44px headline on the left, an 84px black button and an outline pill on the right, then a full-width textured panel with three tabs under it.
- **Story page:** one centred 780px column: breadcrumb, a one-tone 56px title, the facts as one line of mono capitals, the lead, the picture panel, the body and the quote, then the lilac call band. No full-width picture band and no before/after columns.
- **Stories list close:** after the cards, a bright green band with one large quote, then a collage of flat geometric shapes around one black XL button.
- **Panel then note:** a wide panel takes two thirds and a small note (glyph, 16px title, grey line, arrow link) sits at the top of the last third; or a full-width panel followed by two notes (`.duo`) or four (`.notes4`).
- **Bands:** a full-width pastel field behind a whole section (`.band`, set `--band`), 56 to 112px of padding. Use two or three per inner page at most, never two in a row, and none on the home page.
- **Radii:** 0 on panels, tiles, bands and every picture; 8px on buttons and fields; 16px on large buttons, the hero card, form cards and add-on cards; 24px on the slab; pills for chips, the outline button in a product head and the 404, the segmented control and tabs; 4px on badges and tags.

## Surfaces and depth

- Flat. Panels, tiles and bands have no border, no radius and no shadow. A panel may carry a fine dot texture (`.panel.tex`); no gradients, glows or glass.
- Only things that float over pictures get a shadow (`--shadow-overlay`): the hero card, the white controls on tiles and posters, the product menu.
- Cards that hold text and an action (add-ons, form cards) have a hairline border and a faint shadow (`--shadow-card`).
- The footer is black. Resource pages may use a white footer with a hairline on top, the only other footer the style allows.

## Signature elements

Every page keeps the first four; the home page shows nearly all of them.

1. **Two-tone headlines** (above).
2. **Mono labels:** small uppercase Fragment Mono for eyebrows, badges, tags and dates. Badges are grey (`--surface-2`), tags are hairline boxes; the announcement pill's badge is green.
3. **Colour panels** (`.panel`): a flat field in one panel colour that frames a picture, usually a product view or a piece of work, running off the bottom edge (default) or fully inside (`.inset`). Set `--panel`, `--ar` and `--w` inline.
4. **Underlined arrow links** (`.arrow-link`): a 1px underline 4px below the text and an arrow that moves 3px on hover. They replace secondary buttons nearly everywhere.
5. **The hero reel** (`.reel`): posters drifting slowly under a white prompt card, with round controls.
6. **The tile mosaic** (`.mosaic`): eight colourful pictures in a four-column grid with 16px gaps, edge to edge, the first row shorter. Up to three tiles carry a floating white control (`.float`) and a black pointer; one may carry a selection frame.
7. **The selection frame** (`.sel`): a 1.5px blue box with four square handles and a mono size label, drawn over a picture as if it were selected in an editor. One per screen at most.
8. **Bands** (`.band`): full-width pastel sections on inner pages (pricing questions, the stories trust line, the about values, a product section, the story's closing call), and one bright green quote band on the stories list.
9. **Names on colour blocks** (`.cwall`): product names at 44px on rounded pastel blocks, between small glyph squares, ending with a black block; near the end of a product page.
10. **The black slab** (`.slab`): a full-width black block with display-size words as the last call to action. One per page; product pages may end with a pair, solid then outline (`.slab-pair`, `.slab-line`).
11. **The journal as a publication:** see below.

## The journal

The journal views (`.pub`) remap the tokens to ink: `#131313`-like background, near-white text, translucent hairlines, white buttons. The header follows while a journal view is open (`body[data-pub]`).

- **Masthead:** the publication's name in Archivo 700 caps at 44px on the left, section links (the filters) and a small mono "Get the letter" pill on the right, a hairline under it.
- **Featured note:** a wide picture field (tilted posters on a sky field), then the title at 64px condensed on the left and the mono meta, a grey summary and tags on the right.
- **The latest:** a condensed 56px heading over a hairline, then cards in threes: a 16:9 picture, mono meta, a condensed 32px title, tags.
- **The letter:** a hairline row with a two-tone line and an underlined email field with a solid button.
- **Article** (`.pub.leaf`): the whole page takes the note's own colour (`--leaf`, set per post), with mono meta, a 90px condensed title, the byline and tags on one line, a 16:8 picture, the body in a 684px column set in from the left, and three related cards.

## Components

- **Header:** wordmark (mark plus name at 21px, weight 500), a Product menu button with a chevron and four plain links, then the theme toggle, an outline "Talk to sales" and a black "Start free", all 18px. Below 1100px the links move into a full-screen sheet with 28px links on hairlines and two full-width buttons.
- **Product menu** (`.mega`): a white panel under the header with a mono eyebrow, two picture cards and a two-column list of parts (glyph, name, badge, grey line). Escape and a click outside close it.
- **Buttons:** `.btn.btn-solid` is black with white text (white in dark), 46px tall, 8px radius, 18px at 480; `.btn.btn-line` is white with a grey hairline; `.btn-pill` makes the outline a pill; `.btn-lg` is 56px; `.btn-xl` is 60 to 84px. One solid button per group.
- **Chips:** 44px outline pills; pressed is black with white text. A grey count sits at the right of the filter bar.
- **Segmented control and tabs:** a grey pill track with a white key for billing and table views; product tabs are grey pills on the selected tab only, with a grey caption under them.
- **Quote and stat:** a large quote with a hanging opening mark on a 1px left rule, the person with a pastel initials avatar; beside it one or two huge numbers, each with a grey line, on left rules.
- **Marquee:** a slow row of studio wordmarks (one family, varied weight, case and tracking) behind a round pause button, right under the hero.
- **Rail:** square pictures in a horizontal scroll-snap row that runs off the right, an arrow link under each, a "1 of 6" counter and round arrow buttons.
- **Feature rows** (`.frow`): hairline rows of name and badge with a date, a 4:3 panel, a grey line and arrow links at the right.
- **Story cards:** a square picture, the name at 24px and 500, a grey line, mono tags, and "Read story" with an arrow, four to a row.
- **Plans:** columns divided by hairlines, no cards: name, one grey line, price rows on hairlines, a full-width button, "Choose X if you" with small dots, then key features with green check discs. On phones each plan becomes an outlined card with 16px corners.
- **Notice:** a small mint pill like the announcement above the pricing headline, with a green badge, one line, a link and a dismiss button; never a full-width bar.
- **Questions:** on a lime band, the heading sticky on the left and the accordion on the right, with an arrow that turns when open.
- **Forms:** labels above 48px fields with a grey hairline, black on focus with a soft blue ring, red when invalid. Errors sit in a reserved line under each field. Success replaces the form with a mint panel that repeats the email address. The journal's letter uses an underlined field instead.
- **Footer:** black, the name at 28px, round icon links, four link columns under mono grey titles, a legal line.

## Do and don't

- Do keep text, links and buttons black, white or grey on the main pages. Don't colour headlines or buttons, and don't use a brand colour as the page background outside the journal.
- Do put colour in panels, tiles and bands. Don't use gradients, glassy cards or glows.
- Do keep headlines at 400 and set hierarchy with size and the two tones. Don't make headlines bold.
- Do keep panels, tiles, bands and pictures square-cornered. Don't round pictures or add borders to them.
- Do use mono capitals only for short labels. Don't set sentences or buttons in the mono.
- Do use arrow links for secondary actions. Don't put three buttons side by side.
- Don't use emoji, icon fonts, stock illustration packs or decorative blobs around the text.

## Voice

Short, confident and concrete, like a product team explaining one thing at a time. The first sentence of a headline makes a plain claim ("Run the studio, not the inbox."); the second says how, in everyday words. Use numbers only when they are real. No exclamation marks in headlines, no "revolutionary", "seamless", "all-in-one", "supercharge" or "unlock". Buttons are verbs of two or three words ("Start free", "Talk to sales", "Book a demo"). The journal may be a little warmer and more curious, like a magazine about the trade.
