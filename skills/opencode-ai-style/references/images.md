# Images

This style shows software, not scenes. The pictures are the product's own screens: text interfaces, a desktop window, a phone card and code, drawn in HTML and CSS inside near-black squares. The template ships no picture files at all.

## Workflow (read first)

- **Default: reuse the template's drawn screens.** Change the text inside them (prompts, file names, commands, model names, buttons) to the user's product, rename the `aria-label`, and keep the structure. The subject does not have to match exactly; a plan, a diff and an approval bar fit almost any developer tool.
- **A real screenshot** only when the user supplies one. Put it in `assets/images/`, give it `width`, `height` and a descriptive `alt`, and place it inside the same `.tile-art` or `.scr` frame so it sits on the near-black square.
- **A new picture** (a diagram, an architecture sketch) only when the page cannot work without it, made in the same turn: write the file, confirm it exists, then reference it. Never hand picture work to a background task or subagent, and never reference a file that does not exist yet. If it cannot be made, use a neutral placeholder block in `--tile` with a one-line caption saying what belongs there.
- **Before handing over**, check that every `images/` path in the page exists.

## Picture language

- One dark surface for every picture: `--tile` with square corners and, in dark mode, a 1px `--line` edge.
- Screens use Spline Sans Mono at 7.5 to 13px with `white-space: pre`. Text is light grey; grey for paths and hints; blue for the current mode; amber for prompts and pending steps; green for additions and done steps; red for removals. One highlighted control per screen (`.inv`).
- Content is believable and specific: real-looking commands, short file paths, line counts, token counts. Never lorem ipsum, never a real company's code.
- No photographs, stock illustrations, 3D renders or device mock-ups with glossy reflections. A phone is a hairline rounded rectangle.

## Slots and ratios

| Slot | Element | Ratio | Notes |
|---|---|---|---|
| Product tile | `.tile-art` | 4:5 | 303px wide on desktop; contents centred or bleeding off one edge |
| Product hero | `.scr.scr-xl` | 1110:520 (4:3 on phones) | One large screen, `.shot` box at 72% width |
| Thumbnails | `.thumbs .scr` | 16:10 | Four per row, 7.5px text, one idea each |
| Brand panels | `.panel .art` | 200px tall | Light and dark backgrounds, the mark centred |
| Contributor squares | `[data-avatars]` | 1:1 | Generated pixel squares in greys; real avatars only with permission |

## Drawing a new screen

Copy the closest `.tui` block and edit the text. Keep lines under about 60 characters for the hero screen and 34 for a tile, align columns with spaces, and wrap colour runs in `<span class="b|y|g|r|d">`. A desktop window is the `.app` grid (sessions on the left, chat and diff on the right); a phone is `.phone` with one `.card`.

## Without an image tool

Nothing is needed: the screens are text. If the user wants real screenshots, ask for them; never hotlink images from other sites.
