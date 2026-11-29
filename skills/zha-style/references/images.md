# Pictures and images

Photographs of buildings are the only decoration in this style. The interface is black, white and grey; the pictures bring the light, the material and the sense of movement. Every picture should look as if the same architectural photographer took it in the same week.

## The photographic language

- **Subjects:** buildings whose lines flow: long roofs, shells, ribbed facades, stepped balconies, curved bridges, towers that turn. Interiors looking up through a void, into a hall or along a foyer. Study models on a dark table. Aerials of roofs in landscape and of streets at night. Objects (furniture, lights) alone in a grey studio. Studio life (people around a model, a workshop) for the practice and careers pages.
- **Light:** dusk, blue hour and night for exteriors, with warm light inside and a cool sky; soft overhead daylight for interiors; one lamp for models and objects. Deep shadows are welcome; blown-out skies are not.
- **Colour:** muted and cool overall, with one warm note from inside the building. White surfaces stay white, not cream.
- **Composition:** one strong line (a roof edge, a balcony, a deck) crossing the frame; wide lenses, verticals kept straight; the subject in the upper half and the bottom third quiet and dark when a title sits on it.
- **People in project pictures:** small, far away and unposed, so the building keeps the scale.
- **Portraits (people page only):** black and white, half length, the same dark grey backdrop and soft side light for everyone, cropped 4:5.
- **Never:** stock offices, renders with fake lens flares, text, watermarks or logos in the picture, frames or shadows added in CSS.

## Slots and ratios

| Role | Ratio | Source size | Where | Notes |
|---|---|---|---|---|
| Home hero | fills the first screen (about 16:9 on desktop, cropped tall on phones) | 2400 x 1350 | `#hero > img` | Building in the upper half and the middle 60%; the bottom third dark for the title. |
| Page hero | fills 92% of the screen | 2400 x 1350 | `.hero-sub > img` | One picture per page; the page name sits bottom left. |
| Detail band | about 3:1 at the top of a project or article | 2400 x 1350 | `.dhero-img` | Cropped to 46% of the screen height: keep the subject in the middle band. Pick two hues from it for the tinted panel (`tint` in `PROJECTS`). |
| Video band stills | 2:1 on desktop, 4:5 on phones | 2000 x 1250 | `.film.ambient .frame` | Two to four stills from one place; subjects central, because both crops are used. |
| Player stills | 16:9 | 2000 x 1125 | `#player .frame` | Two to five stills that tell one short story, each with a caption. |
| Watch thumbnails | 16:10, or 21:9 for `.wide` | 1600 x 1000 | `.thumb img` | Keep the middle calm: the disc sits on it. |
| News slides | 16:7.5 on desktop, 4:5 on phones | 2000 x 1250 | `.slide img` | The bottom third carries the meta line and title. |
| Grid cells and cards | 16:7.5; the big card fills two rows, the wide card about 16:6 | 1600 x 750 | `.xgrid img`, `.cards img` | Square corners. Expertise cell pictures are decorative (`alt=""`). |
| Slider | 16:10 | 2000 x 1250 | `.slider img` | Add the photographer or "Rendering" in the credit pill. |
| Pair | 3:4 (small) and 4:3 (big) | 1200 x 1600, 1600 x 1200 | `.pair img` | The big one may carry an over-card: keep its bottom dark. |
| Studios | 16:7 | 1600 x 700 | `.studio img` | One picture per studio, the building or the room. |
| Photo bands and footer | fills the band, darkened to about 45% | 2000 x 1250 | `.photo-band > .bg`, `.foot-card` background | Texture pictures work best: a facade close-up, an aerial. Decorative (`alt=""`). |
| Open Graph | 1200 x 630 | 1200 x 630 | `og:image` | Black, the wordmark, one white line and a few thin curves. Export as PNG for production. |

Every `<img>` has `alt`, `width` and `height`. Alt text says what is in the picture ("A long white building with a roof that rises like a wave, lit from inside at dusk"), not what it means. Do not add `decoding="async"` or `loading="lazy"` in a single-file delivery (the pictures are embedded anyway, and full-page captures skip them); on a deployed site, lazy-load pictures below the first screen. Export WebP or AVIF under 300 KB each.

## The sample pictures

`assets/images/*.webp` are rendered stand-ins in this language: a wave-roofed building at dusk (`hero`), a rippling atrium (`atrium`), three shells (`shells`), a stadium at night (`stadium`), a turning tower (`tower`), looping roofs in a meadow (`pavilion`), a concert hall with a folded ceiling (`auditorium`), a footbridge at dawn (`bridge`), a night aerial plan (`masterplan`), a study model (`model`), a bench (`object`), a ribbed facade (`facade`) and a digital room (`virtual`). The people page uses drawn silhouettes in place of portraits. All are original and free to use, but they are placeholders for invented buildings and people: replace them with the user's own photographs, renders and portraits before launch, list every remaining placeholder in your reply, and never present them as real projects.

## Generating pictures

When an image tool is available, keep one base prompt and change only the subject:

> Architectural photograph, [subject], flowing continuous curves, wide lens with straight verticals, [dusk with warm interior light / soft overhead daylight / one lamp in a dark room], muted cool palette with one warm accent, deep shadows, quiet dark foreground, no people facing the camera, no text, no logos.

Subjects that suit the style: a long white roof rising over a harbour; balconies stepping back around a skylight; three concrete shells at morning; a stadium bowl at night; floor plates turning up a tower; a footbridge curving across a river; an aerial of looping roofs in grass; a concert hall under folded plates; a foam study model on a table; a single sculptural bench in a grey studio. For an interior studio: a curved reception desk, a spiral stair, a hotel corridor that bends. For a builder: formwork for a curved wall, a crane lifting a roof truss at dusk. Generate at the source size, crop to the slot, and check the set side by side: same light, same palette. Do not generate portraits of people who could be mistaken for real staff; ask for the user's own.

Never generate or describe a real, recognisable building as the user's work, and never use a real architect's or firm's name in a prompt.

## Without an image tool

Keep the sample pictures as clearly listed placeholders, or ask the user for their photographs and renders. Do not hot-link stock photography or pictures from other sites. A placeholder that is honest is better than a real building that is not theirs.
