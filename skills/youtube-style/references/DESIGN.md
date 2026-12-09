---
# Values below are generated from references/tokens (W3C DTCG 2025.10): edit the tokens, then run the generator. name and description are written by hand.
version: alpha
name: "Halfmoon Kitchen"
description: "A plain white app shell (a top bar with a centred pill search and a left icon sidebar) around a channel header that stays above every tab, shelves of rounded 16:9 thumbnails, each with a dark duration badge, a two-line title and a grey stats line, a row of tall 9:16 clips (short vertical videos) that open in a vertical player, near-black pill buttons in the app, blue pills on the membership offer, and one red reserved for progress, live and the brand mark."
colors:
  primary: "{colors.light.accent}"
  on-primary: "{colors.light.accent-text}"
  surface: "{colors.light.surface}"
  on-surface: "{colors.light.text}"
  palette:
    indigo-490: "oklch(49% 0.19 258)"
    indigo-520: "oklch(52% 0.19 258)"
    indigo-760: "oklch(76% 0.12 245)"
    neutral-0: "#000000"
    neutral-0-a8: "oklch(0% 0 0 / 0.08)"
    neutral-0-a10: "oklch(0% 0 0 / 0.1)"
    neutral-0-a12: "oklch(0% 0 0 / 0.12)"
    neutral-0-a22: "oklch(0% 0 0 / 0.22)"
    neutral-0-a40: "oklch(0% 0 0 / 0.4)"
    neutral-0-a42: "oklch(0% 0 0 / 0.42)"
    neutral-0-a50: "oklch(0% 0 0 / 0.5)"
    neutral-0-a60: "oklch(0% 0 0 / 0.6)"
    neutral-0-a66: "oklch(0% 0 0 / 0.66)"
    neutral-0-a70: "oklch(0% 0 0 / 0.7)"
    neutral-0-a78: "oklch(0% 0 0 / 0.78)"
    neutral-160: "oklch(16% 0 0)"
    neutral-180: "oklch(18% 0 0)"
    neutral-240: "oklch(24% 0 0)"
    neutral-280-a72: "oklch(28% 0 0 / 0.72)"
    neutral-300: "oklch(30% 0 0)"
    neutral-310: "oklch(31% 0 0)"
    neutral-420: "oklch(42% 0 0)"
    neutral-460: "oklch(46% 0 0)"
    neutral-740: "oklch(74% 0 0)"
    neutral-800: "oklch(80% 0 0)"
    neutral-900: "oklch(90% 0 0)"
    neutral-915: "oklch(91.5% 0 0)"
    neutral-920: "oklch(92% 0 0)"
    neutral-962: "oklch(96.2% 0 0)"
    neutral-965: "oklch(96.5% 0 0)"
    neutral-1000: "oklch(100% 0 0)"
    neutral-1000-2: "#ffffff"
    neutral-1000-a14: "oklch(100% 0 0 / 0.14)"
    neutral-1000-a18: "oklch(100% 0 0 / 0.18)"
    neutral-1000-a28: "oklch(100% 0 0 / 0.28)"
    neutral-1000-a35: "oklch(100% 0 0 / 0.35)"
    neutral-1000-a45: "oklch(100% 0 0 / 0.45)"
    orange-520: "oklch(52% 0.2 27)"
    orange-550: "oklch(55% 0.22 27)"
    orange-580: "oklch(58% 0.22 27)"
    orange-720: "oklch(72% 0.16 25)"
  light:
    bg: "{colors.palette.neutral-1000}"
    surface: "{colors.palette.neutral-962}"
    surface-2: "{colors.palette.neutral-915}"
    text: "{colors.palette.neutral-180}"
    text-muted: "{colors.palette.neutral-460}"
    border: "{colors.palette.neutral-900}"
    border-strong: "{colors.palette.neutral-800}"
    accent: "{colors.palette.orange-550}"
    ink: "{colors.palette.neutral-180}"
    ink-text: "{colors.palette.neutral-1000}"
    link: "{colors.palette.indigo-490}"
    danger: "{colors.palette.orange-520}"
    focus: "{colors.palette.indigo-520}"
    accent-text: "{colors.palette.neutral-1000}"
    scrim: "{colors.palette.neutral-0-a60}"
  dark:
    bg: "{colors.palette.neutral-160}"
    surface: "{colors.palette.neutral-240}"
    surface-2: "{colors.palette.neutral-310}"
    text: "{colors.palette.neutral-965}"
    text-muted: "{colors.palette.neutral-740}"
    border: "{colors.palette.neutral-300}"
    border-strong: "{colors.palette.neutral-420}"
    accent: "{colors.palette.orange-580}"
    ink: "{colors.palette.neutral-965}"
    ink-text: "{colors.palette.neutral-160}"
    link: "{colors.palette.indigo-760}"
    danger: "{colors.palette.orange-720}"
    focus: "{colors.palette.indigo-760}"
    accent-text: "{colors.palette.neutral-1000}"
    scrim: "{colors.palette.neutral-0-a60}"
