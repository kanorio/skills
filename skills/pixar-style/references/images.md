# Images

## Workflow (read first)

- **Default: reuse the template's picture files.** Rename them, rewrite `alt` and captions, and use them even when the subject does not match the new brief. Do not re-render or redraw them. In your reply, list them as stand-ins to replace with real stills or photographs before launch.
- **A new image** only when the page cannot work without it, made in the same turn: write the file, confirm it exists, then reference it. Never hand picture work to a background task or subagent, and never reference a file that does not exist yet.
- **If it cannot be made**, leave the slot as a neutral block (the slot's own `background: var(--control)` with no `<img>`) and keep its caption.
- **Before handing over**, check that every `images/` path in the page exists.

## The picture language

The pictures are the colour of the site. Every one is a still from a computer-animated film: a soft, rounded, slightly simplified 3D world, lit like a film set.

- **What is shown:** places and objects, never characters. A harbour of stilt houses at dusk, a mossy forest floor, a snowed-in station, an attic with a shaft of light, a kite field, a glasshouse, a cup of tea on a table; for the studio itself, a quiet desk, a screening room, a corridor of server racks, a row of shading test spheres.
- **Light:** one warm key light (late sun, a window, a hidden practical light) against a cool fill; deep shadows, a little haze and depth of field, light film grain. Graded like a release still: blacks dark, midtones rich, a vignette at the edges.
- **Colour:** saturated, and each film in its own key, warm against cool: dusk orange against violet water, teal forest against pink caps, night blue against yellow windows, attic amber against brown. Never washed-out pastel, never neon.
- **Composition:** wide, eye-level or slightly low, the subject in the middle third, calm space in the centre for a white title. Keep the bottom fifth simple: the arc crops it.
- **People:** none in the template. Leaders use faceless clay busts on warm backdrops (`portrait-1` to `portrait-4`), lit like the stills. With real photography, use soft natural portraits on a plain background, shoulders up; never generate faces.
- **Sketches:** the small crops on a film page are pencil concept sketches on warm paper with a faint wash of colour, drawn from the same sets.
- **Never:** recognisable characters, mascots, toys, robots, monsters, talking animals or vehicles with faces; logos or readable text inside a picture; real films or franchises.

## Slots and ratios

Pictures are cropped with `object-fit: cover`. Source files are 1600 x 900 WebP; export real ones at the source size below, under 300 KB each.

| Role | Ratio | Source size | Where | Notes |
|---|---|---|---|---|
| Hero | about 2.5:1 (1.6:1 on phones) | 2400 x 960 | `.hero-media img` | Calm centre for the title; the bottom fifth is cut by the arc. |
| Banner | 4:1 (16:9 on phones) | 2400 x 600 | `.banner img` | Title sits left: keep the left third quiet. |
| Tile | 4:3 | 1200 x 900 | `.tile img` | Title in the centre. |
| Careers composite | about 2.3:1 | 1800 x 800 | `.promo-main img` | Text on the left over a dark gradient. |
| Poster | 2:3 | 800 x 1200 | `.poster-art img` | Compose vertically; the title is printed in the lower third in white capitals over a shade, so keep the subject in the upper two thirds. |
| Clip | 16:9 | 1600 x 900 | `.video img`, `#player img` | A different camera position for each clip. |
| Title strip | full width, 180 to 280px tall | 2400 x 500 | `.strip img` | A horizon or a wall, nothing busy. |
| Place circle | 1:1 | 1200 x 1200 | `.circle img` | Its own camera position; the subject centred. |
| Place sketches | 4:3 | 800 x 600 | `.thumb img` | Concept sketches or set photographs, never crops of the hero. |
| Portrait | 6:7 | 840 x 980 | `img.portrait` | Shoulders up, plain warm backdrop. |
| Split and lead pictures | 3:2, 12:5 | 1800 x 1200 | `.media img` | Rounded 20px by CSS; do not round the file. |
| Glass card | about 2.6:1 | 2400 x 920 | `.photo-card img` | The card sits left (or right with `.is-right`): keep that side calm. |
| Open Graph | 1200 x 630 | 1200 x 630 | `og:image` | The home hero still with the wordmark in white. Export as PNG or JPEG for production. |

Every `<img>` has `alt`, `width` and `height`. Each picture file appears once as `src` (on its first use); later uses carry `data-img="key"` and the script fills them, which keeps a single-file delivery small. Pictures inside links named by their own text use `alt=""`. Do not add `loading="lazy"` or `decoding="async"` in a single-file delivery; on a deployed site, lazy-load pictures below the first screen.

## The sample pictures

`assets/images/*.webp` are original renders made for this template, 1280 x 720 unless noted: `harbor` (stilt houses on a still harbour at dusk), `harbor-walk`, `harbor-boat`, `harbor-night` and `harbor-high` (the same harbour from the boardwalk, from a paper boat, at night and from above), `moss` (glowing mushrooms in a teal forest), `snow` (a lit station house in snowy pines at night), `attic` (a shaft of light through a round attic window), `kites` (kites over a green hill), `glasshouse` (a glasshouse behind hedges), `orchard` (an avenue of trees in rain), `teacup` (a cup and saucer on a wooden table), `screening` (an empty screening room with red seats), `desk` (a story desk under a wall of cards), `campus` (a tree-lined path to the studio), `racks` (a corridor of server racks with small lights), `spheres` (five shading test spheres), `ropeworks` (the old brick ropeworks across the river at dusk), `sketch-row`, `sketch-walk`, `sketch-boat` and `sketch-bay` (pencil sketches of the harbour, 520 x 390) and `portrait-1` to `portrait-4` (faceless clay busts, 420 x 490). They are free to use, but they are stand-ins: replace them with the user's own stills and photographs before launch and list every remaining stand-in in your reply.

## Generating pictures

When an image tool is available in the same turn and the user has no stills yet, keep one base prompt and change only the subject:

> Still frame from a stylised computer-animated film: [subject], soft rounded shapes, warm key light against a cool fill, gentle haze, shallow depth of field, light film grain, saturated but soft colours, wide eye-level composition with calm space in the centre, no people, no characters, no faces, no text, no logos.

Subjects that suit the style: a lighthouse on a rock at blue hour; a bakery counter at dawn with steam; a rooftop garden in late sun; a canal of moored boats under paper lanterns; a desert observatory under stars; a workshop bench with tools and wood shavings. Generate at the source size and check the set side by side: same light, same softness, same grain.

## Without an image tool

Keep the template's renders. If a slot has nothing suitable, leave it as a neutral block with its caption (see the workflow above). Never hotlink stock photos, and never use frames, posters or characters from real films unless the user owns them and supplies them.

## Wordmark and favicon

- The wordmark is live text: the name in Brygada 1918, weight 600, uppercase, letter-spacing 0.16em, 20 to 28px fluid, with no symbol beside it. It is the sample's own mark; never copy another studio's logo or add a mascot to it. If the brand has a real logo, put its SVG in `.wordmark` at about 28px tall instead.
- Add a favicon from the user's logo. Without one, use the wordmark's first letter in Brygada 1918, black on white.
