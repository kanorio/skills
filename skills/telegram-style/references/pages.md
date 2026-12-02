# Pages and sections

Every view in `assets/template.html` is a `<div data-view="name">`, reached by `#/name` links. In a framework project each view becomes a real route.

## Recipes by kind of site

Pick the closest recipe. Keep the order; drop rows the brief cannot fill.

| Site | Views | Home sections, in order |
|---|---|---|
| App or small tool (the template) | home, faq, apps, desktop, docs, changelog, blog, post, notices, about, contact, signup, privacy, 404 | mark, name and tagline with the news rail; devices with platform links; recent news (two cards); the sticker grid; footer |
| Open-source project or library | home, docs, changelog, apps (as downloads and source), faq, blog, post, about, 404 | mark and tagline with the rail of releases; one device or a code block in a laptop bezel; recent releases; the sticker grid of principles; footer |
| Club, community or society | home, blog (as noticeboard), post, about (members), faq, contact, signup (join), privacy, 404 | mark and tagline with the rail of upcoming meetings; two news cards; the sticker grid of what members get; footer |
| Newsletter or small publication | home, blog (issues), post, about, signup (subscribe), faq, privacy, 404 | mark and tagline with the rail of latest issues; the letter block moved up under the tagline; issue cards; the sticker grid of what readers get |
| Help centre for a product | home (as an index), faq, docs, changelog, contact, privacy, 404 | mark and tagline; the rail of notices; a grid of stickers that link to FAQ groups; footer |

Inner pages stay documents in every recipe: a small H1, one callout, then headings, paragraphs and link lists. The one-platform download page and the notices view are the two exceptions, and both are optional.

## Section anatomy

