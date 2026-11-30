# Pictures and drawings

A real site in this style runs on photographs, and the home canvas most of all: every tile there should be a photo, with drawings only as the odd joke tile. The photos are flash-lit drinks and dishes on flat backdrops, products cut out on white, and candid campaign shots. Black ink illustrations (pointing hands, little characters, a sticker, a doodled object in a dashed box) are the jokes on top. The template ships marker drawings in every picture slot as stand-ins, so the layout reads before the user's photos arrive.

## The photographic language

- **Ink:** extra illustrations are black (or white on the about page) hand-drawn lines with little or no fill; the line wobbles, the fills stay flat and few. Hand lettering is single-stroke marker capitals, drawn as SVG paths, never a rotated font.
- **Products:** cut out on pure white or transparent, shot straight on, no props, no shadow box. They stand on the page with nothing around them.
- **Food and drink:** one subject on a flat light-gray or colored backdrop, hard flash or bright window light, a little grain, square or 4:3, the subject filling two thirds of the frame.
- **Campaign and stories:** direct flash, real people mid-action, slightly odd framing, saturated color. Never moody, never stock lifestyle.
- **Hero tile:** a dark, busy photo that can carry white display type over its lower left; keep the subject to the right.
- One grade for the whole site. No filters, no gradients over photos, no rounded corners.

## Slots and ratios

| Role | Slot | Ratio | Notes |
|---|---|---|---|
| Home hero | `.hero-media` | fills the first screen | Dark picture, subject right, type left. The drawing stand-in sits on `--panel-deep` with grain. |
| Bento tile | `.tile-media` | the tile's shape (1:1, 1:2, 2:1, 2:2) | Photos fill the slot (`object-fit: cover`). Stand-ins: a drawing on a flat panel color. |
| Cut-out product | `.cutout-art`, `.pdp-art`, `.version` | 1:1 | Cut-out photo or drawing on the page color, nothing behind it. |
| Journal and recipe | `.story-art`, `.recipe-photo`, `.mini .story-art` | 4:3, 5:6, 1:1 | Food on the studio backdrop (`.panel-studio`) or a flat panel. |
| Promo tile | `.promo .art` | 2:1 | Dark photo with white display type over it. |
| Basket line | `.line-art` | 76px square | The product cut-out on the studio backdrop. |
| Ink illustrations | `.band-art`, `.note-box svg`, `.tossed`, `.hand` | free | Black line art; the template's hand is `#d-hand`. |
| People | `.collage .shot` | 4:5 | The user's portraits; stand-ins are bust doodles without faces. |
| Favicon and Open Graph | `assets/illustrations/` | 40px mark; 1200 by 630 | See below. |

## Using photos

Replace a stand-in `<svg>` with `<img src="images/name.webp" alt="…" width="…" height="…" decoding="async">` inside the same slot, and add `img { width: 100%; height: 100%; object-fit: cover; }` for that slot (`object-fit: contain` for cut-outs). Every image has `alt`, `width` and `height`; add `loading="lazy"` below the first screen only on a deployed site. Keep photos in `images/` and reference them with full paths so `scripts/inline.mjs` can embed them.

## Generating pictures

When the user has no photos and an image tool is available:

> Bright direct-flash photograph of [subject] on a flat [light gray / pastel] backdrop, slightly from above, hard shadow, a little film grain, saturated but natural color, no text, no logos, no people facing the camera.

For cut-outs: "[product] standing upright, straight-on product shot, isolated on pure white, soft even light, no shadow, no text". Generate at twice the slot size, crop to the ratio, and check the set side by side: same light, same grade.

## The drawing stand-ins

- One marker line with round caps; in the sprite the width is `var(--dw, 3.2)` in a 200 by 200 viewBox. Big slots set `--dw` lower (1.7 to 2.6) on the host.
- Lines use `currentColor`, so they flip in dark mode; fills come only from tokens (`var(--panel-*)`, `var(--bg)`, `var(--glass)`).
- One object per drawing, at most one small companion. No text inside drawings, no faces with features, nothing that looks like a real product or logo.
- To add one, put a `<symbol id="d-name" viewBox="0 0 200 200">` in the sprite, copy the inline style from an existing symbol, draw back to front, and reuse `#p-jar`, `#p-squat`, `#p-bottle`, `#p-label` where they fit.

Never hotlink stock photos, and never use photographs, logos or artwork from a real brand unless the user supplies them with permission.

## Favicon and Open Graph

- The favicon (`assets/illustrations/mark.svg`) is the brand mark in one solid color. Replace it with the user's mark the same way.
- The Open Graph image (`assets/illustrations/og.svg`, 1200 by 630) repeats the home canvas: grid paper, the window, the hero with white display type, the caption strip and its tag. Export it as PNG for production with the fonts outlined.