typography:
  display:
    fontFamily: "Inter"
    fontSize: 4rem
  h1:
    fontFamily: "Inter"
    fontSize: 2.25rem
  h2:
    fontFamily: "Inter"
    fontSize: 1.25rem
  h3:
    fontFamily: "Inter"
    fontSize: 1rem
  body:
    fontFamily: "Inter"
    fontSize: 0.9375rem
  small:
    fontFamily: "Inter"
    fontSize: 0.8125rem
rounded:
  block: 32px
  card: 16px
  control: 999px
  media: 12px
spacing:
  "1": 4px
  "2": 8px
  "3": 12px
  "4": 16px
  "5": 24px
  "6": 32px
  "7": 40px
  "8": 48px
---

## Overview

The look in one sentence: a plain white app shell (a top bar with a centred pill search and a left icon sidebar) around a channel header that stays above every tab, shelves of rounded 16:9 thumbnails, each with a dark duration badge, a two-line title and a grey stats line, a row of tall 9:16 clips (short vertical videos) that open in a vertical player, near-black pill buttons in the app, blue pills on the membership offer, and one red reserved for progress, live and the brand mark.

## Colors

All values live as CSS custom properties on `:root` (light), on `:root[data-theme="dark"]` and in the `prefers-color-scheme` block of `assets/template.html`, and as W3C design tokens in `references/tokens/`. Change them there, never inline.

