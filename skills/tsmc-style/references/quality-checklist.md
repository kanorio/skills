# Pre-delivery checklist

Walk this list after `node scripts/validate.mjs` prints `ok` and you have looked at the site in a browser.

## Look and feel

- [ ] The light theme is white with near-black headings, grey body copy and one red; the greys are neutral and stepped (`#f2f2f2` title bands and footer, `#e5e5e5` related band and news tiles, `#fafafa` tile bars, mid grey crumbs and portals); the dark theme is charcoal with the same red, and the renders look the same in both.
- [ ] The home page opens on the render carousel: a dark render filling the width, a white two-line headline on the left, one outlined white pill, and the red pill marker among white dots.
- [ ] The slate news band sits directly under the hero with three ruled columns and dates in parentheses.
- [ ] Section landing pages open with a render banner with the crumbs laid over it; lists, details, articles, contact and legal open with a grey crumb strip over a plain title band with a black regular H1. Every inner page closes with the related band, the portal band and the footer.
- [ ] On phones the hero render sits above a dark panel with the headline, line and pill centred.
- [ ] Buttons, chips, radio choices and small pills are pills; banners, tiles and zigzag pictures are square; products, nodes and sites are round; list cards have a 1px grey outline; fields have 2px corners.
- [ ] Secondary buttons on white are red outline pills; minor links (View map) are small grey pills.
- [ ] Links out of cards, rows and zigzags are red uppercase "Learn more" (or a specific verb) with the CSS chevron.
- [ ] There is one red and no second accent; colour beyond grey and slate lives only inside the renders.
- [ ] Copy is factual and plain, product names first, with no hype words, exclamation marks, em dashes or lorem ipsum.

## Renders and images

- [ ] Products and processes use dark renders, lit from inside or their edges, subject right of centre, no text in the picture; company pages (careers, about, investors, sustainability, related tiles) use bright natural-light photographs when the user has them, and the placeholders still to replace are listed in the reply.
- [ ] The scrim and the headline shadow are still there over every hero slide and banner.
- [ ] Every image has `alt` (empty for decoration), `width` and `height`; no `loading="lazy"` on the hero or banners.
- [ ] The mark, favicon and Open Graph image were redrawn for the brand.

## Motion

- [ ] The slideshow advances every 7 seconds, stops on hover and focus, has a working pause button, and never starts with reduced motion.
- [ ] The hero headline rises in once per slide; nothing else moves until hovered.
- [ ] With JavaScript off, every view shows in order and both carousels can be scrolled sideways.

## Completeness and interaction

- [ ] Every nav, drawer, footer and search entry reaches a view, a section ID or a real page; there is no `href="#"`.
- [ ] Carousel markers, the pause button and the edge arrow work; swiping updates the markers.
- [ ] Platform, fab and report chips update the list, the live count and the empty state; reset buttons restore everything; `?app=` and `?region=` links preselect.
- [ ] A node card opens the grey panel under its row with the notch pointing at it (and closes on a second click); the panel's link opens the platform page with the right name, render, features, specifications and "Other platforms".
- [ ] Service tabs switch by click and arrow keys, and `?tab=` opens one.
- [ ] Newsroom type chips, year, search and "Show more" work together on the grey tiles; articles fill from the data and keep the red title.
- [ ] The generations curve draws from its list (and the list still reads without JavaScript); the investor rings jump to their sections.
- [ ] Career selects filter the roles; a role link preselects it in the application form.
- [ ] Every form shows errors in a reserved line (the button does not move), focuses the first problem, submits with Enter and with the button, and shows a success panel with a way back.
- [ ] Search opens from the header pill, finds pages, platforms, news and roles, and Enter opens the first result.
- [ ] The theme toggle works and is remembered; the drawer and search close with Escape, the backdrop and a chosen link.

## Responsive

- [ ] At 1440, 1280, 1024, 768 and 390px the header never wraps; links move into the drawer below 1240px.
- [ ] Nothing scrolls sideways at 390px (check `document.documentElement.scrollWidth <= innerWidth`); tables scroll inside their wrapper.
- [ ] Ruled columns (news band, stats, portals) turn into stacked rows with horizontal rules on phones; zigzags stack picture first.
- [ ] The careers search bar stacks its selects on phones and still overlaps the banner edge.

## Accessibility

- [ ] One `<h1>` per view (the first hero slide on home); headings in order.
- [ ] The carousels use `aria-roledescription`, off-screen slides are `inert`, and the markers have labels.
- [ ] Filters use `aria-pressed`, counts are `aria-live`, tabs use the tab roles with `aria-selected`.
- [ ] Focus rings are visible on every control, white on renders and bands; text over renders passes contrast thanks to the scrim.

## Real brief

- [ ] Every product, figure, date, person, office and financial number comes from the user or is a clearly marked placeholder listed in the reply.
- [ ] No invented customers, awards, certifications, qualification claims, partner logos or financial results.
- [ ] All sample strings from the Replace checklist in SKILL.md are gone.
