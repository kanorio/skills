# Style guide: Mistral AI style

The look in one sentence: an off-white page of full-width hairline cells under an inset ruled hero, crisp grotesque headlines, pixel-art sprites drawn from character maps, and a warm ramp of stepped blocks from sun yellow to ember red that rises from the floor of the hero and lies in stripes under the footer, with a bright orange band closing every inner page.

## Tokens

Every color is one custom property on `:root` written as `light-dark(<light>, <dark>)` in `assets/template.html`. The page follows the system setting; the toggle pins a theme by setting `data-theme="light"` or `"dark"` on `<html>`, which only changes `color-scheme`. The same values are in `tokens.json`.

| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--bg` / `--bg-2` | warm off-white / a step darker | deep blue-black / a step lighter | the page / bands (threads), inactive tabs, table columns, hover |
| `--surface` | almost white | lifted blue-black | chips, floating cards, form cards, the selected chapter |
| `--soft` / `--soft-2` | light warm gray / hover | gray-blue / hover | secondary buttons, tags, the billing switch track, inline code |
| `--text` / `--text-2` / `--text-3` | ink / gray / lighter gray | cream / gray / dimmer gray | headlines and labels / body copy and leads / dim chips, row labels, placeholders |
| `--line` / `--line-2` | hairline / stronger | hairline / stronger | rails, cells, sections / inputs, the threads |
| `--ink` / `--ink-2` / `--on-ink` | ink / hover / off-white | cream / hover / ink | the primary button and the header's action cell. It flips with the theme. |
| `--band` / `--band-2` | deep blue-black / its hairline | darker than the page / its hairline | the one dark band ("Go further") and code panels |
| `--s1` to `--s5` | sun, amber, orange, red, ember | the same | the warm ramp: stepped blocks, stripes (`--s2` to `--s5`), the diamond, the mark, the cover kicker (`--s2`) |
| `--cta` | bright orange | the same | the signature orange: the closing band, the popular tab and the home quote card |
| `--pk`, `--pw`, `--pl`, `--ps`, `--pb`, `--pn`, `--pg`, `--pd`, `--pt` | ink, white, light gray, gray, sky, navy, leaf, dark leaf, soil | the same | the pixel palette, used only inside sprites |
| `.m-leaf`, `.m-sky`, `.m-ember`, `.m-sun` | three tints per hue (`--m0` base, `--m1` light tiles, `--m2` dark tiles) | deeper tints | mosaic panels and post covers |
| `--link` / `--focus` | burnt orange | light amber | links in prose, focus rings |
| `--err` / `--ok` | red / green | lighter versions | form errors / checks in floating cards |

Color has three jobs and no others. Neutrals carry the page. The warm ramp is architecture: blocks, stripes, the mark, and, as the bright orange `--cta`, the closing band, the popular tab and the home quote card. The pixel palette and the four mosaic hues belong to pictures. Buttons are ink or soft gray, never orange (on the closing band, one light and one dark button); headlines take the text color of their band.

On `--cta`, small text (eyebrows, captions, the "Most chosen" label, attributions) is ink; white is only for headlines and quotes of 24px and up, where it reaches about 3.2:1 (AA for large text). Never darken the orange to fit small white text. White on `--s4` passes AA for normal text; use ink, never white, on `--s1` to `--s3`.

## Typography

- **Schibsted Grotesk** (variable, 400 to 900) for everything readable. **Azeret Mono** (400 and 500) for eyebrows, tags, code, specs inside cards, dates and the names row's monospace treatment. Ligatures are off in mono.
- Display: weight 500, letter-spacing -0.025em, line-height 0.98, centered on home only. A 16 by 16 sprite may sit inline in it (`.display .px`), once.
- H1: 500, -0.02em, line-height 1, 72px at 1440, at the bottom left of the page head. H2: 500 at up to 56px, -0.01em, often centered on home. H3: 500 at 20 to 28px, almost no tracking. The tracking is slight: tighter than -0.025em reads as a different style.
- Body 16px at 400, line-height 1.55. Leads are 17 to 20px in `--text-2`, at most 46 characters wide.
- **Eyebrows and tags** are Azeret Mono 11px at weight 400, uppercase, letter-spacing 0.02em (the mono is already wide). Tags sit in a 22px gray box with a 2px corner; the pressed filter tag turns ink.
- Headlines are short statements that end with a period: "Small models. Your data. Your call."

## Spacing, layout and radius

- **The ruled canvas.** Sections run full width: `.frame` is `min(1728px, 100%)` with a 1px border on each side, so up to 1728px the cells reach the window edges, with 40px of inner padding at 1440. Only the hero and the 404 add `.frame-in`, an inset column of `min(1200px, 100% - 24px)` whose rails sit one cell from the edges at 1440, with `.node` squares where a section line meets them. Sections are separated by full-width hairlines (`.line`), never by gaps or shadows; inside them, content splits into joined cells with vertical hairlines.
- **The cell.** `--cell` is 120px at 1440 (8.334vw, minimum 48px): the size of every stepped block and the height of the names row. The gutter outside the hero rails at 1440 is exactly one cell, so the blocks stand in it.
- Section padding is 56 to 112px (`--sec`). Inner page heads are tall split heads, 200 to 320px: the eyebrow and H1 at the bottom left, a side cell divided by a hairline with one sentence and an optional small button. Spacing steps: 4, 8, 12, 16, 24, 32, 40, 48, 64, 96, 120px.
- Radius: 6px on buttons, inputs, floating cards and code, 8px on product cards, the chapter index and the billing switch, 12px on the hero pill, 2px on tags. Blocks, cells, mosaic panels, covers and avatars are square (0).

## Surfaces and depth

- Flat. Structure comes from hairlines: joined cells (`.grid3`, `.cells3`, `.plans`, the header) share borders and never float.
- Only things that hover over a picture get a shadow: the interface cards on mosaic panels (`.mcard`). Forms sit directly on the page.
- Dark link bands (`.deep`), the article cover and code panels use `--band`; inner pages end on the bright orange closing band (`.cta`). No gradients except the hard-stop stripes with their faint wash of light and shade, the stair bars and the cover's grid lines, no blur, no glow.

## Signature elements

Keep at least five on the home page.

1. **Boxed header cells.** The header is one row of cells divided by hairlines, edge to edge: brand, five nav cells, an empty stretch, the theme cell, a secondary cell and a solid ink action cell flush with the right edge. Nav cells collapse into a full-screen sheet of large rows under 900px; the header never wraps.
2. **Stepped blocks.** Squares of `--cell` in the warm ramp, stacked from the floor of the hero: a two-high column at the left edge, a three-two-one staircase at the right, a half block, and one rotated square (`.dia`). Lower blocks are warmer, higher blocks lighter. Sprites stand on top of them. The 404 view repeats a smaller version.
3. **Pixel sprites.** 16 by 16 pixel art (sun, cloud, drop, sprout, barn, panel, flake, chart, book, terminal, key, mail) drawn at whole-number scales (32, 48, 64px) with crisp edges. They stand on blocks, sit inline in the display headline, mark chips, cards, tabs and channels, and bob one frame up and down.
4. **A ruled hero, then full-width cells.** The hero sits between two rails one cell in from the edges, with small ink squares where lines cross them; everything below runs full width in joined hairline cells.
5. **Chips on threads.** A band of boxed chips (some highlighted with a sprite, some dimmed) with tiny squares on their left and right edges, and hairline threads running from the page edges to the cluster.
6. **Mosaic panels.** Fields of square tiles in three tints of one hue (leaf, sky, ember, sun), generated so each panel differs, with one small interface card and a sprite floating on them. Post covers use the same tiles with a centered sprite.
7. **Sunset stripes.** The footer ends with four full-width stripes from amber to ember, and the brand mark, enlarged to 112 to 176px, sits on the top stripe while the lark walks along them.
8. **Pixel chevrons.** Buttons and row links end in a pixel chevron (a CSS mask, so it follows the text color) that steps 2px right on hover.
9. **The closing band.** Inner pages end on a full-width bright orange band: an ink mono eyebrow at the top, a white headline of 24px or more at the bottom left, a light and a dark button at the bottom right.
10. **Tall split page heads.** The H1 sits at the bottom left of a tall head; a ruled side cell holds one sentence. Media heads swap the side cell for a mosaic panel.
11. **One recurring creature.** A small pixel creature from the brief's world (the sample's lark) stands on a hero block, rides a product card and walks on the footer stripes. It is never the logo.

## Components

- **Header** (`.hd`, `.hc`, `.hc-r`, `.hd-sec`, `.hd-cta`, `#theme-toggle`, `#menu-open`, `dialog.sheet`): see above. The current view's nav cell takes `--bg-2`. Under 900px the row is the brand, a wide "Get in touch" cell with a chevron, the theme cell and the menu cell.
- **Buttons:** 48px tall, 6px corners, regular weight, label and pixel chevron (`.go`). `.btn-ink` primary, `.btn-soft` gray secondary, `.btn-sm` 40px, `.btn-xs` 28px (`.back` flips the chevron for back links), `.btn-on` and `.btn-dk` on the closing band, `.btn-glass` on the dark cover, `.btn-wide` stretches with the chevron at the far end.
- **Page head** (`.phead`, `.ph-main`, `.ph-side`, `.frame.one`, `.ph-media`): tall and split; the H1 at the bottom left, one sentence in the ruled side cell, or a mosaic panel in a media head.
- **Hero** (`.hero`, `.terrain`, `.orbit`, `.b`, `.dia`, `.sp`, `.pill`): centered display headline and one outlined pill link (a mark tile, the label, a chevron tile), a hairline orbit arc in the corner, then the floor of blocks. Block positions are custom properties: `--x` cells from the edge (`.l` left, `.r` right), `--y` cells up, `--s` size, `--c` color.
- **Names row** (`.names`): five cells one block tall with invented customer names set as type in five treatments. Never fake logos.
- **Threads** (`.thr`, `.threads`, `.chips`, `.chip`, `.chip.dim`): centered H2 and the chip cluster on `--bg-2`.
- **Chapters** (`.chapters`, `.ch-nav`, `.ch`, `.mosaic`, `.mcard`): a sticky boxed index on the left that follows the row in view, and rows of text (H3, paragraph, soft button) beside a mosaic panel.
- **Stories** (`.stories`, `.st-tabs`, `.st-p`, `.st-fact`, `.st-q`): tall tab cells with sprites on the left (an amber tick marks the selected one), a white fact card and a solid orange quote card on the right.
- **Deep band** (`.deep`, `.cells3`): "Go further." and three tall link cells with a sprite at the top and the description at the bottom.
- **Cards** (`.grid3`, `.card`, `.post-card`, `.cover`, `.tags`, `.specs`, `.pc-f`): joined cells, a sprite or a mosaic cover, mono tags, an H3, muted text, and a specs list or a ruled footer row of date, author and arrow.
- **Product page** (`.intro`, `.pch`, `.pch-h`, `.fcells`, `.fc`, `.fc.wide`, `.fcells.three`, `.ch-sel`): a lead and a panel, then chapters with a sprite and an H2, each holding joined feature cells, some with a mosaic panel.
- **Product cards** (`.pcards`, `.pcard`, `.pc-l`): an 8px bordered card with a mosaic media area, a white label chip and a caption.
- **Customers** (`.lib`, `.lib-side`, `.lib-grid`, `.ccard`, `.ctile`) and the story (`.sto`, `.sto-n`, `.sto-b`, `.sto-q`): two featured stories on dark covers (a large sprite, a tag, a white headline, Learn more), then a sticky filter column beside solid color tiles with the name set in white as a wordmark; the story pairs the name with a panel, then a back link and a centered quote.
- **Article cover** (`.cover-hd`, `.cv-art`, `.cv-t`, `.cv-meta`, `.art-grid`, `.acard`): a dark full-bleed cover with a large checker sprite and the title on it, then prose beside a sticky fact card.
- **Closing band** (`.cta`), **numbers** (`.stats`) and **tinted cells** (`.cells3.tint`, light in both themes).
- **Toolbar** (`.bar`): a bold label, a live count, mono filter tags and a search field on the right.
- **Pricing** (`.seg`, `.plans`, `.plan.is-pop`, `.pop`, `.pi`, `.price`, `.feat`, `.cmp`, `.qa`): four joined plan cells, an orange "Most chosen" tab that sits above its column, a tile with the mark, a large price, a feature list where every line has its own small pixel line icon, and an ink button at the bottom; a comparison table with alternate columns shaded; FAQ rows with a pixel plus.
- **Docs** (`.docs`, `.d-side`, `.d-menu`, `.doc`, `.code`, `.note`, `.ptbl`, `.pager`, `.toc`): sidebar with search and groups, the article, and "On this page".
- **Forms** (`.form`, `.fld`, `.in`, `.err`, `.check`, `.radios`, `.rad`, `.done`): labels above fields, a reserved line under each field for its error, radio choices as boxes that turn ink when picked, a success panel with a sprite.
- **Footer** (`.ft`, `.ft-cols`, `.nl`, `.ft-row`, `.soc`, `.apps`, `.ft-bot`, `.tsw`, `.lang`, `.ft-land`, `.stripes`): four cells of links and the newsletter; a row of generic pixel icons and the app buttons; small print with the system, light and dark switch (one state with the header toggle) and a language menu; then the mark on the stripes.

