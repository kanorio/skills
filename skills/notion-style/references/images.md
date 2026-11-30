# Illustrations and images

This style draws instead of photographing. Drawings carry the warmth; product views carry the proof; photos are the exception.

## The illustration language

- **Line:** thick, confident ink outlines with round caps and joins: 3px at hero size (400 by 320), 3px at card size (160 by 100), 1.6px in 40px avatars. Slight hand-made unevenness is welcome; mechanical perfection is not.
- **Solid ink:** hair, shadows under objects, the dark side of a book or an envelope, a pupil. Use `fill="currentColor"`, so it follows the theme.
- **Paper:** faces, pages, envelopes and bubbles are filled with `var(--surface)`, so they stay paper-colored in both themes.
- **Spot color:** one or two flat fills from `--spot-red`, `--spot-blue` and `--spot-yellow`: a red sun behind a head, a blue sweater, a yellow pencil. Never more than three colors in one drawing.
- **Texture:** dot halftone for shading on one or two areas per drawing (`fill="url(#dots)"`, the pattern is in the sprite): the shadow side of a face, a sweater, the lower edge of a book.
- **Subjects:** people as simple figures (round head, solid hair, dot eyes, a short mouth), and everyday objects that stand for the idea: a desk and notebook for writing, a stack of books for a team, an envelope and paper plane for a newsletter, a speech bubble and pencil for contact, scissors for editing, a lamp for ideas. One idea per drawing.
- **No:** gradients, shading other than the dot pattern, text inside drawings, or any recognizable logo, mascot or character.

## Where drawings go

| Role | Size | Symbol in the template |
|---|---|---|
| Split hero, about rows, story hero | 400 by 320 | `illo-writer`, `illo-books` |
| Contact, "teach" panel | 360 by 300 | `illo-bubble` |
| Section heads, what's new, library panels | 200 by 160 | `illo-spark` |
| Letter panel, peeking over a frame | 240 by 180 | `illo-letter` |
| Journal, story and post covers, 404 | 160 by 100, about two thirds of the cover height (lines about 4px at desktop) on a `--tone-*` cover | `c-path`, `c-pages`, `c-scissors`, `c-lamp`, `c-chat` |
| Avatars | 40 by 40 | `face-a` to `face-d` |

## Making new drawings

1. Choose one object or person per idea and sketch it as five to fifteen shapes.
2. Write it as an SVG `<symbol>` in the sprite at the bottom of the template, with a `viewBox` from the table above.
3. Put flat spot-color shapes first, then one `<g stroke="currentColor" stroke-width="3" stroke-linecap="round" stroke-linejoin="round">` holding the outlined shapes, each with its own fill (`var(--surface)`, `currentColor` or a spot color).
4. Use it with `<svg class="illo" viewBox="…" role="img" aria-label="…"><use href="#your-id"/></svg>`, or `aria-hidden="true"` when it is decorative.
5. Check it in both themes and at phone width.

An image-generation tool may be used for a hero drawing if the user wants more detail: ask for "a bold black ink line drawing on a plain white background, thick round outlines, solid black hair, one flat red and one flat blue fill, no shading, no text", then trace or simplify it into SVG so it still follows the theme. A raster image cannot change with the theme; if you must use one, provide a light and a dark version.

## Product views instead of screenshots

Show the product as a framed app window (`.frame` with `.app`), built from HTML: a breadcrumb bar, a sidebar of pages, a page icon, a bold title, property rows with colored tags, a callout, a checklist and gray placeholder lines. Use the product's real objects and words. Real screenshots may replace the app window when the user supplies them; keep the pastel frame around them.

## Photos

Use photos only when the user supplies them (team, venue, customer stories). Crop them to a consistent ratio, give them 6px corners, and keep the page white around them. Never hot-link stock photos. Every image has `alt`, `width` and `height`.

## Open Graph and favicon

- The favicon is the brand mark: a 32px rounded ink square with a simple white symbol.
- The Open Graph image is 1200 by 630: white background, the headline in Inter 700, the mark, and one ink drawing with a spot color. Export it as PNG for production; social networks do not render SVG.
