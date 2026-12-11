---
# Values below are generated from references/tokens (W3C DTCG 2025.10): edit the tokens, then run the generator. name and description are written by hand.
version: alpha
name: "Fennmoor"
description: "White and pale warm grey pages under a thin header with a spaced serif wordmark, every page opening on a full-bleed still whose bottom edge bows downward, light large sans text beside rounded pictures, and very few small square buttons."
colors:
  primary: "{colors.light.accent}"
  on-primary: "{colors.light.accent-text}"
  surface: "{colors.light.band}"
  on-surface: "{colors.light.ink}"
  palette:
    neutral-1000: "oklch(100% 0 0)"
    neutral-1000-a88: "oklch(100% 0 0 / 0.88)"
    stone-973: "oklch(97.3% 0.003 106)"
    neutral-925: "oklch(92.5% 0 0)"
    neutral-885: "oklch(88.5% 0 0)"
    neutral-683: "oklch(68.3% 0 0)"
    neutral-450: "oklch(45% 0 0)"
    neutral-160: "oklch(16% 0 0)"
    neutral-0-a40: "oklch(0% 0 0 / 0.4)"
    neutral-0-a82: "oklch(0% 0 0 / 0.82)"
    red-540: "oklch(54% 0.19 27)"
    red-740: "oklch(74% 0.14 27)"
    sky-837: "oklch(83.7% 0.086 225)"
    blue-512: "oklch(51.2% 0.157 257)"
    blue-760: "oklch(76% 0.11 245)"
    stone-165: "oklch(16.5% 0.004 80)"
    stone-165-a88: "oklch(16.5% 0.004 80 / 0.88)"
    stone-205: "oklch(20.5% 0.004 80)"
    stone-275: "oklch(27.5% 0.004 80)"
    stone-320: "oklch(32% 0.004 80)"
    stone-380: "oklch(38% 0.004 80)"
    stone-720: "oklch(72% 0.004 90)"
    stone-955: "oklch(95.5% 0.003 90)"
  light:
    bg: "{colors.palette.neutral-1000}"
    band: "{colors.palette.stone-973}"
    control: "{colors.palette.neutral-925}"
    cta: "{colors.palette.neutral-885}"
    rim: "{colors.palette.neutral-885}"
    ink: "{colors.palette.neutral-160}"
    muted: "{colors.palette.neutral-450}"
    rule: "{colors.palette.neutral-683}"
    rule-strong: "{colors.palette.neutral-450}"
    accent: "{colors.palette.neutral-160}"
    accent-text: "{colors.palette.neutral-1000}"
    link: "{colors.palette.blue-512}"
    tech: "{colors.palette.sky-837}"
    on-photo: "{colors.palette.neutral-1000}"
    glass: "{colors.palette.neutral-1000-a88}"
    scrim: "{colors.palette.neutral-0-a40}"
    veil: "{colors.palette.neutral-0-a82}"
    error: "{colors.palette.red-540}"
  dark:
    bg: "{colors.palette.stone-165}"
    band: "{colors.palette.stone-205}"
    control: "{colors.palette.stone-275}"
    cta: "{colors.palette.stone-320}"
    rim: "{colors.palette.stone-275}"
    ink: "{colors.palette.stone-955}"
    muted: "{colors.palette.stone-720}"
    rule: "{colors.palette.stone-380}"
    rule-strong: "{colors.palette.stone-720}"
    accent: "{colors.palette.stone-955}"
    accent-text: "{colors.palette.stone-165}"
    link: "{colors.palette.blue-760}"
    tech: "{colors.palette.sky-837}"
    on-photo: "{colors.palette.neutral-1000}"
    glass: "{colors.palette.stone-165-a88}"
    scrim: "{colors.palette.neutral-0-a40}"
    veil: "{colors.palette.neutral-0-a82}"
    error: "{colors.palette.red-740}"
typography:
  display:
    fontFamily: "Figtree"
    fontSize: 64px
  h1:
    fontFamily: "Figtree"
    fontSize: 52px
  h2:
    fontFamily: "Figtree"
    fontSize: 47px
  h3:
    fontFamily: "Figtree"
    fontSize: 40px
  body:
    fontFamily: "Figtree"
    fontSize: 20px
  small:
    fontFamily: "Figtree"
    fontSize: 14px
