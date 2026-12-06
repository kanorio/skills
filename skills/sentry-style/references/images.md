# Images

One drawing language across the site: flat, shape-built mascots and simple product screens on violet. No outlines, no gradients inside characters, no stock photography.

## The mascot language

- Characters are built only from geometric shapes: an egg body tilted about 14 degrees, a round head, a cream belly oval, a half-moon wing, a crest of three triangles, a long triangular beak, a chevron tail, two stick feet. No outlines and no shading inside the shape.
- Brush art: `scribble.svg` and `brush-corner.svg` are plain strokes run through one SVG filter (`feTurbulence` with `feDisplacementMap` for ragged edges, a second streaky turbulence as an alpha mask for dry gaps), stacked two or three times at different widths and opacities. Redraw the paths, keep the filter.
- Palette: lavender `#8f7cf2` and deep lavender wings, cream `#fff1d8`, hot pink `#ff5cb0` crests, lime `#c9f25c` tails, orange `#ffb04a` beaks. Swap body colours between characters (pink, mint, orange, lime) to make a cast.
- Scenes are small and literal: pecking a bug out of a trunk of log lines, carrying an envelope, standing on a crate with a wrench, perched on a laptop, three on a branch over server racks. Confetti of tiny triangles, dots and plus signs around them.
- Keep one character per idea and let it hold one prop. Never cover text.

## Key art and screens

- Product screens are HTML, not pictures: `--screen` panels with mono rows, lavender bars and one pink highlight. They stay dark in both themes.
- Cover art for posts and stories (`images/cover-*.svg`) is a violet gradient with a faint 40px grid, one central motif (log lines, a trace waterfall, switches, a pulse line, a box with a tag, a mascot with a magnifier) and a few confetti marks.

## Slots and ratios

| Slot | Ratio | Where |
|---|---|---|
| Hero art | about 1:1 | `.stage-art`, between the panels |
| Corner mascots | 1:1, 230px | install band, 404 |
| Newsletter art | 6:5 | beside the `.mail` card |
| About and careers art | 16:9 or 3:2 | `.chero` |
| Team portraits | 3:2 sheet of circles | about, careers |
| Post and story covers | 16:9 | blog cards, post figure, office polaroids, featured event |
| Brand mark | 1:1 | header, footer, favicon, story thumbnails |

## With an image tool

Prompt pattern: "Flat vector illustration built only from simple geometric shapes, no outlines, no shading, a friendly woodpecker-like mascot with a tilted egg body, pink triangle crest, long orange beak and lime tail, doing <action> with <prop>, small confetti of triangles and plus signs, deep violet background `#1f1633`, palette lavender, hot pink, lime, orange, cream." Export SVG when possible; otherwise PNG at 2x with a transparent background.

## Without an image tool

Draw the mascots and covers as inline or file SVG from circles, ellipses and triangles, following the construction above; the sample files in `assets/illustrations/` and `assets/images/` show the shapes. Replace the woodpecker with an animal or object that fits the user's brand, built the same way. Never hotlink or copy images from other sites.

## Photos

When the brief supplies real photos (speakers, the team, an office), place them small: square or circular inside cards, story thumbnails or event cards, with a 4–6px radius. Keep heroes illustrated.
