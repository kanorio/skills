# Pre-delivery checklist

Walk this list after `node scripts/validate.mjs` prints `ok` and you have looked at the site in a browser.

## Look and feel

- [ ] Pages are cream in light and deep green-brown in dark; body text is warm brown (cream in dark), never black.
- [ ] Every headline, button, chip, tab and menu word is lowercase Baloo 2; paragraphs are Quicksand.
- [ ] The green tab hangs from the top edge on every view with the brand mark and "menu", shrinks on scroll and opens the tall green panel with 36px words and a close tab hanging from its lower edge.
- [ ] Every color band except the first has a torn top edge; the footer is a torn green strip with a dry line of small print under it.
- [ ] Paper tiles are pastel, softly shadowed and tilted between -1.6 and 1.6 degrees, with neighbours tilting opposite ways.
- [ ] Cut-outs overlap the paper's edge and never cover a headline.
- [ ] Buttons and chips are capsules with a pen outline in the section's colour; the first button on a view is filled green; the selected tab has the open pen loop with a tail; FAQ rows have the plus in a circle.
- [ ] Spark titles (three red strokes each side) are used only on utility views.
- [ ] At most one wobbly display line per view, and no more than two doodles per band.

## Content

- [ ] The sample identity in the SKILL.md replace checklist is gone, along with every other sample product, recipe, post, role, number and the legal text.
- [ ] Nutrition tables show the user's own values per 100 ml or 100 g, with the right units; badges appear only where the data supports them.
- [ ] Every drafted fact (prices, dates, figures, addresses, hours, quotes) is listed in the final reply.
- [ ] No invented certifications, health claims, awards, press quotes, charity partners or impact numbers.
- [ ] Copy is short, warm and lowercase in headlines, with no buzzwords and no exclamation marks in headlines.

## Pictures

- [ ] One photographic language: daylight scenes and cut-out photographs with soft contact shadows; no flat vector fruit, emoji or 3D plastic.
- [ ] Cut-outs in one set share light direction, shadow and scale; bottles in a range face front at the same size.
- [ ] No real brands, packaging, logos or people's faces unless the user supplied them.
- [ ] Every `<img>` has `width`, `height` and a fitting `alt`; each image file is written once and copies use `data-img` only.
- [ ] In dark, photos are slightly dimmed (`--img-dim`) and none glows against the ground.

## Interaction

- [ ] The menu opens from the tab, traps nothing, closes with Escape, the close button, the scrim and any link, and returns focus to the tab; on phones each group opens with its plus.
- [ ] Product tabs switch with the mouse and the arrow keys; `?c=` filters the range and the chips follow it.
- [ ] The story carousel moves both ways, wraps around and announces the new line.
- [ ] Recipe chips and `?type=` filter the grid; a recipe tile opens the card, Escape and the close button shut it and focus returns to the tile.
- [ ] `?topic=` presets the contact form's topic.
- [ ] Every form shows inline errors without moving the submit button, focuses the first invalid field, and shows its success panel; it also works inside `<iframe sandbox="allow-scripts">`.
- [ ] The theme toggle switches both themes and remembers the choice; the system setting is followed on first visit.
- [ ] Back to the top scrolls up; every link reaches a view, a section or a real page.

## Accessibility and robustness

- [ ] One `<h1>` per view, headings in order, landmarks present, a skip link to the main content.
- [ ] Text on every band meets contrast in both themes (cream text on teal, forest, berry and leaf; brown on sage, grass, sky and sun).
- [ ] Touch targets are at least 44px; focus rings are visible on cream, on bands and in the green menu.
- [ ] Without JavaScript all views stack, product about text and FAQ answers are readable, and nothing is hidden by `.reveal`.
- [ ] A script error never blanks the page; with reduced motion nothing moves and every reveal is visible.
- [ ] Nothing scrolls sideways at 1440, 1024, 768 and 390 px.
