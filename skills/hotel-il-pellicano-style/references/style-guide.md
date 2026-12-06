# Style guide

## Tokens

All colours are OKLCH custom properties on `:root` (blush) and `[data-theme="dark"]` (night). Components only use the tokens.

| Token | Blush | Night | Job |
|---|---|---|---|
| `--bg` | `oklch(93% 0.021 22)` | `oklch(23.5% 0.03 20)` | the canvas: header, introductions, collage, booking page |
| `--surface` | `oklch(99.3% 0.008 95)` | `oklch(28% 0.028 22)` | white bands, the drawer, the tab, sheets and forms |
| `--cream` | `oklch(96.6% 0.02 88)` | `oklch(26% 0.022 40)` | the letters band above the footer |
| `--text` | `oklch(45% 0.006 60)` | `oklch(89% 0.016 70)` | typewriter grey: every word you read |
| `--text-muted` | `oklch(50% 0.006 60)` | `oklch(74% 0.016 60)` | meta lines, counts, small print |
| `--border`, `--hair` | grey, grey at 55% | pale, pale at 40% | outlined buttons and fields; hairlines under list rows |
| `--accent` | `oklch(42% 0.155 24)` | `oklch(73% 0.125 22)` | wine red: wordmark, seal, Book, script headings, chosen filter |
| `--solid` | the text grey | pale | the one solid grey button in the letters band |
| `--stripe`, `--stripe-2` | awning yellow, cream | ochre, dark cream | the footer stripes only |
| `--frame` | warm white | pale ivory | the white border of every print, in both themes |

Night is a late wine-brown evening, not black: prints keep pale borders, the red lightens to a rose that still reads as the seal.

## Type

- **Pen script** (`--script`, La Belle Aurore 400): hero titles (`--fs-hero`, 40–60px), section headings and introductions (`--fs-script`, 26–32px, line-height 1.25), the drawer's thank-you lines and every success message. Sentence case, never capitals, never bold, never under 22px.
- **Typewriter** (`--type`, Courier Prime 400 and 700): everything else. Body 16px with line-height 1.45; labels, filters, tabs, buttons and breadcrumbs in capitals; card names in bold capitals (`.name`); small print 13px.
- **Footer and letters band** use a plain high-contrast serif from the system (`--serif`) in spaced capitals, quieter than the typewriter.
- No third family. The wordmark is drawn as SVG paths from a condensed open font with wide tracking; it is never typed.

## Layout and spacing

- One centred column, `--col` = 935px, on every page. Text blocks narrower (`.narrow`, about 62ch). Bands span the full width.
- Section rhythm `--sec` (64–112px). Gaps `--gap` (28–50px). Collage rows 64px apart.
- The collage: pairs of prints in a 1.77 : 1 grid; the next pair flips to 1 : 1.77; the narrow print is portrait (3 : 4.15), the wide one landscape (3 : 2); one of each pair starts lower (`.lift`). Cards follow the same rule: two columns, the right one starts lower.
- The header is 80px high (58px on phones), one row at every width; it never wraps. The wordmark is about 205px wide at full width; the white tab below it is about 150 × 93px with a 66px seal.
- Phones: one column, collage pairs stack, heroes shrink to a 210px band (250px on home), the Book button becomes a red bar fixed to the bottom and the shop tab a small white square above it.

## Surfaces and shadows

- Flat surfaces only. Blush canvas, white bands, cream letters band, striped footer.
- Prints (`.print`): 6px white frame and a 1px, very soft shadow. Full-screen heroes have no frame.
- The drawer, the dates note and the news card are the only floating surfaces; they carry one soft shadow.
- Corners are square everywhere except the Book button (5px), the tab (18px bottom corners), the round hero arrows and the round follow icons.
- One film-grain layer (`body::after`, SVG noise in `overlay` blend) lies over the whole page; the photographs carry no grain of their own.

## Signature elements

1. **The seal** (`#stamp`): a filled wine-red rosette with a scalloped edge (no rings) and a parasol over two waves drawn in the light ink, pinned across the seam between two bands (`.seam .stamp-lg`), rotated a few degrees. It also lives in the tab, the drawer and the booking page.
2. **The white tab** (`.tab`): hangs under the header at the right edge, square on top and rounded below, carrying the seal; it links to the shop.
3. **Prints**: every photograph that is not a hero is mounted in a thin white border, scattered in two staggered columns; the gallery uses three staggered columns of large prints, many in black and white (`.bw`).
4. **Two hands**: pen script for what is said, typewriter for what is read and pressed.
5. **The awning footer**: wide vertical stripes of yellow and cream behind the small wordmark, a tagline in spaced capitals, a rule-bounded row of links and the address.
6. **The news card** (`#postcard`): on the home page, a small white card in the corner with a print, a typed kicker, the name in bold typewriter capitals and one link, closable and remembered.

## Components

- **Header** `.top`: burger and "Opening dates" left, wordmark centre, languages, theme and the red `.btn-book` right; the dates note `.dates-pop` drops below.
- **Drawer** `dialog.drawer`: white panel from the left, the seal, languages, large typewriter links, a small "also" list.
- **Hero** `.hero` (home: photograph only) and `.hero.titled` (inner pages: veil, breadcrumbs `.crumbs`, script `h1`).
- **Collage** `.collage > .pair(.flip) > figure.wide|.tall(.lift)`: print plus `.cap` with a bold name, a line and `.btns`.
- **Cards** `ul.cards > li`: print, `.name`, one line, `.meta`, outlined buttons.
- **Buttons** `.btn` square outline, typewriter bold capitals, 50px high; `.btn.solid` grey; `.btn.red` only for the booking request.
- **Filters** `.filters` (aria-pressed words with a red underline, a count, an empty note), **tabs** `.tabs` (tablist, arrow keys), **chips** `.chips` (gift amounts).
- **Hairline lists** `.hairs` with `.row` (name and price or time).
- **Forms** `.form` boxed fields, typewriter labels, `.err` tags floating under the field, a `.success` panel with a script line.
- **Letters band** `.letters` and **footer** `.stripes`.
- **Booking** `.book-grid`: `.sheet` with `.cal-top`, two `.month` grids and a legend; `.sheet.choices` with dates, room, guests, name, email, code and the summary.

## Do

- Keep the canvas blush and the bands white; let photographs bring the colour.
- Give every print its white border, and keep the collage staggered.
- Write headings by hand and keep them short; let the typewriter do the explaining.
- Use the red only for the wordmark, the seal, Book, script headings and the chosen filter or tab.
- Keep the footer stripes wide and the footer text small.

## Don't

- Don't use the script for buttons, labels, prices, forms or long paragraphs.
- Don't round the buttons, add gradients or drop heavy shadows.
- Don't add a second accent colour or coloured section backgrounds beyond blush, white and cream.
- Don't put photographs edge to edge in grids; they are prints on a page, with air around them.
- Don't use an animal or a borrowed emblem for the seal; make the seal from the brand's own story.

## Voice

Warm, unhurried and specific, like a note left on a pillow. Short sentences, real details (the hour the bar opens, the name of the boat, the year the pines were planted), a little humour, no superlatives. Script lines are said out loud ("Long days, made slowly", "See you at the cove"); typewriter lines inform ("Open daily 10.00 to 19.00"). Use local words sparingly and only where the place really uses them.
