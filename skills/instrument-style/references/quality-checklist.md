# Quality checklist

Walk this list in a browser before handing over.

## Visual

- Every view opens in its own ground, and neighbouring sections differ, so the repaint is visible while scrolling.
- The giant wordmark fills the content width on the home, work and journal views and nowhere else.
- Headlines are the condensed serif at weight 400, centred and balanced; no headline is bold or set in the grotesk.
- Labels are tracked capitals in the grotesk; no monospace anywhere.
- Every picture and card has 24px corners; pills and buttons are fully round.
- The footer shows the last section's colours reversed.
- Both themes are complete: every ground, the forms, the pastel quote cards and the footer read well in dark.

## Images

- Every referenced image file exists, and each picture is embedded once with a `data-img` key.
- Large slots (showreel, case hero, 16:9 loops) use pictures at least 1600px wide.
- No faces, logos or readable text in pictures; people only from behind, as silhouettes or in soft focus.
- Stand-in pictures are listed in the reply as placeholders, and alt text describes the new subject.
- The single-file build stays around 0.6 MB.

## Motion

- With motion on, the body changes colour as each section reaches the middle of the screen, and the header hides on the way down and returns on the way up.
- Pause buttons stop their loops; the case hero's play button starts the drift.
- With reduced motion nothing moves, the pause and play buttons are gone and each section paints its own ground.

## Completeness and interaction

- Work filters, Collage/Grid, journal filters and both job filters work, renumber the collage, and show the empty state when nothing matches; `#/work?c=<category>` opens with that filter; at 390px the work groups sit behind the Filter and View pills and open one at a time.
- Every case, article, job and service slug opens by deep link and updates the title, breadcrumbs and current pill.
- `#leadership`, `#open-roles` and `#newsletter` open their view and scroll to the section.
- All three forms validate on blur and on submit, focus the first error, show their success panels and reset with "Send another"; errors never move the submit button.
- Studio clocks show plausible local times.
- No sample identity from the Replace checklist remains.

## Responsive

- At 1440, 1024 and 768 the header stays on one line; below 900 it becomes the small wordmark and the menu button.
- At 390 nothing scrolls sideways, headlines fit, the collage becomes one column, leadership scrolls sideways and job rows stack.
- Touch targets are at least 44px tall, including pills.

## Accessibility

- One `h1` per view, a skip link, landmarks, and `aria-current` on the current pill.
- Filter and display buttons use `aria-pressed`; the menu button uses `aria-expanded` and Escape closes the menu.
- Text contrast passes on every ground in both themes, including grey second lines.
- Form fields have labels, errors are linked with `aria-describedby` and announced.

## Performance

- No remote requests; fonts and pictures are embedded; no `loading="lazy"` in the single file.
- The template's JavaScript and CSS are kept, not rewritten.

## Real needs

- Facts that the brief did not give are marked as placeholders and listed in the reply.
- If the forms must really deliver, read `references/kanorio.md` before suggesting a backend.
