# Pictures and images

## The photographic language

Pictures carry this style, and they are the only colour on the page. They look like what a practice publishes of its own work, and they follow one rule: **finished work appears as photographs, unbuilt work as photographs of its models.** A finished building gets one subject per frame, natural light (an overcast morning, low winter sun, hazy evening light), real materials you can almost touch (larch, brick, board-marked concrete, zinc, glass), soft shadows, a sky that grades from pale to deep, horizons level and verticals straight. A project on site or in design gets a close, eye-level photograph of its presentation model on a studio table: white card for the massing, basswood for structure, terracotta or walnut card where the material matters, blue acrylic for water, a seamless pale backdrop, and one plane in crisp focus: only the nearest foreground and the far backdrop go soft, never the building itself. Clear glazing reads dark behind white fins, so the edges stay sharp at full size.

Big slots carry no people. In the smaller slots people may appear only far away or from behind, smaller than a fifteenth of the frame height; never a face, never a portrait. No text, logos or signs that can be read. Keep the set consistent: the same calm, slightly desaturated grade, eye level for exteriors (about 1.6 m) or a gentle aerial view for districts, and no dramatic filters, heavy vignettes or tilt-shift on real buildings.

## Slots and ratios

| Slot | Where | Ratio | Source size |
|---|---|---|---|
| Stream | `ol.stream img[data-pic]` (432px wide at 1440, full width on phones) | any: 16 : 10, 3 : 2, 1 : 1, 4 : 5, 10 : 13 | 900 px wide |
| Reel hero | `figure.r-hero` (full reel height, about 680px) | landscape, 16 : 10 | 1440 × 900 (the best picture of the set) |
| Reel pictures | `.reel figure` | landscape or portrait, full reel height | 1000 px wide; 1440 px for a picture that is also reused in a wide slot (method, strips) |
| Journal | `a.news-pic` (about 590px wide) | the picture's own ratio | the stream file |
| Entry | `figure.post-pic` | the picture's own ratio | the stream file |
| Strips | `.strip figure` (three in a row) | 3 : 2 or 4 : 3 | the stream file |
| Method, ledger | `figure.about-pic`, `.commit` | landscape | the stream file |

All pictures are `<img>` elements with `width`, `height` and an `alt`; `object-fit: cover` crops them where a slot fixes the ratio. No `loading="lazy"` in the single file.

**Embed each file once.** A picture file is named once, on its stream image (`<img data-pic="kiln" src="images/kiln.webp">`), or once in the reel for pictures that only live there. Every other slot is `<img data-img="kiln">` without a `src`; the script copies the source from the `data-pic` image when the page starts. Without a script those slots fold away and the stream still shows every picture.

**Size budget.** The finished single file should stay around 0.57 MB and never pass 0.6 MB, so the pictures together stay around 340 KB: one 1440 × 900 hero at WebP quality about 80 with light output sharpening, reel pictures at 1000 px wide (1440 when reused large), stream pictures at 900 px wide (WebP, quality 70 to 85 depending on detail). Use about a dozen pictures and reuse them across views rather than adding near-duplicates. The font is a 400-weight Latin subset of about 20 KB; do not preload it in the single file (the inliner would embed it twice).

## The sample pictures

`assets/images/` holds thirteen original pictures in this language. Model photographs for the unbuilt work: `ferry` (the ferry hall model at deck height, the roof and the row of piles running away from the lens), `ferry-model` (the whole ferry hall model from above on its basswood base), `ferry-hall` (inside the large timber model of the waiting hall, light across a plank floor), `kiln` (a terracotta card cone beside a low white reading room with basswood fins), `barns` (five walnut-brown barns in a row on a card yard), `district` (a white model of low blocks around an irregular quarry lake) and `studio` (card and basswood models on a green cutting mat with a steel rule). Photographs for the finished work: `tower` (a round concrete water tower with a glass drum on top), `steps` (long concrete steps running into still water in hazy light), `clinic` (a timber colonnade along a white wall, shadows across a stone path), `lamp` (a pleated pendant lit over an oak table), `halt` (a long canopy on thin columns along a country platform) and `bench` (an oak bench on a plinth with light glowing underneath). About 340 KB together; none shows a person.

