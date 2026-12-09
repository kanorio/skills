---
# Values below are generated from references/tokens (W3C DTCG 2025.10): edit the tokens, then run the generator. name and description are written by hand.
version: alpha
name: "Tinyfold"
description: "A black app (a left rail with a pill search, icon rows and small grey links stacked at its foot) around a feed of full-height vertical videos shown one at a time, each with a white text sticker, a caption with light-blue hashtags and a sound line at the bottom, and a column of round avatar, heart, comment, save and share buttons with counts at its right; explore, search and hashtag pages that pack the clips into dense walls of 3:4 photo tiles; profiles that open on a big avatar, three numbers and a red Follow; and one raspberry red for everything you press."
colors:
  primary: "{colors.dark.accent}"
  on-primary: "{colors.dark.accent-text}"
  surface: "{colors.dark.surface}"
  on-surface: "{colors.dark.text}"
  palette:
    indigo-497: "oklch(49.7% 0.155 261)"
    indigo-800: "oklch(80% 0.09 255)"
    neutral-0: "oklch(0% 0 0)"
    neutral-0-2: "#000000"
    neutral-0-a18: "oklch(0% 0 0 / 0.18)"
    neutral-0-a20: "oklch(0% 0 0 / 0.2)"
    neutral-0-a34: "oklch(0% 0 0 / 0.34)"
    neutral-0-a35: "oklch(0% 0 0 / 0.35)"
    neutral-0-a42: "oklch(0% 0 0 / 0.42)"
    neutral-0-a45: "oklch(0% 0 0 / 0.45)"
    neutral-0-a50: "oklch(0% 0 0 / 0.5)"
    neutral-0-a55: "oklch(0% 0 0 / 0.55)"
    neutral-0-a60: "oklch(0% 0 0 / 0.6)"
    neutral-0-a66: "oklch(0% 0 0 / 0.66)"
    neutral-0-a72: "oklch(0% 0 0 / 0.72)"
    neutral-120: "oklch(12% 0 0)"
    neutral-140: "oklch(14% 0 0)"
    neutral-160: "oklch(16% 0 0)"
    neutral-200: "oklch(20% 0 0)"
    neutral-240: "oklch(24% 0 0)"
    neutral-265: "oklch(26.5% 0 0)"
    neutral-300: "oklch(30% 0 0)"
    neutral-330: "oklch(33% 0 0)"
    neutral-360: "oklch(36% 0 0)"
    neutral-380: "oklch(38% 0 0)"
    neutral-480: "oklch(48% 0.015 276)"
    neutral-680: "oklch(68% 0 0)"
    neutral-800: "oklch(80% 0.006 276)"
    neutral-880: "oklch(88% 0.004 276)"
    neutral-910: "oklch(91% 0.003 276)"
    neutral-925: "oklch(92.5% 0.003 276)"
    neutral-950: "oklch(95% 0 0)"
    neutral-960: "oklch(96% 0.002 276)"
    neutral-990: "oklch(99% 0 0)"
    neutral-1000: "oklch(100% 0 0)"
    neutral-1000-a14: "oklch(100% 0 0 / 0.14)"
    neutral-1000-a16: "oklch(100% 0 0 / 0.16)"
    neutral-1000-a20: "oklch(100% 0 0 / 0.2)"
    neutral-1000-a22: "oklch(100% 0 0 / 0.22)"
    neutral-1000-a26: "oklch(100% 0 0 / 0.26)"
    neutral-1000-a30: "oklch(100% 0 0 / 0.3)"
    neutral-1000-a78: "oklch(100% 0 0 / 0.78)"
    neutral-1000-a90: "oklch(100% 0 0 / 0.9)"
    orange-520: "oklch(52% 0.2 27)"
    orange-720: "oklch(72% 0.17 28)"
    red-596: "oklch(59.6% 0.235 13)"
    red-647: "oklch(64.7% 0.238 17.7)"
    violet-210: "oklch(21% 0.022 276)"
    yellow-780: "oklch(78% 0.16 82)"
    yellow-860: "oklch(86% 0.17 93)"
  light:
    bg: "{colors.palette.neutral-1000}"
    surface: "{colors.palette.neutral-960}"
    surface-2: "{colors.palette.neutral-925}"
    surface-3: "{colors.palette.neutral-880}"
    text: "{colors.palette.violet-210}"
    text-muted: "{colors.palette.neutral-480}"
    border: "{colors.palette.neutral-910}"
    border-strong: "{colors.palette.neutral-800}"
    accent-ink: "{colors.palette.red-596}"
    pop: "{colors.palette.yellow-780}"
    ink: "{colors.palette.violet-210}"
    link: "{colors.palette.indigo-497}"
    heart: "{colors.palette.red-596}"
    danger: "{colors.palette.orange-520}"
    focus: "{colors.palette.indigo-497}"
    stage: "{colors.palette.neutral-140}"
    accent: "{colors.palette.red-596}"
    accent-text: "{colors.palette.neutral-1000}"
    ink-text: "{colors.palette.neutral-1000}"
    on-stage: "{colors.palette.neutral-990}"
    on-stage-heart: "{colors.palette.red-647}"
  dark:
    bg: "{colors.palette.neutral-0}"
    surface: "{colors.palette.neutral-200}"
    surface-2: "{colors.palette.neutral-265}"
    surface-3: "{colors.palette.neutral-330}"
    text: "{colors.palette.neutral-950}"
    text-muted: "{colors.palette.neutral-680}"
    border: "{colors.palette.neutral-240}"
    border-strong: "{colors.palette.neutral-380}"
    accent-ink: "{colors.palette.red-647}"
    pop: "{colors.palette.yellow-860}"
    ink: "{colors.palette.neutral-360}"
    link: "{colors.palette.indigo-800}"
    heart: "{colors.palette.red-647}"
    danger: "{colors.palette.orange-720}"
    focus: "{colors.palette.indigo-800}"
    stage: "{colors.palette.neutral-160}"
    accent: "{colors.palette.red-596}"
    accent-text: "{colors.palette.neutral-1000}"
    ink-text: "{colors.palette.neutral-1000}"
    on-stage: "{colors.palette.neutral-990}"
    on-stage-heart: "{colors.palette.red-647}"
