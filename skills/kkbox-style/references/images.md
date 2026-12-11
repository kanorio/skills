# Images

## Workflow (read first)

1. **Default: reuse the twelve photographs in `assets/images/`.** Rename the alt text (`aria-label`) and captions to fit the brief; the subject does not have to match exactly. Night-time light, haze and out-of-focus colour suit almost any music, audio or events brand.
2. If the user supplies photographs, swap them in through the variables below.
3. Only if the user asks for new pictures and an image tool is available in this session: make them in the same turn, check each file exists on disk, then reference it. Never hand picture work to a background task or a sub-agent, and never reference a file that does not exist yet.
4. If a picture cannot be made, keep the slot: the `.ph` element falls back to the `--surface-2` grey block. Write a caption that says what belongs there.
5. Before delivering, confirm that every `images/…` path in the style block exists.

Pictures are wired once and reused: each file is declared once as a CSS variable in the style block (`--img-harbor: url("images/cover-harbor.webp")`), and every slot is an element with `class="ph"` and `style="--ph: var(--img-harbor)"`. Track and chart data in the script refer to the same keys (`"harbor"`). This keeps the single-file output small, because `scripts/inline.mjs` embeds each file only once. Give content pictures `role="img"` and an `aria-label`; decorative covers inside cards stay `aria-hidden` through their parent.

## Picture language

One photographer at night: concert haze, stage beams, harbour and city lights, rain on glass, out-of-focus colour, the occasional silhouette of a crowd or an empty microphone stand. Colour comes from the light itself (warm orange and amber, violet, cyan); shadows are deep but not crushed; visible film grain; shallow depth of field. No faces, no readable text, no logos, no instruments with brand marks. Covers are square and work as album art; wide photographs are calm enough for a headline or a black title box to overlap their lower edge.

## Slots and ratios

| Slot | Ratio | Where | Shipped file |
|---|---|---|---|
| Cover | 1 : 1 | crates, chart, tracks, release band, stamps, phone mock | `cover-harbor`, `cover-rain`, `cover-haze`, `cover-dunes`, `cover-grooves`, `cover-canopy`, `cover-tide`, `cover-hands` (440 px) |
| Crate card | 4 : 5 | features rail (cover cropped) | any cover |
| Story | 16 : 9 | magazine cards, story figure | covers or wides |
| Lead and hero | 16 : 9, 777 : 408 | magazine lead, story hero | `festival-night`, `city-rain` (1200 px) |
| Company | 1120 : 520 | about, partners | `crowd-wide`, `beams` (1200 px) |
| Chart hero | full width, fades to black | chart page | `cover-hands` |

## Prompts for optional photographs

- "Night photograph of a small outdoor stage seen across a field, warm string lights out of focus in the foreground, crowd in dark silhouette from behind, film grain, no faces, no text."
- "Close-up of rain drops on a window with city lights blurred into large soft circles of amber, magenta and cyan, shallow depth of field, no text."
- "Square album-cover photograph: a single violet spotlight cutting through haze onto an empty microphone stand, black background, grain."
- "Low moon over a calm sea at blue hour, a soft path of light on the water, minimal, square crop."

## Without an image tool

Keep the shipped files. If a slot must stay empty, the grey `.ph` block with a caption is acceptable; do not link to stock sites or remote images, and do not draw cartoon illustrations in their place: the style is photographic. The only drawings are the flat value pictures on the about page and the line art on the app page.
