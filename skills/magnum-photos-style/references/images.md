# Pictures and images

In this style the photographs are the content and everything else is the frame around them. Each site needs a body of real photographs, credited to the people who took them; the layout is built to show them without cropping their meaning away.

## The photographic language

- **Documentary first.** Real places, real people, real light: streets, harbours, markets, work, weather, families, the hour after something happened. Pictures that make the visitor ask what is going on.
- **Black and white and colour side by side.** Both are welcome on the same page; keep each photographer's own treatment rather than converting everything.
- **Natural light.** Low sun and long shadows, fog, rain, night lit by what is already there. No studio flash look, no HDR, no teal-and-orange grade, no added vignettes or film-border effects.
- **Composition.** A clear subject and room around it; people often small in the frame, seen from behind, from above or through glass. Level horizons. Crops that the photographer chose.
- **Never:** stock smiles, staged handshakes, logos or watermarks in pictures, text over photographs, AI pictures presented as reportage.

## Slots and ratios

| Role | Ratio | Source size | Where | Notes |
|---|---|---|---|---|
| Opening photograph | any landscape, about 16:10 | 1920 to 2400 wide | `.hero-img` | Shown in the 1260px column, cropped to the window height; edge to edge at 3:2 on phones. Set `--pos` so the subject survives both crops. |
| Second photograph | 16:9 | 1400 to 2000 wide | `.feature img` | Same rule: nothing on top of it. |
| Learn cover | wide landscape with a darker lower left | 1600 to 2400 wide | `.cover img` | The one picture with words on it: keep the lower left calm and dark enough for white type. |
| Photographer reel | the picture's own | 1400 wide | `.reel button` (`--r`) | One height (up to 400px), edge to edge, scrolling sideways. |
| Card thumbnails | the picture's own | the same files | `.thumb img` | One height, natural width. Never re-crop for the grid. |
| Story picture | the picture's own | 1600 to 2400 wide | `.art-photo img` | Shown whole (`object-fit: contain`) up to 82% of the window height. |
| Essay pictures | the picture's own | 1600 to 2000 wide | `.plate img` | One at a time between paragraphs, up to 86% of the window height, each credited; edge to edge on phones. |
| Prints | the picture's own | 1400 wide | `.framed` (`--r`) | White border and a soft shadow; narrower for portraits. |
| Portraits | 1:1 | 240 to 480 | `.face` | Shown round. Black and white, head and shoulders, the same treatment for everyone. |
| Open Graph | 1200 x 630 | 1200 x 630 | `og:image` | White, the square wordmark and one line. Export as PNG for production. |

Every `<img>` has `alt`, `width` and `height`. Alt text says what is in the picture ("Rain on a bus window at night, street lights blurred behind it"), not what it means. Pictures inside a link whose text already names the story can be `tabindex="-1"` links with short alt text. Do not add `decoding="async"` or `loading="lazy"` in a single-file delivery (the pictures are embedded anyway, and full-page captures skip them); on a deployed site, lazy-load pictures below the first screen. Export WebP or AVIF under 300 KB each.

Credit every picture in its caption: `Place, year. © Photographer / Agency`. On the home page and cards the photographer's name under the title is the credit.

## The sample pictures

`assets/images/*.webp` are rendered stand-ins drawn for this skill (a pier in fog, a crossing from above, salt pans, a bus window at night, washing lines over an alley, a snowfield, a ferry rail, a night market, a sea pool, a rooftop at dusk, a station platform, a contact sheet on a light table, twelve abstract portraits). They are original and free to use, but they are placeholders: a site in this style needs the user's own photographs, so replace them before launch and list every remaining placeholder in your reply.

## Generating pictures

Photographs of real events should be real. Only generate pictures for mood boards or for clearly fictional placeholders, and say so in your reply. When an image tool is available, keep one base prompt and change only the subject:

> Documentary photograph, [subject], natural light, real moment, people small in the frame, shot on a 35mm lens, fine film grain, [black and white | muted colour], no text, no logos, no watermark.

Generate at the source size, crop only where the slot table allows, and check the set side by side.

## Without an image tool

Keep the template's stand-ins, or make new ones the same way: a few shapes drawn on a canvas, a soft gradient sky, small silhouettes, then a grain and a black-and-white conversion, saved as WebP files in `images/` and referenced with `<img>` like photographs so they can be swapped later. List every placeholder, slot by slot, in your reply.

Never hotlink stock photos, and never use photographs from a real agency, photographer or publication unless the user supplies them with permission.

## Wordmark and favicon

- The wordmark is live text inside the black square (`.mark`): the name in two lines of 800-weight capitals, flush left at the bottom. Split the name where it reads naturally; a one-word name of up to six letters can stay on one line. If the brand has a real logo, put its SVG inside the square in white and keep the square.
- The favicon (`illustrations/mark.svg`) is the black square with two short white bars where the name sits. Keep it that simple.