typography:
  display:
    fontFamily: "Rubik"
    fontSize: 6rem
  h1:
    fontFamily: "Rubik"
    fontSize: 2rem
  h2:
    fontFamily: "Rubik"
    fontSize: 1.3125rem
  h3:
    fontFamily: "Rubik"
    fontSize: 1.0625rem
  body:
    fontFamily: "Rubik"
    fontSize: 1rem
  small:
    fontFamily: "Rubik"
    fontSize: 0.8125rem
rounded:
  card: 12px
  control: 8px
  media: 8px
  panel: 16px
  pill: 999px
spacing:
  "1": 4px
  "2": 8px
  "3": 12px
  "4": 16px
  "5": 20px
  "6": 24px
  "7": 32px
  "8": 48px
---

## Overview

The look in one sentence: a black app (a left rail with a pill search, icon rows and small grey links stacked at its foot) around a feed of full-height vertical videos shown one at a time, each with a white text sticker, a caption with light-blue hashtags and a sound line at the bottom, and a column of round avatar, heart, comment, save and share buttons with counts at its right; explore, search and hashtag pages that pack the clips into dense walls of 3:4 photo tiles; profiles that open on a big avatar, three numbers and a red Follow; and one raspberry red for everything you press.

## Colors

All values live as CSS custom properties on `:root` (dark, the default) and on `:root[data-theme="light"]` in `assets/template.html`, and as W3C design tokens in `references/tokens/`. Change them there, never inline. The page does not follow the system setting: it opens dark and the toggle stores the choice.

