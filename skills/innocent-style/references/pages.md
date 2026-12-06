# Pages and sections

Every view shares the header with the hanging tab, the back-to-the-top object and the torn green footer. Views are `[data-view]` blocks switched by a small hash router (`#/range?c=juices`, `#/post?p=bottles`); each works when opened directly by its deep link, and each has exactly one `<h1>`.

## Recipes by kind of site

- **Drinks or snack brand:** home, drinks (the range hub), range (product rows with tabs), about (story carousel), promise, journal and post, a campaign page, recipes, contact, FAQ, jobs, legal, 404. This is the template as it stands.
- **Food maker or bakery:** home, range as the menu of products (about, ingredients and allergens tabs), about, recipes as "at home" ideas, contact with a wholesale topic, FAQ, legal, 404.
- **Farm shop or market stall:** home with the season on the wide tile, range grouped by season (`data-cat`), about as the farm year, the campaign page as open days with a sign-up, contact with opening hours, FAQ, legal, 404.
- **Cafe or juice bar:** home, range as the menu, about, a locations section in contact (one split row per site), jobs, FAQ, legal, 404.
- **Charity or community campaign:** home, promise as the mission, the campaign page as the main event with sign-up and FAQ, journal for updates, about, contact, legal, 404. Drop the range and recipes views.

## Shared chrome

- **Header** (`.site-header`): a sticky header with no height of its own. The hanging tab (`.tab`) sits in the middle: a green `.tab-badge` with the brand mark, rounded at the bottom, and the word "menu" just under it, turned a few degrees. The theme toggle sits at the top right. Once the page scrolls past 80px (`.scrolled`) the badge gets shorter and the word fades, so the tab stays out of the way.
- **Menu** (`.menu`): a green panel that drops from the top, about 800px tall on desktop, with the brand mark, the menu words in Baloo 2 at 36px with roughly 76px between lines, the social links, and a close button that hangs from the panel's lower edge as a green tab. Groups (`.sub`) stay hidden on desktop. On phones the panel fills the screen, the close button sits inside it, and every group has a `.more` plus button with `aria-expanded`. Escape, the close button, the scrim and any link close it and return focus to the tab.
- **Back to the top** (`.backtop`): a cut-out object above the footer, the words "back to the top" under it.
- **Footer** (`.site-footer.rough`): green, torn top edge, the brand mark, link groups, a small sign-up line and the social links as text; below it `.footnote`, one dry sentence in small print.

## Section anatomy

- **Hero** (`.hero`): a full-width scene photograph (`images/hero.webp`, 1600 × 720) with the brand mark and wordmark floating over the calm left third and bobbing gently; the subjects of the photo sit on the right. No headline over the photo; the greeting comes right after.
- **Greeting** (`.hello`): one short display line with wobbly letters ("good fruit, windy hill." in the sample; letters wobble but words never break), a two-sentence welcome in Quicksand 18px and a filled button.
- **Mosaic** (`.mosaic`): one `.tile.wide` and an even number of square tiles. Each tile: `.paper` (the tilted pastel square, `--tc` color, `--tilt` angle, an optional `.bg` scene photo inside), an `<h3>` at the top, and one to three `.cut` images positioned with `--x`, `--b`, `--w`, `--r`. The whole tile is an `<a>`.
- **Follow band** (`.band.b-sage.rough.follow`): a short line, text links for the social channels and two ink doodles.
- **Say** (`.say`): the can-phone cut-out beside "got something on your mind?" and a button to contact.
- **Shout head** (`.shout-head`): a centred display title in green for hubs (drinks, range, journal), optionally with a line of copy.
- **Page head** (`.page-head`): the mist strip with a spark title for utility views (recipes, contact, FAQ, legal).
- **Sky head** (`.sky-head`) and **photo head** (`.photo-head`): a scene photo with the h1 on a cream paper label (about, promise, campaign).
- **Split rows** (`.split`, `.flip` to swap sides): a picture tile or cut-out on one side and a heading, two short paragraphs and a button on the other. Alternate sides down the page.
- **Product rows** (`#products .product`): `data-cat` (the filter group), `data-size`, `data-nutri` (comma-separated values in the order listed in SKILL.md), a butter tile with the bottle cut-out and up to two `.badge` circles, then the name as h2, the size, three `.tabs` (about, ingredients, nutrition) and their panels. Filter chips above use `?c=`.
- **Story carousel** (`.story`): the `.polaroid` frame, the year, the line of story, previous and next buttons and the `n / total` counter. Data in `STORY`.
- **Promise list:** a big number tile ("3p" in the sample) followed by four split rows, one per promise.
- **Journal** (`#post-list .card`) and **post** (`.post-head`, `.post-body`, `[data-more-posts]`): the post view is filled from `POSTS` by slug and shows three more cards.
- **Campaign page:** photo head, what happens on the day and how it is judged, two split rows (the kit, getting there), the sign-up band (`#kite-signup` in the sample) with the form, and an FAQ band.
- **Recipes** (`#recipe-grid .rtile`): chips with `data-filter` and `?type=`, square pastel tiles with a cut-out and a name; a tile opens `.sheet`, the recipe card dialog filled from `RECIPES`.
- **Contact:** spark title, a wide photo, a short note on how messages are handled, then the sun band with the form first and, under it, two side-by-side ways to reach a person (`.ways`: the big phone number with opening hours, and visiting with the address); then split rows with red blobs for stockists and for journalists.
- **FAQ bands** (`.faq-band` with `.qa` details): two to five bands in different colors, each with a lowercase h2 and two to six questions, colored doodles at the side.
- **Jobs:** a split head (display title, one line, a filled button to the roles, and a tilted photo tile), a split row with the barn-day note (`.note`), the role list (`.role`) with team chips, and the perks grid (`.perks`).
- **Legal:** spark title, narrow text with h2 sections.
- **404:** a cut-out object, a display line ("blown away" in the sample), one sentence and two buttons.

## Navigation rules

- Every menu and footer link reaches a view, a view with a query (`#/range?c=fizz`) or a section ID.
- Deleting a view means deleting its `titles` entry, its menu and footer links and any tile that points to it.
- The router scrolls to the top on a view change and to a section when the hash names one; it sets the document title from `titles`.