<!-- generated:colors:start -->
| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--bg` | `oklch(100% 0 0)` | `oklch(16% 0 0)` | the page, the top bar, the sidebar, menus, plan cards |
| `--surface` | `oklch(96.2% 0 0)` | `oklch(24% 0 0)` | chips, the description box, the current sidebar row, soft pills, the clip player's round buttons, asides, the plans panel / chip hover, image wells, pressed controls |
| `--surface-2` | `oklch(91.5% 0 0)` | `oklch(31% 0 0)` | chips, the description box, the current sidebar row, soft pills, the clip player's round buttons, asides, the plans panel / chip hover, image wells, pressed controls |
| `--text` | `oklch(18% 0 0)` | `oklch(96.5% 0 0)` | titles and body / stats lines, dates, captions |
| `--text-muted` | `oklch(46% 0 0)` | `oklch(74% 0 0)` | titles and body / stats lines, dates, captions |
| `--border` | `oklch(90% 0 0)` | `oklch(30% 0 0)` | shelf dividers, the tab rule, the "Show more" outline / the search pill, fields |
| `--border-strong` | `oklch(80% 0 0)` | `oklch(42% 0 0)` | shelf dividers, the tab rule, the "Show more" outline / the search pill, fields |
| `--accent` | `oklch(55% 0.22 27)` | `oklch(58% 0.22 27)` | progress bars (watched bar, player scrubber, clip progress), premiere and live badges, counts, the brand mark, section icons |
| `--ink` | `oklch(18% 0 0)` | `oklch(96.5% 0 0)` | app actions (Subscribe, Comment, Continue) and the selected chip; they invert in dark mode |
| `--ink-text` | `oklch(100% 0 0)` | `oklch(16% 0 0)` | app actions (Subscribe, Comment, Continue) and the selected chip; they invert in dark mode |
| `--link` | `oklch(49% 0.19 258)` | `oklch(76% 0.12 245)` | text links, hashtags, "View all", the outlined header pill, and the membership offer: a filled blue pill (`.pill.blue`, white text; dark text in dark mode) and pale blue pills (`.pill.soft-blue`) |
| `--danger` | `oklch(52% 0.2 27)` | `oklch(72% 0.16 25)` | form errors |
| `--accent-text` | `oklch(100% 0 0)` | `oklch(100% 0 0)` | progress bars (watched bar, player scrubber, clip progress), premiere and live badges, counts, the brand mark, section icons |
| `--scrim` | `oklch(0% 0 0 / 0.6)` | `oklch(0% 0 0 / 0.6)` | duration and count badges, the player's big play button |
<!-- generated:colors:end -->

The app is greyscale. Thumbnails bring every other color, so channel, library, watch, clip and course pages stay white (or near-black) and grey. Red is a signal, not a decoration: it means "progress", "live" or "new", and appears on small things only. App actions are ink. The membership page is the one place that sells, and it does so in blue: one filled blue pill for the recommended choice, pale blue pills for the rest. Links are blue so they read as links in long descriptions and comments.

## Typography

- **Inter** for everything: an open neo-grotesque sans with a variable weight axis, plain and even at the 12 to 14px sizes the stats lines use. The hierarchy uses three weights: 400 for text, 500 for titles, labels and buttons, 700 for headings. 600 is only for the current sidebar row, a few labels and owner names.
- Body 15px at weight 400, line height 1.5; prose pages (about, legal) 16px with line height 1.7.
- Card titles 16px at 500, clamped to two lines (14px in related rows). Stats lines 14px muted, one line: `182K views · 3 weeks ago` (12px in compact rows and search results).
- Search results use larger, lighter titles: 18px at 400.
- Section, shelf, comment-count and watch-page titles 20px at 700. The channel name and page titles 28 to 36px at 700 with normal tracking; the course panel title 28px at 700.
- Buttons, chips and tabs 14 to 16px at 500.
- Small labels above titles (`Start here`, `Course · Beginner`) are plain grey meta lines in sentence case, never uppercase with letter-spacing.
- Display type (40 to 64px at 700) appears only on the membership page: the offer headline and the plans title. Nowhere else, not even on the 404.
- Numbers: compact counts in cards and headers (`182K`, `1.2M`), full numbers on the watch page and the about page (`182,406 views`), tabular figures in durations, timers and dates. Prices on plan cards are 18px at 700 (`US$7/month`), under a small "Monthly" label.
- Dates are relative in cards (`3 weeks ago`) and absolute in schedules (`Wed, Dec 2, 2026 · 8:00 PM`).

## Layout

- The app shell: a 56px top bar across the full width, a 240px sidebar at the left, and content in a 1332px column with a fluid 16 to 48px gutter (`.page`, `--gutter`).
- The sidebar has three states: full (240px, icon and label rows) at 1312px and wider, a 72px rail with the five main destinations as icon-over-label tiles from 792 to 1311px, and a drawer that slides in from the left on narrow windows, on the watch page and on the membership page. The menu button switches between them.
- Phones get a fixed tab bar at the bottom (five destinations, icon over a 10px label) instead of the menu button; the page footer carries the other links.
- The small links and the copyright sit at the foot of the full sidebar. The page footer appears only where that sidebar is not shown: in rail and drawer modes and on phones.
- The channel header (banner, avatar, name, stats, Subscribe, tabs) stays above every channel tab: home, videos, clips, live, courses and about. Search results, the watch page, the clip player, a course, the membership page and the forms have no channel header.
- Grids are container-query driven: four columns from 1200px of content width (so a 1440px laptop with the sidebar open shows three), three from 820, two from 520, one below. The clips tab shows five tiles a row and the home clips row five at a time. On phones, home shelves turn into compact rows (168px thumbnail beside the text); the video library and search results show full-bleed thumbnails with square corners. The watch page on phones folds the description into a grey "...more" line under the title and the comments into one preview card that opens on tap, with the related videos right after.
- Shelves are separated by 24 to 32px of space and a 1px hairline, never by background bands. "Show more" is an outlined pill centred on a hairline.
- Radius: 12px on large thumbnails and the player, 8px on thumbnails in rows and lessons, 16px on the banner, cards and asides, 8px on chips and fields, 999px on pills, the search pill, switches and avatars, 4px on badges, 32px on the membership plans panel.
- Shadows only on floating things (the card menu, the shelf arrows, the drawer, the toast) and on the plan cards that sit on the plans panel. Video cards have no border and no background: a thumbnail and text on the page.

## Signature elements

Keep at least five on the home page, and the app shell on every page.

1. **The app shell.** Menu button, brand mark and wordmark at the left of the top bar; a centred pill search whose button is a separate grey segment with square inner corners, then a round grey voice button; the theme toggle and one outlined blue-text pill (the membership) at the right. The left sidebar lists destinations as icon rows with a rounded grey highlight on the current one, a short line with an outlined "Join" pill, then small groups ("You", "The channel"), then a tiny grey footer of links. On phones, a bottom tab bar and no menu button.
2. **The thumbnail.** A rounded 16:9 picture with a dark duration badge at the bottom right, an optional red watched bar along the bottom edge, and underneath a two-line title, a grey stats line and a three-dot menu that is always there. No card frame, no shadow and no zoom; on hover a pale grey rounded plate appears behind the card.
3. **Shelves.** A 20px bold title, an optional ghost "Play all" pill, and a blue "View all" at the far right, over one row of thumbnails; shelves are divided by hairlines.
4. **The vertical clips row and clip player.** 9:16 tiles with rounded corners, a two-line title and the view count, scrolling sideways with round shadowed arrow buttons at the edges. A clip opens in a tall rounded stage centred on the page: the handle, a glassy Subscribe and the title over a dark fade at the bottom, a column of 48px round buttons with labels beside it (like with its count, dislike, share, full video) and round up and down buttons at the right edge.
5. **The channel header.** A wide rounded banner, a 160px round avatar, the name in 700, a stats line (`@handle · 182K subscribers · 214 videos`), one line of description, a link line, an ink "Subscribe" pill that turns grey "Subscribed" with a bell, and tabs with a 2px underline under the current one. It stays in place while the tabs change underneath.
6. **Chip bars.** Grey rounded-rectangle chips (8px radius) in a sideways-scrolling row; the selected chip is ink with inverse text. Used for topics, sorting, stream kinds and billing periods.
7. **The watch page.** A big rounded player with its own controls (a red scrubber with gaps at chapter starts; round translucent play and mute buttons, the time and chapter in a translucent pill, autoplay, captions and theater mode in one pill group), the title under it, the owner row with Subscribe, a joined like and dislike pill, Share and Save pills, a grey description box with bold stats that expands, comments with like, dislike, Reply and a replies toggle, and a rail of compact related rows under a chip row (All, the video's topic, Popular).
8. **Search results.** One column of wide rows: a 500px thumbnail at the left, an 18px regular title, the stats, the channel with a small round avatar and two lines of description.
9. **The tinted course panel.** A course or playlist page opens with a rounded panel tinted from the cover's color (a dark gradient of `--tint`), holding the cover, the title, the meta line, the price and white pills, beside a numbered lesson list.
10. **The membership page.** A centred offer on a faint wash of red and blue: the brand mark and name, a display headline in two short lines, one line of detail, a filled blue pill, a blue text link and small print. Below it, a 32px-radius pale panel with a display title, a row of perks with icons, the billing chips and white plan cards (icon and name over a hairline, a "Monthly" label, the price, one bold line, small print and a full-width blue or pale blue pill).

## Components

- **Buttons:** `.pill` is a 40px grey pill at 500 weight (`.ink` for app actions, `.outline` for the header's membership link and the sidebar's Join, `.ghost` for "Play all", Reply and Cancel, `.line` for "Show more", `.big` for 48px form and offer buttons, `.sm` for 32px pills such as the Subscribe under a followed channel, `.blue` and `.soft-blue` on the membership page, `.light` and `.glass` on tinted panels and over video). `.icon-btn` is a 40px round button that greys on hover; `.round` is the 48px grey round button of the clip player. Labels never wrap.
- **Subscribe:** every `[data-subscribe]` button shares one state; subscribed shows a bell and a grey pill. Followed channels (`[data-follow]`) keep their own state.
- **Badges:** 20px, 4px radius, 12px at 500: grey (`New`, `Open now`), red (`Premiere`), or dark on thumbnails (`Cook-along`, `10 lessons`).
- **Video card (`.vc`):** thumbnail, `.vc-body` with title and stats, then a kebab button added by the script; the title link stretches over the whole card, so the picture is not a second link. In search results the script's channel line (`.by`) and snippet (`.snippet`) appear.
- **Compact row (`.row`):** 168px thumbnail and two-line title with the channel and stats; used for the related list.
- **Course card:** thumbnail with a lesson count badge, a grey meta line (`Course · Beginner`), the title, a stats line and the price or a waitlist badge. **Playlist card:** the same thumbnail with two thin stacked bars above it and a video count badge.
- **Followed channel:** a 112px round initials tile, the name, the subscriber count and a small grey Subscribe pill, in a sideways row.
- **Live row:** a 246px thumbnail with a kind badge, the title, the date and time, one line of description and a "Notify me" pill that becomes "Reminder set".
- **Plan card:** white card on the plans panel, 16px radius, soft shadow; the recommended plan has the filled blue pill, the others pale blue.
- **Forms:** labels in 14px semibold above 44px fields with an 8px radius; focus is a blue outline. Choices are outlined pills. Errors float under the field in red, so nothing moves. The success state is a hairline card with an ink round check. The comment form is a single underline field whose buttons appear once it has focus.
- **Toast:** a small ink box at the bottom left (above the tab bar on phones) that confirms quiet actions (saved, subscribed, link copied) and disappears.

## Do's and Don'ts

- Do let the thumbnails carry the color. Don't tint sections, color the sidebar or add gradients in the app pages; the player, the course panel, the clip fade and the membership page's offer wash and plans panel are the exceptions.
- Do use red only for progress, live, premiere, counts and the brand mark. Don't make any button red.
- Do keep app actions ink and the membership offer blue. Don't turn Subscribe blue or the plan buttons ink.
- Do keep video cards frameless. Don't add borders, shadows or backgrounds to video cards; plan cards are the only cards with a shadow.
- Don't zoom thumbnails on hover, hide the three-dot menu until hover, or set small labels in tracked capitals.
- Do keep stats lines short and in the same order: count, then time. Don't add star ratings or invented metrics.
- Do use chips for filters and sorting. Don't use boxed dropdowns where a chip row fits.
- Do keep display type for the membership page. Don't set a giant number on the 404 or display type on the channel.
- Don't use an existing video platform's logo, play-button shape, name or icons; the brand mark is the site's own and the big play button stays round.
- Don't add emoji, icon fonts or autoplaying video.

## Voice

Friendly, plain and specific, like a creator talking to regulars: short titles that say what you will get ("Overnight focaccia that waits for you"), no clickbait capitals, no "you won't believe". Numbers are concrete (minutes, grams, dates). Speak to viewers as "you" and as "we" for the channel. Labels are one or two words ("View all", "Play all", "Notify me", "Save", "Reply"). The membership offer can be bolder: two short sentences as a headline, then plain detail.
