# Pre-delivery checklist

Walk this list after `node scripts/validate.mjs` prints `ok` and you have looked at the site in a browser.

## Look and feel

- [ ] Dark is the default: black header, black story bands, white and grey bands only where products are chosen and compared.
- [ ] Every heading is condensed, bold and uppercase; display words are expanded; reading text is never in capitals.
- [ ] Red appears only on buttons, the promo strip, one red band per page, the active pager dash, the slider fill and small labels.
- [ ] Category labels start with `// `, kickers with a backslash, and instrument lines sit under section heads and in the footer.
- [ ] Panels use cut corners or corner brackets; every corner is square except the help button and avatar dots.
- [ ] The highlights band is the purple gradient with a saturated glow, fine grain and its two vertical side labels.
- [ ] Product names carry a model number, and every product card shows a price and a button lined up with its neighbours.

## Pictures

- [ ] One picture language: moody dark shots for heroes and panels, transparent cut-outs straight on white for the rail, cards and comparison.
- [ ] Products are sharp with visible detail and a rim light; only the background is out of focus; every screen shows a different picture.
- [ ] Every large slot checked at 1:1: nothing blurred or scaled up, no stripes, no banding; the single file stays near 0.6 MB and each picture is embedded once.
- [ ] Every picture the page refers to exists; no image work was left to a background job.
- [ ] Hero pictures keep the left side dark enough for white copy.
- [ ] Product cards share one floor, one camera height and one scale.
- [ ] No real products, logos, teams, players, faces or readable screens in sample pictures; crowds are lights, not figures.

## Motion

- [ ] The hero carousel advances every 6 seconds, the pause button stops it, and the dashes jump to a slide.
- [ ] With reduced motion nothing animates and the carousel starts paused.

## Completeness and interactions

- [ ] Search opens, lists products and articles as you type, and closes with Escape; the drawer opens on narrow screens and closes with Escape and on navigation.
- [ ] The gear rail arrows scroll by one tile; the rail still scrolls by touch without JavaScript.
- [ ] The budget slider, the four filters and sort change the product grid, the count and the empty message.
- [ ] Product tabs scroll to their sections; the use tabs swap the paragraph and the active picture; Select and Buy now lead to the comparison.
- [ ] The comparison model select rebuilds the columns, the switch highlights rows that differ, and each column's button raises the bag count once.
- [ ] The news category select filters the list and writes `?cat=` into the address; "View more" adds cards.
- [ ] Support category buttons, tabs and the question filter work; download selects rebuild the file list and each button shows its status.
- [ ] The creator, entry, repair, sign-up and newsletter forms show errors on blur and on submit, and a success state that repeats what was sent.
- [ ] Every product, comparison and article opens correctly from its deep link; unknown routes and slugs show the 404 view.

## Responsiveness

- [ ] The header stays on one line at 1440 and folds into the menu below 1240.
- [ ] At 390 the product bar keeps its side padding, cards stack, the rail scrolls sideways, and nothing scrolls the page sideways.
- [ ] Buttons and fields are at least 44px tall on phones.

## Accessibility

- [ ] One `h1` per view; icon buttons, toggles and the help bubble have labels; tabs use `aria-selected`, switches `aria-checked`.
- [ ] Focus is visible on every control, including image links.
- [ ] Small red text uses `--red-ink`, so it passes contrast on black and on white; campaign text darkens in the light theme.

## Performance and sandbox

- [ ] One font file, no remote requests, no `loading="lazy"`.
- [ ] Forms work inside `<iframe sandbox="allow-scripts">`; storage falls back to memory.
- [ ] A script error before the first view shows every view instead of a blank page.

## Real brief

- [ ] Every sample string in the replace checklist is gone.
- [ ] Every drafted fact (specifications, prices, test numbers, dates, ranks, prizes) is listed in the reply.
- [ ] Orders, accounts, downloads and form delivery that need a backend are named in the reply.
