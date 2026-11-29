# Style guide: WhatsApp style

The look in one sentence: full-width cream and mint bands, very large headlines in a regular-weight grotesque with one word sometimes lit in green, a rounded photograph with chat bubbles floating over it, rows that pair a headline with a phone showing the conversation, bright green pill buttons with a thin ink border, white plain pages, one fully dark trust page, and every page curving into a dark footer.

## Tokens

Every color is a custom property on `:root` in `assets/template.html`, written as `light-dark(<light>, <dark>)`. The theme is the `color-scheme`: `:root` follows the system, `[data-theme="light"]` and `[data-theme="dark"]` pin it, and `.on-ink` forces dark inside the ink band, the menu's bottom strip and the footer. The same values are in `tokens.json`.

| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--bg` | warm cream | blue-black | marketing pages and cream bands |
| `--paper` | white | a step above the page | plain pages (notes, article, help, about, legal), the dropdown, the open menu |
| `--page` | set by the page tone | | the header and `main` background for the current view |
| `--surface` / `--surface-2` | white / darker cream | two steps up from the page | cards, incoming bubbles, form cards, help rows / segmented control, team quotes |
| `--mist` | cool light grey | slate | the big help search, topic cards, value cards, the article date block |
| `--text` / `--text-muted` | blue-black ink / grey ink | warm white / blue-grey | headlines and body / meta lines, timestamps, card text |
| `--border` | sand | dark teal-grey | inputs, chips, rules in lists, outline help rows |
| `--line` | ink | warm white | outline pills and round arrow buttons: 1px, full strength |
| `--green` / `--on-green` | bright green / ink | the same | solid pills, chips such as "Booked", the send button, the media half of trade cards, the current page number |
| `--lime` | light lime | the same | second fill in flat illustrations |
| `--green-ink` | deep green | light green | the wordmark, green words in headlines (`.hl`), article titles, icons in lists |
| `--out` | pale green | deep teal-green | outgoing bubbles, selected chips, date tiles, the picked plan |
| `--mint` | very pale mint | dark green | mint bands, the quote page, the newsletter card |
| `--wall` | darker cream with a dot grid | near-black with a dot grid | inside phones, screen fragments and the story thread |
| `--ink` | ink | deeper ink | the band, the footer |
| `--tick` | blue | light blue | read ticks in bubbles |
| `--c1` to `--c4` | purple, coral, teal, amber | lighter versions | sender names in group bubbles (`--who`) |
| `--error` / `--focus` | red / deep green | lighter versions | form errors / focus rings |

**Page tones.** The router sets `data-tone` on `<html>` for each view (the `tones` map): cream by default (home, how it works, prices, workshops, team, 404), `white` for plain pages (notes, article, help, about, legal), `mint` for the conversion page (quote), and `ink` for the trust page (promise), which turns the header and the whole page dark in both themes. The header always takes the colour of the page's first band.

Bright green fills buttons, small chips, the send button, the current page number and the top half of trade cards; a green word inside a headline is `.hl` (deep green on light pages, light green on dark). Whole sections are cream, mint, white or ink, never bright green. Ink text sits on bright green, never white.

## Typography

- **Albert Sans** (variable, 100 to 900) for everything. A geometric grotesque with round bowls; there is no second family.
- Every headline is **weight 400**: display (`.display`) 80px for the home hero, feature-page heroes and the notes title; H1 (`.h1`) 60px for plain pages; H2 (`.h2`) 60px for rows and section titles; section intros and the voices statement (`.h2s`) 48px, centred; card titles and plain-page H2 (`.h4`) 32px; H3 (`.h3`) 24px for feature-list items, three-column titles and trade cards. Line-height 1.0 to 1.1; letter-spacing -0.01em at 60 to 80px, normal below. Size carries the hierarchy, not weight.
- Body 18px at 400, line-height 1.4; leads are the same size in the full text color. Card and list text stays in the full text color too (15 to 16px); muted grey is only for dates, counts, timestamps and meta lines.
- Buttons 16px: 500 in the header, 400 elsewhere. Bubbles 14 to 17px; sender names 14px at 600 in a sender color; timestamps 12px muted.
- Labels (`.label`) are small muted sentence case and only sit inside cards or forms (a plan's "Most booked", a form's "Get a quote"). Never put an eyebrow above a page title. No uppercase in headings or labels.
- Article titles are the exception: 36px at 500 in deep green, the way a blog post title reads as a link to itself.

## Spacing, layout and radius

- Content sits in a 1080px column (`.wrap`) with 16 to 40px gutters; the header runs to 1320px. Bands breathe: 72 to 120px above and below (`--sec`).
- Bands run full width (`.mint-band`, `.band`) and alternate with the page colour. Section intros are centred (`.sec-intro`); copy inside rows and lists stays left.
- `main` has 40px bottom corners (`--r-end`) and the footer slides 40px under it, so every page ends in a curve over the dark footer.
- The home hero is a photograph inset 16 to 32px from the edges with 24px corners, 500 to 656px tall, copy centred vertically on the left, bubbles floating on the right. Feature pages open with a split hero (`.split-hero`): an 80px headline, a lead and a green pill or a text link on the left, a phone or a photograph with bubbles on the right.
- Rows (`.row`) are two equal columns that alternate with `.row.flip`; on phones copy comes first.
- Card tracks (`.bleed` with `.track`) put an intro and round arrows on the left and let the cards run off the right edge.
- Radius: pills, chips and round buttons fully round; cards, photos, phones, help rows and the hero 24px (`--r-card`, `--r-media`); topic cards 16px; bubbles 12px with one square corner at the tail; the page end 40px; avatars circles.
- Spacing steps: 4, 8, 12, 16, 24, 32, 48, 72, 120px.

## Surfaces and depth

- Mostly flat. Cards are white (or `--mist` on white pages) with no border and no shadow. On the dark page, help rows are 1px outlines.
- Phones and screen fragments are rounded screens with a soft two-step shadow (`--shadow-pop`) and no bezel. On the ink band the phone stands on a slightly lighter dark card (`.stage`).
- Anything floating over a photo (bubbles, chip cards) gets `--shadow-pop`; bubbles in a thread get only a 1px drop.
- The header is the page colour with no shadow; a thin ink hairline appears once the page scrolls. The dropdown is a white 24px panel with the pop shadow.

## Signature elements

Keep at least five of these on the home page; feature pages keep the feature list, the help rows and the rounded end.

1. **Chat bubbles** (`.bubble`, `.bubble.out`, `.tail`): incoming white on the left, outgoing pale green on the right, the first of a run with a tail, sender names in sender colours, the time and ticks bottom-right, reactions hanging off the edge, date chips (`.day`) between days.
2. **The photo hero with floating bubbles**: a rounded photograph, the display headline in white on the left, one green pill, a chip card and two bubbles on the right, a one-line footnote under it.
3. **Voices around one statement** (`.voices`): a 48px centred sentence surrounded by round avatars, some with a short bubble ("Thank you", "Merci beaucoup"), drifting slowly.
4. **Phone rows**: a 60px headline, a lead and a "Learn more" link with a green underline and a chevron; a phone showing the real exchange, or a photo with a chip card overlapping its corner.
5. **Green words**: one or two words of a headline in green (`.hl`), and the ink band's second line in green (`<em>`).
6. **The ruled feature list** (`.feat`): a mint band with a centred intro, a screen fragment on one side, and on the other a list of 24px items between thin rules; the open item shows a dot, a short text and a link, and its fragment appears beside it.
7. **Card tracks with round arrows**: white note cards with a 32px title and an outline pill, trade cards whose top half is bright green with a picture standing in it (`.gcard`), and photo cards with a 32px title and a "Learn more" link (`.dcard`).
8. **Help rows** (`.asks`): "Need more help?" with a "See all" link on the right and rows of questions, each with a small green round arrow (outline on dark pages).
9. **The dark trust page**: header and page in ink, green words in the headlines, a centred statement over three icon columns, two-by-two control cards with screen fragments.
10. **The rounded end**: every page's last band curves into the dark footer, whose white wordmark sits above a green pill.
11. **Flat illustration**: one large drawing in bright green and lime with a thick ink outline on a mint first step (the 404), and small ones on help topics.

## Components

- **Header** (`.site-header`): sticky, 80px (68px on phones), the page colour: the wordmark, a "Services" dropdown button (`#drop-btn`, a white rounded panel of links), up to four links with a green underline for the current page, the theme toggle, an outline "Help" pill and a green "Get a quote" pill. Below 1200px the links and the outline pill move into the menu, the menu button moves left of the wordmark, and the menu opens in the flow as large ruled links with a dark strip holding a wide green pill. Below 560px the green pill keeps a short label ("Quote") and the theme toggle moves into the menu as a "Dark theme" row; on wider screens `#theme-toggle` stays in the header.
- **Bubble**: add `.out` for outgoing, `.tail` for the first in a run, `.who` with `--who: var(--c1..c4)` for a named sender, `.meta` for the time and `.ticks` (add `.sent` for grey, not yet read). `.pic` puts a photo inside; `.file` puts a document line inside.
- **Chip card** (`.chip-card`): an icon in a circle, a bold title over an avatar stack, and a green chip such as "Booked" or "Join". Decorative.
- **Phone** (`.phone` > `.screen` > `.screen-top`, `.thread`, `.compose`) and **screen fragment** (`.snip`): the dotted wall with bubbles, a `.visit` card or a file line.
- **Feature list** (`.feat`, `.feat-item`, `.feat-btn[data-feat]`, `.feat-body`, `.snip[data-panel]`): buttons with `aria-expanded`; one item open at a time.
- **Trade card** (`.gcard`): a bright green top with a picture, a white bottom with the title on the left and a line of text and a "Learn more" link on the right.
- **Help row** (`.ask` in `.asks`, `.asks.outline` on dark): a white 24px row, the question, a round green arrow.
- **Plans** (`.plans`, `.plan`, `.plan.pick`) with text tabs (`.seg`, the current one underlined in green like the header's current page) swapping `data-day` and `data-eve` prices; **price list** (`.prices`) under chips and a pill search.
- **Event** (`.event`): a pale green date tile, a tag, the title, time and place, a places-left bar and a "Save a place" pill that fills the form.
- **Person** (`.person`): an 88px avatar, the name, two fact lines, their own words in a bubble.
- **Notes list** (`.posts`, `.post`): a centred 80px title, chips and an underlined search; rows with a 16:9 picture on the left and the date, three round outline share buttons (email, text message, copy link; built by the script), a 33px title, a line of text and "Learn more" on the right; the first note on page one is shown large (`.is-lead`); numbered round page buttons with the current one green.
- **Article**: "Back to notes" with a green underline, the deep green title, a wide picture, 18px prose with one tip bubble, a grey date block and the same three share buttons.
- **Help** (`.search.big`, `.topics`, `.qa`): a large grey rounded search, topic cards with flat illustrations, groups of ruled questions with a chevron that opens a plain answer.
- **Forms** (`.form-card`): a white 24px card, labels above 52px inputs with 14px corners, radio pills, a checkbox line, a wide green pill, errors floating under each field in reserved space, and a success state that shows the message as a sent bubble.
- **Footer** (`.site-footer`): ink; the white wordmark above a green pill; four columns of 18px links under 12px labels; a base line with the copyright, round outline icon buttons with plain icons, and "Back to top".

## Do and don't

- Do keep every headline at weight 400 at the template's sizes, and let size do the work.
- Do show the service as a conversation on home and feature pages: a quote, a booking, a thank-you. Don't fill bubbles with slogans. Plain pages (notes, help, about, legal) do not need bubbles.
- Do use bright green for buttons, chips, the media half of trade cards and single words. Don't paint whole sections bright green; sections are cream, mint, white or ink.
- Do centre section intros and the voices statement; keep row copy, lists and forms left-aligned.
- Do give each page its tone and let the header match it. Don't leave a plain page on cream or a dark page with a light header.
- Do use drawn or real avatars of the user's own people. Don't use stock faces, celebrities or logos of messaging apps or social networks.
- Don't use emoji in bubbles or reactions; use the SVG icons in the template.

## Voice

Warm, short and personal, as if a neighbour were texting back. Headlines are plain statements of what the visitor gets ("Send a photo, get a fixed price", "Never miss a visit"), sometimes with the one word that matters lit in green. Leads are one or two sentences in the second person. Bubbles are real lines someone would send, with times on them. No exclamation marks in headlines, no superlatives, no jargon.
