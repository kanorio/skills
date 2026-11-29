# Renders, pictograms and photographs

This style is carried by pictures, in two kinds that sit side by side, even on the same page. **Products and processes** are shown as dark, lit, technical renders: the hero slides, technology banners, node thumbnails, the roadmap. **The company** is shown in bright, natural-light photographs: people at work and in teams, buildings under a blue sky, offices and campuses, used on careers, about, investors, sustainability and the related information tiles. The interface around both stays white, grey and one red.

The template ships original SVG renders only, so the corporate slots hold renders as placeholders; replace them with the company's own bright photographs (see "Photographs" below).

## The render language

- **One lighting setup.** A near-black background with a radial glow behind the subject, the subject lit from inside or from its edges (cyan, blue, violet), thin perspective lines or rings on the floor, a few tiny sparks. One red render is allowed per set (a lit floor), for events.
- **Render subjects are the product or its world:** a wafer tilted in light with its die grid and an iridescent rim, an isometric die with a glowing core, translucent stacked layers on micro-bumps, glowing waveguides, a lit tile floor with floating shards, a cleanroom corridor, a building at dusk, a solar field at dawn.
- **Composition:** 16:9 at 1600 by 900, subject right of centre so the left 45 percent stays calm for the headline. No text, numbers, logos or readable screens inside the picture.
- **The scrim:** the template lays a left-to-right dark gradient over every hero slide and banner, and the headline carries a soft shadow. Keep both when you swap pictures.

## Files in the template

`assets/images/` holds eight original SVG renders: `wafer.svg`, `die.svg`, `stack.svg`, `light.svg`, `grid.svg`, `fab.svg`, `campus.svg` and `solar.svg`. They are drawn with gradients, patterns and blur filters, weigh 2 to 30 KB each, and scale to any width. Reuse them freely; they are generic enough for most industrial and technology briefs.

## Slots and crops

| Slot | Ratio | Where |
|---|---|---|
| Hero slide | fills 460 to 620px tall, full width (`object-fit: cover`, focus at 70% across) | home carousel |
| Banner | fills 260 to 350px tall, full width | section landing pages |
| Render band | fills 400 to 520px tall, full width | mid-page bands (careers, the long view, an earnings call) |
| Card and tile | 16:9 | highlights, related tiles, overlay tiles |
| Zigzag | about 16:10, at least 300px tall | home, services tabs |
| **Round** | a circle cut from the middle of the render | node cards (110px), the platform page (150px), the site directory (90px), the generations curve (52px with a 3px red ring, dashed when planned) |

Square pictures for anything that frames a section; round pictures for things you can pick: a product, a process node, a site. Choose renders whose subject sits near the centre for the round slots.

## Making new renders

- **With an image tool:** ask for "a dark, studio-lit 3D render of <the brief's product or process>, deep navy background with a soft cyan glow, subject right of centre, thin perspective lines on the floor, crisp edges, no text, no logos, 16:9". Keep the same wording for every picture of a site so they look like one set. Export WebP at 1600 by 900.
- **Without an image tool:** draw SVG like the template's files: a radial gradient background, the subject built from polygons (isometric boxes: top, left and right faces in three shades), a blurred ellipse behind it for the glow, and thin lines for traces. Change the subject, keep the light. The script in a project can generate repeating parts (tile floors, panel rows) in a loop.
- Never hot-link stock photos or use pictures of real companies' products, plants or people the user has not supplied.

## Photographs (company, people, places)

- **Where:** careers banners and bands, about, investors, sustainability, leadership, the related information tiles, office and site thumbnails. Renders stay for products, processes and technology pages.
- **Look:** bright and natural: daylight, blue skies behind buildings, clean offices, engineers and colleagues at work or talking in small groups, a smile rather than a pose. Neutral to slightly warm colour, sharp, no heavy filters. A bright photo next to a dark render on the same page is normal in this style.
- **Text over photos:** keep the scrim and the headline shadow on banners and bands, or set the text on the tile bar below the picture.
- **With an image tool:** ask for "a bright, natural-light documentary photograph of <people or place from the brief>, daylight, clean modern setting, sharp, no text, no logos, 16:9" and keep the wording the same for every photo of a site.
- **Without one:** keep the template's renders in those slots and list in your reply which pictures the user should replace with real photos. Use photos of real people only when the user supplies them and has the rights.

## Pictograms and icons

- Interface icons are 24px line drawings in the sprite (`i-search`, `i-sun`, `i-moon`, `i-menu`, `i-close`, `i-pause`, `i-play`, `i-doc`, `i-check`, `i-alert`, `i-chev`, `i-chev-d`, and `i-link`, `i-mail`, `i-print`, `i-up` for the share rail), stroked 1.75 with round ends.
- Pictograms are 52px line drawings (`p-chip`, `p-gear`, `p-docs`, `p-bolt`, `p-drop`, `p-cycle`, `p-people`, `p-book`, `p-clock`, `p-globe`), stroked 1.5, white on the portal band and red on white pages. Draw new ones the same way: one idea, no fill.
- Chevrons after links are CSS borders, not icons.
- The share rail uses these generic line icons. Do not put social network logos on it; if the user wants share buttons for specific networks, use plain text labels.

## Mark, favicon and Open Graph

- The mark is a small red rounded square with a white pattern of five squares and four dots, kept in the sprite as `#mark` and coloured by `--accent`. Draw a new one for the brand from simple shapes inside the red square. Avoid globes, wafers with wordmarks over them and letterforms that read as an existing company's logo.
- `assets/illustrations/mark.svg` is the favicon; `assets/illustrations/og.svg` is the 1200 by 630 share image: a render on the right, the mark and name at the top left, a white headline, and the red slide pill with three dots at the bottom. Export it as PNG for production; social networks do not render SVG.