rounded:
  block: 5px
  card: 16px
  control: 0px
  media: 20px
spacing:
  "1": 4px
  "2": 8px
  "3": 16px
  "4": 24px
  "5": 40px
  "6": 64px
  "7": 104px
---

## Overview

A studio site that lets its pictures carry the colour. Every page opens on a full-bleed still from a film, cut at the bottom by a shallow downward arc with a thin grey rim, and a short title in white, widely spaced capitals sits in the middle of it. Under the arc the page is white or a pale warm grey, the type is a light geometric sans set large and black, pictures sit beside long paragraphs, and there are almost no buttons. It reads as patient, friendly and confident: a company that would rather show you a frame than tell you about it.

## Colors

<!-- generated:colors:start -->
| Token | Light (default) | Dark | Use |
|---|---|---|---|
| `--bg` | `oklch(100% 0 0)` | `oklch(16.5% 0.004 80)` | Page background: white in light, a warm near-black in dark. |
| `--band` | `oklch(97.3% 0.003 106)` | `oklch(20.5% 0.004 80)` | The pale warm grey band that alternates with the page background, and the footer. |
| `--control` | `oklch(92.5% 0 0)` | `oklch(27.5% 0.004 80)` | Grey square buttons and the filter row's hover fill. |
| `--cta` | `oklch(88.5% 0 0)` | `oklch(32% 0.004 80)` | The large soft-cornered button that sits on a hero photograph. |
| `--rim` | `oklch(88.5% 0 0)` | `oklch(27.5% 0.004 80)` | The thin grey rim under the arched bottom edge of every hero photograph. |
| `--ink` | `oklch(16% 0 0)` | `oklch(95.5% 0.003 90)` | Headlines and body text, always in the light 300 weight. |
| `--muted` | `oklch(45% 0 0)` | `oklch(72% 0.004 90)` | Captions, job titles, dates and footer links. |
| `--rule` | `oklch(68.3% 0 0)` | `oklch(38% 0.004 80)` | Hairlines: dividers between leaders, meta rows, form fields. |
| `--rule-strong` | `oklch(45% 0 0)` | `oklch(72% 0.004 90)` | Accordion dividers, darker than ordinary hairlines. |
| `--accent` | `oklch(16% 0 0)` | `oklch(95.5% 0.003 90)` | The small square primary button and active nav underline. |
| `--accent-text` | `oklch(100% 0 0)` | `oklch(16.5% 0.004 80)` | Text on the primary button. |
| `--link` | `oklch(51.2% 0.157 257)` | `oklch(76% 0.11 245)` | Inline links inside paragraphs and on glass cards. |
| `--tech` | `oklch(83.7% 0.086 225)` | `oklch(83.7% 0.086 225)` | Hero titles on technology and event pages. |
| `--on-photo` | `oklch(100% 0 0)` | `oklch(100% 0 0)` | White titles and captions set on photographs. |
| `--glass` | `oklch(100% 0 0 / 0.88)` | `oklch(16.5% 0.004 80 / 0.88)` | Translucent rounded card laid over a full-bleed photograph. |
| `--scrim` | `oklch(0% 0 0 / 0.4)` | `oklch(0% 0 0 / 0.4)` | Shadow under white text on photographs. |
| `--veil` | `oklch(0% 0 0 / 0.82)` | `oklch(0% 0 0 / 0.82)` | Backdrop behind the trailer player. |
| `--error` | `oklch(54% 0.19 27)` | `oklch(74% 0.14 27)` | Form error messages and the border of a field that needs attention. |
<!-- generated:colors:end -->

- The interface is white, one pale warm grey (`band`, a hair warmer than neutral) and near-black text. Colour comes from the pictures, never from the interface.
- Bands alternate white and pale grey between sections and between rows of the same list (film places, history years, events). The footer is the pale grey band, followed by a white strip of legal links.
- Pale blue (`tech`) is the one tint: it colours the hero title on technology, product and event pages. Every other hero title is white.
- Inline links in paragraphs and on glass cards are a clear mid blue (`link`), without underline until hover.
- Buttons are black with white text, or light grey with black text. The soft hero button on careers uses `cta`, a slightly darker grey.
- Dark theme: a warm near-black page, a slightly lighter band, off-white text, light grey hairlines; the primary button turns off-white with dark text, and the hero pictures and their white titles do not change.