| Section | Classes and IDs | Contents and rules |
|---|---|---|
| Header | `.top`, `.top-in`, `.top-brand`, `.tabs`, `.top-act`, `.top-link`, `.top-get`, `#theme-toggle` | Up to five text tabs; the current one gets `aria-current="page"` and the underline. One quiet link with an icon on the right, then the theme button. No logo, except on the notices view, where the tabs give way to the mark and name and an uppercase pill. |
| Mark and name | `.hero`, `.hero-main`, `.logo`, `.name`, `.tagline` | The round mark (`#mark` symbol), the product name as the H1, a lowercase tagline. Nothing else in the middle column. |
| News rail | `.rail` | A blue title linking to the news list, then two or three items: bold short date, blue headline link. Moves under the name below 980px. |
| Devices | `.devices`, `.dev`, `.dev.wide`, `.pair`, `.phone`, `.tablet`, `.laptop`, `.scr`, `.scr-dark`, `.front`, `.dl` | Pairs of bezels holding SVG screens; `.front` brings one device forward. Each pair has one or two `.dl` links with the platform name in `<b>`. The device art is `aria-hidden`; the link says it all. |
| Mobile link to all apps | `.only-sm`, `.btn` | A single blue pill under the devices, shown only on phones. |
| News cards | `.news`, `.sec-title`, `.cards`, `.card`, `.cover`, `.tone-*`, `.card-t` | Two on the home page, any even number on the list. Cover with a sticker, blue title, one sentence, muted `<time>`. |
| Sticker grid | `.why`, `.why-title`, `.why-grid`, `.sticker` | Six or nine items: a character sticker (`ch-*`), a one-word blue H3, one sentence that starts with the product name in `<b>`. |
| Document page | `.page`, `.page.solo`, `.page.docs`, `.page-side`, `.doc`, `.note`, `.rule`, `.links`, `.more` | Side sticker on apps, about, contact and sign-up (hidden on phones); `.page.solo` without it for the FAQ, lists and legal. Small H1, callout, content. `.more` adds the double chevron after a link. |
| FAQ | `[data-faq]`, `#faq-q`, `.qi`, `.qg`, `.qa`, `[data-faq-empty]` | One column; one or two callouts; search box; question index grouped under bold labels; answers grouped under plain headings with matching IDs, each question shown with a "Q:" prefix (CSS); the search filters both. |
| Downloads and source | `.links`, `.src`, `.src-links`, `.fp` | Platform links with icons, then one `.src` per app or library: blue name, description and licence, "more" links, optional fingerprint. |
| Handbook | `.crumbs`, `.idx`, `.toc`, `.tablist`, `[role=tab]`, `.panel`, `.panel-t`, `.code`, `.code-bar`, `[data-copy]`, `.table-wrap` | Breadcrumb, title, an index of guides (link plus one line), a "more" callout; a sticky outline on the right (hidden on phones), platform tabs (without JS every panel shows with its own heading), code blocks with Copy, plain tables. |
| Release notes | `.page.log`, `.page-side`, `.seg[data-filter-bar]`, `[data-filter-list]`, `.rel`, `.rel-meta`, `.tag`, `[data-empty]`, `.toc`, `.yr` | A character sticker beside the title, underlined platform filters (`?platform=` preselects one), entries with IDs, and a dated index on the right (hidden below 1100px). |
| News list | `.bar`, `.seg`, `.cards`, `[data-older]`, `.pager`, `.pill-out`, `.letter`, `[data-form="newsletter"]` | Phone-only blue bar linking to the apps, underlined topic filters (`?tag=`), cards (the newest with a scene cover), older cards behind the "Older" pager (shown without JS), then the email block (`#letter`). |
| Article | `.page.post-page`, `.post`, `.rail`, `details.bar`, `.cover`, `.shot`, `.note`, `.sign`, `.share`, `.pill-sm`, `[data-copy-link]`, `.other` | Side sticker, H1, a wide cover, an intro with a bold-led summary list, 16px subheads, a phone on a gradient panel with a callout caption, an italic date and team signature, copy-link and email pills; the news rail on the right (a "More news" bar on phones); "Earlier news" with two cards below. |
| One-platform download | `.get`, `.btn-get`, `.get-alt`, `.get-all`, `.steps`, `.fine` | Centred device, 28px title, one muted line, a 50px pill with the platform in bold, an alternative link, an "every platform" link with a double chevron, numbered install steps, licence lines in small muted type. |
| Notices | `.wall`, `.wall-art` (`#doodles` pattern), `.wall-in`, `.feed`, `.day`, `.msg`, `.msg-av`, `.bub`, `.from`, `.msg-meta`, `.chan`, `.chan-av`, `.btn-caps` | Wallpaper with a doodle tile; date pills and message bubbles on the left; the share card on the right (on top on phones) with the mark, a bold name, a muted count, one line, an uppercase pill, a text link and a muted note. The footer hides on this view. |
| About | `.promise`, `.dot`, `.team`, `.av` | Story, three promises with round check badges, round initials avatars. |
| Forms | `.form`, `.row2`, `.field`, `.err`, `.choices`, `.choice`, `.success`, `.ok-badge` | `data-form` names the form; `data-err` on each checked field points at its error line; `data-msg` overrides the missing-value message; `[data-success]` replaces the form. |
| Footer | `.foot`, `.foot-in`, `.foot-brand`, `.legal-line`, `.foot-sm` | Name and one sentence, four link columns, the legal line; on phones only one centred row of small uppercase links. |
| 404 | `data-view="404"`, `.lost` | One sticker, a friendly H1, one sentence, a pill and a text link. |

## Routing and state

- Links that start with `#/` change the view; `?key=value` after the view name is passed to it: `?to=<id>` scrolls to a section of that view, `?tag=` and `?platform=` preselect filters, `?topic=` preselects the contact topic, `?platform=` also preselects the beta platform.
- Plain `#id` links scroll inside the current view.
- The `titles` map sets the document title per view and `tabOf` decides which tab is underlined for views without their own tab; update both when you add or rename views.
- In a framework project, replace the router with real routes and keep the same URLs where possible.
