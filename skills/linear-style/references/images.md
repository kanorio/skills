# Product visuals and images

This style shows the product as interface and explains ideas with thin line drawings. Both are built in HTML and SVG, so they stay sharp, follow the theme and can be edited like text.

## Building the product window

1. List the product's main objects (tickets, deploys, invoices, documents, runs) and pick the one screen that shows its promise best.
2. Map it onto the window: a workspace sidebar (switcher, views with counts, a "Favorites" group with one selected row), an inset main panel (an ID and title bar, the selected object, an activity list and a comment block), and a floating panel for the product's key action (an agent run, a preview, a diff).
3. Use real-sounding content in the product's vocabulary: names, states, IDs and timestamps, small status dots, an `@mention` chip. Avoid "Item 1" and lorem ipsum.
4. Use the shared parts: `.dot` with `.ok`, `.warn`, `.bad`, `.ai` or `.signal`; `.tag` and `.chip`; `.mention`; `.kbd`; `.composer` with the `.send` button.
5. Give the window `role="img"` and an `aria-label` that says what it shows; mark the inner markup `aria-hidden="true"`.

Feature vignettes reuse the same parts at a smaller scale: a board of `.tcard` columns behind a floating `.thread`, a row of `.mini` agent panels, a timeline SVG with a `.chart-panel`. Fade the edges with `mask-image` so they read as crops of a larger screen. Charts are SVG paths drawn from data, filled with `--brand-strong` at low opacity under the line.

## Line art

Use line art for ideas the interface cannot show (structure, speed, limits) and for article and changelog plates.

- One weight: 1px strokes in `currentColor`, no fills except small markers.
- Subjects come from the product, never from a logo: draw the things the product handles in a 2:1 isometric grid (the sample has an inbox tray of letters, a routing table with tickets and a gate, keycaps), or flat diagrams of its flows (envelopes, a rule with branches, queue lanes, a search list). Dot fields (`.art-dots`) can hold one short monospace caption.
- Keep tops and faces plain: no striped circles, emblems or anything that reads as a mark. Overlapping parts are filled with the plate color (`--fig-fill`) so lines behind them stay hidden.
- On the page they sit in `--text-faint`; on plates (`.art`) in white at 50% on near-black, in both themes.
- Label the home figures `FIG 0.1`, `FIG 0.2`, `FIG 0.3` in the monospace label style.

## Customer tiles and quote cards

The only large color in the style. A tile is a 16:9 block at 4px radius in one tint (`.tint-sky`, `.tint-cobalt`, `.tint-ember`, `.tint-lilac`) with the customer's name set as type, an art plate, or a desaturated photo (`.thumb.photo`: put the user's photo in as an `img`, it is shown in grayscale, with the name in white on top; the template has a soft gray stand-in). Quote cards use the lilac gradient with a large outline of the mark, lime or paper. Never use real logos the user has not supplied.

## Photos

The template has no photos. If the user supplies them (team, office, customers), show them in black and white or strongly desaturated, at 4px radius, square for people and 16:9 for places. Never hot-link stock photos and never use device mockups.

## Brand mark, favicon and Open Graph

- The mark is a simple geometric shape filled with the text color and cut with the background color, so it follows the theme. In the footer it stands alone, without the name.
- The favicon is the mark on a near-black rounded square.
- The Open Graph image is 1200 by 630: near-black, the headline left-aligned in Inter at 540 in two lines, and a window shape on a lit floor. Export it as PNG for production; social networks do not render SVG.