<!-- generated:colors:start -->
| Token | Dark (default) | Light | Use |
|---|---|---|---|
| `--bg` | `oklch(0% 0 0)` | `oklch(100% 0 0)` | the page, the rail, the watch side panel |
| `--surface` | `oklch(20% 0 0)` | `oklch(96% 0.002 276)` | cards, the creator card, playlists, hover rows / the search pill, the selected chip, round buttons, secondary buttons / hover on those, the selected sort |
| `--surface-2` | `oklch(26.5% 0 0)` | `oklch(92.5% 0.003 276)` | cards, the creator card, playlists, hover rows / the search pill, the selected chip, round buttons, secondary buttons / hover on those, the selected sort |
| `--surface-3` | `oklch(33% 0 0)` | `oklch(88% 0.004 276)` | cards, the creator card, playlists, hover rows / the search pill, the selected chip, round buttons, secondary buttons / hover on those, the selected sort |
| `--text` | `oklch(95% 0 0)` | `oklch(21% 0.022 276)` | names, titles, body / handles beside names, dates, stats labels, rail links |
| `--text-muted` | `oklch(68% 0 0)` | `oklch(48% 0.015 276)` | names, titles, body / handles beside names, dates, stats labels, rail links |
| `--border` | `oklch(24% 0 0)` | `oklch(91% 0.003 276)` | tab rules, the rail divider / field outlines |
| `--border-strong` | `oklch(38% 0 0)` | `oklch(80% 0.006 276)` | tab rules, the rail divider / field outlines |
| `--accent-ink` | `oklch(64.7% 0.238 17.7)` | `oklch(59.6% 0.235 13)` | red as text or an icon on the page: the current rail row, Post, the month on a date tile, step numbers |
| `--pop` | `oklch(86% 0.17 93)` | `oklch(78% 0.16 82)` | a saved bookmark only |
| `--ink` | `oklch(36% 0 0)` | `oklch(21% 0.022 276)` | the toast |
| `--link` | `oklch(80% 0.09 255)` | `oklch(49.7% 0.155 261)` | hashtags, mentions, links in prose and bios |
| `--heart` | `oklch(64.7% 0.238 17.7)` | `oklch(59.6% 0.235 13)` | a liked heart on the page / over a video |
| `--danger` | `oklch(72% 0.17 28)` | `oklch(52% 0.2 27)` | form errors |
| `--stage` | `oklch(16% 0 0)` | `oklch(14% 0 0)` | video frames and the watch stage, dark in both themes |
| `--accent` | `oklch(59.6% 0.235 13)` | `oklch(59.6% 0.235 13)` | the one action color: Follow, the main button on every page, Remind me, Send, badges, the plus on the feed avatar |
| `--accent-text` | `oklch(100% 0 0)` | `oklch(100% 0 0)` | the one action color: Follow, the main button on every page, Remind me, Send, badges, the plus on the feed avatar |
| `--ink-text` | `oklch(100% 0 0)` | `oklch(100% 0 0)` | the toast |
| `--on-stage` | `oklch(99% 0 0)` | `oklch(99% 0 0)` | video frames and the watch stage, dark in both themes |
| `--on-stage-heart` | `oklch(64.7% 0.238 17.7)` | `oklch(64.7% 0.238 17.7)` | a liked heart on the page / over a video |
<!-- generated:colors:end -->

The page is black and grey; the pictures bring every other color. Red is for what you press and never fills a section, a gradient or a large area. Light blue is only for hashtags, mentions and links; yellow only marks a saved video. White text on the fill red is 4.5:1, the most a pink this bright allows; red text uses `--accent-ink`, which passes on black, the greys and white.

## Typography

- **Rubik** for everything at two weights: 400 for reading and 700 for names, titles, counts and buttons (600 for rail rows, chips, tabs and field labels). Letter-spacing stays normal; only the brand word and the 404 number are tightened.
- Body 16px at 400, line height 1.5. Captions on video and under tiles 15px, clamped to two lines.
- Handles 700 (`marit.folds`), with the name beside or under them at 400 in the muted grey. Counts 12 to 14px at 700 under the round buttons.
- Page titles 24 to 32px at 700 (a hashtag, a page name); the profile name is 24px at 700 with the handle beside it. Section titles 21px at 700, card titles 17px at 700.
- The sticker: 16 to 21px at 700, near-black on a white rounded box, near the top third of the frame.
- Numbers are compact everywhere (`48.2K`, `1.1M`, `312`); dates are relative for a week (`5d ago`) and short after that (`Nov 18`).
- One display line per site at most (the 404).

