# Quality checklist

## Visual

- The home hero fills the first screen: capitals in two lines over the layered orange shape, the lead line in wide tracking, one pale pill, the vertical edge line and "Scroll".
- Night pages use #111 with #1c1c1c and #262626 steps; paper pages are white with the grey header bar and the night footer.
- Every button is a pill. Pale grey with cyan on night, cyan solid for previews and sign-up, black outline on paper, orange only on plans.
- Paper subheads carry the cyan highlighter; story tags are orange and underlined; the lead story has a cyan title on a black box.
- Plan cards have the coloured tag block in the top-left corner and the price bottom-right.
- Ranked numbers are yellow and sit on a night surface.

## Images

- Every slot uses a `--img-*` variable; every referenced file exists.
- Photographs share the night-light language; no faces, no text, no logos.
- Magazine photos are square-cornered; company photos have 8 px corners.

## Motion

- The shape drifts slowly; the hero copy rises once; nothing appears on scroll.
- Reduced motion stops all of it.

## Completeness and interaction

- Theme switch, dropdowns, search panel, phone menu, rails, sound switch, show chips, magazine chips and search, copy link, track and chart previews, tabs with arrow keys, chart filters, milestone year select, more news, plan anchors, offer bar close, both forms with errors and success.
- Every link reaches a view, a section or a real page; deep links (`#/story`, `#/plans`, `#/about?at=newsroom`) open correctly in a new tab.
- Without JavaScript every view is visible in order.

## Responsive

- 1440: the header fits in one line; 1024 and 768: navigation sits in the menu, below 1024 the edge line is hidden and the shape slides right so the lead line stays off the orange core; 390: one column, no sideways scroll, the shape rises above the lead line and only the headline crosses it; the plans shapes crop to the top-left and bottom-right corners below 1100.
- Plan anchors become a wrapped row below 1024 px; the chart shows rank, cover, title and play only on phones.

## Accessibility

- One h1 per view; the edge line and decorative shapes are `aria-hidden`.
- Focus rings are visible on night and paper; targets are at least 44 px.
- Cyan on white is used for large text, icons and the highlighter; small links on paper use `--link`.
- Form errors sit in reserved lines tied with `aria-describedby`.

## Performance

- One variable font file; twelve WebP photographs under 35 KB each; no remote requests.
- No `loading="lazy"` and no `background-attachment: fixed`.

## Real needs

- Prices, listener numbers, payouts, partner results and dates are sample content: replace them with the client's facts or mark them as placeholders and list them in your reply.
- Never invent artist endorsements, chart positions or press quotes for a real business.
