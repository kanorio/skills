# Style guide: Telegram style

The look in one sentence: a plain white page with a round mark in the middle, blue words you can click, the product shown on real-looking devices, and a grid of cheerful die-cut stickers, with inner pages that read like a well-kept help document.

## Tokens

All values live as CSS custom properties on `:root` in `assets/template.html`, and as data in `tokens.json`. Change them there, never inline.

| Token | Light | Dark | Use |
|---|---|---|---|
| `--bg` | white | deep blue-grey | page background |
| `--surface` | pale blue | lifted blue-grey | callouts, tags, the chosen filter's hover, success panels, the letter block |
| `--surface-2` | faint grey | a step above the page | code blocks, table heads, tab hover |
| `--text` | near-black with a cool cast | soft white | headings, body |
| `--text-muted` | cool grey | light cool grey | taglines, dates, captions, metadata |
| `--border` / `--border-strong` | hairline / input outline | the same roles in dark | header rule, dividers, table rows / inputs |
| `--accent` / `--accent-hover` | a bright link blue / a deeper blue, also used for links and small blue text on the pale blue surface | a light sky blue / lighter | every link, tab, filter, heading in the sticker grid and news cards, buttons |
| `--accent-text` | white | deep blue-grey | text on a blue button or a chosen filter |
| `--rule` | a brighter blue | lighter blue | the news rail line, the left edge of callouts |
| `--frame` | near-black | almost black | device bezels |
| `--scr-*` | the product's own screen colours | the same, dark | device screens; `.scr-dark` forces the dark set on one device |
| `--wall-a` / `--wall-b` / `--wall-ink` / `--wall-pill` | soft green to pale yellow, faint doodles, a translucent date pill | deep teal to blue-grey, faint pale doodles, a dark date pill | the notices wallpaper only |

There is one hue: blue. Grey carries everything else. Sticker colours are fixed (they are printed objects) and never become interface colours; the notices wallpaper is the one soft exception, and it stays behind white bubbles.

## Typography

- One family: **Host Grotesk**, variable weight 300 to 800. Code uses the system monospace stack, so no second font file is needed.
- Text is small and calm: body 15px with a 24px line. Headings are all semibold (600) and close to the body size; the hierarchy comes from weight and blue, not from size.
- The product name on the home page is the display size (32 to 36px) at weight 500, slightly tight (-0.015em). It is the only large type on the site.
- The tagline under it is lowercase, weight 300, muted, 20px. It reads like a subtitle, not a slogan.
- Document titles are 20px at 600, the same size as section headings (`--h1`, `--h2`); subsections are 16px at 600 (`--h3`). An article title is 24px, a download page title 28px.
- Home section titles are 23px at 600: "Recent news" in blue (it is a link), the sticker grid title in the text colour.
- Blue headings: sticker grid words at 26px weight 600, news card titles at 16px weight 600 with a relaxed 1.55 line.
- Rail and outline text is 14px and 13px; footer labels and links 14px; dates and captions muted.
- In feature sentences, the product name is set in bold at the start: "**Moonwake** keeps working on the beach."
- No eyebrows or letter-spaced kickers above headings. Uppercase appears in two places only: the phone footer's row of small blue links, and the bold pills on the share card.

## Spacing, layout and radius

- Home: everything is centred on one axis. The mark, name and tagline sit in a 480px middle column; the news rail hangs in the right column at the same height (hidden on phones). Devices sit two to a row, the wide pair alone below.
- Document pages: a single reading column up to 780px. Pages that introduce something (apps, about, contact, an article) put one sticker in a 136px column on the left; the FAQ, the news list, release notes and legal pages have none (`.page.solo`).
- Long documents (the handbook) put a small "On this page" outline in a 220px column on the **right**, on a hairline, with a breadcrumb over the title.
- Articles have three columns: the sticker, the story up to 620px, and the news rail on the right. On phones the rail becomes a blue "More news" bar under the header.
- Download pages for one platform are a narrow centred column: the device, the title, one pill, quiet links.
- Sections on the home page are separated by 56 to 72px of white space, never by bands of colour.
- Hairline dividers (`.rule`) separate the parts of a long document.
- Radius: 8px inputs and code, 12px panels, 16px share card, 18px news covers, 15px message bubbles with a square corner by the avatar, pills for buttons, filters and tags, and circles for the mark, avatars and badges.

## Surfaces and depth

- Home and document pages are flat white. Colour appears only in pale blue callouts, the stickers, the news covers and the screenshot panels in articles.
- Shadows belong to physical things: device bezels, stickers, the share card and message bubbles. Panels and cards have none.
- News covers and article screenshot panels (`.shot`) are soft two-colour gradients; a lead story may use a richer scene cover whose edges fade into the page. Covers add a pale sun, a horizon and a sticker; panels hold a phone cropped at the bottom.
- The notices view is the one page that is not white: a soft green-to-yellow wallpaper (deep teal in dark) with a faint tile of line doodles, under white bubbles and a white card.
- On phones, news pages start with a full-width blue bar under the header: a link to get the app on the list, a "More news" disclosure on an article.