## Typography

- One family does almost everything: **Figtree**, a friendly geometric sans. Headlines and body text are weight 300, never bold; hero titles are weight 600; small labels are 500 or 700. **Brygada 1918**, a classic serif, sets only the wordmark: weight 600, uppercase, tracked 0.16em.
- Hero titles (`.hero-title`): uppercase, letter-spacing 0.32em (0.24em on phones), 26 to 52px fluid, line-height 1.3, white with a soft shadow. They are short: one to three words. The home hero uses the display size, 34 to 64px.
- Section headlines (`.h2`): 28 to 47px fluid, weight 300, line-height 1.22, sentence case. Card and row headings (`.h3`): 24 to 40px, weight 300, line-height 1.24. Large and light: the size carries the hierarchy, not the weight.
- Body text: 17 to 20px fluid, weight 300, line-height 1.36, in the same near-black as the headlines. Captions, job titles and dates are 13 to 14px in the muted grey.
- Menu items and filter tabs: 13px, weight 500, uppercase, tracked 0.22em. Eyebrows above centred headlines and footer column headings: 12 to 13px, weight 700, uppercase, tracked 0.22 to 0.3em.
- Buttons: 11px, weight 700, uppercase, tracked 0.1em.
- Meta rows on short-film pages are 13px tracked capitals between two hairlines ("2024 · 7 minutes · A film by …").

## Layout

- One 1200px container with side padding from 20 to 60px. Text-only sections narrow to 800px; FAQ accordions sit in that narrow column.
- Section rhythm: 64 to 104px of vertical padding (`--sec`). The hero is about 39 percent of the viewport width tall (240 to 640px) and keeps 40 to 64px of white below its arc.
- Rows: picture and text side by side in two equal columns (`.split`), the picture usually first; some lists swap sides row by row (`.is-flip`). Text columns stay under 520px.
- An opening row on overview pages puts a large headline on the left and two paragraphs on the right (`.lead-split`).
- Posters are five across on desktop, four at 1100px and two on phones, with small centred captions under each. Leaders: two large side by side, a hairline, then six across.
- The header is 64 to 112px tall, white, and scrolls away with the page. Below 900px the menu collapses into a menu button and a panel.

## Elevation & Depth

- Flat. Depth comes from pictures and from the white-and-grey banding, not from shadows.
- The only shadows: a soft shadow under the dropdown menus, the text shadow behind white titles on pictures, and darkening behind every title laid on a picture: a soft radial shade at the centre of heroes, tiles and title strips (two layers of `--scrim`), a left-to-right shade behind banner titles and the careers composite, and a bottom-up shade on posters.
- A translucent glass card (white at 88 percent with an 8px blur) may sit over a full-bleed picture with a heading, two lines and a blue link.

## Shapes

- The hero's bottom edge is a shallow ellipse (`clip-path: ellipse(128% 100% at 50% 0)`, 150% on phones), with a 6px grey rim copied below it. That arc is the identity of the style: every content view opens with it (legal and 404 are plain text), and nothing else on the page curves that way.
- Pictures beside text on technology, careers, early-careers, history and event pages have a 20px radius. Posters, film banners, three-up tiles, trailer frames and leader portraits are square-cornered. Place pictures on film pages are circles, each with four small pencil sketches beside it.
- Buttons are square (0 radius). The one exception is the large soft-cornered (5px) button on a hero picture. Glass cards have a 16px radius.

## Signature elements

- **The arched hero.** A full-bleed still, bottom edge bowing downward over a thin grey rim, with a white title of one to three words in widely spaced semibold capitals centred on it. Technology and event titles are pale blue.
- **The thin white header.** A spaced serif wordmark on the left, four tracked capital menu items on the right (Films, Craft, Studio, Join us in the sample), the current one underlined by a hairline, each opening a small dropdown.
- **Light words at a large size.** Headlines and paragraphs in weight 300, large and black, with lots of air.
- **Pictures beside long text on alternating bands.** White, pale grey, white.
- **Very few buttons.** Small, square, black or grey capitals, usually one per section.

