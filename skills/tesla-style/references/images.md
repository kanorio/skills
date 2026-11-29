# Pictures and images

This style is picture first: every product hero, photo card and feature card is a large picture with the name and two buttons on it. The interface has no colour of its own, so the pictures carry the mood.

## The photographic language

One photographer, one way of looking:

- **Products in place:** the product seen from the side or at a low three-quarter angle in the lower half of the frame, leaving the top third calm for the name, the sub-link and the buttons. Natural daylight: a pale gray-blue sky, asphalt or sand underfoot, soft late-morning or afternoon light, never harsh midday sun. Heroes, lineup cards and feature cards are daylight pictures; night and dusk belong only to the studio, the energy pages and pictures inside black bands.
- **Places:** wide, empty and calm: a coast road, a mountain pass, a city street at night, a desert track, a house with a clean roof line. Level horizons, no people, no other brands.
- **Studio:** a dark gray wall and floor with a soft pool of light, for a lineup card or a second hero slide.
- **Details:** the cabin from the seat, a charger, a battery on a wall, panels on a roof. One subject, filling the frame.
- **Color:** natural and slightly cool, with one warm accent (a low sun, a lit window). No filters, no duotones, no text or logos in the picture.
- **Tone:** every hero and card picture is either clearly dark or clearly light where the text sits (the top of a hero, the bottom left of a photo card). Mark it with `data-tone="dark"` or `"light"` on the slide or card; the header and the text follow it. The daylight placeholders are light (carbon text); photographs with deeper skies or roads may be dark (white text).
- **Corners:** pictures inside the page width get 8px corners; heroes and bands run edge to edge with square corners. A picture directly above a black band fades into it.

## Slots and ratios

| Role | Ratio | Source size | Where | Notes |
|---|---|---|---|---|
| Hero slide | 16:10, cropped to fill | 2400 x 1500 | `.slide .media` | Calm top third for the name and buttons; product in the lower half. Phones crop to the middle; keep the subject there. Energy and About heroes fill the viewport. |
| Product on a hero or card | 3:1 drawing or cut-out | 1800 x 600 | `.slide .car`, `.pcard .car`, `.fcard .car` | Sits on the picture's ground line. Use a transparent PNG or WebP cut-out of the user's product, or the template's drawings. |
| Photo card | about 16:9 (4:5 on phones) | 2048 x 1160 | `.pcard .media` | A calm place or a studio; darker or plainer at the bottom left for the name. |
| Feature card | 3:4 portrait | 900 x 1180 | `.fcard .media` | One detail per card: cabin, charger, sensors, cargo. Darker at the bottom for the title. |
| Wide media card | 16:7, cropped | 2688 x 1176 | `.media-card` | The product moving through a place, or the picture a progress tab shows. |
| Pair and ash-card pictures | 16:11 or 4:3 | 1600 x 1100 | `.pair img`, `.feature-media img`, `.duo img` | Details. 8px corners. |
| Scene with text | 16:10, cropped | 2400 x 1500 | `.scene-text .media` | A plain sky in the top third for the headline and paragraph. |
| Closing panel | 16:10, cropped | 2400 x 1500 | `.cta-panel .media` | The bottom third fades into black below it. |
| Drive photo | 586:460 | 1200 x 940 | `.drive-photo` | Follows the chosen model. |
| Configurator, inventory, specs | 3:1 drawing | none | `#cfg-car`, `.inv .car`, `.mega-car .car`, `.drawing .car`, `.explore-car` | Must change colour: use the drawings, or one cut-out per colour swapped by the script. Specs and Explore show the product in white. |
| Map | 4:3 | 1200 x 900 | `[data-map] img` | A simple drawn plan; pins are placed in percent and sit on the same layer, so zooming keeps them in place. |
| Open Graph | 1200 x 630 | 1200 x 630 | `og:image` | Dark studio, the product, the wordmark. Export PNG for production. |

Every `<img>` has `alt`, `width` and `height`. Do not use `loading="lazy"` on hero slides; use it only far below the first screen. Alt text describes the scene ("A white SUV below snowy peaks at the blue hour"); background pictures behind a described drawing get `alt=""`.

## The product drawings

The template draws its products as flat side views in the SVG sprite: `#car-sedan`, `#car-suv`, `#car-compact` and `#car-pickup`, each in a 600 x 200 box with the ground at the bottom, `#wheel` with two rim designs, and `#battery`, a front view of the home battery in a 200 x 360 box.

- The body is `currentColor`, so a paint class on the `<svg class="car paint-…">` repaints it. Add a paint by adding a `.paint-<name>` class and a swatch with the same colour.
- `wheels-sport` on the `<svg>` switches the rim design through the `--aero` and `--sport` custom properties.
- Glass, lights, tyres and the ground shadow are fixed colours, so any paint reads correctly.
- For another product (an e-bike, a scooter, a camper, a battery, a speaker), draw a new `<symbol>` in the same 3:1 box: a simple side view built from a few shapes, the main body in `currentColor`, details in two or three fixed grays, one light accent. Never trace a real model's silhouette, grille, badge or logo.

## Generating pictures

When an image tool is available, keep one prompt pattern per role so the set looks like one shoot:

- Hero: "Wide landscape photograph of [an empty coast road] in [clear late-afternoon light], level horizon, calm sky in the top third, empty road surface in the lower half, natural colors, no people, no vehicles, no text."
- Product cut-out: "Studio product photograph of [the user's product], side view, even soft light, on a plain background, no reflections, no text, no logos." Remove the background before use.
- Studio: "Empty dark gray photo studio, seamless wall and floor, a soft pool of light on the floor in the center, no objects, no text."
- Detail: "Photograph of [a slim battery mounted on a garage wall beside a charger], soft daylight, clean and tidy, natural colors, no people, no text."

Generate at the source size, crop to the slot ratio, export WebP or AVIF under 400 KB for heroes and 200 KB for the rest.

## Without an image tool

The template's pictures are flat geometric scenes: a pale gray-blue sky in bands, simple shapes for the sea, mountains and buildings, a pale asphalt or sand ground from about two thirds down for the product to stand on, and lane markings. Keep that ground height so the drawings sit on it in heroes and cards. Make new ones the same way as SVG files in `images/` and reference them with `<img>` so they can be swapped for photographs later. Tell the user which pictures are placeholders.

Never hot-link stock photos, and never use photos of a real vehicle, product, place or person unless the user supplies them with permission.

## Brand mark and favicon

- The wordmark is text: the brand name in capitals, 600 weight, spaced 0.5em. Replace it with the user's own logo as inline SVG at 16 to 20px tall, colored by `currentColor` so it follows the header's tone.
- The favicon is a simple mark in white on a carbon rounded square.
