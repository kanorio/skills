# Illustration and images

This style speaks through flat geometric illustration printed with a riso grain. Every scene, tile and accent is built from the same handful of shapes in the same seven inks, so a new drawing for a new brief still looks like part of the set. Photos are optional and always secondary.

## The shape vocabulary

The sprite at the top of `assets/template.html` holds the motifs. Each is a `<symbol>` on a 100 by 100 grid whose parts take their color from `--a`, `--b`, `--c` and `--d`:

| Symbol | Shape | Good for |
|---|---|---|
| `#m-peak` | two-tone triangle peak with a snowcap and a smaller peak | mountains, venues, anything outdoors |
| `#m-sun` | disc cut by three horizontal stripes | daytime, heat, summer, schedules |
| `#m-arches` | a row of overlapping scallop domes on a bar | crowds, stages, tents, hills |
| `#m-star` | twelve-point starburst | news, highlights, prices, late nights |
| `#m-leaf` | a stem with paired leaves | nature, sustainability, gardens |
| `#m-seeds` | two rows of upright ovals | food, crowds, rhythm |
| `#m-eye` | an almond eye | art, film, discovery |
| `#m-moon` | two overlapping circles with a lens between | night, music, meetings |
| `#m-tent` | a two-tone tent with a door | camping, stays, markets |
| `#m-bowl` | a bowl with steam lines | food and drink |

Scenes (`#sc-hero`, `#sc-band`, `#sc-foot`) and the area map are compositions of the same shapes: peaks, striped suns, scallop clouds, rounded bars, domes, seed rows, a wave line.

## The inks

Seven inks, set as `--il-v` (vermilion), `--il-p` (peach), `--il-n` (navy), `--il-b` (cobalt), `--il-s` (slate), `--il-g` (greige ground) and `--il-w` (paper white). Use only these. The tile palettes `.p1` to `.p6` assign them to `--a` to `--d` plus a tile background; the hero slides `.s-day`, `.s-dusk` and `.s-night` do the same for the scene. In dark mode the inks stay recognizable: navy goes deeper, slate and greige go darker, the rest stay.

## The grain

Shapes that fade use one of four gradient fills (`.gv` vermilion fading down, `.gp` peach rising, `.gb` cobalt rising, `.gs` slate fading down). The `#grain` filter (fractal noise, then a hard alpha threshold) turns each fade into scattered dots instead of a smooth gradient. Solid shapes stay crisp. Rules:

- One to three grained shapes per composition, usually at the bottom or edge of a group: haze over a ridge, a block dissolving into the ground, the underside of a cloud.
- Never grain a UI surface, text or a photo.
- In a framework project keep the filter and gradients in one inline SVG sprite per page; CSS `filter: url(#grain)` resolves against the page.

## Drawing something new

1. Pick shapes from the vocabulary first. A ferris wheel is a circle with a ring of seeds; a lake is an ellipse in cobalt with a white deck; a city is rounded bars and domes.
2. Add a `<symbol id="m-name" viewBox="0 0 100 100">` with paths classed `.ka` to `.kd` (or fixed inks `.fv`, `.fn`…), largest shapes first.
3. Use it with `<svg viewBox="0 0 100 100" aria-hidden="true"><use href="#m-name"/></svg>` inside a `.tile.pN`, or with `x`, `y`, `width`, `height` on the `use` inside a scene.
4. Check it at 64px and at 300px, on paper, greige and in dark mode.

To repaint a scene for a real place, keep the layers (sky, sun or moon, far ridge in slate, a haze of grained peach, two or three big peaks, foreground domes and bars) and change the landmarks. An image-generation tool can help sketch a composition: ask for "a flat geometric poster illustration of <place>, simple triangles, circles and rounded bars, vermilion, navy, cobalt, peach and slate on warm greige, riso print grain, no text, no outlines", then rebuild it as SVG shapes so it stays sharp, small and themeable.

## Photos

Use photos only when the user supplies them: past editions, the venue, artists. They fit in three slots: the carousel slides (about 2:1, full bleed, nothing on top), news thumbnails (2:1, 6px radius) and featured tiles (1:1, with the title kept as text on top). Keep one treatment across the site (natural color, daylight, no filters), give each `alt`, `width` and `height`, and keep the riso art in the band, footer and side cards so the style survives. Never hot-link stock photos.

## Brand mark, favicon and Open Graph

- The mark is a two-tone peak with a small sun (`#mark`), colored through `--a` to `--c`: white and navy on the vermilion bar, cobalt and vermilion on white.
- The favicon (`assets/illustrations/mark.svg`) is the mark on a vermilion rounded square.
- The Open Graph image (`assets/illustrations/og.svg`) is 1200 by 630: the vermilion bar with the name, a striped sun and peaks on greige. Export it as PNG for production; social networks do not render SVG.
