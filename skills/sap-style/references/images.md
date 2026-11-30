# Photographs, product panels and small marks

This style pictures people at work and the product helping them: photographs in rounded frames, each with at most one small white interface panel on top, and product windows drawn in HTML. The template ships no image files: scenes are CSS gradients and every panel is HTML, so they follow the theme and stay sharp.

## Scenes (the stand-in for photographs)

- `.scene` plus a tone class draws three soft glows over a gradient. Tones: `.t1` sky, `.t2` teal and mint, `.t3` warm amber, `.t4` night blue and violet (the same in both themes), `.t5` lavender. Light tones dim automatically in the dark theme.
- Alternate tones down a page so neighbours differ; keep `.t4` for heavy places (the story head, the carousel card, the dark news card, the event page).
- Ratios by role: band photos 16:10, function card frames 4:3, tiles 16:10, featured stories and cards 16:9, the story video 16:7, the article hero 21:8 (4:3 on phones).

## Photographs

- When the brand has real photographs, put one inside each scene as `<img>` (`.scene > img` fills the frame with `object-fit: cover`) and keep the panel, logo chip or play mark on top.
- One photographic language: people at work in bright, real workplaces (a plant floor, a warehouse, a clinic, an office), natural light, slightly cool, often a tablet or a laptop in hand, nobody looking at the camera. The story head and the carousel use wide shots that can take a dark fade on one side.
- If an image tool is available and the user wants photos, ask for "a photograph of <a person doing the brief's real work> in a bright modern workplace, natural light, cool tones, room on one side for text or a panel, no text, no logos, no readable screens". Without such a tool, keep the scenes and write a placeholder caption that says which photo belongs there (the template does this in the story).
- Never hot-link stock photos or use pictures of real companies' products or people the user has not supplied.
- Every raster image needs `alt`, `width` and `height`, and no `loading="lazy"` above the fold.

## Product panels

- One idea per panel: a task and its state. A `.mini` holds one or two `.mini-row`s (an icon tile, a bold line, a small detail, an optional status chip), or a request bubble and its answer.
- Use the brief's own nouns and believable numbers ("148 invoices today, 13 to review"). Status chips: neutral (`.chip`), done (`.st-ok`), needs attention (`.st-warn`).
- The home window (`.app`) is the one large panel per site: the brief's own task from the request to the approval, with a side panel listing the result. Feature boxes hold a table (`.ui-t`) or a panel on the soft gradient.
- Panels are drawings of an interface, not screenshots. Never paste screenshots of real products.

## Small marks

- `#star` is a flat pale four-point star. Use it half off the edge of a section or behind a set of figures, once per view at most, never as a bullet and never over text.
- `.blocks` is a strip of square color blocks (one with a quarter circle) at the corner of a frame; `.blocks.bl` is the three-block version for the lower left. One or two per site.
- `svg.nodes` draws dashed lines between small white tiles with line icons over a photograph: the platform connecting the work. Use it on industry or use-case frames only.
- `.play` marks a video frame. Without a real video, the frame stays decorative and the caption says what belongs there.

## People

- Avatars are circles: a gradient (`.av`, `.a2`, `.a3`) with initials, or a real photo cropped to a circle at the same size.

## Brand mark, favicon and Open Graph

- The sample mark is a rounded square in a violet-to-blue gradient with a white four-point star, kept in the sprite as `#mark`. Draw a new one for the brand: a simple shape in the brand's colors. Avoid letters or shapes that read as an existing company's logo.
- Customer logos in the sample are a generic glyph (`#lg1` to `#lg3`) beside the name in small caps (`.logo-chip`). Use real customer logos only when the user supplies them with permission.
- The Open Graph image is 1200 by 630: the home band gradient, the mark, the headline in white and a simplified product window. Export it as PNG for production; social networks do not render SVG.