## Signature elements

These make the style recognizable. Keep at least four on the home page and two on every inner page.

1. **The round mark.** A 120px circle in a vertical blue gradient with a simple white glyph, centred above the product name and a light lowercase tagline. No hero image, no headline sentence, no buttons.
2. **Text tabs, no logo.** The header is a row of blue text links with a 3px blue underline under the current one, a hairline under the bar, a quiet text link at the right and a round theme button. The brand lives in the page, not in the header.
3. **The news rail.** Beside the mark and beside every article, a short list on a 2px blue line: a blue "Recent news" title, then bold dates over blue headlines.
4. **Devices with blue platform links.** The product's own screens drawn in SVG inside phone, tablet and laptop bezels, overlapping in pairs, each with a text link underneath where only the platform name is bold: "Moonwake for **Android**". No store badges.
5. **The sticker grid.** Nine die-cut stickers (a white edge and a soft shadow) of one recurring character, each doing something with a small object, over a big blue word and one sentence starting with the product name in bold. Three columns, centred.
6. **Document inner pages.** A small 20px title, pale blue callouts with a blue left edge, lists of blue question links, "Q:" questions, bold section labels, and "more" links that end in a double chevron (`.more`).
7. **The share card on a wallpaper.** A white card with the round mark, a bold name, a muted count, one line, and a bold uppercase pill, beside white message bubbles under date pills.

## Components

- **Header (`.top`):** five tabs at most, a text link with an icon (it hides on phones), the theme button. On phones the tabs scroll sideways instead of collapsing into a menu. On the notices view the tabs give way to a white bar: the mark and name on the left (`.top-brand`), an uppercase pill on the right (`.top-get`).
- **Callout (`.note`):** one or two sentences, a 3px left border in `--rule`, pale blue background, tight padding, the left corners less rounded than the right. Use it for the one thing a reader must know, under a screenshot as its caption, or around a single "Learn more »" link.
- **Link lists (`.links`):** one link per line with 10px between them, an icon only when it names a platform.
- **Index list (`.idx`):** a blue bold link and one plain sentence under it, for the start of a handbook.
- **Breadcrumb (`.crumbs`):** small blue links joined by a double chevron, over a document title.
- **News card (`.card`):** a cover with a sticker, then a blue title, a sentence, and a muted date. The cover and title are one link.
- **Filters (`.seg`):** blue text tabs on a hairline; the chosen one gets the same 3px underline as the header. No filled pills.
- **Pager (`.pill-out`):** a small pill with a hairline outline and a chevron, right-aligned under a list ("Older"). It is the only outlined button.
- **Release entry (`.rel`):** a blue version title, a date and small pale tags, a short list. A hairline above each. The release notes page puts a small character sticker beside the title and a dated index (a year label, then date and version links) on a hairline at the right.
- **Source entry (`.src`):** a blue bold name, a plain description with its licence, a row of "more" links, an optional fingerprint in a disclosure.
- **Code (`.code`):** a bar with a plain label and a Copy button, then monospace text on the faint grey surface.
- **Buttons:** blue pills, in five places only: form submits (`.btn`), the main download on a platform page (`.btn-get`, 50px, the platform name in bold), the share card's and the notices bar's uppercase action (`.btn-caps`), the small copy-link and email pills at the end of an article (`.pill-sm`), and the phone-only "Browse all apps" link. Everything else is a text link.
- **Article ending:** an italic date over the team's name, the small share pills, then "Earlier news" with two cards.
- **Message bubble (`.bub`):** a round avatar, the feed's name in blue, an optional cover, a few sentences, and a muted line with views and the time.
- **Forms:** labels above fields, 44px inputs with a hairline outline, the error line reserved under each field, and a pale blue success panel with a round check.
- **Team (`.team`):** round initials avatars in muted colours with a name and a role.
- **Footer (`.foot`):** a hairline, the name with one sentence, four columns of blue links under bold 14px labels, a small muted legal line. On phones it is one centred row of small uppercase blue links (`.foot-sm`).

## Do and don't

- Do make most actions blue text links. Don't add store badges, arrows in circles, or pills outside the five places listed under Buttons.
- Do let the stickers carry the colour. Don't tint home or document sections or add coloured bands; the wallpaper belongs to the notices view only.
- Do keep document pages plain and readable, like a help document. An article opens with one wide cover and a download page centres one device; other inner pages have no hero image.
- Do keep titles small (20px on documents) and let weight and blue do the work. Don't scale headings up for drama.
- Do write headings as a word or a short phrase ("Private", "Source code"). Don't write slogans.
- Don't draw the product as a chat or a messaging app unless it is one; show what the user's product really does. The notices feed is a public list of updates, not a conversation.
- Don't use emoji as icons, even inside sticker art.

## Voice

Plain, friendly and exact, like a good FAQ. Short sentences. Name the product often and in bold where it opens a sentence. State what something does, then the limit ("Predictions are a guide, not for navigation"). No hype words, no exclamation marks, no em dashes, no lorem ipsum.