## Components

- **Header** (`.site-header`): wordmark (`.wordmark`), `.nav-list` of `.nav-item` with `.nav-top` link and `.drop` panel (`.drop-h` heading in muted tracked capitals, then links), theme toggle (`#theme-toggle`), phone menu button (`#menu-open`) and panel (`#menu`).
- **Hero** (`.hero` › `.hero-media` img + `.hero-in` › `.hero-title`, optional `.hero-note`, `.cta` or `.play`). Add `.is-tech` for the pale blue title.
- **Banner** (`.banner`): a 4:1 picture link (16:9 on phones) with a white tracked title and one line on its left. **Tiles** (`.tiles` › `.tile`): three 4:3 picture links with centred white titles; 6px gaps between banners and tiles.
- **Careers composite** (`.promo`): two stacked tiles on the left, one large picture link on the right with a heading, two lines and an underlined link.
- **Filter tabs** (`.tabs` buttons with `aria-pressed`): tracked capitals, the active one black with a hairline under it, muted otherwise. A live count (`.count`) sits below the list.
- **Poster** (`.poster` › `.poster-art` 2:3 with the title in white capitals in the lower third over a bottom shade, `figcaption` "Title • Year").
- **Film intro** (`.intro`): a centred h2-sized line and a centred paragraph of up to 700px.
- **Clips band** (`.band` › `.videos` › `.video`): three 16:9 frames from different camera positions, each with a small play ring at the bottom right and a caption below. `.video.is-center` puts a large play ring in the middle.
- **Title strip** (`.strip`): a 180 to 280px full-bleed picture with a white tracked title.
- **Place row** (`.place`): a circle picture from its own camera position, then an h3, a paragraph and four pencil concept sketches (`.thumbs`). Rows alternate white and grey.
- **Split row** (`.split` › `.media` + `.text`), **lead split** (`.lead-split`), **wide picture** (`.media.r-wide`, 12:5).
- **Accordion** (`.acc` › `details` › `summary` + `.answer`): hairlines in the stronger grey, a 15px plus that turns into a cross; `.is-chevron` for compact lists; `.is-quiet` for light hairlines; `.cols-2` for two columns.
- **Positions** (`.jobs` › `details.job`): title, team, location and a plus; the answer holds one paragraph and a link.
- **Glass card** (`.photo-card` › img + `.glass`); `.is-dark` drops the glass and darkens the picture from the left; `.is-right` moves the card to the right.
- **Leader** (`.leader`, `.lead-grid`): portraits (`img.portrait`, 6:7; the template ships clay stand-in busts), name in h2 or bold 14px, title in muted 13px.
- **Form** (`.form` › `.field` › label + `.input` + `.err`): square hairline boxes 48px tall, errors in reserved space under each field, a black square submit, a success panel (`.done`) that echoes the name.
- **Player** (`#player`, a dialog): the still at 16:9 on a dark veil, a thin progress bar and a caption.
- **Footer** (`.foot-band` grid: follow icons, then four columns with bold tracked headings and small muted links; `.foot-legal` centred legal links and copyright).

## Do's and Don'ts

- Do open every content view with the arched hero, and keep its title to one to three words in spaced capitals.
- Do let pictures carry the colour; keep the interface white, pale warm grey and black.
- Do set headlines and paragraphs light (300) and large; let size make the hierarchy.
- Do alternate white and pale grey bands, and keep one button per section at most.
- Do keep posters, banners, tiles and trailer frames square-cornered and pictures beside text rounded.
- Do give a film page several camera positions (clips, strip, place circles) and pencil sketches for the small crops, rather than one still cropped many times.
- Don't use bold headlines, coloured buttons, pills or gradients in the interface.
- Don't put a sticky header or any fixed bar on the page.
- Don't put long text on a picture; only titles, a one-line note, a glass card or a short block on a darkened picture.
- Don't draw characters, mascots, logos or faces; use scenes, objects and the faceless clay stand-ins.

## Voice

Warm, plain and specific. Short sentences about craft and people: how long something took, how many drawings, which room the screening happens in. Headlines are statements in sentence case, never slogans with exclamation marks. Hero titles are labels, not sentences. Small, human numbers are written as words.