## Layout

- **The rail**: 240px wide on desktop (1100px and up), sticky and full height: brand and theme toggle, the 40px pill search, six icon rows with the current one in red, one red button ("Work with us"), a divider, "Our creators" with avatars, and small grey links stacked at the bottom. From 720 to 1099px it is a 72px icon rail (labels move to screen readers, search becomes an icon); below 720px it is a 52px icon rail with the creators hidden. There is no top bar and no drop-down menu. The video page covers the rail.
- **The feed** fills the content area at viewport height and scrolls one post at a time (`scroll-snap-type: y mandatory`, `scroll-snap-stop: always`). Each post is a three-column grid: the 9:16 frame in the middle, the action column at its right foot, the up and down buttons at the far right. On phones the frame is full-bleed and the actions float over it.
- **Grids** use `auto-fill` columns of at least 160px (search results 200px), 16px apart with 24px between rows, and 3:4 tiles; compact grids (profiles) use 150px columns with 10px gaps and become three tight columns with 2px gaps and square corners on phones.
- **Pages** use a 1360px column with a 12 to 40px gutter (`.page`, `--gutter`).
- **Radius**: 8px on tiles, buttons, fields and segmented controls; 12px on cards, playlists and the featured explore tiles; 16px on video frames and panels; 999px on chips, the search pill, avatars and round buttons; 4px on badges.
- **Shadows** only on floating things: the toast and the sticker. Tiles and cards have no border and no shadow; cards are a grey step on the black.

## Signature elements

Keep the feed and at least four others on the home page; keep the rail on every page except the video page.

1. **The vertical feed.** One 9:16 video per screen, snapping. The frame is dark with the picture covering it, a soft dark gradient at the top and bottom, a white sticker with the current step, the handle (bold, white) and the date, a two-line caption with bold hashtags, a sound line with a note icon whose text scrolls while playing, and a thin white progress line along the bottom edge. A tap pauses (a round play symbol appears in the middle); a double tap likes and throws a red heart with white sparks.
2. **The action column.** At the right foot of the frame: the creator's round avatar with a small red plus badge (it turns into a check when followed), then round grey buttons for heart, comment, save and share, each with its count under it, and a slowly spinning sound disc at the end. Liked hearts are red; saved bookmarks turn yellow.
3. **The feed tabs.** "For you" and "Following" in white over the top of the frame, the current one bold with a short white underline. "Following" shows the videos of creators you follow, or creator cards (a 3:4 picture, the avatar, the name and a full-width Follow) until you follow someone.
4. **Text chips over a dense grid.** Explore opens with a row of plain text chips (searches have the magnifier at the left of the pill); the selected one sits on a grey pill. Under All, a featured block (one large tile and four smaller ones) leads into the grid. Tiles are 3:4 photos with 8px corners, the view or like count over the bottom-left corner and the creator's tiny avatar and handle under it.
5. **Search results.** Top, Users and Videos tabs with a white underline; on Top, a users block (avatar, handle, name, followers, a red pill Follow) above a grid of results with a date at the right of each byline; on the right, "Related searches" as grey pills with a small search icon.
6. **The hashtag page.** A square cover from the first video, the tag as the H1, the count of videos and views, share and more buttons, then a grid whose tiles carry the creator over the picture and a one-line caption under it.
7. **The watch page.** A full-screen overlay that covers the rail: a dark stage with the same picture blurred behind the frame, a round close button at top left, a translucent "Search more like this" pill at the top, a three-dot menu at top right (Copy link, View profile, Show fewer like this) with the theme button beside it (the same `#theme-toggle`, moved out of the hidden rail; under the menu on phones), and up and down buttons at the right; at the right a 500px column with a grey creator card (avatar, handle, name and date, Follow, the title, the caption, the sound), inline action buttons with counts, a copy-link field, and Comments and More from @handle tabs with the comment box pinned at the bottom.
8. **The profile.** A 160px round avatar with no ring, the name as the H1 with the handle beside it, a stats line (`214 Following  48.2K Followers  1.1M Likes`), a red Follow, a grey Message and a round share button, a bio and a link, a Playlists row (one card per category with a cover and a count), then Videos and Liked tabs with icons and a Latest, Popular and Oldest segmented control over a compact grid that shows play counts.

