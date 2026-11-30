# Images

Pictures carry the volume in this style: every page opens on a full-bleed picture, cards are mostly picture, and the type stays modest. Color live photos lit red or amber by the stage are the natural fit, with black and white for portraits of the band; the template proves the look with drawings only, so it never depends on images the user does not have.

## The image language

- **Big, dark, high contrast.** Picture heads carry a dark veil (the CSS adds it), so a white title reads anywhere on them. Live pictures are lit red or amber (`.tint-red`, `.tint-amber` turn the template's monochrome art into stage light); portraits stay black and white. The light sits in the middle or upper half.
- **Monochrome halftone for the template's art.** Light is drawn as dots on black: bigger dots where it is brighter, on a hexagonal grid. Shapes on top are flat black silhouettes or white line work, never shaded.
- **One red detail per drawing.** A rose window center, a record label, a play mark, sparks.
- **Record covers may carry one strong color.** A release is allowed a flat red, paper or single bright field (the `.cv` covers in the template); everything else stays black and white.
- **No faces.** People are backlit silhouettes: a head, shoulders, at most a guitar or a cap.
- **No text inside images.** Titles, prices and names stay in HTML.

## Slots and ratios

| Role | Ratio | Template file | Notes |
|---|---|---|---|
| Picture head and home slides | full width, cropped by `background-size: cover` | `stage.svg`, `band.svg`, `news-*.svg`, `cover.svg` through `art-*` classes | Keep the subject in the middle; the title sits centered (bottom right on home slides). |
| Album or release cover | 1:1 | `cover.svg`, or a `.cv` cover drawn from the mark | White line work over halftone with one red center, or one flat color. |
| News and video cards | 16:9 | `news-*.svg` through `art-*` classes | Black background, one subject centered. |
| Product | 1:1 | `p-*.svg` | Flat product on a light gray backdrop with a soft floor shadow; the same backdrop in both themes, like studio photography. |
| Category tile | 1:1 | `p-*.svg` | The product art with a dark fade at the bottom for the label. |
| Member portrait | 4:5 | `member-*.svg` | Backlit silhouette, the light from a different side for each person. |
| Wide band or venue | 16:7 | `band.svg` | Figures in a row against two light sources. |
| Grain | 320px tile | `grain.svg` | SVG `feTurbulence` noise turned into sparse black specks; the page sets its opacity, and `.grain` inverts it for light specks on dark cards. |
| Favicon and Open Graph | 32px and 1200 by 630 | `mark.svg`, `og.svg` | Export the Open Graph image as PNG for production; social networks do not render SVG. |

Decorative card pictures (news, videos, picture heads) are CSS backgrounds set by `art-*` classes, so `scripts/inline.mjs` embeds each file once however many cards use it. Add a class next to the others (`.art-name { --art: url("illustrations/name.svg"); }`) for new art. Pictures that are content (record covers, products, member portraits, the photo grid) stay `<img>` with `alt`, `width` and `height`, or get `role="img"` and an `aria-label` when they use a class. On a real site with photos, add `loading="lazy"` and `decoding="async"` to images below the first screen.

## Making new art without an image tool

Draw it as SVG. The halftone is a loop: sample a brightness function on a hexagonal grid and draw each dot as a zero-length line with a round cap, grouped by size so the file stays small.

```js
// node halftone.mjs > art.svg  (brightness(x, y) returns 0..1)
const W = 1200, H = 800, step = 16, levels = 8, ink = "#0e0e0e", dot = "#f1efe9";
const glow = (x, y, cx, cy, s) => Math.exp(-((x - cx) ** 2 + (y - cy) ** 2) / (2 * s * s));
const brightness = (x, y) => Math.min(1, glow(x, y, 600, 380, 220) + 0.25 * glow(x, y, 600, 760, 300));
const groups = Array.from({ length: levels }, () => []);
for (let j = 0, y = 0; y <= H + step; j++, y = j * step * 0.866) {
  for (let x = j % 2 ? step / 2 : 0; x <= W + step; x += step) {
    const r = (step / 2) * Math.sqrt(brightness(x, y));
    if (r < 1.2) continue;
    groups[Math.round(((r - 1.2) / (step / 2 - 1.2)) * (levels - 1))].push(`M${Math.round(x)} ${Math.round(y)}h0`);
  }
}
const paths = groups.map((d, k) => d.length ? `<path stroke-width="${(2 * (1.2 + ((step / 2 - 1.2) * k) / (levels - 1))).toFixed(1)}" d="${d.join("")}"/>` : "").join("");
console.log(`<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 ${W} ${H}" width="${W}" height="${H}"><rect width="${W}" height="${H}" fill="${ink}"/><g fill="none" stroke="${dot}" stroke-linecap="round">${paths}</g></svg>`);
```

Then add the subject on top as flat shapes (`<rect>`, `<circle>`, `<path>` in black with white strokes) and one red detail. Keep each file under about 60 KB by raising `step` or the minimum radius.

For small surfaces (a card corner, a badge) use the CSS halftone instead: the `.halftone` class draws equal dots with `radial-gradient`, and a `mask-image` fades them.

## With an image tool

Ask for: "monochrome halftone print, black background, large dots for highlights, a single [subject] as a flat black silhouette lit from behind, one small red accent, no text, no faces, high contrast, screen-printed tour poster look". Generate wide for picture heads and square for covers, then check that the subject sits in the middle, away from the edges the cuts take.

## Photos

When the user supplies photos (live shows, the band, products):

- Live pictures keep their red and amber stage light; portraits of the band go black and white with strong contrast (`filter: grayscale(1) contrast(1.15)` or in an editor). The CSS veil darkens picture heads further for the title.
- Products: one plain light backdrop and the same square crop for every product.
- Record covers keep their real colors.
- Crop live photos so the brightest area is away from the bottom edge, where the cut takes a bite.
- Never hot-link stock photos or images from other sites, and never use photos of real performers the user has no rights to.
