# Stickers, devices and images

This style has three kinds of pictures: die-cut stickers, the product on devices, and soft news covers. All three are inline SVG in the template, so they cost a few kilobytes and follow the theme where they should.

## Stickers

- **Look:** flat objects in a few warm, saturated colours, each with one darker shade on its right side for depth. A white die-cut edge and a soft drop shadow come from the `.sticker` class (a chain of CSS `drop-shadow` filters), so every symbol gets the same edge without drawing it.
- **Subjects:** one recurring, original character doing something in every sticker, next to one small object that names the idea: with a boat for "simple", a shell with a keyhole for "private", a lighthouse for "offline". The template's character is a small hermit crab with eye stalks (`#crab` with open eyes, `#crab-calm` with closed eyes); the `ch-*` symbols pair it with an object. Draw a new character for the user's brand from their own world: simple flat shapes, a face, one or two expressions. Never a duck, a bird or anything that echoes a known mascot. When the brief has no room for a character, use one object per idea (the `st-*` symbols).
- **Palette:** sticker colours are fixed hex values (yellow, coral, red, sea blue, teal, navy, sand). They do not change with the theme, like real stickers.
- **Composition:** a 160 by 160 viewBox, the object about 120px tall and centred, nothing touching the edges, water or ground as a band at the bottom when it helps.
- **No:** text inside stickers, gradients inside stickers, outlines in black, emoji.

### Making a new sticker

1. Sketch the object as four to eight flat shapes.
2. Add an SVG `<symbol id="st-…" viewBox="0 0 160 160">` to the sprite. Draw the light side first, then a darker shape over the right half, then small details.
3. For a character sticker, add a `<symbol id="ch-…" viewBox="0 0 160 160">` that places the object small in a corner and the character large in front (`<use href="#crab" …>`), so the character is always the hero.
4. Use it with `<svg class="sticker" viewBox="0 0 160 160" aria-hidden="true"><use href="#ch-…"/></svg>`, or with `role="img"` and an `aria-label` when it carries meaning on its own.
5. Look at it on white and on the dark background: the white edge should read as a sticker on dark and disappear softly on white.

An image-generation tool may be used for richer stickers: ask for "a flat vector sticker of <object>, a few saturated colours, simple shapes, white die-cut border, plain white background, no text". Export a PNG with a transparent background, at least 320px square, and keep `width`, `height` and `alt` on the `<img>`.

## Devices

- The bezels (`.phone`, `.tablet`, `.laptop`) are CSS; the screens are SVG symbols (`#scr-today`, `#scr-places`, `#scr-tablet`, `#scr-desk`) drawn with the `--scr-*` tokens, so they turn dark with the page. `.scr-dark` shows one device in dark mode on purpose.
- Redraw the screens for the user's product: its real objects, numbers and labels, in the same flat style. Keep text in screens short; grey bars stand in for long lines. Reuse shared parts through `<use>` (the template's `#scr-chart` and `#scr-row`).
- Real screenshots work too when the user has them: put an `<img>` inside the bezel instead of the SVG, cropped to the bezel's aspect ratio, with `alt`, `width` and `height`. Never show another company's interface.

## News covers

`.cover` with a `.tone-*` class: a soft two-colour gradient, a pale sun and a horizon drawn by CSS, and one sticker. Six tones ship (`dusk`, `day`, `night`, `sand`, `sea`, `dawn`); add more with the same two-stop pattern. A photo can replace the gradient when the post has one: keep the 16:10 ratio and the 18px radius.

**Scene covers (`.cover.scene`).** A lead story can carry a richer flat illustration: a layered sky, sea or land, a few props and the character at work, drawn as one `<symbol>` with a 320 by 200 viewBox (the template's `#scene-pier`) and shown with `preserveAspectRatio="xMidYMid slice"`. A CSS mask fades its edges softly into the page. Use one or two per list; the rest stay two-colour covers. An image-generation tool may draw it instead: ask for a flat, colourful scene with soft edges and no text, export it at 1280 by 800 or larger, and keep `alt`, `width` and `height`.

## Article screenshot panels

`.shot` with a `.tone-*` class: a square gradient panel (up to 440px) holding one phone, cropped at the bottom by the panel. Follow it with a callout that explains the picture. Use the product's own screens only.

## Wallpaper doodles

The notices view lays a `#doodles` SVG pattern over a soft two-colour gradient (`--wall-a`, `--wall-b`). The tile is thin line drawings from the product's world (here waves, a moon, a shell, a star, an anchor, a fish and a boat), stroked with `--wall-ink` at low opacity. Redraw the tile with the user's own objects; keep it faint, line-only and small (a 180px tile scaled to 0.65, so it repeats about every 120px).

## Photos and avatars

- People are round initials avatars (`.av`) unless the user supplies portraits; then crop them square and keep them round.
- Never hot-link stock photos. Every raster image has `alt`, `width` and `height`.

## Mark, favicon and Open Graph

- The mark is a circle with a vertical blue gradient and one white glyph from the product's world. Replace the glyph and the `#mark` symbol, and the two files in `assets/illustrations/`.
- The Open Graph image is 1200 by 630: white, the mark centred, the name and tagline under it. Export it as PNG for production; social networks do not render SVG.
