# Pre-delivery checklist

Walk this list after `node scripts/validate.mjs` prints `ok` and you have looked at the site in a browser.

## Look and feel

- [ ] The light theme is white with cool greys, slate text and blue actions; the dark theme is blue-grey black with light grey text and a brighter blue.
- [ ] The header is a grey bar with plain text links and no button; inner views have the sticky sub-navigation with breadcrumb, page name, underlined links and one blue button.
- [ ] The home band runs periwinkle to violet to lilac, with a centered headline, one white button and the wide product window.
- [ ] Every inner view opens on a solid band in its own hue (or the pale cyan band on form pages), and that hue returns in its figures and banner.
- [ ] Headings are medium weight with normal tracking; the inner H1 is no bigger than 36px; home section headlines are 40px with at most two blue words.
- [ ] Tabs, filters and the billing switch are underlined text, never pills; filters with many values are select menus.
- [ ] Buttons: blue primary, white with a slate outline for secondary, white or white outline on bands; 8px corners.
- [ ] Cards are flat grey or, in scannable lists, outlined white; plans and FAQs use hairlines, not cards.
- [ ] Every "Learn more" style link is blue with the CSS chevron; links inside sentences have no chevron (`.text-link` or prose links).
- [ ] Violet appears only on the assistant: the ask band, prompt buttons and the assistant's icons.
- [ ] Copy is outcome first and specific, free of hype words, exclamation marks, em dashes and lorem ipsum.

## Images and panels

- [ ] Scene tones alternate; `.t4` is kept for heavy places.
- [ ] Every frame shows a real photo or a scene, with at most one small panel that uses the brief's own nouns and numbers.
- [ ] At most one star, one blocks strip and one nodes drawing per view; none covers text.
- [ ] Every raster image has `alt`, `width` and `height`; photos are real or clearly marked placeholders listed in the reply.
- [ ] No screenshots or logos of real products or companies unless the user supplied them.

## Motion

- [ ] The home text rises, the window lifts in once, the floating button arrives last.
- [ ] The story carousel advances with a filling rule, pauses with its button, and stays still with reduced motion.
- [ ] Content is visible with JavaScript turned off, including a summary card in each data-drawn list and the first module.

## Completeness and interaction

- [ ] Every view in the nav exists and every link reaches a view, a section ID or a real page; there is no `href="#"`.
- [ ] The mega menu opens from its button, closes with Escape, an outside click or a link; the narrow-screen dialog opens and closes the same way.
- [ ] Sub-navigation links scroll to their sections and mark the chosen one.
- [ ] Module tabs switch by click and arrow keys, and `?tab=` links open the right one; the billing tabs swap every price and the "billed" line.
- [ ] The story finder's search, selects and page buttons update the list, the live count and the empty state; `?ind=` preselects an industry; resource tabs and search do the same for resources.
- [ ] Each form shows inline errors in a reserved line (the submit button does not move), focuses the first invalid field, and replaces itself with a success panel; Enter submits.
- [ ] The ask band and the prompt buttons carry the question into the demo form; event Register buttons and `?ev=` pick the event; `?topic=` preselects the demo topic.
- [ ] The feedback buttons thank the visitor; the theme toggle works and is remembered.
- [ ] `MODULES`, `STORIES`, `POSTS` and `TEAM` use the same keys as the selects, tabs and demo topic options.

## Responsive

- [ ] At 1440, 1024, 768 and 390 px the header never wraps.
- [ ] Nothing scrolls sideways at 390 px; tables, tab rows and sub-navigation links scroll inside their own track.
- [ ] Bands stack under 860px with the photo below the text; the product window drops its side panel, then its rail.
- [ ] The floating button does not hide a form's submit button.

## Accessibility

- [ ] One `<h1>` per view; headings in order; cards have readable link text.
- [ ] The product window, the assistant panel and feature box interfaces have `role="img"` with a label that says what they show; decorative scenes and marks are `aria-hidden`.
- [ ] Focus is visible on every control; the skip link works.
- [ ] Tabs use `role="tablist"`, `role="tab"` and `role="tabpanel"` with `aria-selected`; filter and billing tabs use `aria-pressed`; counts are `aria-live`; the carousel has a labeled pause button.
- [ ] White text on every band and muted text on grey layers meet WCAG AA in both themes.

## Performance

- [ ] One font file only, preloaded.
- [ ] The finished single file is under 1 MB without photos.

## Real brief

- [ ] Every customer, figure, price, quote, date and person comes from the user or is a marked placeholder listed in the reply.
- [ ] No invented testimonials, awards, certifications, partner logos or compliance badges.
- [ ] All sample strings from the Replace checklist in SKILL.md are gone.