## Components

- **Buttons:** `.btn` is a 40px rounded rectangle (8px) on the grey step; `.btn.accent` is red with white text and turns grey with "Following" when pressed; `.btn.sm` is 32px; `.btn.pill` rounds it fully (Follow in lists); `.btn.wide` fills its card. `.icon-btn` is a 44px round button (`.soft` grey, `.glass` translucent white on the stage). Labels never wrap.
- **Chips:** `.chip`, 36px, plain text at 600; `aria-pressed="true"` puts it on the grey pill.
- **Badges:** 20px red boxes with 4px corners and white text (`Free`, `Course`, `Creator`); `.soft` is translucent black over a picture (`Most liked` on the two most-liked search results), `.muted` grey.
- **Avatars:** `.av` with `data-face`: a close crop of one poster as a round photo (initials on the creator's hue underneath as the fallback), sizes `xs` 22, `sm` 32, default 40, `lg` 48, `xl` 160. No rings.
- **Round action (`.act`):** a 48px grey circle with a filled icon and the count under it; on phones the circle disappears and the white icon gets a drop shadow over the video. On the watch page the count sits beside a 36px circle.
- **Tile (`.tile`):** the 3:4 `.tile-media` link with the picture and `.tile-n` (an icon and count), `.tile-cap` and `.tile-by`; `.tile-who` puts the creator over the picture on hashtag pages; `.tile-sticker` is a short white title on some covers, like text on a real clip. A reused picture carries its own crop (`.lk`, `--z`, `--o`, `.flip`). The picture zooms 4% on hover. Compact tiles show a play symbol and the view count.
- **Playlist (`.pl`):** a 280px grey card with a 52 by 64px cover, the name in 700 and the count.
- **Comment (`.cmt`):** avatar, handle (muted, with a red `Creator` badge for the owner), text, a meta line with the time and Reply, and a small heart with its count at the right.
- **Lesson row (`.ep`):** a 52px 9:16 tile in a gradient of the lesson's hue with the number in white, the title, the length, and a red `Free` badge or a lock.
- **Live row:** a grey card with a black date tile (month in red capitals, day in 700), the title, the host's avatar and handle, the time and length, and a red "Remind me" that turns grey with "Reminder set".
- **Forms:** labels 14px at 600 above 46px fields with an 8px radius; choices are grey pills that take a white outline when checked; errors float under their field in red, so nothing moves; the success state replaces the form with a check, a title and one sentence.
- **Toast:** a small grey box at the bottom centre for quiet confirmations (saved, followed, link copied, reminder set).

## Do's and Don'ts

- Do let the pictures carry the color. Don't tint page sections, add gradients outside video frames, or color the rail.
- Do keep red for what you press, blue for tags and links, yellow for a saved video. Don't add a second brand color or fill large areas with red.
- Do write counts compactly and keep them under or beside their icon. Don't invent counts that look real for a real brand; mark drafted ones as placeholders.
- Do keep one video per screen in the feed. Don't turn the home page into a grid; grids live in Explore, search, hashtags and profiles.
- Do use the sticker for one short step at a time. Don't put paragraphs on the video.
- Do keep the type at 400 and 700 with normal spacing. Don't use thin or black weights, tight display headlines or all-caps titles.
- Don't draw another app's logo, note-shaped mark, two-color glitch effect or interface into pictures or the brand mark; the mark is the site's own.
- Don't add emoji, icon fonts or embedded players from video sites.

## Voice

Short, warm and concrete, like a creator talking to the people who follow them: titles that say what you will get ("A paper crane in 28 seconds"), captions that add one useful detail and two hashtags, labels of one or two words ("Follow", "Remind me", "Copy link"). Numbers are specific (seconds, centimetres, days). The creators speak as "I" in captions and "we" on the about and collaboration pages.
