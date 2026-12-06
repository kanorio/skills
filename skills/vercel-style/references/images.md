# Product screens, the hero mark and images

This style has almost no pictures. The product's own interface, drawn in HTML and SVG, sits in case rows next to a customer result; the brand mark is the hero centerpiece; cards are typography. Everything stays sharp, follows the theme and can be edited like text.

## Building the product window

1. List the objects the product handles (runs, requests, deployments of the user's own product, keys, logs, tests, queries) and pick the one screen that proves the promise.
2. Map it onto the window: a `.window-bar` with the mark and a monospace path (`team / project / view`) plus one or two status chips; a sidebar with six or seven items and counts; a title row with one secondary action; four `.kpi` cells; a `.table` of four or five `.tr` rows with names, mono columns, a history `.strip` or a small bar, and a status chip.
3. Use real-sounding content in the brief's vocabulary: exact names, durations with units, percentages with one decimal, IDs like `#4821`. Avoid "Item 1" and lorem ipsum.
4. Status uses `.st` with a `.dot` (`.ok`, `.warn`, `.bad`, `.off`). History strips are a string of `p` (pass) and `f` (fail) in `data-strip`; the script draws them.
5. Give the window `role="img"` and an `aria-label` that says what it shows; mark the inner markup `aria-hidden="true"`.
6. Keep `.fade` on case-row windows: the bottom rows dissolve into the page, which tells the visitor it is a glimpse, not a dashboard to read. Windows inside tabs and tiles keep their full frame.

Bento tiles and tour panels carry small slices of the same interface: a list with strips, a bot comment, horizontal bars, a stack trace with one highlighted line, a path-to-team list, mono chips. Charts are inline SVG paths stroked with `currentColor` in the text color, with a 6 percent fill under the line.

The two pricing explainer cards carry a small line drawing each (`.ill`): bars, dashed outlines and mono chips in the theme grays, drawn from the product's own numbers (shard times, a monthly cap) and faded out at the bottom. No people, no objects.

## The hero mark

- The home hero shows the brand's own mark large (about 190px) in `.orb`: an inline SVG whose fill is a vertical gradient from `--mk-1` to `--mk-2`, with a soft drop shadow, centered on a white radial halo (`--halo`). In dark mode the mark turns white to gray on a dark halo.
- Use the user's mark. Never draw a triangle or any shape that reads as another company's logo.

## Cards instead of covers

Blog posts, changelog entries and customer stories have no cover images. Cards carry the date, the category, the title and the authors; customer stories use large dark cards in a reel, with a mono tag (`// name` over a `_snake_case` tagline) laid over a grayscale photo slot.

## Screenshots and photos

- Real screenshots, when the user insists: frame them in the same `.window` (bar, hairline, 8px radius, no shadow), export at 2x, supply light and dark versions, and give every image `alt`, `width` and `height`. No device mockups or perspective laptops.
- Photos appear only for real people the user supplies (a customer story, a team page): large, in an 8px frame, natural color or grayscale. Never hot-link stock photos. The customer reel keeps a slot for one (`[data-photo]`): replace the drawn placeholder with the supplied photo in an `img` with `filter: grayscale(1)` and `object-fit: cover`; without a photo, keep the drawing.
- If an image tool is available and the user wants a photo, ask for "a black and white documentary photograph of <the real work>, soft daylight, plain background, no text, no logos, no readable screens". Without such a tool, use initials avatars.

## Brand mark, favicon and Open Graph

- The mark is one simple geometric shape filled with the text color, so it flips with the theme; it lives in the sprite as `#mark`. Avoid triangles, arrows and other marks that read as an existing company's logo.
- The favicon is the same mark as an SVG file that switches color with `prefers-color-scheme`.
- The Open Graph image is 1200 by 630: the pale gray page, the mark and name at the top left, the headline in a regular-weight tight sans, and the install command in a mono pill. Export it as PNG for production; social networks do not render SVG.