**Default: reuse them.** For a new brief, keep these files and change their names, alt text and captions to fit, even when the subject is not an exact match (a hall is a hall, a model is a model). This is the expected path, not a fallback.

## Generating pictures

Only make a new picture when you can finish it in the same turn: write the file, confirm it exists in `images/`, and only then reference it in the page. Never hand rendering to a background job or a sub-agent and end the turn; a page that points at missing files is broken. If a picture cannot be made, use a neutral placeholder block with a caption instead (below). Before delivery, confirm that every image file the page references exists.

When an image tool is available, keep one base prompt per kind and change only the subject:

> Architectural photograph, [finished building], natural light, [overcast morning / low winter sun / hazy evening], straight verticals, eye level, soft shadows, sky graded from pale to deep, calm slightly desaturated grade, fine grain, real materials with visible texture, no people, no text, no logos, no signage.

> Close photograph of an architectural presentation model on a studio table, [project] in white card and basswood, blue acrylic for water, seamless pale backdrop, soft daylight from one side, eye level with the model, the model itself in crisp focus with only the nearest foreground and the backdrop soft, no hands, no people, no text.

Subjects that suit the style: a long low building on a shore; a brick or timber building in a field; a model of blocks around water or a green; an interior with light across a timber floor; steps and ramps meeting water; a material close-up (larch boards, brick bond, board-marked concrete). Avoid shapes that read as famous buildings (stacked or twisted towers, mountain-shaped housing, a ski slope on a roof) and the cliché of a studio desk in front of a wall of pinned drawings; invent a plain, believable building instead. Generate at 1440 × 900 or 1000 px wide, crop to the slot, and check the set side by side at full size for the same light and grade, clean edges and no smeared people.

## Without an image tool

Reuse the template's stand-ins as described above. Where nothing fits, put a placeholder in the slot: an element at the slot's ratio filled with a plain muted photo tone (concrete `oklch(78% 0.01 80)`, brick `oklch(58% 0.07 40)`, water `oklch(60% 0.04 230)`, card `oklch(94% 0.005 90)`) with a small uppercase caption naming the picture that belongs there. List every placeholder, slot by slot, in your reply.

Never hotlink stock photos, and never use photographs, renders, drawings, logos or icons from a real practice, photographer or brand unless the user supplies them with permission.

## Project marks

- Each project has one mark: a small conceptual drawing in fine white lines on the 38px black square, with one or two solid white planes for the part that matters most (a roof, a lake, a glass crown, a pool of light). Store it as `<symbol id="ic-<name>" viewBox="0 0 38 38">`: line work in one `<path>` that inherits `fill: none; stroke: currentColor; stroke-width: 1.25` from `.ic`, and the planes in a second `<path fill="currentColor" stroke="none">`. Keep the drawing inside about 7 to 31 so the square keeps its margin, and let the edges stay anti-aliased; no pixel grids, no `crispEdges`.
- Draw the idea, not the elevation: the one move that tells this project apart (a long roof over piles and a wave line, five gables in a row, a cone beside a low bar, blocks around an irregular lake, a canopy line on thin posts over rails). Two to five strokes and at most two planes.
- Every mark is the user's own. Never redraw another practice's icons, a famous building's outline, letters or monograms, stars, plain circles or ellipses, crack or network patterns, or arrows.
- The practice mark (`ic-mark`, also `images/mark.svg` as the favicon and the zero of the 404) follows the same rules: the sample's is a solid square sitting on a horizon line with two shorter water lines below. Draw the user's own from what the practice does, not from its initials.

## Wordmark

The wordmark is the practice's name in lowercase, drawn as an SVG outline (`svg.wordmark` with one `<path>`, about 72 × 19.5 px) from Schibsted Grotesk at about 560 weight with letter-spacing -0.035em, so the page needs only the 400 font. To redraw it for a new name, outline the text in any vector tool at that weight, or set it as live text in `.wordmark` with `font-weight: 400` if outlining is not possible. If the user has a logo, put their SVG inside `.mark` at the same height and keep the three-bar swap.
