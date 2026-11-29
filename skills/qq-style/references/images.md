# Aurora, glass and images

In this style the colour field is the picture. The template has no photographs: every hero, page head, cover and figure is a palette seen through fluted glass, often with soft white shapes behind it. All of it is CSS and inline SVG, so it costs nothing to load and follows the theme.

## Making an aurora surface

```html
<section class="pagehead aurora au-ice fade">
  <i class="flutes" aria-hidden="true"></i>
  <svg class="frost f1" aria-hidden="true"><use href="#g-drop"/></svg>   <!-- optional -->
  <div class="wrap"><h1>Title</h1><p>One sentence.</p></div>
</section>
```

- `.aurora` draws the light and the glass; `.flutes` adds the refraction (leave it out and the glass looks flat). Content inside sits above both.
- Pick a palette class: `au-night` (home hero and 404, white glowing text), `au-ice` and `au-dawn` (pale inner glass, dark text), `au-tide`, `au-ember`, `au-lilac` (covers and figures, no text). Add `.fade` when a band ends in the page. Add `.live` only to the home hero.
- Flute width is `--flute` (36px, 22px on phones); large pale surfaces use 40 to 52px, covers 18 to 28px. Narrower flutes read as finer glass.

### Recolouring for a brand

Change only the seven stops of a palette (`--a0` to `--a6`), keeping the structure: a dark top (`--a0`, `--a1`), one bright cool field (`--a2`), one saturated field (`--a3`), a lighter middle (`--a6`), and a warm, pale foot (`--a4`, `--a5`). Keep at least 20 points of lightness between the top and the middle of the night palette so the white title stays readable; keep the pale palettes above 84% lightness so dark text stays readable. Define the dark-mode version of any pale palette next to `[data-theme="dark"] .au-ice`.

## Frosted shapes

- Big filled silhouettes, white at about 80% and blurred 4 to 6px, placed behind the glass so the flutes cut through them: one or two on heads and covers, five or six scattered and cropped at the edges on the stories banner, one huge and very soft (blurred about 34px) behind the download screen, two or three soft clouds behind the sign-up card.
- Draw them as `<symbol id="g-…" viewBox="0 0 100 100">` with one to three filled paths: a moon, a drop, a wave, a lamp, a star, a ring, a boat, a cloud. Choose objects from the user's world (a ticket, a vinyl record, a cup, a leaf).
- No outlines, no text, no faces, no animals, no mascots, no logos.

## When the brief has photographs

Photos and product screens are welcome on story covers, in the phone frame on the story page, in figures and for people, but they never replace the night aurora on the home hero or the pale glass on download and sign-up.

| Role | Ratio | Where | Treatment |
|---|---|---|---|
| Story or episode cover | 5:4 | `.cover` | Replace the glass with an `<img>` at full size, 12px corners, no shadow; bright, friendly illustrations or soft photographs |
| Product screen | 9:18.5 | `.phone` in a `.panel.duo` | The app screen inside the dark phone frame |
| Venue or event photo | 4:3 | `.fig`, `.night` (as a 96px thumbnail) | Night-time, warm light, low contrast; 12px corners |
| Team portrait | 1:1 | `.team .av` | Circular, 72px; keep initials when there is no photo |

- One picture language: soft light, a little haze, colours close to the palette in use (night for venues, bright and pastel for story covers). No harsh flash, no stock smiles.
- Every `<img>` has `alt`, `width` and `height`, and no `loading="lazy"` in the single-file deliverable (sandboxed previews never scroll it into view).

### Prompts, when an image tool is available

- Cover: "Long-exposure photograph of [subject] at night, soft violet and teal light, gentle haze, shallow depth of field, calm, no people facing camera, no text."
- Venue: "Quiet room at night lit by warm lamps, rows of chairs facing nothing in particular, soft shadows, film grain, no logos, no text."

Without an image tool, keep the aurora covers with frosted shapes and list the missing photos in your reply. Never hotlink stock photos.

## Icons, mark and share image

- Icons are inline SVG line icons on a 24px grid with a 1.6 stroke and round caps (`.i`), drawn in the sprite at the top of `<body>`. Platforms are named in text beside generic device icons; never draw store badges or platform logos.
- The brand mark (`#mark` in the sprite and `illustrations/mark.svg`) is a small aurora disc with a white glyph; redraw both for the user's brand.
- `illustrations/og.svg` is the 1200 by 630 share image: the aurora, the flutes, the glowing name and a pill. Redraw it with the user's name and palette.