## Do and don't

- Do let hairlines and cells do the layout. Don't add rounded cards with shadows or gradients. Section backgrounds are the page, `--bg-2` for one band, `--band` for dark link bands and the article cover, and `--cta` for the closing band; nothing else.
- Do draw product pictures as pixel sprites, mosaics and interface cards. Real photographs belong only on company, careers and customer pages, in square full-bleed cells. Don't use stock photos, smooth vector illustrations or emoji.
- Do keep sprites at whole-number scales of 16 (16, 32, 48, 64, 128px). Don't scale them to odd sizes or blur them.
- Do keep the warm ramp for blocks, stripes and the mark, and the bright orange for the closing band, the popular tab and one quote card. Don't color buttons, headlines or body links orange outside prose.
- Do keep one small creature at most, drawn for the brief, recurring on a block, a card and the footer stripes. Don't make it the logo and don't copy a character from a game or another site; every other sprite is an object from the brief's world.

## Voice

Plain, confident and specific. Short headlines that end with a period, often in two or three beats ("Small models. Your data. Your call."). Lead with what the visitor gets, then how ("Send coordinates, get an hourly forecast with an honest uncertainty band"). Numbers carry units. No exclamation marks, no hype words ("revolutionary", "next-gen", "supercharge"), no em dashes in sentences, no lorem ipsum.
