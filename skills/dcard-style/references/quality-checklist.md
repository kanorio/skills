# Quality checklist

Walk this list before handing over. `node scripts/validate.mjs <file>` must print `ok` first.

## Visual

- Blue 48px bar, navy canvas, dark rail of round board avatars, one white column with 8px grey bands between posts, and the right rail on wide screens.
- Text inside the column is small and ranked by grey tiers (title, preview, byline); no coloured headings.
- Azure appears only on Follow, Write a post, the app button, the active tab rule, selected pills, search hits and links; `--hot` only on top ranks, errors and liked comments.
- Every board has its own colour and glyph, used in the rail, the list, the board card and the board banner.
- The reaction stack shows up to three overlapping round badges with rings, never squashed, beside a count; the badges are the brand's own drawing, not emoji.
- Every byline is Anonymous, a school or a district, with the identity dot on the avatar.
- The forum is flat: a light shadow only on pinned cards, and the pop shadow only on menus, the popover and the dialog.
- The company pages run full width with white, pale and navy bands, photos on offset bright blocks, and the navy footer.
- Dark theme: slate bar, near-black canvas, dark column, white opacity tiers, links one step lighter; every view checked.

## Images

- Every picture is the community's own or a stand-in from the template; board avatars, badges and banners are SVG.
- No recognisable faces, logos or readable text in stand-ins; no picture refers to a real event or business.
- Every `images/` path exists, each path is written once, and every `<img>` has `width`, `height` and `alt`.
- Neighbouring posts do not share a picture.

## Motion

- Views rise in once; reactions bump only when chosen; nothing moves on its own.
- No autoplay, parallax or scroll-linked effects.
- With reduced motion, nothing animates.

## Completeness and interaction

- Every link reaches a view, a board, a post or a real page; every view opens from a deep link (`template.html#/board?b=…`, `#/search?q=…`, `#/post?c=1`) with nothing left over from another view.
- Rail, phone drawer (Escape closes it), tab bar, account menu, theme toggle, Everything / My boards, the sort menu, Load more, Follow on boards, topics and creators, the reactions popover, save, repost and share, board tabs (Posts, With photos, Guide), reply sorting and posting, the compose dialog (Escape closes it), live search with tabs and sort, rankings tabs, directory accordions, careers filter, help filter, join bar close.
- Sign up, log in, comment, compose and job alert forms: errors under each field for an empty or invalid submit, focus moves to the first invalid field, success replaces the form or shows a toast.
- Following with nothing followed shows the empty state with suggestions.
- The 404 view appears for unknown routes.

## Responsive

- 1440, 1024, 768 and 390 px: the bar never wraps, nothing scrolls sideways on the page.
- Below 1260px the right rail drops; below 900px the rail becomes a drawer, the column runs edge to edge and the tab bar shows (the reply bar replaces it on posts); the last post and the footer clear the tab bar.
- On phones post titles wrap without breaking words, the action row stays on one line, search thumbnails stay square, and the company pages stack to one column.

## Accessibility

- One `h1` per view (the home one can be visually hidden); headings in order.
- Text contrast at least 4.5:1 in both themes, including faint bylines on white and rail text on navy.
- Every control is at least 44px tall or has a 44px hit area, a visible focus ring and a label; toggles use `aria-pressed`, tabs `aria-selected`, the current page `aria-current`.
- The reactions popover and the dialog are reachable and closable with the keyboard; form errors are linked to their fields.

## Performance

- Single file around 0.7 MB with the font and pictures embedded.
- One font file (Public Sans); CJK fonts subset when used.
- No network requests, no `loading="lazy"`, no `background-attachment: fixed`.

## Real needs

- Every member count, post, reaction count, quote, ranking and statistic comes from the brief or is a clearly marked placeholder listed in the reply.
- Sample posts are never presented as real members' words about real people or businesses.
- Sign up, log in, posting, comments and job alerts need a real backend and moderation before launch; say so.
- Sponsored slots are labelled, or removed when there are no advertisers.
